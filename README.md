LANGUAGE DETECTION USING MACHINE LEARNING
==========================================

A supervised text classification project that reads a sentence and predicts
which of 17 languages it is written in, using CountVectorizer and
Multinomial Naive Bayes.


PROJECT OVERVIEW
----------------
Language detection is a common Natural Language Processing (NLP) task used in
translators, search engines and chat applications. In this project, a Naive
Bayes model is trained on text samples from many languages and then used to
predict the language of new, unseen text.


RESULTS
-------
Training accuracy        : 99.4%
Testing accuracy         : 97.2%
Languages                : 17
Total samples            : 10,000+
Training samples         : 7,752 (75%)
Testing samples          : 2,585 (25%)
Features (unique tokens) : 33,613


DATASET
-------
File    : Language Detection.csv
Columns : Text (the sentence) and Language (the label)
Languages: Arabic, Danish, Dutch, English, French, German, Greek, Hindi,
           Italian, Kannada, Malayalam, Portuguese, Russian, Spanish,
           Swedish, Tamil, Turkish


HOW IT WORKS
------------
Raw Text -> CountVectorizer -> Multinomial Naive Bayes -> Predicted Language

1. Load the data with Pandas.
2. Split into training (75%) and testing (25%) sets using train_test_split
   (random_state=37).
3. Convert text to numbers with CountVectorizer (Bag of Words).
4. Train a MultinomialNB classifier.
5. Combine the vectorizer and model into a Scikit-learn Pipeline so it can
   predict directly from raw text.
6. Evaluate with accuracy, confusion matrix and classification report.


EXAMPLE
-------
p.predict(['Hello, how are you'])           ->  ['English']
p.predict(['Bonjour, comment allez-vous?']) ->  ['French']


TECH STACK
----------
- Python
- Pandas
- Scikit-learn
- Google Colab / Jupyter Notebook


HOW TO RUN
----------
1. Install the requirements:
      pip install pandas scikit-learn notebook

2. Keep "Language Detection.csv" in the same folder as the notebook and
   change the file path in the notebook to:
      data = pd.read_csv("Language Detection.csv")

3. Open and run Language_Detection.ipynb.


PROJECT FILES
-------------
- Language_Detection.ipynb
- Language Detection.csv
- language_detection_poster.png
- README.txt


KEY LEARNINGS
-------------
- Converting text into numeric features using Bag of Words.
- How Naive Bayes works well for text classification.
- Using Pipelines to keep preprocessing and modelling together.
- Evaluating a model with a confusion matrix and classification report.


FUTURE IMPROVEMENTS
-------------------
- Try TF-IDF or character n-grams to improve accuracy on short text.
- Build a simple web app (Streamlit or Flask) for live predictions.
- Compare with other models such as Logistic Regression or SVM.


AUTHOR
------
Riya Rafeeque
BSc Multimedia Student
