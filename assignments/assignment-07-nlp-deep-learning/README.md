# Assignment 7 — Natural Language Processing (Deep Learning)

Single notebook covering both problem statements for this assignment.

## Contents

| Problem Statement | Focus | Dataset |
|---|---|---|
| 1 | Text classification RNN (Bidirectional LSTM) | IMDB reviews via `tensorflow_datasets` |
| 2 | Flowers image classification CNN | `flower_photos.tgz` via Keras `get_file` |

## ⚠️ Run this in Google Colab (or any environment with full internet access)

Both problem statements download their datasets from external hosts:
- IMDB via `tensorflow_datasets` pulls from `ai.stanford.edu`
- The flowers dataset comes from `storage.googleapis.com`

This notebook was written and its model architectures were logic-tested with synthetic
placeholder data (matching shapes/types) in a sandboxed environment that only allows a small
domain allowlist and can't reach either host. Everything is syntactically correct and validated
architecture-wise (the CNN model summary matches the expected `Total params: 3,989,285` exactly),
but it has **not** been executed end-to-end with the real datasets.

**Recommended:** open in [Google Colab](https://colab.research.google.com/), upload/paste the
notebook, and run all cells top to bottom — no extra setup needed beyond what's already imported.

## How to run

```bash
pip install tensorflow tensorflow-datasets matplotlib numpy
jupyter notebook Assignment7_NLP_DeepLearning.ipynb
```

Training the RNN (10 epochs over the full IMDB train set) and the CNN (10 epochs over ~3,670
images) will each take several minutes depending on your hardware.
