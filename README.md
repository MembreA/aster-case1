# ASTER - CASE 1 : audit d'imagerie

## Objectif
Comparer les analyses de Northbridge et Westhaven avec nos mesures indépendantes (Fiji), puis les intégrer avec Python (analysis_starter.ipynb).

## IHC (surface DAB)
Baisse après traitement : 76 % (Northbridge), 48 % (Westhaven), 37 % (nos mesures). Même sens, ampleur différente. Les laboratoires utilisent des seuils différents (0-75 et 0-150).

## Immunofluorescence
Les valeurs des laboratoires ne sont pas comparables : Northbridge binarise l'image avant la moyenne (surface au-dessus du seuil), Westhaven mesure l'intensité.

## Viabilité apparente
vivantes / (vivantes + mortes) x 100. De 91 à 51 % (Northbridge) et de 98 à 52 % (Westhaven). La taille minimale diffère (200 et 1000 px²).

## Limites
Peu d'images (2 ou 3 en IHC, un champ par condition en viabilité). Une surface marquée n'est pas une quantité d'EpCAM. Nos mesures IF et viabilité restent à ajouter.
