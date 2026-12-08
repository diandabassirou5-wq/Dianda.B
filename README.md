# 👋 Bonjour, je suis Dianda Bassirou (Bass)

**Ingénieur Statisticien Économiste (ENSEA Abidjan) · Data Science, Machine Learning & Data Engineering**
📍 Ouagadougou, Burkina Faso · 🗣️ Français · English

J'analyse des données d'enquêtes statistiques, je construis des pipelines de données et je développe des modèles de machine learning, de l'estimation macroéconomique aux systèmes de prédiction.

---

## 🧭 Parcours

- **Assistant Technique, projet PHASAO (Banque Mondiale, hébergé à l'INSD)**, 08/2023 – 06/2026 : traitement et analyse d'enquêtes, production de rapports institutionnels (INSD/DSSE/SCEAM), puis personne ressource de l'INSD.
- **Club de Datascience et d'Anglais de l'ENSEA (2019-2021)** : compétitions de machine learning.

## 🛠️ Compétences

| Domaine | Outils |
|---|---|
| Programmation & data | Python, SQL, R, Stata, Big data |
| Machine learning | LightGBM, XGBoost, CatBoost, Optuna, SHAP, UMAP |
| Collecte & enquêtes | CSPro, Survey Solutions, Kobo, Excel / VBA |
| Statistiques & économétrie | SPAD, SPSS, EViews |
| Environnement | Jupyter, Google Colab |

## 🚀 Projets

### 🏇 TurfRank-Engine : prédiction de courses hippiques (trot)
Pipeline de *Learning to Rank* appliqué aux courses de trot PMU'B/LONAB.
- Base d'environ 150 000 lignes (2023-2026), nettoyage des valeurs sentinelles et feature engineering via une classe `TurfFeatureEngineer` (fit/transform, persistance joblib).
- Architecture à deux niveaux (stacking, trois modèles de base et un méta-modèle) : LGBMRanker, CatBoostRanker, classifieurs binaires et multiclasses.
- Optimisation par Optuna, interprétabilité par SHAP.
- Validation sans fuite de données : `GroupKFold` par course, découpage temporel, échantillonnage uniquement sur les plis d'entraînement.
- Scraper PDF dédié pour extraire les données pré-course depuis les publications hippiques.
- **Stack :** Python · LightGBM · XGBoost · CatBoost · Optuna · SHAP

## 🏆 Distinctions et compétitions

- 🥇 **1er Prix NLP 2022**, ENSEA
- Compétitions de ML sur **Zindi** ([mon profil](https://zindi.world/users/BD)) et **DPhi**
- Participation à des ateliers internationaux avec la Banque Mondiale, la BAD et la BCEAO

## 📫 Me contacter

- Zindi : https://zindi.world/users/BD


