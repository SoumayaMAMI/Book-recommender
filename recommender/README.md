# Book Recommendation System using Information Retrieval

Single-notebook project for a content-based book recommender powered by a positional inverted index.

## Files

```text
recommender/
├── book_recommender.ipynb   # Whole project
├── books.csv                # Placeholder starter file
├── stopwords.txt            # Replace with professor's stopword list
└── README.md                # This file
```

The real dataset is downloaded inside the notebook as `booksummaries.txt`.

## Dataset

Use the **CMU Book Summary Dataset**.

- Source: https://www.cs.cmu.edu/~dbamman/booksummaries.html
- Downloaded inside the notebook from a raw GitHub copy.
- Contains title, author, genres, publication date, and plot summary.

Do not commit large dataset files to GitHub unless needed. Friends can run the download cell.

A smaller Kaggle fallback download is also included as a commented cell in the notebook. It was tested successfully and returns about 17 MB.

## Installation

### Anaconda / VS Code

In Anaconda Prompt:

```bash
conda create -n book_ir python=3.10 -y
conda activate book_ir
pip install pandas numpy nltk ipywidgets jupyter
jupyter notebook
```

Open `book_recommender.ipynb`.

### Google Colab

In the first code cell:

```python
!pip install pandas numpy nltk ipywidgets -q
```

Then run the notebook top to bottom.

## Requirements implemented

- Tokenization
- Stopword removal using `stopwords.txt`
- Porter stemming
- Positional inverted index
- Boolean search: AND, OR, NOT
- Phrase search
- Proximity search
- Ranked retrieval: TF-IDF
- Content-based book recommendation
- Simple CLI UI and widget UI code

## Important

The implementation cells are intentionally commented/TODO so you can write the project from scratch.
