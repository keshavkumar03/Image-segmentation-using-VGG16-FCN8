# Image Segmentation using VGG16 + FCN8

This repository contains an **image segmentation pipeline** for the **Oxford-IIIT Pet Dataset**, using **transfer learning** with **VGG16** as the encoder and an **FCN8-like decoder** to predict pixel-wise pet segmentation masks.

---

## 🚀 Features

- Semantic segmentation of pet images (cats & dogs) from the Oxford-IIIT Pet dataset.
- Pretrained **VGG16** backbone for **feature extraction** (transfer learning).
- **FCN8 decoder** with skip connections for precise upsampling.
- Data preprocessing with **resizing, normalization, and augmentation** (random flips).
- Evaluation using **IoU (Intersection over Union)** and **Dice Score** metrics.
- Visualizations for input images, ground truth masks, and predicted masks.

---

## 🛠️ Technologies Used

- **Python 3.11**
- **TensorFlow / Keras**
- **TensorFlow Datasets (tfds)**
- **NumPy**
- **Matplotlib**

---

## 📂 Dataset

- **Oxford-IIIT Pet Dataset**
  - 37 pet breeds (cats & dogs)
  - Includes both images and **segmentation masks**
- Loaded directly using `tensorflow_datasets`

## Model Architecture

1. **Encoder (VGG16)**
   * Pretrained on ImageNet
   * Extracts hierarchical features from images
   * Intermediate pooling layers used for **skip connections**
2. **Decoder (FCN8)**
   * Upsamples encoder feature maps
   * Combines with skip connections for precise localization
   * Outputs **pixel-wise class probabilities**

---

## 🏋️ Training

* **Batch Size:** 64
* **Image Size:** 224x224
* **Epochs:** 15
* **Validation:** Test split with subsampling
* Early stopping / callbacks can be added for improved training efficiency

## 📊 Metrics

* **Intersection over Union (IoU)** – Measures pixel overlap between prediction and ground truth.
* **Dice Score** – Measures similarity between predicted and true masks.
* Metrics computed **per class** (background, pet, outline).

---

## 🔧 Usage

1. Clone the repository

<pre class="overflow-visible!" data-start="3102" data-end="3151"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git </span><span>clone</span><span> <repo-url>
</span><span>cd</span><span> <repo-folder>
</span></span></code></div></div></pre>

2. Install dependencies

<pre class="overflow-visible!" data-start="3176" data-end="3247"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install requirements.txt
</span></span></code></div></div></pre>

3. Run the notebook/script

<pre class="overflow-visible!" data-start="3275" data-end="3315"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python train_segmentation.py
</span></span></code></div></div></pre>

4. Visualize results using the provided functions.

---

## 📌 Notes

* Training on **CPU may cause memory issues** for large images/batch sizes. GPU recommended.
* You can fine-tune deeper layers of VGG16 for improved performance.
* Modify `width`, `height`, and `BATCH_SIZE` based on your system’s resources.

---

## 📚 References

* [Oxford-IIIT Pet Dataset]()
* [VGG16 Architecture](https://arxiv.org/abs/1409.1556)
* [Fully Convolutional Networks (FCN8)](https://people.eecs.berkeley.edu/~jonlong/long_shelhamer_fcn.pdf)
