# Risk Attrition Client — Prédiction du risque d'attrition bancaire

**Auteur :** Aboubacar B. KOUMA

## Contexte et objectifs

Ce projet vise à transformer des données textuelles (verbatims de satisfaction client) en variables exploitables pour modéliser le risque de départ (attrition) d'une clientèle bancaire.

- **Objectif 1** : automatiser l'évaluation des commentaires de satisfaction client afin d'en dégager un classement du moins favorable au plus favorable.
- **Objectif 2** : dégager des tendances et observer les corrélations avec les autres variables clients afin de formuler des recommandations commerciales et d'orienter les actions du comité pour mieux gérer et fidéliser la clientèle.

## Données

Le jeu de données (`Dataset.xlsx`) contient 102 clients et 13 variables, notamment :

| Variable | Description |
|---|---|
| `Satisfaction_Client` | Verbatim texte du commentaire client |
| `Revenus` | Revenus du client |
| `Nbre_Credits` | Nombre de crédits souscrits |
| `nbre_retraits` | Nombre de retraits |
| `Risque_dattrition` | Cible : le client est-il parti (oui/non) |
| `Type_produit` | Produit bancaire détenu |
| `nbre_conseils_agence` / `nbre_conseils_enligne` | Nombre de sollicitations en agence / en ligne |
| `Solde_30` | Solde à 30 jours |
| `Sexe`, `Livret_A`, `Age`, `Etudes` | Variables sociodémographiques |

## Méthodologie

### 1. Analyse de sentiments (NLP)
Les commentaires clients sont scorés de 1 à 5 étoiles à l'aide du modèle **DistilCamemBERT** (`cmarkea/distilcamembert-base-sentiment`),  
un modèle NLP entraîné en français, mieux adapté aux nuances du secteur bancaire francophone qu'un modèle BERT généraliste.   
Ce score alimente une nouvelle variable `satisfaction`, plus riche qu'une simple classification positive/négative.

### 2. Exploration visuelle (ACP)
Une Analyse en Composantes Principales (PCA à 2 dimensions) est utilisée pour visualiser la séparation entre clients fidèles et clients à risque,  
après standardisation des variables numériques (`Revenus`, `Solde_30`, `satisfaction`, `Nbre_Credits`, `nbre_conseils_enligne`).

### 3. Modélisation prédictive
Plusieurs modèles de classification sont entraînés et comparés sur les variables numériques et catégorielles (encodées via `OneHotEncoder`) :
- Random Forest (avec extraction de l'importance des variables)
- Régression Logistique (Logit, via `statsmodels`, pour l'interprétabilité des coefficients)
- Naive Bayes gaussien
- Arbre de décision (profondeur limitée à 3, pour des règles de gestion lisibles)
- AdaBoost / Voting Classifier (assemblage de modèles)

## Résultats clés

- **Performance globale : 90,5 %** de bonnes prédictions sur le jeu de test.
- **Précision (classe "risque") : 86 %** — lorsque le modèle signale un client à risque, il a raison dans 86 % des cas.
- **Rappel : 86 %** — le modèle détecte 6 des 7 clients réellement partis dans l'échantillon de test.
- Dans le modèle Logit, deux variables ressortent comme statistiquement significatives :
  - **Revenus** (p = 0,007) : effet négatif fort sur le risque de départ — facteur de stabilité structurelle.
  - **Satisfaction** (p = 0,044) : effet négatif, mais environ trois fois plus faible que celui des revenus.

## Enseignements métier (Business Insights)

Trois profils clients se dégagent de l'analyse croisée des modèles :
- **Profil sécurisé** : revenus supérieurs à 2 681 €, risque de départ faible.
- **Profil fragile** : revenus modérés, où la satisfaction devient un levier de rétention critique.
- **Signal d'alerte** : l'usage intensif des conseils en ligne n'est pas un signe d'engagement mais souvent une recherche d'information précédant une clôture de compte.

## Recommandations stratégiques

1. **Ciblage prioritaire des revenus modérés** : alertes automatiques "haute priorité" dès qu'une baisse de satisfaction est détectée pour ce segment.
2. **Réinterprétation du conseil en ligne** : intégrer le modèle Random Forest au CRM pour déclencher une alerte et un contact humain proactif après trois sollicitations digitales répétées en un mois.
3. **Valorisation de la satisfaction** : levier d'action secondaire mais direct pour retenir un client dont la situation financière se dégrade.
4. **Crédit comme outil de rétention** : taux préférentiels aux hauts revenus pour verrouiller la relation long terme ; domiciliation bancaire et apport renforcés pour sécuriser les profils fragiles.
5. **Anticipation des rachats de crédit** : repérer les clients consultant massivement les simulateurs en ligne pour proposer une renégociation avant qu'ils ne sollicitent la concurrence.

## Stack technique

- **Langage** : Python 3.13.7
- **Data** : pandas, numpy, openpyxl (lecture Excel)
- **NLP** : transformers (pipeline `sentiment-analysis`, modèle DistilCamemBERT)
- **Machine Learning** : scikit-learn (RandomForest, AdaBoost, VotingClassifier, LogisticRegression, LDA, PLS, Naive Bayes, DecisionTree, PCA, StandardScaler, OneHotEncoder, ColumnTransformer), statsmodels (régression Logit)
- **Visualisation** : matplotlib, seaborn

## Installation et exécution

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels transformers openpyxl
```

Placer le fichier `Dataset.xlsx` à la racine du projet,  
puis exécuter le notebook `Risk_Attrition_Client.ipynb` cellule par cellule (Jupyter Notebook ou VS Code).


## Limites

- Échantillon réduit (102 clients), à considérer comme un proof of concept plutôt qu'un modèle prêt pour la production.
- Le score de satisfaction dépend d'un modèle NLP pré-entraîné généraliste, non spécifiquement fine-tuné sur du vocabulaire bancaire.
