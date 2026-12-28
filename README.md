# CNN-DNA-Sequence

PyTorch 1D Convolutional Neural Network (`DSC_by_CNN`) for binary phenotypic trait classification directly from raw DNA sequences (`A`, `T`, `C`, `G`).

## Overview

- **Input:** Variable-length DNA sequences encoded at character level with vocabulary `{'<pad>': 0, '<unk>': 1, 'A': 2, 'T': 3, 'C': 4, 'G': 5}` and padded to the maximum sequence length.
- **Model (`DSC_by_CNN`):**
  1. `nn.Embedding(vocab_size=6, embedding_dim=50)`
  2. `Conv1d(50 -> 64, kernel_size=3, padding=1)` + `ReLU` + `MaxPool1d(2)`
  3. `Conv1d(64 -> 128, kernel_size=3, padding=1)` + `ReLU` + `MaxPool1d(2)`
  4. `Flatten` -> `Linear(128 * (seq_len // 4), 100)` + `ReLU` + `Dropout(0.5)` -> `Linear(100, 2)`
- **Training:** 80/20 stratified train/validation split, `CrossEntropyLoss`, `Adam (lr=1e-3)`, batch size `64`, 10 epochs. Saves the best/final model weights to `dsc_by_cnn.pth` and plots training vs. validation loss.

## Dataset Note

The original Excel dataset (`Classifying.xlsx`, containing the `DNA Sequence` and binary `Fat teil` trait columns) comes from an internal university research project and is not redistributed in this repository.

To run the notebook on your own dataset, provide an Excel file with columns `DNA Sequence` and `Fat teil` (binary `0`/`1` labels), or set `USE_DEMO_DATA = True` in Cell 2 to run a quick synthetic sanity check.

## Usage

```bash
pip install -r requirements.txt
jupyter notebook CNN_DNA_Seq.ipynb
```
