# Writing

Writing mirrors [[Reading]]:

1. Prepare a `ByteOutput` over your octet sink.
2. Wrap it in a `BitOutput` (use `DefaultBitOutput`).
3. Write values — then **flush the trailing partial byte** with `align(...)`.

For the common target types, `BitOutputs.from(...)` combines the first two steps:

```java
final BitOutput output = BitOutputs.from(outputStream); // OutputStream, byte[], ByteBuffer, DataOutput, or ByteOutput
```

## 1. Prepare a `ByteOutput`

The output classes mirror the input ones one-for-one:

```java
new ArrayByteOutput(byte[] target);
new BufferByteOutput(java.nio.ByteBuffer target);
new DataByteOutput(java.io.DataOutput target);
new StreamByteOutput(java.io.OutputStream target);

BufferByteOutput.from(java.nio.channels.WritableByteChannel channel); // blocking channels
```

## 2. Create a `BitOutput`

```java
final BitOutput output = new DefaultBitOutput(byteOutput);
```

Equivalent factory calls are available for `ByteOutput`, `OutputStream`, `byte[]`, `ByteBuffer`, and `DataOutput`:

```java
final BitOutput output = BitOutputs.from(byteOutput);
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

## See also

- [[Value Types]] — sizes and ranges for every write method.
- [[Objects]] — `writeObject(BitWriter, value)` for your own types, strings, and byte arrays.
- [[Alignment]] — why the final `align` is mandatory.
