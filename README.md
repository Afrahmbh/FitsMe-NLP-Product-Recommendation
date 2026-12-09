# FitsMe — NLP-Powered Personalized Product Ranking

## Project Description

FitsMe is a Natural Language Processing (NLP) system that analyzes customer reviews to provide personalized product recommendations for skincare, haircare, and supplements.

The system combines overall sentiment analysis, aspect-based sentiment analysis, reported side-effect detection, and a Personal Fit Score to help users identify products that suit their individual needs rather than relying solely on star ratings.

## Submitted Files

### 1. Dataset
Contains the cleaned and processed datasets, product information, manually validated annotations, and dataset documentation.

- Original combined dataset: 1,551,496 reviews
- Cleaned and filtered dataset: 941,860 reviews
- Modeling sample: 24,415 reviews
- Gold-standard dataset: 450 manually reviewed reviews

Data sources: Sephora, Amazon Beauty, Amazon Health, Noon, and iHerb.

### 2. Code
Contains the Google Colab notebooks, Python scripts, model evaluation results, and web prototype implementation.

The project includes five experiments:

1. Overall Sentiment Classification
2. Aspect-Based Sentiment Analysis
3. Reported Side-Effect Detection
4. Personal Fit Score and Product Ranking
5. Label Quality Evaluation

### 3. Report
Contains the final project report, including the literature review, methodology, implementation, experimental results, discussion, limitations, and conclusion.

### 4. App Screen Recording
Demonstrates the end-to-end user experience, from profile personalization to product recommendations and review-based product insights.

## Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- Scikit-learn
- TF-IDF
- Logistic Regression
- RoBERTa
- MiniLM
- Rule-Based NLP
- Figma

## Experimental Results

| Experiment | Metric | Result |
|---|---|---:|
| Overall Sentiment | Macro-F1 | 0.780 |
| Aspect-Based Sentiment | Pair F1 | 0.599 |
| Side-Effect Detection | F1 | 0.608 |
| Aspect-Based Ranking | NDCG@5 | 0.887 |
| Full Personal Fit Score | NDCG@5 | 0.838 |
| Label Quality — RoBERTa | Cohen's Kappa | 0.758 |

## How to Run

1. Open the notebooks using Google Colab.
2. Upload the required datasets to Google Drive.
3. Update the dataset paths in the notebooks.
4. Install the required dependencies specified in the notebooks.
5. Execute the notebooks in their intended order, starting with preprocessing.
6. Review the generated experimental results.

## Limitations

Reported side effects reflect customer experiences and do not represent medically verified evidence. Further evaluation is required to improve detection accuracy and personalized ranking reliability.

## Author

Afrah Bashaddadah

Computer Science Department  
College of Engineering  
Effat University

Course: Natural Language Processing  
Instructor: Dr. Passent Elkafrawy  
Semester: Fall 2026
