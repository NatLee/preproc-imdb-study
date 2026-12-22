<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/pipeline-dark.png">
    <img src="docs/images/pipeline-light.png" alt="The pipeline: 50,000 IMDb reviews, one of four preprocessing variants (vanilla, lowercased, lemmatized, multiword), word ids by frequency, a 20,000 x 300 embedding, a cnn or cnn-lstm model, and the test accuracy on 25,000 reviews">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/preproc-imdb-study/actions/workflows/test.yml"><img src="https://github.com/NatLee/preproc-imdb-study/actions/workflows/test.yml/badge.svg" alt="Test"></a>
  <img src="https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13-blue" alt="Python 3.11 | 3.12 | 3.13">
  <img src="https://img.shields.io/badge/Keras%203.15-TensorFlow%202.21-orange" alt="Keras 3.15 on TensorFlow 2.21">
  <a href="https://aclanthology.org/W18-5406/"><img src="https://img.shields.io/badge/paper-BlackboxNLP%202018-b31b1b" alt="Paper: BlackboxNLP 2018"></a>
  <a href="#how-to-cite"><img src="https://img.shields.io/badge/cite-CITATION.cff-green" alt="How to cite"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="License: Apache-2.0"></a>
</p>

# Text preprocessing in neural networks: the IMDb experiments

