# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

pcore (PreventicusCore) is a **specification-only** repository: it defines a protobuf3 file format for compressed time-based sensor data (PPG, ACC, ECG). There is no implementation here; implementations live in other repositories and are expected to follow this spec. Data files should use the `.pcore` extension.

The parts of the spec must stay consistent with each other:

1. `protobuf_definitions/pcore.proto` — the wire format (package `com.preventicus.pcore`). Source of truth for field names.
2. `README.md` — scope/constraints, class diagram, pseudocode for the compression/decompression algorithms, validation rules (with the exception type per rule), a worked example in protobuf text format, and the description of the test file format.
3. `unittest/**/*.json` — language-neutral test cases that every implementation must reproduce (the only source of the tests; there is no Markdown version or generator):
   - `compression/`, `decompression/` — timestamp and int/double value cases, and `compressionData.json` / `decompressionData.json` with complete data and expected output (sensor types, channels, order and timezone offset must survive; decompression-only cases also check that `pcore_version` and `min_reader_version` are passed on unchanged, with `null` in `expected` for "must not be set"); every case of `compressionData.json` exists in `decompressionData.json` with input and expected values exchanged (the latter also has cases that cannot be compressed, e.g. legacy sensors)
   - `files/*.pcore` with `decompression/decompressionFiles.json` (operation `read_file`) — binary files, the only exchange format, that every implementation must read. Each `.pcore` is built from its `.txtpb` source with `protoc --encode`; the comments `# pcore-test-append-hex:` and `# pcore-test-remove-last-bytes:` in a source describe bytes appended or removed afterwards (unknown field, truncated file). Edit the `.txtpb`, rebuild the `.pcore` the same way (see the check below) and commit both. Fixed versions only (newer = minor 4294967295). Never compare an implementation's written bytes with these files.
   - `validation/dataValidation.json` — cases expecting `InvalidDataException` (structural problems, bytes that are no valid protobuf encoding), `WrongValueException` (value out of range), `UnsupportedVersionException` (data needs a newer implementation) or no error (`null`)

When changing an algorithm or validation rule, update the README pseudocode/rules, the affected JSON test cases, and (if relevant) the README example.

## Commands

These checks also run in CI (`.github/workflows/spec-checks.yml`) on every pull request and on pushes to `main`; keep both in sync.

```bash
# Check that the proto compiles
protoc --proto_path=protobuf_definitions --descriptor_set_out=/dev/null pcore.proto

# Check that all test files are valid JSON
for f in unittest/*/*.json; do python3 -m json.tool "$f" > /dev/null || echo "invalid: $f"; done

# Check that every binary test file matches its text source (same as the CI step)
(failed=0
for src in unittest/files/*.txtpb; do
  bin="${src%.txtpb}.pcore"; tmp=$(mktemp "${TMPDIR:-/tmp}/pcore-check.XXXXXX")
  protoc --proto_path=protobuf_definitions --encode=com.preventicus.pcore.Data pcore.proto < "$src" > "$tmp" || { echo "cannot encode: $src"; failed=1; continue; }
  hex=$(sed -n 's/^# pcore-test-append-hex: //p' "$src")
  if [ -n "$hex" ]; then python3 -c "import sys; sys.stdout.buffer.write(bytes.fromhex(sys.argv[1]))" "$hex" >> "$tmp"; fi
  cut=$(sed -n 's/^# pcore-test-remove-last-bytes: //p' "$src")
  if [ -n "$cut" ]; then python3 -c "import sys; p=sys.argv[1]; d=open(p,'rb').read(); open(p,'wb').write(d[:-int(sys.argv[2])])" "$tmp" "$cut"; fi
  cmp -s "$tmp" "$bin" || { echo "does not match its source: $bin"; failed=1; }
  rm -f "$tmp"
done
for bin in unittest/files/*.pcore; do [ -f "${bin%.pcore}.txtpb" ] || { echo "no source: $bin"; failed=1; }; done
exit $failed)

# Check that the README example is valid protobuf text format
python3 -c "s=open('README.md').read(); print(s[s.index('    compressed_timestamps_container {'):s.index('## Test Specifications')])" \
  | protoc --proto_path=protobuf_definitions --encode=com.preventicus.pcore.Data pcore.proto > /dev/null
```

## Editing test cases

The JSON format (operations, `expected` vs. `expected_error`, sensor inputs) is documented in the README section "Test Specifications". Keep the existing layout when editing by hand:

- 2-space indentation, key order `name`, `operation`, `purpose`, `input`, `expected`/`expected_error`; lists of numbers stay on one line.
- Test names are unique per file; `purpose` explains intent, including where values are derived from limits (e.g. "max and min int32 values") since the JSON contains only the resulting numbers.
- All integers are JSON numbers, never strings, including `int64` limits (e.g. `9223372036854775807`). Keep each field's JSON type the same in all test cases (only exception: `null` for a version that must not be set in a result). See README "64-bit integers".
- Validation tests target exactly one rule and keep all other inputs valid (only the two `UnsupportedVersionBeforeOtherRulesTest` cases violate a second rule on purpose).

## Format concepts that span multiple files

