U-Net + ResNet-34 for Scientific Image Forgery Detection

Overview
This project implements a U-Net–style semantic segmentation model with ResNet-34 backbone for pixel-level copy-move forgery detection in scientific images.
The model is designed and evaluated on the Recod.ai/LUC Scientific Image Forgery Detection task.
Compared with deeper encoder–decoder models (e.g., DeepLabV3+), this architecture emphasizes spatial detail recovery via skip connections, which is particularly effective for detecting small and boundary-sensitive forged regions.

Method
Backbone: ResNet-34 (encoder)
Architecture: U-Net–style encoder–decoder with skip connections
Task: Binary segmentation (forged vs. authentic pixels)
Loss: Dice Loss (optionally combined with BCE)
Output: Single-channel forgery probability map (Sigmoid)

Code Structure

u-net-resnet-34.ipynb
Data loading and preprocessing
Model construction (U-Net + ResNet-34)
Training loop
Inference and visualization
All steps are organized sequentially in the notebook.

Requirements
Recommended environment:
Python ≥ 3.8
PyTorch ≥ 1.12
torchvision
numpy
matplotlib
pillow

Dataset
The code is designed for the Recod.ai/LUC Scientific Image Forgery Detection dataset.
Expected directory structure:
dataset/
├── train_images/
│   ├── authentic/
│   └── forged/
├── train_masks/
├── test_images/
├── supplemental_images/
└── supplemental_masks/

Usage
Open u-net-resnet-34.ipynb
Modify dataset paths if necessary
Run cells sequentially to:
Train the model
Evaluate segmentation performance
Visualize prediction results