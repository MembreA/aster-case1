# ASTER, CASE 1 : expertise indépendante

## Objectif

Northbridge et Westhaven ont analysé les mêmes images simulées d’un traitement expérimental du cancer colorectal (CCR) et rapportent des résultats divergents. Nous avons refait les mesures pour déterminer quelles affirmations sont soutenues.

## Contributions

| Membre | Rôle |
|---|---|
| A | Git, évaluation FAIR, README |
| B | quantification IHC et test du seuil.
| C | Immunofluorescence et viabilité |
| D | Analyse Python et graphiques |

## Données

14 images TIFF dans [images](images/), le [rapport Northbridge](NORTHBRIDGE_REPORT.md), le [mémo Westhaven](WESTHAVEN_MEMO.md), l’[export brut](measurements_raw.csv) (non modifié) et [nos mesures](fiji_results.csv).

## Méthodes

### Immunohistochimie (EpCAM, DAB)

**Reproduction.** ImageJ 2.18.0/1.54p, Java 21. Pour chaque image : Image > Color > Colour Deconvolution (H DAB) ; sur Colour_2, seuil 0–170 ; Analyze > Set Measurements (Area fraction, Display label, « Limit to threshold » décoché) ; Ctrl+M sans sélection.

**Ordre du test des seuils.** Lignes 1, 2 et 3 de ihc_test_seuil.csv : 0–75, 0–150 et 0–170.

**Méthode.** Les 9 images entières ont été analysées avec Fiji (ImageJ 1.54p) : déconvolution « H DAB », canal DAB (Colour_2), seuil 0–170 identique pour toutes, mesure %Area. La déconvolution sépare le DAB brun de l’hématoxyline bleue. Le seuil, choisi visuellement et vérifié sur des champs négatif, positif et traité, sélectionne le marquage brun des glandes avec très peu de signal sur le contrôle négatif.

| Condition | Image 01 | Image 02 | Image 03 | Moyenne |
|---|---:|---:|---:|---:|
| Négatif | 0,004 | 0,000 | 0,000 | 0,00 % |
| Positif non traité | 59,461 | 59,954 | 58,155 | 59,19 % |
| Traité | 32,562 | 37,544 | 40,940 | 37,02 % |

**Contrôles.** Sans anticorps primaire, ils estiment le signal non spécifique, ici quasi nul. Les positifs non traités servent de référence.

**Signification.** %Area  est la part de l’image dont les pixels DAB sont sélectionnés, elle ne mesure ni l’intensité du marquage, ni la quantité d’EpCAM, ni le nombre de cellules positives.


**Comparaison.** Elle exige la même déconvolution, le même seuil, la mesure sur l’image entière et des conditions d’acquisition comparables.

**Test du seuil.** Sur IHC_POS_01, la surface passe de 41,47 % (0–75, Northbridge) à 55,55 % (0–150, Westhaven) puis 59,46 % (0–170), alors que l’image est identique.Un maximum bas ne retient que les pixels les plus sombres et peut exclure un marquage plus clair, Le choix du seuil influence donc fortement: des résultats obtenus avec des seuils différents ne sont donc pas directement comparables.

**Interprétation et limites.** La surface marquée diminue de 37,5 % (en valeur relative) dans les images traitées, sans disparaître, Il s’agit d’une surface, non d’une intensité ni d’une quantité d’EpCAM Un marquage très faible peut être sous-estimé. Les images traitées sont des dérivés numériques : ces résultats ne démontrent pas l’efficacité d’un traitement.

**Preuves.** [Valeurs](fiji_results.csv), [mesures](results/IHC/ihc_results.csv), [test des seuils](results/IHC/ihc_test_seuil.csv), [captures](results/IHC/).

### Immunofluorescence (EpCAM)

**Méthode.** ImageJ 1.54p. Canaux séparés, puis *Mean gray value* sur tout le canal rouge, sans seuil, avec les mêmes réglages pour les 3 images. Une binarisation avant la moyenne donnerait la proportion de surface au-dessus du seuil (× 255), et non l'intensité.

