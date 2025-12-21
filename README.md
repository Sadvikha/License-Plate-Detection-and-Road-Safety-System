# License Plate Detection and Road Safety System

![License Plate Detection](banner.jpg)

## 🚗 Project Overview

The **License Plate Detection and Road Safety System** is a computer vision solution built to accurately detect and read vehicle license plates from images or video frames. By combining deep learning-based object detection with Optical Character Recognition (OCR), this project automates license plate reading with **96.6% recognition accuracy** and provides a foundation for road safety applications such as traffic monitoring, violation detection, and vehicle tracking. :contentReference[oaicite:1]{index=1}

---

## 🌟 Key Features

✔️ Detects vehicle license plates in real-time or stored media  
✔️ Reads and extracts text using OCR  
✔️ Noise reduction and image preprocessing for improved accuracy  
✔️ Designed for integration with traffic monitoring systems  
✔️ Justifies real-world **road safety enhancement** use cases

---

## 🧠 Project Motivation

Manual traffic monitoring and license plate processing is labor-intensive and slow. Automated Number Plate Recognition (ANPR) systems help in:

- **Law Enforcement** (tracking stolen or unregistered vehicles)
- **Automated Tolling & Parking**
- **Traffic Flow Analysis**
- **Violation Detection** (speeding, red-light crossing)

By using AI to automate this process, we enable smarter, faster, and more scalable road safety solutions. :contentReference[oaicite:2]{index=2}

---

## 🛠️ How It Works

The system follows a typical **ANPR pipeline**:

1. **Image Acquisition**  
   Load image/video frames of vehicles.

2. **Preprocessing**  
   Apply noise reduction and enhancements to improve detection performance.

3. **Plate Detection**  
   A deep learning-based model identifies the license plate region.

4. **OCR for Text Extraction**  
   The detected plate area is passed to an OCR engine to convert characters into text.

5. **Post-processing & Tracking**  
   Outputs are filtered and tracked across frames for continuity.

---

## 📁 Repository Contents
- ├── License_Plate_Detection.ipynb # Main detection workflow
- ├── assets/ # Optional images, diagrams
- ├── README.md # This file
- ├── requirements.txt # Python dependencies
- └── LICENSE # Project license


---

## 🚀 Getting Started

### 🧩 Prerequisites

Make sure you have:

- Python 3.8+
- Git
- A webcam or sample vehicle images

### 📦 Clone & Install

```bash
git clone https://github.com/Sadvikha/License-Plate-Detection-and-Road-Safety-System.git
cd License-Plate-Detection-and-Road-Safety-System
pip install -r requirements.txt


