
# 💳 Credit Card Fraud Detection using Autoencoders & VAEs

## 📌 Overview

This project focuses on **unsupervised fraud detection** using deep learning-based representation learning techniques. It leverages **Autoencoders (AE)** and **Variational Autoencoders (VAE)** to detect anomalies in credit card transactions without using fraud labels during training.

The system is trained on a large-scale dataset of **284,807 transactions**, where fraud cases are extremely rare, making it a classic **anomaly detection problem**.



## 🚀 Key Features

* 🧠 Implemented Autoencoder from scratch in Python
* 🔬 Extended to Variational Autoencoder (VAE) using reparameterization trick
* 📉 Learned compact latent representations (2D visualization on MNIST)
* 🚨 Unsupervised anomaly detection for fraud identification
* 📊 Achieved ~0.97 AUC on Credit Card Fraud dataset
* 🧪 Generated synthetic samples using VAE latent space


## 🛠️ Tech Stack

* Python 
* PyTorch / TensorFlow (whichever you used)
* NumPy & Pandas
* Scikit-learn
* Matplotlib / Seaborn



## 🧠 Model Architecture

### Autoencoder

* Encoder compresses input into a low-dimensional latent space
* Decoder reconstructs original input
* Trained using reconstruction loss (MSE / BCE)

### Variational Autoencoder

* Learns probabilistic latent space
* Uses **mean + variance vectors** instead of fixed encoding
* Loss = Reconstruction Loss + KL Divergence
* Enables smooth interpolation and synthetic data generation



## ⚙️ Workflow

1. Preprocess credit card transaction data
2. Train Autoencoder on only normal transactions
3. Compute reconstruction error for anomaly detection
4. Set threshold for fraud classification
5. Extend model to VAE for probabilistic learning & data synthesis


## 📊 Results

* AUC Score: **~0.97**
* Strong separation between normal and fraudulent transactions
* Effective unsupervised anomaly detection without labeled fraud data



## 📌 Highlights

* No fraud labels used during training (fully unsupervised learning)
* Learned meaningful latent representations of high-dimensional data
* Demonstrated superiority over PCA for non-linear feature extraction


## 📈 Future Improvements

* Experiment with Transformer-based anomaly detection
* Use hybrid models (AE + Isolation Forest)
* Deploy as real-time fraud detection API



