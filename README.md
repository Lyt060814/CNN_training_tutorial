# CNN Training Tutorial

A simple Convolutional Neural Network training tutorial for handwritten digit recognition.

## Project Overview

This project is a complete CNN model training tutorial that includes data preprocessing, model training, and testing workflows. The project uses TensorFlow/Keras framework and is suitable for beginners learning deep learning.

## File Structure

```
CNN_training_tutorial/
├── CNN model training.ipynb    # Main Jupyter notebook tutorial
├── train.csv                   # Training dataset
├── test.csv                    # Test dataset
├── model1.keras               # Trained model file
├── 1.h5, 2.h5, 3.h5          # Preprocessed data files
├── model1_accuracy.png        # Model accuracy chart
├── model1_loss.png            # Model loss function chart
├── Workshop slides.pdf         # Workshop presentation slides
├── Activity worksheet.pdf      # Activity worksheet
└── Handout.docx.pdf           # Handout document
```

## Features

- **Data Preprocessing**: Supports image resizing, grayscale conversion, data normalization, and shuffling
- **Flexible Model Building**: Supports various layer types (Dense, Conv2D, MaxPooling2D, etc.)
- **Multiple Training Methods**: Supports train/test, train/test/validation, and K-fold cross-validation
- **Visualization**: Automatically generates accuracy and loss function charts during training
- **Model Evaluation**: Provides detailed model performance evaluation and testing

## Quick Start

1. **Install Dependencies**
   ```bash
   pip install brokenaxes
   ```

2. **Run the Tutorial**
   - Open `CNN model training.ipynb`
   - Follow the steps in the notebook to execute the code

3. **Basic Usage Flow**
   - Upload and load data
   - Preprocess data
   - Define model architecture
   - Train the model
   - Test model performance

## Main Classes and Methods

- `Dataset`: Dataset loading and saving
- `Preprocessing`: Data preprocessing functionality
- `CNN`: Convolutional Neural Network training and evaluation
- `LoadProcessedData`: Processed data loading

## Model Configuration Example

```python
# Model layer configuration
layers = [
    {"type": "Flatten"},
    {"type": "Dense", "units": 10, "activation": "softmax"}
]

# Training configuration
learning_rate = 0.01
epochs = 10
optimizer = "Adam"
loss = "categorical_crossentropy"
```

## Results

After training, the model achieves approximately 89% accuracy on the test set.

## Learning Resources

- Check `Workshop slides.pdf` for theoretical background
- Use `Activity worksheet.pdf` for hands-on practice
- Refer to `Handout.docx.pdf` for detailed instructions

## System Requirements

- Python 3.9+
- TensorFlow 2.x
- Other dependencies as shown in the notebook imports
