# Prévision du nombre de décès par département

Prévision du nombre annuel de décès dans chaque département de France métropolitaine sur les 15 prochaines années, par sexe et par âge, à partir du modèle de Lee-Carter.

## Résultat clé

Validé sur des données passées : un modèle estimé sur 1991–2012 prédit les décès départementaux de 2013 à 2019 avec une **erreur moyenne absolue en pourcentage (MAPE) de 4,7 %** (3,1 % pour les hommes, 6,3 % pour les femmes).

## Données

Données publiques de l'INSEE :
- [Fichiers des personnes décédées](https://www.insee.fr/fr/information/4190491) : un enregistrement par décès, agrégé par année, âge, sexe et département ([documentation](https://www.insee.fr/fr/information/4769950))
- [Pyramide des âges nationale](https://www.insee.fr/fr/outil-interactif/5014911/pyramide.htm), de 1990 à 2025
- [Projections de population par département](https://www.insee.fr/fr/outil-interactif/6798992/pyramide.htm), téléchargées automatiquement par le code

Périmètre : 94 départements de France métropolitaine (hors Corse et DOM), âges de 0 à 99 ans et plus.

## Méthodologie

**1. Préparation des données.** Calcul de l'âge au décès, suppression des dates invalides et des âges aberrants, agrégation par année × âge × sexe × département. Correction d'un doublon (1994) et interpolation d'une année manquante (2022) dans les données de population.

**2. Modèle de Lee-Carter au niveau national, par sexe.** Le logarithme du taux de mortalité est décomposé en :

log μ(x,t) = α(x) + β(x) · κ(t)

où α(x) est le profil moyen par âge, β(x) la sensibilité de chaque âge et κ(t) l'indice temporel de mortalité. Les paramètres sont estimés par décomposition en valeurs singulières (SVD). Le premier facteur explique 83 % de la variance.

**3. Projection de κ(t).** κ(t) est projeté par une marche aléatoire avec dérive, c'est-à-dire un ARIMA(0,1,0), avec des intervalles de confiance propagés jusqu'aux taux de mortalité projetés.

**4. Passage à l'échelle départementale.** Chaque département reçoit un terme d'ajustement r(d,x) : c'est son écart moyen de mortalité (en log) par rapport au niveau national sur 2013–2019, calculé par âge et par sexe, puis lissé selon l'âge. On obtient :

taux_dep = taux_nat × exp(r(d,x))

**5. Projection des décès.** Les taux projetés sont appliqués aux pyramides des âges départementales projetées, pour obtenir le nombre de décès par année, département, âge et sexe.

## Validation

Validation rétrospective : estimation sur 1991–2012, prédiction sur 2013–2019, comparaison avec les décès observés.

| Indicateur | Valeur |
|---|---|
| MAPE globale | 4,7 % |
| Biais moyen | −4,3 % (légère sous-estimation) |
| Départements les mieux prédits | Paris, Nord, Haute-Marne (≈ 2,3 %) |
| Département le moins bien prédit | Territoire de Belfort (23,8 %) |

Le biais négatif montre que le modèle sous-estime légèrement les décès. Cela vient probablement du fait que la baisse de mortalité observée sur 1991–2012 a ralenti dans les années suivantes. L'écart pour le Territoire de Belfort s'explique en partie par sa petite population, qui rend les taux plus volatils.

## Stack technique

Python : pandas, NumPy, statsmodels (ARIMA, test ADF), SciPy (lissage), Matplotlib, Seaborn, Plotly.

