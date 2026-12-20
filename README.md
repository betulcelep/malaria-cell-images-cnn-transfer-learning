# Malaria Cell Image Classification: CNN vs. Transfer Learning

Binary image classification of red blood cell microscope images as **Parasitized** or **Uninfected**, using the NIH Malaria Dataset (Kaggle copy: 27,558 images, two balanced classes).

## Approach
- Images read with `image_dataset_from_directory`, resized to 128×128 and split 80% / 20% into training and validation sets.
- A **CNN built from scratch** (two convolution + max-pooling blocks, Keras `Sequential`).
- **Transfer learning** with four models from Keras Applications – VGG16, VGG19, ResNet50 and MobileNetV2 – used as frozen feature extractors with a new classification layer, each with its own `preprocess_input`.
- All models trained for 5 epochs and compared on the same validation set (5,511 images).

## Results
| Model | Validation accuracy |
|---|---|
| VGG16 | 94.7% |
| CNN (from scratch) | 94.2% |
| VGG19 | 94.0% |
| MobileNetV2 | 93.6% |
| ResNet50 | 93.5% |

All five models performed at a similar level (within about 1.2 percentage points). The small CNN came close to the best pretrained model: these cell images are small and visually simple, so a compact network can learn the key pattern – the stained parasite inside the cell. The CNN started to overfit after the second epoch, while the frozen transfer learning models did not.

**Limitations:** models were compared on the validation set rather than a separate test set, trained for only 5 epochs, and evaluated on accuracy alone; fine-tuning and recall on the *Parasitized* class are natural next steps.

## Files
- `image-classification-malaria-parasite.ipynb` – full notebook

## Tools
Python · TensorFlow / Keras · Keras Applications · Kaggle (GPU)

---
Part of my [data science portfolio](https://betulcelep.github.io/#data-science), completed during the *Mastering Applied Data Science with Deep Learning* programme.
