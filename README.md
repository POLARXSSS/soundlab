# 听听差别 · 在线音质对比测试

**[打开播放器，开始试听](https://polarxsss.github.io/soundlab/)**

你能听出 128 kbps 和 320 kbps 的区别吗？选一段音乐，保持音量不变，切换 MP3 码率或按住按钮听 FLAC 原音。想减少心理暗示，可以直接做 10 轮 ABX 盲测。

[![听听差别网页播放器，顶部是六条频谱曲线，底部是码率、采样率和位深滑块](./listen-preview.png)](https://polarxsss.github.io/soundlab/)

## 三种试听方法

| 想听什么 | 可以这样试 |
| --- | --- |
| MP3 压缩对高频的影响 | 播放 Moon Tide，把码率从原值调到 32 kbps，留意打击乐的清晰度，再逐档调高。 |
| 两档码率能否听出差别 | 播放 Amber Hour，选择 ABX 盲测，比较 128 和 320 kbps。每轮听完 A、B 和 X，判断 X 与哪个版本相同。 |
| 采样率和位深分别有什么影响 | 播放 Glass Harbor，单独比较 44.1 和 96 kHz。恢复原值后，再比较 16 和 24 bit。 |

频谱图高亮当前档位，淡线对应同一时刻的其他档位。差异试听会把原音和对齐后的处理结果相减。切回原音时音量可能明显增大，请保持舒适的音量。

## 使用自己的音乐

点击「导入音乐」可多选文件，或在支持的浏览器里选择整个下载文件夹。支持浏览器可解码的 MP3、FLAC、WAV、M4A 等普通音频。歌曲与目录信息在设备上处理，不上传到服务器。单曲上限为 30 分钟、350 MB，实际可用长度也受设备内存限制。

## 音源与播放

- Moon Tide、Amber Hour、Into the Mist 是 Sound 生成的 48 kHz / 16 bit 原创片段。Glass Harbor 是在 96 kHz 下合成并混音的 24 bit 原创器乐曲。四首试听曲都以 FLAC 分段加载。
- 三个滑块均选择原值时，播放器优先按源采样率解码。MP3 编码最高支持 48 kHz，必要的转换会在信号路径中显示。浏览器音频上下文的采样率无法保证设备最终输出规格。
- 点击曲名下方的信息可查看音源参数。已有损失无法通过提高码率、升频或增加位深恢复。

本仓库保存 GitHub Pages 部署文件。前端使用 Web Audio API、WebAssembly、LAME 和 music-metadata。依赖许可见首页 HTML 源码。

[在线试听](https://polarxsss.github.io/soundlab/) · [站点地图](https://polarxsss.github.io/soundlab/sitemap.xml) · [反馈问题](https://github.com/POLARXSSS/soundlab/issues)
