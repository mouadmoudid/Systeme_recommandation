<div align="center">

<img src="docs/images/logo-emsi.png" alt="Logo de l'EMSI" width="300">

# Système de recommandation e-commerce

**Recommandations de produits personnalisées à partir d'avis Amazon, avec Spark et Streamlit**

Projet de Fin d'Année, EMSI, filière Ingénierie Informatique et Réseaux (IIR), 2024-2025

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-MLlib-E25A1C?logo=apachespark&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)

<img src="docs/images/accueil.png" alt="Page d'accueil de l'application" width="850">

</div>

## Sommaire

- [Présentation](#présentation)
- [Fonctionnalités](#fonctionnalités)
- [Aperçu](#aperçu)
- [Fonctionnement](#fonctionnement)
- [Installation](#installation)
- [Données](#données)
- [Utilisation](#utilisation)
- [Modèle et évaluation](#modèle-et-évaluation)
- [Structure du projet](#structure-du-projet)
- [Limites connues](#limites-connues)
- [Perspectives](#perspectives)
- [Auteurs et encadrement](#auteurs-et-encadrement)

## Présentation

Plus un catalogue e-commerce grandit, plus il est difficile d'y trouver un produit adapté. Ce projet analyse les notes laissées par les clients pour proposer à chacun une sélection personnalisée.

L'application combine deux approches :

- **le filtrage collaboratif** : l'algorithme ALS de Spark MLlib prédit la note qu'un utilisateur donnerait à un produit, à partir des notes de l'ensemble des utilisateurs ;
- **la similarité de contenu** : les produits proches sont retrouvés en comparant leurs titres.

Quatre catégories d'avis Amazon sont prises en charge : Industrie & Science, Tout l'automobile, Univers créatif et Mobile & Technologie.

## Fonctionnalités

| Page | Contenu |
|---|---|
| **Connexion** | Choix d'une catégorie et saisie d'un identifiant utilisateur présent dans les données |
| **Tableau de bord, mode Utilisateur** | Historique des avis et 10 recommandations personnalisées avec note prédite |
| **Tableau de bord, mode Produit** | Recherche d'un produit, statistiques, avis détaillés et produits similaires |
| **Statistiques globales** | Nombre d'utilisateurs, de produits et d'avis, distribution des notes, top 10 et derniers avis |
| **Analyse temporelle** | Activité sur une période choisie et produits les plus commentés |
| **Paramètres du modèle** | RMSE, MAE, précision, rappel, F1 et statistiques de la catégorie |

Les historiques, recommandations et données affichés peuvent être téléchargés en CSV.

## Aperçu

Captures issues du rapport de projet, réalisées avec le jeu de données complet.

| Connexion | Tableau de bord |
|:---:|:---:|
| <img src="docs/images/connexion.png" alt="Formulaire de connexion" width="420"> | <img src="docs/images/tableau-de-bord.png" alt="Tableau de bord d'un utilisateur" width="420"> |
| **Recommandations personnalisées** | **Recherche d'un produit** |
| <img src="docs/images/recommandations.png" alt="Liste des produits recommandés avec leur note prédite" width="420"> | <img src="docs/images/recherche-produit.png" alt="Statistiques et avis d'un produit" width="420"> |
| **Statistiques globales** | **Analyse temporelle** |
| <img src="docs/images/statistiques.png" alt="Statistiques et distribution des notes" width="420"> | <img src="docs/images/activite.png" alt="Nombre d'avis par jour" width="420"> |

## Fonctionnement

```mermaid
flowchart LR
    A["Avis bruts<br/>data/raw/*.txt"] -->|"src/preprocessing*.py<br/>pandas"| B["CSV structurés<br/>data/processed/*.csv"]
    B -->|PySpark| C["Nettoyage"]
    C --> D["Modèle ALS<br/>Spark MLlib"]
    C --> E["Similarité des titres<br/>fuzzywuzzy"]
    C --> F["Statistiques<br/>Spark SQL"]
    D --> G["Interface Streamlit"]
    E --> G
    F --> G
```

1. Les scripts de prétraitement convertissent les avis bruts en CSV.
2. L'application charge le CSV de la catégorie et écarte les avis sans note, sans prix, sans produit ou sans utilisateur.
3. Le modèle ALS est entraîné à la première ouverture d'une catégorie, puis gardé en cache.

## Installation

### Prérequis

- **Python 3** avec `pip`
- **Java**, requis par Spark (17 ou plus récent pour Spark 4)
- De la mémoire disponible : l'application autorise Spark à utiliser jusqu'à 8 Go (réglable dans `get_spark()`, `streamlit/app.py`)

### Étapes

```bash
git clone https://github.com/mouadmoudid/Systeme_recommandation.git
cd Systeme_recommandation

python -m venv venv
source venv/bin/activate      # Linux / macOS
venv\Scripts\activate         # Windows

pip install -r requirements.txt
pip install fuzzywuzzy plotly matplotlib
```

> La seconde commande `pip` est nécessaire : ces trois bibliothèques sont utilisées par l'application mais absentes de `requirements.txt`.

## Données

> [!IMPORTANT]
> Le dépôt ne contient que quelques avis d'exemple par catégorie (2 à 4) et des CSV vides. Ces exemples montrent le format attendu, mais **ne suffisent pas à entraîner le modèle** : après la connexion, l'application affiche l'erreur `No ratings available`. Il faut d'abord fournir des données complètes.

Le projet utilise des avis Amazon au format texte publié par [Stanford SNAP](https://snap.stanford.edu/data/web-Amazon.html). Chaque avis est un bloc de lignes, séparé du suivant par une ligne vide :

```text
product/productId: B000GKXY4S
product/title: Crazy Shape Scissor Set
product/price: unknown
review/userId: A1QA985ULVCQOB
review/profileName: Carleen M. Amadio "Lady Dragonfly"
review/helpfulness: 2/2
review/score: 5.0
review/time: 1314057600
review/summary: Fun for adults too!
review/text: I really enjoy these scissors...
```

La page de SNAP décrit les fichiers par catégorie, mais leurs liens de téléchargement peuvent ne plus être actifs. Tout fichier respectant ce format convient. Le fichier `Cell_Phones_&_Accessories.txt` de SNAP est à renommer en `Cell_Phones.txt`.

> Référence du jeu de données : J. McAuley et J. Leskovec, *Hidden factors and hidden topics: understanding rating dimensions with review text*, RecSys, 2013.

Remplacez les fichiers de `data/raw/` en gardant leurs noms, puis lancez le script de chaque catégorie **depuis la racine du projet** :

| Catégorie | Fichier brut | Commande | CSV produit |
|---|---|---|---|
| Industrie & Science | `Industrial_&_Scientific.txt` | `python src/preprocessing.py` | `industrial_cleaned.csv` |
| Tout l'automobile | `Automotive.txt` | `python src/preprocessing1.py` | `automotive.csv` |
| Univers créatif | `Arts.txt` | `python src/preprocessing2.py` | `arts.csv` |
| Mobile & Technologie | `Cell_Phones.txt` | `python src/preprocessing3.py` | `Cell_Phones.csv` |

Dans le rapport, la catégorie Industrie & Science compte 26 118 utilisateurs, 17 060 produits et 86 399 avis après nettoyage.

## Utilisation

Depuis la racine du projet :

```bash
streamlit run streamlit/app.py
```

1. Ouvrez [http://localhost:8501](http://localhost:8501) et cliquez sur **Se connecter**.
2. Choisissez une catégorie.
3. Saisissez un identifiant de la colonne `user_id` du CSV correspondant. Choisissez un utilisateur ayant **au moins 5 avis avec prix**, sinon il est écarté du modèle et son tableau de bord reste vide.
4. Naviguez entre les pages avec le menu latéral.

La première connexion à une catégorie est plus longue, car le modèle est entraîné à ce moment-là.

## Modèle et évaluation

| Paramètre ALS | Valeur |
|---|---|
| `rank` (facteurs latents) | 20 |
| `maxIter` | 20 |
| `regParam` | 0.1 |
| `nonnegative` | `True` |
| `implicitPrefs` | `False` (notes explicites) |
| `coldStartStrategy` | `drop` |

Seuls les utilisateurs et les produits ayant au moins 5 avis sont conservés. Le modèle est entraîné sur 80 % des données et évalué sur les 20 % restants :

- **RMSE et MAE** mesurent l'écart entre la note prédite et la note réelle ;
- **précision, rappel et F1** considèrent un produit comme pertinent à partir de 4/5.

Les résultats dépendent des données fournies et s'affichent dans la page **Paramètres du modèle**.

> Les scores du rapport (RMSE 0,10, précision 92 %, rappel 88 %, F1 90 %) proviennent d'une version antérieure du code. L'erreur y était mesurée sur les données d'entraînement, et la précision, le rappel et le F1 étaient des valeurs fixes. Ils ne sont donc pas comparables à ceux de la version actuelle.

## Structure du projet

```text
Systeme_recommandation/
├── data/
│   ├── raw/                  # Avis bruts (exemples)
│   └── processed/            # CSV générés par le prétraitement
├── docs/images/              # Images de ce README
├── images/                   # Images utilisées par l'application
├── notebooks/                # Notebooks (vides pour l'instant)
├── src/
│   └── preprocessing*.py     # Un script de conversion par catégorie
├── streamlit/
│   ├── app.py                # Application principale
│   └── last.py               # Autre variante de l'application
└── requirements.txt
```

## Limites connues

- La connexion vérifie seulement que l'identifiant existe dans les données. Il n'y a pas de mot de passe : l'application est une démonstration, à ne pas exposer telle quelle.
- Un utilisateur ayant trop peu d'avis ne reçoit pas de recommandation (démarrage à froid).
- Les chiffres de la page d'accueil (« 500K+ produits », etc.) sont écrits dans le code et non calculés.
- Kafka, Hadoop HDFS et Elasticsearch font partie de l'architecture décrite dans le rapport, mais ne sont pas présents dans ce dépôt. Spark s'exécute en mode local.

## Perspectives

- Intégrer Kafka, HDFS et Elasticsearch pour le temps réel, le stockage distribué et la recherche
- Enrichir le filtrage par contenu avec les descriptions et les avis (TF-IDF, embeddings)
- Tester des modèles de recommandation par apprentissage profond
- Expliquer à l'utilisateur pourquoi un produit lui est recommandé
- Déployer l'application sur un cluster cloud

## Auteurs et encadrement

- **Mohammed El Khayati**
- **Mouad Moudid**

Projet encadré par **Oussama Elgerari**, École Marocaine des Sciences de l'Ingénieur (EMSI).
