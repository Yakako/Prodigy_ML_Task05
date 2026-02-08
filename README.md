# Prodigy_ML_Task05
---

# 🍽️ Task-05: Food Recognition & Calorie Estimation
Comillas Negras
# 📌 Project Overview
This project focuses on developing a deep learning model that can recognize food items from images and estimate their calorie content.
The goal is to help users track dietary intake and make informed food choices using computer vision and machine learning techniques.
# 🎯 Objectives
- Classify food images into predefined food categories
- Use a trained image classification model to identify food items
- Map predicted food classes to estimated calorie values
- Support healthier and data-driven eating decisions

# 🧠 Approach
1. Data Loading
Use the Food-101 dataset
Load images using ImageDataGenerator or tf.data
2. Preprocessing
Resize images to a fixed size (224×224)
Normalize pixel values
Split dataset into training and validation sets
3. Model Development
Convolutional Neural Network (CNN)
Optional transfer learning (MobileNet, EfficientNet, ResNet)
Softmax classification for 101 food categories
4. Training & Evaluation
Categorical cross-entropy loss
Accuracy as evaluation metric
Validation monitoring to avoid overfitting
5. Calorie Estimation
Map predicted food label → average calorie value
Display estimated calorie content to users

---

# 📂 Dataset
Food-101 Dataset
101 food categories
101,000 images
~1,000 images per class
- 🔗 Dataset link: https://www.kaggle.com/dansbecker/food-101

---

# 👤 Author
- Task-05 — Food Recognition & Calorie Estimation
- Name: Pruonh Kimliya
- Email: kimliyapruonh@gmail.com
---


