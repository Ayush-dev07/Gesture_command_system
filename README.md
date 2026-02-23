# Gesture_command_system.

🖐 Gesture-Based System Controller (Linux Mint)

Control your Linux system using real-time hand gestures powered by MediaPipe + OpenCV.

This project turns your webcam into a gesture recognition interface that can:

Switch applications

Close windows

Minimize windows

Open terminal

Navigate using swipe gestures

Optimized for low-end systems (4GB RAM).

🚀 Features:

| Gesture        | Action                           |
| -------------- | -------------------------------- |
| ✊ Fist         | Close current window             |
| 👉 Swipe Left  | Switch to previous application   |
| 👈 Swipe Right | Switch to next application       |
| 👇 Swipe Down  | Minimize current window          |
| 👆 Swipe Up    | Open Terminal                    |
| 🖐 Open Palm   | Open Terminal (optional feature) |

🧠 Tech Stack

Python 3.x

OpenCV (system package)

MediaPipe (Hands solution)

xdotool (Linux window control)

⚡ Performance Optimization (Low-End Systems)

To improve responsiveness:

1.Set camera resolution to 320x240

2.Use model_complexity=0

3.Disable landmark drawing

4.Limit FPS to 15–20

5.Process every 2nd frame if needed

🛠 How It Works

1.Webcam captures frames

2.MediaPipe detects hand landmarks

3.Rule-based gesture logic determines action

4.xdotool executes Linux keyboard shortcuts

🖥 Supported Environment

Linux Mint (tested)

Python 3.9 / 3.10 recommended

Works on low-end CPUs (no GPU required)

🧪 Known Issues

1.Poor lighting reduces accuracy

2.Fast hand motion may skip detection

3.Multiple hands are not supported (by design for performance)

📈 Future Improvements

1.Gesture confidence scoring

2.Multi-hand gestures

3.Background daemon mode

4.Custom gesture training

5.UI feedback overlay

Author

Ayush, AI/ML enthusiast.
