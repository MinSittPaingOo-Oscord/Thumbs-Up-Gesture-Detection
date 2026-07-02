# 👍 Thumbs Up Gesture Detection

A real-time computer vision project that detects the **Thumbs Up** hand gesture using a webcam. The application leverages **MediaPipe Hands** for hand landmark detection and **OpenCV** for real-time video processing.

When a thumbs-up gesture is detected, the application displays **"Thumbs Up!"** on the screen; otherwise, it shows **"No Thumbs Up"**.

## Features

- 📷 Real-time webcam capture
- ✋ Hand landmark detection
- 👍 Automatic thumbs-up gesture recognition
- ⚡ Live visual feedback
- 🎯 Lightweight and fast performance

## Technologies Used

- Python
- OpenCV
- MediaPipe

## How It Works

1. Captures live video from the webcam.
2. Detects the user's hand using MediaPipe Hands.
3. Tracks the positions of hand landmarks.
4. Compares the thumb and finger positions.
5. Determines whether the gesture is a thumbs-up.
6. Displays the recognition result in real time.

## Requirements

- Python 3.x
- OpenCV
- MediaPipe

Install dependencies:

```bash
pip install opencv-python mediapipe
```

## Future Improvements

- Support multiple hand gestures.
- Improve recognition accuracy.
- Add gesture-controlled system commands.
- Detect multiple hands simultaneously.
