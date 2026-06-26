# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is the **GitHub wiki** for `jinahya/bit-io` (remote: `git@github.com:jinahya/bit-io.wiki.git`), not the library source. It contains only Markdown documentation pages — there is no build system, no test suite, and no application code. `Home.md` is the landing page.

The library source lives in the sibling clone `../bit-io` (`/Users/onacit/gitcl/github.com/jinahya/bit-io`). **Read it before documenting anything** — the README there is the authoritative API reference, and `src/main/java/com/github/jinahya/bit/io/` is the source of truth for behavior. Do not document the API from memory.

## What `bit-io` is (so wiki pages stay accurate)

`bit-io` is a Java **1.6+** library (Maven coordinates `io.github.jinahya:bit-io`, Apache-2.0) for reading and writing **non-octet-aligned** values — e.g. a 1-bit boolean or a 17-bit unsigned int. A Java 8+ flavored rewrite lives at `jinahya/bit-io2`. Because it targets Java 1.6, examples must avoid lambdas (implement `BitReader`/`BitWriter` as named classes).

Core model — two layers:

- **`ByteInput`/`ByteOutput`** — octet (byte) source/sink. Implementations: `Array*`, `Buffer*` (`java.nio.ByteBuffer`), `Data*` (`java.io.DataInput/Output`), `Stream*` (`java.io.InputStream/OutputStream`), `Channel*`.
- **`BitInput`/`BitOutput`** — bit-level reader/writer layered over a `ByteInput`/`ByteOutput`. Default impls: `DefaultBitInput` / `DefaultBitOutput`.

Value types (all sizes in **bits**): `boolean` (1), signed/unsigned `byte`/`short`/`int`/`long`, `char`, packed and full-width `float`/`double`. Arbitrary objects go through a `BitReader<T>`/`BitWriter<T>` pair (built-ins: `ByteArrayReader/Writer`, `StringReader/Writer`, ASCII variants, and `FilterBitReader/Writer.nullable(...)`).

Two facts that trip people up and must be reflected in any wiki examples:

- **Alignment:** streams work bit-by-bit. `align(int bytes)` moves to a byte boundary — `BitInput` **discards** bits, `BitOutput` **pads** zero bits; both return the number of bits moved over. Reader and writer must use the same `align(bytes)` argument at the same position.
- **Flushing on write:** `BitOutput` buffers the current partial octet and only emits it once the byte completes. If the final write doesn't end on a byte boundary, you must call `align(1)` before finishing or the trailing bits are lost.

## How GitHub wikis work here

- Each root `.md` file is a wiki page; its filename (minus `.md`) is the title and URL slug, with spaces ↔ hyphens.
- Link between pages with `[[Page Title]]` wiki-link syntax.
- Publishing is just commit + push to `origin` — no CI, build, or preview step; changes go live immediately.

## Working in this repo

- Editing is plain Markdown authoring. Verify every documented method signature, bit width, and behavior against `../bit-io` rather than guessing.
- Commit and push only when the user asks.
