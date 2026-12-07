# pcore

## Documentation

This is a protobuf based file definition to save time based sensor data.

The basic ideas in the pcore format are

1. to get rid of timestamps as far as possible and
2. to store differences instead of absolute values of sensor data.

Currently, data from Photoplethysmograph (PPG), Accelerometer (ACC), and
Electrocardiogram (ECG) sensors are supported. Each sensor's data is stored in a
uniform Sensor structure, which encapsulates sensor-specific metadata and a sequence
of measurement values. Independent of the sensor type, the values are stored either as
integers (IntValuesContainer) or as floating-point numbers (DoubleValuesContainer).

All sensors of a Data message provide time-synchronized measurements. The underlying
timestamps are shared by all sensors and compressed using a structure called
CompressedTimestampsContainer. This container represents the measurement timeline by
dividing it into sections of constant time intervals. The compressed representation
stores the initial timestamp, the time deltas within a section, the time deltas
between the sections, and the number of data points per section.

For data compression purposes, measurement values are stored as follows:

- Integer values are stored as differences between consecutive values (deltas); the
  first value is stored as difference to zero.
- Floating-point values are stored as-is, without compression. They must be finite
  (no `NaN` or `Infinity`).

The compressed timestamps and values can later be reconstructed using the provided
decompression logic. This ensures both space-efficient storage and accurate recovery
of the original measurement series.

The structure of the compressed format is defined in the Data message. It includes
metadata, the compressed timestamps, and a list of sensor messages. For an overview of
the involved data structures and their relationships, refer to the class diagram below.

We recommend naming the resulting data files *.pcore (PreventicusCore).

The proto definition uses protobuf version 3.

## Scope and Constraints

- **One shared timeline per Data message.** All sensors of a `Data` message share a
  single `CompressedTimestampsContainer`, so every sensor holds exactly one value per
  timestamp. Sensors that are sampled at different rates (e.g. ACC at 25 Hz and PPG at
  100 Hz) or that are not sampled simultaneously must be stored in separate `Data`
  messages, i.e. in separate *.pcore files.
- **Timestamps** are Unix timestamps in milliseconds (UTC) and must be strictly
  increasing. `timezone_offset_min` describes the offset of the local time of the
  recording to UTC in minutes (e.g. 60 for UTC+01:00, -300 for UTC-05:00) and does not
  modify the stored timestamps.
- **Values** are stored as delivered by the device. The format does not define
  physical units or scaling of the values.
- **Accelerometer types.** `TYPE_X_COORDINATE`, `TYPE_Y_COORDINATE` and
  `TYPE_Z_COORDINATE` contain the acceleration along one axis.
  `TYPE_EUCLIDEAN_DIFFERENCES_NORM` contains the Euclidean norm of the differences of
  the x, y and z values (of the accelerometer with the same `channel`) to the previous
  timestamp, i.e. a measure of the movement between two timestamps:

  `value[i] = sqrt((x[i] - x[i-1])² + (y[i] - y[i-1])² + (z[i] - z[i-1])²)`

  As with the integer compression, the previous values of the first timestamp are 0,
  so `value[0] = sqrt(x[0]² + y[0]² + z[0]²)`.
- **PPG light.** The light of a `Photoplethysmograph` is described in one of two ways,
  depending on how the PPG is measured:
  - `color` for camera-based PPG, e.g. with a smartphone camera: the color channel
    (red, green or blue) of the RGB image sensor.
  - `wavelength_nm` for LED-based PPG sensors, e.g. in wearables: the wavelength of the
    LED in nanometers.

  These are different kinds of sensors. A green camera channel and a green LED with
  530 nm are therefore different sensors, even though both use green light.
- **Allowed sensor values.** The fields of a sensor type are restricted to:

  | Sensor type | allowed values |
  |---|---|
  | `Photoplethysmograph` | a light is set; `color` is `COLOR_RED`, `COLOR_GREEN` or `COLOR_BLUE`; `wavelength_nm` is between 350 and 1000 (inclusive) |
  | `Accelerometer` | `type` is not `TYPE_UNSPECIFIED` |
  | `Electrocardiogram` | `channel` is at most 22 |

  These restrictions are checked when compressing and when decompressing.
- **Sensor identification.** A sensor is identified by its type message including all
  of its fields, not by its position in `sensors`:

  | Sensor type | identified by |
  |---|---|
  | `Photoplethysmograph` | light (`wavelength_nm` or `color`) and `channel` |
  | `Accelerometer` | `type` and `channel` |
  | `Electrocardiogram` | `channel` |

  Writers must set a sensor type (PPG, ACC or ECG) for every sensor and must make sure that no two sensors of a
  `Data` message have the same identification, e.g. two green PPG photodiodes get
  `channel` 0 and 1. The order of the sensors has no meaning; readers should look up
  sensors by their identification.
- **Files without channels.** The `channel` fields of `Photoplethysmograph` and
  `Accelerometer` were added later. Older files may therefore contain several sensors
  with the same identification (e.g. two green PPG sensors without channel). Readers
  must still accept such files and must keep the order of the sensors, because in these
  files the order is the only way to tell such sensors apart. For this reason the
  uniqueness is only checked when compressing.
- **Exchange format.** The only exchange format is the *.pcore file, i.e. the binary
  protobuf encoding of the `Data` message. Data is stored and passed between systems
  only in this form. JSON is not an exchange format, neither for compressed nor for
  decompressed data: implementations may offer it to inspect data, to debug and to test,
  but nobody may rely on the JSON of one implementation or version being read by
  another, and JSON is not passed between implementations or versions to be saved
  there. For decompressed data this specification defines no JSON form at all; its
  keys, their order and their layout are up to each implementation.
