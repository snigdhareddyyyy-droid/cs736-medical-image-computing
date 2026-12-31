# Assignment 3: Brain segmentation

| Question | Notebook |
|---|---|
| 1. Fuzzy c-means with bias field | [fcm_bias_field.ipynb](q1-fcm-bias-field/fcm_bias_field.ipynb) |
| 2. GMM-EM with an MRF prior | [gmm_em_mrf.ipynb](q2-gmm-em-mrf/gmm_em_mrf.ipynb) |

Both questions split a brain MRI into white matter, grey matter and cerebrospinal fluid, using only the pixels inside a given brain mask.

## Question 1: Fuzzy c-means with bias field

### Problem

The image has noise and a bias field, a smooth change in brightness across the scan. Segment it with a modified fuzzy c-means algorithm that estimates the bias field at the same time.

1. Choose the fuzziness $q > 1.5$ and a neighbourhood mask $w$ whose weights sum to 1. Start with a constant bias field.
2. In each iteration, find the optimal class means $c_k$, memberships $u_{nk}$ and bias field $b_n$.
3. Show the memberships, the bias field, the bias-removed image $A_n = \sum_k u_{nk} c_k$ and the residual $Y_n - A_n b_n$.
4. Is the solution unique? If not, propose and implement a fix.

### Solution

The objective is

$$J = \sum_k \sum_n u_{nk}^q \sum_i w_{in} (Y_i - b_n c_k)^2$$

Each of the three unknowns has a closed-form update when the others are fixed, so the algorithm cycles through them.

- **Settings:** $q = 1.6$ and a 9×9 Gaussian mask with σ = 0.9.
- **Starting point:** memberships from the 35th and 75th intensity percentiles, class means near the 5th, 40th and 80th percentiles, and $b = 1$.
- **Uniqueness:** the solution is not unique, because multiplying $b$ by a constant and dividing $c$ by it leaves $J$ unchanged. Rescaling $b$ to a mean of 1 inside the brain after every iteration removes this freedom.

### Results

| | Class 1 | Class 2 | Class 3 |
|---|---|---|---|
| Initial mean | 0.198 | 0.474 | 0.633 |
| Final mean | 0.276 | 0.485 | 0.558 |

The objective fell from 119.2 to 78.7.

![Segmentation, bias field, bias-removed image and residual](q1-fcm-bias-field/all_together.png)
![Objective against iteration](q1-fcm-bias-field/obj_vs_it.png)

## Question 2: GMM-EM with an MRF prior

### Problem

Segment a second brain image by modelling intensities as a mixture of three Gaussians and fitting it with expectation maximisation (EM). Put a Markov random field prior on the labels, with strength β, so that neighbouring pixels prefer the same label.

1. In each iteration, update the memberships, means and standard deviations.
2. Update all labels at once with a modified iterated conditional modes (ICM) step, making sure the posterior probability increases.
3. Choose β, and compare with β = 0, which means no prior.

### Solution

K-means on the brain intensities gives the starting labels, means, standard deviations and class weights. Each of the 20 iterations runs one EM update and then one ICM update, which gives every pixel the label that maximises

$$\log P(y_n \mid k) + \beta \cdot (\text{number of the 4 neighbours with label } k)$$

The log posterior is computed before and after each ICM update.

### Results

β was tried at 0.3, 0.5, 0.8, 1.0, 1.2 and 1.5, and **β = 0.5** was chosen. Lower values leave the labels noisy, while higher ones lose fine structure. For β up to 0.5 the posterior rose at every ICM step. From 0.8 upwards it sometimes fell, because all labels change at once. The code prints a warning when that happens.

With β = 0.5:

![Segmentation with the prior](q2-gmm-em-mrf/membership_beta_0.5.png)

With β = 0:

![Segmentation without the prior](q2-gmm-em-mrf/membership_beta_0.png)
