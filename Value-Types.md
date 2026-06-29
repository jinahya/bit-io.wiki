# Value Types

All sizes are expressed in **bits**. Sizes are validated at call time; an out-of-range size throws `IllegalArgumentException`.

Integral types have separate signed and unsigned methods:

- **signed** values use two's-complement and reserve one bit for the sign, so a signed value of `n` bits covers `-2^(n-1) .. 2^(n-1)-1`.
- **unsigned** values use all `n` bits for magnitude, covering `0 .. 2^n-1`. Because the sign bit is no longer needed, the maximum unsigned size for each integral type is **one less** than its signed maximum.

## Integral and boolean

| Type | Read | Write | Signed size | Unsigned size |
|------|------|-------|-------------|----------------|
| `boolean` | `readBoolean()` | `writeBoolean(boolean)` | — (always 1 bit) | — |
| `byte` | `readByte(size)` / `readUnsignedByte(size)` | `writeByte(size, byte)` / `writeUnsignedByte(size, byte)` | `1`–`8` | `1`–`7` |
| `short` | `readShort(size)` / `readUnsignedShort(size)` | `writeShort(size, short)` / `writeUnsignedShort(size, short)` | `1`–`16` | `1`–`15` |
| `int` | `readInt(size)` / `readUnsignedInt(size)` | `writeInt(size, int)` / `writeUnsignedInt(size, int)` | `1`–`32` | `1`–`31` |
| `long` | `readLong(size)` / `readUnsignedLong(size)` | `writeLong(size, long)` / `writeUnsignedLong(size, long)` | `1`–`64` | `1`–`63` |
| `char` | `readChar(size)` | `writeChar(size, char)` | — | `1`–`16` (always unsigned) |

```java
output.writeUnsignedByte(4, (byte) 0xA); // 4-bit unsigned -> 0..15
output.writeInt(12, -300);               // 12-bit signed  -> -2048..2047
final int code = input.readUnsignedInt(6); // 6-bit unsigned -> 0..63
```

The older overloads with an explicit `unsigned` boolean, such as `readInt(true, 6)` and `writeLong(false, 47, value)`, are still present for compatibility but are deprecated in favor of the signed/unsigned method names above.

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

`half`, `float`, and `double` values support a **packed** form (you choose how many exponent and fraction bits to spend) and a native **full-width** form.

### Half precision (`binary16`)

Half-precision values are exposed as Java `float` values.

- **Packed/reduced:** `readHalf(exponentSize, fractionSize)` / `writeHalf(exponentSize, fractionSize, float)`
  - `exponentSize`: `2`–`5`
  - `fractionSize`: `2`–`10`
  - stores `1 + exponentSize + fractionSize` bits (sign + exponent + fraction)
- **Full width:** `readHalf16()` / `writeHalf16(float)` — 16-bit IEEE 754 `binary16`, decoded as `float`
- **Little-endian full width:** `readHalf16Le()` / `writeHalf16Le(float)`

`writeHalf(5, 10, value)` uses the reduced floating-point codec bounded to `binary16` widths. Use `writeHalf16(value)` when you need conformant IEEE 754 half precision: it rounds to nearest, ties to even, generates subnormals, and encodes the native 16-bit `binary16` layout.

### `float`

- **Packed:** `readFloat(exponentSize, fractionSize)` / `writeFloat(exponentSize, fractionSize, float)`
  - `exponentSize`: `2`–`8`
  - `fractionSize`: `2`–`23`
  - stores `1 + exponentSize + fractionSize` bits (sign + exponent + fraction)
- **Full width (lossless):** `readFloat32()` / `writeFloat32(float)` — 32 bits via the raw IEEE-754 bits. At the native `8`/`23` widths the packed form is identical to this.
- **Little-endian full width:** `readFloat32Le()` / `writeFloat32Le(float)`

### `double`

- **Packed:** `readDouble(exponentSize, fractionSize)` / `writeDouble(exponentSize, fractionSize, double)`
  - `exponentSize`: `2`–`11`
  - `fractionSize`: `2`–`52`
- **Full width (lossless):** `readDouble64()` / `writeDouble64(double)` — 64 bits via the raw IEEE-754 bits. At the native `11`/`52` widths the packed form is identical to this.
- **Little-endian full width:** `readDouble64Le()` / `writeDouble64Le(double)`

### Packing semantics

When you reduce the exponent/fraction below the native width, the conversion is lossy in well-defined ways:

- magnitudes **too large** to represent saturate to `±Infinity`;
- magnitudes **too small** underflow to `±0`;
- an **over-wide fraction** is truncated.

```java
// 1 + 4 + 10 = 15 bits, instead of 32
output.writeFloat(4, 10, 3.5f);
final float v = input.readFloat(4, 10);

// IEEE 754 binary16, written little-endian
output.writeHalf16Le(1.5f);
final float h = input.readHalf16Le();
```

## Objects, strings, byte arrays

Anything that isn't a primitive is handled through a `BitReader<T>` / `BitWriter<T>` pair via `readObject` / `writeObject`. See [[Objects]].