- **Shared timestamps**: all sensors in a `Data` message share one `CompressedTimestampsContainer`; every sensor must have exactly as many values as there are timestamps. Different sampling rates require separate `Data` messages.
- **Timestamp compression**: timestamps (strictly increasing) are split into sections with a constant interval. Per section the container stores the interval (`inner_sections_durations_ms`), the distance from the previous section's start (`outer_sections_durations_ms`, first element always `0`), and the point count (`sections_sizes`). Inner duration is `0` exactly when a section has a single timestamp; the compressor only produces that for the last section.
- **Value compression**: `IntValuesContainer` (`sint64`) stores deltas, with the first value as a delta from zero; `DoubleValuesContainer` stores values unchanged.
- **Sensor identification**: a sensor is identified by its type message with all fields (PPG: light + `channel`, ACC: `type` + `channel`, ECG: `channel`), never by array position. Uniqueness and a set type are enforced only when compressing; decompression must accept legacy files (written before the PPG/ACC `channel` fields) with duplicate identifications and preserve sensor order.
- **Allowed sensor values**: a PPG has a light with color red, green or blue or a wavelength of 350–1000 nm, an ACC type is not `TYPE_UNSPECIFIED`, an ECG channel is at most 22. Unlike sensor type and uniqueness, these are checked in both directions (README validation rules 11 and 12).
- **Exchange format**: only the binary *.pcore file is an exchange format. JSON, compressed or decompressed, is explicitly not one (inspection, debugging and tests only); the specification defines no JSON form for decompressed data, so don't propose specifying its keys or order or aligning it between implementations.
- **JSON representation**: compressed data as JSON is the protobuf JSON format of the `Data` message (README "Scope and Constraints"), never a library-specific object layout; readers accept the alternatives that format allows (numbers for 64-bit integers and enums, proto field names) and ignore unknown fields. The test files in `unittest/` are a separate format with their own rules (integers are always JSON numbers).
- **Number types**: languages without fixed-width integer types (e.g. JavaScript) must check the ranges of the integer fields themselves and reject 64-bit integers beyond ±(2^53 − 1) instead of rounding them (README "Validation", paragraph "Number types"). These checks have no test cases.
- **Versioning**: a patch version only changes text and test cases, every change that needs a new implementation is a minor version, a major version is a fundamentally different format (README "Versioning"). Data carries `pcore_version` (version of the writer) and `min_reader_version` (oldest version that reads it; a fixed value per specification version, see the table in README "Minimum reader version", which every new minor version must extend; pcore_ts reads this table automatically and aborts its code generation if the row for its version is missing (other implementations enter the value by hand), so keep the plain two-column rows `| X.Y | A.B |`). Writers always write their own version, never an older one. Within a major version fields are only added, and a new field's default means "not specified". A field that is no longer used is first deprecated (stays readable), must then have its default value in data that is compressed (the caller resets it on purpose, it is never dropped silently), and is removed and marked `reserved` only with a new major version or a minimum data version. The decompression rules apply to data of every version, including the rules that were only stated after 2.0.0; this is a deliberate decision (no 2.0.0 data violating them is known), so don't propose version-dependent read rules.
- **Version rule**: checked before all other rules, error `UnsupportedVersionException` (README "Validation", "Version"). The rule is about accepting and giving out compressed data in any representation, not about file I/O: reading (parsing binary or JSON, decompressing) checks `min_reader_version` (falling back to `pcore_version` if unset, as in all data before 2.2.0), compressing checks `pcore_version` of the input (decompressing must pass both versions of the data on unchanged, otherwise this check is useless), and writing compressed data in the binary representation is only allowed for data the implementation has compressed itself, so it always carries the implementation's version (passing on the exact bytes read and showing compressed data as JSON are not writing; this rule has no test cases). An implementation cannot tell from a compressed object whether it compressed it, so a writing interface either accepts only decompressed data and compresses it, or decompresses and compresses compressed data itself before writing; never propose a version check instead. JSON may be the source of a .pcore only by reading, decompressing and compressing it with all rules; JSON shown from newer data is view-only. Implementations may offer an explicit inspection access without checks (data may be shown, also as JSON, but must pass all rules before it is decompressed, compressed or written) and an explicit way to write test files without checks (test data only, never the normal save). A version is supported if it has the same major number and not a higher minor number than the implemented version; another major version is rejected even if it is older. A version that is unset or 0.0.0 counts as 2.0.0, because 2.0.0 files without version exist. So data of a newer version may be readable and shown as JSON but can never be saved or re-written by an older implementation, and older data is saved only by decompressing and compressing it. Version 2.2.1 was a patch with new obligations; 2.3.0 consolidates 2.2.0 and 2.2.1 (README "Versioning"). The tests for this rule must not contain the current version number: versions that depend on the implemented version are written as `pcore_version_offset` / `min_reader_version_offset`, so that the test files stay valid for every later version of major version 2.
- **Schema evolution**: `Sensor` reserves field numbers 3–5 for future value containers and 9–15 for future sensor types. Don't renumber existing fields.

## Conventions

- `AGENTS.md` only points to this file. Keep all guidance for agents here and do not duplicate it there.
- Commit subjects are prefixed with the ticket id from the branch name (e.g. `FOR-517 …`); changes land on `main` via PRs.
