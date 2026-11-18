# Miscellaneous Codecs

The `com.github.jinahya.bit.io.miscellaneous` packages contain reusable codecs for publicly specified binary encodings, implemented as `BitReader<T>` / `BitWriter<T>` or primitive pairs such as `LongBitReader` / `LongBitWriter`. They are value-level helpers: you still decide where they appear in your format, and you still align the stream where your surrounding format requires it.

## Packages

Codecs are grouped in subpackages named after the body that publishes their specification:

| Package | Publisher | Codecs |
|---------|-----------|--------|
| `miscellaneous.itu` | ITU-T | ASN.1 BER/DER (X.690), Exp-Golomb (H.264 / H.265), JPEG-LS Golomb (T.87) |
| `miscellaneous.ietf` | IETF | CBOR (RFC 8949), HPACK/QPACK prefix integers (RFC 7541 / RFC 9204), FLAC Rice residuals (RFC 9639), UUID bytes (RFC 9562) |
| `miscellaneous.w3c` | W3C | LEB128 (WebAssembly Core Specification) |
| `miscellaneous.ieee` | IEEE | IEEE 754 decimal32 / decimal64 / decimal128 with Densely Packed Decimal coefficients |
| `miscellaneous.mongodb` | MongoDB | BSON `Decimal128` |
| `miscellaneous.sqlite` | SQLite | SQLite file-format varint |
| `miscellaneous.microsoft` | Microsoft | SQL Server `hierarchyid` ([MS-SSCLRT]) |

Import the ones you need, for example:

```java
import com.github.jinahya.bit.io.miscellaneous.itu.ExpGolombUE;
import com.github.jinahya.bit.io.miscellaneous.w3c.Leb128Writer;
```

> **Moved after 4.2.0.** The ITU-T, IETF, and W3C codecs used to live directly in `com.github.jinahya.bit.io.miscellaneous`. Those class names still exist there as **deprecated aliases** that delegate to the relocated classes, so code written for 4.2.0 keeps compiling; switch your imports to the subpackages, as the aliases will be removed in the next major version.

## Available codecs

