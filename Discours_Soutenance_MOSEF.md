# 🎤 Discours de Soutenance — MOSEF Projet Time Series
### Prévision des taux de change USD vs devises (2006–2025)
**Durée estimée : ~9–10 minutes**

---

## 🟦 SLIDE 1 — Introduction (1 min)

Bonjour,

Je m'appelle Shawel Gebrail et je vais vous présenter mon projet de Time Series réalisé dans le cadre du cours MOSEF.

L'objectif de ce projet est de **prédire les taux de change** entre le dollar américain et différentes devises mondiales, à l'aide de données historiques couvrant la période **2006 à 2025**.

La question centrale est simple, mais ambitieuse : **est-ce que des modèles de machine learning peuvent faire mieux qu'une prévision naïve dans un marché financier ?**

Pour répondre à cette question, j'ai travaillé avec deux devises contrastées — l'euro, qui représente une économie développée très liquide, et la roupie indienne, qui représente une économie émergente au comportement très différent — et j'ai testé deux horizons de prévision : à 1 jour et à 5 jours.

---

## 🟦 SLIDE 2 — Problématique & Données (1 min)

Le cœur du projet repose sur une **transformation clé** : convertir une série temporelle en un problème de régression supervisée.

Concrètement, à chaque date t, les entrées X du modèle sont ce qu'on sait dans le passé — les prix passés, les moyennes mobiles — et la sortie y est le prix que l'on veut prédire, à t+1 ou t+5 jours.

Le jeu de données provient de Kaggle et contient **6 722 observations journalières** réparties sur 21 devises. C'est donc une série temporelle multivariée.

Un point important : j'ai constaté la présence de **9 912 valeurs manquantes**, réparties sur la plupart des colonnes. Ces données manquantes correspondent aux week-ends, jours fériés, et à l'absence historique de certaines devises sur les marchés.

---

## 🟦 SLIDE 3 — EDA : Visualisation des séries (1 min 30)

Avant toute modélisation, j'ai réalisé une analyse exploratoire approfondie.

En regardant les **deux séries historiques**, on observe des comportements très différents :
- L'EUR/USD oscille dans une fourchette relativement stable entre 0,75 et 1,04, avec des fluctuations liées aux cycles économiques — notamment la crise de 2008, la crise de la zone euro, et les tensions post-COVID.
- L'USD/INR, en revanche, montre une **tendance haussière quasi-monotone** : la roupie s'est dépréciée continûment face au dollar, passant de 45 roupies par dollar en 2006 à plus de 90 en 2025. Ce comportement de tendance forte va s'avérer problématique pour nos modèles ML.

J'ai ensuite calculé la **volatilité glissante sur 20 jours**, c'est-à-dire l'écart-type des rendements quotidiens. On observe clairement des pics de volatilité en 2008 lors de la crise financière, en 2020 avec le COVID, et des épisodes plus récents en 2022 lors de la guerre en Ukraine et des hausses de taux de la Fed.

L'EUR/USD est généralement plus volatil que l'USD/INR au jour le jour, ce qui illustre la différence de nature entre ces deux marchés.

---

## 🟦 SLIDE 4 — Corrélations (30 sec)

La matrice de corrélation des rendements, calculée sur l'ensemble du dataset, révèle une information intéressante : les devises développées — euro, livre sterling, franc suisse, dollar australien — sont **fortement corrélées entre elles**, car elles réagissent aux mêmes facteurs macroéconomiques.

À l'inverse, les devises émergentes comme la roupie indienne, le real brésilien ou la livre turque ont des corrélations plus faibles, voire négatives pour certaines, ce qui confirme leur comportement indépendant. Cette observation nous a guidé dans le choix des variables de contexte pour le feature engineering.

---

## 🟦 SLIDE 5 — Feature Engineering (1 min 30)

Le feature engineering est une étape cruciale. Un modèle ML ne peut pas "lire" une série temporelle directement : il a besoin de colonnes numériques comme entrées.

J'ai construit **14 features** organisées en 4 familles :

Premièrement, les **lags** : les prix d'hier, d'avant-hier, d'il y a 5 jours, et d'il y a 10 jours. Ce sont les features les plus importantes — elles capturent l'inertie du marché.

Deuxièmement, les **moyennes mobiles et écarts-types** sur 5 et 10 jours, qui capturent la tendance récente et la volatilité.

Troisièmement, le **contexte multidevise** : j'utilise le prix de la veille de 4 autres devises — GBP, CHF, JPY, CAD, AUD — comme variables exogènes.

Quatrièmement, le **jour de la semaine**, pour capturer d'éventuels patterns saisonniers hebdomadaires.

