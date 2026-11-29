# Projet TER — Prédiction conforme

Document principal : `TER.Rmd`.

Le document utilise `cardiovascular_risk_dataset.csv`, fourni à côté du
document. Il présente des expériences de Split Conformal Prediction (SCP) et
de Conformalized Quantile Regression (CQR).

## Exécution

Ouvrir `TER.Rmd` dans RStudio et installer les packages utilisés si besoin :

```r
install.packages(c("factoextra", "FactoMineR", "dplyr", "ggplot2", "quantreg"))
```

Le document contient encore des blocs exploratoires à finaliser : certains
objets utilisés dans les sections de graphiques ne sont pas définis dans le
document. Le rendu complet n'a donc pas encore été vérifié depuis une session R
propre.

## Données

Le document source décrit le jeu de données comme simulé et provenant de
Kaggle. Vérifier la licence de la version utilisée et ses conditions de
redistribution avant de rendre ce dépôt public.
