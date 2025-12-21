# 🚦 License Plate Detection and Road Safety System

![License Plate Detection](banner.jpg)

A computer vision project that detects and reads vehicle license plates from images using deep learning and Optical Character Recognition (OCR). This repository contains a Jupyter Notebook implementation that demonstrates the core detection and recognition workflow. It is designed as a foundation for real-world **road safety and traffic monitoring applications**.

---

## 🧠 Project Overview

Automatic Number Plate Recognition (ANPR) systems help vehicles and traffic management authorities capture, recognize, and log license plates with minimal manual effort. This project:

- Detects the presence of license plates in vehicle images.
- Reads the alphanumeric characters using OCR.
- Includes preprocessing to reduce noise and improve detection quality.
  
➡️ Achieved **96.6% accuracy in license plate recognition** using OCR and deep learning. :contentReference[oaicite:0]{index=0}

---

## 📌 Why It’s Relevant to Road Safety

ANPR systems have many real-world road safety uses, such as:

- **Traffic enforcement**: catching speeding or red-light violations.
- **Law enforcement**: identifying stolen or unregistered vehicles.
- **Monitoring and logging traffic flow**.
- **Automated tolling or parking management**.

Automating license plate capture and recognition helps reduce human error, speeds up enforcement, and contributes to smarter transportation systems. :contentReference[oaicite:1]{index=1}

---

## 🧩 What’s Inside This Repo
- ├── License_Plate_Detection.ipynb # Main workflow notebook
- ├── banner.jpg # Project banner image
- ├── image1.jpg # Example result #1
- ├── image2.jpg # Example result #2
- ├── image3.jpg # Example result #3
- ├── image4.jpg # Example result #4
- ├── README.md # This file
- └── LICENSE # Open-source license


---

## 📖 Description of the Notebook

### `License_Plate_Detection.ipynb`

This Jupyter Notebook contains the complete number plate detection and recognition workflow:

1. **Import Libraries**  
   Loads necessary Python libraries for image processing, detection, and OCR.

2. **Load Input Images**  
   Loads sample vehicle images stored in the repository.

3. **Preprocessing**  
   Applies techniques like grayscale conversion and noise reduction to improve detection quality.

4. **License Plate Detection**  
   Uses a trained model to detect license plates in images.

5. **OCR (Optical Character Recognition)**  
   Extracts text from detected plates.

6. **Visualization of Results**  
   Draws bounding boxes and recognized plate text on images.

This notebook is fully runnable and documented so you can follow each step interactively.

---

## 🚀 Getting Started

### 🧾 Prerequisites

To run the notebook on your local machine, make sure you have:

- Python 3.7 or later
- Jupyter Notebook
- A compatible environment for computer vision libraries (e.g., OpenCV, PyTesseract or similar OCR)

---

🛠 Future Enhancements

This project provides a solid base that you can expand in multiple directions:

🔹 Add Real-Time Video Support

Use webcam or traffic camera feed to detect and recognize plates continuously.

🔹 Use Deep Learning Models

Replace basic methods with YOLOv8, SSD, or other modern object detectors for higher accuracy. 
GitHub

🔹 Integrate Tracking

Track vehicle movements over time for advanced road safety analytics.

🔹 Build a Web Dashboard

Deploy results to a dashboard to visualize traffic violations and logged license plates.


📚 Background - What Is ANPR?

Automatic Number Plate Recognition (ANPR) is a technology that uses computer vision and OCR to automatically read vehicle registration plates from images or video. It is widely used for law enforcement, toll systems, and traffic monitoring.


📫 Contact

Created by Sadvikha - feel free to reach out for questions, collaborations, or improvements!

GitHub: https://github.com/Sadvikha
