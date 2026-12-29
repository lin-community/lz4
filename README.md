# lz4

English | [简体中文](README.zh-CN.md)

Pure-Lin, zero-dependency LZ4 block and frame compression library with built-in xxHash32 checksums. Requires Lin `>=0.22.0`.

## Installation

```toml
[dependencies]
"lin-community/lz4" = "0.1.4"
```

```bash
lin fetch
```

## Features

- **LZ4 Block Format**: `CompressBlock`, `DecompressBlock`, `CompressBlockBound`, and slice helpers (`CompressBlockSlice`, `DecompressBlockSlice`), following official LZ4 block rules (4-byte minimum match, last-literals rule, overlapping RLE match copy, strict bounds & overflow checks).
- **Standard LZ4 Frame Format (v1.6.x)**: `Compress`, `CompressWithOptions`, `Decompress`, `DecompressBounded`, `DecompressWithLimit`, and slice helpers (`CompressSlice`, `CompressWithOptionsSlice`, `DecompressSlice`, `DecompressBoundedSlice`, `DecompressWithLimitSlice`), supporting:
  - Magic number `0x184D2204`, FLG/BD/header checksum (`xxHash32`)
  - Configurable block max sizes (`64KB`, `256KB`, `1MB`, `4MB`)
  - Automatic uncompressed block fallback (`0x80000000` flag) for incompressible chunks
  - Optional per-block checksums, content size, and default content checksum
  - Independent and linked (dependent) blocks, concatenated frames, and skippable frames (`0x184D2A50..0x184D2A5F`)
  - **Untrusted input**: `Decompress` uses `I64.Max` as its output limit (unbounded expansion); use `DecompressBounded(src, maxOutputBytes)` / `DecompressWithLimit(src, maxOutputSize)` when decoding untrusted frames — both validate headers and scan blocks before allocating output memory.
- **Pure-Lin xxHash32**: `XxHash32`, `XxHash32Slice`, `XxHash32String`, and streaming `XxHash32Hasher` (with overflow-free unaligned `U32` loads in `ReadU32LEPtr`).
- **Zero external dependencies**: Pure Lin standard library only.
- **Zero-copy hot paths**: `@NoGC` block compress/decompress and xxHash32 kernels operate directly on raw bytes; `*Slice` entry points avoid `List`/`String` intermediate copies, frame compression writes blocks directly into the output buffer, and the block hash table lives on the stack (`.rodata`-free, no per-call heap table allocation).

## Quick Start

```lin
import lz4

fun Example() {
	let raw = lz4.BytesFromString("Hello, LZ4! Hello, LZ4! Hello, LZ4!")

	// Standard LZ4 Frame format (with header + content checksums)
	let compressed = lz4.Compress(raw)
	match lz4.Decompress(compressed) {
		.Ok(restored) => Println(lz4.BytesToString(restored))
		.Err(e) => Println("decompress failed: " + e.ToString())
	}

	// Raw LZ4 Block format
	let block = lz4.CompressBlock(raw)
	match lz4.DecompressBlock(block, raw.Len()) {
		.Ok(restored) => Println(lz4.BytesToString(restored))
		.Err(e) => Println("block decompress failed: " + e.ToString())
	}
}
```

## Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)
