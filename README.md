# Hybrid Image Encryption

An experimental image encryption and decryption
pipeline combining mathematical transformations,
pixel scrambling, XOR masking and chaotic maps.

## Encryption Pipeline

1. RGB image preprocessing and square resizing
2. RGB to HSV color space conversion
3. Hue rotation
4. Seeded row and column permutation
5. Pseudo-random XOR masking
6. Projectile motion-based pixel scrambling
7. Arnold's Cat Map (5 iterations)

## Decryption Pipeline

1. Inverse Arnold's Cat Map
2. Reverse projectile motion scrambling
3. XOR reversal
4. Inverse row and column permutation
5. Inverse hue rotation
6. HSV to RGB conversion

## Features

- Multi-stage image encryption
- Reversible mathematical transformations
- Seed-based pixel permutation
- Chaotic spatial scrambling
- Intermediate image visualization
- Absolute image difference analysis

## Technology Stack

- Python
- NumPy
- OpenCV
- Matplotlib
- Scikit-image
- Jupyter Notebook

## Installation

    pip install numpy opencv-python matplotlib scikit-image notebook

## Running the Project

    jupyter notebook

Open image_encryption.ipynb and execute all cells
sequentially.

The notebook uses a built-in sample image from
scikit-image. No external image is required.

## Limitations

This is an academic image encryption prototype.
It uses fixed demonstration seeds and parameters
and has not been validated for cryptographic security.

## Author

Atul Kumar
B.Tech Computer Science and Engineering
NIT Jamshedpur

GitHub: https://github.com/atulk3109
