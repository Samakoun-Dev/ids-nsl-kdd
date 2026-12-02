# Détection d'intrusions réseau par machine learning (IDS, NSL-KDD)

Projet de fin d'études, Licence SMI, Faculté des Sciences de Meknès (Université Moulay Ismaïl), soutenu le 23/06/2025.
Encadrant : Pr Brahim Aksasse · Réalisé en binôme avec Mohamed Moustapha MBow.

> 🔒 Le code source est dans un dépôt privé. Il est disponible sur demande (voir Contact).

## Objectif
Concevoir un système de détection d'intrusions qui classe les connexions réseau en **normales** ou **attaques**,
comparer quatre algorithmes supervisés et fournir une interface graphique pour analyser un fichier de connexions.

## Données
Jeu de données **NSL-KDD** (version corrigée de KDD'99) :
- 125 973 connexions d'entraînement (`KDDTrain+`) et 22 544 de test (`KDDTest+`)
- 41 caractéristiques par connexion (protocole, service, flags TCP, statistiques de trafic…)
- Catégories d'attaques : DoS, Probe, R2L, U2R

## Méthode
1. **Prétraitement** : encodage des variables catégorielles (`LabelEncoder`), normalisation (`StandardScaler`)
2. **Cible** : classification binaire (normal / attaque)
3. **Découpage** : 80 % entraînement / 20 % test (`random_state=42`) sur `KDDTrain+`
4. **Modèles** : Random Forest (100 arbres), KNN (k=5), SVM (noyau RBF), MLP (1 couche de 100 neurones)
5. **Évaluation** : accuracy, précision, rappel, F1-score, matrices de confusion

![Pipeline](docs/pipeline.png)
```mermaid
flowchart LR
    A["Lecture des données<br/>(KDDTrain+)"] --> B["Encodage<br/>(LabelEncoder)"]
    B --> C["Normalisation<br/>(StandardScaler)"]
    C --> D["Découpage<br/>80 % / 20 %"]
    D --> E["Entraînement<br/>RF · KNN · SVM · MLP"]
    E --> F["Évaluation<br/>accuracy, F1, matrices"]
    E --> G["Interface Tkinter"]
```

## Résultats
Mesures sur un échantillon de 1 500 connexions :

| Modèle | Accuracy | Faux positifs | Faux négatifs | Temps de test |
|---|---|---|---|---|
| Random Forest | 100 % | 0 | 0 | 93,75 ms |
| KNN | 99,93 % | 0 | 1 | 4 953 ms |
| MLP | 99,67 % | 1 | 4 | 31,25 ms |
| SVM | 98,93 % | 7 | 9 | 2 239 ms |

![Matrice de confusion Random Forest](docs/matrice-rf.png)
![Comparaison des modèles](docs/comparaison.png)

<!-- À activer après l'évaluation sur KDDTest+ : supprimer ces balises et remplir le tableau
### Évaluation sur le jeu de test officiel KDDTest+ (22 544 connexions)
| Modèle | Accuracy | Précision | Rappel | F1-score |
|---|---|---|---|---|
| Random Forest | | | | |
| KNN | | | | |
| MLP | | | | |
| SVM | | | | |
-->

## Interface graphique (Tkinter)
Chargement d'un fichier CSV de connexions, choix du modèle, verdict normal/attaque pour chaque ligne,
comparaison des quatre modèles et export d'un rapport HTML. Lorsque le fichier contient les étiquettes
d'origine, le type d'attaque associé et une recommandation de remédiation sont affichés (table de correspondance).

![Interface](docs/interface.png)
![Rapport HTML](docs/rapport.png)

## Limites et pistes d'amélioration
- Le système effectue une détection binaire. Il ne prédit pas le type d'attaque : celui-ci provient de l'étiquette du fichier fourni.
- Les résultats ci-dessus sont obtenus sur des données issues de NSL-KDD ; ils ne garantissent pas les mêmes performances sur du trafic réel.
- NSL-KDD est un jeu ancien. Valider sur des données récentes (CIC-IDS2017, UNSW-NB15) est une suite logique.
- Pistes : approche hybride signatures + anomalies, détection en temps réel, intégration à un SIEM.

## Technologies
Python · scikit-learn · pandas · joblib · Matplotlib · Seaborn · Tkinter · Pillow

## Contact
Samakoun Kamissoko · [LinkedIn](https://www.linkedin.com/in/samakoun-kamissoko-a25248355) · [Portfolio](https://samakoun-dev.github.io)

© 2026 Samakoun Kamissoko. Tous droits réservés.# ids-nsl-kdd
Détection d'intrusions réseau par machine learning (NSL-KDD, Python) – projet de fin d'études
