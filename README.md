# Anticiper le défaut de paiement pour mieux piloter le risque crédit

**Analyse et modélisation prédictive de 255 347 prêts en Python — audit des données, facteurs de risque, score en 3 bandes et recommandations d'octroi**

*Projet portfolio de Ghizlane Ajouhi — Credit Risk & Banking*

![Planche de synthèse](outputs/dataviz/planche_synthese.png)

## La question métier

Quels profils d'emprunteurs présentent le plus fort risque de défaut de paiement, et peut-on l'anticiper avec un score fiable et explicable, utilisable comme aide à la décision d'octroi et de surveillance du portefeuille ?

## Chiffres clés

| Indicateur | Valeur |
|---|---|
| Prêts analysés | 255 347 |
| Taux de défaut global | 11.61 % |
| Modèle retenu | Régression logistique |
| ROC-AUC (test) | 0.7616 |
| PR-AUC (test) | 0.3362 |
| Rappel au seuil orienté rappel (0.411) | 80.8 % des défauts détectés |
| Taux de défaut observé — bande faible / moyenne / élevée | 3.31 % / 7.96 % / 23.41 % |
| Variable la plus utilisée par le modèle | Âge |

## Méthode (5 phases)

1. **Audit et préparation** — audit qualité rejoué en Python et rapproché des contrôles Power Query existants ; renommages de colonnes en français et francisation des catégories ; aucune imputation, aucun traitement d'outliers.
2. **Analyse exploratoire** — taux de défaut par variable avec effectifs et tailles d'effet ; verdict explicite sur 5 hypothèses métier. Résultat marquant : 19,39 % de défauts chez les 18-30 ans contre 5,05 % chez les 61 ans et plus.
3. **Modélisation** — split stratifié 80/20, validation croisée 5 plis, pipelines sans fuite de données, comparaison régression logistique / Random Forest / HistGradientBoosting sur ROC-AUC et PR-AUC, seuil choisi avec priorité au rappel.
4. **Score de risque en 3 bandes** — taux de défaut réellement observé par bande sur le test, courbe de gains par décile, analyse des erreurs.
5. **Restitution** — 13 figures chartées, planche de synthèse type dashboard, rapport final détaillé (PDF + DOCX).

## Livrables

- `notebooks/credit_risk_banking.ipynb` — notebook exécuté de bout en bout (fonctions réutilisables documentées)
- `outputs/figures/` — figures du rapport ; `outputs/tables/` — table source derrière chaque figure
- `outputs/model/metriques.json` — métriques complètes du modèle retenu
- `rapport/` — rapport final détaillé (PDF + DOCX)
- `MODEL_CARD.md` — fiche modèle : usage prévu, données, métriques, limites

## Limites

Jeu de données Kaggle probablement synthétique (distributions très homogènes, aucune valeur manquante), sans dimension temporelle ni historique de remboursement dynamique. Le score est une **aide à la décision** : il ne déclenche jamais, à lui seul, un refus automatique, et l'âge — facteur fort dans les données — sert à la surveillance et à l'accompagnement, jamais à exclure une tranche d'âge.

## Reproductibilité

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt   # Windows : .venv\Scripts\pip
# placer Loan_default.csv dans data/ (voir data/README.md)
.venv/bin/jupyter nbconvert --to notebook --execute notebooks/credit_risk_banking.ipynb --inplace
```

Graine fixe (`random_state = 42`) ; tous les chiffres de ce README proviennent de `outputs/model/metriques.json`, généré par le notebook.