| Condition | Négatif | Positif | Traité |
|---|---:|---:|---:|
| Moyenne du rouge (0–255) | 1,58 | 64,05 | 28,81 |

**Interprétation et limites.** Le signal moyen diminue de 55,0 % après traitement. Nos valeurs concordent avec celles de Westhaven, pas avec la méthode binarisée de Northbridge. Un seul champ par condition ; la moyenne inclut le fond et ne mesure pas directement la quantité d'EpCAM.

### Viabilité apparente

**Méthode.** Canaux vert (vivantes) et rouge (mortes) seuillés à 50–255, *Watershed*, puis *Analyze Particles* (taille ≥ 500 px², circularité 0–1, objets au bord inclus). **[Justification du seuil et de la taille]**

| Champ | Vivantes | Mortes | Viabilité (%) |
|---|---:|---:|---:|
| Avant | 68 | 5 | 93,2 |
| Après | 28 | 30 | 48,3 |

Viabilité = vivantes / (vivantes + mortes) × 100.

**Interprétation et limites.** La viabilité apparente baisse de 44,9 points. Les contours ont été vérifiés visuellement ; quelques signaux rouges faibles ou partiels peuvent ne pas être comptés. Watershed peut aussi séparer à tort une cellule. Un seul champ par temps.

**Comparaison.** Nos réglages diffèrent des laboratoires (seuil 80–255, sans Watershed, bords exclus, taille minimale 200 ou 1000 px²), ce qui peut expliquer les écarts de comptage.

**Preuves.** [Intensités](results/IF_viabilite/if_mean_red.csv), [comptages](results/IF_viabilite/viabilite_comptages.csv), [contours](results/IF_viabilite/).

### Analyse Python

