# Image Restoration and Blind Deblurring

Course project for *Digital Image Processing* (13E044DOS), School of Electrical Engineering, University of Belgrade, 2026/27.

The project covers Gaussian filtering in the spatial and frequency domains, Wiener restoration of a blurred photo, automatic noise estimation, and blind deblurring with the dark channel prior.

Full report (in Serbian): [izvestaj.pdf](izvestaj.pdf)

![Blind deblurring result](slike/z4_test.png)

*Top: sharp, blurred, restored with and without the dark channel. Bottom: restored with the true kernel, then the true and estimated kernels.*

## What is inside

**1. Spatial vs. frequency filtering.** Derives the relation σ_F = N / (2π σ_S) and checks it numerically (error around 10⁻⁹). On a 256 × 1024 image, the frequency domain becomes faster at about σ_S = 19.

**2. Restoring a blurred photo.** The blur is estimated from the edges of a license plate (σ ≈ 1.5) and removed with a Wiener filter, with compensation for the dark image borders.

![License plate before and after](slike/z2_tablica.png)

**3. Noise variance estimation.** The variance is read from the peak of the histogram of local variances, with automatic window size. For variances from 0.002 to 0.02 the error is at most 1 % of the actual noise in the image.

**4. Blind deblurring.** Implementation of Pan et al. (CVPR 2016): the image and the blur kernel are estimated in turns, from coarse to fine resolution.

## Blind deblurring results

PSNR in dB, images blurred with a known 21 × 21 motion kernel:

| | Motorbikes | Text |
|---|---|---|
| Blurred | 18.80 | 12.89 |
| Restored, with dark channel | **26.46** | **20.97** |
| Restored, without dark channel | 24.78 | 16.22 |
| Restored with the true kernel | 28.49 | 23.98 |

The dark channel helps most on text. On photos the benefit depends on the image: on a third test photo the result was better without it (27.44 dB vs. 26.38 dB).

## Running the notebook

```
pip install numpy scipy scikit-image matplotlib jupyter
jupyter notebook domaci2.ipynb
```

The course images (`square_256x256.tif`, `square_256x1024.tif`, `road_blur.png`, `lena.tif`) are not included. The notebook reads them from the folder set in the variable `dir` in the first code cell. `motori.png` and `tekst.png` must be next to the notebook.

## Limitations

- The blur is assumed to be the same over the whole image.
- Blind deblurring uses the DFT, so it assumes a periodic image.
- The kernel size has to be given in advance.

## Sources

- J. Pan, D. Sun, H. Pfister, M.-H. Yang, *Blind Image Deblurring Using Dark Channel Prior*, CVPR 2016.
- The pyramid factor √2 and the decrease of λ and μ follow the public implementation [anilcogalan/image_deblurring](https://github.com/anilcogalan/image_deblurring).
- `lpfilter` and the basic Wiener filter come from the course lab exercises.
- The motorbike photo is from the Kodak test image set.
- Claude (an AI assistant) was used for help with the code, the experiments and the report.
