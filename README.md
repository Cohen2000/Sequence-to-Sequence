# Recipe Generation with T5 and BART

An NLP coursework experiment that generates cooking instructions from ingredient lists. It combines exploratory topic modelling with a comparison of two pretrained sequence-to-sequence models.

## Approach

- Explore RecipeNLG texts and use LDA to inspect recurring topics.
- Fine-tune T5-small and BART-base to map ingredients to recipe directions.
- Compare generated examples and text-generation evaluation results in the notebook and report.

## Start here

Read the [report](Assignment10_Report_A_B.pdf) for the write-up, or open the [notebook](Assignment10_Notebook_A_B.ipynb) for data preparation, model training and saved outputs.

**Stack:** Python, PyTorch, Hugging Face Transformers/Datasets, Gensim, spaCy, NLTK and Jupyter.

## Reproduction notes

The notebook expects the RecipeNLG `full_dataset.csv` in a local `manual_data/` directory; the dataset and trained checkpoints are not included. Install the packages listed in the imports and obtain the dataset before training. Exploration uses 5,000 examples; the training sections use 15,000 with a 90/10 split. Some cells load checkpoints produced by earlier training cells. Treat this as an experimental notebook, not a deployed recipe service.
