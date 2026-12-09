# NAVI VIDEOCAP

a planned CLI tool for continuous video recording from a Linux V4L2 device such as `/dev/video0`.

## planned behavior

- wait for a video stream and save it to an `.mkv` file with FFmpeg.
- close the file when the stream ends and start a new one when it returns.
- print a message when the script starts or stops, the stream connects or disconnects, or a file is saved.

## structure

- [`src/main.py`](src/main.py) will run the capture loop and print status messages.
- [`src/logic.py`](src/logic.py) will handle recording and file output.

[MIT license](LICENSE)
