# Single-Layer Perceptron Implementation

A simple implementation of a single-layer perceptron using TensorFlow/Keras for binary classification.

## Overview

This project demonstrates a basic neural network with a single dense layer using sigmoid activation function. The model is trained using the Adam optimizer and binary crossentropy loss.

## Model Architecture

- **Input Layer**: 2 features
- **Output Layer**: 1 neuron with sigmoid activation
- **Optimizer**: Adam
- **Loss Function**: Binary Crossentropy
- **Metric**: Accuracy

## Training Configuration

- **Epochs**: 50
- **Batch Size**: 16
- **Validation Split**: 0.1 (10% of training data)

## Results

The model achieved approximately **88% test accuracy** after training for 50 epochs.

![Training Output](screenshot.jpeg)

## Code Snippet

```python
model = tf.keras.Sequential([
    tf.keras.layers.Dense(1, activation='sigmoid', input_shape=(2,))
])

model.compile(optimizer='adam',
              loss='binary_crossentropy',
              metrics=['accuracy'])

history = model.fit(X_train, y_train,
                    epochs=50,
                    batch_size=16,
                    validation_split=0.1,
                    verbose=1)

loss, accuracy = model.evaluate(X_test, y_test, verbose=0)
print(f"Test Accuracy: {accuracy:.2f}")
```

## Requirements

- TensorFlow/Keras
- Python 3.x

## Usage

```bash
python new.py
```

## Performance Metrics

- **Final Training Accuracy**: ~87.64%
- **Final Validation Accuracy**: ~76.25%
- **Test Accuracy**: 88%

---

*A simple yet effective implementation of a single-layer perceptron for binary classification tasks.*
