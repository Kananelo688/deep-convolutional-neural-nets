# deep-convolutional-neural-nets
In this repository, you will find implementation of famous CNN architecture from as far as LeNet implemented from scratch using PyTorch.
# Deep Convolutional Neural Networks

This repository contains implementations of well-known Convolutional Neural Network (CNN) architectures, ranging from early foundational models such as **LeNet** to more advanced deep learning architectures. All models are implemented from scratch using **PyTorch**, with a focus on clarity, reproducibility, and educational value.

---

## 📌 Overview

Convolutional Neural Networks (CNNs) are a cornerstone of modern computer vision. This repository aims to:

- Provide **from-scratch implementations** of canonical CNN architectures  
- Demonstrate **training pipelines** for image classification tasks  
- Offer **insight into architectural evolution** from shallow to deep networks  
- Serve as a **learning and experimentation platform**
---
## 🎯 Objectives

 - Understand low-level CNN implementation details
 - Compare performance across architectures
 - Explore design trade-offs (depth, parameters, computation)
 - Provide a foundation for research and experimentation 
---

## 🧠 Implemented Architectures

The repository will include (or is planned to include):

- LeNet-5  
- AlexNet  
- VGG (VGG-16 / VGG-19)  
- ResNet (e.g., ResNet-18, ResNet-34)  
- DenseNet *(optional / future work)*  

Each implementation focuses on:
- Clean modular design  
- Explicit forward pass definitions  
- Minimal abstraction for transparency  

---

## 🏗️ Repository Structure
deep-convolutional-neural-nets/
│
├── models/ # CNN architecture definitions
├── datasets/ # Dataset loading and preprocessing
├── training/ # Training and evaluation scripts
├── utils/ # Helper functions (metrics, logging, etc.)
├── experiments/ # Experiment configs and results
└── README.md

## ⚙️ Installation

 ### Step 1: Clone the repository:

```bash
git clone https://github.com/your-username/deep-convolutional-neural-nets.git
cd deep-convolutional-neural-nets
```
 ### Step 2: Create and Activate vitual environment

```bash
python -m venv venv
source venv/bin/activate  # Linux/macOS, not needed for windows
```

---

## 🔧 Future Work

 - Add training optimizations (mixed precision, distributed training)
 - Implement modern architectures (EfficientNet, Vision Transformers)
 - Integrate experiment tracking (e.g., TensorBoard, Weights & Biases)
 - Extend to tasks beyond classification (e.g., detection, segmentation)

---
## 🤝 Contributing

Contributions are welcome. You can:

 - Add new architectures
 - Improve training pipelines
 - Fix bugs or optimize performanc
