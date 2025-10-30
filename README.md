# 💊 AI-Based Formulation Gap Identification and Prioritization System (FGIS)

This project introduces an AI-driven framework to automatically detect and rank missing formulations in India’s Essential Medicines List (NLEM) by comparing it with the WHO Essential Medicines List.  
It leverages Machine Learning and NLP models to identify medicine formulation gaps and generate a **Formulation Gap Priority Score (FGPS)** to assist healthcare policymakers.

---

## 🚀 Project Overview
India’s healthcare system faces formulation gaps where essential drugs are available in the list but missing in specific strengths, dosages, or forms.  
This project aims to:
- Compare WHO and Indian EML datasets to detect missing or incomplete formulations.  
- Analyze and rank medicines using **TF-IDF + Cosine Similarity**, **K-Means Clustering**, and a **Rule-Based FGPS model**.  
- Provide visual analytics on formulation availability and priority ranking.  
- Help policymakers address shortages efficiently through data-driven insights.

---

## 🔧 Technologies Used
- **Language:** Python 3.11  
- **Frameworks & Libraries:** Pandas, NumPy, scikit-learn, Matplotlib, Seaborn, NLTK  
- **Techniques:** NLP (TF-IDF, Cosine Similarity), Clustering (K-Means), Rule-Based Scoring  
- **Environment:** Jupyter Notebook (Anaconda)  
- **Dataset Sources:** WHO Essential Medicines List, NLEM 2022, CGHS  

---

## 📂 Project Structure
# 💊 AI-Based Formulation Gap Identification and Prioritization System (FGIS)

This project introduces an AI-driven framework to automatically detect and rank missing formulations in India’s Essential Medicines List (NLEM) by comparing it with the WHO Essential Medicines List.  
It leverages Machine Learning and NLP models to identify medicine formulation gaps and generate a **Formulation Gap Priority Score (FGPS)** to assist healthcare policymakers.

---

## 🚀 Project Overview
India’s healthcare system faces formulation gaps where essential drugs are available in the list but missing in specific strengths, dosages, or forms.  
This project aims to:
- Compare WHO and Indian EML datasets to detect missing or incomplete formulations.  
- Analyze and rank medicines using **TF-IDF + Cosine Similarity**, **K-Means Clustering**, and a **Rule-Based FGPS model**.  
- Provide visual analytics on formulation availability and priority ranking.  
- Help policymakers address shortages efficiently through data-driven insights.

---

## 🔧 Technologies Used
- **Language:** Python 3.11  
- **Frameworks & Libraries:** Pandas, NumPy, scikit-learn, Matplotlib, Seaborn, NLTK  
- **Techniques:** NLP (TF-IDF, Cosine Similarity), Clustering (K-Means), Rule-Based Scoring  
- **Environment:** Jupyter Notebook (Anaconda)  
- **Dataset Sources:** WHO Essential Medicines List, NLEM 2022, CGHS  

---

## 📂 Project Structure
├── data/
│ ├── WHO_EML.csv # WHO essential medicines data
│ ├── NLEM_2022.csv # Indian NLEM dataset
│ └── Cleaned_Medicines.csv # Final processed dataset
├── notebooks/
│ └── DS_project.ipynb # Main notebook with all steps
├── visuals/
│ └── graphs/ # EDA & model visualizations
├── report/
│ └── DSreport.pdf # IEEE-style project report
├── README.md
└── requirements.txt

## Implementation Steps
1. **Data Cleaning & Preprocessing:**  
   Handled duplicates, missing values, and standardized text using regex and `.replace()`.  
2. **Feature Engineering:**  
   Generated features like *Therapeutic Importance*, *Public Health Demand*, and *Availability Score*.  
3. **Modeling:**  
   Applied TF-IDF + Cosine Similarity, K-Means, and Rule-Based FGPS for ranking gaps.  
4. **Visualization:**  
   Used bar graphs, pie charts, and heatmaps to show medicine trends and priority scores.  



##  Results
- TF-IDF + Cosine Similarity achieved **Precision, Recall, F1 = 1.00**.  
- FGPS model identified **Abemaciclib 200mg Tablet** as the top priority missing formulation.  
- Visual insights highlighted formulation and availability trends across multiple therapeutic categories.



##  Future Enhancements
- Incorporate real-time data from hospitals and suppliers.  
- Integrate advanced NLP models (e.g., BERT, BioBERT).  
- Develop a web dashboard for live policy analysis.  
