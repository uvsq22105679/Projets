# Asteroids en Rust

Version du jeu d'arcade Asteroids, réalisée en binôme avec la bibliothèque Macroquad
dans le cadre d'un projet universitaire (UVSQ).

## Fonctionnalités
- Trois niveaux de difficulté
- Astéroïdes de trois tailles, qui se divisent lorsqu'ils sont touchés
- Vaisseau avec inertie et bouclier
- Passage d'un bord de l'écran à l'autre pour le vaisseau et les astéroïdes
- Sprites, effets sonores, écrans de victoire et de défaite

## Commandes

**Menu**

<kbd>B</kbd> facile · <kbd>I</kbd> intermédiaire · <kbd>H</kbd> difficile, puis <kbd>Entrée</kbd> pour lancer

**En jeu**

| Touche | Action |
|:---:|---|
| <kbd>↑</kbd> | Accélérer |
| <kbd>↓</kbd> | Freiner |
| <kbd>←</kbd> <kbd>→</kbd> | Tourner |
| <kbd>Espace</kbd> | Tirer |
| <kbd>Échap</kbd> | Quitter |


## Commandes

| Touche | Action |
|---|---|
| B, I, H puis Entrée | Choisir le niveau et lancer la partie |
| ↑ / ↓ | Accélérer / freiner |
| ← / → | Tourner |
| Espace | Tirer |
| Échap | Quitter |

## Lancer le jeu
    cd Asteroids
    cargo run --release

## Conception
Le trait `StellarObject` regroupe le comportement commun au vaisseau,
aux astéroïdes et aux projectiles (position, déplacement, collision).
Des tests unitaires se lancent avec `cargo test`.
