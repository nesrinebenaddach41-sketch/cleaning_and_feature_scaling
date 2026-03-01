# Data Cleaning and Feature Scaling

## 📌 Description
Ce projet fait partie du **Checkpoint 8 : Focus on Preprocessing** de GoMyCode.  
Il illustre les étapes essentielles de **prétraitement des données** avant la modélisation en Machine Learning.

## 🛠 Étapes principales
1. **Chargement des données**  
   - Importation du dataset avec `pandas`.

2. **Nettoyage des données**  
   - Gestion des valeurs manquantes (imputation par moyenne, médiane, mode).  
   - Suppression des doublons.  
   - Correction des formats incohérents (dates, chaînes de caractères).

3. **Encodage des variables catégorielles**  
   - `LabelEncoder` pour transformer des catégories en valeurs numériques.  
   - `OneHotEncoder` ou `pd.get_dummies` pour créer des variables binaires.

4. **Feature Scaling**  
   - **Standardization (Z-score)** : mise à l’échelle avec moyenne = 0 et variance = 1.  
   - **Min-Max Normalization** : mise à l’échelle dans une plage [0,1].  

5. **Vérification finale**  
   - Utilisation de `df.describe()` pour contrôler la distribution des variables après preprocessing.

## 📂 Structure du projet
- `data_cleaning.ipynb` → Notebook avec les étapes de nettoyage.  
- `feature_scaling.ipynb` → Notebook avec les techniques de mise à l’échelle.  
- `README.md` → Documentation du projet.  

## 🚀 Technologies utilisées
- Python  
- Pandas  
- NumPy  
- Scikit-learn  

## ✅ Objectif
Préparer des données **propres, cohérentes et normalisées** afin d’améliorer la performance des modèles de Machine Learning.
