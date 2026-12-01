# TP Big Data

Travaux pratiques consacrés au traitement et à l’analyse de données avec **Python, Hadoop et Apache Spark**.

## Contenu

| Partie | Sujet | Fichiers |
| --- | --- | --- |
| TP1 | Comptage de mots : Python séquentiel, MapReduce, Hadoop et PySpark | [Python et Hadoop](TP1%20BigData.ipynb) · [Version Spark](TP1_BigData_Spark.ipynb) |
| TP2 | Analyse des accidents routiers en Australie du Sud avec les RDD, DataFrames et Spark SQL | [TP2_Big_Data](TP2_Big_Data/) |
| TP3 — Small Data | Classification des AVC et interprétation des modèles avec SHAP, LIME et ELI5 | [TP3 Small Data](TP3%20Small%20Data/) |
| TP3 — Big Data | Analyse de la mortalité par cancer et prévisions temporelles avec Spark SQL et Spark ML | [TP3 Big Data](TP3%20Big%20Data/) |

Les TP3 suivent la pipeline : **Data → EDA → Prétraitement → Transformation → ML → Évaluation**.

## Prérequis

- Python 3.10 ou supérieur et Jupyter Notebook, ou VS Code avec l’extension Jupyter.
- Java 17 et PySpark pour les parties Spark.
- Hadoop pour la partie Hadoop du TP1.
- `uv` pour les cellules d’installation des dépendances des TP3.

## Utilisation

1. Cloner le dépôt et ouvrir le notebook souhaité.
2. Sélectionner l’environnement Python contenant les dépendances nécessaires.
3. Vérifier les chemins des données et la configuration de Java (`JAVA_HOME`).
4. Exécuter les cellules dans l’ordre.

Les jeux de données des TP2 et TP3 sont fournis dans leurs sous-dossiers respectifs.
