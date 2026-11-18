# Getting Started

## Requirements

- Java **17** or later at runtime. (For Java 1.3–16, use **4.2.1**; see below.)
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

### Java modules

Since 5.1, the jar is a named module, `io.github.jinahya.bit.io` (the same name 5.0 had as an automatic module). It depends only on `java.base` and exports every package:

```java
module my.app {
    requires io.github.jinahya.bit.io;
}
```

The jar is also an OSGi bundle (`io.github.jinahya.bit-io`).

### Java 1.3–16

bit-io 5.0 requires Java 17. **4.2.1** is the last release for older runtimes; it also publishes retro-translated artifacts for Java 1.3 and 1.4:

```xml
<dependency>
    <groupId>io.github.jinahya</groupId>
    <artifactId>bit-io</artifactId>
    <version>4.2.1</version>
    <classifier>retrotranslated13</classifier> <!-- or retrotranslated14; omit for Java 1.6+ -->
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
