# Audiowmark 文本水印工具 - PowerShell 版本使用文档

## 下载地址

[Audiowmark](https://github.com/mojie126/AssRocket-Release/releases/tag/B2025.11.09.1631)

## 简介

`audiowmark-text.ps1` 是一个 PowerShell 脚本，用于简化 audiowmark 的文本水印操作。它可以将任意文本（包括中文）转换为十六进制水印并嵌入音频，也可以从音频中检测并解码水印。

## 特性

✅ **支持任意 UTF-8 文本**：包括中文、emoji 等  
✅ **自动转换**：文本 ↔ 十六进制自动转换  
✅ **智能去重**：自动检测并移除重复填充的水印  
✅ **乱码过滤**：自动过滤无效的乱码水印  
✅ **多水印支持**：可显示音频中的所有水印  
✅ **静默模式**：默认只输出结果，方便脚本调用  
✅ **详细模式**：使用 `-V` 显示完整信息  

## 系统要求

- Windows PowerShell 5.1 或更高版本
- audiowmark.exe（需在同目录或 PATH 中）

## 基本用法

### 1. 添加文本水印

```powershell
# 基本用法
.\audiowmark-text.ps1 add input.wav output.wav "mojie126"

# 中文水印
.\audiowmark-text.ps1 add input.wav output.wav "版权所有"

# 详细模式（显示完整信息）
.\audiowmark-text.ps1 add input.wav output.wav "test" -V
```

**输出示例（静默模式）：**
```
mojie126
```

**输出示例（详细模式 -V）：**
```
-> 原始文本: mojie126
-> 十六进制: 6d6f6a696531323636
-> 长度: 18 字符 (9 字节)
-> 添加水印...
Input:        input.wav
Output:       output.wav
Message:      6d6f6a696531323636...
[OK] 完成!
  文本: mojie126
  十六进制: 6d6f6a696531323636
```

### 2. 检测并解码水印

```powershell
# 检测单个水印（质量最高的）
.\audiowmark-text.ps1 get output.wav

# 检测所有水印
.\audiowmark-text.ps1 get output.wav -All

# 详细模式
.\audiowmark-text.ps1 get output.wav -V
.\audiowmark-text.ps1 get output.wav -All -V
```

**输出示例（静默模式）：**
```
mojie126
```

**输出示例（-All 显示所有水印）：**
```
1. mojie126
2. user123
3. test2024
```

**输出示例（详细模式 -V）：**
```
-> 检测水印...
pattern  0:00 6d6f6a696531323636... 1.507 0.170 CLIP-B
...
==========================================

-> 质量分数: 1.507
-> 检测到: 6d6f6a696531323636...
-> 去重后: 6d6f6a696531323636
[OK] 解码文本: mojie126
原始十六进制: 6d6f6a696531323636
```

### 3. 文本转十六进制

```powershell
.\audiowmark-text.ps1 text2hex "mojie126"
# 或使用短命令
.\audiowmark-text.ps1 t2h "mojie126"
```

**输出：**
```
原始文本: mojie126
十六进制: 6d6f6a696531323636
长度: 18 字符
```

### 4. 十六进制转文本

```powershell
.\audiowmark-text.ps1 hex2text 6d6f6a696531323636
# 或使用短命令
.\audiowmark-text.ps1 h2t 6d6f6a696531323636
```

**输出：**
```
十六进制: 6d6f6a696531323636
解码文本: mojie126
```

### 5. 生成文本哈希

用于长文本，生成短哈希作为水印：

```powershell
.\audiowmark-text.ps1 hash "这是一段很长的版权声明文本"
```

**输出：**
```
SHA256: a1b2c3d4e5f67890...
短哈希: a1b2c3d4e5f67890
```

## 命令参数

### 命令列表

| 命令 | 别名 | 说明 |
|------|------|------|
| `add` | - | 添加文本水印 |
| `get` | - | 检测并解码水印 |
| `text2hex` | `t2h` | 文本转十六进制 |
| `hex2text` | `h2t` | 十六进制转文本 |
| `hash` | - | 生成文本哈希 |
| `help` | - | 显示帮助信息 |

### 可选参数

| 参数 | 说明 | 适用命令 |
|------|------|----------|
| `-V` | 详细模式，显示完整信息 | 所有命令 |
| `-All` | 显示所有检测到的水印 | `get` |

## 使用场景

### 场景 1：版权保护

```powershell
# 添加版权信息
.\audiowmark-text.ps1 add original.wav protected.wav "©2024-Company"

# 验证版权
.\audiowmark-text.ps1 get protected.wav
# 输出: ©2024-Company
```

### 场景 2：用户追踪

```powershell
# 为不同用户添加唯一标识
.\audiowmark-text.ps1 add music.wav user001.wav "user001"
.\audiowmark-text.ps1 add music.wav user002.wav "user002"

# 检测泄露来源
.\audiowmark-text.ps1 get leaked.wav
# 输出: user001
```

### 场景 3：批量处理

```powershell
# 批量添加水印
$files = Get-ChildItem *.wav
foreach ($file in $files) {
    $output = "watermarked_$($file.Name)"
    .\audiowmark-text.ps1 add $file.FullName $output "batch_$(Get-Date -Format 'yyyyMMdd')"
}

# 批量检测
Get-ChildItem watermarked_*.wav | ForEach-Object {
    $watermark = .\audiowmark-text.ps1 get $_.FullName
    Write-Host "$($_.Name): $watermark"
}
```

### 场景 4：多重水印

```powershell
# 在不同位置添加多个水印
.\audiowmark-text.ps1 add input.wav temp1.wav "author:张三"
.\audiowmark-text.ps1 add temp1.wav output.wav "date:2024"

# 检测所有水印
.\audiowmark-text.ps1 get output.wav -All
# 输出:
# 1. author:张三
# 2. date:2024
```

### 场景 5：管道处理

```powershell
# 提取水印并保存到文件
.\audiowmark-text.ps1 get audio.wav | Out-File watermark.txt

# 条件处理
$watermark = .\audiowmark-text.ps1 get audio.wav
if ($watermark -eq "authorized") {
    Write-Host "授权文件"
} else {
    Write-Host "未授权: $watermark"
}
```

## 限制与注意事项

### 水印长度限制

- **最大长度**：32 个十六进制字符（16 字节）
- **中文字符**：一个中文字符通常占 3 字节（6 个十六进制字符）
- **建议**：
  - 英文：最多 16 个字符
  - 中文：最多 5 个字符
  - 混合：根据实际字节数计算

**示例：**
```powershell
# ✅ 可以
.\audiowmark-text.ps1 add in.wav out.wav "user123"      # 7 字节
.\audiowmark-text.ps1 add in.wav out.wav "版权"         # 6 字节
.\audiowmark-text.ps1 add in.wav out.wav "©2024-ABC"    # 11 字节

# ❌ 太长
.\audiowmark-text.ps1 add in.wav out.wav "这是一段很长的版权声明"  # 超过 16 字节
```

### 长文本解决方案

使用哈希值：

```powershell
# 1. 生成短哈希
.\audiowmark-text.ps1 hash "这是一段很长的版权声明文本"
# 输出: 短哈希: a1b2c3d4e5f67890

# 2. 使用短哈希作为水印
.\audiowmark-text.ps1 add input.wav output.wav "a1b2c3d4e5f67890"

# 3. 在数据库中维护映射关系
# a1b2c3d4e5f67890 -> "这是一段很长的版权声明文本"
```

### 音频要求

- **格式**：WAV（推荐）、FLAC、OGG 等
- **长度**：至少 3-5 秒
- **质量**：避免过度压缩
- **采样率**：44100 Hz 或 48000 Hz（推荐）

### 水印鲁棒性

水印可以抵抗：
- ✅ MP3/AAC 有损压缩（128kbps 以上）
- ✅ 音量调整
- ✅ 重采样
- ✅ 裁剪（保留足够长度）

水印可能失效：
- ❌ 极低比特率压缩（< 64kbps）
- ❌ 时间拉伸/变速
- ❌ 严重失真

## 高级技巧

### 1. 调整水印强度

虽然脚本不直接支持，但可以直接调用 audiowmark：

```powershell
# 更强的水印（更鲁棒，但可能可听）
$hex = .\audiowmark-text.ps1 text2hex "test" | Select-String "十六进制: (\w+)" | ForEach-Object { $_.Matches.Groups[1].Value }
.\audiowmark.exe add --strength 15 input.wav output.wav $hex

# 更弱的水印（更隐蔽）
.\audiowmark.exe add --strength 8 input.wav output.wav $hex
```

### 2. 结构化数据

使用 JSON 格式（需压缩）：

```powershell
$data = @{
    user = "mojie126"
    date = "2024-01-01"
    license = "premium"
} | ConvertTo-Json -Compress

.\audiowmark-text.ps1 add input.wav output.wav $data
```

### 3. 时间戳水印

```powershell
$timestamp = [DateTimeOffset]::UtcNow.ToUnixTimeSeconds()
$hex = [Convert]::ToString($timestamp, 16)
.\audiowmark.exe add input.wav output.wav $hex

# 解码
$hex = .\audiowmark-text.ps1 get output.wav -V | Select-String "原始十六进制: (\w+)" | ForEach-Object { $_.Matches.Groups[1].Value }
$timestamp = [Convert]::ToInt64($hex, 16)
$date = [DateTimeOffset]::FromUnixTimeSeconds($timestamp).LocalDateTime
Write-Host "水印时间: $date"
```

### 4. 自动化脚本示例

**监控文件夹并自动添加水印：**

```powershell
# watch-and-watermark.ps1
$watchFolder = "C:\Music\Input"
$outputFolder = "C:\Music\Watermarked"

$watcher = New-Object System.IO.FileSystemWatcher
$watcher.Path = $watchFolder
$watcher.Filter = "*.wav"
$watcher.EnableRaisingEvents = $true

$action = {
    $file = $Event.SourceEventArgs.FullPath
    $filename = Split-Path $file -Leaf
    $output = Join-Path $outputFolder $filename
    
    Write-Host "处理: $filename"
    .\audiowmark-text.ps1 add $file $output "auto_$(Get-Date -Format 'yyyyMMdd_HHmmss')"
    Write-Host "完成: $filename"
}

Register-ObjectEvent $watcher "Created" -Action $action

Write-Host "监控中... 按 Ctrl+C 停止"
while ($true) { Start-Sleep 1 }
```

## 故障排除

### 问题 1：未找到 audiowmark.exe

**错误：**
```
错误: 未找到 audiowmark.exe
```

**解决：**
1. 确保 `audiowmark.exe` 在脚本同目录
2. 或修改脚本第 10 行：
   ```powershell
   $AUDIOWMARK = "C:\path\to\audiowmark.exe"
   ```

### 问题 2：检测不到水印

**可能原因：**
- 音频太短（< 3 秒）
- 音频质量太差
- 水印强度太低

**解决：**
```powershell
# 使用详细模式查看检测结果
.\audiowmark-text.ps1 get audio.wav -V

# 尝试更强的水印
.\audiowmark.exe add --strength 12 input.wav output.wav <hex>
```

### 问题 3：显示乱码

脚本会自动过滤乱码，如果仍显示乱码：

```powershell
# 使用详细模式查看原始十六进制
.\audiowmark-text.ps1 get audio.wav -V

# 手动解码
.\audiowmark-text.ps1 hex2text <十六进制>
```

### 问题 4：文本太长

**错误：**
```
错误: 文本太长
```

**解决：**
```powershell
# 使用哈希
.\audiowmark-text.ps1 hash "很长的文本..."
# 使用输出的短哈希作为水印
```

## 性能优化

### 批量处理优化

```powershell
# 并行处理（PowerShell 7+）
$files = Get-ChildItem *.wav
$files | ForEach-Object -Parallel {
    & ".\audiowmark-text.ps1" add $_.FullName "out_$($_.Name)" "batch"
} -ThrottleLimit 4
```

### 静默模式用于脚本

```powershell
# 默认就是静默模式，只输出结果
$watermark = .\audiowmark-text.ps1 get audio.wav

# 检查结果
if ($watermark) {
    Write-Host "检测到水印: $watermark"
}
```

## 最佳实践

1. **使用短标识符**：如 "user123"、"id-001"
2. **记录映射关系**：维护数据库记录水印和完整信息的对应
3. **测试鲁棒性**：添加水印后测试各种压缩和处理
4. **备份原文件**：始终保留未加水印的原始文件
5. **使用版本控制**：记录水印版本和时间戳

## 水印格式说明

### 为什么是十六进制？

Audiowmark 的水印以二进制位的形式嵌入到音频频谱中，十六进制是二进制的紧凑表示形式。本脚本自动处理文本和十六进制之间的转换。

### 文本编码示例

| 文本 | 十六进制 | 长度 |
|------|----------|------|
| mojie126 | 6d6f6a696531323636 | 18 字符 (9 字节) |
| user123 | 75736572313233 | 14 字符 (7 字节) |
| ©2024 | c2a932303234 | 12 字符 (6 字节) |
| 中文 | e4b8ade69687 | 12 字符 (6 字节) |

### 在线转换工具

如果需要手动转换：

1. **文本转十六进制**：https://www.rapidtables.com/convert/number/ascii-to-hex.html
2. **十六进制转文本**：https://www.rapidtables.com/convert/number/hex-to-ascii.html

## 支持的音频格式

### 直接支持（通过 libsndfile）

**无损格式：**
- WAV (.wav) - PCM，最常用
- FLAC (.flac) - 无损压缩
- AIFF (.aif, .aiff) - Apple 音频格式
- AU (.au) - Sun/NeXT 音频格式

**有损格式：**
- OGG Vorbis (.ogg) - 开源有损压缩
- MP3 (.mp3) - 通过 libmpg123（仅读取）

### 不直接支持的格式

需要通过 FFmpeg 转换：

- AC3 (.ac3) - Dolby Digital
- AAC (.aac, .m4a) - Advanced Audio Coding
- WMA (.wma) - Windows Media Audio
- OPUS (.opus) - 现代有损编码

### 视频格式

需要先提取音轨：MP4, MKV, AVI, MOV, WebM, FLV

### 格式转换示例

```powershell
# AC3 转 WAV
ffmpeg -i input.ac3 temp.wav
.\audiowmark-text.ps1 add temp.wav watermarked.wav "message"
ffmpeg -i watermarked.wav output.ac3

# 从视频提取音频
ffmpeg -i video.mp4 -vn audio.wav
.\audiowmark-text.ps1 add audio.wav watermarked.wav "message"
ffmpeg -i video.mp4 -i watermarked.wav -c:v copy -c:a aac -map 0:v:0 -map 1:a:0 output.mp4
```

### 格式选择建议

**推荐用于水印：**
1. WAV - 无损，兼容性最好
2. FLAC - 无损压缩，文件较小
3. OGG - 有损但开源，质量好

**不推荐：**
- MP3 - 多次编解码会损失质量
- 低比特率格式 - 可能导致水印失效

## 常见问题

### Q: 为什么不能直接用文本？

A: Audiowmark 在频谱中嵌入二进制位，十六进制是二进制的表示形式。本脚本自动处理转换。

### Q: 中文可以用吗？

A: 可以！中文会被转换为 UTF-8 编码的十六进制。例如 "中文" → "e4b8ade69687"

### Q: 水印会被压缩破坏吗？

A: Audiowmark 设计为对 MP3/AAC 等有损压缩（128kbps 以上）具有鲁棒性。但极低比特率可能导致失效。

### Q: 如何存储长文本？

A: 使用哈希值作为水印，在数据库中维护哈希到完整文本的映射。

### Q: 水印可以被移除吗？

A: 理论上可以，但需要知道水印的具体位置和算法。正常的音频处理不会移除水印。

### Q: 为什么不支持 AC3/AAC？

A: 这些是专有编解码器，libsndfile 不支持。需要使用 FFmpeg 转换。

### Q: 视频文件怎么处理？

A: 需要先提取音轨，添加水印后再合并回视频（参见"格式转换示例"）。
