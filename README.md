# Deep Learning Assignment 3

## Project
Comparative evaluation of Cross-Entropy (CE), ACLS, and a proposed
Distribution-Shift-Aware ACLS approach for image classification and
confidence calibration.

## Dataset
CIFAR-10: 60,000 colour images in 10 classes.
- 45,000 training images
- 5,000 validation images
- 10,000 test images

## Model
ResNet-50 adapted for 32x32 CIFAR-10 images.

## Methods
1. Cross-Entropy (CE) baseline
2. ACLS loss implementation
3. Proposed Distribution-Shift-Aware ACLS using clean and corrupted inputs

## Evaluation
Models were evaluated on:
- Clean test images
- Gaussian noise
- Gaussian blur

Metrics:
- Accuracy
- Expected Calibration Error (ECE)
- Adaptive Expected Calibration Error (AECE)

## Experimental configuration
- Epochs: 5
- Batch size: 128
- Optimizer: SGD
- Learning rate: 0.0001
- Momentum: 0.9
- Weight decay: 0.0005
- Evaluation bins: 15
- Framework: PyTorch
- Environment: Google Colab GPU

## Repository contents
- `report/`: final PDF report
- `graphs/`: accuracy, calibration, and reliability plots
- `models/`: saved model state dictionaries and experiment results
- `final_results.csv`: numerical evaluation results
- `requirements.txt`: main Python dependencies

## Important note
This is a short five-epoch experimental study. Results should not be
interpreted as a full reproduction of the original ACLS paper or as
maximum CIFAR-10 performance. The ACLS implementation and training
configuration are described in the accompanying report.

## Run
Open the assignment notebook in Google Colab, enable a GPU runtime,
and execute the notebook cells in order.
