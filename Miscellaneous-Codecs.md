# Miscellaneous Codecs

The `com.github.jinahya.bit.io.miscellaneous` package contains reusable codecs implemented as `BitReader<T>` / `BitWriter<T>` or primitive reader/writer pairs such as `LongBitReader` / `LongBitWriter`. They are value-level helpers: you still decide where they appear in your format, and you still align the stream when your surrounding format requires it.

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
| ASN.1 BER boolean | `Asn1BerBoolean.INSTANCE` | `boolean` | any non-zero content octet reads as true |
| ASN.1 DER boolean | `Asn1DerBoolean.INSTANCE` | `boolean` | DER false/true content octets |
| ASN.1 BER definite length | `Asn1BerLength.INSTANCE` | `Long` | BER indefinite length is handled by dedicated methods |
| ASN.1 DER definite length | `Asn1DerLength.INSTANCE` | `Long` | rejects indefinite and non-minimal forms on read |
| ASN.1 BER integer content | `Asn1BerInteger.INSTANCE` | `BigInteger` | length-prefixed INTEGER content octets |
| ASN.1 DER integer content | `Asn1DerInteger.INSTANCE` | `BigInteger` | rejects non-minimal INTEGER content on read |
| ASN.1 OBJECT IDENTIFIER content | `Asn1Oid.INSTANCE` | `long[]` | length-prefixed OID content octets |
| ASN.1 base-128 tag number | `Asn1Base128TagNumber.INSTANCE` | `long` | high-tag-number base-128 value |
| ASN.1 OID subidentifier | `Asn1OidSubidentifier.INSTANCE` | `long` | one base-128 OID subidentifier |
| CBOR integer | `CborGenericInt.INSTANCE` | `long` | accepts any definite integer width |
| CBOR deterministic integer | `CborDeterministicInt.INSTANCE` | `long` | reads shortest-form integer encodings |
| CBOR simple value | `CborSimpleValue.INSTANCE` | `int` | excludes floats and the break stop code |
| HPACK/QPACK prefix integer | `HpackPrefixInteger.of(prefixSize)` | `long` | `prefixSize` is `1`-`8`; enclosing representation bits are caller-managed |
| FLAC-style Rice residual | `RiceFLAC.of(parameter)` | `Long` | encodes one signed residual value; parameter `0`-`62` |
| JPEG-LS-style Golomb error | `GolombJPEGLS.of(parameter)` | `Long` | encodes one signed error value; parameter `0`-`62` |
| RFC 9562 UUID bytes | `UuidRfc9562Bytes.INSTANCE` | `byte[]` | canonical 16-octet UUID byte order |

## LEB128

```java
output.writeLong(Leb128Writer.UNSIGNED, 624485L);
output.writeLong(Leb128Writer.SIGNED, -12345L);
output.align(1);

final long unsigned = input.readLong(Leb128Reader.UNSIGNED);
final long signed = input.readLong(Leb128Reader.SIGNED);
```

Unsigned LEB128 rejects negative values on write. On read, values that do not fit in the supported `long` range fail with `IOException`.

## Exp-Golomb

```java
output.writeLong(ExpGolombUE.INSTANCE, 42L);
output.writeLong(ExpGolombSE.INSTANCE, -7L);
output.align(1);

final long ue = input.readLong(ExpGolombUE.INSTANCE);
final long se = input.readLong(ExpGolombSE.INSTANCE);
```

`ExpGolombUE` accepts non-negative values. `ExpGolombSE` supports the signed range that can be represented while keeping the underlying `codeNum` in a non-negative `long`: `-4611686018427387903` through `4611686018427387904`.

## ASN.1

```java
output.writeLong(Asn1DerLength.INSTANCE, 128L);
output.align(1);

final long length = input.readLong(Asn1DerLength.INSTANCE);
```

`Asn1BerLength.INSTANCE` and `Asn1DerLength.INSTANCE` both read and write definite lengths as `Long` values. DER uses the shortest definite form and rejects indefinite or non-minimal encodings.

BER indefinite length is a marker, not a non-negative length value, so it is exposed separately:

```java
Asn1BerLength.writeBerIndefiniteLength(output); // writes 0x80
Asn1BerLength.readBerIndefiniteLength(input);   // verifies 0x80
```

ASN.1 boolean, integer, object-identifier, tag-number, and OID-subidentifier helpers are also available:

```java
output.writeBoolean(Asn1DerBoolean.INSTANCE, true);
output.writeObject(Asn1DerInteger.INSTANCE, java.math.BigInteger.valueOf(1234L));
output.writeObject(Asn1Oid.INSTANCE, new long[] {1L, 2L, 840L, 113549L});
output.writeLong(Asn1Base128TagNumber.INSTANCE, 31L);
output.align(1);

final boolean flag = input.readBoolean(Asn1DerBoolean.INSTANCE);
final java.math.BigInteger integer = input.readObject(Asn1DerInteger.INSTANCE);
final long[] oid = input.readObject(Asn1Oid.INSTANCE);
final long tag = input.readLong(Asn1Base128TagNumber.INSTANCE);
```

The ASN.1 integer and OID codecs operate on length-prefixed content octets, not complete TLV objects. You still write the tag and surrounding structure yourself when your format needs them.

## CBOR and HPACK/QPACK integers

```java
output.writeLong(CborDeterministicInt.INSTANCE, -24L);
output.writeInt(CborSimpleValue.INSTANCE, 20); // false
output.writeLong(HpackPrefixInteger.of(5), 1337L);
output.align(1);

final long cbor = input.readLong(CborDeterministicInt.INSTANCE);
final int simple = input.readInt(CborSimpleValue.INSTANCE);
final long prefixed = input.readLong(HpackPrefixInteger.of(5));
```

`CborGenericInt` accepts any definite-width CBOR integer form. `CborDeterministicInt` requires the shortest form when reading and writes the same shortest form. `HpackPrefixInteger` reads and writes only the integer representation; if the prefix shares an octet with flags or a type code, read or write those enclosing bits yourself before the prefix integer codec.

## Rice/Golomb values

```java
final LongBitWriter flacResidual = RiceFLAC.of(4);
final LongBitReader flacResidualReader = RiceFLAC.of(4);

output.writeLong(flacResidual, -3L);
output.align(1);

final long residual = input.readLong(flacResidualReader);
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
