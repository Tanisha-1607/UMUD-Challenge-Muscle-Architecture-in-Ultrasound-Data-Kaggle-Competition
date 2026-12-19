# UMUD Challenge: Muscle Architecture in Ultrasound Data

> **Repository status:** the supplied notebooks describe a four-stage ultrasound image analysis pipeline. The competition data, generated model weights, helper modules, and outputs are not included in this repository mirror. The two submission notebooks show generated CSV checks, but no competition leaderboard score is documented here.

This repository documents a project for the [UMUD Challenge: Muscle Architecture in Ultrasound Data](https://www.kaggle.com/competitions/umud-challenge-muscle-architecture-in-ultrasound-data). For each test image, the pipeline predicts pennation angle (`pa_deg`), fascicle length (`fl_mm`), and muscle thickness (`mt_mm`) from ultrasound images and segmentation masks.

## Repository contents

The supplied notebooks form this workflow:

1. `data-audit-exploratory-analysis.ipynb` — exploratory data audit.
2. `01-preprocessing.ipynb` and `01-preprocessing-2.ipynb` — preprocessing, duplicate removal, and test-image scale estimation.
3. `aponeuroses-u-net.ipynb` and `02-aponeurosis-unet.ipynb` — aponeurosis segmentation experiments.
4. `fascicles-u-net.ipynb` and `fascicle-u-net-2.ipynb` — fascicle segmentation models.
5. `submission-notebook.ipynb` and `submission-2.ipynb` — geometric measurements, cleanup, and submission CSV generation.

Suggested repository layout:

```text
.
├── README.md
├── notebooks/              # The nine supplied notebooks
├── src/                    # Extracted shared preprocessing/model code, if maintained
├── configs/                # Reproducible experiment settings
├── docs/                   # Report, presentation, and citations
└── requirements.txt        # Pinned dependencies
```

The notebooks are numbered by pipeline stage; preserve this order when running them. They use Kaggle paths and expect prior notebook outputs, helper files, and model artifacts to be attached as Kaggle inputs or written to the working directory.

## Methodology

### Data and preprocessing

The notebooks report 1,048 aponeurosis image/mask pairs, 2,761 fascicle pairs, and 309 test images. Duplicate image pixels are removed before training/validation arrays are written: the preprocessing notebook outputs report 20 aponeurosis duplicates and 715 fascicle duplicates removed. Inputs are prepared as 384 × 640 images. One preprocessing version converts to grayscale, crops the field of view, applies a 3×3 median filter and CLAHE, then resizes; the other uses a dark-border crop and ImageNet-style three-channel normalization. These are materially different pipelines, so the README cannot claim a single canonical version until the exact preprocessing notebook used by the final submission is identified.

The scale-estimation code handles multiple ultrasound device layouts and uses known machine-specific rules and ruler readings to convert pixels to physical units. The first preprocessing notebook cites the public Kaggle notebook “UMUD Quick and Dirty” by AmbrosM for some layout rules; cite/link the exact notebook version in the final repository.

### Segmentation and measurements

The training notebooks fit U-Net segmentation models to aponeurosis and fascicle masks. They compare encoder/model settings and select thresholds from validation Dice. The fascicle notebook trains ResNet34 and ResNeXt50 encoder variants and averages their probability maps. The aponeurosis experiment notebook compares MobileNetV2 and ResNeXt50 variants; notebook outputs describe ResNeXt50 as the selected model in that experiment.

The submission notebooks convert predicted masks into measurements. They fit lines to aponeurosis inner edges, calculate muscle thickness at multiple horizontal positions, and use PCA on elongated fascicle components to estimate pennation angle and fascicle length. They also correct for device-dependent horizontal stretch, reject failed measurements, fill missing values, and constrain predictions to host value ranges.

### Reconciliation notes and known inconsistencies

The supplied notebooks are two evolving versions of the same staged workflow, not one fully consistent run:

- `01-preprocessing.ipynb` describes median filtering and CLAHE, whereas `01-preprocessing-2.ipynb` describes dark-border cropping and ImageNet normalization. Their reported fascicle duplicate counts are both 715, but mask pixel percentages differ.
- The aponeurosis experiment notebooks and the two final submission notebooks use different model selections/thresholds. One submission averages one aponeurosis model and two fascicle models; the other uses a single ResNeXt50 model for each task.
- The first submission notebook smooths near-duplicate five-frame clips using within-clip medians; the second submission notebook explicitly omits clip smoothing.
- Both final notebooks report 309 output rows with no missing CSV values. These are notebook integrity checks, not a competition score.
- The notebooks document candidate methods and training histories, but the final report and presentation were not supplied here, and no Kaggle leaderboard result was available for cross-checking. Do not describe validation Dice as the competition score.

For publication, identify which notebook versions generated the submitted Kaggle run and attach the matching report/presentation and leaderboard result. Keep unresolved differences explicit.

## Results

The final notebooks report CSV generation for 309 test images with no missing values. They do not establish a leaderboard score in the inspected outputs. Add the official metric and public/private leaderboard result only with a verifiable Kaggle submission link or screenshot, and keep it separate from segmentation validation metrics.

| Evaluation | Metric | Result | Evidence |
|---|---|---:|---|
| Segmentation validation | Dice / validation loss | See model comparison outputs in training notebooks | Notebook output; specify chosen run and split when publishing |
| Competition leaderboard | Competition score | Not verified from supplied notebooks | Add Kaggle submission/result URL |

## Setup and reproduction

The notebooks target Kaggle Notebook environments and expect the competition data to be attached. The generated artifacts include `prep.py`, preprocessed arrays, scale tables, model weights/configuration, and submission CSVs; they are outputs, not all committed source files. Exact dependency versions and Kaggle accelerator settings should be recorded before claiming reproducibility.

1. Obtain access to the [Kaggle competition](https://www.kaggle.com/competitions/umud-challenge-muscle-architecture-in-ultrasound-data) and accept its rules.
2. Add the competition data as a Kaggle notebook input.
3. Run the chosen preprocessing notebook, then the matching aponeurosis and fascicle training notebooks.
4. Attach the generated helper files and weights to the submission notebook, or preserve them in the Kaggle working directory as its file lookup expects.
5. Run the corresponding submission notebook and submit its generated `submission.csv` through Kaggle.

The notebooks import packages including NumPy, pandas, OpenCV, SciPy, Matplotlib, PyTorch, and model/segmentation libraries. Create a pinned dependency file from the actual Kaggle environment before offering a local setup command; versions were not consistently documented in the supplied notebooks.

## Data and model artifacts

- **Competition data:** Not included. Download through Kaggle and follow its access and redistribution terms. Do not commit raw images or masks unless the competition terms permit it.
- **Generated arrays, helper files, and model weights:** The notebooks write files such as `prep.py`, `apo_x.npy`, `fasc_x.npy`, model `.pt` files, configs, and CSVs. These artifacts are absent from the provided project directory; reproduce them by running the notebooks or provide a documented, authorized artifact location.
- **Submission file:** `submission.csv` is generated by the final notebook and is not bundled here.
- **Environment:** Kaggle GPU use is reported in training output; record exact accelerator, package versions, random seeds, and split when reproducing results.

## Contributors

Add contributor names and profile links after checking the project report and Kaggle notebook ownership. Those attribution documents were not included with the notebooks supplied here.

## Acknowledgements

We acknowledge the UMUD Challenge organizers, the authors and contributors of the datasets made available for the challenge, and AmbrosM’s public “UMUD Quick and Dirty” Kaggle notebook, which the preprocessing notebook cites for some device-layout scale rules. Add dataset-specific acknowledgements and citations required by the competition.

## References

- [UMUD Challenge: Muscle Architecture in Ultrasound Data — Kaggle competition](https://www.kaggle.com/competitions/umud-challenge-muscle-architecture-in-ultrasound-data)
- [Universal Musculoskeletal Ultrasonography Database (UMUD) article](https://doi.org/10.1186/s12880-026-02170-0) *(verify DOI/title against the article PDF before publication)*
- AmbrosM, “UMUD Quick and Dirty” — public Kaggle notebook cited by the preprocessing notebook. Add the exact notebook URL/version.
- Add citations for the encoder architectures and segmentation libraries actually used, with exact versions where relevant. Background papers in the mirror include U-Net, PReLU, ResNeXt, and MobileNetV2; only cite those used by the final run.

## License

Choose a license for original code and documentation after checking competition data terms and third-party code/assets. A repository license does not grant rights to redistribute competition data or trained artifacts derived from restricted data.


## Licensing

Original code and documentation in this repository are released under the MIT License; see [`LICENSE`](LICENSE). This license applies only to material authored for this repository. The Kaggle competition dataset is identified as CC BY-NC-SA 4.0 on its [data page](https://www.kaggle.com/competitions/umud-challenge-muscle-architecture-in-ultrasound-data/data), and is not included here. Dataset terms, competition rules, pretrained weights, copied third-party code, and generated artifacts may have separate conditions. Review [`DATA_AND_THIRD_PARTY_NOTICES.md`](DATA_AND_THIRD_PARTY_NOTICES.md) before redistributing any such material.
