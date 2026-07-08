# 🚀 Deep Learning Tone Reservation (DL-TR) for PAPR Reduction in OFDM

## 📌 Overview

This repository presents my implementation of a **Deep Learning-based Tone Reservation (DL-TR)** technique for reducing the **Peak-to-Average Power Ratio (PAPR)** in **Orthogonal Frequency Division Multiplexing (OFDM)** systems.

The project was completed as part of my graduation project and is based on the research paper:

> **Improved Tone Reservation Method Based on Deep Learning for PAPR Reduction in OFDM Systems**

The objective of this work is to reproduce the proposed method, evaluate its performance, and compare it with the conventional Tellado Tone Reservation algorithm through simulation.

---

## ✨ Features

- 🤖 Deep Learning implementation of the DL-TR algorithm
- 📡 Conventional Tellado Tone Reservation implementation
- 📶 OFDM system simulation
- 📈 PAPR evaluation using CCDF
- 📊 BER performance evaluation
- 🧪 Multi-parameter experiments
- ⚙️ Support for multiple OFDM sizes

---

## 📂 Repository Structure

```text
DL-TR-PAPR-Reduction/
│
├── notebooks/
│   ├── DL_TR_512_organized.ipynb
│   └── DL_TR_multi_N.ipynb
├── README.md
```

---

## 📒 Notebooks

### 📘 DL_TR_MultiN.ipynb

Implements and evaluates the proposed DL-TR model for multiple OFDM sizes, allowing performance comparison under different system configurations.

### 📙 DL_TR_512_organized.ipynb

Provides a complete implementation of the proposed method for the **N = 512** configuration, including:

- OFDM simulation framework
- Dataset generation
- Statistical analysis
- Conventional Tellado Tone Reservation
- Deep Learning model implementation
- Multi-λ training
- Performance evaluation
- Parametric studies

---

## 💡 My Contribution

This repository contains my own implementation of the proposed method. My work includes:

- ✅ Implementing the complete OFDM simulation pipeline
- 🤖 Reproducing the DL-TR algorithm described in the paper
- 🧠 Building and training the neural network using PyTorch
- 📡 Implementing the conventional Tellado Tone Reservation baseline
- 📂 Generating training and testing datasets
- 📈 Evaluating performance using CCDF and BER
- 🔬 Performing experiments with different OFDM configurations and model parameters

---

## 🛠️ Technologies

- Python
- PyTorch
- NumPy
- Matplotlib
- Colab Notebook

---

## 📊 Results

The implemented DL-TR model achieves:

- 📉 Significant PAPR reduction compared with conventional Tone Reservation
- 📈 BER performance close to the original OFDM system
- 📋 Performance evaluation using:
  - CCDF
  - BER
  - Training Loss
  - Validation Loss

> **📌 Note:** All figures and results included in this repository were generated from my own implementation.

---

## 📚 Reference

This project is based on the following research paper:

**Improved Tone Reservation Method Based on Deep Learning for PAPR Reduction in OFDM Systems**

This repository contains **my own implementation** of the proposed methodology for educational and research purposes. It is **not** the original source code released by the paper's authors.

---

## 🚀 Future Improvements

Potential future work includes:

- 🧠 Testing additional deep learning architectures
- ⚙️ Hyperparameter optimization
- 📡 Evaluation on larger OFDM systems
- 💻 Real-time or hardware-oriented implementation

---

## 👩‍💻 Author

**Shorouk Hamdan**