- **JSON representation.** If an implementation offers compressed data as JSON, it must be
  written in the [protobuf JSON format](https://protobuf.dev/programming-guides/json/) of
  the `Data` message, as the protobuf libraries produce it (e.g.
  `json_format.MessageToJson` in Python, `JsonFormat` in Java), so that it does not depend
  on one library. In this format a sensor holds its values container and its sensor type
  directly, enum values are written by name (e.g. `"COLOR_GREEN"`), 64-bit integers are
  written as strings and fields with their default value may be omitted:

  `{"intValuesContainer": {"values": ["5", "2"]}, "electrocardiogram": {"channel": 1}}`

  A reader must accept everything that the format allows, in particular numbers instead of
  strings for 64-bit integers, numbers instead of names for enum values and the field
  names of the proto file (e.g. `compressed_timestamps_container`). A reader ignores
  fields that it does not know: they belong to a newer version, and the [version
  rule](#version) alone decides whether such data may be read. A layout that depends on
  one library, such as a dump of its in-memory objects, is not a JSON representation of
  pcore. Data read from JSON is validated like data read from a file. This concerns
  compressed data as JSON, not the test files in `unittest/`, which have their own format
  (see [Test Specifications](#test-specifications)).

## Versioning

A version of this specification is a git tag `vMAJOR.MINOR.PATCH` of this repository.
The three numbers tell an implementation whether it has to change:

| Number | Changes when | Examples |
|---|---|---|
| PATCH | only the text of the specification changes; the format, the algorithms and the validation rules stay identical | a clarification, a corrected example, an additional test case for an existing rule |
| MINOR | an implementation has to change to follow the specification | a field is added or deprecated, a new enum value, a new or changed validation rule |
| MAJOR | the format or its algorithms are fundamentally different | another way to compress timestamps or values |

An implementation of version X.Y therefore implements every version X.Y.Z, and every
change that needs a new release of the implementations is at least a new minor version.

Data carries two versions in its metadata:

- `pcore_version` is the version of the specification that the writing implementation
  implements.
- `min_reader_version` is the oldest version whose implementations read this data
  correctly. It is fixed for every version of the specification, see
  [Minimum reader version](#minimum-reader-version).

They are used as follows:

- **Writing.** An implementation writes compressed data, i.e. gives it out in the binary
  representation as a file or in any other way, only if it has compressed this data
  itself. When compressing, it sets `metadata.pcore_version` to the version of the
  specification it implements and `metadata.min_reader_version` to the minimum reader
  version of that version, whatever the input contained there. Written data therefore
  always carries the version of the implementation and satisfies all current rules for
  compressing. The only exception is test files written explicitly without checks, see
  below. An implementation cannot tell from a compressed object whether it has
  compressed it itself. An interface that writes therefore either accepts only
  decompressed data and compresses it, or decompresses and compresses compressed data
  itself before writing it.
- **Decompressing.** The result of decompressing carries the `pcore_version` and the
  `min_reader_version` of the data that was read, unchanged, and not the versions of the
  implementation. A version that is not set stays not set. The rule for compressing
  depends on this: only then an implementation can tell that data comes from a newer
  version when it is asked to compress it again.
- **Reading.** An implementation reads data of its own version and of every older version
  of the same major version, in the binary and in the JSON representation. It also reads
  data of a newer version, as long as the `min_reader_version` of the data is not newer
  than its own version. It rejects all other data, see the [version rule](#version): it
  cannot know what a newer version changed, a field it does not know would be dropped
  silently and the rest would be interpreted as if nothing was missing. Data of another
  major version has a different format and is rejected, whether it is older or newer.
- **Data without version.** Files of version 2.0.0 exist that do not carry their version.
  Data without `pcore_version` and data with version 0.0.0 is therefore treated as data
  of version 2.0.0.
- **Older data.** The [rules for decompressing](#decompression-1) apply to data of every
  version. Some of them were only stated after version 2.0.0: sections must not overlap,
  an inner section duration is 0 exactly for a section with a single timestamp, double
  values are finite, and sensor types have a light and allowed values. Data of version
  2.0.0 that violates them should never have been written and is not known to exist. It
  is rejected like any other invalid data.
- **Saving again.** Data that was read is saved by decompressing and compressing it. The
  result is data of the implemented version. Data of an older version must then satisfy
  all current rules for compressing, e.g. a file written before the `channel` fields
  existed needs unique sensor identifications before it can be saved. Data is never
  written as data of an older version; this needs an older implementation. Data of a
  newer version is not compressed, even if the implementation was allowed to read it: it
  would drop what it does not know and label the result with its own, older version.
  Such data can be read and shown, but only an implementation of that version or of a
  newer one saves it again.
- **Compressed data that was read.** An implementation does not write compressed data
  that it has read, as it is or changed, e.g. by writing it to a new file or by
  converting compressed JSON into the binary representation. Of a newer version, what it
  does not know would get lost on the way, because JSON cannot hold unknown fields and
  not every protobuf library keeps them, while the result would still claim the newer
  version. Of any version, data that was changed would bypass the rules for
  compressing. Such data is saved by decompressing and compressing it. The only
  exception is passing on exactly the bytes that were read; this is a copy and not
  written data.
- **JSON view.** Compressed data as JSON is not written data, because JSON is not an
  exchange format (see [Scope and Constraints](#scope-and-constraints)). An
  implementation may show every compressed data that it is allowed to read as JSON,
  including data of an older or a newer version. For data of a newer version the JSON
  may lack fields that the implementation does not know; such JSON is for viewing only
  and must never be saved, neither by this nor by another implementation.
- **JSON as a source.** Compressed or decompressed JSON, e.g. edited by hand to create
  test data, may be saved as a *.pcore file by reading it, decompressing it if it is
  compressed, and compressing it. All rules for compressing apply, including the
  [version rule](#version): JSON of a newer version than the implementation is rejected.
  The saved file carries the version of the implementation.
- **Inspection without checks.** An implementation may offer an explicit way to open
  compressed data without the validation rules, including the version rule, to inspect
  data that would be rejected otherwise. Data opened this way may be shown, also as
  JSON. It must not be decompressed, compressed or written unless it passes all rules
  first.
- **Test files without checks.** To test how implementations handle invalid data, an
  implementation may offer an explicit way to write compressed data as it is, without
  the validation rules and without setting the versions, e.g. from edited compressed
  JSON. Such files are test data, not pcore data: they must never be offered as the
  normal way to save, and they are not passed on as measurements. Alternatively, test
  files can be encoded with `protoc` from protobuf text format, as the files of the
  [file tests](#file-tests).
- **Fields.** Within a major version fields are only added, and the default value of a
  new field means "not specified", so that older data, which does not contain the field,
  stays valid. A field that is no longer used goes through three steps:
  1. It is marked as deprecated and stays in the proto file, because older data contains
     it and must stay readable.
  2. From the version that deprecates it on, the field must have its default value in
     data that is compressed. Older data that still holds a value is not saved until the
     caller has reset the field on purpose: an implementation never drops a value
     silently.
  3. It is removed from the proto file, and its number and name are marked as `reserved`,
     only when no implementation has to read it any more. This is the case with a new
     major version, or with a minimum data version (see the open proposal below) that
     excludes all data containing the field.

The version rule is part of the specification since version 2.2.0. Implementations of
older versions do not compare the versions and do not write `min_reader_version`.

Version 2.2.1 added obligations to 2.2.0 (the rule for writing, passing on the versions
when decompressing), although it is a patch version. Version 2.3.0 contains 2.2.0 and
2.2.1. It limits writing to data that the implementation has compressed itself, allows
JSON as a view and, through compressing, as a source, allows inspection and test files
without checks, and adds the [file tests](#file-tests). No data of version 2.2 is known;
implementations go from 2.1 to 2.3 directly.

### Minimum reader version

Not every new version changes something that a reader has to know. The minimum reader
version says from which version on an implementation reads the data of a version:

| Data of version | is read by implementations from version |
|---|---|
| 2.2 | 2.1 |
| 2.3 | 2.1 |

When compressing, an implementation writes the listed version with patch number 0 as
`min_reader_version`: an implementation of version 2.3 writes 2.1.0. The patch number
has no meaning here, because it is not compared (see the [version rule](#version)).

- A new version of the specification keeps the minimum reader version of its predecessor
  if it only adds or changes rules for compressing, or adds a field that a reader may
  ignore.
- It raises the minimum reader version to itself if a reader has to understand the change
  to interpret the data, e.g. a new sensor type, a new values container or a field that
  changes the meaning of other fields. This is at least a new minor version. A new major
  version always raises it to itself.

As long as the minimum reader version stays the same, implementations can be updated in
any order. When it is raised, all reading systems must be updated before the first
system writes data of the new version.

Version 2.2 names 2.1, because a reader needs the `channel` fields of version 2.1 to
identify the sensors, and version 2.2 itself adds nothing that a reader has to know.
Version 2.3 keeps 2.1, because it only changes rules for writing and adds test cases.

> **Open proposal, not a rule: minimum data version.** "Every older version" obliges
> every implementation to read every file that was ever written. The proposal is to let
> a version of the specification name a minimum data version in addition: "version X.Y
> reads data from version A.B on". Data older than the minimum data version would then
> be rejected in the same way as data that is too new. It is the counterpart of the
> minimum reader version and would be the only way to remove a field within a major
> version. Two conditions would come with it:
>
> - A field that is needed to interpret older data may only be removed from the
>   specification if the minimum data version is raised above the last version that
>   wrote this field, or if the specification keeps describing how to read the field in
>   older data.
> - Raising the minimum data version is at least a new minor version.
>
> Not decided: whether a minimum data version is introduced at all, what the first one
> would be (data without `pcore_version` and files written before the `channel` fields
> existed would have to stay readable or be given up explicitly), and how data without
> `pcore_version` is treated once a minimum data version exists.

## Protobuf Struct

```mermaid
classDiagram

%% === Main structure ===

class Data {
  +metadata: Metadata
  +compressed_timestamps_container: CompressedTimestampsContainer
  +sensors: Sensor[]
}

%% === Metadata ===

class Metadata {
  +timezone_offset_min: sint32
  +pcore_version: Version
  +device: Device
  +min_reader_version: Version
}

class Device {
  +name: string
  +manufacturer: string
  +id: string
  +firmware_version: Version
}

%% === Timestamps ===

class CompressedTimestampsContainer {
  +first_unix_timestamp_ms: uint64
  +outer_sections_durations_ms: uint32[]
  +inner_sections_durations_ms: uint32[]
  +sections_sizes: uint32[]
}

%% === Sensor ===

class Sensor {
  %% oneof values:
  +values: IntValuesContainer | DoubleValuesContainer
  %% oneof type:
  +type: Photoplethysmograph | Accelerometer | Electrocardiogram
}

class IntValuesContainer {
  +values: sint64[]
}

class DoubleValuesContainer {
  +values: double[]
}

%% === Accelerometer ===

class Accelerometer {
  +type: AccelerometerType
  +channel: uint32
}

class AccelerometerType {
  <<enumeration>>
  TYPE_UNSPECIFIED
  TYPE_X_COORDINATE
  TYPE_Y_COORDINATE
  TYPE_Z_COORDINATE
  TYPE_EUCLIDEAN_DIFFERENCES_NORM
}

%% === Photoplethysmograph ===

class Photoplethysmograph {
  %% oneof light:
  +wavelength_nm: uint32
  +color: PhotoplethysmographColor
  +channel: uint32
}

class PhotoplethysmographColor {
  <<enumeration>>
  COLOR_UNSPECIFIED
  COLOR_GREEN
  COLOR_RED
  COLOR_BLUE
}

%% === Electrocardiogram ===

class Electrocardiogram {
  +channel: uint32
}

%% === Version ===

class Version {
  +major: uint32
  +minor: uint32
  +patch: uint32
}

%% === Relations ===

Data --> Metadata
Metadata --> Device
Device --> Version : firmware_version
Metadata --> Version : pcore_version
Metadata --> Version : min_reader_version

Data --> CompressedTimestampsContainer

Data --> Sensor
Sensor --> Photoplethysmograph
Sensor --> Accelerometer
Sensor --> Electrocardiogram
Sensor --> IntValuesContainer
Sensor --> DoubleValuesContainer

Photoplethysmograph --> PhotoplethysmographColor : color
Accelerometer --> AccelerometerType : type
```

## Compression

### Timestamp Compression

The basic idea behind compressing a sequence of unix timestamps is to group
all timestamps that have a constant interval between them into sections.

For each section, only the first timestamp needs to be stored in full under
first_unix_timestamp_ms. Since the time differences between consecutive
timestamps within a section are equal by definition, this interval stored in
inner_sections_durations_ms only needs to be stored once per section.
If a section contains only a single timestamp, its inner section duration
is defined to be 0.

Additionally, the number of timestamps in each section is stored in sections_sizes.

To reconstruct the full sequence, it is also necessary to store the duration between
the start of consecutive sections. This value—called the outer section duration—is
defined as the time difference between the first timestamp of section N+1 and the
first timestamp of section N. For the first section, the outer section duration is
defined to be 0.

One possible approach to grouping timestamps into sections is to iterate through
the array from left to right and check whether the time difference between consecutive
timestamps remains constant. If the difference changes, a new section is started
at that point.

The following algorithms demonstrate this approach. They expect the input to be
valid according to the [compression validation rules](#compression-1), in particular
the timestamps must be strictly increasing.

**Algorithm: FindSectionIndices**
<pre>
Name:
  FindSectionIndices

Input:
  unixTimestampsMs = [t₀, t₁, ..., tₙ]  // strictly increasing list of Unix timestamps

Output:
  sectionStartIndices = [s₀, s₁, ..., sₘ] // indices in unixTimestampsMs where new sections start

Procedure:
  If unixTimestampsMs is empty:
    Return

  Append 0 to sectionStartIndices
  Set isNewSection ← TRUE

  For i from 1 to length(unixTimestampsMs) - 1:
    Set duration ← unixTimestampsMs[i] - unixTimestampsMs[i - 1]

    If isNewSection:
      Set referenceDuration ← duration
      Set isNewSection ← FALSE

    If duration ≠ referenceDuration:
      Append i to sectionStartIndices
      Set isNewSection ← TRUE

  Return sectionStartIndices
</pre>

**Algorithm: CompressTimestamps**
<pre>
Name:
  CompressTimestamps

Input:
  unixTimestampsMs

Output:
  firstUnixTimestampMs
  innerSectionsDurationsMs
  outerSectionsDurationsMs
  sectionsSizes

Procedure:
  Set sectionStartIndices ← FindSectionIndices(unixTimestampsMs)
  If sectionStartIndices is empty:
    Return

  Set firstUnixTimestampMs ← unixTimestampsMs[0]
  // each section ends where the next one starts, the last one at the end of the list
  Set sectionEndIndices ← sectionStartIndices without its first element, followed by length(unixTimestampsMs)
  // the first section is its own predecessor, so its outer section duration is 0
  Set previousStartIndex ← 0
  For k from 0 to length(sectionStartIndices) - 1:
    Set startIndex ← sectionStartIndices[k]
    Set sectionSize ← sectionEndIndices[k] - startIndex

    Append sectionSize to sectionsSizes
    Append unixTimestampsMs[startIndex] - unixTimestampsMs[previousStartIndex] to outerSectionsDurationsMs
    If sectionSize > 1:
      Append unixTimestampsMs[startIndex + 1] - unixTimestampsMs[startIndex] to innerSectionsDurationsMs
    Else
      Append 0 to innerSectionsDurationsMs
    Set previousStartIndex ← startIndex
</pre>

Because a new section always takes over the following timestamp, only the last section
can consist of a single timestamp. Consequently, an inner section duration of 0 can only
occur in the last section.

### Integer Value Compression

To compress integer values in Protobuf, it is generally more efficient to
store smaller numbers. Therefore, the basic idea is to save the differences
between consecutive sensor data values. This approach is particularly effective
for sensor data that changes slowly over time. For the first value in the sequence,
the difference is defined as the difference between that value and zero.

<pre>
Name:
  CompressIntegerValues

Input:
  values // list of integers (IntValuesContainer.values)

Output:
  compressedValues

Procedure:
  If values is empty:
    Return

  Append values[0] to compressedValues
  For i from 1 to length(values) - 1:
    Append values[i] - values[i - 1] to compressedValues
</pre>

### Double Value Compression

Protobuf cannot further compress double-precision floating-point values.
Therefore, double values are stored as-is.

<pre>
Name:
  CompressDoubleValues

Input:
  values // list of doubles (DoubleValuesContainer.values)

Output:
  compressedValues

Procedure:
  For each value in values:
    Append value to compressedValues
</pre>

## Decompression

### Timestamp Decompression
<pre>
Name:
  DecompressTimestamps

Input:
  firstUnixTimestampMs
  outerSectionsDurationsMs
  innerSectionsDurationsMs
  sectionsSizes

Output:
  unixTimestampsMs

Procedure:
  Set currentTimestampMs ← firstUnixTimestampMs
  For i from 0 to length(sectionsSizes) - 1:
    Set currentTimestampMs ← currentTimestampMs + outerSectionsDurationsMs[i]
    For j from 0 to sectionsSizes[i] - 1:
      Append currentTimestampMs + j * innerSectionsDurationsMs[i] to unixTimestampsMs
</pre>

### Integer Value Decompression
<pre>
Name:
  DecompressIntegerValues

Input:
  compressedValues // list of differences (IntValuesContainer.values)

Output:
  values // list of integers

Procedure:
  Set cumulativeSum ← 0
  For each difference in compressedValues
    Set cumulativeSum ← cumulativeSum + difference
    Append cumulativeSum to values

  Return values
</pre>

### Double Value Decompression
<pre>
Name:
  DecompressDoubleValues

Input:
  compressedValues // list of doubles (DoubleValuesContainer.values)

Output:
  values // list of doubles

Procedure:
  For each value in compressedValues
    Append value to values
</pre>

## Validation

Three kinds of errors are distinguished:

- `InvalidDataException`: the data is structurally inconsistent (missing parts,
  mismatching lengths, timestamps that are not strictly increasing, ...). Bytes that are
  not a valid protobuf encoding of the `Data` message, e.g. a truncated file, are an
  `InvalidDataException`, too.
- `WrongValueException`: a single value is outside of its allowed range.
- `UnsupportedVersionException`: the data needs a newer implementation, see the
  [version rule](#version). The data itself may be valid; the remedy is to update the
  implementation, not to repair the data.

The [version rule](#version) must be checked first, then the rules for compressing or
decompressing in the listed order.

**Arithmetic.** All calculations in the validation rules and in the compression and
decompression algorithms must be done with signed 64-bit integers (or wider) and must
not overflow. In particular, sums and products of `uint32` values such as
`sections_sizes` and `inner_sections_durations_ms` must not be calculated in 32 bit:
in 32 bit, `sections_sizes = [4294967295, 4]` would sum up to 3, so that a small,
manipulated file would pass rule 3 of the decompression and then request more than
4 billion timestamps. In languages without unsigned integers (e.g. Java, Kotlin),
`uint32` values of 2^31 and above appear as negative numbers and must be converted
first (e.g. with `Integer.toUnsignedLong`).

**Number types.** The protobuf types of the integer fields limit their values: a
`uint32` or `uint64` field holds no negative value, and no integer field holds a
fraction. In languages whose number type does not guarantee this (e.g. `number` in
JavaScript, which is a double), an implementation must check it in addition to the rules
below, for every integer field of the `Data` message: the fields of the
compressed_timestamps_container, the integer values, `channel`, `wavelength_nm`, the enum
values, timezone_offset_min and the version numbers. A violation is a
`WrongValueException`. Such a number type represents integers exactly only up to
±(2^53 − 1); an implementation that uses it must reject 64-bit integers beyond that with a
`WrongValueException` instead of rounding them. These checks have no test cases, because
languages with fixed-width integer types cannot express the invalid inputs.
Implementations in languages that need these checks must cover them with their own unit
tests.

### Version

Whether an implementation may process data depends on the versions in its metadata. A
violation is an `UnsupportedVersionException`:

- Compressed data is only allowed to be **read** if the implementation supports its
  minimum reader version. Reading is every way of accepting compressed data: parsing its
  binary or its JSON representation and decompressing it. The minimum reader version of
  data is its `metadata.min_reader_version`. If this is not set, its
  `metadata.pcore_version` takes its place.
- Data is only allowed to be **compressed** if the implementation supports its
  `metadata.pcore_version`. For data that was decompressed before, this is the version
  of the data that was read, because decompressing passes it on unchanged (see
  [Versioning](#versioning)). The `min_reader_version` of the input is not considered.
- Compressed data is only allowed to be **written** if the implementation has
  compressed it itself; it then carries the version of the implementation. Writing is
  every way of giving out compressed data in the binary representation, i.e. the
  exchange format: as a file or in any other way. Passing on exactly the bytes that were
  read is not writing, and neither is showing compressed data as JSON (see
  [Versioning](#versioning)). The only other exception is test files written
  explicitly without checks.

An implementation supports a version if it has the same major number and not a higher
minor number than the version of the specification that the implementation implements. A
version that is not set or whose numbers are all 0 counts as version 2.0.0:

<pre>
Name:
  IsUnsupportedVersion

Input:
  dataVersion        // version from the metadata of the data, see above
  implementedVersion // version of the specification that the implementation implements

Output:
  TRUE if the data must be rejected

Procedure:
  If dataVersion is not set or dataVersion is 0.0.0:
    Set dataVersion ← 2.0.0
  If dataVersion.major ≠ implementedVersion.major:
    Return TRUE
  Return dataVersion.minor > implementedVersion.minor
</pre>

For an implementation of version 2.3.0 this means:

| `pcore_version` | `min_reader_version` | read and show as JSON | compress |
|---|---|---|---|
| not set | not set | allowed | allowed |
| 0.0.0 | not set | allowed | allowed |
| 2.1.0 | not set | allowed | allowed |
| 2.3.5 | 2.1.0 | allowed | allowed |
| 2.4.0 | 2.3.0 | allowed | rejected |
| 2.4.0 | 2.4.0 | rejected | rejected |
| 2.4.0 | not set | rejected | rejected |
| 3.0.0 | not set | rejected | rejected |
| 1.9.9 | not set | rejected | rejected |
| 0.1.0 | not set | rejected | rejected |

"compress" is the data as input of compressing. Whether data may be written does not
depend on its version but on its origin: only the result of compressing is written, and
it always has the implemented version. Data of version 2.1.0 is therefore saved by
decompressing and compressing it, not by writing it as it is.

- The patch number is not compared, because a patch version does not change the format
  (see [Versioning](#versioning)): an implementation of version 2.3.0 reads data of
  version 2.3.5.
- Data of another major version is rejected, whether it is newer or older: a major
  version is a fundamentally different format. No data of major version 1 is known, but
  data that claims this version must not be interpreted as version 2.
- Only the version 0.0.0 counts as version 2.0.0, because files of version 2.0.0 exist
  that do not carry their version. Every other version with major number 0, e.g. 0.1.0,
  is rejected. A `min_reader_version` that is set to 0.0.0 is set: the `pcore_version`
  does not take its place.
- Data written before version 2.2.0 has no `min_reader_version`. For such data the rule
  compares the `pcore_version` when reading, too.
- Data of a newer version whose minimum reader version is supported can be read, but
  neither compressed again nor written: the implementation may have ignored parts that it
  does not know. Without the rule for compressing, it would write data that it does not
  fully understand under its own, older version. Without the rule for writing, it would
  give out incomplete data under the newer version.
- The test cases of the operation `decompress_data` and the [file tests](#file-tests)
  are the test cases for reading. The rule for writing has no test cases, because the
  ways in which an implementation gives out compressed data depend on its interface.
- The rule is checked before all other rules. Newer data may violate them on purpose,
  e.g. with a sensor type that this version does not know, and must then be reported as
  unsupported and not as invalid.
- Only the check that the version numbers are numbers of their type at all comes before
  the rule, in languages that need this check (see "Number types" above): a version with
  a negative number or with a fraction cannot be compared and is a `WrongValueException`,
  not an unsupported version.

### Compression

After the [version rule](#version), data is only allowed to be compressed if:

1. there is at least one unix timestamp and at least one sensor (`InvalidDataException`),
2. each sensor has the same number of elements as there are unix timestamps (`InvalidDataException`),
3. the unix timestamps are strictly increasing, i.e. there are no duplicates and no
   decreasing timestamps (`InvalidDataException`),
4. no unix timestamp is negative, because first_unix_timestamp_ms is a `uint64`
   (`WrongValueException`),
5. every resulting inner and outer section duration fits into `uint32`, i.e. is at
   most 4294967295 ms (`WrongValueException`),
6. every difference between consecutive integer values (and the first value itself)
   fits into a signed 64-bit integer (`WrongValueException`),
7. every double value is finite, i.e. not `NaN`, `Infinity` or `-Infinity`
   (`WrongValueException`),
8. timezone_offset_min is between -720 and 840 (inclusive) (`WrongValueException`),
9. every sensor has a sensor type set, i.e. one of photoplethysmograph, accelerometer
   or electrocardiogram (`InvalidDataException`). The `type` field of `Accelerometer`
   is checked by rule 12,
10. no two sensors have the same identification, see
    [Sensor identification](#scope-and-constraints) (`InvalidDataException`),
11. every photoplethysmograph has a light set, i.e. `color` or `wavelength_nm`
    (`InvalidDataException`),
12. every sensor type has allowed values, see
    [Allowed sensor values](#scope-and-constraints) (`WrongValueException`).

### Decompression

After the [version rule](#version), data is only allowed to be decompressed if:

1. there is a compressed_timestamps_container with at least one section and at least one
   sensor (`InvalidDataException`),
2. outer_sections_durations_ms, inner_sections_durations_ms and sections_sizes
   have the same length (`InvalidDataException`),
3. each sensor has the same number of elements, and this number equals the sum of
   sections_sizes (`InvalidDataException`),
4. all elements of sections_sizes are greater than 0 (`InvalidDataException`),
5. the first element of outer_sections_durations_ms is 0 (`InvalidDataException`),
6. every other element of outer_sections_durations_ms is greater than the duration
   covered by the previous section, i.e.
   `outer_sections_durations_ms[i] > (sections_sizes[i-1] - 1) * inner_sections_durations_ms[i-1]`.
   This guarantees that sections do not overlap and that the decompressed timestamps
   are strictly increasing (`InvalidDataException`),
7. an element of inner_sections_durations_ms is 0 if and only if the corresponding
   section consists of a single timestamp (`sections_sizes[i] == 1`) (`InvalidDataException`),
8. every decompressed integer value fits into a signed 64-bit integer (`WrongValueException`),
9. every double value is finite, i.e. not `NaN`, `Infinity` or `-Infinity`
   (`WrongValueException`),
10. timezone_offset_min is between -720 and 840 (inclusive) (`WrongValueException`),
11. every photoplethysmograph has a light set, i.e. `color` or `wavelength_nm`
    (`InvalidDataException`),
12. every sensor type has allowed values, see
    [Allowed sensor values](#scope-and-constraints) (`WrongValueException`).

Whether a sensor type is set and whether the sensor identifications are unique is
intentionally not checked when decompressing, so that files written before the `channel`
fields existed can still be read (see [Files without channels](#scope-and-constraints)).
The light and the allowed values of a sensor type that is set (rules 11 and 12) are
checked in both directions.

## Example

    (each | marks a timestamp; one character corresponds to 40 milliseconds, i.e. two |
    without space between them are 40 ms apart, two | with one space 80 ms, and so on)

      Section 1   Section 2 Section 3   Section 4
      ||||||||||  ||||||||  | | | | |   |||
    ──↑───────────↑─────────↑─↑──────────────────>
      a           b         c d               time

      a: first_unix_timestamp_ms (begin of measurement)
      c to d: inner_sections_durations_ms[2] (time difference within section 3)
      a to a: outer_sections_durations_ms[0] (always 0)
      a to b: outer_sections_durations_ms[1] (time difference to the start of the previous section)
      b to c: outer_sections_durations_ms[2] (and so on)


    unix,         ppg
    1675732789987,38763 <- Begin Section 1
    1675732790027,38771
    1675732790067,38780
    1675732790107,38793
    1675732790147,38784
    1675732790187,38780
    1675732790227,38780
    1675732790267,38783
    1675732790307,38790
    1675732790347,38782
    1675732790467,46321 <- Begin Section 2
    1675732790507,46327
    1675732790547,46318
    1675732790587,46316
    1675732790627,46313
    1675732790667,46313
    1675732790707,46313
    1675732790747,46336
    1675732790867,58772 <- Begin Section 3
    1675732790947,58774
    1675732791027,58775
    1675732791107,58776
    1675732791187,58773
    1675732791347,19982 <- Begin Section 4
    1675732791387,19982
    1675732791427,19978

    leads to the following Data message (protobuf text format, metadata omitted):

    compressed_timestamps_container {
      first_unix_timestamp_ms: 1675732789987
      outer_sections_durations_ms: [0, 480, 400, 480]
      inner_sections_durations_ms: [40, 40, 80, 40]
      sections_sizes: [10, 8, 5, 3]
    }
    sensors {
      int_values_container {
        values: [38763, 8, 9, 13, -9, -4, 0, 3, 7, -8, 7539, 6, -9, -2, -3, 0, 0, 23, 12436, 2, 1, 1, -3, -38791, 0, -4]
      }
      photoplethysmograph {
        color: COLOR_GREEN
      }
    }

## Test Specifications

The directory `unittest/` contains language-independent test cases as JSON files that
every implementation of pcore should reproduce:

- `unittest/compression/` – timestamp and value compression, and the compression of
  complete data (`compressionData.json`)
- `unittest/decompression/` – timestamp and value decompression, the decompression of
  complete data (`decompressionData.json`) and the reading of *.pcore files
  (`decompressionFiles.json`)
- `unittest/validation/` – validation rules for compressing and decompressing
- `unittest/files/` – binary *.pcore files and their text sources for the
  [file tests](#file-tests)

### File format

Each file contains a list of test cases:

```json
{
  "tests": [
    {
      "name": "TwoSectionTest",
      "operation": "compress_timestamps",
      "purpose": "Tests timestamps compression with two sections",
      "input": { "unix_timestamps": [1, 2, 3, 4, 6, 7, 8, 9] },
      "expected": {
        "first_unix_timestamp_ms": 1,
        "sections_sizes": [4, 4],
        "inner_sections_durations_ms": [1, 1],
        "outer_sections_durations_ms": [0, 5]
      }
    }
  ]
}
```

A test case either has `expected` (the expected output values) or `expected_error` (the
name of the expected exception, or `null` if the operation must succeed).

| operation | input | result |
|---|---|---|
| `compress_timestamps` | `unix_timestamps` | `expected`: `first_unix_timestamp_ms`, `outer_sections_durations_ms`, `inner_sections_durations_ms`, `sections_sizes` |
| `decompress_timestamps` | `first_unix_timestamp_ms`, `outer_sections_durations_ms`, `inner_sections_durations_ms`, `sections_sizes` | `expected`: `unix_timestamps` |
| `compress_int_values`, `compress_double_values` | `values` | `expected`: `compressed_values` |
| `decompress_int_values`, `decompress_double_values` | `compressed_values` | `expected`: `decompressed_values` |
| `compress_data` | `unix_timestamps`, sensors, `timezone_offset_min`, versions | `expected_error` in `validation/`, `expected` in `compressionData.json`: the input of `decompress_data` |
| `decompress_data` | `first_unix_timestamp_ms`, `outer_sections_durations_ms`, `inner_sections_durations_ms`, `sections_sizes`, sensors, `timezone_offset_min`, versions | `expected_error` in `validation/`, `expected` in `decompressionData.json`: the input of `compress_data` |
| `read_file` | `file`: path of a binary *.pcore file, relative to `unittest/` | `expected` or `expected_error` in `decompressionFiles.json`, see [File tests](#file-tests) |

### Data tests

`compressionData.json` and `decompressionData.json` check what compressing and
decompressing complete data must preserve. The other tests cannot show this: the
timestamp and value tests see no sensor, and the validation tests only expect an error or
none.

- The `expected` values of `compress_data` have the form of the input of `decompress_data`
  and vice versa. Every case of `compressionData.json` therefore exists in
  `decompressionData.json` with input and expected values exchanged.
- Sensors are always listed explicitly with `sensors`, see
  [Validation tests](#validation-tests). An entry without sensor type is a sensor without
  sensor type; this occurs only when decompressing.
- The result must hold the same sensors in the same order, each with the same sensor
  type including all of its fields (light, `type`, `channel`) and with the expected values.
- A `timezone_offset_min` that is not listed is not set in the input and is not compared
  in the result.
- The versions are compared in the tests of `decompressionData.json` whose `expected`
  lists them. They show that decompressing passes the versions of the data on unchanged.
  `pcore_version` and `min_reader_version` are given as in the
  [validation tests](#validation-tests), as a version or as an offset to the implemented
  version, in the input and in `expected`. In `expected`, `null` means that the version
  must not be set in the result. These tests have no counterpart in
  `compressionData.json`.
- Other metadata is not part of these tests. In particular, the `pcore_version` and the
  `min_reader_version` that an implementation writes when compressing are not compared.

### File tests

The *.pcore file is the only exchange format (see
[Scope and Constraints](#scope-and-constraints)). `unittest/files/` therefore holds binary
*.pcore files that every implementation must read, and
`unittest/decompression/decompressionFiles.json` says what reading them must give.

- The operation `read_file` reads the bytes of the file in the binary representation and
  decompresses them, with all rules for reading, i.e. the [version rule](#version) and the
  [rules for decompressing](#decompression-1).
- `expected` has the form of the `expected` of the [data tests](#data-tests) and is
  compared in the same way. `pcore_version` and `min_reader_version` are always listed;
  `null` means that the version must not be set in the result.
- The files contain fixed versions and no offsets, because a file cannot be adapted to
  the implemented version. A version that must be newer than every implementation uses
  the maximum minor number 4294967295. The file tests exist since version 2.3.0 and hold
  for every implementation of major version 2 from 2.3 on.
- Every *.pcore file has a text source with the same name and the extension `.txtpb`,
  in protobuf text format. The file is the encoding of its source with `protoc`, so it
  does not depend on any implementation:

      protoc --proto_path=protobuf_definitions --encode=com.preventicus.pcore.Data pcore.proto < unittest/files/version-2.3.0.txtpb

  Two comments in a source change the bytes afterwards, for cases that text format cannot
  express: `# pcore-test-append-hex: a00601` appends these bytes (in
  `newer-version-with-unknown-field.txtpb` a field with the number 100 that no version of
  the proto file defines, to show that a reader ignores unknown fields), and
  `# pcore-test-remove-last-bytes: 5` removes the last bytes (in `truncated.txtpb`, to
  get bytes that are not a valid protobuf encoding).
- The CI checks that every *.pcore file is exactly the encoding of its source. To change
  a file, change its source, encode it again in the same way and commit both.
- `protoc --decode` instead of `--encode` shows the content of a file.
- The bytes of a file are not compared with the bytes that an implementation writes:
  protobuf does not guarantee the same bytes for the same data in every library.

### Validation tests

- Each validation test targets exactly one validation rule; all other inputs are valid.
  Tests without timestamps naturally also have a mismatching number of values. The two
  tests named `UnsupportedVersionBeforeOtherRulesTest` violate a second rule on purpose,
  to show that the [version rule](#version) is checked first.
- Inputs that are not listed are absent (i.e. unset in the `Data` message).
- Sensors are given in one of two ways:
  - `int_values` / `double_values` each describe one sensor with these values and a type
    that is valid and unique within the test.
  - `sensors` lists the sensors explicitly. Each entry contains the sensor type as in the
    protobuf JSON mapping (`photoplethysmograph`, `accelerometer` or `electrocardiogram`;
    unset fields have their default value) and either `int_values` or `double_values`, e.g.
    `{"photoplethysmograph": {"color": "COLOR_GREEN", "channel": 1}, "int_values": [1, 2, 3]}`.
- In `decompress_data` tests the values are the compressed values as stored in the `Data`
  message.
- The `metadata.pcore_version` of the input is given in one of two ways, because the
  tests for the [version rule](#version) depend on the version that the implementation
  under test implements:
  - `pcore_version` is the version itself, e.g. `{"major": 1, "minor": 9, "patch": 9}`.
  - `pcore_version_offset` is the distance to the implemented version: the test sets
    each number of `pcore_version` to the number of the implemented version plus the
    listed number. `{"major": 0, "minor": 1, "patch": 0}` is the next minor version, for
    an implementation of version 2.3.0 this is 2.4.0. The numbers are never negative.

  With neither of them the input has no `pcore_version`. An input that only lists a
  `timezone_offset_min` has metadata without versions. Tests with a fixed version of
  major version 2, e.g. 2.1.0, are tests for implementations of major version 2.
- The `metadata.min_reader_version` of the input is given in the same two ways, as
  `min_reader_version` or as `min_reader_version_offset`. With neither of them the input
  has no `min_reader_version`.
- The rules for finite double values have no test case, because JSON cannot represent
  `NaN` and `Infinity`. Implementations should cover these rules with their own tests.

### 64-bit integers

All integers are JSON numbers, including the limits of `int64`, e.g.
`-9223372036854775808`. Each field always has the same JSON type in all test cases; the
only exception is `null` for a version that must not be set (see [Data tests](#data-tests)
and [File tests](#file-tests)).

Integers outside of ±(2^53 − 1) (= ±9007199254740991) occur in a few validation tests.
They must be read exactly as 64-bit integers. Typed decoders usually do this when the
target type is a 64-bit integer (e.g. `Int64` in Swift, `Long` in Kotlin/Java). Parsers
that read every number as a double, such as `JSON.parse` in JavaScript, round these
values and need a parser that supports big integers.
