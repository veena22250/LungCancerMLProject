# Lung Nodule Segmentation & Classification

![Python](https://img.shields.io/badge/Python-3.9-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-DeepLearning-orange)
![Flask](https://img.shields.io/badge/Flask-WebApp-black)
![Machine Learning](https://img.shields.io/badge/MachineLearning-CNN%20%2B%20SVM-green)

## 📌 Project Overview

This project focuses on **Lung Nodule Segmentation and Classification** using Deep Learning and Machine Learning techniques. The system is designed to analyze CT scan images of lungs and classify them into **cancerous** and **non-cancerous** categories.

The project combines:

* Image preprocessing using OpenCV
* Convolutional Neural Networks (CNN)
* Machine Learning classifiers such as:

  * Support Vector Machine (SVM)
  * Random Forest
  * Gaussian Naive Bayes
* Flask-based web application for frontend deployment

---

# 🧠 Features

* Upload CT scan images
* Image preprocessing and grayscale conversion
* CNN-based feature extraction
* Lung cancer classification
* Accuracy evaluation using multiple ML algorithms
* Web interface using Flask
* Model saving and prediction support

---

# 🛠️ Technologies Used

## Programming Language

* Python

## Libraries & Frameworks

* TensorFlow / Keras
* OpenCV
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Flask

---

# 📂 Project Structure

```bash
Lung-Nodule-Segmentation-Classification/
│
├── static/
│   └── uploads/
│
├── templates/
│   ├── index.html
│   ├── result.html
│   └── upload.html
│
├── Lung_cancer_Model.h5
├── main.py
├── train_model.py
├── requirements.txt
└── README.md
```

---

# ⚙️ Installation

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/lung-nodule-segmentation-classification.git
cd lung-nodule-segmentation-classification
```

## 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / Mac

```bash
source venv/bin/activate
```

---

# 📦 Install Dependencies

```bash
pip install -r requirements.txt
```

If `requirements.txt` is not available, install manually:

```bash
pip install tensorflow keras flask opencv-python numpy pandas matplotlib scikit-learn pillow
```

---

# 🧪 Dataset

The dataset should contain CT scan images divided into:

```bash
Dataset/
├── cancerous/
└── non-cancerous/
```

Supported image formats:

* PNG
* JPG
* JPEG
* GIF

---

# 🏗️ Model Architecture

The CNN architecture used in this project includes:

* Conv2D Layers
* MaxPooling Layers
* Flatten Layer
* Dense Layers
* ReLU Activation

The extracted features are then classified using:

* SVM
* Random Forest
* Gaussian Naive Bayes

---

# 🚀 Running the Project

## Train the Model

```bash
python train_model.py
```

## Run Flask Application

```bash
python main.py
```

Open browser:

```bash
http://127.0.0.1:5000/
```

---

# 📊 Workflow

1. Upload CT Scan Image
2. Preprocessing

   * Noise removal
   * Grayscale conversion
   * Image resizing
3. CNN Feature Extraction
4. Classification
5. Display Prediction Result

---

# 📈 Evaluation Metrics

The project evaluates performance using:

* Accuracy Score
* Confusion Matrix
* Prediction Results

---

# ✅ Test Cases

| Test Case                | Description                    | Result |
| ------------------------ | ------------------------------ | ------ |
| Upload CT Scan Image     | Check successful upload        | Pass   |
| Unsupported Image Format | Validation check               | Fail   |
| Preprocessing            | Image conversion & enhancement | Pass   |
| CNN Training             | Model training accuracy        | Pass   |
| Classification           | Prediction result display      | Pass   |

---

# 💻 Sample Code Snippet

```python
model = Sequential([
    layers.Conv2D(16, 3, padding='same', activation='relu'),
    layers.MaxPooling2D(),
    layers.Conv2D(32, 3, padding='same', activation='relu'),
    layers.MaxPooling2D(),
    layers.Conv2D(64, 3, padding='same', activation='relu'),
    layers.MaxPooling2D(),
    layers.Flatten(),
    layers.Dense(128, activation='relu'),
    layers.Dense(num_classes)
])
```

---

# 🖼️ Output

The system predicts whether the uploaded lung CT scan is:

* Cancerous
* Non-Cancerous

---

# 🔮 Future Enhancements

* Improve model accuracy using advanced CNN architectures
* Add segmentation visualization
* Deploy using cloud services
* Add user authentication
* Integrate real-time prediction system

---

# 👨‍💻 Author

**Veena / Project Team**

Developed as an academic project for Lung Cancer Detection using Deep Learning.

---

# 📜 License

This project is developed for educational and research purposes.

---

# ⭐ GitHub Tips

Before pushing to GitHub:

```bash
git init
git add .
git commit -m "Initial Commit"
git branch -M main
git remote add origin https://github.com/your-username/repository-name.git
git push -u origin main
```

---

# 🙌 Acknowledgements

* TensorFlow
* Keras
* OpenCV
* Scikit-learn
* Flask
* Medical Imaging Research Community
