# Plastic_Classfication_system# Smart Plastic Classification System 🔍♻️

An AI-powered system that automatically detects and classifies plastic waste using a YOLO-based deep learning model — built to make recycling faster, more accurate, and less dependent on manual sorting.

## Overview

Traditional plastic recycling relies on manual sorting, which is slow, labor-intensive, and error-prone. This project uses computer vision and deep learning to automatically identify plastic types from images, improving recycling efficiency and reducing contamination in recycling streams.

The system detects and classifies six common plastic categories:

- **PET** (Polyethylene Terephthalate)
- **HDPE** (High-Density Polyethylene)
- **PVC** (Polyvinyl Chloride)
- **LDPE** (Low-Density Polyethylene)
- **PP** (Polypropylene)
- **PS** (Polystyrene)

## Problem Statement

- Manual sorting is slow and prone to misclassification
- Mixing plastic types contaminates recycled material
- Large-scale recycling is difficult to scale without automation
- Poorly managed plastic waste worsens pollution and resource loss

## Objectives

- Automate identification and classification of plastic types
- Reduce human effort and error in segregation
- Improve recycling efficiency by minimizing contamination
- Enable real-time monitoring and data logging for waste management

## System Architecture

**1. Input Stage**
- Plastic waste is fed onto a conveyor belt
- Cameras/sensors capture images of each item

**2. Processing Stage**
- Preprocessing: resize, normalize, denoise images
- Feature extraction & classification via YOLOv8 (optionally combined with sensor data like NIR spectroscopy or density readings)

**3. Output / Sorting Stage**
- Robotic arm or actuator sorts plastics into the correct bin
- Classification results and performance metrics are logged

### Flow

```
Start
 → Feed plastic waste onto conveyor
 → Capture image with camera
 → Preprocess image (resize, normalize, filter noise)
 → Run image through YOLOv8 / CNN model
 → Classify plastic type (PET, HDPE, PVC, LDPE, PP, PS)
 → Activate sorting mechanism for the correct bin
 → Log classification result & performance metrics
 → Repeat for next item
End
```

## Model Details

| Feature | Specification |
|---|---|
| Model | YOLOv8 / Custom CNN |
| Input | 416×416 RGB image |
| Output | Plastic type (PET, HDPE, PVC, LDPE, PP, PS) |
| Framework | PyTorch / TensorFlow |
| Training data | ~2,000–5,000 labeled plastic images |
| Detection accuracy | ~90–95% (dataset-dependent) |
| Inference time | ~0.02–0.05 sec/image |

### Dataset

- **Source:** public datasets + manually collected plastic waste images
- **Classes:** PET, HDPE, PVC, LDPE, PP, PS
- **Conditions:** varied lighting, background, transparency, size
- **Annotations:** bounding boxes + class labels
- **Split:** 70% train / 15% validation / 15% test
- **Augmentation:** rotation, horizontal & vertical flips, brightness/contrast adjustment, scaling & cropping

## Tech Stack

- Python 3.x
- Ultralytics YOLOv8 (object detection)
- OpenCV (image preprocessing)
- NumPy, Pandas (data handling)
- Tkinter (optional GUI)
- Raspberry Pi / Arduino (optional, for actuator control)

## Getting Started

```bash
# Clone the repository
git clone https://github.com/aishwaryaS02/smart-plastic-classification-system.git
cd smart-plastic-classification-system

# Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### Example: run inference

```bash
python detect.py --source path/to/image_or_video --weights weights/best.pt
```

> Update the command above once your actual training/inference scripts are added to the repo.

## Results

- Achieves fast, reliable identification of plastic type in clean, well-lit conditions
- Strong overall accuracy (~90–95%) on the evaluated dataset
- Reduced-accuracy scenarios: low light, cluttered backgrounds, overlapping objects
- Real-time performance depends on GPU availability

## Limitations & Future Work

- Accuracy drops in low-light or cluttered scenes
- Slower inference on devices without a dedicated GPU
- Future scope: IoT integration for smart bins, sensor fusion (NIR/density) for transparent plastics, robotic arm integration for full automated sorting, and edge-device deployment


## References

1. J. Redmon and A. Farhadi, "YOLO: Real-Time Object Detection," *arXiv preprint arXiv:1506.02640*, 2016.
2. G. Jocher et al., "Ultralytics YOLO Models and Documentation," Ultralytics, 2023. https://ultralytics.com
3. OpenCV Developers, "OpenCV: Open Source Computer Vision Library," https://opencv.org
4. NumPy Developers, "NumPy: Scientific Computing with Python," https://numpy.org
5. cvzone Library, "Computer Vision Utilities for Python," https://github.com/cvzone/cvzone
6. Tkinter Documentation, "Python Tk GUI Toolkit," https://docs.python.org/3/library/tkinter.html
7. Kaggle, "Plastic Waste / Garbage Image Dataset," Kaggle Datasets, https://www.kaggle.com

## License

Add your preferred license here (e.g., MIT).
