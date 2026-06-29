# Alignment

Both `BitInput` and `BitOutput` operate **bit-by-bit**. After reading or writing a number of bits that is not a multiple of `8`, the stream is left in the middle of a byte. `align(int bytes)` moves it back to a byte boundary.

```java
long align(int bytes); // bytes must be positive; returns the number of bits moved over
```

| Side | What `align(bytes)` does | Returns |
|------|--------------------------|---------|
| `BitInput` | **discards** bits until the number of bytes read so far is a multiple of `bytes` | number of bits discarded |
| `BitOutput` | **pads** zero bits until the number of bytes written so far is a multiple of `bytes` | number of bits padded |

```java
final long discarded = input.align(1);  // align to the next byte; discards 0..7 bits
final long padded     = output.align(1);  // align to the next byte; pads 0..7 zero bits
```

The argument is a number of **bytes**, not bits. `align(1)` snaps to the next byte; `align(4)` snaps to the next 4-byte (32-bit) boundary, padding/discarding up to 31 bits.

## Two reasons you need it

### 1. Flushing (writing)

A `BitOutput` only emits a byte once it is full. If your last write doesn't end on a byte boundary, the buffered partial octet is never written. Calling `align(1)` (or any positive value) before you finish forces the trailing bits out. This is the single most common bit-io bug — see [[Writing]].

### 2. Byte-boundary layouts

Many formats require certain fields or records to start on a byte (or word) boundary. `align` lets you insert exactly the right amount of padding without computing bit counts yourself.

## The golden rule: align symmetrically

Whatever the writer pads, the reader must discard. **Reading and writing must use the same `align(bytes)` argument at the same position in the stream**, otherwise they fall out of sync and every subsequent value is wrong.

```java
// writer
output.writeUnsignedInt(6, 42);
output.align(1);              // pads 2 bits

// reader — same argument, same position
input.readUnsignedInt(6);    // 42
input.align(1);              // discards the same 2 bits
```

## See also

- [[Writing]] — why the final `align` is mandatory.
- [[Reading]] — the symmetric discard.
- [[FAQ]] — "my last few bits are missing".
