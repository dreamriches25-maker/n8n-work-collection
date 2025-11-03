# n8n 诗词短视频自动化工作流集合

## 项目概述

这是一个基于 n8n 的自动化工作流集合，专门用于将中国古典诗词转化为短视频内容。项目包含三个独立但互补的工作流，覆盖从图片生成、视频合成到批量上传的完整生产流程。通过 AI 技术和云服务集成，实现了从诗词输入到视频发布的全自动化管道。

## 核心工作流

### 1. Poem Shorts (主工作流) - `Poem-Shorts-mvp1.json`

**完整的端到端诗词短视频生成流水线**

- 📝 **智能内容生成**：使用 DeepSeek V3.1 生成诗词原文、视频分镜脚本和图片提示词
- 🎨 **AI 图片创作**：基于 Gemini 2.5 Flash Image 生成中国古风卡通风格的图片
- 🎬 **自动视频合成**：通过 MoneyPrinterPro API 生成专业竖屏短视频
- ✅ **人工审核机制**：邮件审批流程确保视频质量
- 📤 **自动发布**：审核通过后自动上传至 YouTube
- 📊 **状态追踪**：Google Sheets 记录处理进度和完成标志

### 2. Image-2-Video (子工作流) - `Image-2-Video.json`

**轻量级图片素材到视频的转换工具**

- 🖼️ **素材复用**：基于已有图片资源快速生成视频
- ⚡ **灵活配置**：支持自定义每个镜头的时长
- 🔧 **独立运行**：可作为独立工具或与主工作流配合使用

### 3. Batch Videos Upload (辅助工作流) - `Batch-Videos-Upload.json`

**批量视频上传到 YouTube 的专用工具**

- 📦 **批量处理**：一次性上传多个视频文件
- 📝 **AI 描述生成**：自动为每个视频生成 YouTube 描述
- 🎯 **简化流程**：专注于发布环节，提高效率

## 技术架构

### 核心组件

1. **AI 模型服务**
   - DeepSeek V3.1 (通过 OpenRouter)：脚本和提示词生成
   - Google Gemini 2.5 Flash Image：图片生成
   - MoneyPrinterPro：视频合成

2. **云服务集成**
   - Google Drive：文件存储和管理
   - Google Sheets：数据记录、任务队列和状态追踪
   - Gmail：审批通知
   - YouTube：视频发布平台

3. **工作流引擎**
   - n8n：自动化工作流编排
   - Docker：本地文件存储和 API 服务

## 主工作流详细流程

### 阶段 1：数据输入和准备

1. **从 Google Sheets 读取任务**
   - 读取诗词列表（标题、作者、类型、首句等）
   - 过滤未完成的任务（完成标签 = 0）
   - 支持批量处理

2. **内容准备**
   - AI 生成诗词原文内容
   - AI 生成 YouTube 视频描述
   - 创建本地存储文件夹 (`/mnt/{文件夹名字}/`)

### 阶段 2：视频素材生成

3. **脚本创作**
   - AI 生成视频分镜脚本（基于诗词内容）
   - 可选：保存到 Google Sheets 备份

4. **图片提示词生成**
   - 基于分镜脚本生成中英文图片提示词
   - 统一视觉风格（中国古风卡通风格，1024x1024）
   - 提取英文提示词用于图片生成

5. **图片生成**
   - 循环调用 Gemini API 生成图片
   - 按序列号命名（1-标题.png, 2-标题.png...）
   - 保存到本地磁盘（`/mnt/{文件夹名字}/`）
   - 可选：同步上传到 Google Drive

### 阶段 3：视频合成

6. **素材整理**
   - 扫描本地图片文件（支持 png, jpg, jpeg, gif, webp）
   - 配置每个镜头的时长（支持自定义配置）
   - 构建视频合成请求体（包含诗词原文作为旁白）

7. **视频生成**
   - 调用 MoneyPrinterPro API 提交任务
   - 每 10 秒轮询检查生成进度
   - 进度达到 100% 后下载完成的视频文件
   - 写入本地磁盘（`/mnt/{文件夹名字}/{诗词标题}.mp4`）

### 阶段 4：审核和发布

8. **质量审核**
   - 上传视频到 Google Drive（Peom-Shorts-Check 文件夹）
   - 发送 Gmail 审批邮件（包含视频下载链接）
   - 等待用户点击 Approval 或 Decline（45 分钟超时）

9. **YouTube 发布**（仅在审核通过后）
   - 从本地磁盘读取视频文件
   - 上传至 YouTube（标题格式：{诗词标题} - 诗意东方-Poetic East·AI Vision）
   - 分类：24（娱乐），区域：CA（加拿大）
   - 更新 Google Sheets 中该诗词的完成标志为 1

## 关键节点说明

### 主工作流 (Poem Shorts) 节点

| 节点名称                                            | 功能描述                           |
| --------------------------------------------------- | ---------------------------------- |
| `When clicking 'Execute workflow'`                  | 手动触发器                         |
| `Read Input Data from Sheet`                        | 从 Google Sheets 读取待处理的诗词 |
| `PoemContent`                                       | AI 生成诗词原文                    |
| `Generate Video Description`                        | AI 生成 YouTube 视频描述           |
| `Create Subfolder for Images`                       | 创建本地存储文件夹                 |
| `AI Generate Video Clips Prompt`                    | 生成视频分镜脚本                   |
| `AI Generate Images Prompts based on Video Clips`   | 生成图片提示词                     |
| `Extract Prompt from AI Output`                     | 提取英文提示词                     |
| `Split Out` + `Loop Over Items`                     | 循环处理每个图片提示词             |
| `Generate an image`                                 | Gemini 图片生成                    |
| `Create Sequence Number for File Name`              | 生成序列化文件名                   |
| `Read/Write Files from Disk`                        | 保存图片到本地                     |
| `Check All Resource Files`                          | 扫描图片文件                       |
| `durationConfig`                                    | 配置镜头时长                       |
| `Create Request Body`                               | 构建视频合成请求                   |
| `Call MoneyPrinterTurbo API`                        | 提交视频合成任务                   |
| `Pause 10 Seconds` + `Check Job Status and Progress` | 轮询检查视频生成进度               |
| `If-Video Generation Status`                        | 判断视频是否完成                   |
| `Download the Video`                                | 下载视频文件                       |
| `Write Video to Local Directory`                    | 保存视频到本地                     |
| `Upload To Google Drive`                            | 上传视频到 Google Drive            |
| `Send Validation Email for Approval`                | 发送审批邮件                       |
| `If-Approval or Decline`                            | 判断审批结果                       |
| `Read Video File from Local Disk`                   | 读取视频文件                       |
| `Upload The video`                                  | 上传到 YouTube                     |
| `Update Flag row in sheet`                          | 更新完成标志                       |

### 自定义代码节点

- **Extract Prompt from AI Output**：从 AI 生成的表格中提取包含 "Ancient" 关键词的英文提示词
- **Create Sequence Number for File Name**：生成序列号和文件名，清理非法字符
- **Create Request Body**：构建视频合成 API 请求体，支持灵活的镜头时长配置

## 配置参数

### 视频参数

```json
{
  "video_aspect": "9:16",           // 竖屏
  "video_concat_mode": "sequential", // 顺序播放
  "video_transition_mode": "FadeIn", // 淡入转场
  "video_clip_duration": 4,          // 默认镜头时长（秒）
  "video_language": "zh",            // 中文
  "voice_name": "zh-CN-YunyangNeural-Male",
  "voice_volume": 1.0,
  "voice_rate": 0.6,
  "bgm_volume": 0.2,
  "subtitle_enabled": true,
  "subtitle_position": "bottom",
  "font_size": 60
}
```

### 图片参数

- 风格：中国古风卡通
- 尺寸：1024x1024 (1:1)
- 视角：第一人称航拍
- 色调：晨光金黄到清朗碧蓝的渐变

### 镜头时长配置

支持三种配置方式（在 `durationConfig` 节点）：

