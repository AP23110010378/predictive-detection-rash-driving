# 🚗 Predictive Detection of Rash and Underage Driving

A machine learning project that detects rash driving behavior and underage drivers using computer vision and deep learning techniques.

## 📌 Overview

This project uses real-time video/image analysis to:
- Detect rash driving behavior (speeding, phone usage, seatbelt violations, etc.)
- Identify potential underage drivers
- Assign a **Risk Score** based on detected behaviors

## 🛠️ Tech Stack

- **Python** — Core language
- **TensorFlow / Keras** — Deep learning model
- **OpenCV** — Video and image processing
- **Jupyter Notebook** — Development environment
- **Google Colab** — Training environment

## 📂 Project Structure

```
├── predictive_Detection_of_rash_and_underage_Driving.ipynb   # Main notebook
├── dangerous_driving_behaviour.pdf                            # Reference document
├── Predictive_Detection_of_Rash_and_Underage_Driving.pptx    # Presentation
└── README.md
```

## 🚀 How to Run

1. Open the notebook in Jupyter or Google Colab
2. Upload the driver dataset to `/content/drive/MyDrive/driver_dataset/`
3. Run all cells sequentially

## 📊 Sample Output

The model outputs a risk label (e.g., `phone | Risk:60`) for each detected behavior with a corresponding risk score from 0–100.

## 👨‍💻 Author

**Siddarthareddy Janagama**  
[siddarthareddy_janagama@srmap.edu.in](mailto:siddarthareddy_janagama@srmap.edu.in)
