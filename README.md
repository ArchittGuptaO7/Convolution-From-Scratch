# CNN Convolution Lab
### Convolution from Scratch: NumPy vs Keras

An interactive Deep Learning project demonstrating the internal working of Convolutional Neural Networks (CNNs) through manual NumPy implementation and comparison with TensorFlow/Keras.

The project focuses on understanding convolution, backpropagation, max pooling, gradient calculation, and model performance on handwritten digit classification.

---

## 1. Project Overview

The objective is to implement a CNN from scratch using NumPy and compare it with an equivalent Keras implementation.
 

 [Live Demo](https://archittguptao7.github.io/Convolution-From-Scratch/deep-learning-cnn.html)

### Key Objectives

- Understand convolution operations.
- Implement convolution forward propagation.
- Implement convolution backward propagation.
- Implement max pooling forward and backward propagation.
- Understand ReLU, Softmax and categorical cross-entropy.
- Perform manual gradient calculations.
- Verify gradients using numerical gradient checking.
- Compare NumPy and Keras CNN implementations.

---

## 2. Dataset

**Dataset:** Optical Recognition of Handwritten Digits

Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/80/optical+recognition+of+handwritten+digits)

The experiment uses the Scikit-learn `load_digits()` dataset.

| Parameter | Details |
|---|---|
| Total Images | 1,797 |
| Image Dimensions | 8 × 8 |
| Classes | 10 (Digits 0–9) |
| Pixel Range | 0–16 |
| Training Split | 80% |
| Testing Split | 20% |
| Task | Multiclass Classification |

---

## 3. CNN Architecture

Both implementations follow the same general architecture:

```text
Input Image (8 × 8 × 1)
          |
          v
Convolution (8 Filters, 3 × 3)
          |
          v
       ReLU
          |
          v
Max Pooling (2 × 2)
          |
          v
       Flatten
          |
          v
     Dense (10)
          |
          v
      Softmax
          |
          v
  Digit Classification
```

### Architecture Dimensions

| Layer | Output Dimensions |
|---|---|
| Input | 8 × 8 × 1 |
| Convolution | 6 × 6 × 8 |
| ReLU | 6 × 6 × 8 |
| Max Pooling | 3 × 3 × 8 |
| Flatten | 72 |
| Dense | 10 |
| Softmax | 10 Classes |

---

## 4. Project Features

### Interactive HTML Report

The project includes an interactive educational webpage featuring:

- Dataset sample visualization.
- Interactive CNN architecture.
- Convolution forward-pass demonstration.
- Convolution backward-pass explanation.
- Max pooling forward and backward visualization.
- Activation functions and loss equations.
- Complete Python implementation.
- NumPy vs Keras comparison.
- Recorded experimental results.
- Python code viewing and downloading.

### Python Implementation

The Python implementation includes:

1. Data loading and preprocessing.
2. Convolution forward propagation.
3. Convolution backward propagation.
4. Max pooling forward propagation.
5. Max pooling backward propagation.
6. ReLU and Softmax.
7. Cross-entropy loss.
8. Parameter initialization.
9. Complete forward and backward passes.
10. Numerical gradient checking.
11. Mini-batch training.
12. Keras CNN implementation.

---

## 5. How to Run the Project

### Method 1: Run the Interactive HTML Report

No Python, Node.js, or npm installation is required.

**Step 1:** Download the project ZIP from this repository.

**Step 2:** Extract the ZIP file.

Right-click the downloaded ZIP and select:

`Extract All`

**Step 3:** Open the extracted project folder.

**Step 4:** Locate:

`index.html`

**Step 5:** Double-click `index.html`.

The interactive report will open in your default web browser.

Alternatively, right-click `index.html` and select Chrome or Edge.

**Important:** Keep all project files together when using the ZIP version because the webpage loads local CSS, JavaScript, and dataset files.

### Method 2: Run the Standalone HTML

If you have downloaded `deep-learning-cnn.html` separately:

1. Locate the HTML file.
2. Double-click it.
3. Open it in Chrome, Edge, or Firefox.

The standalone HTML contains its own CSS, JavaScript, sample dataset, and Python code walkthrough.

No additional installation is required.

---

## 6. Run the Python Experiment

### Prerequisites

- Python 3.9 or newer.
- NumPy.
- Scikit-learn.
- TensorFlow (optional for Keras comparison).

### Step 1: Open the Project Folder

Open the extracted folder in VS Code.

Open the integrated terminal.

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

If you only want to run the NumPy implementation:

```bash
pip install numpy scikit-learn
```

TensorFlow is optional. Without it, the NumPy experiment still runs.

### Step 3: Execute the Python Script

```bash
python cnn_numpy_vs_keras.py
```

The program will:

- Load and preprocess the handwritten digit dataset.
- Perform numerical gradient checking.
- Train the NumPy CNN.
- Evaluate its test accuracy.
- Train the Keras CNN if TensorFlow is installed.
- Compare the model results.
- Generate `results.json`.

---

## 7. Experimental Results

The recorded experiment reports the following accuracy:

| Model | Test Accuracy |
|---|---:|
| NumPy CNN | 32.50% |
| Keras CNN | 83.06% |
| Difference | 50.56 percentage points |

The difference illustrates the performance gap in these particular implementations.

Keras uses TensorFlow's optimized operations and Adam optimizer, whereas the NumPy implementation uses manually implemented operations and gradient descent.

The difference should not be interpreted as an inherent limitation of NumPy or as a controlled comparison of only the underlying frameworks.

---

## 8. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| NumPy | Manual CNN operations |
| Scikit-learn | Dataset loading and preprocessing |
| TensorFlow | Deep Learning framework |
| Keras | CNN implementation |
| HTML5 | Interactive report |
| CSS3 | Interface styling |
| JavaScript | Interactive demonstrations |

---

## 9. Project Structure

```text
CNN-Convolution-Lab/
│
├── index.html
├── style.css
├── script.js
├── code_data.js
├── digits_samples.js
│
├── cnn_numpy_vs_keras.py
├── requirements.txt
├── results.json
│
└── README.md
```

The standalone HTML version can also be distributed separately.

---

## 10. Learning Outcomes

This project demonstrates how convolutional neural networks operate internally.

By implementing convolution and pooling manually, the experiment provides a practical understanding of:

- Feature extraction through convolution.
- Gradient propagation through neural network layers.
- Weight and bias updates.
- Pooling and dimensionality reduction.
- Numerical gradient verification.
- Differences between manual implementation and framework-based training.

---

## 11. Conclusion

The project demonstrates that a CNN can be implemented from scratch using fundamental NumPy operations.

Manually implementing forward and backward propagation provides insight into the mathematical operations behind convolutional neural networks.

The Keras implementation demonstrates how high-level Deep Learning frameworks simplify model development through automatic differentiation, optimized operations, and built-in training algorithms.

**CNN Convolution Lab — Understanding Deep Learning Beyond the Frameworks.**
