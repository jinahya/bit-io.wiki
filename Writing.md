# Writing

Writing mirrors [[Reading]]:

1. Prepare a `ByteOutput` over your octet sink.
2. Wrap it in a `BitOutput` (use `DefaultBitOutput`).
3. Write values — then **flush the trailing partial byte** with `align(...)`.

For the common target types, `BitOutputs.from(...)` combines the first two steps:

```java
final BitOutput output = BitOutputs.from(outputStream); // OutputStream, byte[], ByteBuffer, DataOutput, or ByteOutput
```

For a `DataOutputStream` (which is both an `OutputStream` and a `DataOutput`), use `BitOutputs.fromDataOutput(dataOutputStream)`; `BitOutputs.from(dataOutputStream)` is ambiguous and won't compile.

## 1. Prepare a `ByteOutput`

The output classes mirror the input ones one-for-one:

```java
new ArrayByteOutput(byte[] target);
new BufferByteOutput(java.nio.ByteBuffer target);
new DataByteOutput(java.io.DataOutput target);
new StreamByteOutput(java.io.OutputStream target);

BufferByteOutput.from(java.nio.channels.WritableByteChannel channel); // blocking channels

new SegmentByteOutput(java.lang.foreign.MemorySegment target); // Java 22+
```

`BufferByteOutput.from(channel)` writes each byte through to the channel (one channel write per byte). **The channel must be in blocking mode — that is the caller's responsibility.** A channel write that writes no bytes is retried immediately, with no pause and no limit, until the byte is accepted; with a non-blocking channel, `write(int)` busy-waits at full CPU. No bytes are lost or duplicated by those retries.

`SegmentByteOutput` writes the segment from offset `0` on; `getOffset()` returns the number of bytes written so far. Offsets are `long`s, so the segment may be larger than a `ByteBuffer`'s 2 GiB, and it may be on-heap, native, or memory-mapped. Writing past the end of the segment throws `IOException`; writing to a read-only segment throws its `IllegalArgumentException`. If an access fails (a read-only or closed segment, or a thread other than the segment's owner), the offset is left unchanged, so a retry writes the same byte; 5.1.0 advanced it, so update to 5.1.1 or later if you catch these exceptions and retry. The class is in the Java 22 part of the multi-release jar (since 5.1); on older runtimes it doesn't exist.

## 2. Create a `BitOutput`

```java
final BitOutput output = new DefaultBitOutput(byteOutput);
```

Equivalent factory calls are available for `ByteOutput`, `OutputStream`, `byte[]`, `ByteBuffer`, and `DataOutput`:

```java
final BitOutput output = BitOutputs.from(byteOutput);
final BitOutput dataBitOutput = BitOutputs.fromDataOutput(dataOutput); // unambiguous for DataOutputStream
```

## 3. Write values

```java
final BitOutput output; // built as above

output.writeBoolean(false);          // 1-bit boolean        (1 bit,  total 1)
output.writeInt(9, -72);             // 9-bit signed int     (9 bits, total 10)
output.writeBoolean(true);           // 1-bit boolean        (1 bit,  total 11)
output.writeUnsignedLong(33, 99L);   // 33-bit unsigned long (33 bits, total 44)

final long padded = output.align(4); // align to 4-byte bound (20 bits, total 64)
assert padded == 20L;
```

The resulting 64 bits (`b` boolean, `i` int, `l` long, `p` padding):

```
b          b                                     pppp pppppppp pppppppp
 iiiiiii ii lllll llllllll llllllll llllllll llll
01101110 00100000 00000000 00000000 00000110 00110000 00000000 00000000
```

## ⚠️ You must flush the last partial byte

A `BitOutput` buffers the **current, partially-filled octet** and only hands it to the underlying `ByteOutput` once the byte is complete. If your final write does not land exactly on a byte boundary, those trailing bits are **never emitted**.

Always finish a write sequence with an alignment call:

```java
output.align(1); // pad 0..7 zero bits so the last byte is emitted
```

`align(1)` pads to the next byte; any positive argument works (it pads to that many-byte boundary). The reader must use the **same** `align` argument at the **same** position. See [[Alignment]] for the full semantics.

> Flushing/closing the underlying stream or channel is your responsibility — bit-io does not own it. Call `align(...)` first, then flush/close your `OutputStream`, `ByteBuffer`, etc.

## Counting bytes

`BitOutput.getCount()` returns the number of octets **written** to the byte target so far. Only complete octets count; the bits of the current partial octet are not included until it is completed (by more writes or by `align`):

```java
final BitOutput output = BitOutputs.from(new byte[1]);
output.writeBoolean(true);
output.getCount();   // 0 — the octet isn't complete yet
output.align(1);
output.getCount();   // 1
```

Note the asymmetry with `BitInput.getCount()`, which counts an octet as soon as it is fetched (see [[Reading#counting-bytes|Reading]]).

## When the target fails

An exception thrown by the underlying target — an `IOException` from a stream or channel, or an unchecked one such as `ArrayIndexOutOfBoundsException` from a full `byte[]` or `BufferOverflowException` from a full `ByteBuffer` — propagates to your code **unchanged**.

After that, the `BitOutput`'s state, including `getCount()`, is **unspecified**: it may still hold the octet that failed to be written, and it may or may not retry that octet on later calls. Treat the failure as terminal — **discard the output** (and whatever was already written to the target) rather than continuing to use it.

Since nothing in bit-io closes or flushes the output for you, no clean-up call can run after the failure and mask the original exception.

For a caller-managed `ByteBuffer` target, check `buffer.hasRemaining()` and drain the buffer *before* it fills, instead of relying on `BufferOverflowException`.

## See also

- [[Value Types]] — sizes and ranges for every write method.
- [[Objects]] — `writeObject(BitWriter, value)` for your own types, strings, and byte arrays.
- [[Alignment]] — why the final `align` is mandatory.
