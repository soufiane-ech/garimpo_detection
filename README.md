# Détection du garimpo par deep learning : préparation des données Sentinel-1 / Sentinel-2

Pipeline de collecte et de préparation d'un dataset pour la détection de garimpos (orpaillage illégal) sur le rio Madeira (région de Manicoré, Amazonie, Brésil).

## Principe

Les images optiques (CBERS-4) sont inutilisables sous les nuages. On utilise donc **Sentinel-1** (radar, insensible aux nuages) comme donnée d'entrée du modèle. Le radar est difficile à interpréter (speckle, pas de sillages visibles) : on lui associe **Sentinel-2**, utilisé uniquement comme support visuel pour l'annotation.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `GEE_code.js` | Pipeline Google Earth Engine : recherche des paires S1/S2 et export GeoTIFF à 6 bandes |
| `Sentinel1_search.js` | Recherche d'une scène Sentinel-1 à une date donnée et export PNG / GeoTIFF |
| `data_visualization.ipynb` | Inspection du dataset : métadonnées, masque de validité, visualisation VV / VH / RGB / NIR |

## Critères de sélection des paires (`GEE_code.js`)

- Écart S1 ↔ S2 ≤ 6 jours (une seule S2 par S1 : la plus proche)
- Nuages < 30 % sur l'AOI (probabilité de nuage par pixel > 40 %)
- Intersection AOI ∩ S1 ∩ S2 d'au moins 200 000 pixels (10 m)

## Dataset

- 102 GeoTIFF, ~9987 × 10003 px, 6 bandes (VV, VH, Rouge, Vert, Bleu, NIR), 10 m/pixel, EPSG:32720, Float32
- Annotations : polygones de garimpo au format shapefile, réalisés avec **SNAP**
- Disponible sur Kaggle : https://www.kaggle.com/datasets/soufianeech/garimpo-dataset-sentinel-1-sentinel-2

```
garimpo_dataset/
├── images/        # GeoTIFF 6 bandes
└── annotations/   # un sous-dossier (shapefile) par image
```
