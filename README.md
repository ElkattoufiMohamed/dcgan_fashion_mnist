# DCGAN on Fashion-MNIST 👗👟

This project implements a **Deep Convolutional Generative Adversarial Network (DCGAN)** trained on the **Fashion-MNIST dataset** to generate realistic images of clothing items such as shirts, shoes, and bags.

The model is built with **TensorFlow/Keras** and follows the classic GAN architecture with a convolutional generator and discriminator.

---

## 🚀 Features

- DCGAN implementation from scratch in TensorFlow.
- Trains on the Fashion-MNIST dataset (60,000 grayscale images, 28×28).
- Generator creates synthetic fashion items.
- Visualization of training progress with generated samples.
- Save & load trained models for reuse.
- Save generated images during training.

---

## 📂 Project Structure

```
├── dcgan_fashion_mnist.ipynb   # Main notebook with full implementation
├── generated_samples/          # Folder for saving generated images
├── saved_models/               # Folder for saving trained models
├── README.md                   # Project description

```

---

## 🛠 Requirements

- Python 3.8+
- TensorFlow 2.x
- NumPy
- Matplotlib

Install dependencies with:

```bash
pip install tensorflow numpy matplotlib

```

---

## 📊 Training Workflow

The notebook covers:

1. Importing libraries
2. Loading and preprocessing the Fashion-MNIST dataset
3. Building the **Generator** model
4. Building the **Discriminator** model
5. Defining loss functions and optimizers
6. Training loop implementation
7. Visualizing generated images during training
8. Saving and loading models
9. Exporting generated samples

---

## 💾 Saving & Loading Models

At the end of training, you can save the generator and discriminator:

```python
generator.save("saved_models/generator.h5")
discriminator.save("saved_models/discriminator.h5")

```

To load them later:

```python
from tensorflow.keras.models import load_model

generator = load_model("saved_models/generator.h5")
discriminator = load_model("saved_models/discriminator.h5")

```

---

## 🖼 Saving Generated Images

During training, sample images are periodically generated and saved in the `generated_samples/` folder:

```python
plt.imshow(generated_image[0, :, :, 0] * 127.5 + 127.5, cmap="gray")
plt.savefig("generated_samples/epoch_{epoch}.png")

```

This allows you to track the evolution of the generator’s performance over time.

---

## 📈 Results

Over training epochs, the generator learns to produce increasingly realistic clothing images.

Example progression (after a few epochs vs. many epochs):

*(Add your generated image samples here after running the notebook!)*

---

## ▶️ Usage

1. Clone this repository:
    
    ```bash
    git clone https://github.com/ElkattoufiMohamed/dcgan_fashion_mnist.git
    cd dcgan-fashion-mnist
    
    ```
    
2. Open the notebook:
    
    ```bash
    jupyter notebook dcgan_fashion_mnist.ipynb
    
    ```
    
3. Run all cells to train the model and generate results.

---

## 📚 References

- Original DCGAN Paper
- TensorFlow DCGAN Tutorial
- [Fashion-MNIST Dataset](https://github.com/zalandoresearch/fashion-mnist)

---

## 📜 License

This project is licensed under the MIT License.

## Contact

If you have any questions or feedback, feel free to reach out:

- GitHub: [ElkattoufiMohamed](https://github.com/ElkattoufiMohamed)
- Email: contact@mohamedelkattoufi.com