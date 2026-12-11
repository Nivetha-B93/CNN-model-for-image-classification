# CNN-model-for-image-classification
# 🌸 Flower Image Classification using a CNN (TensorFlow / Keras)

A Convolutional Neural Network built from scratch with Keras to classify flower photographs into five categories. The project covers the full deep learning workflow: data loading, preprocessing, model building, training, evaluation, prediction and a critical analysis of the model's performance.

---

## 📌 Project Overview

| Item | Details |
|---|---|
| **Problem type** | Multi-class image classification |
| **Dataset** | TensorFlow `flower_photos` (3,670 images) |
| **Classes (5)** | daisy, dandelion, roses, sunflowers, tulips |
| **Framework** | TensorFlow / Keras |
| **Environment** | Google Colab |
| **Notebook** | `CNN_Model_for_Image_Classification.ipynb` |

---

## 🎯 Objectives

1. Load the image dataset, resize and normalise the images, and split into training and validation sets.
2. Build a CNN with Convolution, ReLU, Pooling, Flatten and Fully Connected layers.
3. Compile and train the model with a suitable optimizer, loss function and metrics.
4. Evaluate the model and predict on sample images.
5. Analyse the training/validation curves, discuss the results and suggest improvements.

---

## 🗂️ Dataset

- **Source:** [TensorFlow flower_photos](https://storage.googleapis.com/download.tensorflow.org/example_images/flower_photos.tgz)
- **Total images:** 3,670 across 5 classes
- **Split:** 80% training (2,936 images) / 20% validation (734 images), `seed=123`
- **Image size:** resized to 180 × 180 × 3
- **Batch size:** 32

---

## ⚙️ Methodology

### 1. Data Preprocessing
- Loaded images with `tf.keras.utils.image_dataset_from_directory`
- Resized all images to 180 × 180
- Normalised pixel values to the range [0, 1] by dividing by 255
- Created the training and validation sets with a fixed random seed for reproducibility

### 2. Model Architecture

```
Input (180 × 180 × 3)
   ↓
Conv2D (32 filters, 3×3, ReLU)
   ↓
MaxPooling2D (2×2)
   ↓
Conv2D (64 filters, 3×3, ReLU)
   ↓
MaxPooling2D (2×2)
   ↓
Flatten
   ↓
Dense (64, ReLU)
   ↓
Dense (5, Softmax)
```

- **Total parameters:** 7,593,285 (all trainable)

### 3. Training Configuration

| Parameter | Value |
|---|---|
| Optimizer | Adam |
| Loss | Sparse categorical crossentropy |
| Metric | Accuracy |
| Epochs | 10 |
| Batch size | 32 |

---

## 📊 Results

| Metric | Value |
|---|---|
| Final training accuracy | ~99% |
| Final validation accuracy | **56.27%** |
| Final validation loss | 2.23 |
| Best validation accuracy | ~62% (epochs 4–8) |
| Lowest validation loss | ~1.03 (epoch 3) |

### Training vs Validation Accuracy
- Training accuracy rises from about 0.32 to nearly 1.0.
- Validation accuracy peaks at about 0.62 and then drops to about 0.56.

### Training vs Validation Loss
- Training loss falls steadily to nearly 0.
- Validation loss reaches its minimum around epoch 3, then rises to about 2.2.

> 📷 *Add your plots here:* `![Accuracy curve](images/accuracy_curve.png)` and `![Loss curve](images/loss_curve.png)`

### Sample Predictions
The model classifies many images correctly (for example daisy, dandelion and sunflowers) but makes errors when:
- a person appears in the frame (a sunflower photo was predicted as *roses*), and
- the flowers are small within a cluttered background (a daisy field was predicted as *roses*).

> 📷 *Add a screenshot of your predictions grid here:* `![Predictions](images/predictions.png)`

---

## 🔍 Analysis & Key Findings

The model **overfits**:

- Training accuracy approaches 100% while validation accuracy stalls near 56–62%.
- Validation loss increases after epoch 3 while training loss keeps falling.
- The large gap between training and validation performance shows the network is memorising the training images rather than learning features that generalise.

---

## 🚀 Future Improvements

| Technique | Purpose |
|---|---|
| Data augmentation (flip, rotation, zoom) | Increase image variety and reduce memorisation |
| Dropout layers | Randomly deactivate neurons to reduce overfitting |
| Early stopping | Stop training when validation loss starts rising |
| L1/L2 regularisation | Penalise large weights |
| Batch normalisation | Stabilise and speed up training |
| Reduced model complexity | Limit the model's capacity to memorise |
| Transfer learning (MobileNetV2, VGG16) | Reuse features learned from large datasets |

---

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** TensorFlow, Keras, NumPy, Matplotlib
- **Platform:** Google Colab

---

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Nivetha-B93/CNN-Flower-Image-Classification.git
   cd CNN-Flower-Image-Classification
   ```
2. Open `CNN_Model_for_Image_Classification.ipynb` in Google Colab or Jupyter Notebook.
3. Install the requirements if running locally:
   ```bash
   pip install tensorflow matplotlib numpy
   ```
4. Run all cells. The dataset downloads automatically.

---

## 📁 Repository Structure

```
├── CNN_Model_for_Image_Classification.ipynb
├── images/
│   ├── accuracy_curve.png
│   ├── loss_curve.png
│   └── predictions.png
└── README.md
```

---

## 📚 What I Learned

- Building and training a CNN with the Keras Sequential API
- Preparing image data pipelines (resizing, normalising, train/validation split)
- Reading learning curves to diagnose overfitting
- Planning improvements such as augmentation, regularisation and transfer learning

---

## 👩‍💻 Author

**Nivetha B**
Aspiring Data Scientist | Chennai, Tamil Nadu

- 💼 [LinkedIn](https://www.linkedin.com/in/nivetha-b-822545318)
- 🐙 [GitHub](https://github.com/Nivetha-B93)
- 📧 nivibalan@gmail.com
