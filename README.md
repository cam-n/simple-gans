# simple-gans

A simple implementation of Generative Adversarial Networks (GANs) with convolutional neural networks (CNNs).

## Overview

A GAN trains two networks against each other: a **generator** that turns random noise into
samples, and a **discriminator** that tries to tell real samples from generated ones.
This project builds both networks with convolutional layers and trains them in a single notebook.

- **Dataset:** TODO (for example MNIST, CIFAR-10 or CelebA)
- **Framework:** TODO (PyTorch or TensorFlow/Keras)
- **Architecture:** TODO (for example DCGAN: transposed convolutions in the generator, strided convolutions in the discriminator)

## Repository structure

```
simple-gans/
├── code/
│   └── main.ipynb          # model definitions and training loop
├── GANs_Overview.pdf       # background notes on GANs
└── README.md
```

## Getting started

```bash
git clone https://github.com/cam-n/simple-gans.git
cd simple-gans
python3 -m venv .venv && source .venv/bin/activate
pip install jupyter numpy matplotlib      # TODO: add torch or tensorflow
jupyter notebook code/main.ipynb
```

Or open it in Google Colab:
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/cam-n/simple-gans/blob/main/code/main.ipynb)

## References

- Goodfellow et al., *Generative Adversarial Nets*, 2014
- Radford et al., *Unsupervised Representation Learning with Deep Convolutional GANs*, 2015
