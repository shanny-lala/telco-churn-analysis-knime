<div align="center">

# Analyse du Churn Client Telecom
### Projet Data Mining avec KNIME Analytics Platform

![KNIME](https://img.shields.io/badge/KNIME-5.8.3-yellow?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Dataset-IBM%20Telco%20Churn-blue?style=for-the-badge)
![Lignes](https://img.shields.io/badge/Donnees-7%20043%20lignes-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Termine-brightgreen?style=for-the-badge)
![Licence](https://img.shields.io/badge/Licence-MIT-lightgrey?style=for-the-badge)

**Prediction et segmentation des clients susceptibles de resilier leur abonnement telecom**  
*Projet realise dans le cadre du module SID - ENI Ecole Nationale d'Informatique*

[Rapport complet](#rapport) • [Resultats](#resultats--metriques) • [Installation](#installation--utilisation)

</div>

---

## Presentation du projet

Ce projet de **Data Mining** analyse le comportement des **7 043 clients** d'un operateur telecom americain afin de :

- **Predire** si un client va resilier son abonnement (classification supervisee)
- **Segmenter** les clients en groupes homogenes (clustering non supervise)
- **Comparer** les performances de plusieurs algorithmes de Machine Learning

> **Technologie utilisee** : [KNIME Analytics Platform](https://www.knime.com/) — outil no-code/low-code leader du Data Mining visuel.

---

## Structure du projet

```
telco-churn-analysis-knime/
|
|-- data/
|   |-- WA_Fn-UseC_-Telco-Customer-Churn.csv   # Dataset IBM (7 043 clients, 21 variables)
|
|-- workflows/
|   |-- knime-workspace.zip                     # Workspace KNIME complet (ETL + ML)
|
|-- results/
|   |-- resultats_churn.xlsx                    # Resultats de prediction exportes
|
|-- docs/
|   |-- Rapport_DataMining_KNIME_ENI.pdf        # Rapport complet du projet
|
|-- screenshots/
|   |-- *.png                                   # Captures de chaque etape KNIME
|
|-- .gitignore
|-- README.md
```

---

## Dataset

| Attribut | Valeur |
|---|---|
| **Source** | [IBM Sample Data - Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) |
| **Lignes** | 7 043 clients |
| **Colonnes** | 21 variables |
| **Variable cible** | `Churn` (Yes / No) |
| **Taux de churn** | ~26.5% |

**Variables cles :** `gender`, `SeniorCitizen`, `tenure`, `PhoneService`, `InternetService`, `Contract`, `MonthlyCharges`, `TotalCharges`, `Churn`

---

## Architecture du workflow KNIME

Le projet est divise en **deux pipelines** principaux :

### Pipeline 1 — ETL et Preparation des donnees

```
CSV Reader -> Statistics -> Rule Engine -> Missing Value Handler -> Normalizer -> ...
```

![Workflow ETL complet](screenshots/Workflow%20ETL%20complet%20%E2%80%94%20noeuds%201%20a%207%20connectes%20et%20tous%20en%20vert.png)

> Toutes les etapes ETL connectees et validees (tous les noeuds en vert)

---

### Pipeline 2 — Modelisation Machine Learning

```
... -> Decision Tree Learner  -> Decision Tree Predictor  -> Scorer
    -> Random Forest Learner  -> Random Forest Predictor  -> Scorer
    -> K-Means                -> Silhouette Coefficient
    -> Excel Writer
```

![Workflow complet](screenshots/Workflow%20complet%20%E2%80%94%20tous%20les%20noeuds%20connectes%20et%20en%20vert.png)

> Workflow Machine Learning complet — modeles supervises et non supervises

---

## Resultats et Metriques

### Exploration des donnees

![Statistics](screenshots/Statistics%20%E2%80%94%20tableau%20des%20statistiques%20descriptives%20de%20toutes%20les%20colonnes.png)

*Statistiques descriptives completes de toutes les colonnes du dataset*

---

### Chargement des donnees

![CSV Reader](screenshots/CSV%20Reader%20%E2%80%94%20table%20de%20donnees%20(7%20043%20lignes%20x%2021%20colonnes).png)

*Table de donnees importee : 7 043 lignes x 21 colonnes*

---

### Ingenierie des features

![Rule Engine](screenshots/Rule%20Engine%20%E2%80%94%20regle%20creant%20la%20colonne%20Churn_Num%20(0%20ou%201).png)

*Regle de transformation : colonne `Churn` (Yes/No) -> `Churn_Num` (0/1)*

---

### Classification — Arbre de Decision

![Decision Tree](screenshots/Arbre%20de%20decision%20visualise%20%E2%80%94%20Decision%20Tree%20View%20avec%20branches%20et%20noeuds.png)

*Arbre de decision visualise avec branches, noeuds et feuilles*

![Scorer Decision Tree](screenshots/Scorer%20Decision%20Tree%20%E2%80%94%20matrice%20de%20confusion%20et%20metriques%20de%20performance.png)

*Matrice de confusion et metriques de performance — Decision Tree*

---

### Classification — Random Forest

![Scorer Random Forest](screenshots/Scorer%20Random%20Forest%20%E2%80%94%20matrice%20de%20confusion%20et%20metriques%20de%20performance.png)

*Matrice de confusion et metriques de performance — Random Forest*

---

### Courbe ROC — Comparaison des modeles

![ROC Curve](screenshots/Courbe%20ROC%20%E2%80%94%20comparaison%20Decision%20Tree%20vs%20Random%20Forest.png)

*Comparaison Decision Tree vs Random Forest — le Random Forest surpasse l'arbre de decision*

---

### Clustering — K-Means (k=3)

![K-Means](screenshots/K-Means%20%E2%80%94%20centres%20des%203%20clusters%20et%20repartition%20des%20clients.png)

*Centres des 3 clusters et repartition des clients par segment*

| Cluster | Profil |
|---|---|
| **Cluster 0** | Clients fideles, anciennete elevee, faible risque |
| **Cluster 1** | Clients recents, contrat mensuel, risque moyen |
| **Cluster 2** | Clients a risque eleve, mensualites elevees, churners potentiels |

---

### Evaluation du Clustering — Silhouette Coefficient

![Silhouette](screenshots/Silhouette%20Coefficient%20%E2%80%94%20evaluation%20de%20la%20qualite%20des%20clusters.png)

*Evaluation de la qualite de la segmentation par le coefficient de Silhouette*

---

### Export des resultats

![Excel Writer](screenshots/Excel%20Writer%20%E2%80%94%20fichier%20resultats_churn.xlsx%20genere.png)

*Export automatique des predictions vers `resultats_churn.xlsx`*

---

## Rapport

Le rapport complet est disponible dans [`docs/Rapport_DataMining_KNIME_ENI.pdf`](docs/Rapport_DataMining_KNIME_ENI.pdf).

Il contient :
- Contexte et objectifs du projet
- Description du dataset
- Methodologie ETL et preparation des donnees
- Detail des algorithmes utilises
- Analyse et interpretation des resultats
- Conclusions et perspectives

---

## Installation et Utilisation

### Prerequis
- [KNIME Analytics Platform 5.x](https://www.knime.com/downloads) (gratuit)
- Java 17+ (inclus dans KNIME)

### Etapes

**1. Cloner le depot**
```bash
git clone https://github.com/VOTRE_USERNAME/telco-churn-analysis-knime.git
cd telco-churn-analysis-knime
```

**2. Importer le workspace KNIME**
- Ouvrir KNIME Analytics Platform
- `File` -> `Import KNIME Workflow...`
- Selectionner `workflows/knime-workspace.zip`

**3. Configurer le chemin du dataset**
- Dans le workflow, double-cliquer sur le noeud **CSV Reader**
- Mettre a jour le chemin vers `data/WA_Fn-UseC_-Telco-Customer-Churn.csv`

**4. Executer le workflow**
- Clic droit sur le dernier noeud -> **Execute All**
- Les resultats seront generes dans `results/resultats_churn.xlsx`

---

## Technologies et Algorithmes

| Categorie | Technologie |
|---|---|
| **Plateforme** | KNIME Analytics Platform 5.8.3 |
| **ETL** | CSV Reader, Rule Engine, Missing Value Handler, Normalizer |
| **Classification** | Decision Tree, Random Forest |
| **Clustering** | K-Means (k=3) |
| **Evaluation** | ROC Curve, Scorer (Confusion Matrix), Silhouette Coefficient |
| **Export** | Excel Writer (.xlsx) |

---

## Auteur

**Shanny** — Etudiant en Informatique – ENI Ecole Nationale d'Informatique  
Projet realise dans le cadre du module **Systemes d'Information Decisionnels (SID)**

---

## Licence

Ce projet est sous licence [MIT](LICENSE).  
Le dataset est fourni par IBM et disponible sur [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).
