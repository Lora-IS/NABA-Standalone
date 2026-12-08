# نبض النزيل | Nabd AlNazeel
### Arabic Hotel Review Sentiment Analysis

An Explainable Machine Learning Project for Arabic Hotel Reviews.

**Author:** Lora Al Mehthel  
**Date:** December 2026  
**Project:** Final Project – Machine Learning Workshop

---

## Overview

Nabd AlNazeel is an Arabic sentiment analysis project that uses Machine Learning to classify hotel reviews as either **Positive** or **Negative**.

The project uses more than 105,000 real-world Arabic hotel reviews from Booking.com, covering Modern Standard Arabic and different dialects.

The selected Logistic Regression model achieved **87.6% accuracy** on 20,497 previously unseen reviews.

In addition to sentiment classification, the project provides explainable predictions by highlighting the words and phrases that influence each decision.

## Live Demo

[Try Nabd AlNazeel](ADD_GITHUB_PAGES_URL_HERE)

## Key Features

- Arabic sentiment classification (Positive / Negative).
- 87.6% accuracy on unseen test data.
- Explainable predictions with word-level contribution highlighting.
- Arabic text preprocessing and normalization.
- Data leakage detection and prevention.
- Comparison of six Machine Learning configurations.
- Hyperparameter optimization using GridSearchCV.
- Interactive web application built with HTML, CSS, and JavaScript.
- Browser-based inference without requiring a backend server.

## Dataset

The primary dataset is the **Hotel Arabic-Reviews Dataset (HARD)**, containing 105,698 Arabic hotel reviews collected from Booking.com.

| Attribute | Details |
|---|---|
| Original Reviews | 105,698 |
| Cleaned Reviews | 102,484 |
| Positive Reviews | Ratings 4 and 5 |
| Negative Reviews | Ratings 1 and 2 |
| Countries | Saudi Arabia and UAE |
| Language | Arabic (MSA and dialects) |

Reviews with a rating of 3 were excluded.

The LABR Arabic Book Reviews dataset was also used for external evaluation to examine the model's ability to generalize to a different domain.

## Data Leakage Discovery

One of the most important findings was identifying automatically generated Booking.com phrases at the beginning of reviews.

Approximately **41.3% of the original reviews** contained these phrases, which were perfectly associated with their corresponding ratings.

This created data leakage, allowing the model to learn rating-related information instead of understanding the actual customer-written content.

| Experiment | Accuracy |
|---|---:|
| Model trained with leaked phrases | 94.3% |
| Evaluation on reviews containing these phrases | 99.2% |
| Leaked model evaluated on clean text | 86.8% |
| Model trained on clean text | **87.6%** |

**Solution:** Automatically generated phrases were removed from the beginning of reviews while preserving customer-written content.

This resulted in a more reliable evaluation.

## Methodology

The project followed a structured Machine Learning workflow:

1. **Data Exploration:** Analyzed review distributions, ratings, and text characteristics.
2. **Arabic Text Preprocessing:** Normalized Arabic letters, removed diacritics and elongation, and handled repeated characters.
3. **Data Cleaning:** Removed duplicates, conflicting labels, and automatically generated phrases.
4. **Data Splitting:** Reserved 20% of the cleaned dataset for final testing using stratified sampling.
5. **Feature Extraction:** Applied TF-IDF using word unigrams and bigrams.
6. **Model Comparison:** Evaluated six Machine Learning configurations using 5-fold Cross-Validation.
7. **Hyperparameter Tuning:** Optimized Logistic Regression using GridSearchCV.
8. **Final Evaluation:** Evaluated the selected model on the held-out test set.
9. **Deployment:** Exported model parameters for JavaScript-based inference.

## Model & Performance

The selected model is **Logistic Regression with TF-IDF word unigrams and bigrams**.

It was selected for its balance between predictive performance, computational efficiency, and interpretability.

### Final Test Results

| Metric | Score |
|---|---:|
| Accuracy | **87.6%** |
| F1-Score | 0.875 |
| Positive Precision | 0.874 |
| Positive Recall | 0.876 |
| Cross-Validation F1 | 0.873 |

**Test Set:** 20,497 reviews.

## Explainable AI

Nabd AlNazeel does more than return a sentiment label. It identifies the words and phrases that influence the prediction.

Each feature contributes to the decision through its TF-IDF value multiplied by its learned model weight.

Examples of influential features:

**Positive indicators:**
- ممتاز
- رائع
- جميل

**Negative indicators:**
- سيئه
- لا انصح
- لا يستحق

The application visually highlights words according to their contribution, helping users understand why a review was classified as positive or negative.

## Interactive Web Application

The project includes a standalone web application built with HTML, CSS, and JavaScript.

### Features

- Enter Arabic hotel reviews and analyze their sentiment.
- Display positive or negative predictions.
- Visualize word-level contributions.
- Show prediction probabilities.
- Try predefined sample reviews.
- Explore the data leakage discovery.
- View model comparisons and hotel review insights.

### Browser-Based Inference

The trained model was exported into JavaScript-compatible parameters, including:

- 60,000 vocabulary terms.
- IDF weights.
- Logistic Regression coefficients.

The application performs predictions directly in the browser without requiring a backend server.

**Validation against scikit-learn:**
- Maximum probability difference: 0.00001 across 300 reviews.
- Prediction agreement across 153 tested reviews.

## Hotel Review Insights

Keyword-based analysis revealed several patterns in customer feedback:

- Air conditioning was associated with negative sentiment in 69% of reviews mentioning it.
- Room and bed-related issues were frequently mentioned in negative reviews.
- Location, breakfast, and internet were mentioned more frequently in positive reviews.

These findings are based on descriptive keyword analysis, independently of the sentiment classifier.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming Languages | Python, JavaScript |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Feature Extraction | TF-IDF |
| Models | Logistic Regression, Linear SVM, Naive Bayes |
| Optimization | GridSearchCV |
| Evaluation | 5-Fold Cross-Validation |
| Visualization | Matplotlib |
| Notebook Environment | Google Colab |
| Web Development | HTML, CSS, JavaScript |
| Deployment | GitHub Pages |

## Project Files

The repository includes:

- **Python Notebook:** Data exploration, preprocessing, model comparison, training, hyperparameter tuning, and evaluation.
- **Interactive Web Application:** HTML, CSS, and JavaScript files for browser-based sentiment analysis.
- **Project Report:** Documentation of the methodology, experiments, results, and limitations.

## Limitations

- The model supports positive and negative sentiment only; neutral reviews were excluded.
- It is primarily trained for Arabic hotel reviews.
- The original dataset dates back to 2016.
- Accuracy decreased to 64.7% when evaluated on Arabic book reviews without retraining.
- Mixed opinions and inconsistent user ratings can lead to classification errors.

## References

**HARD – Hotel Arabic-Reviews Dataset**

Elnagar, A., Khalifa, Y. S., & Einea, A. (2018). *Hotel Arabic-Reviews Dataset Construction for Sentiment Analysis Applications.* Studies in Computational Intelligence, Volume 740.

**LABR – Large Scale Arabic Book Reviews Dataset**

Aly, M., & Atiya, A. (2013). *LABR: A Large Scale Arabic Book Reviews Dataset.* ACL.

## Author

**Lora Al Mehthel**

Information Systems Graduate | Machine Learning | Data Analytics

- GitHub: [Lora-IS](https://github.com/Lora-IS)
- Portfolio: [Personal Portfolio](https://lora-is.github.io/portfolio/)

---

Developed as the final project of a Machine Learning Workshop – December 2026.
