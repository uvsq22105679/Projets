# Plus courts chemins dans un réseau

Application Python qui génère un réseau de 100 nœuds organisés en
trois niveaux et affiche le meilleur chemin entre deux d'entre eux.

## Fonctionnement
- Génération aléatoire du réseau : 10 nœuds centraux, 20 intermédiaires et 70 en périphérie
- Vérification que tous les nœuds sont reliés (parcours en largeur)
- Calcul des plus courts chemins (algorithme de Floyd-Warshall)
- Affichage graphique avec Tkinter

## Lancer le programme
    pip install numpy
    python3 Graphes.py

Saisir deux numéros entre 0 et 99, puis cliquer sur **Afficher** :
le chemin apparaît en noir.

Détails dans la [présentation](Presentation.pdf).
