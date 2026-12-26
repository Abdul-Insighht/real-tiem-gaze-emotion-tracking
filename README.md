# Real-Time Eye-Gaze & Facial Emotion Tracking

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-Iris%20%2B%20FER2013-0097A7)](https://developers.google.com/mediapipe)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)


Multimodal webcam analytics system combining **MediaPipe 468-landmark iris gaze estimation** with **FER-2013 CNN facial emotion recognition**, live directional bar-chart visualization, and CSV telemetry logging.

## Key Features
- **Iris-Anchored Gaze Tracking**: Computes horizontal/vertical gaze vectors from MediaPipe eye & iris landmarks (`468`+) to classify fixation vs. left/right gaze direction.
- **Concurrent Emotion Recognition**: Evaluates facial expressions using a pretrained FER-2013 Keras model.
- **Live Analytics & CSV Telemetry**: Renders real-time gaze distribution bars on video and logs frame-by-frame `[Frame, Gaze_X, Gaze_Y, Fixation, Side]` records.

## System Pipeline
```mermaid
flowchart LR
  A["Webcam Stream"] --> B["MediaPipe Face & Iris Landmarks"]
  B --> C["Gaze Vector & Fixation Estimation"]
  A --> D["FER-2013 Emotion Classifier"]
  C --> E["Live Bar Visualizer & CSV Logger"]
  D --> E
```

## Project Structure
```
real-tiem-gaze-emotion-tracking/
├── main_tracker.py           # Main webcam gaze & emotion tracking loop
├── gaze_tracker_utils.py     # Iris landmark gaze vector computation
├── gaze_visualizer.py        # Real-time directional bar-chart overlay
├── gaze_logger.py            # Frame-level CSV telemetry logger
├── fer2013_emotion_model.h5  # Pretrained facial emotion CNN
└── requirements.txt
```

## Tech Stack
Python · OpenCV · MediaPipe · TensorFlow / Keras · NumPy

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/real-tiem-gaze-emotion-tracking.git
cd real-tiem-gaze-emotion-tracking
pip install -r requirements.txt
python main_tracker.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
