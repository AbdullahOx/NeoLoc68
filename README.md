# NeoLoc-68: End-to-end 68-point neonatal facial landmark localisation in neonatal clinical environments

This repository accompanies the paper:

**NeoLoc-68: End-to-end 68-point neonatal facial landmark localisation in neonatal clinical environments**

**Authors:** Abdullah Bin-Obaid, Maria M. Cobo, Rebeccah Slater, Lionel Tarassenko, and Mauricio Villarroel

NeoLoc-68 is an end-to-end facial landmark localisation model designed to detect neonatal faces and predict 68 facial landmarks in neonatal clinical environments. The model is intended to support downstream work in neonatal monitoring, facial expression analysis, and pain-related facial feature analysis.

## Overview

Facial landmark localisation is an important step for automated, non-contact neonatal pain assessment. However, models trained primarily on adult faces often perform poorly in neonatal clinical environments because neonatal images can include medical equipment, partial facial occlusion, variable lighting, motion blur, unconstrained head poses, and clinical intervention.

NeoLoc-68 addresses this by adapting a YOLO-based keypoint detection model to predict 68 facial landmarks directly from full images. The model performs face detection and landmark localisation in a single end-to-end pipeline, without requiring a separate face detector or manual cropping at inference time.

## Repository contents

This repository will provide the code, annotations where permitted, configuration files, and documentation needed to reproduce the experiments described in the paper.

The planned structure is:

```text
NeoLoc68/
├── configs/              # Model and experiment configuration files
├── data/                 # Dataset split files and permitted annotation files
│   ├── annotations/
├── docs/                 # Documentation for data preparation and evaluation
├── models/               # Model weights or links to released weights, if permitted
├── notebooks/            # Optional notebooks for visualisation and analysis
├── scripts/              # Training, fine-tuning, preprocessing, and evaluation scripts
├── src/                  # Core implementation
├── requirements.txt      # Python dependencies
├── LICENSE
└── README.md
```

## Data

The study uses 11 publicly available facial landmark datasets:

* XM2VTS
* MultiPIE
* FRGC
* LFPW
* HELEN
* AFW
* 300-W
* iBUG
* COFW
* Menpo2D
* WFLW

These public datasets are not redistributed in this repository. Users should download them from their original sources and comply with the licence and access conditions of each dataset.

The study also uses a neonatal clinical research dataset. Due to the sensitive and identifiable nature of neonatal clinical data, parental consent restrictions, and ethics protocol requirements, the clinical images and videos are not publicly available.

Where permitted, this repository will release annotation files, and documentation needed to reproduce the public-data components of the work.

## Installation

Clone the repository:

```bash
git clone https://github.com/AbdullahOx/NeoLoc68.git
cd NeoLoc68
```

Create and activate a Python environment:

```bash
conda create -n neoloc68 python=3.10
conda activate neoloc68
```

Install the required packages:

```bash
pip install -r requirements.txt
```

The exact dependency versions will be added with the code release.


## Paper results

The table below summarises the main results reported in the paper.

| Model setting                |                   Test set | NME ↓ | FR (%) ↓ | DFR (%) ↓ | AUC0.08 ↑ | AUC0.10 ↑ |
| ---------------------------- | -------------------------: | ----: | -------: | --------: | --------: | --------: |
| NeoLoc-68 before fine-tuning |            Public test set |  5.37 |    12.50 |      0.06 |     38.00 |     48.70 |
| NeoLoc-68 before fine-tuning | Clinical neonatal test set |  9.34 |    55.78 |      5.30 |      8.40 |     18.18 |
| NeoLoc-68 after fine-tuning  | Clinical neonatal test set |  6.36 |    22.30 |      1.77 |     29.24 |     40.25 |

Lower values are better for NME, FR, and DFR. Higher values are better for AUC.

## Citation

If you use this repository, please cite:

```bibtex
@article{binobaid2026neoloc68,
  title   = {NeoLoc-68: End-to-end 68-point neonatal facial landmark localisation in neonatal clinical environments},
  author  = {Bin-Obaid, Abdullah and Cobo, Maria M. and Slater, Rebeccah and Tarassenko, Lionel and Villarroel, Mauricio},
  journal = {Computers in Biology and Medicine},
  year    = {2026},
  note    = {Preprint}
}
```

The final citation will be updated after publication.

## Licence

The code in this repository is released under the **GNU Affero General Public License v3.0 (AGPL-3.0)**.

Public datasets used in this work remain subject to their original licences and terms of use. Clinical neonatal data are not publicly released due to ethical, privacy, parental consent, and institutional restrictions.

## Contact

For questions about this repository, please contact:

**Abdullah Bin-Obaid**
Institute of Biomedical Engineering
Department of Engineering Science
University of Oxford
Email: [abdullah.binobaid@eng.ox.ac.uk](mailto:abdullah.binobaid@eng.ox.ac.uk)


