#  Handwritten Digit Regression & Image Denoising

##  Project Overview

This project explores two machine learning approaches using the MNIST handwritten digits dataset.

The first part focuses on handwritten digit prediction using Linear Regression. The second part investigates image denoising by adding Gaussian noise to the images and reconstructing them using neural networks implemented with PyTorch and Keras.

The objective is to compare different reconstruction methods and evaluate their ability to recover clean images from noisy inputs.

---

##  Objectives

- Predict handwritten digits using Linear Regression.
- Generate noisy images by applying Gaussian noise.
- Train neural networks to reconstruct clean images.
- Compare two different image reconstruction approaches.
- Evaluate reconstruction quality visually and quantitatively.

---

##  Technologies

- Python
- PyTorch
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

---

##  Dataset

The project uses the **MNIST** dataset containing:

- 70,000 grayscale handwritten digit images
- Image size: **28 × 28 pixels**
- Digits from **0 to 9**

---

##  Workflow

1. Load the MNIST dataset.
2. Train a Linear Regression model for digit prediction.
3. Add Gaussian noise to the images.
4. Build neural network models for image reconstruction.
5. Compare reconstruction performance using two different methods.
6. Visualize original, noisy, and reconstructed images.

---

##  Results

The project demonstrates how neural networks can effectively remove Gaussian noise from handwritten images and recover their original structure.

It also highlights the differences in reconstruction performance between two deep learning approaches.

---

##  Repository Structure

```
├── data/
├── notebooks/
├── models/
├── figures/
├── src/
├── requirements.txt
└── README.md
```

---

##  Future Improvements

- Test convolutional autoencoders.
- Evaluate reconstruction quality using PSNR and SSIM.
- Compare different noise levels.
- Extend the approach to color image datasets.

---

##  Author

**Bourama Nimaga**

Master's Student in Data Science  
Aix-Marseille University
