[Back to the README](../README.md)

# How it works

### Preprocessing variants

A variant is a folder of text files, one review per line, tokens separated by spaces:
`data/IMDb/<variant>/<train|test>/<neg|pos>.txt`. The paper's authors produced the four variants with
Stanford CoreNLP (tokenizing, lemmatizing) and the phrase list of the Google News word2vec vectors
(multiwords), and published them; `preproc-imdb download` fetches their archive.

| Variant | What was done to the text | Example | Where it comes from |
|---|---|---|---|
| `vanilla` | tokenized only | `Apple is asking …` | download |
| `lowercased` | tokenized, lowercased | `apple is asking …` | download |
| `lemmatized` | tokenized, lemmatized | `Apple be ask …` | download |
| `multiword` | tokenized, multiwords joined | `… the United_States .` | ships with the repo |

Want to test your own preprocessing? Write the four files into a new folder, say
`data/IMDb/no-stopwords/`, and run `preproc-imdb train -p no-stopwords`.

### Models

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/models-dark.png">
    <img src="images/models-light.png" alt="Both models share word ids, a 20,000 x 300 embedding, dropout 0.5 and a Conv1D with 50 filters of width 2. cnn then takes the global max over time into one sigmoid unit; cnn-lstm max-pools by 2, runs a bidirectional LSTM with 25 units per direction and ends in one sigmoid unit">
  </picture>
</p>

`cnn-lstm` is layer for layer the model in the authors' sensecnn code. The paper's plain CNN is only
described as "similar to that of Kim (2014)" and its code was never published, so `cnn` is our reading of
it: the same trunk, then max-over-time pooling straight into the output. Every size in the picture is a
command-line option (`preproc-imdb train --help`).

### What a run leaves behind

Each run gets a new folder, `runs/<variant>-<model>-<date>-<time>/`:

- `results.json`: the full settings, the library versions, how many reviews and word ids were used, how
  many words had a pre-trained vector, the training history and the test accuracy of every run.
- `run-1/predictions.tsv`: for every test review its label, its line in `data/IMDb/<variant>/test/<label>.txt`
  and the predicted probability of "positive".
- `run-1/model.keras`: the trained model (`keras.models.load_model` reads it).

## Differences from the original code

The defaults follow the authors' [sensecnn](https://github.com/pilehvar/sensecnn) code, because that is
what produced the paper's numbers. A few things are deliberately different, and the 2019 port of this
repository had bugs that are now fixed:

| | sensecnn (2017) | this repo, 2019 | this repo, now |
|---|---|---|---|
| Word ids | frequency rank, train and test text | **bug**: "count + 2", so words with the same count shared an id and the most frequent words became unknown | frequency rank, training text only, ties alphabetical |
| Pre-trained vectors | text format | binary via gensim, **bug**: written to the wrong rows | text or binary, streamed, row = word id |
| Training | 3 epochs | up to 100 epochs, **bug**: early stopping on the test set | 3 epochs; optional early stopping on held-out training reviews |
| `--max_len` | ignored, longest review | ignored, longest review | honoured; the longest review by default |
| Seeds | numpy only | numpy only | Python, numpy and the Keras backend; run *i* uses seed + *i* |
| Framework | Keras 2, Python 2 | Keras 2, Python 3 | Keras 3.15 on TensorFlow 2.21, pinned |

Coming from the 2019 scripts? There is no `prepare_dataset.py` step any more (the text files are read
directly), and the old options map like this:

| 2019 | now |
|---|---|
| `python __main__.py IMDb data` | `preproc-imdb train` |
| `--emb PATH` | `--embeddings PATH` |
| `--emb_size 300` | `--embedding-dim 300` |
| `--max_len 1000` | `--max-len 1000` |
| `--vocabsize 20000` | `--vocab-size 20000` |
| `--static True` | `--freeze-embeddings` |
| `--run_id test` | each run gets its own folder under `--output-dir` |
