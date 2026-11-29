# TER — Prédiction conforme

**Master 1 Mathématiques et Applications — Parcours Data Science**

**Tuteur enseignant :** Fabien Panloup.

## Sujet

Les prédictions ponctuelles des modèles d’apprentissage automatique ne
quantifient pas l’incertitude associée. Ce travail explore la prédiction
conforme, qui utilise un échantillon de calibration distinct des échantillons
d’entraînement et de test pour construire des prédictions avec une garantie de
couverture, sous l’hypothèse d’échangeabilité des données.

Le projet étudie les méthodes de prédiction conforme et leurs applications,
notamment sur des jeux de données synthétiques puis réels. Des comparaisons
avec le bootstrap et des méthodes bayésiennes peuvent également être envisagées.

## Contenu du dépôt

- `TER.Rmd` : document principal, avec des expériences de Split Conformal
  Prediction (SCP) et de Conformalized Quantile Regression (CQR).
- `cardiovascular_risk_dataset.csv` : jeu de données utilisé par le document.
- `rapport/rapport.pdf` : rapport final de 24 pages.

## Résumé des résultats du rapport

Le rapport compare SCP et CQR pour un niveau nominal de couverture de 90 %.
Les résultats empiriques qu’il présente sont :

| Méthode | Couverture observée | Largeur moyenne |
| --- | ---: | ---: |
| SCP | 90,73 % | 12,89 |
| CQR | 91,27 % | 13,56 |

Le SCP utilise une largeur d’intervalle globale, tandis que le CQR vise des
intervalles adaptatifs selon les observations. Ces valeurs sont celles du
rapport fourni et restent à reproduire depuis une session R propre.

## Exécution

Ouvrir `TER.Rmd` dans RStudio. Installer les packages utilisés si besoin :

```r
install.packages(c("factoextra", "FactoMineR", "dplyr", "ggplot2", "quantreg"))
```

Le document contient encore des blocs exploratoires à finaliser : certains
objets utilisés dans les sections de graphiques ne sont pas définis dans le
document. Le rendu complet n’a donc pas encore été vérifié depuis une session R
propre.

## Données

Le document décrit le jeu de données comme simulé et provenant de Kaggle.
Vérifier la licence de la version utilisée et ses conditions de redistribution
avant toute diffusion. La licence du code de ce dépôt ne couvre pas
automatiquement les données tierces.

## Références

1. Vovk, V., Gammerman, A. et Shafer, G. (2005). *Algorithmic Learning in a
   Random World*. Springer.
2. Angelopoulos, A. N. et Bates, S. (2021). *A Gentle Introduction to
   Conformal Prediction and Distribution-Free Uncertainty Quantification*.
   [arXiv:2107.07511](https://arxiv.org/abs/2107.07511).
3. Dieuleveut, A. *Conformal prediction — A tutorial*.
   [PDF](http://www.cmap.polytechnique.fr/~aymeric.dieuleveut/main.pdf).
4. Papadopoulos, H., Proedrou, K., Vovk, V. et Gammerman, A. (2011).
   “Inductive Conformal Predictors.” *Journal of Artificial Intelligence
   Research*, 41, 1–42.
