# SpamailShield

SpamailShield is a machine learning web application for detecting spam emails using advanced text preprocessing and a Random Forest classifier. The project includes a Flask web interface and a Jupyter notebook for model training and evaluation.

## Features
- Detects spam and ham (not spam) emails
- Uses TF-IDF vectorization with n-grams
- Hyperparameter tuning with GridSearchCV
- Enhanced text preprocessing (removes URLs, numbers, special characters, stopwords, and applies stemming)
- User-friendly web interface with modern design

## Project Structure
```
├── app.py                  # Flask web application
├── mail_data.csv           # Email dataset
├── spam.pkl                # Trained model (pickle)
├── vectorizer.pkl          # TF-IDF vectorizer (pickle)
├── SpamailShield.ipynb     # Jupyter notebook for training and evaluation
├── templates/
│   └── index.html          # Web app HTML template
```

## Setup Instructions
1. **Clone the repository:**
   ```
   git clone https://github.com/yourusername/SpamailShield.git
   cd SpamailShield
   ```
2. **Create and activate a virtual environment:**
   ```
   python -m venv .venv
   .venv\Scripts\activate   # On Windows
   source .venv/bin/activate # On Mac/Linux
   ```
3. **Install dependencies:**
   ```
   pip install -r requirements.txt
   ```
   If you don't have a `requirements.txt`, install manually:
   ```
   pip install flask scikit-learn pandas numpy nltk
   ```
4. **Download NLTK stopwords:**
   Run in Python:
   ```python
   import nltk
   nltk.download('stopwords')
   ```
5. **Run the web app:**
   ```
   python app.py
   ```
6. **Train or retrain the model:**
   Open and run `SpamailShield.ipynb` in Jupyter Notebook.

## Usage
- Open the web app in your browser (usually at http://127.0.0.1:5000/)
- Paste an email message and click "Analyze" to check if it's spam or ham.

## Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

## License
This project is licensed under the MIT License.
