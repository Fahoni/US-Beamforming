# SonoMetrics

**Reproducible quantitative image-quality analysis for ultrasound research.**

SonoMetrics is a Python toolkit for measuring contrast and speckle characteristics in ultrasound images. It provides explicit region-of-interest (ROI) definitions, validated metric implementations, synthetic test data, and reproducible examples.

> **Research software, not a medical device.** SonoMetrics is intended for research and educational use. It is not validated for clinical diagnosis, treatment decisions, or patient management.

## Features

- Contrast-to-noise ratio (CNR) from user-defined target and background ROIs.
- Generalized CNR (gCNR), computed as one minus the overlap of normalized intensity distributions.
- Speckle SNR, with a clearly stated amplitude/envelope convention.
- Rectangular and circular ROI helpers with bounds checking.
- Basic B-mode log compression and robust display normalization.
- A simple, optional cyst-candidate detector for exploratory phantom analysis.
- Synthetic phantom generation for reproducible examples and tests.
- Optional visualization with Matplotlib.

## Installation

```bash
python -m pip install sonometrics
```

For the full feature set:

```bash
python -m pip install "sonometrics[all]"
```

For development:

```bash
git clone https://github.com/YOUR-USERNAME/sonometrics.git
cd sonometrics
python -m pip install -e ".[dev,all]"
pytest
```

## Quick start

```python
import numpy as np
from sonometrics import ROI, cnr, gcnr, speckle_snr

# Replace these arrays with linear envelope data or consistently
# represented B-mode data from your own experiment.
image = np.load("bmode_or_envelope.npy")

target = ROI.from_bounds(image.shape, x=80, y=70, width=24, height=24, label="target")
background = ROI.from_bounds(image.shape, x=35, y=70, width=24, height=24, label="background")

target_values = target.extract(image)
background_values = background.extract(image)

print("CNR:", cnr(target_values, background_values))
print("gCNR:", gcnr(target_values, background_values))
print("Background speckle SNR:", speckle_snr(background_values))
```

Use the same image representation and preprocessing for both ROIs. For physical interpretation, document whether data are RF, IQ, envelope magnitude, or log-compressed B-mode.

## Metric definitions

### CNR

SonoMetrics implements the common mean-difference definition:

\[
\mathrm{CNR} =
\frac{|\mu_t-\mu_b|}{\sqrt{\sigma_t^2+\sigma_b^2}}
\]

where \(t\) and \(b\) denote target and background samples. The population standard deviation (`ddof=0`) is used by default. This is one convention among several in the ultrasound literature; report the exact convention when publishing results.

### Generalized CNR

For normalized discrete histograms \(p_t\) and \(p_b\):

\[
\mathrm{gCNR}=1-\sum_i \min(p_t(i),p_b(i)).
\]

The result is in [0, 1]. Zero indicates complete histogram overlap; one indicates no overlap in the estimated distributions. The estimate depends on histogram binning and sample size. SonoMetrics uses a shared range and equal-width bins for both samples.

### Speckle SNR

For nonnegative envelope-amplitude samples:

\[
\mathrm{SNR}_{speckle} = \frac{\mathrm{mean}(A)}{\mathrm{std}(A)}.
\]

This is an amplitude-domain statistic and should not be confused with power SNR or an SNR measured after log compression. Fully developed Rayleigh speckle has a theoretical amplitude SNR near 1.91 under ideal assumptions.

## Cyst candidate detection

`detect_anechoic_candidates` is an exploratory image-processing baseline. It thresholds dark regions, filters connected components, and returns candidate bounding boxes and scores. It is **not** a validated cyst detector and does not replace manual annotation or task-specific validation. Performance depends on image scaling, gain, depth, clutter, and surrounding tissue.

## Reproducible example

```bash
python examples/phantom_metrics.py
```

The example creates a synthetic image with an anechoic inclusion, computes metrics on known ROIs, and optionally saves a figure.

## Data and privacy

SonoMetrics does not upload data or make network requests. Do not commit identifiable patient data, private datasets, or data you are not licensed to redistribute. Check institutional and dataset terms before sharing examples.

## Development

```bash
python -m pip install -e ".[dev,all]"
pytest --cov=sonometrics --cov-report=term-missing
ruff check .
```

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and open an issue before large API changes.

## Citation

If you use SonoMetrics in academic work, cite the release you used. A Zenodo DOI can be added after the repository is connected to Zenodo and a release has been archived. See [CITATION.cff](CITATION.cff).

## License

MIT. See [LICENSE](LICENSE).
