# Assignment 2: CT reconstruction

| Question | Notebook |
|---|---|
| 1. Radon transform | [radon_transform.ipynb](q1-radon-transform/radon_transform.ipynb) |
| 2. Filtered backprojection | [filtered_backprojection.ipynb](q2-filtered-backprojection/filtered_backprojection.ipynb) |
| 3. Incomplete data | [incomplete_data.ipynb](q3-incomplete-data/incomplete_data.ipynb) |
| 4. Algebraic reconstruction (ART) | [art.ipynb](q4-art/art.ipynb) |

The code for questions 2 and 4 was corrected after submission: the Shepp-Logan window in question 2, and the noise and step size in question 4. The results below are from the corrected code.

## Question 1: Radon transform

### Problem

A CT scanner measures integrals of the image along lines. Using the 128×128 Shepp-Logan phantom:

1. Write a function that integrates the image along the line at signed distance $t$ from the centre, whose normal makes angle $\theta$ with the x axis. Choose the step size $\Delta s$ and the interpolation method.
2. Use it to compute the Radon transform for $t = -90, -85, \dots, 90$ and $\theta = 0, 5, \dots, 175$ degrees.
3. Compare $\Delta s = 0.5, 1, 3$ pixels, including the profiles at 0 and 90 degrees.
4. Discuss how to choose $\Delta t$ and $\Delta\theta$ for a scanner, and the pixel grid and $\Delta s$ for ART.

### Solution

`myXrayIntegration` walks along the line, reads the image by bilinear interpolation, and sums the values times $\Delta s$:

$$x = t\cos\theta - s\sin\theta, \qquad y = t\sin\theta + s\cos\theta$$

`myXrayCTRadonTransform` calls it for every pair $(t, \theta)$.

### Results

- $\Delta s = 0.5$ gives the smoothest transform and $\Delta s = 3$ the roughest, because a coarse step skips over detail.
- **Scanner:** $\Delta t \approx 1$ pixel and $\Delta\theta \le 1°$. Finer sampling costs time, dose and computation, while coarser sampling causes streaks.
- **ART:** smaller pixels show more detail but add unknowns. $\Delta s \gg 1$ pixel makes the model inaccurate, $\Delta s \ll 1$ makes it slow, and about 1 pixel is a good balance.

![Radon transforms for three step sizes](q1-radon-transform/radon_transforms.png)

## Question 2: Filtered backprojection

### Problem

1. Compute the Radon transform of the phantom at $\theta = 0, 3, \dots, 177$ degrees. Implement the Ram-Lak, Shepp-Logan and cosine filters in the Fourier domain and compare them at cutoffs $L = \omega_{max}$ and $\omega_{max}/2$.
2. Blur the phantom with Gaussians of σ = 1 and σ = 5. Reconstruct the original (S0) and the blurred versions (S1, S5) with the Ram-Lak filter, and compare the errors.
3. Plot the error against $L$ for all three.

### Solution

`myFilter` multiplies the Fourier transform of each projection by $|\omega|$ times a window that is zero beyond $L$. The result is backprojected with scikit-image's `iradon`, with its own filter turned off. Each reconstruction is scaled to the peak of the reference before computing the error.

### Results

RRMSE for the unblurred phantom:

| Filter | $L = \omega_{max}$ | $L = \omega_{max}/2$ |
|---|---|---|
| Ram-Lak | **0.393** | 0.436 |
| Shepp-Logan | 0.396 | 0.438 |
| Cosine | 0.408 | 0.473 |

Shepp-Logan stays close to Ram-Lak because its window only falls to 0.64 at the cutoff. The cosine window falls to zero, so it smooths more. Halving the cutoff blurs the edges, and with Ram-Lak and Shepp-Logan the sharp cut also adds visible ringing.

RRMSE for the blurred phantoms, with the Ram-Lak filter:

| Image | RRMSE at $L = \omega_{max}$ |
|---|---|
| S0, no blur | 0.393 |
| S1, σ = 1 | 0.410 |
| S5, σ = 5 | 0.523 |

The error falls as $L$ grows and then levels off. S5 levels off earliest, since blurring has already removed its high frequencies.

![Filters and cutoffs](q2-filtered-backprojection/question_2_partA.png)
![Error against cutoff](q2-filtered-backprojection/question_2_partC.png)

## Question 3: Incomplete data

### Problem

Suppose the scanner covers only 150 degrees, with 151 angles from $\theta$ to $\theta + 150$. For a chest CT and a phantom, plot the reconstruction error for every starting angle from 0 to 180. Show the best reconstruction, and say which range of angles you would scan.

### Solution

For each starting angle, the notebook computes the projections, applies the ramp filter, backprojects, and measures the RRMSE. Images are scaled to [0, 1] and masked to a circle.

### Results

| Image | Best range | RRMSE | Worst RRMSE |
|---|---|---|---|
| Chest CT | 63° to 213° | 0.244 | 0.355 |
| Phantom | 13° to 163° | 0.254 | 0.324 |

The best range depends on the object. The angles left out should be those that see the least edge detail. The angles are relative to the image as loaded, which is transposed.

![Error against starting angle](q3-incomplete-data/rrmse_vs_theta.png)

## Question 4: Algebraic reconstruction (ART)

### Problem

Reconstruct the chest CT from 180 projections, one per degree, with noise of 5% of the data range. Build the projection model without a library Radon transform, start from a zero image, and allow different orderings of the rays. Plot the error against iterations for step lengths $\lambda = 0.1, 0.2, \dots, 1.0$.

### Solution

A ray is modelled as a strip, and its projection is the average of the pixels inside it. The pixels in each strip are found once and reused. `myART` goes through the rays in sequential or random order, and adds $\lambda$ times the mismatch to every pixel of the ray. This is the standard Kaczmarz step for a projection defined as an average. The noise uses a fixed random seed.

### Results

RRMSE with 5% noise, in sequential order:

| λ | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 0.8 | 0.9 | 1.0 |
|---|---|---|---|---|---|---|---|---|---|---|
| 5 iterations | **0.371** | 0.469 | 0.551 | 0.611 | 0.656 | 0.691 | 0.719 | 0.743 | 0.763 | 0.782 |
| 20 iterations | **0.571** | 0.667 | 0.697 | 0.708 | 0.712 | 0.713 | 0.714 | 0.715 | 0.716 | 0.717 |

- The best result is λ = 0.1 stopped after 3 iterations, with an RRMSE of 0.355.
- For λ up to about 0.6 the error falls at first and then rises, because later iterations fit the noise. Stopping early matters.
- A larger λ follows each noisy measurement more closely, so its result is worse.
- Without noise, λ = 0.1 keeps improving and reaches 0.251 after 20 iterations.

![ART convergence](q4-art/art_convergence.png)

The saved reconstructions, `art_reconstruction_lambda_*.png`, are all taken after 20 iterations, so they show more noise than the best result.
