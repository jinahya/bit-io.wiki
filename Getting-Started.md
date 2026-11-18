# Getting Started

## Requirements

- Java **1.6** or later at runtime.
- A build tool that can resolve dependencies from Maven Central.
- No runtime dependencies.

## Add the dependency

### Maven

```xml
<dependency>
    <groupId>io.github.jinahya</groupId>
    <artifactId>bit-io</artifactId>
    <version>${bit-io.version}</version>
</dependency>
```

### Gradle

```groovy
implementation "io.github.jinahya:bit-io:${bitIoVersion}"
```

> Check [Maven Central](https://central.sonatype.com/artifact/io.github.jinahya/bit-io) for the newest version.

### Legacy JVM classifiers

Retro-translated artifacts are also published for older JVMs:

```xml
<dependency>
    <groupId>io.github.jinahya</groupId>
    <artifactId>bit-io</artifactId>
    <version>${bit-io.version}</version>
    <classifier>retrotranslated13</classifier>
</dependency>
```

```xml
<dependency>
    <groupId>io.github.jinahya</groupId>
    <artifactId>bit-io</artifactId>
    <version>${bit-io.version}</version>
    <classifier>retrotranslated14</classifier>
</dependency>
```

## Your first round-trip

The example below writes a few odd-sized values to a `byte[]` and reads them back. Notice the `align(1)` call after writing — without it the trailing partial byte is never emitted (see [[Alignment]]).

```java
import com.github.jinahya.bit.io.*;
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;

// ----- write -----
final ByteArrayOutputStream baos = new ByteArrayOutputStream();
final BitOutput output = BitOutputs.from(baos);

output.writeBoolean(true);        // 1 bit
output.writeUnsignedInt(6, 42);   // 6-bit unsigned int (0..63)
output.writeLong(47, -7L);        // 47-bit signed long
output.align(1);                  // pad to the next byte boundary -> flushes

final byte[] encoded = baos.toByteArray();

// ----- read -----
final BitInput input = BitInputs.from(new ByteArrayInputStream(encoded));

final boolean flag = input.readBoolean();   // true
final int     n    = input.readUnsignedInt(6); // 42
final long    big  = input.readLong(47);       // -7
input.align(1);                              // discard the matching padding
```

> Import `java.io` classes explicitly rather than with `java.io.*`: bit-io's `StringReader` / `StringWriter` would otherwise clash with `java.io.StringReader` / `java.io.StringWriter`.

The reader and writer must perform the **same operations in the same order with the same sizes** — including the same `align(...)` argument at the same position. The bit stream carries no type or length metadata of its own; the layout is defined entirely by your code.

## Where to go next

- [[Concepts]] — understand the byte layer vs. the bit layer.
- [[Value Types]] — the full table of sizes and signed/unsigned ranges.
- [[Objects]] — encode your own types and strings/byte arrays.
- [[Miscellaneous Codecs]] — use bundled codecs for common binary encodings.
