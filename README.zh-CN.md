# lz4

[English](README.md) | 简体中文

纯 Lin 零依赖 LZ4 块与帧压缩解压库（内置 xxHash32 校验）。要求 Lin `>=0.22.0`。

## 安装

```toml
[dependencies]
"lin-community/lz4" = "0.1.4"
```

```bash
lin fetch
```

## 特性

- **LZ4 块格式（Block Format）**：提供 `CompressBlock`、`DecompressBlock`、`CompressBlockBound` 及切片辅助函数（`CompressBlockSlice`、`DecompressBlockSlice`），严格遵循官方规范（4 字节最小匹配、末尾字面量规则、重叠 RLE 拷贝与严格边界/溢出校验）。
- **标准 LZ4 帧格式（Frame Format v1.6.x）**：提供 `Compress`、`CompressWithOptions`、`Decompress`、`DecompressBounded`、`DecompressWithLimit` 及切片辅助函数（`CompressSlice`、`CompressWithOptionsSlice`、`DecompressSlice`、`DecompressBoundedSlice`、`DecompressWithLimitSlice`），支持：
  - 标准魔数 `0x184D2204`、FLG/BD 标志与帧头 `xxHash32` 校验
  - 可配置块大小上限（`64KB`、`256KB`、`1MB`、`4MB`）
  - 不可压缩数据自动回退为未压缩块（`0x80000000` 标志位）
  - 可选块级校验和、原始内容长度字段及默认内容校验和
  - 独立块与依赖块解码、多帧拼接与 Skippable Frame（`0x184D2A50..0x184D2A5F`）
  - **不可信输入**：`Decompress` 默认输出上限为 `I64.Max`（可无限膨胀）；解码不可信帧时请使用 `DecompressBounded(src, maxOutputBytes)` / `DecompressWithLimit(src, maxOutputSize)`，两者均在分配输出内存前完成帧头与块边界校验。
- **纯 Lin xxHash32**：提供 `XxHash32`、`XxHash32Slice`、`XxHash32String` 与流式 `XxHash32Hasher`（`ReadU32LEPtr` 使用无溢出边界检查的非对齐 `U32` 读取）。
- **零外部依赖**：纯 Lin 实现，无需任何 C 库或第三方依赖。
- **零拷贝热路径**：块压缩/解压与 xxHash32 内核均标注 `@NoGC` 并直接操作原始字节指针；`*Slice` 入口避免 `List`/`String` 中转拷贝，帧压缩将块直接写入输出缓冲，块哈希表位于栈上（每次调用不分配堆表）。

## 快速示例

```lin
import lz4

fun Example() {
	let raw = lz4.BytesFromString("Hello, LZ4! Hello, LZ4! Hello, LZ4!")

	// 标准 LZ4 帧格式（含帧头与内容 xxHash32 校验）
	let compressed = lz4.Compress(raw)
	match lz4.Decompress(compressed) {
		.Ok(restored) => Println(lz4.BytesToString(restored))
		.Err(e) => Println("解压失败: " + e.ToString())
	}

	// 原始 LZ4 块格式
	let block = lz4.CompressBlock(raw)
	match lz4.DecompressBlock(block, raw.Len()) {
		.Ok(restored) => Println(lz4.BytesToString(restored))
		.Err(e) => Println("块解压失败: " + e.ToString())
	}
}
```

## 本地开发检查

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race .
lin bench . --samples 5 --time 200ms
```

## 许可证

[Apache-2.0](LICENSE)
