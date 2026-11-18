# Reading

Reading is a two-step setup followed by value reads:

1. Prepare a `ByteInput` over your octet source.
2. Wrap it in a `BitInput` (use `DefaultBitInput`).
3. Read values in the same order and with the same sizes the writer used.

For the common source types, `BitInputs.from(...)` combines the first two steps:

```java
final BitInput input = BitInputs.from(inputStream); // InputStream, byte[], ByteBuffer, DataInput, or ByteInput
```

For a `DataInputStream` (which is both an `InputStream` and a `DataInput`), use `BitInputs.fromDataInput(dataInputStream)`; `BitInputs.from(dataInputStream)` is ambiguous and won't compile.

## 1. Prepare a `ByteInput`

```java
new ArrayByteInput(byte[] source);
new BufferByteInput(java.nio.ByteBuffer source);
new DataByteInput(java.io.DataInput source);
new StreamByteInput(java.io.InputStream source);

BufferByteInput.from(java.nio.channels.ReadableByteChannel channel); // blocking channels

new SegmentByteInput(java.lang.foreign.MemorySegment source); // Java 22+
```

`BufferByteInput.from(channel)` reads through the channel as octets are requested (one channel read per byte, so wrap the channel in a buffering layer when throughput matters).

**The channel must be in blocking mode — that is the caller's responsibility.** A channel read that reads no bytes is retried immediately, with no pause and no limit, until at least one byte arrives or the channel reaches its end. With a non-blocking channel, `read()` therefore busy-waits, occupying the calling thread at full CPU until data is available. No bytes are lost or duplicated by those retries.

`SegmentByteInput` reads the segment from offset `0` on; `getOffset()` returns the number of bytes read so far. Offsets are `long`s, so the segment may be larger than a `ByteBuffer`'s 2 GiB, and it may be on-heap, native, or memory-mapped. Reading past the end of the segment throws `EOFException`. If an access fails (a read-only or closed segment, or a thread other than the segment's owner), the offset is left unchanged, so a retry reads the same byte; 5.1.0 advanced it, so update to 5.1.1 or later if you catch these exceptions and retry. The class is in the Java 22 part of the multi-release jar (since 5.1); on older runtimes it doesn't exist.

## 2. Create a `BitInput`

```java
final BitInput input = new DefaultBitInput(byteInput);
```

Equivalent factory calls are available for `ByteInput`, `InputStream`, `byte[]`, `ByteBuffer`, and `DataInput`:

```java
final BitInput input = BitInputs.from(byteInput);
final BitInput dataBitInput = BitInputs.fromDataInput(dataInput); // unambiguous for DataInputStream
```

## 3. Read values

```java
final BitInput input; // built as above

final boolean b    = input.readBoolean();       // 1-bit boolean       (1 bit,  total 1)
final int     ui6  = input.readUnsignedInt(6);  // 6-bit unsigned int  (6 bits, total 7)
final long    sl47 = input.readLong(47);        // 47-bit signed long  (47 bits, total 54)

final long discarded = input.align(1);        // align to next byte  (2 bits, total 56)
assert discarded == 2L;
```

Bit-by-bit, the 56 consumed bits line up like this (`b` boolean, `i` int, `l` long, `d` discarded):

```
b        llllllll llllllll llllllll llllllll llllllll llllll
 iiiiiil                                                    dd
```

## Rules

- **Mirror the writer exactly.** The stream has no embedded type or length information; the reader's sequence of calls *is* the schema. A mismatch in order, size, or sign silently yields wrong values (or an `EOFException` at the byte layer).
- **End-of-input** surfaces as the underlying source's end signal. Stream, data-input, and channel backed sources throw `EOFException`; buffer-backed sources can throw `BufferUnderflowException` when the caller-managed buffer is exhausted. A channel-backed source stays at end-of-input: once the channel is exhausted, every further `read()` throws `EOFException` again (it re-probes the channel, so it resumes if the channel later yields more bytes).
- **Align symmetrically.** If the writer padded with `align(n)` at some position, the reader must `align(n)` at the same position to discard those bits. See [[Alignment]].

## Counting bytes

`BitInput.getCount()` returns the number of octets **fetched** from the byte source so far — *including* the current, partially-consumed octet. An octet is counted as soon as its first bit is read:

```java
final BitInput input = BitInputs.from(new byte[1]);
input.getCount();    // 0
input.readBoolean(); // fetches the octet
input.getCount();    // 1 — although only 1 of its 8 bits has been read
input.align(1);
input.getCount();    // 1
```

This differs from `BitOutput.getCount()`, which counts an octet only once it has been fully written (see [[Writing#counting-bytes|Writing]]). For the same sequence of bit operations, an input's count can be one ahead of the output's until both are aligned.

## See also

- [[Value Types]] — sizes and ranges for every read method.
- [[Objects]] — `readObject(BitReader)` for your own types, strings, and byte arrays.
- [[Writing]] — the symmetric side.
