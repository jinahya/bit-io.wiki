# Value Types

All sizes are expressed in **bits**. Sizes are validated at call time; an out-of-range size throws `IllegalArgumentException`.

The `unsigned` flag (where present) selects the representation:

- **signed** values use two's-complement and reserve one bit for the sign, so a signed value of `n` bits covers `-2^(n-1) .. 2^(n-1)-1`.
- **unsigned** values use all `n` bits for magnitude, covering `0 .. 2^n-1`. Because the sign bit is no longer needed, the maximum unsigned size for each integral type is **one less** than its signed maximum.

## Integral and boolean

| Type | Read | Write | Signed size | Unsigned size |
|------|------|-------|-------------|----------------|
| `boolean` | `readBoolean()` | `writeBoolean(boolean)` | — (always 1 bit) | — |
| `byte` | `readByte(unsigned, size)` | `writeByte(unsigned, size, byte)` | `1`–`8` | `1`–`7` |
| `short` | `readShort(unsigned, size)` | `writeShort(unsigned, size, short)` | `1`–`16` | `1`–`15` |
| `int` | `readInt(unsigned, size)` | `writeInt(unsigned, size, int)` | `1`–`32` | `1`–`31` |
| `long` | `readLong(unsigned, size)` | `writeLong(unsigned, size, long)` | `1`–`64` | `1`–`63` |
| `char` | `readChar(size)` | `writeChar(size, char)` | — | `1`–`16` (always unsigned) |

```java
output.writeByte(true, 4, (byte) 0xA);   // 4-bit unsigned -> 0..15
output.writeInt(false, 12, -300);        // 12-bit signed  -> -2048..2047
final int code = input.readInt(true, 6); // 6-bit unsigned -> 0..63
```

### Full-width convenience methods

Each integral type also has a full-width method that reads/writes the type's entire native width with no size argument, plus a little-endian (`…Le`) variant. These are big-endian unless suffixed with `Le`.

| Type | Big-endian | Little-endian |
|------|------------|---------------|
| `byte` (8) | `readByte8` / `writeByte8` | — |
| `short` (16) | `readShort16` / `writeShort16` | `readShort16Le` / `writeShort16Le` |
| `int` (32) | `readInt32` / `writeInt32` | `readInt32Le` / `writeInt32Le` |
| `long` (64) | `readLong64` / `writeLong64` | `readLong64Le` / `writeLong64Le` |
| `char` (16) | `readChar16` / `writeChar16` | `readChar16Le` / `writeChar16Le` |

## Floating point

Both `float` and `double` support a **packed** form (you choose how many exponent and fraction bits to spend) and a **full-width lossless** form.

### `float`

- **Packed:** `readFloat(exponentSize, fractionSize)` / `writeFloat(exponentSize, fractionSize, float)`
  - `exponentSize`: `2`–`8`
  - `fractionSize`: `2`–`23`
  - stores `1 + exponentSize + fractionSize` bits (sign + exponent + fraction)
- **Full width (lossless):** `readFloat32()` / `writeFloat32(float)` — 32 bits via the raw IEEE-754 bits. At the native `8`/`23` widths the packed form is identical to this.

### `double`

- **Packed:** `readDouble(exponentSize, fractionSize)` / `writeDouble(exponentSize, fractionSize, double)`
  - `exponentSize`: `2`–`11`
  - `fractionSize`: `2`–`52`
- **Full width (lossless):** `readDouble64()` / `writeDouble64(double)` — 64 bits via the raw IEEE-754 bits. At the native `11`/`52` widths the packed form is identical to this.

### Packing semantics

When you reduce the exponent/fraction below the native width, the conversion is lossy in well-defined ways:

- magnitudes **too large** to represent saturate to `±Infinity`;
- magnitudes **too small** underflow to `±0`;
- an **over-wide fraction** is truncated.

```java
// 1 + 4 + 10 = 15 bits, instead of 32
output.writeFloat(4, 10, 3.5f);
final float v = input.readFloat(4, 10);
```

## Objects, strings, byte arrays

Anything that isn't a primitive is handled through a `BitReader<T>` / `BitWriter<T>` pair via `readObject` / `writeObject`. See [[Objects]].
