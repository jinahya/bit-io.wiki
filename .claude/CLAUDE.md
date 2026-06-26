# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is the **GitHub wiki** for `jinahya/bit-io` (remote: `git@github.com:jinahya/bit-io.wiki.git`), not the library source. It contains only Markdown documentation pages; there is no build system, no test suite, and no application code. `Home.md` is the landing page.

The library source lives in the sibling clone `../bit-io` (`/Users/onacit/gitcl/github.com/jinahya/bit-io`). **Read it before documenting anything**. The README there is the user-facing overview, and `src/main/java/com/github/jinahya/bit/io/` is the source of truth for API signatures and behavior. Do not document the API from memory.

## What `bit-io` is

`bit-io` is a Java **1.6+** library (Maven coordinates `io.github.jinahya:bit-io`, Apache-2.0) for reading and writing **non-octet-aligned** values, such as a 1-bit boolean or a 17-bit unsigned int. A Java 8+ flavored rewrite lives at `jinahya/bit-io2`. Because this library targets Java 1.6, wiki examples should avoid lambdas and use named `BitReader`/`BitWriter` classes.

Core model:

- **`ByteInput`/`ByteOutput`**: octet source/sink. Implementations include `ArrayByteInput/Output`, `BufferByteInput/Output`, `DataByteInput/Output`, `StreamByteInput/Output`, and channel-backed adapters exposed by `BufferByteInput.from(ReadableByteChannel)` / `BufferByteOutput.from(WritableByteChannel)`.
- **`BitInput`/`BitOutput`**: bit-level reader/writer layered over a `ByteInput`/`ByteOutput`. Default implementations are `DefaultBitInput` and `DefaultBitOutput`.

Value types: `boolean` (1 bit), signed/unsigned `byte`/`short`/`int`/`long`, `char`, packed and full-width `float`/`double`. Arbitrary objects go through a `BitReader<T>`/`BitWriter<T>` pair. Built-ins include `ByteArrayReader/Writer`, `StringReader/Writer`, ASCII variants, and `FilterBitReader/Writer.nullable(...)`.

Two facts that must be reflected in examples:

- **Alignment:** `align(int bytes)` moves to a byte boundary. `BitInput` discards bits; `BitOutput` pads zero bits. Both return the number of bits moved over. Reader and writer must use the same `align(bytes)` argument at the same position.
- **Flushing on write:** `BitOutput` buffers the current partial octet and only emits it once the byte completes. If the final write does not end on a byte boundary, call `align(1)` before finishing or the trailing bits are not emitted.

## GitHub wiki behavior

- Each root `.md` file is a public wiki page. Do not put tool-only guidance in a root Markdown file.
- Link between pages with `[[Page Title]]` wiki-link syntax.
- Publishing is commit + push to `origin`; there is no CI, build, or preview step.

## Working in this repo

- Edit Markdown only. Verify every documented method signature, bit width, and behavior against `../bit-io`.
- Commit and push only when the user asks.