| Encoding | Class | Value type | Notes |
|----------|-------|------------|-------|
| unsigned LEB128 | `w3c.Leb128Reader.UNSIGNED` / `w3c.Leb128Writer.UNSIGNED` | `long` | non-negative values representable as `long` |
| signed LEB128 | `w3c.Leb128Reader.SIGNED` / `w3c.Leb128Writer.SIGNED` | `long` | two's-complement signed LEB128 |
| unsigned Exp-Golomb `ue(v)` | `itu.ExpGolombUE.INSTANCE` | `long` | non-negative values up to `Long.MAX_VALUE` |
| signed Exp-Golomb `se(v)` | `itu.ExpGolombSE.INSTANCE` | `long` | signed range is limited by the non-negative `codeNum` carrier |
| ASN.1 BER boolean | `itu.Asn1BerBoolean.INSTANCE` | `boolean` | any non-zero content octet reads as true |
| ASN.1 DER boolean | `itu.Asn1DerBoolean.INSTANCE` | `boolean` | DER false/true content octets |
| ASN.1 BER definite length | `itu.Asn1BerLength.INSTANCE` | `long` | BER indefinite length is handled by dedicated methods |
| ASN.1 DER definite length | `itu.Asn1DerLength.INSTANCE` | `long` | rejects indefinite and non-minimal forms on read |
| ASN.1 BER integer content | `itu.Asn1BerInteger.INSTANCE` | `BigInteger` | length-prefixed INTEGER content octets |
| ASN.1 DER integer content | `itu.Asn1DerInteger.INSTANCE` | `BigInteger` | rejects non-minimal INTEGER content on read |
| ASN.1 OBJECT IDENTIFIER content | `itu.Asn1Oid.INSTANCE` | `long[]` | length-prefixed OID content octets |
| ASN.1 base-128 tag number | `itu.Asn1Base128TagNumber.INSTANCE` | `long` | high-tag-number base-128 value |
| ASN.1 OID subidentifier | `itu.Asn1OidSubidentifier.INSTANCE` | `long` | one base-128 OID subidentifier |
| JPEG-LS-style Golomb error | `itu.GolombJPEGLS.of(parameter)` | `long` | encodes one signed error value; parameter `0`–`62` |
| CBOR integer | `ietf.CborGenericInt.INSTANCE` | `long` | accepts any definite integer width |
| CBOR deterministic integer | `ietf.CborDeterministicInt.INSTANCE` | `long` | reads shortest-form integer encodings |
| CBOR simple value | `ietf.CborSimpleValue.INSTANCE` | `int` | excludes floats and the break stop code |
| HPACK/QPACK prefix integer | `ietf.HpackPrefixInteger.of(prefixSize)` | `long` | `prefixSize` is `1`–`8`; enclosing representation bits are caller-managed |
| FLAC-style Rice residual | `ietf.RiceFLAC.of(parameter)` | `long` | encodes one signed residual value; parameter `0`–`62` |
| RFC 9562 UUID bytes | `ietf.UuidRfc9562Bytes.INSTANCE` | `byte[]` | canonical 16-octet UUID byte order |
| IEEE 754 decimal, DPD | `ieee.Decimal32Dpd` / `Decimal64Dpd` / `Decimal128Dpd` `.INSTANCE` | `ieee.Decimal` | 32 / 64 / 128 bits; 7 / 16 / 34 digits |
| BSON `Decimal128` | `mongodb.BsonDecimal128.INSTANCE` | `ieee.Decimal` | BID coefficient, 16 bytes little-endian |
| SQLite varint | `sqlite.SqliteVarint.INSTANCE` | `long` | 1–9 bytes, big-endian, 64-bit two's complement |
| SQL Server `hierarchyid` | `microsoft.Hierarchyid` | (value type) | converts whole binary strings; see below |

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

`Asn1BerLength.INSTANCE` and `Asn1DerLength.INSTANCE` both read and write definite lengths. DER uses the shortest definite form and rejects indefinite or non-minimal encodings.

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

`RiceFLAC` (IETF) and `GolombJPEGLS` (ITU-T) encode one signed value for the supplied parameter. They do not implement full FLAC or JPEG-LS streams; container headers, predictors, context modeling, partitioning, and other format-level rules remain your responsibility.

## UUID bytes

```java
final byte[] uuid = new byte[UuidRfc9562Bytes.LENGTH]; // 16 bytes
output.writeObject(UuidRfc9562Bytes.INSTANCE, uuid);
output.align(1);

final byte[] decoded = input.readObject(UuidRfc9562Bytes.INSTANCE);
```

The UUID codec uses `byte[]` rather than `java.util.UUID`, so it remains usable with the library's older runtime targets.

## Decimal floating point

