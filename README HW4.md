# 📘 Homework 4 — Clustering & NLP Pipeline

This repository contains solutions for **Homework 4**, covering both **Machine Learning (Clustering)** and **Natural Language Processing (NLP)** tasks.  
All math, code, and outputs are cleanly organized for easy review.

## 📂 Project Structure

```
Homework4/
│
├── clustering/
│   ├── Q1_single_average_link.pdf     # Hierarchical clustering + dendrogram steps
│   ├── Q2_kmeans.pdf                  # K-Means distance calculations + iteration 1
│
├── nlp/
│   ├── Q1_nlp_pipeline.py             # Tokenization → stopwords → POS → lemma → filter
│   └── Q2_ner_pronoun_warning.py      # NER + pronoun ambiguity detector
│
└── README.md
```

## 🧠 Part A & B — Clustering (Math Section)

Included:
- Full **7×7 Euclidean distance matrix**
- **Single-link (MIN)** hierarchical clustering  
- **Average-link** hierarchical clustering  
- **Cluster merge order + heights**
- **Text-based dendrogram structure**
- **K-Means (K=3)**:  
  - Distance tables  
  - First cluster assignment  
  - Updated centroids  

All detailed math work is documented in the PDF files under `/clustering/`.

## 🐍 Part C — NLP Code

### Q1 — NLP Pipeline (NLTK)

Performs:
- Tokenization  
- Stopword removal  
- POS tagging  
- Lemmatization  
- Keeps only **nouns and verbs**  

Run:
```
python nlp/Q1_nlp_pipeline.py
```

### Q2 — Named Entity Recognition + Pronoun Ambiguity (spaCy)

This script:
- Identifies named entities  
- Detects ambiguous pronouns (“he”, “she”, “they”)  

Run:
```
python nlp/Q2_ner_pronoun_warning.py
```

Example output:
```
Named Entities:
Chris -> PERSON
Apple -> ORG
California -> GPE

Warning: Possible pronoun ambiguity detected!
```

## ⚙️ Requirements

### Python
- Python **3.8+**

### Libraries
```
pip install nltk spacy
python -m spacy download en_core_web_sm
```

### NLTK Data (first time):
```
import nltk
nltk.download('punkt')
nltk.download('stopwords')
nltk.download('wordnet')
nltk.download('averaged_perceptron_tagger')
nltk.download('omw-1.4')
```

## ✔️ Summary

This homework demonstrates:
- Understanding of clustering algorithms  
- NLP preprocessing  
- Clean code structure and reproducibility  
