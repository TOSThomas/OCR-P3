<div align="center">
  <a href="https://openclassrooms.com">
    <img src="https://upload.wikimedia.org/wikipedia/fr/0/0d/Logo_OpenClassrooms.png?utm_source=fr.wikipedia.org&utm_campaign=imageinfo&utm_content=thumbnail_unscaled" alt="Logo" width="80" height="80">
  </a>
  <h3 align="center">OCR Projet 3 - Seattle</h3>
  <p align="center">
    Anticiper les besoins en consommations (CO2 et énergie) de bâtiments
    <br />
    <a href="./"><strong>Explore »</strong></a>
  </p>
</div>

## Présentation
Seattle souhaite prédire la consommation énergétique ainsi que les émissions de CO2 de tous les bâtiments non résidentiels.
Le projet consiste en l'entraînement d'un modèle ML pour répondre aux attentes de la ville.

**Objectifs :**
- Analyse exploratoire des fichiers
- Feature Engineering
- Préparation des features
- Comparaison de différents modèles
- Optimisation et interprétation des résultats

## Technologies & bibliothèques
**Technologies :**
* [![Python][Python]][Python-url]
* [![uv][uv]][uv-url]
  
**Bibliothèques principales :**
* **Machine Learning :** Scikit-learn, XGBoost
* **Manipulation de données :** Pandas, NumPy
* **Visualisation :** Matplotlib, Seaborn

## Entraînement
**Modèles testés :** 
* Régression Linéaire
* Random Forest
* XGBoost

**Modèle retenu :** XGBoost

**Choix des hyperparamètres :**
* learning_rate : 0.1
* max_depth : 5
* n_estimators : 300
* subsample : 1.0

## Installation

Installer les dépendances via uv :
```
uv sync --locked
```
Ouvrir le fichier `.ipynb` et sélectionner l'environnement virtuel `.venv` comme Kernel.

## Ressources
| Fichiers | Lignes |
|----------|--------|
|`2026_Building_Energy.csv`| 3377 lignes |

<br />**Auteur :** Thomas TOUFFIC - [@TOSThomas](https://github.com/TOSThomas)

[uv]: https://img.shields.io/badge/uv-DE5FE9?style=for-the-badge&logo=uv&logoColor=white
[uv-url]: https://docs.astral.sh/uv/

[Python]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/