# Adaptive Motion Detection using OpenCV

This project implements a real-time motion detection system using classical computer vision techniques and adaptive background modeling. The system is designed to detect persistent, large-scale motion while minimizing noise and false positives.

## Overview

The application captures live video from a webcam and identifies moving objects by learning and continuously updating a background model. Motion is confirmed only if it persists across multiple consecutive frames, ensuring stable and reliable detection.

## Features

- Adaptive background subtraction using MOG2
- Shadow suppression and noise filtering
- Morphological operations for cleaner motion regions
- Persistent motion verification across frames
- Bounding box visualization for detected motion
- Real-time processing using OpenCV

## Tech Stack

- Python
- OpenCV
- NumPy

## How It Works

1. Captures frames from a live webcam feed
2. Learns and updates the background using MOG2
3. Extracts foreground motion regions
4. Filters noise using morphological operations
5. Tracks motion persistence across frames
6. Triggers an alert state when sustained motion is detected

## Limitations

- Optimized for detecting large, persistent motion
- Intentionally ignores small or brief movements (e.g., eye blinking)
- Not suitable for gesture recognition or fine-grained motion analysis
- Does not perform object classification or tracking

## Future Improvements

- Region-of-interest based motion detection
- Hand and body landmark detection using MediaPipe
- Gesture recognition using machine learning or deep learning
- Object classification for semantic motion understanding
