# Data and third-party notices

## UMUD competition data

The Kaggle competition data page identifies the competition dataset as **CC BY-NC-SA 4.0**. The images, masks, annotations, and other competition-provided materials are not included in this repository. Obtain them through the [competition page](https://www.kaggle.com/competitions/umud-challenge-muscle-architecture-in-ultrasound-data), review and accept its current rules, and follow the dataset license and any competition-specific terms.

The MIT license in `LICENSE` applies only to original repository code and documentation. It does not relicense competition data, third-party works, or outputs whose distribution is governed by separate terms. Do not upload competition images, masks, or derived artifacts until their distribution is confirmed to be permitted by the applicable terms. In particular, check the competition's rules before publishing trained weights produced from its data; this notice does not make a legal determination about whether any particular model artifact is a derivative.

## Third-party software and materials

The notebooks use third-party Python packages and pretrained encoder implementations/weights. Their licenses remain applicable. Before redistributing copied source, model weights, or other bundled assets, record their source, version, and license here or in a dedicated `THIRD_PARTY_NOTICES.md`, and verify that redistribution is allowed. Installing a package as a dependency does not transfer its license to this repository.

The preprocessing notebooks also refer to a public Kaggle notebook (“UMUD Quick and Dirty”, by AmbrosM) for some device-layout scale rules. Add the exact notebook URL and its applicable license/attribution before reusing or redistributing copied code from it.
