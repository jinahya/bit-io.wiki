# Miscellaneous Codecs

The `com.github.jinahya.bit.io.miscellaneous` package contains reusable codecs implemented as `BitReader<T>` and/or `BitWriter<T>`. They are value-level helpers: you still decide where they appear in your format, and you still align the stream when your surrounding format requires it.

Import them explicitly when needed:

```java
import com.github.jinahya.bit.io.miscellaneous.*;
```

## Available codecs

| Encoding | Class | Value type | Notes |
|----------|-------|------------|-------|
| unsigned LEB128 | `Leb128Reader.UNSIGNED` / `Leb128Writer.UNSIGNED` | `Long` | accepts non-negative values representable as `long` |
| signed LEB128 | `Leb128Reader.SIGNED` / `Leb128Writer.SIGNED` | `Long` | two's-complement signed LEB128 |
| unsigned Exp-Golomb `ue(v)` | `ExpGolombUE.INSTANCE` | `Long` | non-negative values up to `Long.MAX_VALUE` |
| signed Exp-Golomb `se(v)` | `ExpGolombSE.INSTANCE` | `Long` | signed range is limited by the non-negative `codeNum` carrier |
| ASN.1 BER definite length | `Asn1BerLength.INSTANCE` | `Long` | BER indefinite length is handled by dedicated methods |
| ASN.1 DER definite length | `Asn1DerLength.INSTANCE` | `Long` | rejects indefinite and non-minimal forms on read |
| FLAC-style Rice residual | `RiceFLAC.of(parameter)` | `Long` | encodes one signed residual value; parameter `0`-`62` |
| JPEG-LS-style Golomb error | `GolombJPEGLS.of(parameter)` | `Long` | encodes one signed error value; parameter `0`-`62` |
| RFC 9562 UUID bytes | `UuidRfc9562Bytes.INSTANCE` | `byte[]` | canonical 16-octet UUID byte order |

## LEB128

```java
output.writeObject(Leb128Writer.UNSIGNED, 624485L);
output.writeObject(Leb128Writer.SIGNED, -12345L);
output.align(1);

final long unsigned = input.readObject(Leb128Reader.UNSIGNED).longValue();
final long signed = input.readObject(Leb128Reader.SIGNED).longValue();
```

Unsigned LEB128 rejects negative values on write. On read, values that do not fit in the supported `long` range fail with `IOException`.

## Exp-Golomb

```java
output.writeObject(ExpGolombUE.INSTANCE, 42L);
output.writeObject(ExpGolombSE.INSTANCE, -7L);
output.align(1);

final long ue = input.readObject(ExpGolombUE.INSTANCE).longValue();
final long se = input.readObject(ExpGolombSE.INSTANCE).longValue();
```

`ExpGolombUE` accepts non-negative values. `ExpGolombSE` supports the signed range that can be represented while keeping the underlying `codeNum` in a non-negative `long`: `-4611686018427387903` through `4611686018427387904`.

## ASN.1 lengths

```java
output.writeObject(Asn1DerLength.INSTANCE, 128L);
output.align(1);

final long length = input.readObject(Asn1DerLength.INSTANCE).longValue();
```

`Asn1BerLength.INSTANCE` and `Asn1DerLength.INSTANCE` both read and write definite lengths as `Long` values. DER uses the shortest definite form and rejects indefinite or non-minimal encodings.

BER indefinite length is a marker, not a non-negative length value, so it is exposed separately:

```java
Asn1BerLength.INSTANCE.writeIndefinite(output); // writes 0x80
Asn1BerLength.INSTANCE.readIndefinite(input);   // verifies 0x80
```

## Rice/Golomb values

```java
final BitWriter<Long> flacResidual = RiceFLAC.of(4);
final BitReader<Long> flacResidualReader = RiceFLAC.of(4);

output.writeObject(flacResidual, -3L);
output.align(1);

final long residual = input.readObject(flacResidualReader).longValue();
```

`RiceFLAC` and `GolombJPEGLS` encode one signed value for the supplied parameter. They do not implement full FLAC or JPEG-LS streams; container headers, predictors, context modeling, partitioning, and other format-level rules remain your responsibility.

## UUID bytes

```java
final byte[] uuid = new byte[UuidRfc9562Bytes.LENGTH]; // 16 bytes
output.writeObject(UuidRfc9562Bytes.INSTANCE, uuid);
output.align(1);

final byte[] decoded = input.readObject(UuidRfc9562Bytes.INSTANCE);
```

The UUID codec uses `byte[]` rather than `java.util.UUID`, so it remains usable with the library's older runtime targets.

## Alignment

These codecs write exactly the bits required by their encodings. Some encodings are byte-oriented, while Exp-Golomb and Rice/Golomb values can end mid-byte. As with all bit-io usage, call `align(...)` only where your surrounding format requires padding or where you need to flush the final partial byte.
