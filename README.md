# Face Recognition + Gender Prediction System

This project combines:

- OpenCV Haar Cascade for face detection
- MobileNetV2 transfer learning for face recognition
- OpenCV DNN for gender prediction
- `gender-guesser` plus custom rules for name-based gender hints

## Current structure

```text
TASK-3-Face-Recognition-Gender-Prediction-System--main/
├── .gitignore
├── capture_faces.py
├── gender_predictor.py
├── label_map.json
├── README.md
├── recognize_faces.py
├── requirements.txt
├── train_model.py
├── data/
│   └── registered_faces/
└── models/
    └── face_model.keras
```



## Setup

```bash
pip install -r requirements.txt
```

## Capture faces

```bash
python capture_faces.py --name Durga --count 150
```

## Train the model

```bash
python train_model.py
```

This script:

- scans `data/registered_faces/`
- splits the data into train/validation/test sets
- trains a MobileNetV2 classifier
- saves `models/face_model.keras`
- regenerates `label_map.json`

## Recognize faces

```bash
python recognize_faces.py
```

The recognition window shows the predicted name, confidence, and any available gender hint.

## Gender prediction files

The OpenCV gender model files (optional) are:

- `models/gender_net.caffemodel`  (Optional — improves face-based gender prediction)
- `models/gender_deploy.prototxt` (Optional — model proto)

If those files are not present the project will fall back to the name-based gender hints implemented in `gender_predictor.py`.

## Notes

This repository is suitable as a beginner project or college demo, but the recognition model is only as good as the number and quality of registered faces.
