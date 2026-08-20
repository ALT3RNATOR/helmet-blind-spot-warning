# Helmet Rear Blind-Spot Warning System 🏍

A real-time computer vision–based safety system that detects vehicles behind a two-wheeler rider using a monocular camera and provides audio warnings for left and right blind spots.


## 🚀 Features
- Real-time vehicle detection using YOLOv8
- Smartphone camera integration via DroidCam
- Monocular distance estimation
- Left / Right blind-spot identification
- Audio collision warning
- Runs in real time on a laptop

## 🛠 Tech Stack
- Python
- OpenCV
- YOLOv8 (Ultralytics)
- NumPy
- DroidCam

## 📷 Hardware Setup
- Smartphone (rear camera)
- USB connection (DroidCam)
- Laptop for processing

## 📐 Methodology
1. Live video acquisition from smartphone camera
2. Vehicle detection using YOLOv8
3. Distance estimation using bounding box scaling
4. Blind-spot region classification (left/right)
5. Audio alert generation

## ▶ How to Run
```bash
pip install -r requirements.txt
python BLIND_SPOT_WARNING.ipynb
