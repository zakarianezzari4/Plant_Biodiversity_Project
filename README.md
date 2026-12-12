# Plant_Biodiversity_Pro# Plant_Biodiversity_Project

Analyse reproductible de données biologiques sur des plantes (TP1 : Recherche reproductible avec Git, GitHub et Jupyter).

**Auteur :** Nezzari Zakaria — **Enseignante :** Sekhri Roumeissa

## Objectif
Étudier la relation entre des variables environnementales (température, précipitations) et des traits des plantes (hauteur, surface foliaire, biomasse).

## Structure du dépôt
```
Plant_Biodiversity_Project/
├── data/        # données brutes (plant_data.csv)
├── notebooks/   # notebook Jupyter de l'analyse (analyse.ipynb)
├── results/     # tableaux et résultats chiffrés
├── figures/     # graphiques exportés
└── README.md
```

## Données
Fichier `data/plant_data.csv` (jeu **illustratif** généré pour le TP) :
Species, Site, Temperature, Rainfall, Height, Leaf_area, Biomass.

## Reproduire l'analyse
```
pip install pandas numpy matplotlib jupyter
jupyter notebook notebooks/analyse.ipynb   # puis Kernel -> Restart and Run All
```ject