```json
{
  "durationConfig": {
    "default": 3,                    // 默认时长（秒）
    "byIndex": {                     // 按索引配置
      "0": 4,                        // 第一张图片 4 秒
      "5": 1                         // 第六张图片 1 秒
    },
    "byFileName": {                  // 按文件名配置
      "1-早发白帝城.png": 5
    },
    "durations": [4, 3, 3, 2]        // 数组方式配置
  }
}
```

## 安装和配置

### 前置要求

- n8n 实例（v1.0 及以上）
- Docker 环境（用于本地文件存储和 MoneyPrinterPro）
- 相关 API 密钥和凭证：
  - OpenRouter API 密钥
  - Google Cloud 凭证（Drive、Sheets、YouTube、Gmail OAuth2）
  - Google Gemini API 密钥
  - MoneyPrinterPro 本地服务（`http://host.docker.internal:8080`）

### 环境配置

1. **导入工作流**
   - 将三个 JSON 文件分别导入 n8n
   - 主工作流标签：Application Tool
   - 子工作流标签：Sub Workflow, Backend Service

2. **配置凭证**
   - Google OAuth2：配置 Drive、Sheets、YouTube、Gmail 访问
   - OpenRouter API：设置 API 密钥
   - Google Gemini API：设置 PaLM API 凭证

3. **目录权限**
   - 确保 `/mnt/` 目录有写权限
   - 配置 Docker 卷映射：`/mnt/` → `/app/n8n_shared/`

4. **Google Sheets 准备**
   - 创建诗词列表表格（包含字段：序号、请输入诗词标题、作者、类型、文件夹名字、首句诗词内容、完成标签）
   - 完成标签默认为 0，处理完成后自动更新为 1

5. **MoneyPrinterPro 配置**
   - 启动 MoneyPrinterPro 本地服务
   - 确保可通过 `http://host.docker.internal:8080` 访问

## 使用说明

### 方式 1：使用主工作流（推荐）

1. 在 Google Sheets 中准备诗词列表
2. 点击工作流中的 "Execute workflow" 手动触发器
3. 系统自动：
   - 读取第一个未完成的诗词
   - 生成图片素材（约 5-10 分钟）
   - 合成视频（约 2-5 分钟）
   - 发送审批邮件
4. 检查邮件中的视频链接，点击 Approval 或 Decline
5. 审批通过后自动上传到 YouTube 并更新完成标志

### 方式 2：使用 Image-2-Video 子工作流

适用于已有图片素材的场景：

1. 将图片文件放置到 `/mnt/{文件夹名}/` 目录
2. 触发表单输入（peomDir、标题、作者、首句、类型）
3. 系统自动生成视频并保存到本地

### 方式 3：使用 Batch Videos Upload

适用于批量上传已生成的视频：

1. 触发表单输入（标题、作者、类型、首句、文件夹）
2. 系统自动：
   - AI 生成视频描述
   - 读取本地视频文件
   - 上传到 YouTube

## 文件组织结构

```
/mnt/
├── {文件夹名字1}/
│   ├── 1-{诗词标题}.png
│   ├── 2-{诗词标题}.png
│   ├── 3-{诗词标题}.png
│   └── {诗词标题}.mp4
├── {文件夹名字2}/
│   ├── 1-{诗词标题}.png
│   └── ...
└── ...
```

## 故障排除

### 常见问题

1. **图片生成失败**
   - 检查 Gemini API 配额和密钥
   - 验证提示词格式（应包含 "Ancient" 关键词）
   - 检查网络连接

2. **视频合成错误**
   - 确认 MoneyPrinterPro 服务状态
   - 检查图片文件路径（`/mnt/` 和 `/app/n8n_shared/` 映射）
   - 验证图片文件格式（支持 png, jpg, jpeg, gif, webp）

3. **权限问题**
   - 验证 Google API 权限范围（Drive, Sheets, YouTube, Gmail）
   - 检查本地目录 `/mnt/` 的读写权限
   - 确认 Docker 容器配置

4. **审批邮件未收到**
   - 检查 Gmail OAuth2 凭证
   - 确认收件人邮箱地址
   - 检查垃圾邮件文件夹

