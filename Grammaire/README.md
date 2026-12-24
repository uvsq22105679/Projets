# Transformation de grammaires

Programme Python qui met une grammaire algébrique sous forme normale
de Chomsky et de Greibach, puis génère les mots courts pour comparer les résultats.

## Format d'entrée
Une règle par ligne. `E` représente le mot vide, et un non-terminal
s'écrit avec une majuscule suivie d'un chiffre.

    S0 : aS0b
    S0 : E

## Utilisation
    python3 grammaire.py Grammaire1.general
    python3 generer.py 4 Grammaire.chomsky
    python3 generer.py 4 Grammaire.greibach

La première commande crée `Grammaire.chomsky` et `Grammaire.greibach`.
Les suivantes affichent les mots générés (ici avec une limite de 4).

Détails dans le [rapport](presentation.pdf).
