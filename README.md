Dog vs. Cat Image Classifier

this is second project in my previous project my accuracy was very low for that i build this project that imporve my accurcy  from 75% to 98%
A deep learning project that classifies images of dogs and cats with high accuracy using Transfer Learning (MobileNetV2). This project includes scripts for data cleaning, training, evaluation, and prediction.

Project Overview
Goal: Distinguish between Dog and Cat images.

Model: MobileNetV2 (Pre-trained on ImageNet) + Custom Classification Head.

Input Size: 160x160 pixels (RGB).

Performance: Achieves ~95%+ accuracy on the test set.

🛠️ Tech Stack
Python 3.x

TensorFlow / Keras (Deep Learning)

NumPy (Data handling)

Matplotlib & Seaborn (Visualization)

Scikit-learn (Evaluation metrics)

Split-folders (Dataset organization)

Dataset Structure
The project expects the dataset to be organized in the following standard format:

Plaintext

dataset/
├── train/
│   ├── Cat/
│   └── Dog/
├── val/
│   ├── Cat/
│   └── Dog/
└── test/
    ├── Cat/
    └── Dog/
Installation
Clone the repository (if applicable) or navigate to your project folder.

Install dependencies:

Bash

pip install tensorflow numpy matplotlib seaborn scikit-learn split-folders
How to Run
1. Data Preparation
Before training, ensure your data is clean (no corrupt images) and split properly.

Clean Data: Run the cleaner script to remove corrupt/non-image files.

Split Data: Use splitfolders if you only have a single folder of images.

2. Train the Model
Run the training script to fine-tune MobileNetV2.

Python

# Key Hyperparameters
BATCH_SIZE = 32
IMG_SIZE = (160, 160)
EPOCHS = 5 (or more)
3. Evaluate Performance
Generate the Confusion Matrix and Classification Report (F1-Score, Precision, Recall).

Python

# Outputs:
# - Accuracy Graph
# - Loss Graph
# - Confusion Matrix Heatmap
# - F1-Score Table
4. Test on New Images
To predict a random image from your computer:

Python

# Load your model
model = tf.keras.models.load_model('my_dog_cat_model.h5')

# Predict
# (Use the prediction script provided in the project)
Results
Training Accuracy: ~98%

Validation Accuracy: ~96%

Test Accuracy: ~96%

(You can update these numbers with your actual final results)

Model Architecture
Base: MobileNetV2 (Frozen, weights='imagenet')

GlobalAveragePooling2D: Reduces spatial dimensions.

Dropout (0.2): Prevents overfitting.

Dense (Output): 1 Neuron with Sigmoid activation (0 = Cat, 1 = Dog).

