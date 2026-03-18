# 🚀 Gen AI – Autoencoder & Variational Autoencoder (VAE)

This repository contains a collection of Generative AI projects focused on Autoencoders and Variational Autoencoders (VAE) applied to image reconstruction and generation tasks.

Team members:

- Mohamed Limam LIMAM [Github](https://github.com/MohamedLimamLIMAM)
- Thibault GARCIA-MEGEVAND [Github](https://github.com/ThibaultGarciaM)


# 📌 Projects Overview

## 🧥 Autoencoder on Fashion MNIST
  Reconstruction and basic generation of clothing images.

## 🔁 Variational Autoencoder (VAE) on Fashion MNIST
  Learning a structured latent space for controlled generation.

## 🧑‍🎨 VAE on CelebA Dataset
  Generating and manipulating human face images.

## 🧠 Key Components
### 1. Dataset Preparation & Exploration

- Data loading and preprocessing

- Normalization and visualization

- Understanding dataset characteristics

### 2. Model Architecture
#### 2.1 Encoder

- Feature extraction from input images

- Compression into latent representation

#### 2.2 Sampling (Reparameterization Trick)

- Sampling from latent distribution

- Ensuring differentiability for backpropagation

#### 2.3 Decoder

- Reconstruction of images from latent space

- Upsampling and generation pipeline

### 3. VAE Loss Function

- Reconstruction loss (e.g., MSE / BCE)

- KL Divergence regularization

- Trade-off between reconstruction quality and latent space structure

### 4. Training Loop

- Forward pass (encode → sample → decode)

- Loss computation

- Backpropagation and optimization

### 5. Image Generation

- Sampling random latent vectors

- Generating new synthetic images

### 6. Latent Space Manipulation
#### 6.1 Extracting an Attribute Vector

- Identifying semantic directions in latent space

#### 6.2 Using the Attribute Vector

- Attribute Editing
Modify features (e.g., smile, glasses) by adding vectors

- Latent Interpolation
Smooth transitions between two images

## ✨ Highlights

- Clean implementation of Autoencoder and VAE

- Experiments on both simple and complex datasets

- Latent space interpretability and manipulation

- Practical insights into generative modeling
