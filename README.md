# 🩺 DermaScan AI  
### Hybrid Deep Learning System for Early Skin Cancer Detection

DermaScan AI is a hybrid deep learning-based system designed to detect **skin cancer (benign vs malignant)** using dermoscopic images.  
It integrates **CNN**, **CTRNN**, and **ResNet-18** into a unified architecture, improving accuracy, robustness, and generalization across diverse lesion types.

This project was developed as part of the **Mini Project (ISP67)** at **Ramaiah Institute of Technology**.

---

## 📌 Features  
- 🔍 Binary classification: Benign vs Malignant  
- 🧠 Hybrid Model: CNN + CTRNN + ResNet-18  
- 🖼️ Image preprocessing (resize, normalization, augmentation)  
- 📊 Evaluation metrics: Accuracy, Precision, Recall, F1-score  
- 🧪 Tested on HAM10000 dataset  
- 🌐 Flask-based web deployment (upload or camera input)  
- ⚡ Real-time prediction (<1 second per image)  
- 🔒 Secure image handling (AES-256)

---

## 🧬 System Architecture  
The hybrid pipeline includes:
1. **CNN Module** – Extracts spatial lesion features  
2. **CTRNN Module** – Captures sequential/temporal patterns  
3. **ResNet-18 Backbone** – Extracts deep residual features  
4. **Fusion Layer** – Merges outputs using weighted averaging or majority voting  
5. **Classifier** – Outputs final probability (Benign/Malignant)

---

## 📚 Dataset  
The project uses the **HAM10000 dermoscopic image dataset**.

Binary class grouping:
- **Malignant:** MEL, BCC, AKIEC  
- **Benign:** NV, BKL, DF, VASC  

Class imbalance handled using:
- 10× augmentation on malignant samples  
- Rotation, mirroring, brightness shift, skew transforms  

---

## ⚙️ Requirements  

### **Hardware**
- Intel i5 / Ryzen 5 or higher  
- 8GB RAM minimum  
- NVIDIA GPU (GTX 1050/1650 or higher)

### **Software**
- Python 3.8+  
- PyTorch / TensorFlow  
- NumPy, Pandas, Matplotlib  
- OpenCV  
- Flask  
- Jupyter Notebook / VS Code

---

## 🚀 Installation

### 1️⃣ Clone the repository  
```bash
git clone https://github.com/venuayyappa/dermascan_AI.git
cd dermascan_AI
