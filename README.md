# 😴 Sleep Detect Alarm System

A Python-based computer vision application that monitors eye movements through a webcam to detect signs of drowsiness. When the user's eyes remain closed for a specified duration, the system displays a visual warning and plays an alarm to help prevent accidental sleep.

---

## Features

* 👁️ Real-time eye monitoring using a webcam
* 🟢 Green face bounding box while the user is awake
* 🟠 Eye closure timer with a progress indicator
* 🔴 Red warning overlay when drowsiness is detected
* 🔊 Alarm sound that continues until the eyes reopen
* ⚙️ Adjustable detection sensitivity and alert duration

---

## Requirements

* Python 3.8 or later
* Webcam
* Required Python libraries

Install the dependencies:

```bash
pip install mediapipe opencv-python numpy pygame
```

---

## Project Setup

1. Download or clone this repository.
2. Place an alarm sound (`.mp3` or `.wav`) in the project folder.
3. Update the alarm file name in `sleep_alarm.py` if necessary:

```python
ALARM_SOUND_FILE = "your_alarm_file.mp3"
```

You can also modify the following values to adjust the detection behavior:

| Variable             | Default | Purpose                                    |
| -------------------- | ------- | ------------------------------------------ |
| `EAR_THRESHOLD`      | `0.22`  | Determines when eyes are considered closed |
| `EYE_CLOSED_SECONDS` | `2.5`   | Time before the alarm is activated         |

---

## Running the Application

Execute the following command:

```bash
python sleep_alarm.py
```

Press **Q** to close the application.

---

## Working Principle

The application uses **MediaPipe Face Mesh** to detect facial landmarks from the webcam feed. It calculates the **Eye Aspect Ratio (EAR)** for both eyes in every frame.

* Eyes open → Normal monitoring with a green face box.
* Eyes closed briefly → A timer starts counting.
* Eyes closed longer than the configured limit → A red warning appears and the alarm begins playing.
* Once the eyes reopen, the alarm automatically stops.

---

## Status Display

| Condition               | Display                                    |
| ----------------------- | ------------------------------------------ |
| Awake                   | 🟢 Green face box with **AWAKE** indicator |
| Eyes closed temporarily | 🟠 Progress bar showing elapsed time       |
| Drowsiness detected     | 🔴 Red alert screen with alarm sound       |

---

## Troubleshooting

| Issue                     | Suggested Solution                                                             |
| ------------------------- | ------------------------------------------------------------------------------ |
| Webcam not detected       | Change `cv2.VideoCapture(1)` to `cv2.VideoCapture(0)` in `sleep_alarm.py`.     |
| Alarm sound not working   | Verify that the alarm file exists and the filename matches `ALARM_SOUND_FILE`. |
| Frequent false detections | Increase the `EAR_THRESHOLD` value slightly.                                   |
| Alarm activates too early | Increase `EYE_CLOSED_SECONDS` to a higher value.                               |

---

## Technologies Used

* Python
* OpenCV
* MediaPipe Face Mesh
* NumPy
* Pygame
