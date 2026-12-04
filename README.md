# Detecting Fake Images Using CNN and LBP

This project is a desktop application for classifying an image as **Fake** or **Real**. It combines Local Binary Patterns (LBP) image preprocessing with a convolutional neural network (CNN).

## How it works

- `LBP.py` converts images in `data/Fake` and `data/Real` to LBP images and saves them under `LBP/train` and `LBP/validation`.
- `FakeImageDetect.py` provides a Tkinter GUI to load the CNN, select an image, and display the predicted class and its LBP representation.
- The CNN expects 48 × 48 grayscale images. If `model.json` and `model_weights.h5` are present, the application loads them; otherwise, it trains a model from `LBP/train` and saves the model files.

## Repository contents

- `FakeImageDetect.py` — CNN training and image-classification GUI.
- `LBP.py` — LBP preprocessing for the source dataset.
- `test.py` — separate experimental classifier script.
- `data/Fake`, `data/Real` — source images used by `LBP.py`.
- `LBP/train`, `LBP/validation` — preprocessed images used by the CNN.
- `model.json`, `model_weights.h5` — CNN architecture and pretrained weights.
- `testimages/` — sample images and temporary LBP output.
- `run.bat` — Windows launcher for the GUI.

## Setup

Use a Python environment with TensorFlow/Keras, OpenCV, NumPy, pandas, and imutils installed. For example:

```bash
python -m pip install tensorflow opencv-python numpy pandas imutils
```

`tkinter` is also required; it is included with most standard Windows Python installations.

The code uses legacy Keras APIs, so a compatible TensorFlow/Keras version may be needed. The optional `test.py` experiment additionally imports `scikit-learn` and `sklearn-extensions`.

## Run

Run commands from the repository root:

```bash
python FakeImageDetect.py
```

Or, on Windows, run `run.bat`. In the application, select **Generate image Train & Test Model**, upload an image, then select **Classify Picture In Image**.

To regenerate LBP images from the source dataset, run:

```bash
python LBP.py
```

The source dataset must be arranged in `data/Fake` and `data/Real` before preprocessing.
