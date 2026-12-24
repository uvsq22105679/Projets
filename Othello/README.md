# Othello

Jeu d'Othello en Python avec interface graphique, réalisé par Anissa Kourban
Houssen Fassy, He Yu, Hajar Cherqi et Yohann Front-Reignier (UVSQ).

## Règles du jeu
Noir commence toujours la partie. Puis les joueurs jouent à tour de rôle, chacun étant tenu de capturer des pions adverses lors de son mouvement. Si un joueur ne peut pas capturer de pion(s) adverse(s), il est forcé de passer son tour. Si aucun des deux joueurs ne peut jouer, ou si l'othellier ne comporte plus de case vide, la partie s'arrête. Le gagnant en fin de partie est celui qui possède le plus de pions.

La capture de pions survient lorsqu'un joueur place un de ses pions à l'extrémité d'un alignement de pions adverses contigus et dont l'autre extrémité est déjà occupée par un de ses propres pions. Les alignements considérés peuvent être une colonne, une ligne, ou une diagonale. Si le pion nouvellement placé vient fermer plusieurs alignements, il capture tous les pions adverses des lignes ainsi fermées. La capture se traduit par le retournement des pions capturés. Ces retournements n'entraînent pas d'effet de capture en cascade : seul le pion nouvellement posé est pris en compte.

Par exemple, la figure de gauche ci-dessous montre la position de départ. La figure centrale montre les 4 cases où Noir peut jouer, grâce à la capture d'un pion Blanc. Enfin, la figure de droite montre la position résultante si Noir joue en d3. Le pion Blanc d4 a été capturé (retourné), devenant ainsi un pion Noir.

(source : Wikipédia)


## Fonctionnalités
- Deux modes : joueur contre joueur ou contre l'ordinateur
- IA basée sur minimax avec élagage alpha-bêta
- Évaluation selon les coins, la position et le nombre de pions
- Indices sur les coups possibles et écran des règles

## Lancer le jeu
    pip install numpy pillow
    python3 interface.py

On pose un pion avec un **clic droit**.
