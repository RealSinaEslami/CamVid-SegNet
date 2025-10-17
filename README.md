# 🧠 CamVid-SegNet

CamVid-SegNet is a deep learning-based **semantic segmentation** project implemented in **PyTorch**.  
It is trained and evaluated on the **CamVid** dataset — a road scene understanding benchmark widely used in autonomous driving research.

---

## 📘 Overview

This project implements a **customized SegNet architecture** for semantic segmentation tasks.  
Due to limited computational resources, all input images and masks were resized to **256×256**, which allowed faster training but caused **a loss of spatial and semantic detail**, especially in small or thin structures such as poles, pedestrians, and traffic signs.

Despite these constraints, the model achieves reasonable segmentation performance and serves as a solid baseline for lightweight semantic segmentation.

---

## 🧩 Model Architecture

The implemented model follows the general structure of **SegNet**, consisting of:

- **Encoder:** Convolutional → BatchNorm → ReLU layers (inspired by VGG16)
- **Decoder:** Upsampling using pooling indices, followed by convolutional refinement
- **Output:** Pixel-wise classification layer using a softmax activation over *N* classes

---

## 🗂 Dataset

- **Dataset:** [CamVid](http://mi.eng.cam.ac.uk/research/projects/VideoRec/CamVid/)  
- **Classes:** Reduced from 32 to **30** semantic categories  
  *(The classes “Train” and “Tunnel” were removed because they appeared in fewer than two pixels across the dataset.)*
- **Input Size:** 256×256 pixels  
- **Preprocessing:**
  - Image normalization  
  - Resizing to 256×256  
  - Label encoding for segmentation masks  

---

## ⚙️ Training Details

| Parameter | Value |
|------------|--------|
| Framework | PyTorch |
| Optimizer | Adam |
| Loss | CrossEntropyLoss |
| Learning Rate | 1e-2 |
| Batch Size | 8 |
| Epochs | 100 |
| Scheduler | ReduceLROnPlateau |

---

## 📈 Results

| Metric | Best Value |
|--------|-------------|
| Training Accuracy | ~50% |
| Validation Accuracy | ~75% |
| Mean IoU | ~0.15 |

> ⚠️ **Note:** The reduced resolution (256×256) and removal of rare classes improved training stability but limited fine-grained segmentation quality.

Example segmentation results is shown below:
<img width="831" height="293" alt="download" src="https://github.com/user-attachments/assets/c5712033-4a64-4fa1-978a-233e85833821" />
