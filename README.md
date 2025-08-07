# Doodle AI

Doodle AI is a deep learning project for classifying hand-drawn doodles using PyTorch and Gradio. It leverages a custom CNN model to recognize various doodle categories from the [ashishjangra27/doodle-dataset](https://www.kaggle.com/datasets/ashishjangra27/doodle-dataset).

## Features

- Loads and preprocesses doodle images from Kaggle.
- Splits data into training and testing sets.
- Implements custom PyTorch datasets and data loaders.
- Defines and trains a CNN model for doodle classification.
- Evaluates model performance and visualizes results.
- Provides an interactive Gradio sketchpad for real-time doodle recognition.

## Setup

1. Clone this repository.
2. Install dependencies using `requirements.txt`.
3. Download the dataset using KaggleHub (handled automatically in the notebook).

## Usage

- Run the notebook `Doodle.ipynb` to train and evaluate the model.
- Launch the Gradio interface to test doodle recognition interactively.

## Main Files

- `Doodle.ipynb`: Main notebook for data loading, training, evaluation, and Gradio UI.
- `README.md`: Project documentation.

## Model

- Custom CNN architecture for grayscale doodle images.
- Supports multiple classes: airplane, horse, car, house, flower, circle, square, triangle, star, face, fan.
