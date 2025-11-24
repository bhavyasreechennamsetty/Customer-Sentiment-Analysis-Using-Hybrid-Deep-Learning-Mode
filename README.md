Sentiment Analysis using Transformer-Based Models
Overview

This project implements sentiment analysis using modern transformer-based architectures. It demonstrates how to work with standard benchmark datasets (such as IMDb and Amazon Polarity), load and preprocess custom datasets, perform exploratory data analysis, and apply pretrained language models for classification tasks.

The workflow covers dataset loading, preprocessing, model selection, fine-tuning, evaluation, and generating predictions. The project is implemented in Python using PyTorch, Hugging Face Transformers, and related libraries.

Features

Loading public sentiment datasets via Hugging Face Datasets (IMDb, Amazon Polarity).

Support for custom CSV-based sentiment datasets.

Text preprocessing and tokenization using transformer tokenizers.

Model loading and fine-tuning using Hugging Face Transformers.

Exploratory data analysis and data distribution visualization.

Training, validation, and performance evaluation.

Inference on custom input text.

Project Structure
SentimentAnalysis.ipynb     # Jupyter notebook containing full implementation
synthetic_customer_reviews.csv (if applicable)
README.md                    # Project documentation

Technologies Used

Python

PyTorch

Hugging Face Transformers

Hugging Face Datasets

Pandas

Matplotlib / Seaborn

Accelerate

Dataset Sources

The notebook demonstrates sentiment classification using the following datasets:

IMDb Reviews Dataset

Binary sentiment classification (positive/negative)

Amazon Polarity Dataset

Large-scale sentiment classification

Custom CSV Dataset

User-defined sentiment labels

Loaded via Pandas for preprocessing and training

Model

The project uses pretrained transformer-based encoder models (such as BERT or DistilBERT). These models are loaded via the Hugging Face model hub and fine-tuned on sentiment datasets.

Key steps include:

Tokenization using AutoTokenizer

Embedding extraction using AutoModel or task-specific heads

Fine-tuning on labeled sentiment datasets

Evaluation using accuracy, precision, recall, and F1 score

Installation

Install all required dependencies:

pip install torch torchvision torchaudio
pip install transformers
pip install datasets
pip install pandas
pip install seaborn
pip install accelerate

How to Run

Open the Jupyter notebook:

jupyter notebook SentimentAnalysis.ipynb


Run the notebook cells sequentially:

Install dependencies

Load datasets

Preprocess and tokenize data

Train and evaluate the model

Modify or add datasets as needed for experimentation.

Results

The notebook includes:

Data distribution plots

Training and validation logs

Model performance metrics

Sample predictions for qualitative evaluation

Actual results depend on the model and training configuration selected.

Future Enhancements

Deploy model using FastAPI or Streamlit

Experiment with larger transformer architectures

Hyperparameter tuning with Optuna

Multi-class sentiment classification

Explainability using LIME or SHAP
