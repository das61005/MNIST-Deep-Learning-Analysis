# MNIST Handwritten Digit Classification with Deep Learning

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.8+-orange.svg)](https://www.tensorflow.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A comprehensive deep learning project for MNIST handwritten digit classification using Convolutional Neural Networks (CNN), with model interpretability analysis using Grad-CAM and unsupervised learning with Autoencoders.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technologies](#technologies)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Key Findings](#key-findings)
- [License](#license)

## 🎯 Overview

This project implements and compares multiple deep learning approaches for MNIST handwritten digit classification:

1. **CNN Model**: Convolutional Neural Network for digit classification
2. **Linear Model**: Fully connected deep learning model for comparison
3. **Grad-CAM Visualization**: Model interpretability analysis to understand where the model focuses
4. **Unsupervised Learning**: Autoencoder implementation for feature extraction and image reconstruction

## ✨ Features

### 1. Supervised Learning
- **CNN Model**: Multi-layer convolutional neural network with batch normalization and dropout
- **Linear Model**: Fully connected deep learning model for comparison
- **Model Comparison**: Comprehensive evaluation including accuracy, loss, confusion matrix, and classification metrics

### 2. Model Interpretability
- **Grad-CAM Visualization**: Heatmap visualization showing where the model focuses when making predictions
- **Layer Comparison**: Analysis using different convolution layers (first vs last layer)
- **Quality Verification**: Quantitative analysis of attention regions

### 3. Unsupervised Learning
- **Autoencoder**: Image compression and reconstruction
- **Latent Space Visualization**: t-SNE visualization of learned representations
- **Image Interpolation**: Smooth transitions between images in latent space
- **Denoising**: Noise removal application

## 🛠 Technologies

- **Python 3.8+**
- **TensorFlow 2.8+** / **Keras**: Deep learning framework
- **NumPy**: Numerical computations
- **Matplotlib / Seaborn**: Data visualization
- **scikit-learn**: Machine learning utilities (t-SNE, metrics)
- **OpenCV**: Image processing for Grad-CAM

## 📁 Project Structure

```
mnist/
├── mnist.ipynb          # Main notebook with all implementations
├── README.md            # Project documentation
├── mnist.pdf            # Project report (if available)
└── mnist.docx           # Project document (if available)
```

## 🚀 Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Setup

1. Clone the repository:
```bash
git clone https://github.com/yourusername/mnist-handwritten-digit-classification.git
cd mnist-handwritten-digit-classification
```

2. Install required packages:
```bash
pip install tensorflow numpy matplotlib seaborn scikit-learn opencv-python
```

Or use the requirements file (if available):
```bash
pip install -r requirements.txt
```

## 📖 Usage

1. Open the Jupyter notebook:
```bash
jupyter notebook mnist.ipynb
```

2. Run all cells sequentially, or run specific sections:
   - **Section 1-7**: Data loading, preprocessing, and model training
   - **Section 8**: Model comparison and evaluation
   - **Section 9**: Grad-CAM visualization
   - **Section 10**: Improved Grad-CAM using first convolution layer
   - **Section 11**: Unsupervised learning with Autoencoder

## 📊 Results

### Model Performance

- **CNN Model**: Achieves high accuracy on MNIST test set
- **Linear Model**: Baseline comparison showing the importance of convolutional layers
- **Autoencoder**: Successfully reconstructs images with low reconstruction error

### Key Metrics

- Classification accuracy comparison between CNN and linear models
- Reconstruction error (MSE) for Autoencoder
- Attention quality scores for Grad-CAM visualizations

## 🔍 Key Findings

1. **CNN vs Linear Model**: CNN significantly outperforms linear models due to spatial feature extraction
2. **Grad-CAM Analysis**: The model focuses on characteristic parts of digits (edges, curves, intersections)
3. **Layer Selection**: First convolution layer provides better spatial resolution for attention visualization
4. **Unsupervised Learning**: Autoencoder successfully learns compressed representations without labels

## 📝 Notes

- All markdown and comments in the notebook are in Japanese
- Image descriptions and plot labels are in English
- The project includes comprehensive visualizations and analysis

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👤 Author

Created as part of a data science course project.

## 🙏 Acknowledgments

- MNIST dataset creators
- TensorFlow/Keras development team
- Open source community

---

**Note**: This project is for educational purposes. The notebook contains detailed explanations and analysis in Japanese, with English labels for visualizations.

