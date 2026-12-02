# semantic-image-segmentation-unet-segformer
Individual image segmentation assignment comparing a U-Net model trained from scratch with a pre-trained SegFormer model using a dataset containing Person, Car, Chair and Clock classes.

# Semantic Image Segmentation Using U-Net and Pre-trained SegFormer

## 1. Overview

This repository contains an individual image segmentation assignment comparing two approaches: a U-Net model trained from scratch and a pre-trained SegFormer-B0 model. The task focuses on identifying and segmenting four object classes: Person, Car, Chair and Clock.

The work includes dataset exploration, annotation processing, image and mask preprocessing, model training, evaluation and testing on AI-generated images.

## 2. Objectives

- Understand the fundamentals of semantic image segmentation.
- Explore and preprocess the supplied image dataset.
- Implement and train a U-Net model.
- Experiment with different loss functions and training approaches.
- Evaluate a pre-trained SegFormer model.
- Compare the performance of both approaches.

## 3. Dataset

The assignment dataset contains:
- 700 RGB images.
- 4,704 annotations.
- 24 original categories.
- Four selected target classes: Person, Car, Chair and Clock.

All other categories are mapped to the Background class.

## 4. Models Used

### U-Net
A convolutional encoder-decoder architecture with skip connections, trained from scratch for five-class semantic segmentation.

### Pre-trained SegFormer-B0
A transformer-based segmentation model with pre-trained ADE20K weights. Its output classes were mapped to the four target classes and Background.

## 5. Experiments

The U-Net experiments included:
- Baseline U-Net using categorical cross-entropy.
- U-Net with weighted cross-entropy.
- U-Net combining weighted cross-entropy and Dice loss.
- Fine-tuning the selected U-Net model.

SegFormer-B0 was evaluated as a pre-trained comparison model.

## 6. Evaluation Metrics

The models were evaluated using:
- Intersection over Union (IoU).
- Dice coefficient.
- Mean IoU.
- Mean Dice coefficient.

## 7. Main Results

| Model | Mean IoU | Mean Dice |
|---|---:|---:|
| Fine-tuned U-Net | 0.2141 | 0.2530 |
| Pre-trained SegFormer-B0 | 0.3961 | 0.4945 |

SegFormer-B0 achieved better overall segmentation performance on the test dataset.

## 8. AI-Generated Image Testing

The final U-Net model was also tested on 10 AI-generated images. This provided an additional qualitative assessment of its predictions. Since ground-truth masks were not available for these images, quantitative evaluation metrics were not calculated.

## 9. Technologies Used

- Python
- Google Colab
- TensorFlow / Keras
- PyTorch
- Hugging Face Transformers
- NumPy
- OpenCV
- Matplotlib
- pycocotools

## 10. How to Run

1. Clone or download this repository.
2. Open the notebook in Google Colab.
3. Upload or connect the assignment dataset.
4. Install the required dependencies.
5. Run the notebook cells in order.

## 11. Limitations

The dataset has a significant class imbalance, with Background occupying most pixels and Clock appearing very rarely. The U-Net struggled to segment some minority classes. SegFormer performed better, although its pre-trained ADE20K weights and class mapping mean that the comparison is not a controlled architecture-only experiment.

## 12. Author

MSc Data Science  
University of Hertfordshire
