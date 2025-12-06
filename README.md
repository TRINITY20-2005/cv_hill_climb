# 🏎️ Hand Gesture Controller for Hill Climb Racing

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-orange)

A computer vision-based project that allows you to play the popular game **Hill Climb Racing** using only hand gestures. By leveraging **OpenCV** and **MediaPipe**, this script detects hand landmarks in real-time and maps specific gestures to keyboard inputs (Gas and Brake).

## 🎮 How It Works

The program captures video input from your webcam and processes it using Google's MediaPipe framework to detect hand landmarks. It counts the number of fingers held up to trigger specific game actions:

* **🖐️ Open Hand (5 Fingers):** Triggers the **Gas/Accelerator** (Right Arrow Key).
* **✊ Closed Fist (0 Fingers):** Triggers the **Brake** (Left Arrow Key).
* **Neutral Hand:** No action (Keys released).

It uses a custom `directkeys` module to simulate hardware-level key presses, ensuring compatibility with DirectX-based games where standard Python libraries (like `pyautogui`) might fail.

## 🛠️ Tech Stack

* **Python:** Core programming language.
* **OpenCV (`cv2`):** For image processing and video capture.
* **MediaPipe:** For efficient, real-time hand tracking and landmark detection.
* **DirectKeys:** A helper script (using `ctypes`) to send low-level keyboard inputs to the OS.

## ⚙️ Prerequisites

Before running the project, ensure you have Python installed.
