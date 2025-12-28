# 🧠 Brain Cancer Multi-Class Classification using CNN

This project implements a Convolutional Neural Network (CNN) to perform multi-class classification of brain cancer MRI images.
The model is trained to classify brain MRI scans into multiple categories such as:

- Brain Glioma
- Brain Meningioma
- Brain Tumor (Pituitary / Other)

The project is implemented using TensorFlow / Keras and designed to run on Google Colab, with datasets stored on Google Drive.

---

## 📌 Project Objectives

- Load and preprocess brain MRI image datasets
- Split data into training and testing sets
- Build and train a CNN model
- Evaluate model performance using accuracy and confusion matrix
- Save the trained model for later inference
- Test the model on unseen MRI images

---

## 🛠 Technologies Used

- Python 3
- TensorFlow / Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- split-folders
- Google Colab & Google Drive

---

## 📂 Project Folder Structure
This structure is important for anyone who wants to download and use the project.

```text
BrainCancerMulti_Classification_CNN/
│
├── BrainCancerMulti_Classification_CNN.ipynb
│
├── dataset/
│   ├── test/
│   │   ├── brain_glioma/
│   │   ├── brain_menin/
│   │   └── brain_tumor/
│   │
│   └── new/
│       ├── train/
│       │   ├── brain_glioma/
│       │   ├── brain_menin/
│       │   └── brain_tumor/
│       │
│       └── val/
│           ├── brain_glioma/
│           ├── brain_menin/
│           └── brain_tumor/
│
├── models/
│   └── model3.h5
│
└── README.md
```
---

## 📥 Dataset Requirements

- Images must be organized by class name
- Supported formats: .jpg, .png
- All images are resized to 128 x 128 pixels

Example:

dataset/test/brain_glioma/brain_glioma_0001.jpg
dataset/test/brain_menin/brain_menin_0002.jpg

---

## ⚙️ How the Project Works (Step-by-Step)

### 1️⃣ Mount Google Drive

The notebook mounts Google Drive to access datasets and save trained models.

---

### 2️⃣ Install Required Libraries

pip install split-folders

---

### 3️⃣ Split Dataset Automatically

The dataset is split into:
- 80% Training
- 20% Validation

---

### 4️⃣ Image Preprocessing

- Read images using OpenCV
- Resize to 128x128
- Normalize pixel values
- Convert labels to categorical format

---

### 5️⃣ CNN Model Architecture

The model includes:
- Convolutional Layers (Conv2D)
- Batch Normalization
- Max Pooling
- Dropout
- Fully Connected (Dense) layers
- Softmax output layer

---

### 6️⃣ Model Training

- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Metrics: Accuracy

---

### 7️⃣ Model Evaluation

- Accuracy plots (Training vs Validation)
- Confusion Matrix
- Zero-One Loss

---

### 8️⃣ Save Trained Model

model.save('model3.h5')

---

### 9️⃣ Test on New Images

Single MRI images can be loaded and classified using the trained model.

---

## 📊 Output Examples

- Accuracy vs Epoch graph
- Confusion Matrix
- Predicted cancer class for test images

---

## 🚀 How to Run the Project

### Option 1: Google Colab (Recommended)

1. Upload the notebook to Google Colab
2. Upload your dataset to Google Drive
3. Update dataset paths if needed
4. Run cells from top to bottom

---

### Option 2: Local Machine

1. Clone or download the repository
2. Install dependencies
3. Adjust file paths (remove Google Drive paths)
4. Run the notebook

---
## 📜 License

This project is for educational and research purposes only.

---

## Tools
- TensorFlow & Keras
- Scikit-learn
- Google Colab
- Medical imaging datasets used for research
