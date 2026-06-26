# Objects, Strings & Byte Arrays

Anything that isn't a primitive is read and written through a **`BitReader<T>` / `BitWriter<T>`** pair:

```java
<T> T    readObject(BitReader<? extends T> reader);
<T> void writeObject(BitWriter<? super T> writer, T value);
```

A `BitReader<T>` knows how to decode one `T` from a `BitInput`; a `BitWriter<T>` knows how to encode one `T` to a `BitOutput`. They are plain interfaces, so you can implement your own and compose them.

## Built-in implementations

| Kind | Reader / Writer | Notes |
|------|-----------------|-------|
| byte array | `ByteArrayReader.ofSigned(lengthSize, elementSize)` / `ofUnsigned(...)`, and `ByteArrayWriter.ofSigned/ofUnsigned(...)` | length-prefixed `byte[]`; each element is `elementSize` bits |
| string | `new StringReader(lengthSize, charsetName)` / `new StringWriter(lengthSize, charsetName)` | length-prefixed bytes, decoded/encoded in a named charset |
| ASCII string | `StringReader.ofAscii(lengthSize)` / `StringWriter.ofAscii(lengthSize)` | compressed 7-bit (`Byte.SIZE - 1`) elements |
| nullable | `FilterBitReader.nullable(reader)` / `FilterBitWriter.nullable(writer)` | wraps another reader/writer and prefixes a 1-bit null flag |

`lengthSize` is the number of bits used to store the length prefix — it bounds the maximum length (`2^lengthSize - 1`). Choose it to fit your data.

For full 8-bit byte arrays, use the signed byte-array reader/writer. The unsigned byte-array variants are for sub-byte unsigned elements and accept element sizes `1` through `7`.

### Byte array

```java
final BitWriter<byte[]> writer = ByteArrayWriter.ofSigned(16, 8); // up to 65535 bytes, 8-bit elements
output.writeObject(writer, payload);
output.align(1);

final BitReader<byte[]> reader = ByteArrayReader.ofSigned(16, 8);
final byte[] back = input.readObject(reader);
```

### String

```java
final BitWriter<String> writer = new StringWriter(16, "UTF-8");
output.writeObject(writer, "héllo");
output.align(1);

final BitReader<String> reader = new StringReader(16, "UTF-8");
final String back = input.readObject(reader);
```

For text known to be ASCII, the `ofAscii(lengthSize)` variants pack each character into 7 bits instead of 8.

### Nullable values

Wrap any reader/writer to make it tolerate `null`. A single leading bit records presence; when the flag says "null", no payload bits follow.

```java
final BitWriter<String> writer =
        FilterBitWriter.nullable(new StringWriter(16, "UTF-8"));
output.writeObject(writer, maybeNull); // works whether or not maybeNull == null
output.align(1);

final BitReader<String> reader =
        FilterBitReader.nullable(new StringReader(16, "UTF-8"));
final String back = input.readObject(reader); // may be null
```

## Writing your own `BitReader` / `BitWriter`

Implement the two interfaces as **named classes** (the library targets Java 1.6, so no lambdas). Encode each field with the primitive bit methods; the reader mirrors the writer field-for-field.

```java
// domain type
final class Point {
    final int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}

// writer: two 12-bit unsigned ints
final class PointWriter implements BitWriter<Point> {
    @Override
    public void write(final BitOutput output, final Point value) throws java.io.IOException {
        output.writeInt(true, 12, value.x);
        output.writeInt(true, 12, value.y);
    }
}

// reader: same two fields, same sizes, same order
final class PointReader implements BitReader<Point> {
    @Override
    public Point read(final BitInput input) throws java.io.IOException {
        final int x = input.readInt(true, 12);
        final int y = input.readInt(true, 12);
        return new Point(x, y);
    }
}
```

```java
output.writeObject(new PointWriter(), new Point(100, 200));
output.align(1);

final Point p = input.readObject(new PointReader());
```

Because readers and writers are just objects, you can nest them (a writer for a list can delegate to an element writer, optionally wrapped with `nullable`) to build up arbitrarily structured encodings.

## Miscellaneous codecs

The `com.github.jinahya.bit.io.miscellaneous` package provides ready-made `BitReader`/`BitWriter` implementations for common binary encodings, including LEB128, Exp-Golomb, ASN.1 BER/DER lengths, FLAC/JPEG-LS-style Rice/Golomb values, and RFC 9562 UUID bytes.

```java
output.writeObject(Leb128Writer.UNSIGNED, 624485L);
output.writeObject(ExpGolombUE.INSTANCE, 42L);
output.align(1);

final long a = input.readObject(Leb128Reader.UNSIGNED).longValue();
final long b = input.readObject(ExpGolombUE.INSTANCE).longValue();
```

See [[Miscellaneous Codecs]] for the full list and usage notes.

## See also

- [[Value Types]] — the primitive methods you'll call inside your readers/writers.
- [[Alignment]] — remember to `align(1)` after the final `writeObject`.
