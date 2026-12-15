# NAVI VIDEOCAP

<p align="left">
  <img src="https://img.shields.io/badge/Linux-V4L2-2D3748?style=flat-square&amp;logo=linux&amp;logoColor=white" alt="Linux V4L2" />
  <img src="https://img.shields.io/badge/FFmpeg-MKV-007808?style=flat-square&amp;logo=ffmpeg&amp;logoColor=white" alt="FFmpeg and MKV" />
  <img src="https://img.shields.io/badge/Status-Planned-6D28D9?style=flat-square" alt="planned" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT license" />
</p>

a planned CLI tool for continuous video recording from a Linux V4L2 device such as `/dev/video0`.

## motivation

older camcorders with a wired video output can still provide a live signal when tapes are unavailable. NAVI VIDEOCAP is intended to save that signal to files through a compatible Linux capture device.

a future goal is to share recordings with other devices over Wi-Fi.

## planned behavior

- wait for a video stream and save it to an `.mkv` file with FFmpeg.
- close the file when the stream ends and start a new one when it returns.
- print a message when the script starts or stops, the stream connects or disconnects, or a file is saved.

## structure

- [`src/main.py`](src/main.py) will run the capture loop and print status messages.
- [`src/logic.py`](src/logic.py) will handle recording and file output.

[MIT license](LICENSE)
