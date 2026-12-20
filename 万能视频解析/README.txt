万能视频解析（PCL+ 插件）
========================

安装：直接使用插件包「万能视频解析.zip」（拖进 PCL+ 窗口，或在 百宝箱 → 插件管理 → 添加插件）。
本目录是已安装版本。

功能：
• Bilibili：支持 BV / av / b23.tv 短链与整段分享文案，自动读取可用清晰度（1080P / 720P / 480P / 360P 等）；
  720P 及以下可直接单文件下载，1080P 及以上使用 ffmpeg 合并音视频（自动检测 C:\ffmpeg\bin\ffmpeg.exe、PATH 或 tools\ffmpeg.exe）。
• 抖音视频：支持 v.douyin.com 短链、video 长链与分享文案，可选 最高画质 / 720P / 360P，无水印 MP4。
• 抖音图文：在保存目录下按图文标题创建子目录（非法字符自动忽略），依次保存为 p1.jpg、p2.jpg…；
  实况图同时保存 pN.jpg 和 pN.mp4。

目录：
  set.json        插件名与介绍（必需）
  Custom.xaml     插件页面与按钮指令（必需）
  icon.png        插件图标
  tools/VideoParser.exe + Newtonsoft.Json.dll   解析下载工具
  src/Program.cs  工具源码

默认保存目录：用户目录\Downloads\PCL+万能视频解析（可在页面里修改）。
仅限个人学习与备份使用，请勿传播或用于商业用途。
