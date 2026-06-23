# 🚗 Car Number Plate Detection System using YOLOv8

## Overview

This project presents an AI-powered Car Number Plate Detection System developed using YOLOv8 and Computer Vision techniques. The model is trained to accurately detect vehicle number plates from images and can be used in intelligent transportation systems, traffic monitoring, parking management, and automated vehicle identification applications.

---

## Features

* Real-time Number Plate Detection
* YOLOv8-based Object Detection
* High Detection Accuracy
* Easy Training and Inference Pipeline
* Performance Evaluation using Precision, Recall, and mAP
* Deployment-Ready Model

---

## Project Pipeline

```text
Dataset Collection
        │
        ▼
Dataset Download (KaggleHub)
        │
        ▼
Data Preparation (YAML Configuration)
        │
        ▼
Model Training (YOLOv8n, 90 Epochs)
        │
        ▼
Model Validation
        │
        ▼
Best Model Selection (best.pt)
        │
        ▼
Number Plate Detection
        │
        ▼
Performance Evaluation
        │
        ▼
Deployment Ready Model
```

---

## Dataset

**Dataset Source:** KaggleHub

The dataset contains vehicle images with annotated number plates in YOLO format, enabling efficient training of object detection models.

---

## Model Configuration

| Parameter  | Value              |
| ---------- | ------------------ |
| Model      | YOLOv8n            |
| Image Size | 640 × 640          |
| Epochs     | 90                 |
| Batch Size | 16                 |
| Patience   | 20                 |
| Framework  | Ultralytics YOLOv8 |
| Language   | Python             |

---

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/car-number-plate-detection-yolov8.git
cd car-number-plate-detection-yolov8
```

### Install Dependencies

```bash
pip install ultralytics kagglehub opencv-python matplotlib pyyaml
```

---

## Training

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")

model.train(
    data="data.yaml",
    epochs=90,
    imgsz=640,
    batch=16
)
```

---

## Model Evaluation

After training, the model was evaluated using standard object detection metrics.

### Performance Results

| Metric    | Score |
| --------- | ----- |
| Precision | 90.8% |
| Recall    | 85.1% |
| mAP@50    | 87.9% |
| mAP@50-95 | 52.6% |

---

## Sample Inference

```python
from ultralytics import YOLO

model = YOLO("best.pt")

results = model.predict(
    source="test_image.jpg",
    conf=0.25,
    save=True
)
```

---

## Applications

* Smart Traffic Monitoring
* Automated Toll Collection
* Parking Management Systems
* Vehicle Access Control
* Intelligent Transportation Systems
* Security and Surveillance

---

## Technologies Used

* Python
* YOLOv8
* Ultralytics
* OpenCV
* Matplotlib
* KaggleHub
* Deep Learning
* Computer Vision

---

## Results

The trained YOLOv8 model successfully detects vehicle number plates with high precision and reliable localization performance. The model demonstrates strong potential for real-world deployment in automated vehicle monitoring systems.

---

## Future Improvements

* Number Plate Character Recognition (OCR)
* Real-Time Video Processing
* Multi-Country License Plate Support
* Deployment using Flask or Streamlit
* Edge Device Optimization
* Integration with Traffic Management Systems

---

## Author

**Yasir**

Artificial Intelligence Enthusiast | Computer Vision Developer | Deep Learning Practitioner

---

## License

This project is intended for educational and research purposes.
