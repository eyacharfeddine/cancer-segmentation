Breast Cancer Ultrasound Image Segmentation with Hybrid Attention Network
This repository contains a deep learning project focused on segmenting breast cancer tumors from ultrasound images using a custom Hybrid Attention Network. The project leverages a dataset of breast ultrasound images with corresponding masks, sourced from a Kaggle dataset (Dataset_BUSI_with_GT), to develop an automated tool for identifying tumor regions (benign, malignant, and normal cases).
Key Features

Model Architecture: Built using TensorFlow and Keras, the model integrates DenseNet121 as a backbone with innovative attention mechanisms:

Transformer Self-Attention (TSA): Enhances focus on relevant image regions.
Global Spatial Attention (GSA): Improves spatial context understanding.
Spatial Feature Enhancement Block (SFEB): Refines feature extraction for better segmentation.


Data Preprocessing: Includes data loading, balancing (oversampling to handle class imbalance), and augmentation (rotation, flipping) to improve model robustness.
Training and Evaluation: Implements a hybrid loss function (BCE + IoU) and supports training on Google Colab with GPU acceleration. The model is trained on a balanced dataset of ~1311 images and evaluated using accuracy and Mean IoU metrics.
Visualization: Provides tools to visualize original images, ground truth masks, and predicted segmentations for each tumor type.

Results

Achieved a test accuracy of ~92.5% and an IoU of ~0.50 after initial training, with ongoing efforts to optimize performance.