5. **YouTube 上传失败**
   - 验证 YouTube OAuth2 权限
   - 检查视频文件大小和格式
   - 确认 YouTube API 配额

### 日志查看

- 通过 n8n 执行历史查看详细日志
- 检查各节点的输入输出数据
- 使用 "Pin data" 功能测试特定节点

## 版本历史

### v3.0 (最新)
- ✨ 新增：Google Sheets 任务队列和状态管理
- ✨ 新增：自动更新完成标志功能
- ✨ 新增：邮件审批流程
- 🔧 优化：从表单输入改为 Google Sheets 批量读取

### v2.0
- ✨ 新增：自定义镜头时长配置
- ✨ 新增：诗词原文内容生成
- ✨ 新增：YouTube 视频描述生成
- ✨ 新增：视频本地存储功能
- ✨ 新增：YouTube 自动上传
- 🆕 新增：Image-2-Video 子工作流
- 🆕 新增：Batch Videos Upload 辅助工作流

### v1.0 (MVP)
- 🎉 初始版本：图片和视频自动生成
- 基础功能：AI 脚本生成、图片生成、视频合成
- Google Drive 和 Google Sheets 集成

## 扩展建议

1. **多诗词并行处理**
   - 使用 Split In Batches 节点实现批量处理
   - 控制并发数量避免 API 限流

2. **自定义视觉风格**
   - 修改图片提示词模板
   - 调整 Gemini 生成参数

3. **多平台发布支持**
   - 添加抖音、快手等平台的上传节点
   - 适配不同平台的视频规格

4. **质量优化**
   - 添加图片质量检查节点
   - 实现视频预览和多次重试机制
   - 缓存已生成的图片和视频

5. **成本优化**
   - 监控 API 使用量
   - 实现图片复用机制
   - 优化提示词减少生成次数

## 许可证

本项目仅供学习和个人使用。商业使用请确保遵守相关 API 的服务条款和版权规定。

## 支持

如遇到技术问题，请检查：

