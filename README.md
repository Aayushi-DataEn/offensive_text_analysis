# Offensive_Text_Analysis (EDA & Cleaning)

Classify English text as *offensive* vs *non-offensive*.  
This repo contains **raw data**, **EDA notebooks**, and **cleaning/preprocessing code** to prepare text for downstream NLP tasks.

---

## Project Structure
├── data/
│   ├── raw/            
│   └── cleaned/        
├── notebooks/
│   ├── task1.ipynb
│   └── task2_eda.ipynb
├── requirements.txt
├── .gitignore
└── README.md 

> If the filenames differ, update paths in notebooks/scripts accordingly.

---

## Tech Stack

- Python, pandas, numpy  
- matplotlib, seaborn (EDA)  
- scikit-learn (splits, utilities)  
- Jupyter Notebooks

---

## Quickstart

1. **Clone the repo**
   ```bash
   git clone https://github.com/<Aayushi-DataEn>/<offensive_text_analysis>.git
   cd <offensive_text_ananlysis>
   pip install -r requirements.txt
   jupyter notebook
**then open notebooks/task2_eda.ipynb**

## What’s in the EDA ?
- •	Class balance (offensive vs non-offensive)
- •	Text length distribution (tokens/characters)
- •	Common tokens, bigrams; hashtags/mentions/URLs frequency
- •	Basic toxicity cues (slurs, profanity lists) — counts only, no raw examples in README
- •	Wordclouds / top n-grams (optional)

## Cleaning / Preprocessing Pipeline
*Typical steps implemented and used in notebooks:*
- •	Lowercasing
- •	Remove URLs, user mentions (@user), and hashtags (#tag)
- •	Strip extra whitespace & punctuation
- •	Normalize elongated words (e.g., “soooo” → “soo”, optional)
- •	Tokenization
- •	Train/validation/test split with stratification
**Outputs are saved into data/cleaned/ (e.g., train_clean.csv, test_clean.csv).**

## Dataset
- •	Format: CSV/TSV with text and label columns (e.g., text, label)
- •	Location: data/raw/
- •	**Note**: Raw files are included for transparency and to make the project reproducible.
⚠ **Disclaimer**: Datasets for offensive language research can contain harmful or sensitive content. Handle and share responsibly.

## Results (placeholder)
- •	Cleaned data saved to data/cleaned/
- •	EDA figures generated in notebooks/
