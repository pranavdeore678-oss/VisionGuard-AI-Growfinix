# VisionGuard AI

PPE (Personal Protective Equipment) detection web app using a trained **YOLOv11** model (~0.966 mAP50) and a **Gradio** interface with RGB color correction, confidence threshold controls, and image upload.

## Weights Location (Google Drive)
- Drive path: `MyDrive/VisionGuard_AI/best.pt`
- Colab path: `/content/drive/MyDrive/VisionGuard_AI/best.pt`

## Load Weights in Colab
```python
from google.colab import drive
from ultralytics import YOLO

drive.mount('/content/drive')
model = YOLO('/content/drive/MyDrive/VisionGuard_AI/best.pt')
```
