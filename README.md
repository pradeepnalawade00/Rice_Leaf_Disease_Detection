# Rice Leaf Disease Detection

A Jupyter notebook project for classifying rice leaf images into three disease categories: bacterial leaf blight, brown spot, and leaf smut. It includes a compact convolutional neural network (CNN) and classical machine-learning baselines.

## Project contents

- `Rice_Leaf_Disease_Detection_Run_Locally.ipynb` — the main notebook; run its cells from top to bottom.
- `Data/` — image folders and the original dataset archives.
- `outputs/` — example charts and CSV reports. Running the notebook regenerates these files.

The empty `Rice_Leaf_Disease_Detection.ipynb` is retained from the original project.

## Run locally

1. Install Python and Jupyter in an environment supported by TensorFlow:

   ```bash
   python -m pip install jupyter
   ```

2. Clone this repository and open `Rice_Leaf_Disease_Detection_Run_Locally.ipynb` in Jupyter.
3. Run the notebook from top to bottom. Its first cell installs any missing Python packages into the notebook's active environment, including TensorFlow.
4. Keep the extracted `Data/` folder beside the notebook. The setup cell searches the current directory and its parents for `Data/`. If it is elsewhere, set `DATA_DIR_OVERRIDE` in the setup cell to its path.

## Workflow

The notebook checks and inventories the images, explores the class distribution, then creates a stratified train/test split. Classical models use HOG and color features; the CNN learns directly from resized RGB images, with augmentation applied during training. Both are compared on the held-out test set, and the selected model is evaluated with a classification report and confusion matrix.

Generated reports and plots are saved under `outputs/`. The CNN model is saved as `outputs/rice_leaf_cnn.keras` after the CNN cell runs.

## Dataset note

The dataset files are included for convenience. Check the original dataset's terms before redistributing or reusing its images.
