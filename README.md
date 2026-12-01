Météo et climat : analyse de la pluie en Australie



1\. Présentation du projet



Ce projet analyse des données météorologiques australiennes afin de comprendre les conditions associées à la pluie du lendemain.



Il vise à identifier les variables les plus informatives, à comparer les villes entre elles et à observer comment le risque de pluie évolue au fil des mois. Une régression logistique complète l'analyse pour mesurer ce que l'humidité et la pression permettent de prévoir.



2\. Jeu de données



Le jeu de données est Rain in Australia, disponible sur Kaggle : https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package. Les mesures proviennent du Bureau of Meteorology australien.



\-Nombre initial de lignes :145 460 (une ligne par jour et par station)

\- Nombre de variables : 23

\- Villes : 49

\- Période : du 1er novembre 2007 au 25 juin 2017

\- Variable cible :RainTomorrow (Yes / No), égale à Yes lorsqu'il tombe au moins 1 mm de pluie le lendemain



Les variables se répartissent ainsi :



\- Identification :Date, Location

\- Températures (°C) :MinTemp, MaxTemp, Temp9am, Temp3pm

\- Précipitations et ensoleillement :Rainfall (mm), Evaporation (mm), Sunshine (heures)

\- Vent :WindGustDir, WindGustSpeed, WindDir9am, WindDir3pm, WindSpeed9am, WindSpeed3pm (vitesses en km/h)

\- Humidité (%) :Humidity9am, Humidity3pm

\- Pression (hPa) :Pressure9am, Pressure3pm

\- Nébulosité (huitièmes de ciel) :Cloud9am, Cloud3pm

\- Pluie :RainToday, RainTomorrow



Le fichier weatherAUS.csv n'est pas inclus dans le dépôt : il faut le télécharger depuis Kaggle.



3\. Outils utilisés



Python, avec pandas et NumPy pour les données, Matplotlib pour les graphiques, SciPy pour les tests statistiques, scikit-learn pour la modélisation, le tout dans un notebook Jupyter.



4\. Étapes du projet

4.1 Exploration des données



\- Chargement du fichier weatherAUS.csv.

\- Étude des dimensions et des types de variables.

\- Vérification de la période et du nombre de villes.



4.2 Nettoyage des données



