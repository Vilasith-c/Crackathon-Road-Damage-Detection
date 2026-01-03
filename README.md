# Crackathon: Automated Road Damage Detection

## Overview
This solution uses YOLOv8-Medium trained on the RDD2022 dataset to detect 5 types of road damage (Cracks, Potholes, etc.).

## Key Features
* **Model:** YOLOv8m
* **Resolution:** 1024x1024 (Optimized for small cracks)
* **Hardware:** Trained on NVIDIA RTX 4050
* **Performance:** 7,500+ Detections on test set

## How to Run
1. Install requirements: `pip install ultralytics`
2. Run inference: `python infer.py`
