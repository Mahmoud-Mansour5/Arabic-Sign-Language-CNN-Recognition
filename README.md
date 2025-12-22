# ArSL-Net: Arabic Sign Language Recognition using Deep CNN

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![Keras](https://img.shields.io/badge/Keras-Enabled-red.svg)

## 📖 Project Overview
[cite_start]This project, titled **"Arabic Sign Language Recognition Using Deep Convolutional Neural Networks,"** is an automated recognition system designed to classify the 28 static characters of the Arabic alphabet[cite: 1, 12]. [cite_start]The system bridges the communication gap for the deaf community by transforming visual hand gestures into digital text using a deep learning pipeline[cite: 14].

## 🏗️ Model Architecture (CNN)
[cite_start]The model follows a **Sequential 4-Block CNN** architecture[cite: 17]:
* [cite_start]**Feature Extraction:** Four convolutional layers with increasing filter depth from **32 to 256** to capture hierarchical hand morphologies[cite: 19, 69].
* [cite_start]**Optimization:** Utilizes **Batch Normalization** for training stability and **Max-Pooling** for spatial invariance[cite: 22, 36].
* [cite_start]**Regularization:** Two **Dropout (0.5 & 0.3)** layers are integrated to prevent overfitting and improve generalization[cite: 92, 105].
* [cite_start]**Classification:** A dense head with 512 and 256 neurons, ending in a 28-node **Softmax** output layer[cite: 82, 93, 107].
<img width="982" height="545" alt="image" src="https://github.com/user-attachments/assets/b6f5e242-4ae8-43bf-b169-3d8f1052bb5a" />


### Model Summary
* **Total Parameters:** 8,921,052
* **Trainable Parameters:** 8,918,556
* [cite_start]**Input Resolution:** 128x128x3 RGB[cite: 35].
<img width="694" height="846" alt="image" src="https://github.com/user-attachments/assets/8aea6996-0c05-41c9-9743-6770ae2b1fe5" />

## 📊 Dataset & Preprocessing
* [cite_start]**Challenge:** The original dataset was in **YOLO format**, which was incompatible with standard classification[cite: 28, 29].
* [cite_start]**Solution:** We developed a custom Python script to reorganize images into a hierarchical directory structure (Train/Valid/Test)[cite: 31].
* [cite_start]**Distribution:** 4,651 Training samples, 870 Validation samples, and 290 Testing samples[cite: 33].
<img width="197" height="397" alt="image" src="https://github.com/user-attachments/assets/782eeea4-c411-4836-9a61-764decb66607" />

## 📈 Training Results
The model was optimized using the **Adam Optimizer** (LR: 0.0005) and monitored via **Early Stopping** and **ReduceLROnPlateau**:
* **Training Accuracy:** Reached **96.27%**.
* **Loss Optimization:** Reduced from **4.0342** to **0.1608** over 75 epochs.
* **Convergence:** Training was successfully terminated early at **Epoch 75** to preserve the best weights.
* <img width="941" height="433" alt="image" src="https://github.com/user-attachments/assets/9fe79d5e-8245-484f-b3d9-806afb169127" />
<img width="770" height="654" alt="image" src="https://github.com/user-attachments/assets/4ad1d075-ff4c-4871-8281-517ba24fc1cd" />

<img width="703" height="826" alt="image" src="https://github.com/user-attachments/assets/03b2c384-5d8c-4711-961a-66d2b59df251" />
<img width="740" height="876" alt="image" src="https://github.com/user-attachments/assets/446a3733-c660-42e1-93b5-76782eb533a9" />

## 👥 Development Team
* [cite_start]**Mahmoud Mansour Ibrahim** (ID: 2305255) [cite: 4]
* [cite_start]**Mohamed Reda Mohamed** (ID: 2305315) [cite: 5]
* [cite_start]**Omar Abdelhady Mohamed** (ID: 2305480) [cite: 6]
* [cite_start]**Adham Mohamed Oraby** (ID: 2305278) [cite: 7]
* [cite_start]**Ahmed Zaki Shama** (ID: 2305276) [cite: 8]
* [cite_start]**Ahmed Hatem Sorour** (ID: 2305275) [cite: 9]

---
© 2025 ArSL-Net Project | Computer Vision Technical Report
