<p align="center"><img src="docs/assets/banner.png" alt="imgprocess1.py: Show your webcam feed in a window with Python and OpenCV" width="880"></p>
<p align="center"><strong>Show your webcam feed in a window with Python and OpenCV</strong></p>
<p align="center"><a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/imgprocess1.py" alt="License"></a> <a href="https://github.com/conao3/imgprocess1.py/stargazers"><img src="https://img.shields.io/github/stars/conao3/imgprocess1.py?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#installation">Install</a> | <a href="#usage">Usage</a> | <a href="#license">License</a></p>

Testing a webcam or prototyping a computer vision pipeline starts with verifying that OpenCV can read frames from your camera device. `imgprocess1.py` provides a minimal script (`capture.py`) that opens the default webcam and displays the live video stream in a desktop window.

## Installation

Clone the repository and install OpenCV and NumPy:

```bash
git clone https://github.com/conao3/imgprocess1.py.git
cd imgprocess1.py
pip install opencv-python numpy
```

## Usage

Run `capture.py` to open the webcam preview window:

```bash
python capture.py
```

### How It Works

- Opens camera index `0` with `cv2.VideoCapture(0)`.
- Displays each captured frame in a window named `frame` via `cv2.imshow('frame', frame)`.
- Press `ESC` while the window is focused to close the preview and release the camera.

## License

Licensed under the [Apache-2.0 License](LICENSE). Copyright (c) conao3.
