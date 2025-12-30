# imgprocess1.py

A simple webcam capture and display tool built with OpenCV.

## Overview

This project provides a minimal Python script for capturing video from your webcam and displaying it in real-time. Press the ESC key to exit.

## Requirements

- Python 3.6+
- OpenCV (`opencv-python`)
- NumPy

## Installation

1. Clone the repository:

```bash
git clone https://github.com/conao3/imgprocess1.py.git
cd imgprocess1.py
```

2. Install dependencies:

```bash
pip install opencv-python numpy
```

## Usage

Run the capture script:

```bash
python capture.py
```

A window will open displaying the live feed from your default camera (device 0). Press ESC to close the window and exit.

## How It Works

The script uses OpenCV's `VideoCapture` to access the webcam and continuously reads frames in a loop. Each frame is displayed using `imshow`, and the program listens for the ESC key (keycode 27) to terminate gracefully.

## License

See the repository for license information.
