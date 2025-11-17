# Projet 3 IA Analyseur de CV
## 🤖 Analyseur Automatique de CV (NLP + IA)
Ce projet utilise l’IA pour analyser des CV PDF, extraire les informations clés, et donner un score général ainsi qu’un rapport d’améliorations.

## 🧠 Fonctionnalités principales

### 📄 Analyse du CV :
- Extraction du texte (PDF → texte)
- Détection :
  - Compétences techniquesCompétences techniques
  - Soft skills
  - Expériences
  - Formations
- Identification des mots-clés manquants
- Score global sur 100
  
## 🤝 Comparaison avec une offre :
- Upload d’une offre d’emploi
- Analyse des correspondances
- Matching CV ↔ Job

## 📊 Visualisations :
- Nuage de mots (WordCloud)
- Analyse des compétences détectées
- Score par catégorie
- Suggestion IA pour améliorer le CV

## Structure du Projet
```kotlin
cv_analyzer/
│── app.py
│── models/
│── data/
│── nlp/
│   ├── extract_text.py
│   ├── analyse.py
│── requirements.txt
│── README.md
```

## Stack technique
- Python
- Streamlit
- spaCy / Transformers
- pdfplumber
- scikit-learn
- Plotly

## 📥 Installation
``` bash
git clone https://github.com/votre_repo/cv_analyzer.git
cd cv_analyzer
pip install -r requirements.txt
```
Téléchargement du modèle spaCy
``` bash
python -m spacy download fr_core_news_md
```

### ▶️ Lancer l’application
``` bash
streamlit run app.py
```
