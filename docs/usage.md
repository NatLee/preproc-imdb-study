[Back to the README](../README.md)

# Usage

## Install

You need Python 3.11, 3.12 or 3.13 (TensorFlow 2.21 does not support other versions yet).

```bash
git clone https://github.com/NatLee/preproc-imdb-study.git
cd preproc-imdb-study
python -m pip install -e .
```

This installs the `preproc-imdb` command with the exact versions of Keras, TensorFlow and numpy that
produced the [published numbers](full-results.md). Prefer containers? See [Docker](#docker).

## Quick start

The repository ships with the multiword variant of IMDb, so this works right after installing. It trains
the CNN+LSTM on 2,000 reviews per class, cut to their last 400 tokens, and tests it on 2,000 test
reviews per class:

```bash
preproc-imdb train --per-class 2000 --max-len 400
```

After a few start-up lines from TensorFlow (CPU features, no GPU found) you should see this, in about a
minute on a 32-core CPU. The seed is fixed, so running it again on the same setup gives the same
accuracy and loss:

```text
data: {"train_reviews": 4000, "validation_reviews": 0, "test_reviews": 4000, "max_len": 400, "vocabulary_ids": 20000, "test_token_coverage": 0.9477, "embedding_dim": 300, "embeddings_found": null}
run 1/1 (seed 1337): training cnn-lstm
Epoch 1/3
40/40 - 20s - 512ms/step - accuracy: 0.5625 - loss: 0.6894
Epoch 2/3
40/40 - 14s - 340ms/step - accuracy: 0.7763 - loss: 0.5136
Epoch 3/3
40/40 - 14s - 354ms/step - accuracy: 0.9080 - loss: 0.2518
run 1/1: test accuracy 0.8080
test accuracy: 0.8080 (runs: 0.8080)
results: runs/multiword-cnn-lstm-20261103-190556/results.json
```

Leave out `--per-class` and `--max-len` and you get the paper's setup: all 25,000 reviews of each
split, padded to the longest one, 3 epochs.

## Reproduce the paper

1. Download the other three preprocessing variants (96 MB) and the authors' word embeddings
   (four files, 7.1 GB in total). Every file is checked against a pinned SHA-256:

   ```bash
   preproc-imdb download --embeddings all
   ```

2. Paper's Table 2: the text and the embeddings are preprocessed the same way.

   ```bash
   for v in vanilla lowercased lemmatized multiword; do
     for m in cnn cnn-lstm; do
       preproc-imdb train -p $v -m $m --embeddings data/embeddings/umbc-$v.bin --runs 2
     done
   done
   ```

3. Paper's Table 3: vanilla text, embeddings trained on differently preprocessed text.

   ```bash
   for e in lowercased lemmatized multiword; do
     for m in cnn cnn-lstm; do
       preproc-imdb train -p vanilla -m $m --embeddings data/embeddings/umbc-$e.bin --runs 2
     done
   done
   ```

`--runs 2` trains two models with seeds 1337 and 1338 and reports the mean, like the paper's "average
accuracy of two different runs".

## Docker

The image has the same Python and library versions as the [published results](full-results.md). Data and results stay on your
disk:

```bash
docker build -t preproc-imdb .
docker run --rm -v "$PWD/data:/work/data" -v "$PWD/runs:/work/runs" preproc-imdb train --per-class 2000 --max-len 400
```
