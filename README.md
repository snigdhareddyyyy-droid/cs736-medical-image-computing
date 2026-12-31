# CS 736 Medical Image Computing

My solutions to the assignments of CS 736, Medical Image Computing (Spring 2026). Everything is in Python notebooks, and the algorithms are written with NumPy rather than called from an imaging library.

| Assignment | Topic | Main methods |
|---|---|---|
| [1. Image denoising](assignment1-image-denoising) | Denoising MRI, microscopy and CT images | MAP estimation, Markov random field priors, dictionary learning |
| [2. CT reconstruction](assignment2-ct-reconstruction) | Recovering an image from X-ray projections | Radon transform, filtered backprojection, ART |
| [3. Brain segmentation](assignment3-brain-segmentation) | Splitting brain MRI into three tissue types | Fuzzy c-means with bias field, GMM-EM with an MRF prior |
| [4. Shape analysis](assignment4-shape-analysis) | Average shapes and how shapes vary | Procrustes alignment, PCA, robust mean, kernel PCA |

Each folder has a README with the problem statement, the approach and the results for every question. The problem statements are in my own words.

![Phantom MRI denoised with three priors](assignment1-image-denoising/q1-phantom-mri/denoised_images.png)

## Running the notebooks

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

The notebooks load files as `data/...`, so run them with the **assignment folder** as the working directory. In VS Code, set `jupyter.notebookFileRoot` to that folder.

## Error measure

Several questions report the relative root-mean-squared error between a reference image $A$ and an estimate $B$. Lower is better.

$$\text{RRMSE}(A,B) = \sqrt{\sum_p (A_p - B_p)^2} \Big/ \sqrt{\sum_p A_p^2}$$

## Credits

The assignments were done in pairs. The course was taught by Prof. Suyash P. Awate, and the datasets in the `data` folders were provided by the course.
