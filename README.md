# 🚗 Predictive Detection of Rash and Underage Driving

[![View on nbviewer](https://img.shields.io/badge/Jupyter-View%20Full%20Notebook-orange?logo=jupyter)](https://nbviewer.org/github/AP23110010378/predictive-detection-rash-driving/blob/main/predictive_Detection_of_rash_and_underage_Driving.ipynb)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AP23110010378/predictive-detection-rash-driving/blob/main/predictive_Detection_of_rash_and_underage_Driving.ipynb)

> **📌 To view the notebook with all images and outputs, click the orange "View Full Notebook" badge above.**

---

## 📖 Overview

A deep learning project that detects **rash driving behavior** and **underage drivers** in real-time using computer vision and Grad-CAM visualizations.

### 🔍 Detects:
- 📱 Phone usage while driving
- 😴 Drowsiness / distracted driving
- 🧒 Underage driver identification
- ⚡ Rash/aggressive driving patterns

Each detection is assigned a **Risk Score (0–100)** shown directly on the frame.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| TensorFlow / Keras | Deep learning model |
| OpenCV | Video & image processing |
| Grad-CAM | Visual explainability (heatmaps) |
| Google Colab | Training environment |

---

## 📂 Project Structure

```
├── predictive_Detection_of_rash_and_underage_Driving.ipynb   # Main notebook (code)
├── dangerous_driving_behaviour.pdf                            # Reference document
├── Predictive_Detection_of_Rash_and_Underage_Driving.pptx    # Presentation
└── README.md
```

---

## 🚀 How to Run

1. Click **"Open in Colab"** badge above
2. Upload the driver dataset to `/content/drive/MyDrive/driver_dataset/`
3. Run all cells sequentially

---

## 📊 Sample Output

The model outputs a risk label (e.g., `phone | Risk:60`) with a Grad-CAM heatmap overlay on each frame.

---

## 👨‍💻 Author

**Siddarthareddy Janagama**
[siddarthareddy_janagama@srmap.edu.in](mailto:siddarthareddy_janagama@srmap.edu.in)
