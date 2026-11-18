# Concepts

bit-io is organized as **two layers**. You compose a bit-level reader/writer on top of a byte-level source/sink.

```
        your code
            │  readUnsignedInt(6) / writeLong(47, ...)
            ▼
   ┌─────────────────┐   bit layer  — packs/unpacks individual bits,
   │ BitInput /      │                buffers a partial octet
   │ BitOutput       │
   └────────┬────────┘
            │  reads/writes whole octets (int 0..255)
            ▼
   ┌─────────────────┐   byte layer — moves octets to/from an
   │ ByteInput /     │                underlying source or sink
   │ ByteOutput      │
   └────────┬────────┘
            │
            ▼
   byte[] · ByteBuffer · MemorySegment · DataInput/Output · InputStream/OutputStream · Channel
```

## The byte layer — `ByteInput` / `ByteOutput`

These two interfaces abstract a source and sink of **octets** (one byte at a time, as an unsigned `0..255`). They know nothing about bits. bit-io ships adapters for the common JDK sources and sinks:

| Source / sink | Read | Write |
|---------------|------|-------|
| `byte[]` | `ArrayByteInput` | `ArrayByteOutput` |
| `java.nio.ByteBuffer` | `BufferByteInput` | `BufferByteOutput` |
| `java.io.DataInput` / `DataOutput` | `DataByteInput` | `DataByteOutput` |
| `java.io.InputStream` / `OutputStream` | `StreamByteInput` | `StreamByteOutput` |
| `java.nio.channels` byte channel | `BufferByteInput.from(ReadableByteChannel)` | `BufferByteOutput.from(WritableByteChannel)` |
| `java.lang.foreign.MemorySegment` (Java 22+) | `SegmentByteInput` | `SegmentByteOutput` |

The `MemorySegment` adapters are in the Java 22 part of the multi-release jar (since 5.1), so they exist only when running on Java 22 or later. See [[Reading]] and [[Writing]] for constructor details. You can also implement `ByteInput`/`ByteOutput` yourself to target any other medium.

## The bit layer — `BitInput` / `BitOutput`

`BitInput` and `BitOutput` are the interfaces you actually call. The default implementations — `DefaultBitInput` and `DefaultBitOutput` — wrap a `ByteInput`/`ByteOutput`:

```java
final BitInput  input  = new DefaultBitInput(byteInput);
final BitOutput output = new DefaultBitOutput(byteOutput);
```

The bit layer maintains a **current partial octet**. As you write bits they accumulate; a full byte is handed down to the `ByteOutput` only once it is complete. Reading works symmetrically: a byte is pulled up from the `ByteInput` and individual bits are served from it. This is why [[Alignment|alignment]] exists and why writers must flush.

For common sources and targets, `BitInputs.from(...)` and `BitOutputs.from(...)` create the byte-layer adapter and default bit-layer implementation in one call:

```java
final BitInput input = BitInputs.from(inputStream);
final BitOutput output = BitOutputs.from(outputStream);
```

Use the explicit constructors or `BitInputs.from(ByteInput)` / `BitOutputs.from(ByteOutput)` when you need to choose the byte adapter yourself, including channel-backed adapters.

`DataInputStream` is both an `InputStream` and a `DataInput` (and `DataOutputStream` both an `OutputStream` and a `DataOutput`), so `BitInputs.from(dataInputStream)` is an ambiguous call that won't compile. Use the explicitly named factories instead:

```java
final BitInput input = BitInputs.fromDataInput(dataInputStream);
final BitOutput output = BitOutputs.fromDataOutput(dataOutputStream);
```

## Key properties to keep in mind

- **No self-describing format.** The stream contains only the bits you write. There are no type tags, lengths, or delimiters unless you encode them. The reader must mirror the writer exactly.
- **Big-endian bit order by default.** Multi-bit values are written most-significant bit first. Dedicated little-endian convenience methods exist for full-width integral and floating-point types (e.g. `writeInt32Le` / `readInt32Le`, `writeFloat32Le` / `readFloat32Le`).
- **Sizes are in bits and are validated.** Passing an out-of-range size throws `IllegalArgumentException`. See [[Value Types]].
- **Failures pass straight through.** An exception from the byte layer (checked or unchecked) reaches your code unchanged. After an exception from the underlying *target*, a `BitOutput`'s state is unspecified — discard it. See [[Writing#when-the-target-fails|Writing]].
- **bit-io never owns the source/sink.** It doesn't close or flush streams, buffers, or channels.

Continue with [[Value Types]].
