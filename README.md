# Frigate 在 Radxa A7Z 上采集 ASTRA Pro 视频流与音频流

本仓库包含在 Radxa A7Z 上部署 Frigate 并采集 USB 摄像头（`/dev/video0`）与 ASTRA Pro 麦克风（`hw:1,0`）的完整示例配置：
- `docker-compose.yml`：容器编排、设备与端口映射、缓存与时区
- `config/config.yml`：go2rtc 视频/音频采集、相机输入角色、录制参数
- 似乎由于usb2.0带宽不够，没办法使用OpenNI_v2.3开启astra pro的红外和深度视频流

## 硬件与环境
- 开发板：`Radxa A7Z`
- 摄像头：`UVC /dev/video0`
- 麦克风：`ASTRA Pro`，ALSA 设备名 `hw:1,0`
- 操作系统：Linux（支持 ALSA）
- 依赖：Docker、Docker Compose

## 快速开始
- 克隆本仓库后在同级目录执行：
  - `docker compose up -d`
  - 访问 UI：`http://<设备IP>:5000`
  - 访问 go2rtc 面板：`http://<设备IP>:1984`

## 配置要点（编辑指南）
- 设备映射（`docker-compose.yml`）：
  - 映射视频：`/dev/video0:/dev/video0`
  - 映射音频：`/dev/snd:/dev/snd`
  - 可选媒体控制：`/dev/media0:/dev/media0`
  - 端口：`5000`(UI)、`1984`(go2rtc)、`8554`(RTSP)、`8555/tcp+udp`(WebRTC)
  - `shm_size: 128mb` 与 `tmpfs:/tmp/cache` 提升稳定性
- 视频采集（`config/config.yml` → `go2rtc.streams.usb_cam`）：
  - `ffmpeg:device?video=0&video_size=1280x720#video=h264` 将本地 UVC 摄像头转为 H.264，兼容浏览器与录制
- 音频采集（`config/config.yml` → `go2rtc.streams.usb_cam`）：
  - `exec:ffmpeg -hide_banner -f alsa -ac 1 -ar 16000 -i hw:1,0 -c:a aac -b:a 64k -rtsp_transport tcp -f rtsp {{output}}` 将 ASTRA Pro 麦克风转码为 AAC 注入同名流
- 相机输入与角色（`config/config.yml` → `cameras.usb_cam.ffmpeg.inputs`）：
  - `roles: detect, record, audio` 指向 `rtsp://127.0.0.1:8554/usb_cam` 的 go2rtc 重串流
- 录制音频（`config/config.yml` → `ffmpeg.output_args.record`）：
  - `preset-record-generic-audio-aac` 将 AAC 音频写入 MP4 录制片段
- 音频事件（可选）：
  - 全局启用：`audio.enabled: true`
  - 单相机启用：`cameras.usb_cam.audio.enabled: true`

## 验证音视频采集
- UI 验证：
  - 打开 Frigate UI，进入 `usb_cam` 单画面；有声需允许浏览器音频
  - 打开 go2rtc 面板，查看 `usb_cam` 的 `medias` 是否包含 `audio:AAC`
- 录制文件验证（容器内）：
  - 查找最新文件：
    - `ls -t /media/frigate/recordings/*/*/usb_cam/*.mp4 | head -n1`
  - 检查音频轨：
    - `ffprobe -hide_banner -v error -show_streams -select_streams a -of default=noprint_wrappers=1:nokey=1 <录制文件>`
    - 期望包含：`codec_name=aac`、`sample_rate=16000`、`channels=1/2`

## 常见问题
- 音频线程重复重启或无音轨：
  - 确认容器内 FFmpeg 支持 ALSA：`ffmpeg -f alsa -i hw:1,0 -t 1 -f null -`
  - 提高音频码率：`-b:a 96k`
  - 确保 `roles: audio` 指向含 AAC 的同名重串流
- 启动后绿色/异常图像：
  - 校准摄像头分辨率，保证 `video_size` 与实际支持一致（`v4l2-ctl --list-formats-ext -d /dev/video0`）
- 负载过高：
  - 建议将 `detect.fps` 调整到 `5`，并启用硬件加速预设（如平台支持）

## 参考链接
- Frigate 官方文档：https://docs.frigate.video/
- Frigate 配置参考（中文）：https://cnb.cool/frigate-cn/docs/-/tree/main/docs/frigate

## SEO 关键词
- Radxa A7Z、ASTRA Pro、Frigate、go2rtc、USB 摄像头、ALSA、AAC 音频、Docker Compose、视频流、音频流、NVR、Home Assistant、RTSP、WebRTC

---
版权与致谢：本示例基于 Frigate 项目与 go2rtc 实现，感谢开源社区的支持。
