# 🏡 Airbnb Review Summarization and Sentiment Analysis using NLP & Transformers

## 📌 Project Overview

This project performs **Airbnb customer review analysis** using Natural Language Processing (NLP) and Transformer models. It automatically cleans customer reviews, analyzes sentiment, generates concise summaries, and extracts important keywords from each review.

The project combines traditional NLP techniques with modern Transformer-based models such as **BERT** and **T5** to better understand customer feedback.

---

## 🚀 Features

- 📄 Load Airbnb review dataset
- 🧹 Text preprocessing
  - Lowercase conversion
  - HTML tag removal
  - Stopword removal
  - Tokenization
  - Punctuation removal
- 🤖 BERT Embedding Generation
- 😊 Sentiment Analysis using Hugging Face Transformers
- ✍️ Review Summarization using T5
- 🔍 Keyword Extraction using TF-IDF
- ☁️ Word Cloud Visualization
- 📊 Sentiment Distribution Visualization

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- NLTK
- BeautifulSoup
- Scikit-learn
- Hugging Face Transformers
- PyTorch
- Matplotlib
- Seaborn
- WordCloud

---

## 📂 Dataset

Dataset Source:

**Inside Airbnb**

https://insideairbnb.com/get-the-data/

The project uses the **reviews.csv** dataset containing Airbnb customer reviews.

---

## 📁 Project Structure

```
Airbnb-Review-Summarization/
│
├── Airbnb_Review_Summarization.ipynb
├── reviews.csv
├── README.md
└── requirements.txt
```

---

## ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Airbnb-Review-Summarization.git
```

Go to the project directory

```bash
cd Airbnb-Review-Summarization
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

Open the notebook

```bash
jupyter notebook
```

Run

```
Airbnb_Review_Summarization.ipynb
```

---

## 🔄 Workflow

```
Dataset
    │
    ▼
Text Cleaning
    │
    ▼
BERT Embeddings
    │
    ├────────► Sentiment Analysis
    │
    ├────────► Review Summarization (T5)
    │
    └────────► Keyword Extraction (TF-IDF)
                │
                ▼
      Visualization & Results
```

---

## 📊 Output

The project generates:

- Cleaned Reviews
- Sentiment Label
- Sentiment Score
- Review Summary
- Key Topics
- Word Cloud
- Sentiment Distribution Graph

---

## 📸 Sample Output

| Review | Summary | Sentiment | Keywords |
|---------|---------|-----------|-----------|
| Excellent host and clean room. | Clean room with excellent host. | Positive | clean, host, room |

---

## 🎯 Applications

- Customer Feedback Analysis
- Hotel Review Analysis
- Opinion Mining
- Tourism Analytics
- Business Intelligence
- NLP Research

---

## 📈 Future Improvements

- Fine-tune BERT for Airbnb reviews
- Use BART or Pegasus for better summarization
- Deploy using Streamlit or Flask
- Add Aspect-Based Sentiment Analysis
- Build an interactive dashboard

---

## 👨‍💻 Author

**Thariq Arsath**

B.Sc Artificial Intelligence & Machine Learning

GitHub: https://github.com/yourusername

---

## 📄 License

This project is licensed under the MIT License.
