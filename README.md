# Global-Supply-Chain-Analytics
Analyse Big Data du commerce international et des performances logistiques avec MongoDB, PySpark, K-Means et Power BI.

# 🌍 Global Supply Chain Analytics

## Analyse Big Data du commerce international et des performances logistiques

### 📌 Présentation du projet

Ce projet consiste à analyser les échanges commerciaux internationaux et les performances logistiques de 10 pays afin d'identifier leurs profils et d'étudier les relations entre commerce international et efficacité logistique.

Il mobilise des technologies Big Data, des méthodes de Machine Learning et des outils de visualisation pour transformer des données hétérogènes en informations exploitables.

### 🎯 Problématique

Comment exploiter les données du commerce international et les indicateurs logistiques pour identifier les pays les plus performants et comprendre les facteurs associés à leur performance ?

### 🌐 Périmètre de l'étude

- **Pays étudiés :** France, Allemagne, Espagne, Pays-Bas, États-Unis, Brésil, Chine, Japon, Maroc et Afrique du Sud.
- **Période commerciale :** 2018–2025.
- **Flux étudiés :** importations et exportations.
- **Sources :** UN Comtrade et Banque mondiale (Logistics Performance Index – LPI).

### 🛠️ Technologies utilisées

- Python et Pandas : collecte et préparation des données.
- MongoDB Atlas : stockage et intégration des données avec un pipeline d'agrégation et `$lookup`.
- PySpark : traitement, agrégations et préparation des données.
- Machine Learning : segmentation K-Means et expérimentation de régression linéaire.
- Power BI : tableaux de bord interactifs et visualisation.

### ⚙️ Architecture du projet

1. Collecte des données depuis UN Comtrade et la Banque mondiale.
2. Préparation et harmonisation des données avec Python.
3. Stockage et jointure des collections dans MongoDB.
4. Traitement et analyse avec PySpark.
5. Segmentation des pays avec K-Means.
6. Analyse exploratoire des relations entre commerce et logistique.
7. Création de tableaux de bord avec Power BI.

### 📓 Notebooks du projet

Les notebooks sont disponibles dans le dossier [`notebooks/`](./notebooks/).

| Notebook | Description |
|---|---|
| `01_Collecte_Donnees_Supply_Chain.ipynb` | Collecte et préparation des données UN Comtrade et World Bank LPI. |
| `02_MongoDB_Jointure_Supply_Chain.ipynb` | Stockage des données et intégration avec un pipeline d'agrégation MongoDB `$lookup`. |
| `03_Traitement_PySpark_Supply_Chain.ipynb` | Traitements analytiques, agrégations et Machine Learning avec PySpark. |

Les notebooks sont présentés dans l'ordre logique de réalisation du projet.

### 📂 Jeux de données

Les fichiers Excel utilisés pour les analyses et la restitution sont disponibles dans le dossier [`data/`](./data/).

| Fichier | Contenu |
|---|---|
| `Donnees_Supply_Chain_PowerBI.xlsx` | Trade_Annuel et Indicateurs_Annuels |
| `Performance_Logistique_LPI.xlsx` | Performance_LPI |
| `Resultats_Machine_Learning.xlsx` | Clusters_Pays et Profils_Clusters |

Ces fichiers regroupent les données préparées pour les tableaux de bord Power BI et les résultats des analyses de Machine Learning.

### 📊 Analyses réalisées

- Évolution des exportations et importations.
- Calcul du solde commercial.
- Analyse des indicateurs de performance logistique.
- Segmentation des pays en trois groupes avec K-Means.
- Étude des corrélations entre LPI et échanges commerciaux.
- Expérimentation d'un modèle de régression linéaire.

### 🖥️ Tableaux de bord Power BI

#### 1. Vue générale du commerce international

![Vue générale du commerce international](./dashboards/dashboard_vue_generale.png)

#### 2. Segmentation des pays — K-Means

![Segmentation des pays - K-Means](./dashboards/dashboard_segmentation_kmeans.png)

#### 3. Analyse commerce & logistique

![Analyse commerce et logistique](./dashboards/dashboard_analyse_commerce_logistique.png)

### 📑 Présentation du projet

[📥 Télécharger la présentation de soutenance (PowerPoint)](./Présentation_Global_Supply_Chain_Analytics.pptx)

### 📈 Résultats principaux

La segmentation K-Means a permis d'identifier trois profils logistiques parmi les dix pays étudiés :

- Groupe 1 : sept pays présentant les scores logistiques moyens les plus élevés.
- Groupe 2 : deux pays présentant des performances intermédiaires.
- Groupe 3 : un pays présentant un profil logistique plus faible.

L'analyse met également en évidence des corrélations positives entre le score LPI et les volumes d'exportation et d'importation. Ces relations ne démontrent toutefois pas un lien de causalité.

### ⚠️ Limites de l'étude

La disponibilité des indicateurs LPI varie selon les pays et les années. Sur les 160 flux commerciaux étudiés, 38 disposent d'une correspondance avec les données logistiques.

L'expérimentation de régression linéaire présente des limites liées notamment à la taille réduite de l'échantillon et à la diversité économique des pays.

### 🚀 Perspectives

- Enrichir les données avec d'autres indicateurs économiques.
- Étendre l'étude à davantage de pays.
- Améliorer les modèles prédictifs.
- Développer des analyses temporelles plus approfondies.

---

**Projet réalisé dans le cadre d'une démarche d'analyse Big Data et de Data Analytics.**
