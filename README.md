# 🎯 Lab Assignment 3: YOLO Object Detection & Multi-Object Classification

## 📋 Project Overview

This repository contains a comprehensive implementation of **YOLOv8** for object detection, segmentation, and classification tasks as part of the Deep Learning lab assignment.

### 🎓 Academic Information

| Field | Details |
|-------|---------|
| **Institute** | MIT Academy of Engineering, Pune |
| **Department** | Computer Engineering |
| **Course** | Deep Learning |
| **Academic Year** | 2026-27 |
| **Semester** | VI |
| **Student Name** | Milind Lanje |
| **PRN** | 202402100010 |

---

## 🎯 Lab Objectives

### Learning Objectives
- Understand the architecture of YOLOv8 and its variants (Detect / Segment / Classify)
- Set up and configure a YOLOv8 pipeline on real-world data
- Perform object detection, instance segmentation, and image classification
- Evaluate model performance using standard metrics (mAP, Precision, Recall, F1)
- Optimize the model using techniques like fine-tuning, hyperparameter tuning, and export
- Explore real-world applications of multi-task YOLO models

### Expected Outcomes
- ✅ A trained / fine-tuned YOLOv8 model on a chosen dataset
- ✅ Evaluation report with visualizations
- ✅ Comparative analysis between YOLOv8 variants
- ✅ GitHub-published, reproducible notebook

---

## 📊 Dataset

**Source:** [YOLO Object Detection Dataset](https://www.kaggle.com/datasets/kdnishanth/yolo-object-detection) from Kaggle

The dataset contains labeled images for person detection with:
- Training images and labels
- Test images and labels
- YOLO format annotations (bounding boxes)

---

## 🛠️ Technologies Used

- **Python 3.x**
- **YOLOv8** (Ultralytics)
- **PyTorch**
- **OpenCV**
- **NumPy**
- **Matplotlib**
- **Kaggle API** (for dataset download)

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install ultralytics
pip install opencv-python
pip install matplotlib
pip install kaggle
```

### Setup Kaggle API

1. Create a Kaggle account and generate API credentials
2. Download `kaggle.json` from your Kaggle account settings
3. Set environment variables:

```python
import os
os.environ['KAGGLE_USERNAME'] = 'your_username'
os.environ['KAGGLE_KEY'] = 'your_api_key'
```

### Running the Notebook

1. Clone this repository:
```bash
git clone https://github.com/Milind1234-cpu/Lab-Assignment-3----Yolo-Model.git
cd Lab-Assignment-3----Yolo-Model
```

2. Open the Jupyter notebook:
```bash
jupyter notebook "yolo (1) (1).ipynb"
```

3. Run all cells sequentially

---

## 📁 Project Structure

```
Lab-Assignment-3----Yolo-Model/
│
├── yolo (1) (1).ipynb          # Main notebook with implementation
├── README.md                    # Project documentation
└── dataset/                     # Downloaded dataset (auto-created)
    └── Dataset/
        ├── train/
        │   └── Person/
        │       ├── images/
        │       └── labels/
        └── test/
            └── Person/
                ├── images/
                └── labels/
```

---

## 🔬 Implementation Details

### 1. Data Preparation
- Dataset downloaded directly from Kaggle using API
- Automatic extraction and organization
- YOLO format label parsing

### 2. Model Training
- YOLOv8 architecture implementation
- Custom training configuration
- Hyperparameter optimization

### 3. Evaluation
- Performance metrics calculation (mAP, Precision, Recall, F1)
- Visualization of detection results
- Comparative analysis

### 4. Inference
- Real-time object detection
- Batch processing capabilities
- Result visualization

---

## 📈 Results

*(Results will be added after model training and evaluation)*

- **mAP@0.5:** TBD
- **Precision:** TBD
- **Recall:** TBD
- **F1 Score:** TBD

---

## 🎨 Sample Outputs

*(Sample detection images will be added here)*

---

## 📚 References

- [YOLOv8 Documentation](https://docs.ultralytics.com/)
- [Ultralytics GitHub](https://github.com/ultralytics/ultralytics)
- [YOLO Object Detection Dataset](https://www.kaggle.com/datasets/kdnishanth/yolo-object-detection)

---

## 📝 License

This project is created for educational purposes as part of the Deep Learning course at MIT Academy of Engineering, Pune.

---

## 👤 Author

**Milind Lanje**
- PRN: 202402100010
- Institute: MIT Academy of Engineering, Pune
- Department: Computer Engineering

---

## 🤝 Contributing

This is an academic project. For suggestions or improvements, please open an issue.

---

## ⭐ Acknowledgments

- MIT Academy of Engineering, Pune
- Department of Computer Engineering
- Deep Learning Course Instructors
- Kaggle community for the dataset

---

**Note:** This project is part of Lab Assignment 3 for the Deep Learning course and demonstrates practical implementation of YOLOv8 for object detection tasks.
