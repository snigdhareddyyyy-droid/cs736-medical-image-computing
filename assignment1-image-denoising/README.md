# Assignment 1: Image denoising

| Question | Notebook |
|---|---|
| 1. Phantom MRI | [phantom_mri.ipynb](q1-phantom-mri/phantom_mri.ipynb) |
| 2. Brain MRI | [brain_mri.ipynb](q2-brain-mri/brain_mri.ipynb) |
| 3. RGB microscopy | [rgb_microscopy.ipynb](q3-rgb-microscopy/rgb_microscopy.ipynb) |
| 4. Dictionary learning on chest CT | [dictionary_learning.ipynb](q4-dictionary-learning/dictionary_learning.ipynb) |

The notebooks for questions 1 to 3 save figures to `outputs/`. Create the folders first, from this directory: `mkdir -p outputs/Q1 outputs/Q2 outputs/Q3`.

## Question 1: Phantom MRI

### Problem

Given a noisy image and its noiseless original, denoise the noisy one by maximum-a-posteriori (MAP) estimation. Use a Markov random field prior in which each pixel interacts with its 4 neighbours, wrapping around at the borders. A weight $\alpha \in [0,1]$ balances the prior ($\alpha$) against the likelihood ($1-\alpha$).

Compare three penalties on the difference $u$ between neighbouring pixels:

- **Quadratic:** $g_1(u) = |u|^2$
- **Huber:** $g_2(u) = \tfrac12|u|^2$ if $|u| \le \gamma$, otherwise $\gamma|u| - \tfrac12\gamma^2$
- **Discontinuity-adaptive:** $g_3(u) = \gamma|u| - \gamma^2\log(1 + |u|/\gamma)$

Optimise by gradient ascent with a dynamic step size, so that the log posterior rises at every iteration. Tune $\alpha$ and $\gamma$ for the lowest RRMSE, and check the choice by moving each parameter by ±20%.

### Solution

With a Gaussian noise model, the function to maximise is

$$-(1-\alpha)\sum_i (y_i - x_i)^2 - \alpha \sum_i \sum_{j \in N(i)} g(x_i - x_j)$$

Starting from the noisy image, each iteration halves the step until the objective improves enough (Armijo backtracking). The next iteration starts from a slightly larger step. Parameters come from a coarse grid search followed by a finer one.

### Results

| Image | α | γ | RRMSE |
|---|---|---|---|
| Noisy input | | | 0.2986 |
| Quadratic | 0.0675 | | 0.2806 |
| Huber | 0.9749 | 0.0015 | **0.2377** |
| Discontinuity-adaptive | 0.9892 | 0.0006 | **0.2376** |

The quadratic prior blurs edges because its penalty grows quickly with the difference. The other two penalise large differences less, so edges survive while flat regions are smoothed. The figure is from the first search, before the final tuning, so its errors are slightly higher than the table's.

![Denoised phantom](q1-phantom-mri/denoised_images.png)
![Objective against iteration](q1-phantom-mri/objective_plots.png)

## Question 2: Brain MRI

### Problem

Repeat question 1 on a slice of a brain MRI.

### Results

The method is the same as in question 1.

| Image | α | γ | RRMSE |
|---|---|---|---|
| Noisy input | | | 0.1424 |
| Quadratic | 0.0675 | | 0.1206 |
| Huber | 0.9325 | 0.0020 | 0.1139 |
| Discontinuity-adaptive | 0.9325 | 0.0020 | **0.1138** |

![Denoised brain MRI](q2-brain-mri/denoised_images.png)

## Question 3: RGB microscopy

### Problem

Denoise a colour microscopy image, where each pixel is a vector of three values. Compare three penalties on the vector difference between neighbours: (A) the squared L2 norm, (B) the L2 norm, and (C) the L1 norm with Huber smoothing. Explain which of them preserve edges.

### Solution

The optimiser is the same as before, applied to RGB vectors. Prior B treats the three channels together, while prior C applies the Huber function to each channel separately.

### Results

| Image | α | γ | RRMSE |
|---|---|---|---|
| Noisy input | | | 0.1888 |
| A: squared L2 | 0.4289 | | 0.1700 |
| B: L2 | 0.9612 | | **0.1688** |
| C: Huber L1 | 0.7556 | 9.2857 | 0.1701 |

Prior B preserves edges best because its penalty grows only linearly with the difference. Prior C can do the same when γ is small. At the tuned γ of 9.29 it is mostly in its quadratic range, which fits its error being so close to prior A's.

The parameter search takes a while, so the call to it is commented out in the notebook. The last cell instead runs three fixed settings: A with α = 0.2, B with α = 0.9, and C with α = 0.9 and γ = 1. The parameter values that cell prints, and the titles in `denoised_images2.png`, are not the ones it ran.

![Denoised microscopy image](q3-rgb-microscopy/denoised_images_rgb.png)

## Question 4: Dictionary learning on chest CT

### Problem

Learn a dictionary $D$ of 64 atoms for 8×8 patches of a chest CT image, with every atom satisfying $\lVert d_k \rVert_2 \le 1$:

$$\min_{D,\,r} \sum_i \lVert x_i - D r_i \rVert_2^2 + \lambda \lVert r_i \rVert_p^p$$

1. Use the same algorithm for every $p$, and learn only from patches with enough variance.
2. Compare $p = 2, 1.6, 1.2, 0.8$: the objective, the atoms and the histogram of coefficients.
3. Add Gaussian noise with a standard deviation of 10% of the intensity range, then denoise the whole image with the $p = 0.8$ dictionary.

### Solution

- **Patches:** the 5,000 with the highest variance, since flat patches carry little structure.
- **Learning:** gradient steps on the coefficients and then on the dictionary, scaling any atom longer than 1 back to unit length.
- **Denoising:** with the dictionary fixed, find coefficients for every overlapping patch of the noisy image, rebuild the patches, and average them where they overlap.

### Results

As $p$ falls, the coefficients gather in a sharper peak at zero, so the representation is sparser. The learning objective drops quickly and then oscillates before settling, because the step size is fixed. The denoising objective falls smoothly.

![Learning objective and coefficient histograms](q4-dictionary-learning/q4_image1.png)
![Original, noisy and denoised CT](q4-dictionary-learning/q4_image3.png)
