# 🎯 Face Detection Task using YOLOv8

Welcome to the official repository for the Face Detection Capstone Project!  
This project demonstrates **accurate face detection** using YOLOv8 on a custom dataset of human face images. Here you’ll find detailed visualizations, training workflow, performance metrics, and step-by-step instructions for reproducibility.

---

## 🚀 Project Overview

- **Objective**: Detect faces in images using bounding boxes.
- **Model**: Ultralytics YOLOv8 (small, fast, state-of-the-art object detector)
- **Dataset**: [Kaggle - Human Faces Object Detection](https://www.kaggle.com/datasets/sbaghbidi/human-faces-object-detection)
- **Frameworks**: PyTorch, Ultralytics, Pandas, OpenCV

---

## 🎓 Workflow

1. **Dataset Preparation:**  
   - Images and annotations in `faces.csv` (bounding box coordinates per image).
2. **Annotation Conversion:**  
   - Custom script to convert CSV to YOLO format (`class x_center y_center width height`).
3. **Training and Validation:**  
   - YOLOv8 model trained for 50 epochs.
   - Dataset split: 80% train, 20% validation.
4. **Evaluation:**  
   - Detailed visualizations to monitor training.
   - Performance metrics and example predictions.

---

## 🌟 Key Results & Visualizations

### Training Metrics

![Training Curves](Visualizations/results.png)

- Above: Box loss, Classification loss, mAP versus epoch—shows the model learning over time.

---

### Labels Distribution

![Labels Distribution](Visualizations/labels.jpg)

---

### F1 Curve (Model Quality over Thresholds)

![F1 Curve](Visualizations/BoxF1_curve.png)

---

### Precision Curve

![Precision Curve](Visualizations/BoxP_curve.png)

---

### Confusion Matrix

![Confusion Matrix](Visualizations/confusion_matrix.png)

---

### 🎯 Sample Detection Output

Here is an example of a correctly predicted face bounding box in a validation image:

![Sample Prediction](results/output1.jpg)

---

## 📊 Final Model Performance

- **Precision:** 0.90
- **Recall:** 0.953
- **mAP@0.5:** 0.963
- **mAP@0.5:0.95:** 0.751

The model detects faces **robustly**, with high accuracy across validation images.

---

## 📁 Repository Structure



## **📁 Repository Structure**

Face Detection Task/  
│  
├── FaceDetection\_YOLOv8.ipynb \# Main Jupyter/Colab notebook  
├── face\_yolo.yaml             \# YOLOv8 config file  
├── requirements.txt           \# Python dependencies  
├── LICENSE                    \# MIT License  
├── README.md                  \# This file  
├── Visualizations/            \# Graphs and plots  
│ ├── results.png  
│ ├── labels.jpg  
│ ├── BoxF1\_curve.png  
│ ├── BoxP\_curve.png  
│ └── confusion\_matrix.png  
├── results/  
│ └── output1.jpg              \# Sample prediction  
└── sample\_data/  
    ├── faces.csv (optional sample)  
    └── images/ (optional sample)

## **🛠️ How to Reproduce**

1. **Install requirements:**  
   pip install \-r requirements.txt

2. **Run the notebook:**  
   * Prepare dataset and annotations.  
   * Train and evaluate YOLOv8 model.  
3. **View results:**  
   * All predictions and visualizations generated in notebooks and output folders.

## **📌 Notes**

* Large files (full dataset, weights) not stored in this repo due to size—download from Kaggle or Colab links as detailed in the notebook.  
* All code and instructions should work out-of-the-box via Colab/Jupyter.

## **🙏 Acknowledgements**

* Kaggle dataset authors  
* Ultralytics YOLO team  
* Open source community

## **📬 Contact**

For questions or collaboration, open an issue or reach out via GitHub.