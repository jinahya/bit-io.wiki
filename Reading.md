# Reading

Reading is a two-step setup followed by value reads:

1. Prepare a `ByteInput` over your octet source.
2. Wrap it in a `BitInput` (use `DefaultBitInput`).
3. Read values in the same order and with the same sizes the writer used.

## 1. Prepare a `ByteInput`

```java
new ArrayByteInput(byte[] source);
new BufferByteInput(java.nio.ByteBuffer source);
new DataByteInput(java.io.DataInput source);
new StreamByteInput(java.io.InputStream source);

BufferByteInput.from(java.nio.channels.ReadableByteChannel channel); // blocking channels
```

`BufferByteInput.from(channel)` reads through the channel as octets are requested; use it with blocking channels.

## 2. Create a `BitInput`

```java
final BitInput input = new DefaultBitInput(byteInput);
```

## 3. Read values

```java
final BitInput input; // built as above

final boolean b    = input.readBoolean();     // 1-bit boolean       (1 bit,  total 1)
final int     ui6  = input.readInt(true, 6);  // 6-bit unsigned int  (6 bits, total 7)
final long    sl47 = input.readLong(false, 47); // 47-bit signed long (47 bits, total 54)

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
- **End-of-input** surfaces as the underlying source's end signal (e.g. `EOFException` / `-1`) propagated as `IOException`.
- **Align symmetrically.** If the writer padded with `align(n)` at some position, the reader must `align(n)` at the same position to discard those bits. See [[Alignment]].

## See also

- [[Value Types]] — sizes and ranges for every read method.
- [[Objects]] — `readObject(BitReader)` for your own types, strings, and byte arrays.
- [[Writing]] — the symmetric side.
