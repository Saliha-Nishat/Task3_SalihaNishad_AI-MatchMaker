# AI_MatchMaker: Tech Stack Career Recommender

AI_MatchMaker is an intelligent career recommendation engine that aligns your technical skill set with modern job roles using TF-IDF vectorization and cosine similarity. Built using Python, Scikit-learn, and Streamlit, it provides a data-driven approach to understanding how your current skills map to different professional paths.

## 🚀 Features

* **Skill-to-Role Mapping:** Uses `TfidfVectorizer` to convert job role competencies and your skill profile into mathematical vectors.
* **Similarity Analysis:** Calculates cosine similarity to determine how well your skill set aligns with various tech roles (e.g., DevOps, Data Scientist, Cloud Architect).
* **Interactive Interface:** A user-friendly, web-based dashboard powered by **Streamlit**.
* **Tailored Insights:** Provides alignment percentages and identifies specific shared skills for each recommended role.

## 🛠 Tech Stack

* **Language:** Python
* **Machine Learning:** Scikit-learn (`TfidfVectorizer`, `cosine_similarity`)
* **Data Manipulation:** Pandas
* **Frontend/UI:** Streamlit
* **Deployment Helper:** Pyngrok (for tunneling in development environments like Google Colab)

## 📋 How It Works

1. **Ingestion:** The app takes your comma-separated list of technical skills.
2. **Vectorization:** It transforms your skills and a dataset of job requirements into TF-IDF vectors.
3. **Scoring:** It computes the cosine similarity between your vector and the job requirement vectors.
4. **Ranking:** It sorts and returns the top $N$ roles based on their angular alignment with your profile.

## 💻 Setup & Installation

To run this application locally or in a notebook environment:

1. **Clone this repository:**
```bash
git clone https://github.com/yourusername/AI_MatchMaker.git
cd AI_MatchMaker

```


2. **Install dependencies:**
```bash
pip install pandas scikit-learn streamlit pyngrok

```


3. **Run the application:**
```bash
streamlit run app.py

```



## ⚙️ Configuration (Colab)

If you are running this in Google Colab, ensure you have set your `NGROK_AUTH_TOKEN` in the Colab Secrets manager to allow the application to tunnel to a public URL.

## 👤 Author

Saliha Nishad farid

---

*Would you like me to add a section on how to customize the `raw_skills` dataset to include more job roles?*
