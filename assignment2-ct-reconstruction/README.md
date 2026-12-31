# Assignment 2: CT reconstruction

| Question | Notebook |
|---|---|
| 1. Radon transform | [radon_transform.ipynb](q1-radon-transform/radon_transform.ipynb) |
| 2. Filtered backprojection | [filtered_backprojection.ipynb](q2-filtered-backprojection/filtered_backprojection.ipynb) |
| 3. Incomplete data | [incomplete_data.ipynb](q3-incomplete-data/incomplete_data.ipynb) |
| 4. Algebraic reconstruction (ART) | [art.ipynb](q4-art/art.ipynb) |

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

Halving the cutoff or using the cosine window gives a smoother image with blurrier edges.

| Image | RRMSE at $L = \omega_{max}$ |
|---|---|
| S0, no blur | 0.393 |
| S1, σ = 1 | 0.410 |
| S5, σ = 5 | 0.523 |

The error falls as $L$ grows and then levels off. S5 levels off earliest, since blurring has already removed its high frequencies.

![Filters and cutoffs](q2-filtered-backprojection/question_2_partA.png)
![Error against cutoff](q2-filtered-backprojection/question_2_partC.png)

### Known issue

The Shepp-Logan window has an extra factor of π inside `np.sinc`, so it falls too quickly and turns negative near the cutoff. Its images are therefore smoother than the true filter would give.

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

A ray is modelled as a strip, and its projection is the average of the pixels inside it. The pixels in each strip are found once and reused. `myART` goes through the rays in sequential or random order, and corrects the pixels of each ray by $\lambda$ times the mismatch, divided by the number of pixels in the strip.

### Results

RRMSE after 20 iterations, in sequential order:

| λ | 0.1 | 0.2 | 0.3 | 0.4 | 0.5 | 0.6 | 0.7 | 0.8 | 0.9 | 1.0 |
|---|---|---|---|---|---|---|---|---|---|---|
| RRMSE | 0.881 | 0.798 | 0.737 | 0.690 | 0.653 | 0.623 | 0.597 | 0.576 | 0.557 | **0.540** |

A larger λ converges faster, and the error is still falling after 20 iterations.

![ART convergence](q4-art/art_convergence.png)

### Known issues

- The line that adds the 5% noise is commented out, so these results are for noise-free projections.
- The update divides by the strip's pixel count once more than the standard Kaczmarz step for this model, so the steps are very small. This is why convergence is slow.