\- Vérification des doublons (aucun n'a été trouvé).

\- Suppression des 3 267 lignes dont RainTomorrow est inconnue.

\- Conversion de la cible en valeurs binaires (0 et 1).

\- Analyse des valeurs manquantes.

\- Contrôle de la plausibilité des températures, de l'humidité, de la pression et des précipitations : aucune valeur n'est sortie des intervalles de contrôle.



Après nettoyage, le jeu de données contient "142 193 observations", dont 22,42 % sont suivies de pluie le lendemain. Les classes sont donc déséquilibrées.



Les valeurs manquantes sont concentrées sur quelques variables : Sunshine (environ 48 %), Evaporation (43 %), Cloud3pm (40 %) et Cloud9am (38 %). Les pressions manquent dans environ 10 % des lignes. Aucune imputation n'a été faite : chaque analyse utilise les lignes où les variables concernées sont renseignées.



4.3 Analyse statistique



\- Corrélation et AUC univariée :\* pour comparer le pouvoir discriminant de chaque variable numérique (0,5 signifie aucun pouvoir discriminant).

\- Analyse par classes :\* taux de pluie selon des intervalles d'humidité et de pression à 15 h.

\- Test du khi-deux :\* pour tester l'association entre la ville et la pluie du lendemain.



4.4 Modélisation et évaluation



Une régression logistique estime la probabilité de pluie le lendemain. Trois combinaisons de variables sont comparées :



1\. Humidité à 15 h.

2\. Humidité et pression à 15 h.

3\. Humidité et pression à 9 h et 15 h.



Les données antérieures à 2015 servent à l'entraînement, celles à partir de 2015 au test, afin de ne pas utiliser le futur pour prédire le passé. La normalisation est calculée uniquement sur l'entraînement.



Les performances sont mesurées avec l'AUC, l'exactitude, le score de Brier et la calibration des probabilités.



4.5 Villes et saisonnalité



\- Comparaison des taux de pluie entre les villes.

\- Étude des variations mensuelles, globalement puis pour Darwin, Cairns, Perth, Sydney, Melbourne et Canberra.

\- Calcul de l'amplitude saisonnière de chaque ville (taux du mois le plus pluvieux moins taux du mois le plus sec).



5\. Principaux résultats



Variables les plus informatives



| Variable | Corrélation | AUC |

|---|---:|---:|

| Sunshine | −0,451 | 0,803 |

| Humidity3pm | 0,446 | 0,799 |

| Cloud3pm | 0,382 | 0,764 |

| Pressure3pm | −0,226 | 0,649 |



L'ensoleillement a une AUC légèrement supérieure à celle de l'humidité, mais il manque dans près de la moitié des observations. L'humidité à 15 h est donc plus pratique à exploiter.



Humidité et pression



\- Humidité inférieure ou égale à 30 % : 4,9 % de pluie le lendemain.

\- Humidité supérieure à 90 % : 85,6 %.

\- Pression inférieure ou égale à 1005 hPa : 49,8 %. Pression supérieure à 1020 hPa : 13,3 %.

\- Humidité supérieure à 70 % et pression inférieure à 1010 hPa : 76,8 % (6 499 jours).

\- Humidité inférieure à 40 % et pression supérieure à 1018 hPa : 1,8 % (9 346 jours).



La corrélation entre humidité et pression à 15 h est de 0,05 : les deux variables sont presque indépendantes et se complètent.



Résultats de la modélisation



| Variables utilisées | AUC | Exactitude | Brier |

|---|---:|---:|---:|

| Humidité à 15 h | 0,794 | 0,826 | 0,131 |

| Humidité + pression à 15 h | 0,831 | 0,834 | 0,121 |

| Humidité et pression à 9 h et 15 h | 0,832 | 0,835 | 0,121 |



L'ajout de la pression à 15 h améliore nettement le modèle. L'ajout des mesures de 9 h n'apporte presque rien.



L'exactitude doit être lue avec prudence : prédire en permanence l'absence de pluie donnerait déjà environ 78 % de bonnes réponses. L'AUC et le score de Brier sont donc plus informatifs.



La calibration est bonne. Par exemple, dans la tranche où le modèle annonce en moyenne 59 % de pluie, la pluie est effectivement observée dans 58,6 % des cas, et pour les probabilités les plus élevées (environ 81 % annoncées) la fréquence observée est de 84 %.



Différences entre les villes



Le taux global de pluie le lendemain est de 22,4 %.



| Villes les plus sèches | Taux | Villes les plus pluvieuses | Taux |

|---|---:|---|---:|

| Woomera | 6,8 % | Portland | 36,5 % |

| Uluru | 7,6 % | Walpole | 33,7 % |

| Alice Springs | 8,1 % | Cairns | 31,8 % |



Le test du khi-deux (χ² = 3544,8 ; 48 degrés de liberté ; p < 0,05) montre une association statistique entre la ville et la pluie du lendemain.



Saisonnalité



L'écart médian entre le mois le plus pluvieux et le mois le plus sec d'une ville est de 19,4 points de pourcentage. Il est très élevé dans les villes tropicales, avec 64,5 points à Darwin, 53,3 à Katherine et 51,9 à Witchcliffe. Il est faible dans d'autres régions, avec 3,3 points à Woomera, 9,2 à Sale et 9,2 à Cobar.



Une courbe moyenne sur toute l'Australie masque donc de fortes différences : le pays couvre plusieurs climats et ses saisons sont inversées par rapport à l'hémisphère Nord.



6\. Installation et exécution



Prérequis



Python 3 et Jupyter Notebook. Le notebook a été exécuté avec Python 3.14.



Installation des bibliothèques



bash

pip install pandas numpy matplotlib scipy scikit-learn jupyter





Préparation des données



Télécharger weatherAUS.csv depuis Kaggle et le placer dans le même dossier que le notebook.



Lancement



bash

jupyter notebook analyse\_meteo\_climat.ipynb





Exécuter ensuite les cellules dans l'ordre.



7\. Limites du projet



\- Plusieurs variables ont beaucoup de valeurs manquantes (ensoleillement, évaporation, nébulosité) et n'ont pas été imputées.

\- Les trois modèles ne sont pas testés sur exactement les mêmes observations (de 36 798 à 40 781 jours), car les variables supplémentaires ont des valeurs manquantes.

\- Les associations statistiques ne prouvent pas de relation de cause à effet.

\- Les jours consécutifs d'une même station se ressemblent, ce qui rend le test du khi-deux plus optimiste qu'il ne devrait l'être.

\- Les intervalles d'humidité et de pression servent à la lisibilité, ce ne sont pas des seuils de prévision.

\- Les résultats ne garantissent pas les performances sur d'autres périodes ou régions.



8\. Conclusion



L'humidité de l'après-midi est l'indicateur le plus utile pour anticiper la pluie du lendemain, et la pression atmosphérique lui apporte une information complémentaire : à elles deux, elles permettent d'atteindre une AUC d'environ 0,83 avec des probabilités bien calibrées. Les mesures du matin n'ajoutent presque rien.



Le risque de pluie dépend aussi fortement du lieu et de la période de l'année. Les villes australiennes se distinguent nettement entre elles, et la saisonnalité est très marquée dans le Nord tropical mais presque absente dans certaines stations de l'intérieur.



Le modèle reste volontairement simple. Il pourrait être amélioré en ajoutant la ville et la direction du vent, en testant d'autres algorithmes ou en utilisant une validation croisée temporelle.



Projet universitaire : météo et climat. Données : Bureau of Meteorology (Commonwealth of Australia), via Kaggle. Consulter les conditions d'utilisation de la source avant de redistribuer le fichier.

