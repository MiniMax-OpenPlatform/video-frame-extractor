# Video Frame Extractor

视频帧提取与 AI 分析工具 - 从视频中提取关键帧并使用 AI 进行内容分析

## 功能特性

- **视频帧提取** - 从视频中按指定间隔提取帧
- **AI 图像分析** - 使用 MiniMax Vision API 分析每一帧的内容
- **视频生成** - 基于分析结果生成新的视频片段
- **纯前端实现** - 无需后端服务器，直接在浏览器中运行

## 使用方法

### 方式一：直接打开

双击 `video-frame-extractor.html` 在浏览器中打开

### 方式二：本地服务器（推荐）

```bash
# 使用 Python
python3 -m http.server 8080

# 或使用 Node.js
npx serve
```

然后访问 http://localhost:8080/video-frame-extractor.html

## 使用步骤

1. 上传视频文件
2. 设置帧提取间隔
3. 输入 MiniMax API Key
4. 点击开始分析
5. 查看分析结果或生成视频

## API 配置

使用 AI 分析功能需要 [MiniMax 开放平台](https://www.minimaxi.com/) 的 API Key。

## 技术栈

- 纯 HTML/CSS/JavaScript
- Canvas API 用于帧提取
- MiniMax Vision API 用于图像分析
- MiniMax Video API 用于视频生成

## License

MIT
