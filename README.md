# 🦷 Dental Disease Classification using Deep Learning

## 📌 Project Overview
This project is a Deep Learning-based medical image classification system designed to detect and classify different dental diseases from oral images using Convolutional Neural Networks (CNNs).

The model was trained using a customized version of ResNet18 with transfer learning techniques to improve classification accuracy and reduce training time.

The project classifies dental images into the following categories:

- Calculus
- Caries
- Gingivitis
- Mouth Ulcers
- Tooth Discoloration
- Hypodontia

The system helps in automating dental disease detection and can support dentists and healthcare systems in early diagnosis.

---

# 🎯 Project Objectives

- Build an AI model capable of classifying dental diseases from images.
- Apply Deep Learning techniques in the medical field.
- Use Transfer Learning to improve model performance.
- Evaluate the model using different performance metrics.
- Visualize model predictions and explainability using Grad-CAM.

---

# 🧠 Technologies & Libraries Used

## Programming Language
- Python

## Deep Learning Framework
- PyTorch

## Libraries
- NumPy
- Matplotlib
- Seaborn
- PIL
- Scikit-learn
- Torchvision
- Grad-CAM

---

# 📂 Dataset

The dataset contains categorized dental disease images.

## Classes

| Class | Description |
|---|---|
| Calculus | Hardened dental plaque |
| Caries | Tooth decay |
| Gingivitis | Gum inflammation |
| Mouth Ulcers | Oral ulcer lesions |
| Tooth Discoloration | Tooth color abnormalities |
| Hypodontia | Missing teeth condition |

---

# 📁 Dataset Structure

dataset/
│
├── train/
│   ├── Calculus/
│   ├── Caries/
│   ├── Gingivitis/
│   ├── Ulcers/
│   ├── Tooth Discoloration/
│   └── Hypodontia/
│
├── val/
│
└── test/
---

# ⚙️ Data Preprocessing

Several preprocessing and augmentation techniques were applied to improve model generalization.

## Training Transformations
- Random Resized Crop
- Horizontal Flip
- Random Rotation
- Image Normalization

## Validation & Testing Transformations
- Resize
- Center Crop
- Normalization

---

# 🏗️ Model Architecture

The project uses:

## ResNet18 (Transfer Learning)

A pretrained ResNet18 model from Torchvision was used.

### Modifications
- The final fully connected layer was replaced to match the number of dental disease classes.

self.model.fc = nn.Linear(self.model.fc.in_features, num_classes)
---

# 🚀 Training Configuration

| Parameter | Value |
|---|---|
| Image Size | 128x128 |
| Batch Size | 16 |
| Epochs | 50 |
| Optimizer | Adam |
| Loss Function | CrossEntropyLoss |
| Scheduler | ReduceLROnPlateau |

---

# 🛑 Early Stopping

Early stopping was implemented to avoid overfitting.

The training stops automatically if validation loss does not improve after several epochs.

---

# 📊 Model Evaluation

The model was evaluated using multiple metrics:

- Accuracy
- Classification Report
- Confusion Matrix
- Precision & Recall

---

# 📈 Training Visualization

The project visualizes:

- Training Loss Curve
- Validation Loss Curve
- Training Accuracy
- Validation Accuracy

These graphs help monitor model performance during training.

---

# 🔍 Confusion Matrix

A confusion matrix was generated to analyze:

- Correct classifications
- Misclassifications
- Class-wise performance

---

# 🖼️ Prediction Visualization

The project displays:
- Random test images
- True labels
- Predicted labels

This helps visually inspect model predictions.

---

# 🔥 Grad-CAM Visualization

Grad-CAM was used to improve model explainability.

It highlights important image regions that influenced the model prediction.

This makes the model more interpretable and trustworthy in medical applications.

---

# 💡 Key Features

✅ Deep Learning-based classification  
✅ Transfer Learning using ResNet18  
✅ Data Augmentation  
✅ Early Stopping  
✅ Learning Rate Scheduler  
✅ Confusion Matrix Visualization  
✅ Grad-CAM Explainability  
✅ Medical Image Classification  

---

# 📉 Challenges Faced- Dataset imbalance
- Similar visual appearance between diseases
- Limited medical image samples
- Overfitting during training

---

# ✅ Future Improvements

- Increase dataset size
- Use more advanced architectures like EfficientNet or Vision Transformers
- Deploy the model as a web application
- Add real-time prediction support
- Improve accuracy with hyperparameter tuning

---

# ▶️ How to Run the Project

## 1️⃣ Clone the Repository

git clone <repository-link>
## 2️⃣ Install Requirements

pip install -r requirements.txt
## 3️⃣ Run the Notebook

jupyter notebook
Open the notebook and run all cells.

---

# 📌 Project Workflow

Dataset → Preprocessing → Data Augmentation → Model Training →
Validation → Testing → Evaluation → Visualization → Grad-CAM
---

# 📚 Concepts Used

- Computer Vision
- Deep Learning
- CNN
- Transfer Learning
- Medical Image Classification
- Explainable AI (XAI)

---

# 🤝 Team Members

- Mohamed Hatem
- Your Team Members Names

---

# 🙏 Special Thanks

Special thanks to our teaching assistant and supervisors for their continuous support, guidance, and valuable feedback throughout the project.

Also, thanks to all team members for their effort and collaboration.

---

# 📄 License

This project is for educational and research purposes only.

---

# ⭐ Conclusion

This project demonstrates how Deep Learning and Computer Vision can be applied in healthcare to assist in dental disease classification and diagnosis.

Using Transfer Learning with ResNet18 achieved effective performance while Grad-CAM improved interpretability and explainability of predictions.
