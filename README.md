# Hybrid Image Encryption

An academic image encryption project exploring two mathematical encryption and decryption models using color-space transformations, pixel scrambling, XOR masking and chaotic maps.

## Model 1 — Projectile Motion and Arnold's Cat Map

- HSV color-space transformation
- Fixed-angle hue rotation
- Seeded row and column permutation
- XOR masking
- Projectile motion-based scrambling
- Arnold's Cat Map
- Reverse decryption pipeline

Notebook: `model_1_projectile_arnold.ipynb`

## Model 2 — SHM, Golden Ratio and Hénon Map

- Golden ratio-based per-pixel hue rotation
- Seeded row and column permutation
- Pseudo-random XOR masking
- Simple Harmonic Motion-based scrambling
- Hénon Map-based permutation
- Inverse transformations for image reconstruction

Notebook: `model_2_shm_golden_ratio_henon.ipynb`

## Experimental Analysis

- Shannon entropy
- Peak Signal-to-Noise Ratio (PSNR)
- Histogram distribution and uniformity
- Pixel-change and intensity-difference measurements
- Visual comparison of original, encrypted and reconstructed images

## Technology Stack

- Python
- NumPy
- OpenCV
- Matplotlib
- Scikit-image
- Jupyter Notebook

## Installation

```bash
pip install -r requirements.txt
```

## Usage

```bash
jupyter notebook
```

Open either model's notebook and execute the cells sequentially.

## Limitations and Future Work

- Fixed demonstration seeds and mathematical parameters.
- Potential reconstruction differences due to color-space conversion.
- Standardized differential NPCR and UACI testing.
- Improved scrambling and cryptographic key management.
- Further cryptanalysis and security validation.

This project is an academic prototype and is not intended for production cryptographic applications.

## Author

Atul Kumar  
B.Tech Computer Science and Engineering  
NIT Jamshedpur

GitHub: https://github.com/atulk3109