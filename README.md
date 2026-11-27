## Atelectasis detection in chest X-ray images using CNN and transfer learning with anisotropic diffusion filter

This repository contains the source code and experimental notebooks for the research paper:

**Title:** _Atelectasis detection in chest X-ray images using convolutional neural networks and transfer learning with anisotropic diffusion filter_  
**Published in:** [Informatics in Medicine Unlocked, Elsevier (2024)](https://www.sciencedirect.com/science/article/pii/S2352914824000042)  
**DOI:** [10.1016/j.imu.2024.101448](https://doi.org/10.1016/j.imu.2024.101448)

### Objective

To classify chest X-ray images as normal or atelectasis using a custom convolutional neural network (CNN), compared with the pre-trained models VGG19 and Inception.

### Notebooks included

- `Atelectasis_before_preprocessing.ipynb`: CNN trained on the resized images without preprocessing, plus CNN-feature classifiers (Random Forest; SVM with linear, RBF, polynomial and sigmoid kernels) and HOG features.
- `Atelectasis_CLAHE_Equalization (1).ipynb`: CLAHE contrast enhancement of the images and the CNN trained on the enhanced images.
- `Inception_After_preprocessing.ipynb`: Inception-based model trained on the CLAHE-enhanced images.
- `VGG_Atelectasis.ipynb`: model trained on the CLAHE-enhanced images.

### Key methods used

- **Preprocessing:** anisotropic diffusion filtering (ADF) for edge preservation and noise reduction; CLAHE for contrast enhancement of low-intensity images.
- **Models:** custom CNN, VGG19 and Inception.
- **Evaluation metrics:** accuracy, precision, recall, F1-score, confusion matrix.

### Important results

- The CNN achieved **99.88% training accuracy**, **99% validation accuracy** and **99% test accuracy**.
- The CNN outperformed VGG19 and Inception.

> Note: For full details on dataset preparation, training setup, and hyperparameters, refer to the paper.

### Citation

If you use this code or reference the methodology in your research, please cite our paper:

```bibtex
@article{Ayalew2024Atelectasis,
  title={Atelectasis detection in chest X-ray images using convolutional neural networks and transfer learning with anisotropic diffusion filter},
  author={Ayalew, Aleka Melese and Bezabh, Yohannes Agegnehu and Abuhayi, Biniyam Mulugeta and Ayalew, Asemrie Yemata},
  journal={Informatics in Medicine Unlocked},
  volume={45},
  pages={101448},
  year={2024},
  publisher={Elsevier},
  doi={10.1016/j.imu.2024.101448}
}
```
