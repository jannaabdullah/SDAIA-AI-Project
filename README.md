# Date Fruit Classification Using Deep Learning

**SDAIA Academy – Computer Vision Course**

## 1. Project Overview

This project focuses on developing a computer vision system that automatically classifies different varieties of date fruits using deep learning. The project applies Convolutional Neural Networks (CNNs), transfer learning, data augmentation, and fine-tuning to improve image classification performance.

The main objective is to compare different deep learning models and identify the most effective model in terms of accuracy, inference speed, and model size.

## 2. Problem Description

Date fruits have different varieties that often share similar visual characteristics, including color, shape, size, and texture. These similarities make manual classification challenging and may lead to incorrect identification.

This project aims to address this problem by developing an automated image classification system capable of identifying date varieties from photographs.

The proposed system could support agricultural applications, automated fruit sorting, quality control, and mobile applications.

## 3. Dataset & Models Used

### Dataset

The project uses a date fruit image dataset containing nine different varieties:

- Ajwa

- Galaxy

- Medjool

- Meneifi

- Nabtat Ali

- Rutab

- Shaishe

- Sokari

- Sugaey

The dataset was divided into training, validation, and testing sets.

Images were resized and normalized before being passed to the models. Data augmentation techniques were applied to the training images to improve model generalization.

### Data Augmentation

The following augmentation techniques were used:

- Random Cropping

- Random Horizontal Flipping

- Random Rotation (15 degrees)

- Brightness Adjustment (0.3)

### Models Used

Five model configurations were implemented and evaluated:

- Custom Convolutional Neural Network (Custom CNN)

- ResNet18 (Frozen)

- MobileNetV3 (Frozen)

- EfficientNet-B0 (Frozen)

- ResNet18 (Fine-tuned)

The pretrained models use transfer learning to benefit from previously learned image features. Fine-tuning was applied to ResNet18 by unfreezing its last block to improve classification performance.

## 4. Workflow / Architecture

The project follows the following workflow:

Image Dataset → Data Preprocessing → Data Augmentation → Model Training → Model Evaluation → Best Model Selection → Image Prediction → ONNX Export

The main stages are:

- Load and explore the date fruit dataset.

- Split the dataset into training, validation, and testing sets.

- Resize, normalize, and augment the training images.

- Build a custom CNN and load pretrained models.

- Train the models using the Adam optimizer and cross-entropy loss.

- Apply fine-tuning to ResNet18.

- Evaluate and compare the models.

- Generate a confusion matrix to analyze classification errors.

- Select and save the best-performing model.

- Export the selected model to ONNX format for deployment.

### Training Configuration

- Image Size: 224 × 224 pixels

- Batch Size: 32

- Training Epochs: 2

- Fine-tuning Epochs: 2

- Fine-tuning Learning Rate: 0.0001

- Optimizer: Adam

- Hardware Accelerator: NVIDIA T4 GPU

## 5. Results & Evaluation

The models were evaluated using accuracy, precision, recall, Macro F1-score, inference time, and model size.

| Model | Accuracy | Precision | Recall | Macro F1 | Time (ms) | Size (MB) |
| --- | --- | --- | --- | --- | --- | --- |
| ResNet18 Fine-tuned | 96.8% | 97.0% | 96.9% | 96.9% | 10.18 | 42.65 |
| EfficientNet-B0 Frozen | 84.3% | 88.3% | 82.6% | 82.7% | 21.14 | 15.33 |
| ResNet18 Frozen | 78.3% | 82.6% | 76.9% | 76.5% | 2.96 | 42.65 |
| MobileNetV3 Frozen | 61.4% | 79.8% | 61.5% | 60.5% | 7.94 | 5.83 |
| Custom CNN | 26.1% | 11.9% | 22.2% | 13.9% | 0.75 | 0.36 |

### Best Model

ResNet18 Fine-tuned achieved the highest classification accuracy of 96.8% and a Macro F1-score of 96.9%.

Fine-tuning improved ResNet18 accuracy from 78.3% to 96.8%, demonstrating the effectiveness of adapting pretrained models to a specific classification task.

### Confusion Matrix Analysis

The model mainly confused Sugaey and Galaxy with Meneifi, misclassifying two images from each variety. This may be due to similarities in their colors, shapes, and textures.

### Mobile Deployment

MobileNetV3 is a potential candidate for mobile applications because of its relatively small model size of 5.83 MB and inference time of 7.94 milliseconds per image. However, its classification accuracy requires further improvement.

### ONNX Export

The best-performing model was successfully exported to ONNX format.

The PyTorch and ONNX models were tested using the same image. Both predicted Sokari with a confidence score of 57.7%, confirming consistent predictions for the tested image.

## 6. Technologies Used

- Python

- PyTorch

- Torchvision

- Google Colab

- NVIDIA T4 GPU

- NumPy

- Pandas

- Matplotlib

- Seaborn

- Scikit-learn

- Pillow (PIL)

- KaggleHub

- ONNX

- ONNX Runtime

- GitHub

## 7. How to Run the Project

- Download the project notebook from the GitHub repository.

- Open Google Colab.

- Upload the Date_Fruit_Final_Project.ipynb notebook.

- Enable GPU acceleration by selecting Runtime → Change runtime type → T4 GPU.

- Install the required libraries if necessary.

- Run the notebook cells in order to load the dataset and train the models.

- Review the evaluation results and confusion matrix.

- Test the best-performing model using new date fruit images.

- Export and download the trained model in ONNX format.

## 8. Future Improvements

The project can be improved in several ways:

- Increase the dataset size and diversity.

- Train the models for more epochs.

- Optimize learning rates and other hyperparameters.

- Apply additional data augmentation techniques.

- Improve classification accuracy for visually similar date varieties.

- Fine-tune lightweight models for mobile deployment.

- Develop a mobile application for real-time date fruit classification.

- Evaluate the system under different lighting conditions and backgrounds.

- Apply model compression and quantization to reduce deployment size.

## 9. SDAIA Academy GitHub Repository Link

SDAIA Academy GitHub Repository:

[SDAIA Academy GitHub](https://github.com/SDAIAAcademy)

### Project GitHub Repository

https://github.com/jannaabdullah/SDAIA-AI-Project

## Conclusion

This project demonstrates the effectiveness of deep learning and transfer learning in date fruit classification. The fine-tuned ResNet18 model achieved an accuracy of 96.8%, outperforming the other evaluated models.

The successful export to ONNX demonstrates the potential for deploying the trained model in practical applications, including agricultural classification systems and mobile applications.
