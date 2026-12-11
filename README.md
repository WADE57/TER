# TER — Prédiction conforme

**Master 1 Mathématiques et Applications — Parcours Data Science**

**Tuteur enseignant :** Fabien Panloup

**Auteurs :** Bahissou Tchagnao et Abdou WADE

## Présentation

Ce travail étudie la quantification de l’incertitude prédictive par la
prédiction conforme. Il compare deux méthodes de régression :

- **Split Conformal Prediction (SCP)** : calibre des résidus absolus autour
  d’un modèle de régression linéaire.
- **Conformalized Quantile Regression (CQR)** : calibre les bornes issues de
  deux régressions quantiles (niveaux 5 % et 95 %) afin de produire des
  intervalles de largeur potentiellement variable.

Les observations sont séparées en ensembles d’entraînement (70 %), de
calibration (20 %) et de test (10 %). Le niveau nominal de couverture utilisé
est de 90 % (`alpha = 0.1`) et le découpage est reproductible grâce à une
graine aléatoire fixée dans le document.

La garantie de couverture conforme est marginale et dépend notamment de
l’échangeabilité des observations. Elle ne garantit pas une couverture
conditionnelle identique pour chaque profil.

## Contenu du rapport

Le rapport final, daté du 18 mai 2026, développe les éléments suivants :

1. Rappels sur les quantiles et les quantiles empiriques.
2. Échangeabilité des observations, loi uniforme du rang et lemme du quantile.
3. Split Conformal Prediction en régression, sa garantie marginale et son
   extension à la classification.
4. Conformalized Quantile Regression : régressions quantiles, score de
   non-conformité, calibration et construction des intervalles.
5. Comparaison expérimentale de SCP et CQR, puis discussion des résultats et
   perspectives.

Le rapport motive ces méthodes par les limites des intervalles classiques du
modèle linéaire lorsque certaines hypothèses (par exemple l’homoscédasticité)
sont mal adaptées aux données.

## Méthodologie expérimentale

Le document utilise un découpage aléatoire fixe : 70 % pour l’entraînement,
20 % pour la calibration et 10 % pour le test, avec `alpha = 0.1`.

- **SCP :** un modèle linéaire est ajusté sur l’ensemble d’entraînement. Les
  scores de calibration sont les résidus absolus. Le seuil utilise le rang
  corrigé `k = ceiling((1 - alpha) * (n_cal + 1))`, puis l’intervalle est
  centré sur la prédiction avec une marge constante.
- **CQR :** deux régressions quantiles (`tau = 0.05` et `tau = 0.95`) estiment
  les bornes initiales. Le score de calibration est
  `max(q_bas(x) - y, y - q_haut(x))`; le seuil conforme corrige ensuite les
  deux bornes, qui peuvent varier selon l’observation.

Les garanties théoriques discutées dans le rapport sont des garanties de
couverture marginale sous l’hypothèse d’échangeabilité, et non des garanties
conditionnelles pour chaque profil.

## Structure du dépôt

```text
.
├── TER.Rmd
├── cardiovascular_risk_dataset.csv
├── README.md
├── LICENSE
├── .gitignore
├── .github/
│   └── workflows/
│       └── render-rmarkdown.yml
├── rapport/
│   └── rapport.pdf
└── figures_rapport/
    ├── diagnostic_modele.pdf
    ├── graphique_SCP.pdf
    ├── intervalles_individuels_large.png
    ├── 7_CQR_validation.{pdf,png}
    ├── 8_CQR_intervalles_individuels.{pdf,png}
    └── 9_comparaison_SCP_CQR_n20.{pdf,png}
```

- `TER.Rmd` contient le code, les explications et les graphiques générés.
- [`rapport/rapport.pdf`](rapport/rapport.pdf) est le rapport final de 24 pages.
- `figures_rapport/` contient les figures produites pour le diagnostic et la
  comparaison des méthodes.
- `.github/workflows/render-rmarkdown.yml` installe les dépendances et vérifie
  le rendu HTML à chaque push ou pull request vers `main`.
- `LICENSE` concerne le code du projet; elle ne couvre pas automatiquement les
  données tierces.

## Données

Le document source attribue `cardiovascular_risk_dataset.csv` à un jeu Kaggle
nommé *Heart Risk Progression Dataset* et le décrit comme simulé, avec 5 500
observations. Il contient notamment l’âge, l’IMC, la pression artérielle, le
statut tabagique et un score de risque cardiovasculaire.

