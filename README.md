# 🌸 Denoising and Classification Pipeline

## 📌 Introduction
This project presents a machine learning pipeline designed to **denoise and classify a dataset of flower images**. The pipeline emphasizes **memory efficiency, modularity, and data integrity**, ensuring robustness and scalability.

---

## 🧹 Denoising Method
The first stage of the pipeline removes noise from input images using a **custom-built Denoising UNet Autoencoder**.

- **Model Choice**: The UNet architecture was selected for its effectiveness in image restoration, leveraging skip connections to retain high-resolution features.  
- **Performance**: Achieved strong denoising accuracy, successfully distinguishing between noise and image features.  

### ⚡ Memory Efficiency
To handle the dataset size without exhausting memory:  
1. Images were processed in batches using **`torch.utils.data.DataLoader`**.  
2. A **`TensorDataset`** wrapped noisy image tensors for compatibility.  
3. Each batch was denoised via the UNet model.  
4. Inference was run inside a **`torch.no_grad()`** block to reduce memory usage.  

---

## 🏷️ Classification Approach
After denoising, clean images were classified using a **Convolutional Neural Network (CNN)**.  

- **Architecture Enhancements**: Incorporated **batch normalization** and **weight decay** for improved stability and generalization.  
- **Hyperparameter Tuning**: Learning rate, batch size, and other parameters were extensively optimized.  
- **Output Format**: Final results were saved as a **CSV file** with columns: `Image, Predicted_Class`. A mapping step converted numeric predictions into user-defined labels.  

---

## 🔑 Key Design Decisions

### 1️⃣ Training Classifier on Denoised Data
Training on denoised images allowed the classifier to focus on true flower features (shape, color, texture) instead of noise.  
➡️ Result: **Higher accuracy and better generalization.**

### 2️⃣ Data Augmentation
- Leveraged transformations (flipping, rotation, color shifts) based on research from **IEEE Xplore**.  
- Dataset size was **tripled**, significantly boosting robustness.  
- Performed efficiently using a **local GPU**.  

### 3️⃣ Ensuring Data Integrity with Numerical Sorting
- Problem: `glob.glob` sorts file paths as strings (`Image_Test_10.png` before `Image_Test_2.png`).  
- Solution: **Numerical sorting** was applied before tensor conversion, ensuring correct image-label alignment.  

### 4️⃣ Modular Pipeline
Denoising and classification were treated as **independent phases**.  
- Each model was specialized for its task.  
- Allowed improvements in one stage without affecting the other.  
- Increased **flexibility and maintainability**.  

---

## ✅ Conclusion
This pipeline successfully integrates a **Denoising UNet Autoencoder** with a **CNN classifier** to restore noisy images and accurately classify flower types.  

Key strengths include:  
- Training on denoised data  
- Effective augmentation strategy  
- Guaranteed data integrity  
- Modular architecture  

🚀 The result is a **memory-efficient, flexible, and scalable solution** for noisy image classification.  

---
