# Contexte
Notre sujet est basé sur celui du tournoi final du Google Hash Code 2020. Il s’agit d’un concours de code par équipe de 2 à 4. Le but de ce concours est de résoudre un problème algorithmique d'optimisation en moins de 4 heures. 
Le concours comporte deux phases, une phase de qualification ainsi qu’un tournoi final réalisé dans les locaux de Google.
Notre équipe a eu l'ensemble du premier semestre pour proposer des solutions et les améliorer.

# Description du problème
Le problème que nous devons résoudre est centré sur une grille d’assemblage de smartphones. A chaque grille d’assemblage est associée une liste de tâches à réaliser par des robots installés sur la grille.
Afin de résoudre ce problème, nous avons une liste des positions d’installation possibles pour nos robots, une liste de points d’assemblage (étapes de nos tâches), un nombre de robots ainsi qu’un délai maximum.
Chaque tâche est composée d’un ou plusieurs points d’assemblage à visiter et permet d'obtenir un nombre de points donné une fois réalisée dans son intégralité.
Il est alors demandé de réaliser un maximum de tâches afin d’obtenir le meilleur score. Dans le cas où la réalisation de toutes les tâches est difficile, il devient important de pouvoir choisir quelles tâches faire en priorité.

![Grille_vide](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Grille_vide.jpg)

__Schéma d'une grille d'assemblage - Exemple__

# Les données à notre disposition
Pour nous permettre de résoudre ce problème, nous avons à notre disposition l'énoncé de celui-ci, ainsi que les fichiers d’entrée des différentes grilles décrivant :
	La taille de la grille, les points de montage et d’assemblage, le temps accordé, la liste des tâches à réaliser et le score associés.

## Exemple de fichier d’entrée
| Valeurs dans le fichier | Grâce à ce fichier, on sait que |
| :------ | :--- |
| 5 4 2 3 3 5 | La grille d’assemblage fait 5 cases de largeur et 4 cases en hauteur, nous avons 2 bras de robot à notre disposition et 3 points de montage. Il y a 3 tâches à réaliser en 5 étapes maximum. |
| 1 1         | Les points de montages sont aux coordonnées (1,1), (1,3), (3,2). |
| 1 3         |  |
| 3 2         |  |
| 10 2        | La tâche 0 vaut 10 points et contient 2 points d’assemblage : |
| 2 3 3 3     | (2,3) et (3,3) |
| 5 1         | La tâche 1 vaut 5 points et contient 1 point d’assemblage : |
| 4 0         | (4, 0). |
| 1 1         | La tâche 2 vaut 10 points et contient 1 point d’assemblage : |
| 3 3         | (3,3). |



# Composantes du problème
## Grilles
Ce problème comporte 6 grilles différentes, chacune ayant des caractéristiques qui lui sont propres :

| Nom | Taille (en case) | Robots | Point de montage | Tâches  | Temps (en étape) |
|:---:| :--------------: | :----: | :--------------: | :-----: | :--------------: |
| a_example | 5x4 | 2 | 3 | 3 | 5 |
| b_single_arm | 100x100 | 1 | 10 | 1 000 | 10 000 |
| c_few_arms | 500x500 | 10 | 1 000 | 100 | 10 000 |
| d_tight_schedule | 100x100 | 100 | 500 | 1 000 | 200 |
| e_dense_workspace | 100x100 | 100 | 1 000 | 1 000 | 10 000 |
| f_centralized | 300x300 | 50 | 100 | 1 000 | 10 000 |





Certaines cases de ces grilles sont des points de montage pour les bras du robot ou des points d’assemblage qui vont être visités par le bras robot.


## Bras de robot
Chaque bras de robot va être attaché à un point de montage, il s’agit de la position initiale du bras (au maximum un robot par point de montage). Le robot ne va jamais se séparer de son point de montage, seul son bras va pouvoir se déplacer en s'allongeant. Les bras sont également pourvus d’une pince, c’est la dernière case du bras.
Les bras robotiques peuvent déplacer leur pince dans 4 directions (en haut, en bas, à droite, à gauche), ils peuvent se rétracter (revenir à la case précédemment occupée par la pince) ou attendre pendant un tour.
Les robots ne peuvent pas occuper une case déjà occupée par le bras d’un autre robot ou par son propre bras. Ils ne peuvent pas non plus occuper les points de montage (même si ceux-ci ne sont pas occupés) ou sortir de la grille.

## Tâches
Chaque tâche est composée de plusieurs points d’assemblage qui doivent être visités dans l’ordre par un seul bras robotique. Un même point d’assemblage peut apparaître dans plusieurs tâches différentes, voire plusieurs fois dans la même tâche. 
Lorsqu’il résout une tâche, un robot va passer par tous les points d’assemblage listés pour la tâche. Un robot ne peut accomplir qu’une seule tâche à la fois.
Chaque tâche possède un score associé, ce score ne sera reçu que si la tâche est complètement terminée. On ne peut accomplir une tâche qu’une et une seule fois mais nous ne sommes pas obligés d’accomplir toutes les tâches proposées.


# Calcul du score de notre solution
Chaque solution que nous soumettons, c’est-à-dire chaque répartition de robots et des tâches liées à chacun pour une grille, va obtenir un score. Ce score est la somme des scores des tâches que nous planifions de réaliser.
Pour chaque soumission, il faut prendre en compte que si une tâche est planifiée, elle doit être complètement accomplie. Si cela n’est pas fait, notre score sera nul. Si on observe des conflits entre les robots, c’est-à-dire si deux ou plusieurs robots essaient d’accéder à une même case en même temps, notre score sera nul. Enfin, si un robot essaie d’accéder à une case non autorisée (en dehors de la grille, sur un point de montage d’un robot, etc.), le score sera également nul.

Afin de valider nos scores, nous avons à notre disposition un juge-arbitre. Celui-ci nous permet d'authentifier nos solutions.

# Fichier de sortie
Afin de proposer nos solutions, nous devons les rédiger selon un format précis. Ce fichier de sortie contient le nombre de bras robot utilisé, les coordonnées du point de montage auquel ils sont attachés, le nombre de tâches que chaque robot réalise et le nombre de mouvements du robot.
Ce fichier sera communiqué à un arbitre, fourni par nos professeurs. Cet arbitre va nous permettre de pouvoir évaluer notre solution, notamment en vérifiant le calcul du score de la solution fournie. 

Les mouvements du robot sont décrit comme suit :
- R – mouvement de la pince d’une case vers la droite,
- L – mouvement de la pince d’une case vers la gauche,
- U – mouvement de la pince d’une case vers le haut,
- D – mouvement de la pince d’une case vers le bas,
- W – attendre pour une étape

## Exemple de fichier de sortie
| Valeurs dans le fichier | Grâce à ce fichier, on sait que |
| :------ | :--- |
| 2       | On utilise 2 bras robotisés. |
| 1 3 2 3 | Le premier bras est monté au point de montage (1,3), il travaille sur 2 tâches et va faire 3 mouvements. |
| 0 2     | Les tâches sur lesquelles il travaille sont les tâches 0 et 2. |
| R R W   | La pince va aller à droite, à droite et attendre. |
| 3 2 1 3 | Le deuxième bras est monté au point de montage (3,2), il travaille sur 1 tâche et va faire 3 mouvements. |
| 1       | La tâche sur laquelle il travaille est la tâche 1. |
| R D D   | La pince va aller à droite, en bas et en bas. |