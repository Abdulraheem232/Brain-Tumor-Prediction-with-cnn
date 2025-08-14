
---

```markdown
# Brain-Tumor-Prediction-with-CNN

This repository houses an implementation of a **Convolutional Neural Network (CNN)** for **brain tumor classification** on MRI images. The main notebook is:

- **`Brain_tumor_prediction_with_CNN.ipynb`** — a Jupyter notebook containing the full data pipeline: loading MRI scans, preprocessing, CNN training, and evaluation.

---

##  Dataset

This project uses a publicly available **brain tumor MRI dataset** (e.g., sourced from Kaggle or another medical imaging repository). The dataset should be organized into the following class-based folder structure:

```

data/
├── no\_tumor/
└── tumor/

```

Or as per your dataset's categories (e.g., `meningioma`, `glioma`, `pituitary_tumor`).  
Make sure the folder names match the classes you expect the model to predict.

---

##  Project Overview

The purpose of this notebook is to:

- Load brain MRI images for classification (tumor vs no tumor).
- Apply preprocessing transforms (resizing, normalization).
- Train a CNN model defined within the notebook.
- Evaluate performance via accuracy, loss trends, and visualizations.

It serves as a baseline model and can be used to compare neural architectures like Vision Transformers (ViTs).

---

##  Repository Structure

```

Brain-Tumor-Prediction-with-cnn/
├── Brain\_tumor\_prediction\_with\_CNN.ipynb   Notebook with implementation
├── data/                                   Directory for MRI image dataset
│   ├── tumor/
│   └── no\_tumor/
└── README.md                               This documentation

````

---

##  Getting Started

### Prerequisites

- Python 3.8+  
- Jupyter Notebook or JupyterLab  
- Required Python libraries:
  ```bash
  pip install torch torchvision numpy matplotlib
````

### Running the Notebook

1. Clone the repository:

   ```bash
   git clone https://github.com/Abdulraheem232/Brain-Tumor-Prediction-with-cnn.git
   cd Brain-Tumor-Prediction-with-cnn
   ```

2. Download the brain tumor MRI dataset and place it in the `data/` directory with the proper class subfolders.

3. Launch Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `Brain_tumor_prediction_with_CNN.ipynb` and run the cells in sequence: data loading → transform → train/test → evaluation.

---

## Model Highlights

* **Custom CNN architecture**: convolutional layers with pooling, followed by fully connected layers for classification.
* **Input**: Preprocessed MRI images (resized and normalized), batch-ready for training.
* **Output**: Probability scores or class predictions (tumor vs no tumor).

---

## Research Context & Extensions

This notebook provides a **baseline CNN model** for brain tumor classification. It can be extended by:

* Testing **Vision Transformers (ViTs)** or pre-trained models like ResNet for improved performance.
* Experimenting with hyperparameters, data augmentations, and cross-validation.
* Visualizing model attention or generating Grad-CAM saliency maps to interpret predictions.

---

## Citation

If you use this repository or the notebook in your work, please cite accordingly:

* Author: Abdulraheem232
* Notebook: *Brain Tumor Prediction with CNN*

---

## Contact

For questions, suggestions, or improvements, feel free to open an issue or reach out via GitHub.

---

