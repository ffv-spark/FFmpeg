# FFmpeg API 和 CLI 使用操作手册

---

## 目录

1. [FFmpeg 简介](#1-ffmpeg-简介)
2. [代码库结构概览](#2-代码库结构概览)
3. [FFmpeg CLI 工具使用指南](#3-ffmpeg-cli-工具使用指南)
   - [3.1 ffmpeg 命令行工具](#31-ffmpeg-命令行工具)
   - [3.2 ffprobe 媒体分析工具](#32-ffprobe-媒体分析工具)
   - [3.3 ffplay 媒体播放器](#33-ffplay-媒体播放器)
4. [FFmpeg API 编程指南](#4-ffmpeg-api-编程指南)
   - [4.1 核心库介绍](#41-核心库介绍)
   - [4.2 API 基础概念](#42-api-基础概念)
   - [4.3 解码流程](#43-解码流程)
   - [4.4 编码流程](#44-编码流程)
   - [4.5 转码流程](#45-转码流程)
5. [实用示例代码](#5-实用示例代码)
6. [常见问题与最佳实践](#6-常见问题与最佳实践)
7. [附录](#7-附录)

---

## 1. FFmpeg 简介

### 1.1 什么是 FFmpeg？

**FFmpeg** 是一个完整的跨平台解决方案，用于录制、转换和流式传输音频和视频。它是一个功能强大的多媒体框架，能够处理几乎所有现代音视频格式。

### 1.2 主要功能

- **格式转换**：支持几乎所有音视频格式的相互转换
- **视频处理**：剪辑、合并、旋转、缩放、添加水印等
- **编解码**：支持100+种编解码器
- **流媒体处理**：支持各种网络协议（HTTP、RTMP、RTSP等）
- **设备捕获**：摄像头、屏幕录制等
- **过滤器处理**：200+种音视频过滤器

### 1.3 核心组件

FFmpeg 由以下核心组件组成：

| 组件 | 说明 |
|------|------|
| **ffmpeg** | 命令行工具，用于转换、处理音视频文件 |
| **ffprobe** | 多媒体流分析工具 |
| **ffplay** | 基于 SDL 的简单播放器 |
| **libavcodec** | 音视频编解码库 |
| **libavformat** | 音视频格式和协议库 |
| **libavutil** | 通用工具库 |
| **libavfilter** | 音视频过滤器库 |
| **libavdevice** | 设备输入输出库 |
| **libswscale** | 图像缩放和色彩转换库 |
| **libswresample** | 音频重采样库 |

---

## 2. 代码库结构概览

### 2.1 目录结构

```
FFmpeg/
├── fftools/                 # CLI 工具源代码（ffmpeg、ffprobe、ffplay）
├── libavcodec/             # 编解码器库
├── libavformat/            # 格式和协议库
├── libavutil/              # 工具函数库
├── libavfilter/            # 音视频过滤器库
├── libavdevice/            # 设备输入输出库
├── libswscale/             # 图像缩放和色彩转换库
├── libswresample/          # 音频混音和重采样库
├── doc/                    # 文档和示例代码
├── tests/                  # 测试套件
└── tools/                  # 辅助工具
```

### 2.2 核心库功能说明

#### libavcodec - 编解码器库
- **位置**：`libavcodec/`
- **主要头文件**：`libavcodec/avcodec.h`
- **功能**：实现了广泛的视频和音频编解码器
- **支持格式**：H.264、H.265、VP8、VP9、AV1、AAC、MP3、Opus 等

#### libavformat - 格式和协议库
- **位置**：`libavformat/`
- **主要头文件**：`libavformat/avformat.h`
- **功能**：实现流协议、容器格式和基本 I/O
- **支持格式**：MP4、MKV、AVI、FLV、MOV、TS 等100+种容器格式

#### libavutil - 工具函数库
- **位置**：`libavutil/`
- **主要头文件**：`libavutil/avutil.h`
- **功能**：提供内存管理、数学函数、加密、字典等通用工具

#### libavfilter - 过滤器库
- **位置**：`libavfilter/`
- **主要头文件**：`libavfilter/avfilter.h`
- **功能**：实现200+种音视频过滤器（缩放、旋转、水印、降噪等）

#### libavdevice - 设备库
- **位置**：`libavdevice/`
- **主要头文件**：`libavdevice/avdevice.h`
- **功能**：抽象化访问音视频捕捉和回放设备

#### libswscale - 图像处理库
- **位置**：`libswscale/`
- **主要头文件**：`libswscale/swscale.h`
- **功能**：实现色彩转换和图像缩放

#### libswresample - 音频处理库
- **位置**：`libswresample/`
- **主要头文件**：`libswresample/swresample.h`
- **功能**：实现音频混音和重采样

---

## 3. FFmpeg CLI 工具使用指南

### 3.1 ffmpeg 命令行工具

#### 3.1.1 基本语法

```bash
ffmpeg [全局选项] {[输入文件选项] -i 输入文件} ... {[输出文件选项] 输出文件} ...
```

#### 3.1.2 工作流程

ffmpeg 工具的工作流程如下：

```
输入文件 → 解复用器(Demuxer) → 解码器(Decoder) → 过滤器(Filter) → 编码器(Encoder) → 复用器(Muxer) → 输出文件
```

#### 3.1.3 常用全局选项

| 选项 | 说明 |
|------|------|
| `-y` | 覆盖输出文件而不询问 |
| `-n` | 不覆盖输出文件 |
| `-v <level>` | 设置日志级别（quiet、panic、fatal、error、warning、info、verbose、debug） |
| `-stats` | 显示编码进度统计 |
| `-progress <url>` | 发送进度信息到指定 URL |
| `-loglevel <level>` | 设置日志级别 |

#### 3.1.4 常用输入选项

| 选项 | 说明 | 示例 |
|------|------|------|
| `-i <file>` | 指定输入文件 | `-i input.mp4` |
| `-f <format>` | 强制指定输入格式 | `-f mp4` |
| `-ss <time>` | 从指定时间开始读取 | `-ss 00:01:30` |
| `-t <duration>` | 读取指定时长 | `-t 10` |
| `-to <time>` | 读取到指定时间 | `-to 00:02:00` |
| `-r <fps>` | 设置帧率 | `-r 30` |
| `-s <size>` | 设置帧尺寸 | `-s 1920x1080` |

#### 3.1.5 常用输出选项

##### 通用选项

| 选项 | 说明 | 示例 |
|------|------|------|
| `-f <format>` | 强制指定输出格式 | `-f mp4` |
| `-t <duration>` | 限制输出时长 | `-t 30` |
| `-to <time>` | 输出到指定时间 | `-to 00:01:00` |
| `-fs <size>` | 限制输出文件大小 | `-fs 100M` |
| `-map <stream>` | 指定流映射 | `-map 0:0` |

##### 视频选项

| 选项 | 说明 | 示例 |
|------|------|------|
| `-c:v <codec>` | 设置视频编码器 | `-c:v libx264` |
| `-b:v <bitrate>` | 设置视频比特率 | `-b:v 2M` |
| `-r <fps>` | 设置帧率 | `-r 30` |
| `-s <size>` | 设置视频尺寸 | `-s 1920x1080` |
| `-aspect <ratio>` | 设置宽高比 | `-aspect 16:9` |
| `-vf <filters>` | 应用视频过滤器 | `-vf scale=1280:720` |
| `-pix_fmt <format>` | 设置像素格式 | `-pix_fmt yuv420p` |
| `-g <gop>` | 设置 GOP 大小 | `-g 30` |
| `-keyint_min <int>` | 最小关键帧间隔 | `-keyint_min 25` |
| `-crf <value>` | 设置质量（0-51，越小质量越好） | `-crf 23` |
| `-preset <preset>` | 编码预设 | `-preset fast` |

##### 音频选项

| 选项 | 说明 | 示例 |
|------|------|------|
| `-c:a <codec>` | 设置音频编码器 | `-c:a aac` |
| `-b:a <bitrate>` | 设置音频比特率 | `-b:a 128k` |
| `-ar <rate>` | 设置音频采样率 | `-ar 44100` |
| `-ac <channels>` | 设置音频声道数 | `-ac 2` |
| `-af <filters>` | 应用音频过滤器 | `-af volume=0.5` |
| `-an` | 禁用音频 | `-an` |

##### 字幕选项

| 选项 | 说明 | 示例 |
|------|------|------|
| `-c:s <codec>` | 设置字幕编码器 | `-c:s mov_text` |
| `-sn` | 禁用字幕 | `-sn` |

#### 3.1.6 实用命令示例

##### 基本转换

```bash
# 1. 简单格式转换
ffmpeg -i input.avi output.mp4

# 2. 保持原始编码，只改变容器格式（快速）
ffmpeg -i input.mkv -c copy output.mp4

# 3. 指定编码器转换
ffmpeg -i input.avi -c:v libx264 -c:a aac output.mp4
```

##### 视频剪辑

```bash
# 1. 从第30秒开始，截取10秒视频
ffmpeg -i input.mp4 -ss 00:00:30 -t 10 -c copy output.mp4

# 2. 截取从00:01:00到00:02:00的片段
ffmpeg -i input.mp4 -ss 00:01:00 -to 00:02:00 -c copy output.mp4

# 3. 快速剪辑（先 -ss 再 -i，更快但精度稍低）
ffmpeg -ss 00:00:30 -i input.mp4 -t 10 -c copy output.mp4
```

##### 视频质量控制

```bash
# 1. 使用固定比特率
ffmpeg -i input.mp4 -b:v 2M output.mp4

# 2. 使用 CRF 质量控制（推荐）
# H.264: CRF 18-28，23为默认，越小质量越好
ffmpeg -i input.mp4 -c:v libx264 -crf 23 output.mp4

# 3. 两次编码（更高质量）
ffmpeg -i input.mp4 -c:v libx264 -b:v 2M -pass 1 -f null /dev/null
ffmpeg -i input.mp4 -c:v libx264 -b:v 2M -pass 2 output.mp4
```

##### 视频缩放和分辨率

```bash
# 1. 缩放到指定分辨率
ffmpeg -i input.mp4 -vf scale=1280:720 output.mp4

# 2. 按比例缩放（保持宽高比）
ffmpeg -i input.mp4 -vf scale=1280:-1 output.mp4

# 3. 使用 -s 选项
ffmpeg -i input.mp4 -s 1920x1080 output.mp4
```

##### 帧率调整

```bash
# 1. 改变帧率
ffmpeg -i input.mp4 -r 30 output.mp4

# 2. 帧率转换（使用 fps 过滤器）
ffmpeg -i input.mp4 -vf fps=25 output.mp4
```

##### 提取音频/视频

```bash
# 1. 提取音频
ffmpeg -i input.mp4 -vn -c:a copy output.aac

# 2. 提取视频（去除音频）
ffmpeg -i input.mp4 -an -c:v copy output.mp4

# 3. 提取音频为 MP3
ffmpeg -i input.mp4 -vn -c:a libmp3lame -q:a 2 output.mp3
```

##### 合并音视频

```bash
# 1. 合并音频和视频文件
ffmpeg -i video.mp4 -i audio.aac -c copy output.mp4

# 2. 替换视频的音频
ffmpeg -i video.mp4 -i audio.aac -c:v copy -c:a aac -map 0:v:0 -map 1:a:0 output.mp4
```

##### 视频旋转

```bash
# 1. 顺时针旋转90度
ffmpeg -i input.mp4 -vf "transpose=1" output.mp4

# 2. 逆时针旋转90度
ffmpeg -i input.mp4 -vf "transpose=2" output.mp4

# 3. 旋转180度
ffmpeg -i input.mp4 -vf "transpose=1,transpose=1" output.mp4

# transpose值：
# 0 = 逆时针旋转90度并垂直翻转
# 1 = 顺时针旋转90度
# 2 = 逆时针旋转90度
# 3 = 顺时针旋转90度并垂直翻转
```

##### 添加水印

```bash
# 1. 添加图片水印（右上角）
ffmpeg -i input.mp4 -i watermark.png -filter_complex "overlay=W-w-10:10" output.mp4

# 2. 添加文字水印
ffmpeg -i input.mp4 -vf "drawtext=text='Copyright':fontsize=24:fontcolor=white:x=10:y=10" output.mp4
```

##### 视频拼接

```bash
# 1. 创建文件列表
echo "file 'video1.mp4'" > filelist.txt
echo "file 'video2.mp4'" >> filelist.txt

# 2. 拼接视频
ffmpeg -f concat -safe 0 -i filelist.txt -c copy output.mp4

# 3. 使用 concat 过滤器（需要重新编码）
ffmpeg -i video1.mp4 -i video2.mp4 -filter_complex "[0:v][0:a][1:v][1:a]concat=n=2:v=1:a=1[outv][outa]" -map "[outv]" -map "[outa]" output.mp4
```

##### 截图

```bash
# 1. 提取单帧截图
ffmpeg -i input.mp4 -ss 00:00:10 -frames:v 1 output.jpg

# 2. 每秒提取一帧
ffmpeg -i input.mp4 -vf fps=1 output_%04d.jpg

# 3. 提取多张截图
ffmpeg -i input.mp4 -vf fps=1/60 output_%03d.jpg
```

##### GIF 制作

```bash
# 1. 视频转 GIF
ffmpeg -i input.mp4 -vf "fps=10,scale=320:-1:flags=lanczos" output.gif

# 2. 高质量 GIF（使用调色板）
ffmpeg -i input.mp4 -vf "fps=10,scale=320:-1:flags=lanczos,palettegen" palette.png
ffmpeg -i input.mp4 -i palette.png -filter_complex "fps=10,scale=320:-1:flags=lanczos[x];[x][1:v]paletteuse" output.gif
```

##### 流媒体推流

```bash
# 1. 推流到 RTMP 服务器
ffmpeg -re -i input.mp4 -c:v libx264 -c:a aac -f flv rtmp://server/live/stream

# 2. 推流到 RTSP 服务器
ffmpeg -re -i input.mp4 -c:v libx264 -c:a aac -f rtsp rtsp://server:8554/stream

# 3. HLS 切片
ffmpeg -i input.mp4 -c:v libx264 -c:a aac -f hls -hls_time 10 -hls_list_size 0 output.m3u8
```

##### 屏幕录制

```bash
# Linux (X11)
ffmpeg -f x11grab -s 1920x1080 -i :0.0 -c:v libx264 -crf 23 output.mp4

# Windows (GDI)
ffmpeg -f gdigrab -framerate 30 -i desktop -c:v libx264 -crf 23 output.mp4

# macOS (AVFoundation)
ffmpeg -f avfoundation -i "1:0" -c:v libx264 -crf 23 output.mp4
```

##### 摄像头录制

```bash
# Linux (V4L2)
ffmpeg -f v4l2 -i /dev/video0 -c:v libx264 -crf 23 output.mp4

# Windows (DirectShow)
ffmpeg -f dshow -i video="USB Camera" -c:v libx264 -crf 23 output.mp4

# macOS (AVFoundation)
ffmpeg -f avfoundation -i "0:0" -c:v libx264 -crf 23 output.mp4
```

##### 流映射（Stream Mapping）

```bash
# 1. 选择特定流
# 选择第一个视频流和第二个音频流
ffmpeg -i input.mp4 -map 0:v:0 -map 0:a:1 output.mp4

# 2. 多输入流映射
# 从第一个输入取视频，从第二个输入取音频
ffmpeg -i video.mp4 -i audio.aac -map 0:v -map 1:a output.mp4

# 3. 复制所有流
ffmpeg -i input.mkv -map 0 -c copy output.mkv
```

##### 批量处理

```bash
# 1. 批量转换当前目录所有 AVI 文件为 MP4
for i in *.avi; do
    ffmpeg -i "$i" -c:v libx264 -c:a aac "${i%.avi}.mp4"
done

# 2. 批量压缩视频
for i in *.mp4; do
    ffmpeg -i "$i" -c:v libx264 -crf 28 "compressed_$i"
done
```

### 3.2 ffprobe 媒体分析工具

#### 3.2.1 基本语法

```bash
ffprobe [选项] 输入文件
```

#### 3.2.2 常用选项

| 选项 | 说明 |
|------|------|
| `-show_format` | 显示格式信息 |
| `-show_streams` | 显示流信息 |
| `-show_packets` | 显示包信息 |
| `-show_frames` | 显示帧信息 |
| `-print_format <format>` | 输出格式（json、xml、csv等） |
| `-select_streams <stream>` | 选择特定流 |

#### 3.2.3 实用示例

```bash
# 1. 查看文件基本信息
ffprobe input.mp4

# 2. 以 JSON 格式显示所有信息
ffprobe -v quiet -print_format json -show_format -show_streams input.mp4

# 3. 只显示视频流信息
ffprobe -v quiet -select_streams v:0 -show_entries stream=width,height,r_frame_rate,duration input.mp4

# 4. 显示比特率
ffprobe -v quiet -show_entries format=bit_rate -of default=noprint_wrappers=1 input.mp4

# 5. 显示视频时长
ffprobe -v quiet -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 input.mp4

# 6. 显示视频分辨率
ffprobe -v quiet -select_streams v:0 -show_entries stream=width,height -of csv=p=0 input.mp4

# 7. 显示所有流的编解码器
ffprobe -v quiet -show_entries stream=codec_name -of default=nw=1 input.mp4
```

### 3.3 ffplay 媒体播放器

#### 3.3.1 基本语法

```bash
ffplay [选项] 输入文件
```

#### 3.3.2 常用选项

| 选项 | 说明 |
|------|------|
| `-x <width>` | 设置窗口宽度 |
| `-y <height>` | 设置窗口高度 |
| `-fs` | 全屏播放 |
| `-an` | 禁用音频 |
| `-vn` | 禁用视频 |
| `-ss <time>` | 从指定时间开始播放 |
| `-t <duration>` | 播放指定时长 |
| `-loop <number>` | 循环播放次数 |
| `-autoexit` | 播放完自动退出 |
| `-vf <filters>` | 应用视频过滤器 |

#### 3.3.3 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Space` / `p` | 暂停/播放 |
| `→` | 快进10秒 |
| `←` | 快退10秒 |
| `↑` | 快进1分钟 |
| `↓` | 快退1分钟 |
| `f` | 全屏切换 |
| `q` / `Esc` | 退出 |
| `s` | 逐帧播放 |
| `w` | 切换显示模式 |

#### 3.3.4 实用示例

```bash
# 1. 播放视频文件
ffplay video.mp4

# 2. 全屏播放
ffplay -fs video.mp4

# 3. 播放网络流
ffplay http://example.com/stream.m3u8
ffplay rtmp://server/live/stream

# 4. 播放时应用过滤器
ffplay -vf "scale=640:480" video.mp4

# 5. 循环播放
ffplay -loop 0 video.mp4

# 6. 测试摄像头
ffplay -f v4l2 /dev/video0

# 7. 测试屏幕捕获
ffplay -f x11grab -s 1920x1080 -i :0.0
```

---

## 4. FFmpeg API 编程指南

### 4.1 核心库介绍

使用 FFmpeg API 编程时，需要链接相应的库：

```bash
# 编译示例
gcc example.c -lavcodec -lavformat -lavutil -lswscale -o example
```

### 4.2 API 基础概念

#### 4.2.1 核心数据结构

##### AVFormatContext
容器格式上下文，用于处理输入/输出文件的格式信息。

```c
AVFormatContext *fmt_ctx = NULL;

// 打开输入文件
avformat_open_input(&fmt_ctx, "input.mp4", NULL, NULL);

// 获取流信息
avformat_find_stream_info(fmt_ctx, NULL);

// 关闭文件
avformat_close_input(&fmt_ctx);
```

##### AVCodecContext
编解码器上下文，包含编解码参数。

```c
AVCodecContext *codec_ctx = NULL;
const AVCodec *codec = NULL;

// 查找解码器
codec = avcodec_find_decoder(AV_CODEC_ID_H264);

// 分配编解码器上下文
codec_ctx = avcodec_alloc_context3(codec);

// 打开编解码器
avcodec_open2(codec_ctx, codec, NULL);

// 释放资源
avcodec_free_context(&codec_ctx);
```

##### AVPacket
压缩数据包，包含编码后的音视频数据。

```c
AVPacket *pkt = av_packet_alloc();

// 读取一个包
av_read_frame(fmt_ctx, pkt);

// 释放包数据
av_packet_unref(pkt);

// 释放包结构
av_packet_free(&pkt);
```

##### AVFrame
未压缩的音视频帧数据。

```c
AVFrame *frame = av_frame_alloc();

// 解码得到帧
avcodec_receive_frame(codec_ctx, frame);

// 释放帧数据
av_frame_unref(frame);

// 释放帧结构
av_frame_free(&frame);
```

#### 4.2.2 send/receive API 模型

FFmpeg 使用 send/receive 模型进行编解码：

**解码流程**：
1. `avcodec_send_packet()` - 发送压缩数据包给解码器
2. `avcodec_receive_frame()` - 从解码器接收解码后的帧

**编码流程**：
1. `avcodec_send_frame()` - 发送未压缩帧给编码器
2. `avcodec_receive_packet()` - 从编码器接收编码后的数据包

**重要规则**：
- 这两个函数可能返回 `AVERROR(EAGAIN)`，表示需要提供更多输入或读取更多输出
- 发送 NULL 可以进入 flush 模式，用于结束编解码

### 4.3 解码流程

#### 4.3.1 视频解码完整流程

```c
#include <libavcodec/avcodec.h>
#include <libavformat/avformat.h>
#include <libavutil/imgutils.h>

int decode_video(const char *input_filename) {
    AVFormatContext *fmt_ctx = NULL;
    AVCodecContext *codec_ctx = NULL;
    const AVCodec *codec = NULL;
    AVPacket *pkt = NULL;
    AVFrame *frame = NULL;
    int video_stream_index = -1;
    int ret;

    // 1. 打开输入文件
    ret = avformat_open_input(&fmt_ctx, input_filename, NULL, NULL);
    if (ret < 0) {
        fprintf(stderr, "Could not open input file\n");
        return -1;
    }

    // 2. 获取流信息
    ret = avformat_find_stream_info(fmt_ctx, NULL);
    if (ret < 0) {
        fprintf(stderr, "Could not find stream info\n");
        goto end;
    }

    // 3. 查找视频流
    for (int i = 0; i < fmt_ctx->nb_streams; i++) {
        if (fmt_ctx->streams[i]->codecpar->codec_type == AVMEDIA_TYPE_VIDEO) {
            video_stream_index = i;
            break;
        }
    }

    if (video_stream_index == -1) {
        fprintf(stderr, "Could not find video stream\n");
        goto end;
    }

    // 4. 查找解码器
    codec = avcodec_find_decoder(fmt_ctx->streams[video_stream_index]->codecpar->codec_id);
    if (!codec) {
        fprintf(stderr, "Codec not found\n");
        goto end;
    }

    // 5. 分配解码器上下文
    codec_ctx = avcodec_alloc_context3(codec);
    if (!codec_ctx) {
        fprintf(stderr, "Could not allocate codec context\n");
        goto end;
    }

    // 6. 复制编解码参数
    ret = avcodec_parameters_to_context(codec_ctx, fmt_ctx->streams[video_stream_index]->codecpar);
    if (ret < 0) {
        fprintf(stderr, "Could not copy codec parameters\n");
        goto end;
    }

    // 7. 打开解码器
    ret = avcodec_open2(codec_ctx, codec, NULL);
    if (ret < 0) {
        fprintf(stderr, "Could not open codec\n");
        goto end;
    }

    // 8. 分配 packet 和 frame
    pkt = av_packet_alloc();
    frame = av_frame_alloc();
    if (!pkt || !frame) {
        fprintf(stderr, "Could not allocate packet or frame\n");
        goto end;
    }

    // 9. 读取和解码
    while (av_read_frame(fmt_ctx, pkt) >= 0) {
        if (pkt->stream_index == video_stream_index) {
            // 发送包给解码器
            ret = avcodec_send_packet(codec_ctx, pkt);
            if (ret < 0) {
                fprintf(stderr, "Error sending packet for decoding\n");
                break;
            }

            // 从解码器接收帧
            while (ret >= 0) {
                ret = avcodec_receive_frame(codec_ctx, frame);
                if (ret == AVERROR(EAGAIN) || ret == AVERROR_EOF) {
                    break;
                } else if (ret < 0) {
                    fprintf(stderr, "Error during decoding\n");
                    goto end;
                }

                // 处理解码后的帧
                printf("Frame %ld (size=%dx%d)\n",
                       codec_ctx->frame_num, frame->width, frame->height);

                av_frame_unref(frame);
            }
        }
        av_packet_unref(pkt);
    }

    // 10. Flush 解码器
    avcodec_send_packet(codec_ctx, NULL);
    while (avcodec_receive_frame(codec_ctx, frame) >= 0) {
        printf("Flushed frame %ld\n", codec_ctx->frame_num);
        av_frame_unref(frame);
    }

end:
    // 11. 清理资源
    av_packet_free(&pkt);
    av_frame_free(&frame);
    avcodec_free_context(&codec_ctx);
    avformat_close_input(&fmt_ctx);

    return 0;
}
```

#### 4.3.2 音频解码流程

音频解码与视频解码类似，主要区别在于：
- 使用 `AVMEDIA_TYPE_AUDIO` 查找音频流
- 音频帧的数据格式不同（PCM样本而非像素）

```c
// 查找音频流
for (int i = 0; i < fmt_ctx->nb_streams; i++) {
    if (fmt_ctx->streams[i]->codecpar->codec_type == AVMEDIA_TYPE_AUDIO) {
        audio_stream_index = i;
        break;
    }
}

// 处理音频帧
printf("Audio frame: samples=%d, sample_rate=%d, channels=%d\n",
       frame->nb_samples, frame->sample_rate, frame->ch_layout.nb_channels);
```

### 4.4 编码流程

#### 4.4.1 视频编码完整流程

```c
#include <libavcodec/avcodec.h>
#include <libavutil/opt.h>
#include <libavutil/imgutils.h>

int encode_video(const char *output_filename, int width, int height, int fps, int num_frames) {
    const AVCodec *codec = NULL;
    AVCodecContext *codec_ctx = NULL;
    AVFrame *frame = NULL;
    AVPacket *pkt = NULL;
    FILE *outfile = NULL;
    int ret;

    // 1. 查找编码器
    codec = avcodec_find_encoder(AV_CODEC_ID_H264);
    // 或者按名称查找：
    // codec = avcodec_find_encoder_by_name("libx264");
    if (!codec) {
        fprintf(stderr, "Codec not found\n");
        return -1;
    }

    // 2. 分配编码器上下文
    codec_ctx = avcodec_alloc_context3(codec);
    if (!codec_ctx) {
        fprintf(stderr, "Could not allocate codec context\n");
        return -1;
    }

    // 3. 设置编码参数
    codec_ctx->bit_rate = 400000;
    codec_ctx->width = width;
    codec_ctx->height = height;
    codec_ctx->time_base = (AVRational){1, fps};
    codec_ctx->framerate = (AVRational){fps, 1};
    codec_ctx->gop_size = 10;
    codec_ctx->max_b_frames = 1;
    codec_ctx->pix_fmt = AV_PIX_FMT_YUV420P;

    // H.264 特定选项
    if (codec->id == AV_CODEC_ID_H264) {
        av_opt_set(codec_ctx->priv_data, "preset", "slow", 0);
    }

    // 4. 打开编码器
    ret = avcodec_open2(codec_ctx, codec, NULL);
    if (ret < 0) {
        fprintf(stderr, "Could not open codec\n");
        goto end;
    }

    // 5. 打开输出文件
    outfile = fopen(output_filename, "wb");
    if (!outfile) {
        fprintf(stderr, "Could not open output file\n");
        goto end;
    }

    // 6. 分配 packet 和 frame
    pkt = av_packet_alloc();
    frame = av_frame_alloc();
    if (!pkt || !frame) {
        fprintf(stderr, "Could not allocate packet or frame\n");
        goto end;
    }

    // 7. 设置帧参数
    frame->format = codec_ctx->pix_fmt;
    frame->width = codec_ctx->width;
    frame->height = codec_ctx->height;

    // 分配帧缓冲区
    ret = av_frame_get_buffer(frame, 0);
    if (ret < 0) {
        fprintf(stderr, "Could not allocate frame buffer\n");
        goto end;
    }

    // 8. 编码帧
    for (int i = 0; i < num_frames; i++) {
        // 确保帧可写
        ret = av_frame_make_writable(frame);
        if (ret < 0) {
            goto end;
        }

        // 生成测试图像（实际应用中这里是真实的图像数据）
        for (int y = 0; y < codec_ctx->height; y++) {
            for (int x = 0; x < codec_ctx->width; x++) {
                frame->data[0][y * frame->linesize[0] + x] = x + y + i * 3;
            }
        }

        // Cb 和 Cr 分量
        for (int y = 0; y < codec_ctx->height/2; y++) {
            for (int x = 0; x < codec_ctx->width/2; x++) {
                frame->data[1][y * frame->linesize[1] + x] = 128 + y + i * 2;
                frame->data[2][y * frame->linesize[2] + x] = 64 + x + i * 5;
            }
        }

        frame->pts = i;

        // 发送帧给编码器
        ret = avcodec_send_frame(codec_ctx, frame);
        if (ret < 0) {
            fprintf(stderr, "Error sending frame for encoding\n");
            goto end;
        }

        // 从编码器接收包
        while (ret >= 0) {
            ret = avcodec_receive_packet(codec_ctx, pkt);
            if (ret == AVERROR(EAGAIN) || ret == AVERROR_EOF) {
                break;
            } else if (ret < 0) {
                fprintf(stderr, "Error during encoding\n");
                goto end;
            }

            printf("Write packet %3ld (size=%5d)\n", pkt->pts, pkt->size);
            fwrite(pkt->data, 1, pkt->size, outfile);
            av_packet_unref(pkt);
        }
    }

    // 9. Flush 编码器
    avcodec_send_frame(codec_ctx, NULL);
    while (ret >= 0) {
        ret = avcodec_receive_packet(codec_ctx, pkt);
        if (ret == AVERROR_EOF) {
            break;
        } else if (ret < 0) {
            fprintf(stderr, "Error during flushing\n");
            goto end;
        }

        printf("Write flushed packet (size=%5d)\n", pkt->size);
        fwrite(pkt->data, 1, pkt->size, outfile);
        av_packet_unref(pkt);
    }

end:
    // 10. 清理资源
    if (outfile) fclose(outfile);
    av_packet_free(&pkt);
    av_frame_free(&frame);
    avcodec_free_context(&codec_ctx);

    return 0;
}
```

### 4.5 转码流程

#### 4.5.1 完整转码示例

转码包含解码和编码两个过程：

```c
#include <libavcodec/avcodec.h>
#include <libavformat/avformat.h>

int transcode_video(const char *input_filename, const char *output_filename) {
    // 输入相关
    AVFormatContext *ifmt_ctx = NULL;
    AVCodecContext *dec_ctx = NULL;
    const AVCodec *decoder = NULL;
    int video_stream_index = -1;

    // 输出相关
    AVFormatContext *ofmt_ctx = NULL;
    AVCodecContext *enc_ctx = NULL;
    const AVCodec *encoder = NULL;
    AVStream *out_stream = NULL;

    // 数据结构
    AVPacket *pkt = NULL;
    AVFrame *frame = NULL;
    int ret;

    // === 1. 打开输入文件 ===
    ret = avformat_open_input(&ifmt_ctx, input_filename, NULL, NULL);
    if (ret < 0) {
        fprintf(stderr, "Could not open input file\n");
        return -1;
    }

    ret = avformat_find_stream_info(ifmt_ctx, NULL);
    if (ret < 0) {
        fprintf(stderr, "Could not find stream info\n");
        goto end;
    }

    // === 2. 查找视频流并设置解码器 ===
    for (int i = 0; i < ifmt_ctx->nb_streams; i++) {
        if (ifmt_ctx->streams[i]->codecpar->codec_type == AVMEDIA_TYPE_VIDEO) {
            video_stream_index = i;
            break;
        }
    }

    if (video_stream_index == -1) {
        fprintf(stderr, "Could not find video stream\n");
        goto end;
    }

    decoder = avcodec_find_decoder(ifmt_ctx->streams[video_stream_index]->codecpar->codec_id);
    if (!decoder) {
        fprintf(stderr, "Decoder not found\n");
        goto end;
    }

    dec_ctx = avcodec_alloc_context3(decoder);
    avcodec_parameters_to_context(dec_ctx, ifmt_ctx->streams[video_stream_index]->codecpar);

    ret = avcodec_open2(dec_ctx, decoder, NULL);
    if (ret < 0) {
        fprintf(stderr, "Could not open decoder\n");
        goto end;
    }

    // === 3. 创建输出上下文 ===
    avformat_alloc_output_context2(&ofmt_ctx, NULL, NULL, output_filename);
    if (!ofmt_ctx) {
        fprintf(stderr, "Could not create output context\n");
        goto end;
    }

    // === 4. 设置编码器 ===
    encoder = avcodec_find_encoder(AV_CODEC_ID_H264);
    if (!encoder) {
        fprintf(stderr, "Encoder not found\n");
        goto end;
    }

    out_stream = avformat_new_stream(ofmt_ctx, NULL);
    if (!out_stream) {
        fprintf(stderr, "Could not create output stream\n");
        goto end;
    }

    enc_ctx = avcodec_alloc_context3(encoder);
    if (!enc_ctx) {
        fprintf(stderr, "Could not allocate encoder context\n");
        goto end;
    }

    // 设置编码参数
    enc_ctx->height = dec_ctx->height;
    enc_ctx->width = dec_ctx->width;
    enc_ctx->sample_aspect_ratio = dec_ctx->sample_aspect_ratio;
    enc_ctx->pix_fmt = encoder->pix_fmts[0]; // 使用编码器支持的第一个像素格式
    enc_ctx->time_base = ifmt_ctx->streams[video_stream_index]->time_base;
    enc_ctx->framerate = av_guess_frame_rate(ifmt_ctx, ifmt_ctx->streams[video_stream_index], NULL);
    enc_ctx->bit_rate = 2000000; // 2 Mbps
    enc_ctx->gop_size = 12;
    enc_ctx->max_b_frames = 2;

    // H.264 特定选项
    av_opt_set(enc_ctx->priv_data, "preset", "medium", 0);
    av_opt_set(enc_ctx->priv_data, "crf", "23", 0);

    // 某些格式需要设置全局header
    if (ofmt_ctx->oformat->flags & AVFMT_GLOBALHEADER) {
        enc_ctx->flags |= AV_CODEC_FLAG_GLOBAL_HEADER;
    }

    ret = avcodec_open2(enc_ctx, encoder, NULL);
    if (ret < 0) {
        fprintf(stderr, "Could not open encoder\n");
        goto end;
    }

    // 复制编码参数到输出流
    avcodec_parameters_from_context(out_stream->codecpar, enc_ctx);
    out_stream->time_base = enc_ctx->time_base;

    // === 5. 打开输出文件 ===
    if (!(ofmt_ctx->oformat->flags & AVFMT_NOFILE)) {
        ret = avio_open(&ofmt_ctx->pb, output_filename, AVIO_FLAG_WRITE);
        if (ret < 0) {
            fprintf(stderr, "Could not open output file\n");
            goto end;
        }
    }

    ret = avformat_write_header(ofmt_ctx, NULL);
    if (ret < 0) {
        fprintf(stderr, "Error writing header\n");
        goto end;
    }

    // === 6. 分配packet和frame ===
    pkt = av_packet_alloc();
    frame = av_frame_alloc();

    // === 7. 转码循环 ===
    while (av_read_frame(ifmt_ctx, pkt) >= 0) {
        if (pkt->stream_index == video_stream_index) {
            // 解码
            ret = avcodec_send_packet(dec_ctx, pkt);
            if (ret < 0) {
                fprintf(stderr, "Error sending packet for decoding\n");
                break;
            }

            while (ret >= 0) {
                ret = avcodec_receive_frame(dec_ctx, frame);
                if (ret == AVERROR(EAGAIN) || ret == AVERROR_EOF) {
                    break;
                } else if (ret < 0) {
                    fprintf(stderr, "Error during decoding\n");
                    goto end;
                }

                // 编码
                frame->pict_type = AV_PICTURE_TYPE_NONE;
                ret = avcodec_send_frame(enc_ctx, frame);
                if (ret < 0) {
                    fprintf(stderr, "Error sending frame for encoding\n");
                    goto end;
                }

                while (ret >= 0) {
                    AVPacket *enc_pkt = av_packet_alloc();
                    ret = avcodec_receive_packet(enc_ctx, enc_pkt);
                    if (ret == AVERROR(EAGAIN) || ret == AVERROR_EOF) {
                        av_packet_free(&enc_pkt);
                        break;
                    } else if (ret < 0) {
                        fprintf(stderr, "Error during encoding\n");
                        av_packet_free(&enc_pkt);
                        goto end;
                    }

                    // 调整时间戳
                    enc_pkt->stream_index = 0;
                    av_packet_rescale_ts(enc_pkt, enc_ctx->time_base, out_stream->time_base);

                    // 写入输出文件
                    ret = av_interleaved_write_frame(ofmt_ctx, enc_pkt);
                    av_packet_free(&enc_pkt);

                    if (ret < 0) {
                        fprintf(stderr, "Error writing packet\n");
                        goto end;
                    }
                }

                av_frame_unref(frame);
            }
        }
        av_packet_unref(pkt);
    }

    // === 8. Flush 解码器和编码器 ===
    // Flush 解码器
    avcodec_send_packet(dec_ctx, NULL);
    while (avcodec_receive_frame(dec_ctx, frame) >= 0) {
        // 编码 flush 出来的帧
        avcodec_send_frame(enc_ctx, frame);
        while (1) {
            AVPacket *enc_pkt = av_packet_alloc();
            ret = avcodec_receive_packet(enc_ctx, enc_pkt);
            if (ret == AVERROR(EAGAIN) || ret == AVERROR_EOF) {
                av_packet_free(&enc_pkt);
                break;
            }

            enc_pkt->stream_index = 0;
            av_packet_rescale_ts(enc_pkt, enc_ctx->time_base, out_stream->time_base);
            av_interleaved_write_frame(ofmt_ctx, enc_pkt);
            av_packet_free(&enc_pkt);
        }
        av_frame_unref(frame);
    }

    // Flush 编码器
    avcodec_send_frame(enc_ctx, NULL);
    while (1) {
        AVPacket *enc_pkt = av_packet_alloc();
        ret = avcodec_receive_packet(enc_ctx, enc_pkt);
        if (ret == AVERROR_EOF) {
            av_packet_free(&enc_pkt);
            break;
        }

        enc_pkt->stream_index = 0;
        av_packet_rescale_ts(enc_pkt, enc_ctx->time_base, out_stream->time_base);
        av_interleaved_write_frame(ofmt_ctx, enc_pkt);
        av_packet_free(&enc_pkt);
    }

    // === 9. 写入文件尾 ===
    av_write_trailer(ofmt_ctx);

end:
    // === 10. 清理资源 ===
    av_packet_free(&pkt);
    av_frame_free(&frame);
    avcodec_free_context(&dec_ctx);
    avcodec_free_context(&enc_ctx);
    avformat_close_input(&ifmt_ctx);

    if (ofmt_ctx && !(ofmt_ctx->oformat->flags & AVFMT_NOFILE)) {
        avio_closep(&ofmt_ctx->pb);
    }
    avformat_free_context(ofmt_ctx);

    return 0;
}
```

---

## 5. 实用示例代码

### 5.1 视频解码示例（简化版）

```c
// decode_video_simple.c
#include <stdio.h>
#include <stdlib.h>
#include <libavcodec/avcodec.h>

#define INBUF_SIZE 4096

static void decode(AVCodecContext *dec_ctx, AVFrame *frame, AVPacket *pkt) {
    int ret = avcodec_send_packet(dec_ctx, pkt);
    if (ret < 0) {
        fprintf(stderr, "Error sending packet\n");
        return;
    }

    while (ret >= 0) {
        ret = avcodec_receive_frame(dec_ctx, frame);
        if (ret == AVERROR(EAGAIN) || ret == AVERROR_EOF)
            return;
        else if (ret < 0)
            exit(1);

        printf("Frame %ld: %dx%d\n", dec_ctx->frame_num, frame->width, frame->height);
        av_frame_unref(frame);
    }
}

int main(int argc, char **argv) {
    if (argc < 2) {
        fprintf(stderr, "Usage: %s <input file>\n", argv[0]);
        return 1;
    }

    const char *filename = argv[1];
    const AVCodec *codec = avcodec_find_decoder(AV_CODEC_ID_H264);
    AVCodecParserContext *parser = av_parser_init(codec->id);
    AVCodecContext *c = avcodec_alloc_context3(codec);

    avcodec_open2(c, codec, NULL);

    FILE *f = fopen(filename, "rb");
    AVFrame *frame = av_frame_alloc();
    AVPacket *pkt = av_packet_alloc();

    uint8_t inbuf[INBUF_SIZE + AV_INPUT_BUFFER_PADDING_SIZE];
    uint8_t *data;
    size_t data_size;
    int ret, eof = 0;

    do {
        data_size = fread(inbuf, 1, INBUF_SIZE, f);
        eof = !data_size;
        data = inbuf;

        while (data_size > 0 || eof) {
            ret = av_parser_parse2(parser, c, &pkt->data, &pkt->size,
                                   data, data_size, AV_NOPTS_VALUE, AV_NOPTS_VALUE, 0);
            data += ret;
            data_size -= ret;

            if (pkt->size)
                decode(c, frame, pkt);
            else if (eof)
                break;
        }
    } while (!eof);

    decode(c, frame, NULL); // Flush

    fclose(f);
    av_parser_close(parser);
    avcodec_free_context(&c);
    av_frame_free(&frame);
    av_packet_free(&pkt);

    return 0;
}
```

### 5.2 音频编码示例

```c
// encode_audio.c
#include <stdio.h>
#include <stdlib.h>
#include <math.h>
#include <libavcodec/avcodec.h>
#include <libavutil/channel_layout.h>
#include <libavutil/opt.h>

static void encode(AVCodecContext *ctx, AVFrame *frame, AVPacket *pkt, FILE *output) {
    int ret = avcodec_send_frame(ctx, frame);
    if (ret < 0) {
        fprintf(stderr, "Error sending frame\n");
        return;
    }

    while (ret >= 0) {
        ret = avcodec_receive_packet(ctx, pkt);
        if (ret == AVERROR(EAGAIN) || ret == AVERROR_EOF)
            return;
        else if (ret < 0)
            exit(1);

        fwrite(pkt->data, 1, pkt->size, output);
        av_packet_unref(pkt);
    }
}

int main(int argc, char **argv) {
    if (argc < 2) {
        fprintf(stderr, "Usage: %s <output file>\n", argv[0]);
        return 1;
    }

    const char *filename = argv[1];

    // 查找 AAC 编码器
    const AVCodec *codec = avcodec_find_encoder(AV_CODEC_ID_AAC);
    AVCodecContext *c = avcodec_alloc_context3(codec);

    // 设置参数
    c->bit_rate = 64000;
    c->sample_fmt = AV_SAMPLE_FMT_FLTP;
    c->sample_rate = 44100;
    av_channel_layout_copy(&c->ch_layout, &(AVChannelLayout)AV_CHANNEL_LAYOUT_STEREO);

    avcodec_open2(c, codec, NULL);

    FILE *f = fopen(filename, "wb");
    AVPacket *pkt = av_packet_alloc();
    AVFrame *frame = av_frame_alloc();

    frame->nb_samples = c->frame_size;
    frame->format = c->sample_fmt;
    av_channel_layout_copy(&frame->ch_layout, &c->ch_layout);
    frame->sample_rate = c->sample_rate;

    av_frame_get_buffer(frame, 0);

    // 生成正弦波音频
    float t = 0;
    float tincr = 2 * M_PI * 440.0 / c->sample_rate; // 440 Hz

    for (int i = 0; i < 200; i++) {
        av_frame_make_writable(frame);

        float *samples = (float*)frame->data[0];
        for (int j = 0; j < c->frame_size; j++) {
            samples[2*j] = sin(t);       // 左声道
            samples[2*j+1] = sin(t);     // 右声道
            t += tincr;
        }

        frame->pts = i * c->frame_size;
        encode(c, frame, pkt, f);
    }

    encode(c, NULL, pkt, f); // Flush

    fclose(f);
    av_frame_free(&frame);
    av_packet_free(&pkt);
    avcodec_free_context(&c);

    return 0;
}
```

### 5.3 音视频复用示例

```c
// mux_example.c
#include <stdio.h>
#include <stdlib.h>
#include <libavformat/avformat.h>

int main(int argc, char **argv) {
    if (argc < 4) {
        fprintf(stderr, "Usage: %s <video> <audio> <output>\n", argv[0]);
        return 1;
    }

    const char *video_file = argv[1];
    const char *audio_file = argv[2];
    const char *output_file = argv[3];

    AVFormatContext *video_fmt_ctx = NULL, *audio_fmt_ctx = NULL, *out_fmt_ctx = NULL;
    AVPacket pkt;
    int ret;

    // 打开视频文件
    avformat_open_input(&video_fmt_ctx, video_file, NULL, NULL);
    avformat_find_stream_info(video_fmt_ctx, NULL);

    // 打开音频文件
    avformat_open_input(&audio_fmt_ctx, audio_file, NULL, NULL);
    avformat_find_stream_info(audio_fmt_ctx, NULL);

    // 创建输出上下文
    avformat_alloc_output_context2(&out_fmt_ctx, NULL, NULL, output_file);

    // 添加视频流
    AVStream *video_stream = avformat_new_stream(out_fmt_ctx, NULL);
    avcodec_parameters_copy(video_stream->codecpar, video_fmt_ctx->streams[0]->codecpar);
    video_stream->time_base = video_fmt_ctx->streams[0]->time_base;

    // 添加音频流
    AVStream *audio_stream = avformat_new_stream(out_fmt_ctx, NULL);
    avcodec_parameters_copy(audio_stream->codecpar, audio_fmt_ctx->streams[0]->codecpar);
    audio_stream->time_base = audio_fmt_ctx->streams[0]->time_base;

    // 打开输出文件
    avio_open(&out_fmt_ctx->pb, output_file, AVIO_FLAG_WRITE);
    avformat_write_header(out_fmt_ctx, NULL);

    // 写入视频包
    while (av_read_frame(video_fmt_ctx, &pkt) >= 0) {
        pkt.stream_index = 0;
        av_packet_rescale_ts(&pkt, video_fmt_ctx->streams[0]->time_base, video_stream->time_base);
        av_interleaved_write_frame(out_fmt_ctx, &pkt);
        av_packet_unref(&pkt);
    }

    // 写入音频包
    while (av_read_frame(audio_fmt_ctx, &pkt) >= 0) {
        pkt.stream_index = 1;
        av_packet_rescale_ts(&pkt, audio_fmt_ctx->streams[0]->time_base, audio_stream->time_base);
        av_interleaved_write_frame(out_fmt_ctx, &pkt);
        av_packet_unref(&pkt);
    }

    av_write_trailer(out_fmt_ctx);

    // 清理
    avformat_close_input(&video_fmt_ctx);
    avformat_close_input(&audio_fmt_ctx);
    avio_closep(&out_fmt_ctx->pb);
    avformat_free_context(out_fmt_ctx);

    return 0;
}
```

### 5.4 使用过滤器示例

```c
// filter_example.c
#include <libavfilter/avfilter.h>
#include <libavfilter/buffersrc.h>
#include <libavfilter/buffersink.h>

int init_filters(const char *filters_descr,
                 AVCodecContext *dec_ctx,
                 AVFilterContext **buffersrc_ctx,
                 AVFilterContext **buffersink_ctx,
                 AVFilterGraph **filter_graph) {

    char args[512];
    int ret = 0;
    const AVFilter *buffersrc  = avfilter_get_by_name("buffer");
    const AVFilter *buffersink = avfilter_get_by_name("buffersink");
    AVFilterInOut *outputs = avfilter_inout_alloc();
    AVFilterInOut *inputs  = avfilter_inout_alloc();
    enum AVPixelFormat pix_fmts[] = { AV_PIX_FMT_YUV420P, AV_PIX_FMT_NONE };

    *filter_graph = avfilter_graph_alloc();

    // 创建 buffer source
    snprintf(args, sizeof(args),
            "video_size=%dx%d:pix_fmt=%d:time_base=%d/%d:pixel_aspect=%d/%d",
            dec_ctx->width, dec_ctx->height, dec_ctx->pix_fmt,
            dec_ctx->time_base.num, dec_ctx->time_base.den,
            dec_ctx->sample_aspect_ratio.num, dec_ctx->sample_aspect_ratio.den);

    ret = avfilter_graph_create_filter(buffersrc_ctx, buffersrc, "in",
                                       args, NULL, *filter_graph);
    if (ret < 0) return ret;

    // 创建 buffer sink
    ret = avfilter_graph_create_filter(buffersink_ctx, buffersink, "out",
                                       NULL, NULL, *filter_graph);
    if (ret < 0) return ret;

    ret = av_opt_set_int_list(*buffersink_ctx, "pix_fmts", pix_fmts,
                              AV_PIX_FMT_NONE, AV_OPT_SEARCH_CHILDREN);
    if (ret < 0) return ret;

    // 设置输入输出
    outputs->name       = av_strdup("in");
    outputs->filter_ctx = *buffersrc_ctx;
    outputs->pad_idx    = 0;
    outputs->next       = NULL;

    inputs->name       = av_strdup("out");
    inputs->filter_ctx = *buffersink_ctx;
    inputs->pad_idx    = 0;
    inputs->next       = NULL;

    // 解析过滤器图
    ret = avfilter_graph_parse_ptr(*filter_graph, filters_descr,
                                   &inputs, &outputs, NULL);
    if (ret < 0) return ret;

    ret = avfilter_graph_config(*filter_graph, NULL);

    avfilter_inout_free(&inputs);
    avfilter_inout_free(&outputs);

    return ret;
}

// 使用示例：
// AVFilterContext *buffersrc_ctx, *buffersink_ctx;
// AVFilterGraph *filter_graph;
// init_filters("scale=640:480", dec_ctx, &buffersrc_ctx, &buffersink_ctx, &filter_graph);
//
// // 在解码循环中：
// av_buffersrc_add_frame_flags(buffersrc_ctx, frame, AV_BUFFERSRC_FLAG_KEEP_REF);
// while (av_buffersink_get_frame(buffersink_ctx, filtered_frame) >= 0) {
//     // 处理 filtered_frame
//     av_frame_unref(filtered_frame);
// }
```

### 5.5 图像缩放示例（libswscale）

```c
// scale_example.c
#include <libswscale/swscale.h>
#include <libavutil/imgutils.h>

int scale_image(AVFrame *src_frame, AVFrame *dst_frame, int dst_width, int dst_height) {
    // 创建缩放上下文
    struct SwsContext *sws_ctx = sws_getContext(
        src_frame->width, src_frame->height, src_frame->format,
        dst_width, dst_height, AV_PIX_FMT_YUV420P,
        SWS_BILINEAR, NULL, NULL, NULL
    );

    if (!sws_ctx) {
        fprintf(stderr, "Could not create sws context\n");
        return -1;
    }

    // 分配目标帧
    dst_frame->format = AV_PIX_FMT_YUV420P;
    dst_frame->width = dst_width;
    dst_frame->height = dst_height;
    av_frame_get_buffer(dst_frame, 0);

    // 执行缩放
    sws_scale(sws_ctx,
              (const uint8_t * const*)src_frame->data, src_frame->linesize,
              0, src_frame->height,
              dst_frame->data, dst_frame->linesize);

    sws_freeContext(sws_ctx);
    return 0;
}
```

### 5.6 音频重采样示例（libswresample）

```c
// resample_audio.c
#include <libswresample/swresample.h>
#include <libavutil/opt.h>

int resample_audio(AVFrame *src_frame, AVFrame *dst_frame,
                   int dst_sample_rate, AVChannelLayout dst_ch_layout) {

    // 创建重采样上下文
    SwrContext *swr_ctx = swr_alloc();

    // 设置输入参数
    av_opt_set_chlayout(swr_ctx, "in_chlayout", &src_frame->ch_layout, 0);
    av_opt_set_int(swr_ctx, "in_sample_rate", src_frame->sample_rate, 0);
    av_opt_set_sample_fmt(swr_ctx, "in_sample_fmt", src_frame->format, 0);

    // 设置输出参数
    av_opt_set_chlayout(swr_ctx, "out_chlayout", &dst_ch_layout, 0);
    av_opt_set_int(swr_ctx, "out_sample_rate", dst_sample_rate, 0);
    av_opt_set_sample_fmt(swr_ctx, "out_sample_fmt", AV_SAMPLE_FMT_S16, 0);

    // 初始化
    if (swr_init(swr_ctx) < 0) {
        fprintf(stderr, "Failed to initialize resampler\n");
        return -1;
    }

    // 分配输出帧
    dst_frame->sample_rate = dst_sample_rate;
    av_channel_layout_copy(&dst_frame->ch_layout, &dst_ch_layout);
    dst_frame->format = AV_SAMPLE_FMT_S16;
    dst_frame->nb_samples = av_rescale_rnd(
        src_frame->nb_samples, dst_sample_rate, src_frame->sample_rate, AV_ROUND_UP
    );
    av_frame_get_buffer(dst_frame, 0);

    // 执行重采样
    int ret = swr_convert(swr_ctx,
                          dst_frame->data, dst_frame->nb_samples,
                          (const uint8_t **)src_frame->data, src_frame->nb_samples);

    swr_free(&swr_ctx);
    return ret;
}
```

---

## 6. 常见问题与最佳实践

### 6.1 内存管理

#### 问题：内存泄漏

**最佳实践**：
- 始终成对使用分配和释放函数
- 使用 `av_frame_unref()` 而不是 `av_frame_free()` 来重用帧
- 使用 `av_packet_unref()` 而不是 `av_packet_free()` 来重用包

```c
// 正确的做法
AVPacket *pkt = av_packet_alloc();  // 分配一次
while (read_frame(...)) {
    av_packet_unref(pkt);            // 每次循环释放引用
    // 使用 pkt...
}
av_packet_free(&pkt);                // 最后释放结构

// 错误的做法
while (read_frame(...)) {
    AVPacket *pkt = av_packet_alloc();  // 每次循环都分配
    // 使用 pkt...
    // 忘记释放 -> 内存泄漏
}
```

### 6.2 时间戳处理

#### 问题：时间戳转换错误

**最佳实践**：
- 理解不同时间基（time_base）的含义
- 使用 `av_rescale_q()` 或 `av_packet_rescale_ts()` 进行时间戳转换

```c
// 转换时间戳从输入流到输出流
av_packet_rescale_ts(pkt,
                     in_stream->time_base,   // 源时间基
                     out_stream->time_base); // 目标时间基

// 或者手动转换
pkt->pts = av_rescale_q(pkt->pts, in_stream->time_base, out_stream->time_base);
pkt->dts = av_rescale_q(pkt->dts, in_stream->time_base, out_stream->time_base);
pkt->duration = av_rescale_q(pkt->duration, in_stream->time_base, out_stream->time_base);
```

### 6.3 错误处理

#### 问题：忽略返回值导致程序崩溃

**最佳实践**：
- 始终检查函数返回值
- 使用 `av_strerror()` 获取可读的错误信息

```c
int ret = avcodec_open2(codec_ctx, codec, NULL);
if (ret < 0) {
    char errbuf[128];
    av_strerror(ret, errbuf, sizeof(errbuf));
    fprintf(stderr, "Could not open codec: %s\n", errbuf);
    return -1;
}
```

### 6.4 线程安全

#### 问题：多线程访问冲突

**最佳实践**：
- 使用 `avcodec_open2()` 前设置 `codec_ctx->thread_count`
- 不要在多个线程中共享 `AVCodecContext`
- 每个线程使用独立的 `AVFormatContext`

```c
// 启用多线程解码
codec_ctx->thread_count = 4;  // 或使用 0 让 FFmpeg 自动选择
codec_ctx->thread_type = FF_THREAD_FRAME | FF_THREAD_SLICE;
```

### 6.5 硬件加速

#### 启用硬件加速解码

```c
// 查找支持硬件加速的解码器
const AVCodec *codec = avcodec_find_decoder_by_name("h264_cuvid");  // NVIDIA
// 或 "h264_qsv" (Intel QuickSync)
// 或 "h264_vaapi" (Linux VA-API)

// 设置硬件设备
AVBufferRef *hw_device_ctx = NULL;
av_hwdevice_ctx_create(&hw_device_ctx, AV_HWDEVICE_TYPE_CUDA, NULL, NULL, 0);
codec_ctx->hw_device_ctx = av_buffer_ref(hw_device_ctx);
```

### 6.6 性能优化

#### 最佳实践：

1. **使用流复制（Stream Copy）**：当不需要重新编码时
   ```bash
   ffmpeg -i input.mp4 -c copy output.mp4
   ```

2. **使用硬件加速**：
   ```bash
   ffmpeg -hwaccel cuda -i input.mp4 -c:v h264_nvenc output.mp4
   ```

3. **合理设置编码预设**：
   ```bash
   # 快速编码
   ffmpeg -i input.mp4 -preset ultrafast output.mp4

   # 高质量编码
   ffmpeg -i input.mp4 -preset slow -crf 18 output.mp4
   ```

4. **批量处理时使用多进程**：
   ```bash
   parallel ffmpeg -i {} -c:v libx264 {.}.mp4 ::: *.avi
   ```

### 6.7 常见编解码器选项

#### H.264/AVC (libx264)

```bash
# CRF 质量模式（推荐）
ffmpeg -i input.mp4 -c:v libx264 -crf 23 -preset medium output.mp4

# 两次编码
ffmpeg -i input.mp4 -c:v libx264 -b:v 2M -pass 1 -f null /dev/null
ffmpeg -i input.mp4 -c:v libx264 -b:v 2M -pass 2 output.mp4

# 自定义配置
ffmpeg -i input.mp4 -c:v libx264 -profile:v high -level 4.1 -crf 23 output.mp4
```

#### H.265/HEVC (libx265)

```bash
# CRF 模式
ffmpeg -i input.mp4 -c:v libx265 -crf 28 -preset medium output.mp4

# 设置 x265 参数
ffmpeg -i input.mp4 -c:v libx265 -x265-params "crf=28:keyint=60" output.mp4
```

#### VP9

```bash
# 两次编码（推荐）
ffmpeg -i input.mp4 -c:v libvpx-vp9 -b:v 2M -pass 1 -f null /dev/null
ffmpeg -i input.mp4 -c:v libvpx-vp9 -b:v 2M -pass 2 output.webm
```

#### AAC 音频

```bash
# 使用内置 AAC 编码器
ffmpeg -i input.wav -c:a aac -b:a 128k output.aac

# 使用 libfdk_aac（需要额外编译）
ffmpeg -i input.wav -c:a libfdk_aac -vbr 4 output.aac
```

---

## 7. 附录

### 7.1 常用编解码器列表

#### 视频编解码器

| 编解码器 | FFmpeg 名称 | 说明 |
|---------|------------|------|
| H.264/AVC | `libx264`, `h264` | 最广泛使用的视频编码 |
| H.265/HEVC | `libx265`, `hevc` | H.264 的继任者，更高压缩率 |
| VP8 | `libvpx` | Google 开发的开源编码 |
| VP9 | `libvpx-vp9` | VP8 的继任者 |
| AV1 | `libaom-av1`, `libsvtav1` | 下一代开源视频编码 |
| MPEG-4 | `mpeg4` | 经典视频编码 |
| MPEG-2 | `mpeg2video` | DVD 视频标准 |
| ProRes | `prores` | Apple 专业视频编码 |

#### 音频编解码器

| 编解码器 | FFmpeg 名称 | 说明 |
|---------|------------|------|
| AAC | `aac`, `libfdk_aac` | 最常用的音频编码 |
| MP3 | `libmp3lame` | 经典音频编码 |
| Opus | `libopus` | 低延迟音频编码 |
| Vorbis | `libvorbis` | Ogg 音频编码 |
| FLAC | `flac` | 无损音频编码 |
| AC-3 | `ac3` | 杜比数字音频 |
| DTS | `dca` | DTS 音频 |

### 7.2 常用容器格式

| 格式 | 扩展名 | 说明 |
|------|--------|------|
| MP4 | `.mp4` | 最通用的视频容器 |
| Matroska | `.mkv` | 开源多媒体容器 |
| WebM | `.webm` | 网络视频容器 |
| AVI | `.avi` | Windows 视频容器 |
| FLV | `.flv` | Flash 视频容器 |
| MOV | `.mov` | QuickTime 容器 |
| TS | `.ts` | 传输流容器 |
| M3U8/HLS | `.m3u8` | HTTP 直播流 |

### 7.3 像素格式（Pixel Format）

| 格式 | 说明 | 用途 |
|------|------|------|
| `yuv420p` | 4:2:0 YUV 平面格式 | 最常用，大多数编码器默认 |
| `yuv422p` | 4:2:2 YUV 平面格式 | 专业视频 |
| `yuv444p` | 4:4:4 YUV 平面格式 | 高质量视频 |
| `rgb24` | 24位 RGB | 图像处理 |
| `rgba` | 32位 RGBA（带透明度） | 图像处理 |
| `gray` | 灰度 | 黑白视频 |
| `nv12` | 4:2:0 NV12 格式 | 硬件加速常用 |

### 7.4 音频采样格式（Sample Format）

| 格式 | 说明 |
|------|------|
| `u8` | 无符号8位整数 |
| `s16` | 有符号16位整数 |
| `s32` | 有符号32位整数 |
| `flt` | 32位浮点数 |
| `dbl` | 64位浮点数 |
| `u8p` | 无符号8位整数（平面） |
| `s16p` | 有符号16位整数（平面） |
| `fltp` | 32位浮点数（平面） |

### 7.5 常用过滤器

#### 视频过滤器

| 过滤器 | 说明 | 示例 |
|--------|------|------|
| `scale` | 缩放 | `-vf scale=1280:720` |
| `crop` | 裁剪 | `-vf crop=640:480:0:0` |
| `rotate` | 旋转 | `-vf rotate=90*PI/180` |
| `transpose` | 转置 | `-vf transpose=1` |
| `hflip` | 水平翻转 | `-vf hflip` |
| `vflip` | 垂直翻转 | `-vf vflip` |
| `overlay` | 叠加 | `-filter_complex overlay=10:10` |
| `drawtext` | 文字 | `-vf drawtext=text='Hello'` |
| `fps` | 帧率 | `-vf fps=30` |
| `setpts` | 时间戳 | `-vf setpts=0.5*PTS` |
| `fade` | 淡入淡出 | `-vf fade=in:0:30` |
| `eq` | 调整亮度对比度 | `-vf eq=brightness=0.1` |

#### 音频过滤器

| 过滤器 | 说明 | 示例 |
|--------|------|------|
| `volume` | 音量 | `-af volume=0.5` |
| `atempo` | 速度 | `-af atempo=1.5` |
| `aresample` | 重采样 | `-af aresample=44100` |
| `amerge` | 合并 | `-filter_complex amerge` |
| `aecho` | 回声 | `-af aecho=0.8:0.9:1000:0.3` |
| `afade` | 淡入淡出 | `-af afade=in:0:3` |
| `highpass` | 高通滤波 | `-af highpass=f=200` |
| `lowpass` | 低通滤波 | `-af lowpass=f=3000` |

### 7.6 编译和链接

#### 编译示例程序

```bash
# 基本编译
gcc example.c -lavcodec -lavformat -lavutil -o example

# 包含所有库
gcc example.c \
    -lavcodec \
    -lavformat \
    -lavutil \
    -lavfilter \
    -lavdevice \
    -lswscale \
    -lswresample \
    -o example

# 使用 pkg-config
gcc example.c $(pkg-config --cflags --libs libavcodec libavformat libavutil) -o example
```

#### Makefile 示例

```makefile
CC = gcc
CFLAGS = -Wall -O2
LIBS = -lavcodec -lavformat -lavutil -lswscale -lswresample

all: decode_video encode_video transcode

decode_video: decode_video.c
	$(CC) $(CFLAGS) $< $(LIBS) -o $@

encode_video: encode_video.c
	$(CC) $(CFLAGS) $< $(LIBS) -o $@

transcode: transcode.c
	$(CC) $(CFLAGS) $< $(LIBS) -o $@

clean:
	rm -f decode_video encode_video transcode
```

### 7.7 参考资源

#### 官方文档
- FFmpeg 官网：https://ffmpeg.org/
- FFmpeg 文档：https://ffmpeg.org/documentation.html
- API 文档：https://ffmpeg.org/doxygen/trunk/
- Wiki：https://trac.ffmpeg.org/wiki

#### 示例代码
- 官方示例：`doc/examples/` 目录
- GitHub 示例：https://github.com/FFmpeg/FFmpeg/tree/master/doc/examples

#### 社区资源
- FFmpeg 用户邮件列表：ffmpeg-user@ffmpeg.org
- FFmpeg 开发邮件列表：ffmpeg-devel@ffmpeg.org
- Stack Overflow：标签 `ffmpeg`

#### 书籍推荐
- "FFmpeg Basics" by Frantisek Korbel
- "Learn FFmpeg libav" online tutorials

---

## 结语

本手册涵盖了 FFmpeg 的 CLI 工具使用和 API 编程的核心内容。FFmpeg 是一个功能强大且复杂的多媒体框架，建议：

1. **从简单开始**：先掌握基本的 CLI 命令，再学习 API 编程
2. **多实践**：通过实际项目加深理解
3. **查阅文档**：遇到问题时参考官方文档和示例代码
4. **关注更新**：FFmpeg 持续更新，关注新特性和 API 变化

祝你在使用 FFmpeg 的过程中取得成功！

---

**手册版本**：1.0
**最后更新**：2025年
**基于**：FFmpeg 源代码分析
