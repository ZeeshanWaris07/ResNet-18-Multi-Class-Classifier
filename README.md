# ResNet-18 Multi-Class Image Classifier

A deep learning image classification project built with **PyTorch** using the **ResNet-18** architecture. The model is trained on the **Tiny ImageNet** dataset to classify images into **200 different categories**. This project demonstrates the complete deep learning workflow, including data preprocessing, model training, validation, testing, and inference.

---

## Features

- ResNet-18 implementation using PyTorch
- Multi-class image classification
- Trained on Tiny ImageNet (200 classes)
- Data augmentation and preprocessing
- Training and validation pipeline
- Model evaluation with accuracy metrics
- Inference on custom images
- GPU support (CUDA)

---

## Dataset

This project uses the **Tiny ImageNet-200** dataset.

Dataset Statistics:

- **200 Classes**
- **100,000 Training Images**
- **10,000 Validation Images**
- **64×64 RGB Images**
- Approximately **500 training images per class**

Download:
https://www.kaggle.com/datasets/akash2sharma/tiny-imagenet

---

## Tech Stack

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- PIL (Pillow)

---

## Project Structure

```
ResNet18-MultiClass-Classifier/
│
├── dataset/
├── models/
├── checkpoints/
├── notebooks/
├── train.py
├── evaluate.py
├── predict.py
├── requirements.txt
└── README.md
```

---

## Training

Train the model using:

```bash
python train.py
```

The training pipeline includes:

- Data augmentation
- Forward propagation
- Cross-Entropy Loss
- Backpropagation
- Adam/SGD Optimizer
- Validation after every epoch
- Model checkpoint saving

---

## Evaluation

Evaluate the trained model:

```bash
python evaluate.py
```

Example metrics:

- Validation Accuracy
- Test Accuracy
- Loss Curves

---

## Inference

Predict on a custom image:

```bash
python predict.py --image path/to/image.jpg
```

The model outputs:

- Predicted Class
- Confidence Score

---

## Model Architecture

This project uses **ResNet-18**, a residual neural network introduced by Microsoft Research. Residual connections help mitigate the vanishing gradient problem, allowing deeper neural networks to train effectively while maintaining strong performance.

---

## Data Augmentation

Training images are preprocessed using:

- Random Horizontal Flip
- Random Crop
- Normalization
- Tensor Conversion

---

## Results

The model successfully learns to classify images across **200 classes** from the Tiny ImageNet dataset.

Example evaluation metrics include:

- Training Accuracy
- Validation Accuracy
- Loss Curves

*(Replace these with your actual results.)*

---

## Future Improvements

- Transfer Learning with pretrained ResNet-18
- Learning Rate Scheduler
- Mixed Precision Training
- TensorBoard Logging
- Confusion Matrix
- Top-5 Accuracy
- Model Deployment using Flask/FastAPI
- ONNX/TorchScript Export

---

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/ResNet18-MultiClass-Classifier.git

cd ResNet18-MultiClass-Classifier
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Requirements

- Python 3.10+
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Pillow

Install using:

```bash
pip install -r requirements.txt
```

---

## License

This project is released under the MIT License.

---

## Acknowledgements

- PyTorch
- Torchvision
- Tiny ImageNet Dataset
- Stanford CS231n
