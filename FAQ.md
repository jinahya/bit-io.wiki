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

### Does bit-io close my stream/channel?

No. bit-io does not own the underlying source/sink. After your final `align(...)`, you are responsible for flushing and closing the `OutputStream`, `ByteBuffer`, channel, etc.

### Lambdas don't compile for my `BitReader`/`BitWriter`.

The library targets **Java 1.6**, so the published examples use named classes. If you build against Java 8+ you can use lambdas in your own code, or switch to the Java 8+ rewrite, [bit-io2](https://github.com/jinahya/bit-io2).
