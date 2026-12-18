# object-detection-model-comparison
Compared YOLOv8, SSD MobileNetV3, and Faster R-CNN for image and video object detection. Implemented using Python, PyTorch, and OpenCV. Evaluated inference time, FPS, and detection performance to compare one-stage and two-stage architectures.
# Object Detection Model Comparison (`object-detection-model-comparison`)

## Overview

- **What It Is**
  - A computer vision benchmarking project that compares three pretrained object detection models on images and videos using CPU.
  - Evaluates one-stage detectors (YOLOv8 Nano and SSD MobileNetV3 Large) against a two-stage detector (Faster R-CNN ResNet50 FPN).

- **What It Does**
  - Performs object detection on sample and user-uploaded images and videos.
  - Extracts bounding boxes, object labels, and confidence scores.
  - Implements confidence threshold filtering and Intersection over Union (IoU) calculation.
  - Measures inference time, FPS, and model performance.
  - Generates annotated videos, CSV reports, comparison tables, and performance graphs.

- **How It Is Made**
  - Developed using Python, Ultralytics YOLO, PyTorch, Torchvision, OpenCV, NumPy, Pandas, and Matplotlib.
  - Uses Google Colab for execution and interactive image/video processing.

## Dependencies

- `ultralytics`
- `torch` and `torchvision`
- `opencv-python-headless`
- `numpy`
- `pandas`
- `matplotlib`
- `pillow`
- `requests`

## Results Summary

| Model | Architecture | Inference Time | FPS | Objects Detected |
|---|---|---:|---:|---:|
| YOLOv8 Nano | One-stage | 231.70 ms | 4.32 | 6 |
| SSD MobileNetV3 | One-stage | 354.33 ms | 2.82 | 5 |
| Faster R-CNN | Two-stage | 8248.30 ms | 0.12 | 5 |

**Conclusion:** YOLOv8 Nano achieved the fastest inference speed, followed by SSD MobileNetV3, while Faster R-CNN required significantly more processing time on CPU.
