# Fiche modèle — Score de défaut de paiement

**Projet :** Anticiper le défaut de paiement pour mieux piloter le risque crédit (Ghizlane Ajouhi)

## Usage prévu

Aide à la décision pour l'octroi et la surveillance d'un portefeuille de prêts : classement des dossiers par risque, score en 3 bandes (faible / moyen / élevé) avec revue humaine. **Usage exclu :** décision automatique d'octroi ou de refus.

## Données

Kaggle « Loan Default Prediction Dataset » — 255 347 prêts, 18 variables, cible défaut (11,61 %). Jeu probablement synthétique. Préparation : renommages français, catégories francisées, aucune imputation ni traitement d'outliers (audit : 0 valeur manquante, 0 doublon).

## Modèle et protocole

Régression logistique dans un pipeline scikit-learn (imputation médiane, standardisation, one-hot), pondération des classes. Split stratifié 80/20, sélection par validation croisée stratifiée 5 plis sur l'entraînement, test utilisé une seule fois. Seuil orienté rappel : 0.411 (rappel cible ≥ 80 %).

## Métriques (jeu de test, 51 069 prêts)

- ROC-AUC : 0.7616 — PR-AUC : 0.3362 — Brier : 0.1997
- Au seuil 0.411 : rappel 80.8 %, précision 19.2 %, F1 0.3099
- Bandes (taux de défaut observé) : faible 3.31 % — moyen 7.96 % — élevé 23.41 %

## Limites et vigilance

- Données probablement synthétiques : performances indicatives, recalibrage indispensable sur données réelles.
- Calibration décalée par la pondération des classes : utiliser le score en classement et en bandes, pas comme probabilité brute.
- L'âge est un facteur fort (19,39 % → 5,05 %) : vigilance biais — le score sert à surveiller et accompagner, jamais à exclure une tranche d'âge.
- Pas de dimension temporelle ni d'historique de remboursement dynamique.
