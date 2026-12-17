# navi videocap

<p align="left">
  <img src="https://img.shields.io/badge/linux-V4L2-2D3748?style=flat-square&amp;logo=linux&amp;logoColor=white" alt="linux V4L2" />
  <img src="https://img.shields.io/badge/ffmpeg-MKV-007808?style=flat-square&amp;logo=ffmpeg&amp;logoColor=white" alt="ffmpeg and MKV" />
  <img src="https://img.shields.io/badge/status-planned-6D28D9?style=flat-square" alt="planned" />
  <img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT license" />
</p>

a planned CLI tool for continuous video recording from a linux V4L2 device such as `/dev/video0`.

## motivation

older camcorders with a wired video output can still provide a live signal when tapes are unavailable. navi videocap is intended to save that signal to files through a compatible linux capture device.

a future goal is to share recordings with other devices over wi-fi.

## planned behavior

- wait for a video stream and save it to an `.mkv` file with ffmpeg.
- close the file when the stream ends and start a new one when it returns.
- print a message when the script starts or stops, the stream connects or disconnects, or a file is saved.

## structure

- [`src/main.py`](src/main.py) will run the capture loop and print status messages.
- [`src/logic.py`](src/logic.py) will handle recording and file output.

[MIT license](LICENSE)
