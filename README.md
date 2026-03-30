# Text Classification with Transformers

A Jupyter notebook template I put together for text classification using HuggingFace transformer models. Handles everything from loading data to saving the trained model.

## What this does

- Pulls data from SQL (includes a small demo dataset to test with)
- Cleans the text data and creates train/val/test splits
- Trains a transformer model (RoBERTa by default, but easy to change)
- Shows evaluation results with confusion matrix and performance charts
- Saves the model locally (can also export to AWS S3 if needed)
- Includes a quick demo to test predictions

## What I used

- Python 3.8+
- PyTorch
- HuggingFace Transformers
- scikit-learn
- pandas, numpy, matplotlib, seaborn

## How to use

1. Open the notebook
2. Run the first cell to install dependencies (only needed first time)
3. Change the configuration parameters at the top if needed:
   - Split ratios (train/val/test)
   - Model name (roberta-base, bert-base-uncased, etc.)
   - Learning rate, batch size, epochs
4. Run the remaining cells in order
5. Find the saved model in `./saved_model`

## Configuration options

At the top of the notebook, there are a few parameters I can tweak:
