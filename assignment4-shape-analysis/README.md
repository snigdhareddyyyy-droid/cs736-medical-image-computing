# Assignment 4: Shape analysis

| Question | Notebook |
|---|---|
| 1. Hand shapes | [hand_shapes.ipynb](q1-hand-shapes/hand_shapes.ipynb) |
| 2. Cardiac shapes | [cardiac_shapes.ipynb](q2-cardiac-shapes/cardiac_shapes.ipynb) |
| 3. Robust shape mean | [robust_mean.ipynb](q3-robust-mean/robust_mean.ipynb) |
| 4. Kernel PCA | [kernel_pca.ipynb](q4-kernel-pca/kernel_pca.ipynb) |

## Question 1: Hand shapes

### Problem

The dataset has 40 hand outlines of 56 points each. Find the mean shape and the main ways the shapes vary, using two alignment methods:

- **Code1:** first remove position and size from each shape, then solve for the rotation only. The mean built on it is called Code11.
- **Code2:** solve for scale, translation and rotation together, as in Cootes et al. (1995). The mean built on it is called Code22.

For both, show the mean with all aligned shapes, the variance along the top three modes, and the shapes 2 to 3 standard deviations either side of the mean.

### Solution

- **Code1** centres each shape, scales it to unit norm, and finds the best rotation from an SVD, correcting for reflections.
- **Code2** solves a linear least-squares problem for the translation and for $a = s\cos\theta$, $b = s\sin\theta$.
- **Mean:** align every shape to the current mean, average, normalise, and repeat until the mean stops changing.
- **Modes:** eigenvectors of the covariance of the aligned shapes, drawn as $\mu \pm 3\sqrt{\lambda_i}\,v_i$.

### Results

| Variance | Mode 1 | Mode 2 | Mode 3 |
|---|---|---|---|
| Code11 | 0.01520 | 0.00404 | 0.00184 |
| Code22 | 0.01455 | 0.00392 | 0.00180 |

The two methods agree closely. The first mode is mainly how far the fingers are spread.

![Mean and aligned hands](q1-hand-shapes/Mean_aligned_code11.png)
![First mode of variation](q1-hand-shapes/code11_e1.png)

## Question 2: Cardiac shapes

### Problem

The dataset has 150 segmentation images of a ring-shaped part of the heart. Turn each image into a set of points on the inner and outer boundaries, then repeat the analysis of question 1.

### Solution

1. Threshold the image and take its two longest contours as the inner and outer boundaries.
2. Resample each to a fixed number of evenly spaced points, 128 in total.
3. Give every contour the same direction and start it at its topmost point, so that points correspond between images.

### Results

| Variance | Mode 1 | Mode 2 | Mode 3 |
|---|---|---|---|
| Code11 | 0.00439 | 0.00133 | 0.00101 |
| Code22 | 0.00430 | 0.00132 | 0.00100 |

The short line joining the two rings in the plots only connects the last outer point to the first inner one.

![Mean and aligned rings](q2-cardiac-shapes/mean_code11.png)
![First mode of variation](q2-cardiac-shapes/code11_e1.png)

## Question 3: Robust shape mean

### Problem

The dataset has 357 ellipse-like shapes of 32 points, some of them outliers. Using the Procrustes distance $d_P$, estimate the mean shape in two ways, and show each with the aligned shapes:

- (a) minimise the sum of squared distances, $\sum_i d_P(X_i, M)^2$
- (b) minimise the sum of distances, $\sum_i d_P(X_i, M)$, which is less affected by outliers

### Solution

- (a) Align all shapes to the mean, average, normalise, and repeat.
- (b) Start from the result of (a) and repeat with a weighted average, where each shape's weight is 1 over its distance to the mean (Weiszfeld's method). Outliers get small weights.

### Results

| Estimate | Sum of squared distances | Sum of distances |
|---|---|---|
| (a) Squared distances | **28.06** | 78.46 |
| (b) Distances | 29.10 | **75.81** |

Each estimate is best on the measure it minimises. The robust mean is also a cleaner ellipse, while outliers distort the other one.

| (a) Squared distances | (b) Distances |
|---|---|
| ![Mean from squared distances](q3-robust-mean/q3_12_mean_aligned.png) | ![Robust mean](q3-robust-mean/q3_11_mean_aligned.png) |

## Question 4: Kernel PCA

### Problem

Work directly on the cardiac segmentation images, resized to 64×64.

1. Run PCA and show the eigenvalues, the mean image and the first two modes.
2. Run kernel PCA with a Gaussian kernel. Show the eigenvalues and the pre-image of the mean, which is the image that the kernel maps closest to the mean in feature space.
3. Repair a second set of 150 distorted segmentations by projecting them onto the first three modes of PCA and of kernel PCA.

### Solution

- **PCA** uses an SVD of the centred images.
- **Kernel PCA** uses the eigenvectors of the centred kernel matrix. The kernel width comes from the median distance between images, which gives σ = 10.33.
- **Pre-images** come from a fixed-point iteration that repeatedly takes a weighted average of the training images. For the distorted images it starts from the nearest training image in the projected space.

### Results

- PCA: [eigenvalues](q4-kernel-pca/figures/pca/eigenspectrum.png), [mean](q4-kernel-pca/figures/pca/mean.png), and the modes in [figures/pca](q4-kernel-pca/figures/pca)
- Kernel PCA: [eigenvalues](q4-kernel-pca/figures/kpca/eigenspectrum.png) and [pre-image of the mean](q4-kernel-pca/figures/kpca/preimage_mean.png)
- All 150 distorted images beside their repaired versions: [PCA](q4-kernel-pca/pca_recon_report.pdf) and [kernel PCA](q4-kernel-pca/kpca_recon_report.pdf)