Une règle fondamentale a été strictement respectée tout au long du projet : **pas de data leakage**. À chaque date t, on n'utilise que des informations connues avant ou à t. C'est pourquoi j'utilise systématiquement `.shift(1)` avant tout calcul de rolling window.

---

## 🟦 SLIDE 6 — Split & Modèles (1 min)

Pour le découpage temporel, j'ai utilisé une **séparation chronologique stricte** : les données de 2006 à 2022 servent à l'entraînement, et les données de 2023 à 2025 constituent le jeu de test. Cela représente environ 16% des données en test.

Ce découpage est fondamental en séries temporelles : on ne peut jamais mélanger passé et futur, contrairement à un découpage aléatoire.

J'ai testé **trois approches** :
- Le **baseline Random Walk** : on prédit simplement que demain le prix sera identique à aujourd'hui. C'est le benchmark classique en finance.
- La **régression Ridge** : une régression linéaire avec régularisation L2 pour éviter le surapprentissage.
- La **Random Forest** : un ensemble de 100 arbres de décision, capable de capturer des relations non-linéaires.

---

## 🟦 SLIDE 7 — Résultats & Analyse (1 min 30)

Les résultats sont clairs et instructifs.

**Sur USD/EUR** — Le baseline Random Walk obtient un MAE de 0,0025 à horizon 1 jour. La Random Forest obtient 0,0044, soit environ **1,8 fois plus élevé** que le baseline. Ridge obtient 0,0050. À horizon 5 jours, l'écart se resserre : Ridge et Random Forest sont très proches à 0,0079 environ, contre 0,0057 pour le baseline.

En regardant les graphiques de prédictions, on voit que tous les modèles suivent globalement la tendance réelle, mais aucun ne capture les changements brusques de direction. Les courbes sont en quelque sorte "lissées" par rapport à la réalité.

**Sur USD/INR** — C'est là que les résultats deviennent particulièrement intéressants. Le baseline reste très compétitif avec un MAE de 0,10 à horizon 1 jour. Ridge obtient 0,17. Mais la Random Forest s'effondre complètement avec un MAE de 1,86 — soit **18 fois le baseline** !

En regardant le graphique, on comprend pourquoi : la Random Forest prédit une valeur quasi-plate autour de 83, alors que la série réelle monte continuellement jusqu'à 90. La Random Forest ne sait pas extrapoler en dehors des valeurs qu'elle a vues à l'entraînement — c'est une limite structurelle des arbres de décision face aux tendances.

---

## 🟦 SLIDE 8 — Overfitting (1 min)

Le contrôle du surapprentissage confirme nos observations.

Pour USD/EUR, Ridge a un ratio test/train de **0,97** — quasi-parfait. La Random Forest a un ratio de **1,56**, légèrement plus élevé mais acceptable.

Pour USD/INR, Ridge a un ratio de **0,74** — il généralise même mieux sur le test que sur le train, ce qui est une bonne surprise. La Random Forest, en revanche, explose avec un ratio de **12,04** : son MAE sur le test est 12 fois supérieur à son MAE sur le train. C'est un cas classique de surapprentissage sur une série avec tendance forte.

---

## 🟦 SLIDE 9 — Importance des Features (30 sec)

L'analyse de l'importance des features confirme une intuition importante : **le lag1 — c'est-à-dire le prix d'hier — est de loin la feature la plus importante**, avec plus de 70% de l'importance totale pour USD/EUR.

Cela confirme empiriquement l'hypothèse du random walk : la meilleure information disponible pour prédire demain, c'est le prix d'aujourd'hui. Les moyennes mobiles arrivent en second, et les autres devises n'apportent qu'une information marginale.

---

## 🟦 SLIDE 10 — Conclusions & Perspectives (1 min)

Pour conclure, ce projet m'a permis de confirmer plusieurs résultats bien connus en économétrie financière.

Premièrement, le baseline Random Walk est extrêmement difficile à battre sur des taux de change à court terme. Nos modèles ML ne font pas mieux.

Deuxièmement, Ridge est le modèle le plus robuste : simple, stable, sans surapprentissage.

Troisièmement, la Random Forest est dangereuse sur des séries avec tendance forte : elle mémorise le passé mais ne sait pas extrapoler.

En termes de pistes d'amélioration, plusieurs directions sont envisageables : intégrer des variables macroéconomiques comme les taux d'intérêt ou l'inflation, tester des modèles spécialisés comme ARIMA ou Prophet, essayer des architectures deep learning comme les LSTM qui sont conçus pour les séquences, et réaliser un backtesting walk-forward pour une évaluation plus réaliste.

Je vous remercie de votre attention et suis disponible pour répondre à vos questions.

---

*⏱️ Durée totale estimée : 9–10 minutes*
*💡 Conseil : Parler lentement et clairement sur les parties résultats — ce sont les plus importantes pour le jury.*
