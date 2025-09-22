# Skin Lesion Classification

This project applies Convolutional Neural Networks (CNNs), on the Multi-Class Viral Skin Lesion Dataset (MCVSLD), to classify skin lesion images into six categories:
- Monkeypox
- Chickenpox
- Cowpox
- HFMD (Hand, Foot, and Mouth Disease)
- Measles
- Healthy

## Dataset
* Source: [Mendeley Data](https://data.mendeley.com/datasets/dfztdtfsxz/1)
* Size: 755 Original images

## EDA & Data Preparation
* Plotting class distribution
* Classes had imbalanced data
* **Data Augmentation** is applied to balance classes. Techniques used include:
    - Horizontal and Vertical Flip
    - Rotation
    - Affine Transforms
    - Elastic Transform
    - Random Brightness and Contrast
    - Hue/Saturation/Value adjustments
    - Random Gamma
    - ISO Noise
    - Blur (Gaussian, Median, Normal)
* Augmented dataset is split into train, validation, and test sets
> Dataset size was not drastically increased. Even after augmentation each class still had fewer number of images than the highest class frequency observed in the original dataset. A significantly larger dataset can be created later after initial classification performance checks.

## CNN
* CNN models of different depths and some arbitrary hyperparameters are implemented
* All models are extremely underfitting, while the deeper ones were able to learn relatively better than the shallow models.
* Baseline model accuracy = **15.6%**
> Larger dataset and Transfer learning will be attempted next. 