Does it matter whether you lowercase, lemmatize or group multiword expressions before you train a neural text classifier? Camacho-Collados and Pilehvar measured it in [*On the Role of Text Preprocessing in Neural Network Architectures*](https://aclanthology.org/W18-5406/) (BlackboxNLP 2018). This is an **unofficial**, reproducible re-implementation of the IMDb part of that study.

It is for anyone who wants to repeat the experiment, or test their own preprocessing the same way. Pick one of four preprocessing variants and one of two models, and `preproc-imdb` trains on 25,000 reviews and reports the accuracy on another 25,000.

## Results

Accuracy (%) on the 25,000 IMDb test reviews, with the text and the word embeddings preprocessed the same way (the paper's Table 2):

| Preprocessing | CNN, paper | CNN, this repo | CNN+LSTM, paper | CNN+LSTM, this repo |
|---|---:|---:|---:|---:|
| vanilla | 87.5 | 85.9 | 88.9 | 88.6 |
| lowercased | 84.2† | 86.4 | 88.3† | 89.3 |
| lemmatized | 86.8† | 86.5 | 87.7† | 88.9 |
| multiword | 87.9 | 86.1 | 88.9 | 89.1 |

Mean of two runs. † marks a result the paper found significantly below the best one in its column.

- **Same ballpark, same winner.** The CNN+LSTM beats the CNN in every row, as in the paper.
- **The preprocessing ranking does not come back.** A different random seed moves the accuracy more (up to 1.5 points) than a different preprocessing does (at most 0.7), so two runs can neither confirm nor rule out the paper's gaps.

The [full results](docs/full-results.md) have the paper's Table 3 as well, and what we make of the CNN landing 1 to 2 points lower.

## What you get

- **The paper's setup by default**: four preprocessing variants, two models, 3 epochs.
- **Results you can trace.** Every run saves its settings, library versions, training history and every single prediction.
- **Pinned versions and fixed seeds**, so the same setup gives the same number again.
- **Checked downloads** of the other variants and the authors' embeddings, by SHA-256.
- **Your own preprocessing**: [put four text files in a folder](docs/how-it-works.md#preprocessing-variants) and train on it.

## Quick start

You need Python 3.11, 3.12 or 3.13. One of the variants ships with the repository, so this works right after installing:

```bash
git clone https://github.com/NatLee/preproc-imdb-study.git
cd preproc-imdb-study
python -m pip install -e .
preproc-imdb train --per-class 2000 --max-len 400
```

It trains on a small part of the data and ends with `test accuracy: 0.8080` after about a minute on a 32-core CPU. For the real thing, see [reproduce the paper](docs/usage.md#reproduce-the-paper).

## Documentation

| Document | What's in it |
|---|---|
| [Usage](docs/usage.md) | Installing, the quick start with its output, reproducing the paper's tables, Docker |
| [Full results](docs/full-results.md) | Both tables, what we take from them, and the 22 saved runs |
| [How it works](docs/how-it-works.md) | The preprocessing variants, both models, what a run leaves behind, differences from the original code |
| [Development](docs/development.md) | Linting, tests and CI |

## How to cite

If this code helps your work, please cite **both** this repository and the paper it reproduces. GitHub's
"Cite this repository" button (from [`CITATION.cff`](CITATION.cff)) gives the same entries.

```bibtex
@misc{lee2026preprocimdb,
  author       = {Lee, Nat},
  title        = {{preproc-imdb}: Reproducible {IMDb} Experiments for ``On the Role of Text Preprocessing in Neural Network Architectures''},
  year         = {2026},
  version      = {1.0.0},
  howpublished = {\url{https://github.com/NatLee/preproc-imdb-study}},
}

@inproceedings{camacho-collados-pilehvar-2018-role,
  title     = {On the Role of Text Preprocessing in Neural Network Architectures: An Evaluation Study on Text Categorization and Sentiment Analysis},
  author    = {Camacho-Collados, Jose and Pilehvar, Mohammad Taher},
  editor    = {Linzen, Tal and Chrupa{\l}a, Grzegorz and Alishahi, Afra},
  booktitle = {Proceedings of the 2018 {EMNLP} Workshop {B}lackbox{NLP}: Analyzing and Interpreting Neural Networks for {NLP}},
  month     = nov,
  year      = {2018},
  address   = {Brussels, Belgium},
  publisher = {Association for Computational Linguistics},
  pages     = {40--46},
  doi       = {10.18653/v1/W18-5406},
  url       = {https://aclanthology.org/W18-5406/},
}
```

The paper is also on arXiv as [1707.01780](https://arxiv.org/abs/1707.01780). If you use the IMDb data,
please also cite the dataset:

```bibtex
@inproceedings{maas-etal-2011-learning,
  title     = {Learning Word Vectors for Sentiment Analysis},
  author    = {Maas, Andrew L. and Daly, Raymond E. and Pham, Peter T. and Huang, Dan and Ng, Andrew Y. and Potts, Christopher},
  booktitle = {Proceedings of the 49th Annual Meeting of the Association for Computational Linguistics: Human Language Technologies},
  month     = jun,
  year      = {2011},
  address   = {Portland, Oregon, USA},
  publisher = {Association for Computational Linguistics},
  pages     = {142--150},
  url       = {https://aclanthology.org/P11-1015/},
}
```

## License

The code is licensed under the [Apache License 2.0](LICENSE). If you redistribute it, the [`NOTICE`](NOTICE)
file has to go with it; it asks you to cite this software and the original paper.

What the licence covers, and what it does not:

- **The current code and docs.** Everything in the current tree except the data was written in the 2026
  rewrite and is covered by the licence.
- **Older history.** The 2019 commits contain `__main__.py` and `prepare_dataset.py`, which were adapted
  from the authors' [sensecnn](https://github.com/pilehvar/sensecnn) code. sensecnn has no licence, so
  those two files are not covered. They are no longer part of the code.
- **The bundled IMDb data** (`data/IMDb/multiword/`) is the Large Movie Review Dataset of Maas et al.
  (2011), as preprocessed and published by Camacho-Collados and Pilehvar. Neither of them states a
  licence: the dataset page asks you to cite Maas et al. (2011), and the paper's authors ask you to
  acknowledge the original sources and cite their paper. The Apache licence does not apply to it.
- **The downloaded files** (the other three variants and the UMBC embeddings) come from the paper's
  authors, who state no licence either and ask you to cite their paper. The Apache licence does not
  apply to them.

## Credits

- The study, the preprocessed datasets and the UMBC word embeddings are by Jose Camacho-Collados and
  Mohammad Taher Pilehvar ([preproc-textclassification](https://github.com/pedrada88/preproc-textclassification)).
- The model code goes back to their [sensecnn](https://github.com/pilehvar/sensecnn) (Pilehvar et al.,
  ACL 2017).
- The IMDb Large Movie Review Dataset is by [Maas et al. (2011)](https://ai.stanford.edu/~amaas/data/sentiment/).
