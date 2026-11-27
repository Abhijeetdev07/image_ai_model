# image_ai_model

## Image Classification AI using CNN

### About the Project

This is a beginner-friendly image classification project built using Python and PyTorch. I created and trained a Convolutional Neural Network (CNN) from scratch to recognize three types of images: Cats, Dogs, and Automobiles.

The model was trained using the CIFAR-10 dataset and learned to identify image patterns through training.

### Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Pillow
- Jupyter Notebook

### Dataset

Used the CIFAR-10 dataset for training and testing.

- Total selected images: 15,000
- Training images: 12,000
- Testing images: 3,000
- Categories: Cat, Dog, Automobile
- Image size: 32 × 32 pixels

### Model Architecture

Built a small CNN with:
- Convolutional layers
- ReLU activation
- Max Pooling
- Fully connected layer

The model was trained for 5 epochs using the Adam optimizer.

### Results

- Training Accuracy: 67.76%
- Testing Accuracy: 68.00%

### Project Features

- Image loading and preprocessing
- CNN model creation from scratch
- Model training and testing
- Image classification
- Saving trained model weights
- Predicting categories for new images

### How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install torch torchvision matplotlib pillow numpy
```

3. Open the Jupyter Notebook.
4. Run the notebook cells step by step.
5. Train the model and test it with your own images.

### Model File

The trained model weights are saved as `imageai_model.pth`.

## What I Learned

Through this project, I learned the basics of CNN architecture, image preprocessing, neural network training, loss functions, optimizers, and model evaluation using PyTorch.

This is my first step towards building more advanced AI models for image understanding.
