# OpenClaw PNG 图片识别问题修复

**问题描述**：通过 OpenClaw 前端上传的 PNG 图片无法被正确识别/显示

**环境**：OpenClaw Gateway + 前端网页上传

---

## 问题现象

1. 通过 OpenClaw 前端上传 PNG 图片
2. 图片保存到 `media/inbound/` 目录
3. 使用 `read` 工具查看图片显示为空白
4. AI 模型无法识别图片内容

---

## 排查过程

### 1. 初步检查
- PNG 文件结构完整（IHDR、IDAT、IEND 都正确）
- 文件大小正常 (46KB)

### 2. 用 Python 分析
```python
from PIL import Image
img = Image.open('problem.png')
arr = np.array(img)
# 读取结果显示为空白
```

### 3. 手动解析 PNG 原始数据
```python
import zlib
# 直接解压 IDAT 数据
decompressed = zlib.decompress(combined_idat)
# 手动重建图片 → 内容完整！
```

### 4. 关键发现
检查 PNG 的 filter type：
- **问题图片**：所有 269 行都使用 filter=2 (Sub)
- **正常图片**：混合使用 filter 0, 1, 2, 4

```
问题图片: {2: 269}  # 100% 使用 Sub filter
正常图片: {2: 1, 251: 1, 255: 2, 0: 6}  # 混合使用
```

### 5. 根因
PNG 编码不符合标准规范。虽然 zlib 直接解压能正确处理，但某些 PNG 解码器（Pillow、OpenClaw 的 read 工具）无法正确应用 Sub filter (filter=2)。

---

## 解决方案

修改 `src/media/store.ts`，在保存 PNG 时用 sharp 重新编码：

```typescript
// src/media/store.ts
export async function saveMediaBuffer(
  buffer: Buffer,
  contentType?: string,
  subdir = "inbound",
  maxBytes = MAX_BYTES,
  originalFilename?: string,
): Promise<SavedMedia> {
  // ... 原有逻辑 ...

  // Re-encode PNG images with sharp to ensure standard-compliant encoding
  // This fixes issues with non-standard filter types that cause display problems
  let finalBuffer = buffer;
  if (mime === "image/png") {
    try {
      const sharp = (await import("sharp")).default;
      finalBuffer = await sharp(buffer).png({ compressionLevel: 6 }).toBuffer();
    } catch {
      // If sharp fails, fall back to original buffer
      finalBuffer = buffer;
    }
  }

  // 保存 finalBuffer 而不是原始 buffer
  await writeSavedMediaBuffer({ dir, id, buffer: finalBuffer });
  return buildSavedMediaResult({ dir, id, size: finalBuffer.byteLength, contentType: mime });
}
```

---

## 修复效果

修复后：
- PNG 图片使用标准 filter 类型混合
- 前端显示正常
- AI 模型识别正常

---

## 相关文件

- `/src/media/store.ts` - 修改了 `saveMediaBuffer` 函数

---

## 排查工具

诊断过程中使用的 Python 脚本（仅供参考）：

```python
import struct
import zlib
from PIL import Image

# 1. 读取并检查图片
with open('image.png', 'rb') as f:
    data = f.read()

# 2. 解析 PNG 找到 IDAT chunks
idat_chunks = []
pos = 8
while pos < len(data):
    length = struct.unpack('>I', data[pos:pos+4])[0]
    chunk_type = data[pos+4:pos+8]
    if chunk_type == b'IDAT':
        idat_chunks.append(data[pos+8:pos+8+length])
    pos += 12 + length

# 3. 解压并检查 filter
decompressed = zlib.decompress(b''.join(idat_chunks))
row_size = 1 + width * 3

filters = {}
for i in range(len(decompressed) // row_size):
    f = decompressed[i * row_size]
    filters[f] = filters.get(f, 0) + 1

print(f'Filter types: {filters}')
```

---

*修复时间：2026-04-08*
*OpenClaw 版本：2026.3.24*