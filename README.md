# Transfer-Learning
# 🚀 Image Classification: Transfer Learning with TensorFlow Hub

Building a state-of-the-art image classifier from scratch requires massive computing power and millions of images. This repository demonstrates how to use **Transfer Learning** to "borrow" the intelligence of a pre-trained model and fine-tune it for a custom dataset, achieving high accuracy in minutes.

---

## 🛠️ The Tech Stack
* **Framework:** TensorFlow & Keras
* **Pre-trained Models:** TensorFlow Hub (MobileNetV2)
* **Image Processing:** OpenCV (cv2), PIL
* **Data Manipulation:** NumPy, Matplotlib
* **Dataset:** Google's Flower Photos (5 classes: Daisy, Dandelion, Roses, Sunflowers, Tulips)

---

## 🧠 What is Transfer Learning?
Transfer Learning is a research problem in machine learning that focuses on storing knowledge gained while solving one problem and applying it to a different but related problem.

In this project:
1.  **The Base:** I used a "headless" version of **MobileNetV2**, which has already learned to detect edges, textures, and complex shapes from the massive ImageNet dataset.
2.  **The Head:** I attached a new classification head (a simple Dense layer) specifically for the 5 types of flowers.
3.  **The Result:** The model retains the "feature extraction" power of the original but learns to map those features to our specific categories.



---

## 🏗️ Project Workflow

### 1. Data Preprocessing
* **Resizing:** Modern pre-trained models require specific input shapes. I used `tf.image.resize` to transform images into the standard **224x224** format.
* **Normalization:** Scaled pixel values to a range of $[0, 1]$ to match the expectations of the pre-trained weights.

### 2. Building the Pipeline
* **Feature Extractor:** Loaded the pre-trained MobileNetV2 weights from `tensorflow_hub`.
* **Freezing:** Kept the original weights "frozen" to preserve the learned features while only training the final output layer.
* **Architecture:** * Input Layer ($224 \times 224 \times 3$)
    * Pre-trained MobileNetV2 Layer (Frozen)
    * Dense Output Layer (5 neurons with Softmax)

### 3. Training & Performance
* **Efficiency:** Because the model only had to learn the final mapping, training was incredibly fast compared to a scratch-built CNN.
* **Accuracy:** Achieved high validation accuracy (~86%+) after only a few epochs.

---

## 📈 Why use Transfer Learning?
* **Low Data Requirement:** Works even if you only have a few hundred images per class.
* **Saves Time:** Training takes minutes instead of days.
* **Industry Standard:** This is the primary way real-world AI applications (like medical imaging or autonomous vehicles) are developed today.

---

## 🚀 How to Run

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git](https://github.com/Manaswi9123/Python-DataScience-Fundamentals.git)

2. **Install Dependencies:**
        pip install tensorflow tensorflow-hub opencv-python matplotlib

3. **Execute:**
        Open TransferLearning.ipynb in Jupyter or VS Code to see how the model utilizes pre-trained weights to classify               flowers.