`ieee.Decimal` is the value both decimal families use. Unlike `BigDecimal`, it keeps everything an encoding can hold: the exponent of each finite value (so `1.0` and `1.00` differ), negative zero, `±Infinity`, and quiet or signaling NaNs with a payload. `Decimal.parse(String)` and `toString()` follow the [General Decimal Arithmetic](https://speleotrove.com/decimal/daconvs.html) numeric-string rules, and `Decimal.valueOf(BigDecimal)` / `toBigDecimal()` convert finite values.

```java
final Decimal price = Decimal.parse("-7.50");               // coefficient 750, exponent -2
output.writeObject(Decimal64Dpd.INSTANCE, price);           // 64 bits
output.writeObject(Decimal32Dpd.INSTANCE, Decimal.parse("-sNaN12"));
output.align(1);

final Decimal back = input.readObject(Decimal64Dpd.INSTANCE);   // -7.50
final Decimal nan = input.readObject(Decimal32Dpd.INSTANCE);    // -sNaN12
```

| Codec | Bits | Digits | Exponent range |
|-------|------|--------|----------------|
| `ieee.Decimal32Dpd` | 32 | 7 | `-101` – `90` |
| `ieee.Decimal64Dpd` | 64 | 16 | `-398` – `369` |
| `ieee.Decimal128Dpd` | 128 | 34 | `-6176` – `6111` |
| `mongodb.BsonDecimal128` | 128 (16 bytes, little-endian) | 34 | `-6176` – `6111` |

The `ieee` codecs store the coefficient in Densely Packed Decimal (three digits per 10-bit declet), as specified by the [Decimal Arithmetic Encodings](https://speleotrove.com/decimal/dbspec.html). `BsonDecimal128` stores it as a binary integer (BID), little-endian, as the [BSON Decimal128 specification](https://github.com/mongodb/specifications/blob/master/source/bson-decimal128/decimal128.md) requires.

These are codecs, not arithmetic: **writing never rounds or clamps.** A value with too many digits, an exponent out of range, or an oversized NaN payload throws `IllegalArgumentException`. Reading accepts every encoding — non-canonical DPD declets read as their values, and a non-canonical BID coefficient reads as zero, as IEEE 754 specifies — and writing always produces the canonical form.

> BSON's own string form of every NaN is just `"NaN"`; a `Decimal` read by `BsonDecimal128` still tells you the sign, whether it is signaling, and its payload.

## SQLite varint

```java
output.writeLong(SqliteVarint.INSTANCE, 2287L);  // 0x91 0x6F
output.writeLong(SqliteVarint.INSTANCE, -1L);    // nine bytes of 0xFF
output.align(1);

final long a = input.readLong(SqliteVarint.INSTANCE);
final long b = input.readLong(SqliteVarint.INSTANCE);
```

The [SQLite varint](https://www.sqlite.org/fileformat2.html#varint) is 1 to 9 bytes, big-endian: each of the first eight bytes holds 7 bits with a continuation bit, and a ninth byte holds a full 8 bits. Writing produces the shortest form; any value with a non-zero top byte — every negative value included — takes nine bytes. Unlike LEB128, the order is big-endian, and the ninth byte has no continuation bit.

## SQL Server `hierarchyid`

`microsoft.Hierarchyid` is a value type for SQL Server's `hierarchyid`, encoded as [MS-SSCLRT] section 2.2 specifies: each integer of a node label is a variable-length prefix, an offset with fixed anti-ambiguity bits, and a 1-bit flag, padded to a whole byte.

```java
final Hierarchyid node = Hierarchyid.parse("/1/-2.18/");
final byte[] bytes = node.getBytes();          // 0x59 0xFB 0x05 0x40, as SQL Server stores it
final Hierarchyid back = Hierarchyid.decode(bytes);

back.getLevel();                                // 2
back.getAncestor(1);                            // /1/
back.isDescendantOf(Hierarchyid.parse("/1/"));  // true
```

A `hierarchyid` binary string has no length of its own — its end is the end of the `varbinary` — so this class converts whole byte arrays rather than reading from a bit stream. Instances compare in SQL Server's depth-first order. Malformed binary forms throw `IllegalArgumentException`.

## Test vectors

Each codec is tested against vectors from its specification. Some reference suites can't be redistributed with the project — the [General Decimal Arithmetic testcases](https://speleotrove.com/decimal/dectest.html) and the [BSON Corpus](https://github.com/mongodb/specifications/tree/master/source/bson-corpus) — so their full runs download them and only run with `-Plive-sources`; see [[Building]].

## Alignment

These codecs write exactly the bits required by their encodings. Some encodings are byte-oriented, while Exp-Golomb and Rice/Golomb values can end mid-byte. As with all bit-io usage, call `align(...)` only where your surrounding format requires padding or where you need to flush the final partial byte.

[MS-SSCLRT]: https://learn.microsoft.com/en-us/openspecs/sql_server_protocols/ms-ssclrt/77460aa9-8c2f-4449-a65e-1d649ebd77fa
