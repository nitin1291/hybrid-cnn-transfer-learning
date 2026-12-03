# Transfer Learning for Image Classification - Hybrid Model

## Overview

MSc dissertation project investigating hybrid CNN models for image classification through transfer learning. This research combines features from multiple pre-trained networks (MobileNetV2, ResNet50, VGG16) using an attention-based fusion mechanism to improve classification accuracy while maintaining computational efficiency.

## Key Features

- Hybrid CNN architecture with transformer-inspired attention mechanisms
- Multi-branch attention model and optimized fine-tuned dual-branch model
- Performance evaluation on the Stanford Dogs Dataset (fine-grained classification)
- Comprehensive evaluation metrics including accuracy, precision, recall, F1-score, and inference time

## Results

- Multi-branch hybrid model: 76.13% accuracy (+1.92% over best baseline)
- Fine-tuned hybrid model: 74.96% accuracy with improved inference time
- Successful feature fusion even with varying individual model performances

## Requirements

- Python 3.7+
- TensorFlow 2.x
- Keras API
- Google Colab (for GPU/TPU acceleration)


## Dataset

Stanford Dogs: 20,580 images across 120 breeds
(http://vision.stanford.edu/aditya86/ImageNetDogs/). The training notebook downloads it automatically.

## How to run

1. Open `Final_Draft_for_Hybrid_CNN_.ipynb` in Google Colab and switch to a GPU runtime.
2. Run all cells. This downloads the dataset, trains the baseline and hybrid models, and saves the trained models and results.
3. To test the trained model on new photos, open `Hybrid_CNN_Testing (1).ipynb`, upload the saved `.keras` model files and `class_mapping (1).json` to Colab, and run the cells. The dog photos in this repo can be used as test images.

## Author

Nitin Mundakkil, MSc Data Science & Computational Intelligence, Coventry University, 2025
