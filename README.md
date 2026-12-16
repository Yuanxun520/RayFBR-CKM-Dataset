# RayFBR-CKM Dataset

This data-only package accompanies **RayFBR-CKM: Fast Channel Knowledge Map Construction via Environment-Assisted Ray Tracing and Bounded Residual Refinement**. It contains the simulated pairs of low- and high-fidelity channel knowledge maps (CKMs) used in the final manuscript and the data for its simulation extensions. No source code, pretrained weights, or model predictions are included.

**Status:** private release candidate. See [DATA_RIGHTS.md](DATA_RIGHTS.md) before redistributing files. This snapshot has no assigned dataset DOI.

## Download the data

The arrays, meshes, and scene metadata are supplied as ZIP assets in the [v1.0.0 release](../../releases/tag/v1.0.0), not in Git history. Download the assets you need and extract them into the root of this checkout without flattening their paths. The resulting directories start with simulation/. The main benchmark for the relevant city also supplies the shared geometry and references used by the extensions.

| Release asset | Contents | Compressed bytes |
| --- | --- | ---: |
| main-28ghz-xuzhou.zip | Xuzhou 28 GHz main benchmark | 1,088,137,923 |
| main-28ghz-nanjing.zip | Nanjing 28 GHz main benchmark | 110,067,165 |
| main-comparison-baseline-priors.zip | Separate priors used for the main-comparison baselines | 380,595,667 |
| ray-budget.zip | Four ray budgets in both cities | 154,343,087 |
| cross-band.zip | Xuzhou cross-band pairs | 290,771,470 |
| geometry-robustness-xuzhou.zip | Xuzhou geometry perturbations | 917,285,730 |
| geometry-robustness-nanjing.zip | Nanjing geometry perturbations | 612,119,078 |

Verify the ZIP downloads against [ASSET_SHA256SUMS.txt](ASSET_SHA256SUMS.txt). To recover the byte-for-byte local package for the per-file SHA256SUMS.txt, restore README.md from README.local-package.md after extraction.

## Recommended entry point

Start with [manifest.csv](manifest.csv) and [simulation_splits.json](metadata/simulation_splits.json). Each manifest row points to a NumPy .npz archive, its reference, and the shared geometry where applicable. All paths are relative to this folder. Preserve the leading zeros in frame IDs; the scene key is the **city plus frame ID**. Open .npz files as non-pickled NumPy arrays. [DATA_DICTIONARY.md](DATA_DICTIONARY.md) gives array names, dimensions and units; [experiments.json](metadata/experiments.json) records the experiment-specific selections. [SHA256SUMS.txt](SHA256SUMS.txt) contains the relative paths and SHA-256 hashes of the package files.

## What is included

| Subset | Coverage | Data |
| --- | --- | --- |
| Main benchmark, 28 GHz | 100 Xuzhou + 10 Nanjing scenes, both antenna configurations | Simulated reference CKMs, six-channel inputs, geometry, and the eight-beam codebook |
| Main-comparison baseline priors | Same scenes and antenna configurations | The archived separate-reflection/diffraction priors used by the main-comparison baselines; distinct from the 1M-ray RayFBR-CKM inputs |
| Ray sampling budget | Both cities' test scenes, both antenna configurations, 10⁴/10⁵/10⁶/10⁷ rays | 200 normalized coarse CKMs and links to their main-benchmark references. The experiment archive does not contain raw per-budget multipath tensors |
| Cross-band generalization | 15 Xuzhou test scenes, both antenna configurations, 868 MHz and 5.9 GHz | 60 pairs of frequency-matched coarse inputs and high-fidelity reference CKMs |
| Geometry robustness | 15 Xuzhou + 10 Nanjing test scenes, 28 GHz multi-antenna | 675 clean/perturbed RT input cases and 375 corrupted LoS masks, evaluated against the clean references |

The beam-profile, Top-K beam preselection and ablation experiments reuse the 28 GHz benchmark rather than adding independent datasets. The benchmark consists of 256 m × 256 m windows on a 1 m grid with one transmitter per scene. A single-antenna frame contains one map; a multi-antenna frame contains eight transmit-beam maps on the same receive grid. Each simulated reference solve uses the Sionna RT 100-million-samples-per-transmitter setting; the multi-antenna references use a separate solve for each beam. Reference propagation includes direct, specularly reflected and diffracted paths, with no diffuse reflection or refraction. The six-channel model uses no sparse received-power observations.

### Frozen splits

- **Xuzhou:** 70 training, 15 validation, and 15 test scenes, with the same split for both antenna configurations.
- **Nanjing:** all 10 scenes are zero-shot tests, using weights selected in Xuzhou. No Nanjing scenes belong to a training, fine-tuning, or validation split in this package.

Historical five-fold Nanjing adaptation, exploratory resolutions and budgets, additional cities/bands outside the final paper's scope, diffuse-reflection trials, external measured datasets, private drive-test data, and third-party satellite imagery are not included.

## Evaluation conventions

For the simulated benchmark, pool over the original outdoor mask and all beams in the relevant test split. MSE uses the normalized path-gain values; RMSE is its square root; NMSE is the total squared error divided by the reference energy over the same cells; PSNR is −10 log10(MSE) for unit peak. The cross-band evaluation uses the same Xuzhou test IDs and 28 GHz-trained weights. At 868 MHz, the archived simulation extrapolates the concrete material model; this subset is simulated, not measured.

## Citation

Please cite the accompanying RayFBR-CKM manuscript and the upstream sources relevant to the subset used. See [CITATION.bib](CITATION.bib) and [DATA_RIGHTS.md](DATA_RIGHTS.md).