1. [n8n 官方文档](https://docs.n8n.io/)
2. [OpenRouter API 文档](https://openrouter.ai/docs)
3. [Google Cloud API 文档](https://cloud.google.com/apis)
4. [MoneyPrinterPro 项目](https://github.com/harry0703/MoneyPrinterTurbo)
5. 工作流节点的配置说明和错误提示

------

# Poem Shorts - Classical Chinese Poetry Short Video Generator

## Project Overview

This is an n8n-based automation workflow collection designed to transform classical Chinese poetry into short-form video content. The project consists of three independent but complementary workflows, covering the complete production pipeline from image generation, video synthesis to batch uploading. Through AI technologies and cloud service integration, it achieves full automation from poetry input to video publishing.

## Core Workflows

### 1. Poem Shorts (Main Workflow) - `Poem-Shorts-mvp1.json`

**Complete end-to-end poetry short video generation pipeline**

- 📝 **Intelligent Content Generation**: Uses DeepSeek V3.1 to generate original poetry text, video storyboards, and image prompts
- 🎨 **AI Image Creation**: Creates Chinese ancient-style cartoon images using Gemini 2.5 Flash Image
- 🎬 **Automated Video Synthesis**: Generates professional vertical videos via MoneyPrinterPro API
- ✅ **Manual Review Mechanism**: Email approval process ensures video quality
- 📤 **Automatic Publishing**: Automatically uploads to YouTube after approval
- 📊 **Status Tracking**: Google Sheets records processing progress and completion flags

### 2. Image-2-Video (Sub-workflow) - `Image-2-Video.json`

**Lightweight image-to-video conversion tool**

- 🖼️ **Material Reuse**: Quickly generates videos from existing image resources
- ⚡ **Flexible Configuration**: Supports custom duration for each clip
- 🔧 **Standalone Operation**: Can be used independently or with the main workflow

### 3. Batch Videos Upload (Auxiliary Workflow) - `Batch-Videos-Upload.json`

**Dedicated tool for batch uploading videos to YouTube**

- 📦 **Batch Processing**: Uploads multiple video files at once
- 📝 **AI Description Generation**: Automatically generates YouTube descriptions for each video
- 🎯 **Streamlined Process**: Focuses on publishing stage for improved efficiency

## Technical Architecture

### Core Components

1. **AI Model Services**
   - DeepSeek V3.1 (via OpenRouter): Script and prompt generation
   - Google Gemini 2.5 Flash Image: Image generation
   - MoneyPrinterPro: Video synthesis

2. **Cloud Service Integration**
   - Google Drive: File storage and management
   - Google Sheets: Data logging, task queue, and status tracking
   - Gmail: Approval notifications
   - YouTube: Video publishing platform

3. **Workflow Engine**
   - n8n: Automation workflow orchestration
   - Docker: Local file storage and API services

## Main Workflow Detailed Process

### Phase 1: Data Input and Preparation

1. **Read Tasks from Google Sheets**
   - Reads poetry list (title, author, type, first line, etc.)
   - Filters incomplete tasks (completion flag = 0)
   - Supports batch processing

2. **Content Preparation**
   - AI generates original poetry content
   - AI generates YouTube video description
   - Creates local storage folder (`/mnt/{folder_name}/`)

### Phase 2: Video Material Generation

3. **Script Creation**
   - AI generates video storyboard script (based on poetry content)
   - Optional: Saves to Google Sheets for backup

4. **Image Prompt Generation**
   - Generates Chinese/English image prompts based on storyboard
   - Unified visual style (Chinese ancient cartoon style, 1024x1024)
   - Extracts English prompts for image generation

5. **Image Generation**
   - Loops through Gemini API calls to generate images
   - Names with sequence numbers (1-title.png, 2-title.png...)
   - Saves to local disk (`/mnt/{folder_name}/`)
   - Optional: Syncs to Google Drive

### Phase 3: Video Synthesis

6. **Material Organization**
   - Scans local image files (supports png, jpg, jpeg, gif, webp)
   - Configures duration for each clip (supports custom configuration)
   - Builds video synthesis request body (includes poetry text as voiceover)

7. **Video Generation**
   - Calls MoneyPrinterPro API to submit task
   - Polls progress every 10 seconds
   - Downloads completed video when progress reaches 100%
   - Writes to local disk (`/mnt/{folder_name}/{poetry_title}.mp4`)

### Phase 4: Review and Publishing

8. **Quality Review**
   - Uploads video to Google Drive (Peom-Shorts-Check folder)
   - Sends Gmail approval email (includes video download link)
   - Waits for user to click Approval or Decline (45-minute timeout)

9. **YouTube Publishing** (only after approval)
   - Reads video file from local disk
   - Uploads to YouTube (title format: {Poetry Title} - Poetic East·AI Vision)
   - Category: 24 (Entertainment), Region: CA (Canada)
   - Updates completion flag to 1 in Google Sheets

## Key Nodes Description

### Main Workflow (Poem Shorts) Nodes

| Node Name                                           | Function Description                     |
| --------------------------------------------------- | ---------------------------------------- |
| `When clicking 'Execute workflow'`                  | Manual trigger                           |
| `Read Input Data from Sheet`                        | Reads pending poetry from Google Sheets  |
| `PoemContent`                                       | AI generates original poetry text        |
| `Generate Video Description`                        | AI generates YouTube video description   |
| `Create Subfolder for Images`                       | Creates local storage folder             |
| `AI Generate Video Clips Prompt`                    | Generates video storyboard script        |
| `AI Generate Images Prompts based on Video Clips`   | Generates image prompts                  |
| `Extract Prompt from AI Output`                     | Extracts English prompts                 |
| `Split Out` + `Loop Over Items`                     | Loops through each image prompt          |
| `Generate an image`                                 | Gemini image generation                  |
| `Create Sequence Number for File Name`              | Generates sequential filenames           |
| `Read/Write Files from Disk`                        | Saves images locally                     |
| `Check All Resource Files`                          | Scans image files                        |
| `durationConfig`                                    | Configures clip durations                |
| `Create Request Body`                               | Builds video synthesis request           |
| `Call MoneyPrinterTurbo API`                        | Submits video synthesis task             |
| `Pause 10 Seconds` + `Check Job Status and Progress` | Polls video generation progress          |
| `If-Video Generation Status`                        | Checks if video is complete              |
| `Download the Video`                                | Downloads video file                     |
| `Write Video to Local Directory`                    | Saves video locally                      |
| `Upload To Google Drive`                            | Uploads video to Google Drive            |
| `Send Validation Email for Approval`                | Sends approval email                     |
| `If-Approval or Decline`                            | Checks approval result                   |
| `Read Video File from Local Disk`                   | Reads video file                         |
| `Upload The video`                                  | Uploads to YouTube                       |
| `Update Flag row in sheet`                          | Updates completion flag                  |

### Custom Code Nodes

- **Extract Prompt from AI Output**: Extracts English prompts containing "Ancient" keyword from AI-generated tables
- **Create Sequence Number for File Name**: Generates sequence numbers and filenames, sanitizes illegal characters
- **Create Request Body**: Builds video synthesis API request body, supports flexible clip duration configuration

## Configuration Parameters

### Video Parameters

```json
{
  "video_aspect": "9:16",           // Vertical
  "video_concat_mode": "sequential", // Sequential playback
  "video_transition_mode": "FadeIn", // FadeIn transition
  "video_clip_duration": 4,          // Default clip duration (seconds)
  "video_language": "zh",            // Chinese
  "voice_name": "zh-CN-YunyangNeural-Male",
  "voice_volume": 1.0,
  "voice_rate": 0.6,
  "bgm_volume": 0.2,
  "subtitle_enabled": true,
  "subtitle_position": "bottom",
  "font_size": 60
}
```

### Image Parameters

- Style: Chinese ancient cartoon
- Size: 1024x1024 (1:1)
- Perspective: First-person aerial view
- Color scheme: Gradient from morning golden to clear blue

### Clip Duration Configuration

Supports three configuration methods (in `durationConfig` node):

```json
{
  "durationConfig": {
    "default": 3,                    // Default duration (seconds)
    "byIndex": {                     // Configure by index
      "0": 4,                        // First image 4 seconds
      "5": 1                         // Sixth image 1 second
    },
    "byFileName": {                  // Configure by filename
      "1-early-departure.png": 5
    },
    "durations": [4, 3, 3, 2]        // Array configuration
  }
}
```

## Installation & Configuration

### Prerequisites

- n8n instance (v1.0 and above)
- Docker environment (for local file storage and MoneyPrinterPro)
- Required API keys and credentials:
  - OpenRouter API key
  - Google Cloud credentials (Drive, Sheets, YouTube, Gmail OAuth2)
  - Google Gemini API key
  - MoneyPrinterPro local service (`http://host.docker.internal:8080`)

### Environment Setup

1. **Import Workflows**
   - Import all three JSON files into n8n separately
   - Main workflow tag: Application Tool
   - Sub-workflow tags: Sub Workflow, Backend Service

2. **Configure Credentials**
   - Google OAuth2: Configure Drive, Sheets, YouTube, Gmail access
   - OpenRouter API: Set API key
   - Google Gemini API: Set PaLM API credentials

3. **Directory Permissions**
   - Ensure `/mnt/` directory has write permissions
   - Configure Docker volume mapping: `/mnt/` → `/app/n8n_shared/`

4. **Google Sheets Preparation**
   - Create poetry list spreadsheet (fields: 序号, 请输入诗词标题, 作者, 类型, 文件夹名字, 首句诗词内容, 完成标签)
   - Completion flag defaults to 0, automatically updates to 1 when processed

5. **MoneyPrinterPro Configuration**
   - Start MoneyPrinterPro local service
   - Ensure accessible via `http://host.docker.internal:8080`

## Usage Instructions

### Method 1: Using Main Workflow (Recommended)

1. Prepare poetry list in Google Sheets
2. Click "Execute workflow" manual trigger in workflow
3. System automatically:
   - Reads first incomplete poetry
   - Generates image materials (approx. 5-10 minutes)
   - Synthesizes video (approx. 2-5 minutes)
   - Sends approval email
4. Check video link in email, click Approval or Decline
5. After approval, automatically uploads to YouTube and updates completion flag

### Method 2: Using Image-2-Video Sub-workflow

Suitable for scenarios with existing image materials:

1. Place image files in `/mnt/{folder_name}/` directory
2. Trigger form input (peomDir, title, author, first line, type)
3. System automatically generates video and saves locally

### Method 3: Using Batch Videos Upload

Suitable for batch uploading already generated videos:

1. Trigger form input (title, author, type, first line, folder)
2. System automatically:
   - AI generates video description
   - Reads local video file
   - Uploads to YouTube

## File Organization Structure

```
/mnt/
├── {folder_name1}/
│   ├── 1-{poetry_title}.png
│   ├── 2-{poetry_title}.png
│   ├── 3-{poetry_title}.png
│   └── {poetry_title}.mp4
├── {folder_name2}/
│   ├── 1-{poetry_title}.png
│   └── ...
└── ...
```

## Troubleshooting

### Common Issues

1. **Image Generation Failures**
   - Check Gemini API quota and key
   - Validate prompt format (should include "Ancient" keyword)
   - Check network connection

2. **Video Synthesis Errors**
   - Verify MoneyPrinterPro service status
   - Check image file paths (`/mnt/` and `/app/n8n_shared/` mapping)
   - Validate image file formats (supports png, jpg, jpeg, gif, webp)

3. **Permission Problems**
   - Validate Google API permission scopes (Drive, Sheets, YouTube, Gmail)
   - Check local directory `/mnt/` read/write permissions
   - Confirm Docker container configuration

4. **Approval Email Not Received**
   - Check Gmail OAuth2 credentials
   - Confirm recipient email address
   - Check spam folder

5. **YouTube Upload Failed**
   - Verify YouTube OAuth2 permissions
   - Check video file size and format
   - Confirm YouTube API quota

### Logging

- View detailed logs through n8n execution history
- Examine input/output data for each node
- Use "Pin data" feature to test specific nodes

## Version History

### v3.0 (Latest)
- ✨ New: Google Sheets task queue and state management
- ✨ New: Auto-update completion flag feature
- ✨ New: Email approval workflow
- 🔧 Optimization: Changed from form input to Google Sheets batch reading

### v2.0
- ✨ New: Custom clip duration configuration
- ✨ New: Poetry original content generation
- ✨ New: YouTube video description generation
- ✨ New: Video local storage feature
- ✨ New: YouTube auto-upload
- 🆕 New: Image-2-Video sub-workflow
- 🆕 New: Batch Videos Upload auxiliary workflow

### v1.0 (MVP)
- 🎉 Initial version: Automated image and video generation
- Basic features: AI script generation, image generation, video synthesis
- Google Drive and Google Sheets integration

## Extension Suggestions

1. **Multi-poetry Parallel Processing**
   - Use Split In Batches node for batch processing
   - Control concurrency to avoid API rate limiting

2. **Custom Visual Styles**
   - Modify image prompt templates
   - Adjust Gemini generation parameters

3. **Multi-platform Publishing Support**
   - Add upload nodes for TikTok, Kuaishou, etc.
   - Adapt to different platform video specifications

4. **Quality Optimization**
   - Add image quality check nodes
   - Implement video preview and retry mechanisms
   - Cache generated images and videos

5. **Cost Optimization**
   - Monitor API usage
   - Implement image reuse mechanism
   - Optimize prompts to reduce generation count

## License

This project is for learning and personal use only. Commercial use must comply with relevant API service terms and copyright regulations.

## Support

For technical issues, please check:

1. [n8n Official Documentation](https://docs.n8n.io/)
2. [OpenRouter API Documentation](https://openrouter.ai/docs)
3. [Google Cloud API Documentation](https://cloud.google.com/apis)
4. [MoneyPrinterPro Project](https://github.com/harry0703/MoneyPrinterTurbo)
5. Workflow node configuration instructions and error messages

------
