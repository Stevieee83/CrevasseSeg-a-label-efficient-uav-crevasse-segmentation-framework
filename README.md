# CrevasseSeg: A Label Efficient UAV Crevasse Segmentation Framework

CrevasseSeg is a binary semantic segmentation dataset and evaluation framework for benchmarking machine learning models for crevasse mapping. The dataset includes 2224 unlabelled unsupervised/self-supervised training tiles, 24 labelled validation tiles and 176 labelled test tiles. All image tiles are 512 x 512 and come from two orthomosaics of the Borebreen glacier in Svalbard, Norway, captured on 8th August 2023 and 8th September 2025. The conference paper and dataset used in this work download links can be found at:


## Conference Paper Link

[CrevasseSeg: A Label Efficient UAV Crevasse Segmentation Framework](https://arxiv.org/pdf/2608.15790)

## Dataset Link

[CrevasseSeg Dataset](https://huggingface.co/datasets/SteveWallace52/CrevasseSeg)

<div align="center">

# DINOv3 U-Net/O-Net with XGBoost model Architecture

</div>

![DINOv3-U-Net-O-Net-XGBoost](./image/DINOv3-O-Net-XGB.drawio.png?raw=true)

## Installation and Use

Please follow the DINOv3 GitHub repository for any technical information regarding the DINOv3 feature extractor ViT models used in this repository and to download their pre-trained model weight files. A link to the DINOv3 GitHub repository is provided at the following link:

[DINOv3 GitHub Repository](https://github.com/facebookresearch/dinov3)

### Create Conda Environment

conda create --name dinoonet python=3.10.19

conda activate dinoonet

### Install Python Packages

pip install -r requirements.txt

To cite the work, please use the BibTeX citation for the work, Meta-FAIR and the other DINOv3 and Onet references below.

## Conference Paper BibTeX Citation

    @article{wallace2026crevasseseg,
      title={CrevasseSeg: A Label-Efficient UAV Crevasse Segmentation Framework},
      author={Wallace, Steven and Harcourt, William D and Hann, Richard and Durrant, Aiden and Sripada, Somayajulu and Leontidis, Georgios},
      journal={arXiv preprint arXiv:2608.15790},
      year={2026}
    }

## References

    @article{simeoni2025dinov3,
      title={Dinov3},
      author={Sim{\'e}oni, Oriane and Vo, Huy V and Seitzer, Maximilian and Baldassarre, Federico and Oquab, Maxime and Jose, Cijo and Khalidov, Vasil and Szafraniec, Marc and Yi, Seungeun and Ramamonjisoa, Micha{\"e}l and others},
      journal={arXiv preprint arXiv:2508.10104},
      year={2025}
    }
    
    @inproceedings{xue2025dinov3,
      title={DINov3-UNet: A Pretrained Vision Transformer Enhanced U-Net for Surface Defect Segmentation},
      author={Xue, Tongjun and He, Zhenqian and Wei, Guanwei},
      booktitle={2025 5th International Symposium on Artificial Intelligence and Intelligent Manufacturing (AIIM)},
      pages={39--42},
      year={2025},
      organization={IEEE}
    }

    @article{zhou2025onet,
      title={Onet: Twin u-net architecture for unsupervised binary semantic segmentation in radar and remote sensing images},
      author={Zhou, Yi and Su, Hang and Wang, Tian and Hu, Qing},
      journal={IEEE Transactions on Image Processing},
      volume={34},
      pages={2161--2172},
      year={2025},
      publisher={IEEE}
    }
