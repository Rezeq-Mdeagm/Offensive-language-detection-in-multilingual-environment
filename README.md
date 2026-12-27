# Offensive Language Detection in a Multilingual Environment

Detecting offensive language in Arabic, English and Hebrew, and testing whether a model trained mostly on other languages can work on a target language.

![Number of texts per language and label](docs/images/labels.png)

## Data

| Language | Texts | Not offensive (0) | Offensive or hateful (1) |
| --- | --- | --- | --- |
| Arabic | 9,196 | 6,639 | 2,557 |
| English | 13,240 | 8,840 | 4,400 |
| Hebrew | 5,217 | 3,151 | 2,066 |

In Arabic, label 1 means hate speech. In English, it means offensive language.

**Warning:** the files contain offensive and hateful language.

## Experiments

`Experiments_code.ipynb` covers:

- cleaning for each language
- random forest, logistic regression and SVM on n-grams, bag of words and multilingual sentence vectors
- fine-tuning multilingual BERT
- under-sampling and over-sampling
- using sentiment scores as a second filter

In the saved multilingual BERT run, tested on Arabic, accuracy was 58.8%, and 72.3% after the sentiment filter.

## Files

| Path | Contents |
| --- | --- |
| `Datasets` | Original, cleaned and split data for each language |
| `Experiments_code.ipynb` | All experiments, written for Google Colab |
| `WebSite-code` | Helper scripts for a demo site: fetching tweets, reading uploaded files and loading models |
