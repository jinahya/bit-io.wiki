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
| byte array | `new ByteArrayReader.Signed8(lengthSize)` / `new ByteArrayWriter.Signed8(lengthSize)` | length-prefixed `byte[]` of full 8-bit elements |
| byte array (sub-byte elements) | `new ByteArrayReader.Signed(lengthSize, elementSize)` / `.Unsigned(...)` / `.Unsigned7(lengthSize)`, and the same nested classes of `ByteArrayWriter` | length-prefixed `byte[]`; each element is `elementSize` bits |
| string | `new StringReader(lengthSize, charsetName)` / `new StringWriter(lengthSize, charsetName)` | length-prefixed bytes, decoded/encoded in a named charset |
| ASCII string | `StringReader.ofAscii(lengthSize)` / `StringWriter.ofAscii(lengthSize)` | 7-bit (`Byte.SIZE - 1`) elements for US-ASCII text; non-ASCII characters become `'?'` |
| strict ASCII string | `StringReader.ofAscii(lengthSize)` / `StringWriter.ofAsciiStrict(lengthSize)` | same wire format; the writer rejects non-ASCII characters |
| nullable | `BitReaders.nullable(reader)` / `BitWriters.nullable(writer)` | wraps another reader/writer and prefixes a 1-bit presence flag |
| value filter | extend `FilterBitReader<T, U>` / `FilterBitWriter<T, U>` | maps values before/after delegating to another reader/writer |

`lengthSize` is the number of bits used to store the length prefix — it bounds the maximum length (`2^lengthSize - 1`). Choose it to fit your data.

For full 8-bit byte arrays, use `Signed8` (signed elements of 8 bits). The unsigned variants are for sub-byte unsigned elements and accept element sizes `1` through `7`; `Unsigned7` is the 7-bit shorthand. All of them are nested classes of `ByteArrayReader` / `ByteArrayWriter`, which you can also construct directly with `(lengthSize, elementUnsigned, elementSize)`.

### Byte array

```java
final BitWriter<byte[]> writer = new ByteArrayWriter.Signed8(16); // up to 65535 bytes, 8-bit elements
output.writeObject(writer, payload);
output.align(1);

final BitReader<byte[]> reader = new ByteArrayReader.Signed8(16);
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

> **Imports:** `com.github.jinahya.bit.io.StringReader` / `StringWriter` share their simple names with `java.io.StringReader` / `java.io.StringWriter`. If you import both packages with wildcards (`com.github.jinahya.bit.io.*` and `java.io.*`), the names are ambiguous and won't compile; import the bit-io classes explicitly.

### ASCII strings

For ASCII text, the `ofAscii(lengthSize)` variants pack each character into 7 bits instead of 8.

`StringWriter.ofAscii(lengthSize)` encodes with `String.getBytes(US-ASCII)`, which **silently replaces** every character that can't be mapped to ASCII — including an unpaired surrogate — with `'?'`. `"é"` is read back as `"?"`, indistinguishable from a literal question mark.

When that substitution would hide a bug, use `StringWriter.ofAsciiStrict(lengthSize)`. It writes exactly the same bits as `ofAscii` for ASCII input (so `StringReader.ofAscii` reads it), but throws `IllegalArgumentException` — naming the offending character and its index — **before writing any bits** when the value contains a character above `U+007F`:

```java
final BitWriter<String> writer = StringWriter.ofAsciiStrict(8);
output.writeObject(writer, "ASCII only");   // ok
output.writeObject(writer, "caf\u00e9");     // IllegalArgumentException, nothing written
```

### Nullable values

Wrap any reader/writer to make it tolerate `null`. A single leading bit records presence; when the flag says "null", no payload bits follow.

```java
final BitWriter<String> writer =
        BitWriters.nullable(new StringWriter(16, "UTF-8"));
output.writeObject(writer, maybeNull); // works whether or not maybeNull == null
output.align(1);

final BitReader<String> reader =
        BitReaders.nullable(new StringReader(16, "UTF-8"));
final String back = input.readObject(reader); // may be null
```

### Filtering values

`FilterBitReader<T, U>` and `FilterBitWriter<T, U>` are skeletal wrappers for mapping values around another reader/writer. Override `apply(...)` to convert the delegated value.

```java
final BitReader<String> reader =
        new FilterBitReader<String, Integer>(new BitReader<Integer>() {
            @Override
            public Integer read(final BitInput input) throws java.io.IOException {
                return input.readUnsignedInt(3);
            }
        }) {
            @Override
            protected String apply(final Integer value) {
                return "[" + value + "]";
            }
        };
```

For a no-op wrapper, use `FilterBitReaders.identity(delegate)` / `FilterBitWriters.identity(delegate)`.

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
        output.writeUnsignedInt(12, value.x);
        output.writeUnsignedInt(12, value.y);
    }
}

// reader: same two fields, same sizes, same order
final class PointReader implements BitReader<Point> {
    @Override
    public Point read(final BitInput input) throws java.io.IOException {
        final int x = input.readUnsignedInt(12);
        final int y = input.readUnsignedInt(12);
        return new Point(x, y);
    }
}
```

```java
output.writeObject(new PointWriter(), new Point(100, 200));
output.align(1);

final Point p = input.readObject(new PointReader());
```

Because readers and writers are just objects, you can nest them (a writer for a list can delegate to an element writer, optionally wrapped with `BitWriters.nullable(...)`) to build up arbitrarily structured encodings.

## Miscellaneous codecs

The `com.github.jinahya.bit.io.miscellaneous` subpackages provide ready-made readers and writers for publicly specified binary encodings, grouped by publisher: LEB128 (`w3c`), Exp-Golomb, ASN.1, and JPEG-LS Golomb values (`itu`), CBOR, HPACK/QPACK prefix integers, FLAC Rice values, and RFC 9562 UUID bytes (`ietf`), IEEE 754 decimals (`ieee`), BSON `Decimal128` (`mongodb`), the SQLite varint (`sqlite`), and SQL Server `hierarchyid` (`microsoft`).

```java
import com.github.jinahya.bit.io.miscellaneous.itu.ExpGolombUE;
import com.github.jinahya.bit.io.miscellaneous.w3c.Leb128Reader;
import com.github.jinahya.bit.io.miscellaneous.w3c.Leb128Writer;

output.writeLong(Leb128Writer.UNSIGNED, 624485L);
output.writeLong(ExpGolombUE.INSTANCE, 42L);
output.align(1);

final long a = input.readLong(Leb128Reader.UNSIGNED);
final long b = input.readLong(ExpGolombUE.INSTANCE);
```

See [[Miscellaneous Codecs]] for the full list and usage notes.

## See also

- [[Value Types]] — the primitive methods you'll call inside your readers/writers.
- [[Alignment]] — remember to `align(1)` after the final `writeObject`.
