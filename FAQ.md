# FAQ & Troubleshooting

### My last few bits are missing / the output is short by a byte.

You almost certainly forgot to flush. A `BitOutput` only emits a byte once it is complete, so a write sequence that doesn't end on a byte boundary leaves the final partial octet buffered and unwritten. Call `output.align(1)` before you finish. See [[Alignment]] and [[Writing]].

### Everything I read back is garbage after the first value or two.

The reader and writer are out of sync. The stream carries **no** type or length metadata — the reader must perform the exact same sequence of calls, with the same sizes, signedness, and `align(...)` arguments at the same positions, as the writer. Re-check that the two code paths mirror each other field-for-field.

### I get an `IllegalArgumentException` when reading/writing.

The bit size you passed is out of range for that type. Each type has a valid range, and **unsigned** maxima are one less than signed maxima (the sign bit is freed for magnitude). See the table in [[Value Types]].

### Signed vs. unsigned — which do I want?

Use **unsigned** when the value is never negative (counts, indices, enum ordinals); it gives you one extra bit of range for the same size. Use **signed** when the value can be negative; one bit is spent on the sign and the value is stored in two's-complement.

### How big should `lengthSize` be for strings / byte arrays?

`lengthSize` is the number of bits used for the length prefix, so it caps the length at `2^lengthSize - 1` elements. Pick the smallest size that comfortably fits your longest expected value (e.g. `16` bits → up to 65 535 elements). See [[Objects]].

### How do I encode `null`?

Wrap your reader/writer with `BitReaders.nullable(...)` / `BitWriters.nullable(...)`. It prefixes a single presence bit and writes the payload only when the value is non-null. See [[Objects]].

### Why are there `…Le` methods?

Multi-bit values are big-endian (most-significant bit first) by default. The little-endian (`…Le`) convenience methods — `writeInt32Le`, `readShort16Le`, `writeFloat32Le`, `readDouble64Le`, etc. — exist for full-width integral and floating-point types so you can match formats that store bytes in little-endian order. See [[Value Types]].

### Is `writeHalf(5, 10, value)` the same as `writeHalf16(value)`?

No. `writeHalf(5, 10, value)` uses the reduced floating-point codec bounded to half-precision widths. `writeHalf16(value)` writes conformant IEEE 754 `binary16`, including nearest-even rounding and subnormal generation. Use `writeHalf16` / `readHalf16` when you need standard half precision.

### Can I read/write directly from a file, socket, or NIO channel?

Yes — use `BitInputs.from(...)` / `BitOutputs.from(...)` for common sources and sinks (`InputStream`, `OutputStream`, `byte[]`, `ByteBuffer`, `DataInput`, `DataOutput`, or an existing byte-layer object). For blocking channels, wrap them with `BufferByteInput.from(channel)` / `BufferByteOutput.from(channel)` and then create a `DefaultBitInput` / `DefaultBitOutput`, or use `BitInputs.from(byteInput)` / `BitOutputs.from(byteOutput)`. You can also implement `ByteInput`/`ByteOutput` yourself. See [[Concepts]].

### `BitInputs.from(dataInputStream)` doesn't compile — "reference to from is ambiguous".

`DataInputStream` is both an `InputStream` and a `DataInput`, and both have a `from(...)` overload. Use `BitInputs.fromDataInput(dataInputStream)` (and `BitOutputs.fromDataOutput(dataOutputStream)` for `DataOutputStream`). See [[Reading]] / [[Writing]].

### `StringReader` / `StringWriter` are "ambiguous" or have the wrong constructor.

You probably imported both `com.github.jinahya.bit.io.*` and `java.io.*`; both packages have a `StringReader` and a `StringWriter`. Import the bit-io classes (or the `java.io` classes you need) explicitly.

### My ASCII strings come back with `?` in them.

`StringWriter.ofAscii(...)` requires US-ASCII text; it silently writes every other character as `'?'`, and readers can't tell that apart from a real question mark. Ensuring ASCII input is the caller's job — validate before writing, or use `StringWriter.ofCompressedUnicode(...)` or `new StringWriter(lengthSize, StandardCharsets.UTF_8)` for text that may contain other characters. See [[Objects#ascii-strings|Objects]].

### `getCount()` on my input is one more than on my output.

That's expected mid-octet: `BitInput.getCount()` includes the octet currently being read, while `BitOutput.getCount()` only counts completed octets. They agree after both sides `align(...)`. See [[Reading#counting-bytes|Reading]].

### Reading from / writing to my `SocketChannel` pegs a CPU core.

The channel-backed adapters (`BufferByteInput.from(channel)` / `BufferByteOutput.from(channel)`) expect a **blocking** channel. With a non-blocking one, a read or write that makes no progress is retried in a tight loop until it does. Configure the channel as blocking (`channel.configureBlocking(true)`), or do your own readiness handling and feed bit-io from a buffer.

### The target threw in the middle of a write — can I keep using the `BitOutput`?

No. The exception reaches you unchanged, but the output's state afterwards is unspecified (it may still hold the failed octet). Discard it, along with what was written to the target. See [[Writing#when-the-target-fails|Writing]].

### Does bit-io close my stream/channel?

No. bit-io does not own the underlying source/sink. After your final `align(...)`, you are responsible for flushing and closing the `OutputStream`, `ByteBuffer`, channel, etc.

### Can I use lambdas for `BitReader`/`BitWriter`?

Yes. Since 5.0 the library requires Java 17, and `BitReader`, `BitWriter`, the primitive reader/writer pairs, `ByteInput`, and `ByteOutput` are `@FunctionalInterface`s:

```java
final BitWriter<Integer> writer = (output, value) -> output.writeUnsignedInt(3, value);
final BitReader<Integer> reader = input -> input.readUnsignedInt(3);
final ByteInput source = inputStream::read;
```

### I moved to 5.0 and `com.github.jinahya.bit.io.miscellaneous.Leb128Writer` (or another codec) is gone.

The deprecated aliases were removed in 5.0. Import the same class name from its subpackage — `itu`, `ietf`, or `w3c` — and recompile; see [[Miscellaneous Codecs]]. Wire formats didn't change.