La recherche publique dans l’API Kaggle n’a pas permis d’identifier une
correspondance exacte pour le titre *Heart Risk Progression Dataset*. La page
source et la licence de cette version ne sont donc pas vérifiées. L’empreinte
SHA-256 du fichier livré est :

```text
369b4cf25bbb97b43394c9e51d8aabdc5e359  cardiovascular_risk_dataset.csv
```

La licence MIT concerne uniquement le code du projet. Avant toute
redistribution publique du CSV, il faut confirmer sa provenance, son caractère
syntétique et ses conditions de réutilisation.

## Installation et exécution

Cloner le dépôt, puis ouvrir un terminal R dans le dossier du projet :

```bash
git clone https://github.com/WADE57/TER.git
cd TER
```

Installer les packages R nécessaires et produire le rendu HTML :

```r
install.packages(c("rmarkdown", "dplyr", "ggplot2", "quantreg"))
rmarkdown::render("TER.Rmd", output_format = "html_document")
```

Le document déclare également des sorties Word et PDF. Pour les produire :

```r
rmarkdown::render("TER.Rmd", output_format = "word_document")
rmarkdown::render("TER.Rmd", output_format = "pdf_document")
```

Le rendu PDF nécessite une distribution LaTeX. Les graphiques SCP, CQR et de
diagnostic sont enregistrés dans `figures_rapport/`. Un nouveau rendu peut
mettre à jour les figures déjà présentes dans ce dossier.

## Résultats rapportés

Pour un niveau nominal de couverture de 90 %, le rapport présente les résultats
empiriques suivants :

| Méthode | Couverture observée | Largeur moyenne des intervalles |
| --- | ---: | ---: |
| SCP | 90,73 % | 12,89 |
| CQR | 91,27 % | 13,56 |

Le SCP utilise une largeur d’intervalle globale. Le CQR vise des intervalles
adaptatifs selon les observations; sa largeur moyenne rapportée est ici
légèrement supérieure. Le rapport montre aussi une couverture de 87 % sur un
échantillon de 100 intervalles CQR, alors que la couverture de l’ensemble du
test est de 91,27 %. Ces mesures sur un sous-échantillon illustrent la
variabilité empirique et ne remplacent pas la couverture calculée sur le test
complet.

Ces valeurs ont été reproduites avec succès lors du rendu complet du document
dans un environnement R isolé. Le rendu HTML contient les sorties suivantes :

- SCP : couverture `90,73 %`, largeur moyenne `12,89` ;
- CQR : couverture `91,27 %`, largeur moyenne `13,56` ;
- sous-échantillon CQR de 100 patients : couverture `87 %`.

Le CQR est plus large de `11,5 %` sur les 20 premiers patients du test, ce qui
confirme son adaptativité sans remettre en cause la largeur moyenne globale.

## État et limites

- Le document a été rendu complètement en HTML dans un environnement R isolé.
- Les sorties SCP/CQR ont été reproduites et correspondent aux valeurs du
  rapport.
- Le workflow GitHub Actions vérifie automatiquement le rendu HTML à chaque
  push ou pull request vers `main`.
- La provenance Kaggle exacte et la licence du CSV restent non vérifiées.
- Le bootstrap, les méthodes bayésiennes et les jeux de données supplémentaires
  sont des pistes possibles, pas des expériences incluses dans ce dépôt.
- Le rapport propose également d’étudier des modèles plus complexes et des
  données non échangeables (par exemple des séries temporelles), ainsi que des
  variantes telles que Jackknife+ et CV+.

## Références

1. Vovk, V., Gammerman, A. et Shafer, G. (2005). *Algorithmic Learning in a
   Random World*. Springer.
2. Romano, Y., Patterson, E. et Candès, E. (2019). *Conformalized Quantile
   Regression*. Advances in Neural Information Processing Systems.
3. Angelopoulos, A. N. et Bates, S. (2021). *A Gentle Introduction to
   Conformal Prediction and Distribution-Free Uncertainty Quantification*.
   [arXiv:2107.07511](https://arxiv.org/abs/2107.07511).
4. Dieuleveut, A. *Conformal prediction — A tutorial*.
   [PDF](http://www.cmap.polytechnique.fr/~aymeric.dieuleveut/main.pdf).
5. Papadopoulos, H., Proedrou, K., Vovk, V. et Gammerman, A. (2011).
   “Inductive Conformal Predictors.” *Journal of Artificial Intelligence
   Research*, 41, 1–42.
