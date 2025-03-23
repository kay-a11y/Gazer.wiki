# YouTube 最高分辨率封面和视频下载自动化

## **脚本地址:**

封面: [downloadCover.py](https://github.com/kay-a11y/Gazer/blob/main/YouTube/API/downloadCover.py)

视频: [downloadVideo.py](https://github.com/kay-a11y/Gazer/blob/main/YouTube/API/downloadVideo.py)

## 提要

这两个脚本是根据 [pytubefix](https://github.com/JuanBindez/pytubefix) 库整理出来的. 下载视频时可能会出现 Opus 解码错误, 我测试了几个视频最终合成效果良好. 如果有问题可以尝试调用 yt-dlp 命令下载视频.

## 使用方法

1.  克隆或下载项目代码。
2.  安装依赖: `pip install requests pytubefix`, 或者克隆项目代码后 `pip install -r requirements.txt`
3.  确保已经安装 `ffmpeg`, 可参考之前写的 wiki[下载-ffmpeg](https://github.com/kay-a11y/Gazer/wiki/Bili-Downloader#%E4%B8%8B%E8%BD%BD-ffmpeg)

### [下载封面脚本](https://github.com/kay-a11y/Gazer/blob/main/YouTube/API/downloadCover.py)

*  脚本顶部: 指定常量 `COVER_FOLDER`, 脚本默认为 `E:\Gazer\YouTube\data\cover`, 作为保存 jpg 文件路径.
*  主函数处: 指定 `video_url`, 要下载封面的视频 URL, 格式如`https://www.youtube.com/watch?v=dQw4w9WgXcQ`, 保证参数格式正确, 不要带秒数的参数等.
*  主函数处: 指定封面的 jpg 文件名 `cover_name`

### [下载视频脚本](https://github.com/kay-a11y/Gazer/blob/main/YouTube/API/downloadVideo.py)

*  脚本顶部: 指定常量 `VIDEO_FOLDER`, 脚本默认为 `E:\Gazer\YouTube\data\video`, 作为保存 mp4 文件路径.
*  主函数处: 指定 `video_url`, 要下载视频的 URL, 格式如`https://www.youtube.com/watch?v=dQw4w9WgXcQ`, 保证参数格式正确, 不要带秒数的参数等.
*  主函数处: 指定视频的 mp4 文件名 `video_name`

**首次运行**

*   第一次运行此代码时，它会在你的终端或控制台中打开一个浏览器窗口，要求你登录你的 Google 账号并授权 `pytubefix` 访问你的 YouTube 数据。
*   授权成功后，它会下载视频。
*   由于启用了 `allow_oauth_cache=True`，以后运行此脚本时就不需要再次登录了（除非缓存过期或被清除）。