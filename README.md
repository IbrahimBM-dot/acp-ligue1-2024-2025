# ACP — Profils statistiques des joueurs de Ligue 1 (2024-2025)

Les statistiques de performance permettent-elles de retrouver les postes
et les styles de jeu sans information préalable ?

## Données
43 joueurs de champ (minimum ~1000 minutes jouées), 9 indicateurs ramenés
à 90 minutes : buts, tirs, dribbles, passes, passes clés, passes décisives,
tacles, interceptions, duels aériens. Sources : FBref, WhoScored, Opta.

## Méthode
Exploration préalable (statistiques descriptives, tests de normalité,
matrice de corrélation), standardisation des variables, puis Analyse en
Composantes Principales centrée-réduite.

## Résultats
Le plan factoriel explique **75 % de l'inertie totale**.

- **Axe 1 (53 %)** : oppose profils offensifs (buts, tirs, dribbles) et défensifs (tacles, interceptions, duels aériens).
- **Axe 2 (22 %)** : distingue créateurs et distributeurs (passes, passes clés) des joueurs plus directs.

L'ACP retrouve les postes sans qu'ils lui soient fournis en entrée.

## Outils
Python, pandas, NumPy, scikit-learn, Matplotlib, seaborn.

---
Projet réalisé en binôme dans le cadre du M1 Économie appliquée (UPEC).
