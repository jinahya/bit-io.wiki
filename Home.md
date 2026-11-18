# bit-io

**bit-io** is a small zero-dependency Java library for reading and writing values that are *not* aligned to octet (8-bit) boundaries — for example a `1`-bit `boolean`, a `6`-bit unsigned `int`, or a `47`-bit signed `long`. It lets you pack data structures down to the exact number of bits each field needs, which is useful for binary file formats, network protocols, codecs, and compression work.

```java
final BitOutput output = new DefaultBitOutput(new StreamByteOutput(out));
output.writeBoolean(true);          // 1 bit
output.writeUnsignedInt(6, 42);     // 6-bit unsigned int
output.writeLong(47, -1L);          // 47-bit signed long
output.align(1);                    // flush the trailing partial byte
```

- **Maven Central:** [`io.github.jinahya:bit-io`](https://central.sonatype.com/artifact/io.github.jinahya/bit-io)
- **License:** Apache License 2.0
- **Minimum runtime:** Java **1.6**
- **Legacy JVM artifacts:** `retrotranslated13` and `retrotranslated14` classifiers
- **Javadoc:** https://javadoc.io/doc/io.github.jinahya/bit-io
- **Java 8+ flavored rewrite:** [bit-io2](https://github.com/jinahya/bit-io2)

## Documentation

| Page | What it covers |
|------|----------------|
| [[Getting Started]] | Add the dependency and write your first bits. |
| [[Concepts]] | The two-layer model: byte sources/sinks vs. the bit layer. |
| [[Value Types]] | Every primitive type, its valid bit-size range, and signed/unsigned rules. |
| [[Reading]] | Building a `ByteInput`, a `BitInput`, and reading values. |
| [[Writing]] | Building a `ByteOutput`, a `BitOutput`, and writing values (incl. flushing). |
| [[Alignment]] | `align(int)` — discarding/padding to a byte boundary, and why it matters. |
| [[Objects]] | Reading/writing arbitrary types with `BitReader`/`BitWriter` and the built-ins. |
| [[Miscellaneous Codecs]] | Ready-made codecs, by publisher: LEB128, Exp-Golomb, ASN.1, CBOR, HPACK/QPACK prefix integers, Rice/Golomb values, UUID bytes, IEEE 754 decimals, BSON `Decimal128`, SQLite varints, and SQL Server `hierarchyid`. |
| [[FAQ]] | Common pitfalls and gotchas. |
| [[Building]] | Building and testing bit-io itself: JDK, Maven profiles, CI. |

> **A note on Java 1.6:** the library targets Java 1.6, so `BitReader`/`BitWriter` implementations in these examples are written as **named classes**, not lambdas. If you are on Java 8+, consider [bit-io2](https://github.com/jinahya/bit-io2).