**Méthode.** Analyse sous Google Colab (pandas, matplotlib) avec [analysis_starter.ipynb](analysis_starter.ipynb). L'export brut n'est pas modifié : le notebook le nettoie (voir [Qualité et nettoyage](#qualité-et-nettoyage)), ajoute nos 16 mesures (`lab = Independent`), puis produit les synthèses et les graphiques présentés dans les [Résultats](#résultats).

## Évaluation FAIR

| Constat | Conséquence | Amélioration |
|---|---|---|
| Aucune licence fournie | Droits de réutilisation incertains | Ajouter une licence avec l’accord du détenteur des droits |
| Aucun identifiant pérenne | Citation difficile | Déposer une version avec DOI |
| Pas de métadonnées descriptives par image | Origine difficile à vérifier | Tableau image, condition, marquage, dérivation |
| Pas de dictionnaire ni d’unités dans le CSV | Risque de confondre les métriques | Documenter colonnes et unités |
| Aucune calibration | Surfaces en pixels² seulement | Fournir la taille du pixel |
| Versions logicielles absentes des rapports | Reproduction moins fiable | Consigner les versions |

Les formats TIFF, CSV, Markdown et ipynb favorisent l’interopérabilité.

## Qualité et nettoyage

| Problème | Décision | Lignes restantes |
|---|---|---:|
| Export brut | | 34 |
| 2 doublons exacts (Northbridge NEG_01, Westhaven NEG_02) | Une occurrence gardée | 32 |
| Valeur manquante (Northbridge IHC_NEG_02) | Exclue, sans imputation | 31 |
| Surface de 140 % (Westhaven IHC_TRT_03) | Exclue car impossible | 30 |

Les effectifs deviennent inégaux : Northbridge négatif n = 2, Westhaven traité n = 2. Fichiers : [données nettoyées](results/measurements_clean.csv), [comparaison complète](results/comparison_all.csv).

## Résultats

### IHC ([synthèse](results/ihc_summary.csv))

| Équipe | Négatif (%) | Positif (%) | Traité (%) | Diminution (%) |
|---|---:|---:|---:|---:|
| Nous | 0,00 | 59,19 | 37,02 | 37,5 |
| Northbridge | 0,00 (n=2) | 40,82 | 9,77 | 76,1 |
| Westhaven | 0,00 | 55,51 | 28,80 (n=2) | 48,1 |

Diminution = (positif − traité) / positif × 100. Westhaven déclarait 30,68 % (traité) et 44,72 % (diminution), valeurs différentes de celles obtenues après nettoyage.

![Comparaison IHC](results/figures/ihc_comparison.png)

### Immunofluorescence (niveaux de gris)

| Équipe | Négatif | Positif | Traité | Diminution (%) |
|---|---:|---:|---:|---:|
| Nous | 1,58 | 64,05 | 28,81 | 55,0 |
| Westhaven | 1,58 | 64,05 | 28,81 | 55,0 |
| Northbridge (binarisé) | 0,00 | 135,57 | 42,19 | 68,9 |

Nos valeurs reproduisent celles de Westhaven. Après binarisation (seuil 50), la moyenne de Northbridge reflète la proportion de pixels au-dessus du seuil, et non leur intensité.

### Viabilité ([synthèse](results/viability_summary.csv))

| Équipe | Avant : vivantes / mortes | Viabilité (%) | Après : vivantes / mortes | Viabilité (%) |
|---|---|---:|---|---:|
| Nous | 68 / 5 | 93,2 | 28 / 30 | 48,3 |
| Northbridge | 52 / 5 | 91,2 | 28 / 27 | 50,9 |
| Westhaven | 52 / 1 | 98,1 | 24 / 22 | 52,2 |

Les trois analyses montrent une baisse, mais les comptages diffèrent. Westhaven impose une taille minimale de 1000 px² contre 200 px² pour Northbridge, ce qui peut exclure de petites cellules. Notre nombre plus élevé de cellules vertes avant traitement (68 contre 52) pourrait venir de la séparation des cellules accolées (à confirmer).

![Comparaison de la viabilité](results/figures/viability_comparison.png)

## Verdict

| Affirmation | Verdict | Preuve |
|---|---|---|
| Le marquage EpCAM diminue après traitement | Soutenue sur ces images | Même sens en IHC et en IF |
| « Disparition presque complète du signal » (Northbridge) | Non soutenue | Il reste 37 % de surface positive (contre 59 %) et 29 niveaux de gris (contre 64) |
| La fluorescence binarisée confirme une baisse d’intensité (Northbridge) | Non soutenue par cette méthode | La binarisation supprime l’information d’intensité |
| « Signal IHC résiduel important » (Westhaven) | Soutenue | Résiduel observé à notre seuil |
| Comptage « définitif » (Westhaven) | Non soutenue | Le résultat dépend des réglages de détection |

En résumé, la baisse est reproduite, mais son ampleur dépend de la méthode. Elle ne démontre pas une efficacité du traitement.

## Limites

- Images simulées, et images traitées dérivées numériquement des positives.
- Trois champs par condition en IHC, un seul en IF et en viabilité.
- Le seuil IHC reste un choix de l’analyste.
- Aucune calibration physique.
- Une surface ou une intensité ne mesure pas directement une quantité d’EpCAM.

## Reproduction

1. Cloner le dépôt.
2. Appliquer les méthodes ci-dessus dans Fiji et reporter les valeurs dans `fiji_results.csv`.
3. Exécuter le notebook dans l’ordre.

**[À COMPLÉTER par D : versions de Python, pandas et matplotlib]**

## Assistance technique et IA
- Claude a aidé à suivre les étapes dans Fiji, à vérifier le seuil et à rédiger ce texte.
-A servi à expliquer Git, à résoudre des erreurs 
-A également aidé à l’installation et à la configuration des différents logiciels utilisés dans ce travail, notamment Fiji, Git et les outils nécessaires à l’analyse Python
