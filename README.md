# AI Virtual Mouse using OpenCV and MediaPipe

Control the mouse pointer with your hand in front of your computer's webcam. The project uses OpenCV to read webcam frames, MediaPipe Hands to locate hand landmarks, and PyAutoGUI to move and click the system pointer.

## Features

- Tracks the index fingertip and maps its position to the screen.
- Clicks when the thumb and index fingertip are close together.
- Shows a mirrored webcam preview with hand landmarks and fingertip markers.

## Requirements

- Python 3
- A working webcam
- The packages listed in [`requirements.txt`](requirements.txt)

## Setup

Open a terminal in the project directory. It is recommended to create and activate a virtual environment, then install the dependencies:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks activation, use the Python executable inside `.venv` directly or activate the environment using your IDE.

## Run

```powershell
python main.py
```

The application opens the webcam at index `0` and displays a window titled **Virtual Mouse**. Allow camera access when prompted. Move your index fingertip to move the pointer. Touch or bring your thumb close to your index fingertip to click; the script waits one second after each click before it can click again. Press **q** while the preview window is focused to exit.

## Dependencies

- `opencv-python` and `opencv-contrib-python` - webcam capture and image processing
- `mediapipe` — hand landmark detection
- `pyautogui` — system pointer movement and clicks
- `numpy` — numerical operations used by the project dependencies

## Notes

- The pointer is mapped from the webcam image to the full screen. Because the preview is mirrored, hand movement follows the mirrored view.
- The click distance is currently a fixed 20 screen pixels. Detection and clicking may vary with camera position, lighting, and hand visibility.
- PyAutoGUI may require accessibility or input-control permission from your operating system.
