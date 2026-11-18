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
| string | `new StringReader(lengthSize, charset)` / `new StringWriter(lengthSize, charset)` | length-prefixed bytes, decoded/encoded in a `java.nio.charset.Charset` |
| ASCII string | `StringReader.ofAscii(lengthSize)` / `StringWriter.ofAscii(lengthSize)` | 7-bit (`Byte.SIZE - 1`) elements for US-ASCII text; non-ASCII characters become `'?'` |
| compressed Unicode string | `StringReader.ofCompressedUnicode(lengthSize)` / `StringWriter.ofCompressedUnicode(lengthSize)` | any text; a 2-bit block type plus UTF-8's payload bits per code point (9/13/18/23 bits) |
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
final BitWriter<String> writer = new StringWriter(16, StandardCharsets.UTF_8);
output.writeObject(writer, "héllo");
output.align(1);

final BitReader<String> reader = new StringReader(16, StandardCharsets.UTF_8);
final String back = input.readObject(reader);
```

> **Charset names are deprecated.** Since 5.1, the constructors take a `Charset`. The old `(int, String charsetName)` constructors are `@Deprecated(forRemoval = true)`: they still work, and resolve the name with `Charset.forName`, but they will be removed in a future version. Replace `new StringWriter(16, "UTF-8")` with `new StringWriter(16, StandardCharsets.UTF_8)`, or `Charset.forName(name)` for other charsets.

> **Imports:** `com.github.jinahya.bit.io.StringReader` / `StringWriter` share their simple names with `java.io.StringReader` / `java.io.StringWriter`. If you import both packages with wildcards (`com.github.jinahya.bit.io.*` and `java.io.*`), the names are ambiguous and won't compile; import the bit-io classes explicitly.

### ASCII strings

For ASCII text, `StringReader.ofAscii(lengthSize)` / `StringWriter.ofAscii(lengthSize)` pack each character into 7 bits instead of 8.

The value **must consist of US-ASCII characters** (`U+0000`–`U+007F`); making sure of that is the caller's responsibility. The writer encodes with `String.getBytes(US-ASCII)`, which **silently replaces** every other character — including an unpaired surrogate — with `'?'`. `"é"` is read back as `"?"`, indistinguishable from a literal question mark, and no reader can detect it afterwards. Validate the text before writing it if it might not be ASCII, or use one of the codecs below.

### Compressed Unicode strings

For text that may contain any character, `StringReader.ofCompressedUnicode(lengthSize)` / `StringWriter.ofCompressedUnicode(lengthSize)` store each code point as a 2-bit block type followed by UTF-8's payload bits, without UTF-8's marker bits. The length prefix counts code points.

| Code points | ofAscii | ofCompressedUnicode | UTF-8 (`new StringWriter(n, StandardCharsets.UTF_8)`) |
|-------------|---------|---------------------|------------------------------------------------------|
| `U+0000`–`U+007F` | **7** | 9 | 8 |
| `U+0080`–`U+07FF` | — | **13** | 16 |
| `U+0800`–`U+FFFF` | — | **18** | 24 |
| `U+10000`–`U+10FFFF` | — | **23** | 32 |

(bits per character)

```java
final BitWriter<String> writer = StringWriter.ofCompressedUnicode(8);
output.writeObject(writer, "caf\u00e9 \ud55c\uae00");
output.align(1);

final String back = input.readObject(StringReader.ofCompressedUnicode(8));
```

The format is specific to bit-io: it is neither UTF-8 nor compatible with `ofAscii` (each character carries the extra 2-bit type). Choose by content: `ofAscii` for text that is ASCII by contract, `ofCompressedUnicode` for non-ASCII-heavy text inside your own bit format, and plain UTF-8 for mostly-ASCII text or bytes other systems must read. Writing rejects a value with an unpaired surrogate with `IllegalArgumentException` before writing any bits.

### Nullable values

Wrap any reader/writer to make it tolerate `null`. A single leading bit records presence; when the flag says "null", no payload bits follow.

```java
final BitWriter<String> writer =
        BitWriters.nullable(new StringWriter(16, StandardCharsets.UTF_8));
output.writeObject(writer, maybeNull); // works whether or not maybeNull == null
output.align(1);

final BitReader<String> reader =
        BitReaders.nullable(new StringReader(16, StandardCharsets.UTF_8));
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

For a no-op wrapper, use `FilterBitReaders.identity(delegate)` / `FilterBitWriters.identity(delegate)`. To map values with a function instead of a subclass, use `FilterBitReaders.mapping(delegate, mapper)` / `FilterBitWriters.mapping(delegate, mapper)`; mappings compose by nesting:

```java
final BitReader<String> reader =
        FilterBitReaders.mapping(FilterBitReaders.mapping(input -> input.readUnsignedInt(3), v -> v + 4), String::valueOf);
final BitWriter<String> writer = FilterBitWriters.mapping(new StringWriter(8, StandardCharsets.UTF_8), String::trim);
```

## Writing your own `BitReader` / `BitWriter`

Implement the two interfaces — as lambdas for a single field, or as **named classes** when there are several. Encode each field with the primitive bit methods; the reader mirrors the writer field-for-field.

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
