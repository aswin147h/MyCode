# 🧠 Brain Tumor Detection AI

An end-to-end AI-powered diagnostic tool designed to detect and classify brain tumors from MRI scans. This project leverages **Deep Learning** and **Advanced Image Preprocessing** to assist healthcare professionals in early diagnosis.

---

## 🚀 Key Features

- **Real-time Classification**: Instantly detects and categorizes MRI scans into four distinct classes.
- **Advanced Preprocessing**: Utilizes **CLAHE** (Contrast Limited Adaptive Histogram Equalization) to enhance image details, ensuring the model focuses on critical tumor regions.
- **Analytics Dashboard**: Comprehensive breakdown of scan classification results.
- **Scan History**: Track and manage previous diagnostic sessions.
- **Modern UI/UX**: Professional medical interface with seamless Dark and Light mode support.

---

## 🤖 Model Features

- **Lightweight & Fast**: Built on a MobileNetV2 backbone, ensuring high-speed analysis and compatibility with low-resource environments.
- **Enhanced MRI Contrast**: Automated inclusion of **CLAHE** (Contrast Limited Adaptive Histogram Equalization) to reveal subtle textures in brain tissue.
- **Optimized for Stability**: Uses **Dropout (0.5)** layers to prevent overfitting and ensure the model generalizes well to new, unseen patient data.
- **Precise 4-Way Classification**: Specialized training for detecting Glioma, Meningioma, Pituitary tumors, and Healthy scans simultaneously.
- **Global Average Pooling**: Reduces the number of parameters and prevents spatial bias during feature extraction.

---

## 📊 Performance Features

The model has been rigorously evaluated on a comprehensive dataset of medical MRI scans, achieving high reliability across all tumor categories:

- **High Precision Accuracy**: Optimized for a high classification rate, reaching up to **94.69% accuracy** in the latest deployment.
- **Superior Recall (No Tumor)**: Achieved a **1.00 Recall score** for healthy scans, ensuring that non-cancerous cases are correctly identified with zero false positives.
- **Balanced F1-Scores**: Maintains a balanced harmonic mean between precision and recall across complex classes like **Pituitary (0.98)** and **Meningioma**.
- **Confusion Matrix Analysis**: Visualizes the model's ability to distinguish between morphologically similar tumor types (e.g., Glioma vs. Meningioma).
- **Categorical Reliability**: Consistent performance metrics verified through multi-fold cross-validation during the training phase.

---

## 🏗️ Model Architecture

The system is built on a fine-tuned **MobileNetV2** backbone, optimized for medical imaging tasks:

1.  **Preprocessing**: Grayscale conversion followed by CLAHE contrast enhancement and resizing to $224 \times 224$ pixels.
2.  **Feature Extraction**: Leveraging pre-trained ImageNet weights from MobileNetV2.
3.  **Classification Head**:
    - Global Average Pooling
    - Dense Layer (256 units, ReLU)
    - Dropout (0.5) for regularization
    - Softmax Output (4 units)

### Classification Categories:
- 🟢 **No Tumor**: Healthy brain scans.
- 🔴 **Glioma**: Primary brain tumors originating from gluey cells.
- 🟡 **Meningioma**: Tumors arising from the membranes surrounding the brain.
- 🟣 **Pituitary**: Tumors located in the pituitary gland.


---

## 🛠️ Tech Stack

- **Machine Learning**: TensorFlow 2.x, Keras, OpenCV
- **Backend / Deployment**: Python, Flask (Replit)
- **Frontend**: HTML5, Vanilla CSS3, JavaScript
- **Data Engineering**: NumPy, Matplotlib, Scikit-learn

---

## 💻 Installation & Usage

### 1. Prerequisite
Ensure you have Python 3.10+ installed.

### 2. Setup Environment
```bash
pip install tensorflow opencv-python numpy matplotlib scikit-learn
```

### 3. Run Analysis
You can run the full training and evaluation pipeline using the provided Jupyter Notebook:
```bash
jupyter notebook Brain_Tumor_Detection_model.ipynb
```


## 📄 License
This project is for educational and research purposes only.

---
*Disclaimer: This tool is intended for research assistance and should not be used as a primary diagnostic tool without professional medical consultation.*
