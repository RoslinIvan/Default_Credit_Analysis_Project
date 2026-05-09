# Analyse des Défauts de Paiement des Clients de Cartes de Crédit & Segmentation Client

## 📌 Description du Projet

Ce projet porte sur l’analyse exploratoire, la réduction de dimensionnalité et la segmentation des clients à partir du dataset **Default of Credit Card Clients** provenant du dépôt UCI Machine Learning Repository.

L’objectif principal est de mieux comprendre les comportements financiers des clients, d’identifier les facteurs associés aux défauts de paiement et d’appliquer des techniques de Machine Learning non supervisé pour segmenter les clients selon leurs profils.

Le projet comprend :

- Le nettoyage et prétraitement des données
- L’analyse exploratoire des données (EDA)
- L’analyse statistique
- La réduction de dimensionnalité (PCA et ACM)
- La segmentation des clients avec :
  - K-Means
  - Classification Hiérarchique Ascendante (CHA)

---

## 📂 Dataset

Dataset utilisé : **Default of Credit Card Clients Dataset**

Source : UCI Machine Learning Repository

Le dataset contient des informations sur :

- Le montant du crédit accordé
- Les données sociodémographiques
- Les historiques de paiement
- Les montants dus
- Les montants remboursés
- Le statut de défaut de paiement

Nombre total d’observations : **30 000 clients**

---

## 🛠️ Technologies et Bibliothèques Utilisées

### Langage
- Python

### Bibliothèques principales
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- scipy
- prince
- plotly
- ydata-profiling
- ucimlrepo

---

## 📊 Pipeline du Projet

### 1️⃣ Collecte des données
- Téléchargement du dataset avec `ucimlrepo`

### 2️⃣ Nettoyage et Prétraitement
- Renommage des colonnes
- Suppression des doublons
- Vérification des valeurs manquantes
- Gestion des incohérences
- Traitement des anomalies des statuts de paiement

### 3️⃣ Analyse Exploratoire des Données (EDA)
- Analyse des distributions
- Analyse des corrélations
- Étude des variables sociodémographiques
- Analyse des comportements de paiement
- Analyse de la variable cible

### 4️⃣ Analyse Statistique
- Statistiques descriptives
- Test du Chi-deux
- Matrice de corrélation

### 5️⃣ Réduction de Dimensionnalité

#### 🔹 ACP (Analyse en Composantes Principales)
Application de la PCA sur les variables numériques afin de réduire la dimension des données tout en conservant un maximum d’information.

#### 🔹 ACM (Analyse des Correspondances Multiples)
Application de l’ACM sur les variables catégorielles liées aux statuts de paiement.

---

## 🤖 Clustering et Segmentation

### 🔹 K-Means
Utilisation de l’algorithme K-Means pour identifier les groupes de clients similaires.

### 🔹 Classification Hiérarchique Ascendante (CHA)
Application du clustering hiérarchique avec la méthode de Ward afin de segmenter les clients selon leurs comportements financiers.

---

## 📈 Visualisations Réalisées

Le projet inclut plusieurs visualisations :

- Histogrammes
- Boxplots
- Countplots
- Heatmaps de corrélation
- Scatterplots
- Diagrammes circulaires
- Cercle des corrélations PCA
- Évaluation des clusters
- Matrice de confusion

---

## 📊 Analyses Réalisées

- Distribution du montant de crédit
- Distribution des âges
- Analyse des statuts de paiement
- Analyse des montants dus et remboursés
- Étude des corrélations
- Segmentation des clients
- Analyse du risque de défaut de paiement

---

## 🎯 Objectifs du Projet

- Comprendre le comportement financier des clients
- Identifier les facteurs liés aux défauts de paiement
- Appliquer des techniques de Machine Learning non supervisé
- Réaliser une segmentation client
- Mettre en pratique les techniques de réduction de dimensionnalité

---

## 📌 Résultats Principaux

Les analyses ont montré des relations importantes entre :

- Les retards de paiement
- Les montants dus
- Les comportements de remboursement
- Le risque de défaut de paiement

Les techniques de clustering ont également permis d’identifier plusieurs profils de clients présentant des comportements financiers distincts.

---

## 🔮 Améliorations Futures

- Ajouter des modèles supervisés de Machine Learning
- Comparer plusieurs algorithmes de clustering
- Déployer le projet avec Streamlit
- Créer un dashboard interactif
- Effectuer du Feature Engineering
- Optimiser les performances des modèles

---

## 👨‍💻 Auteur

**Roslin Ivan JOUANANG KOMGUEP**
