# Premières réflexions

Nous avons tout d’abord réfléchi à la structure globale de notre code. En particulier, l’utilisation de classes se rapportant aux différents objets étudiés et leurs utilisations en rapport avec le fichier reçu en entrée. Nous avons donc souhaité tout d'abord créer nos classes ainsi que les premières méthodes liées à celles-ci. Par exemple, nous avons une classe Etape qui se réfère aux points d'assemblage d'une grille. Nous avons également une classe Tache répertoriant toutes les tâches d'une grille. Or une tâche peut être composée de plusieurs points d'assemblage (ou Etape). Il fallait donc commencer par lier à chaque Tache les Etapes qui lui correspondent. Il en va de même pour toutes nos autres classes.

En parallèle de cela, nous avons écrit notre parceur, l'algorithme nous permettant d'extraire des fichiers fournis par Google les informations qui nous sont nécessaires. 
Après cela, et avant de commencer à réfléchir à toutes solution un algorithme permettant de calculer le score obtenu par une solution ainsi que d'écrire notre solution au format demander nous a paru être essentiel à ce stade de notre recherche.
Ce n'est qu'après que nous avons chercher des solutions, d'abord naïve puis de plus en plus élaborée.

![Untitled_Document__1_](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Untitled_Document__1_.png)

__Organisation de notre travail__

# Nos classes

Dans notre algorithme, nous utilisons 5 classes principales :
- la classe Grille : il s'agit de la grille dans laquelle s'effectue notre simulation, 
- la classe Robot : elle fait référence aux robots qui vont se déplacer dans notre grille
- la classe Mouvement : les mouvements pouvant être réalisé par un robot
- la classe Tache : les tâches à accomplir par les robots
- la classe ItemCase : il s'agit des cases composant notre grille

Nous avons également 3 classes qui sont des spécialisations de la classe ItemCase. Il s'agit en effet de classes particulières. Nous avons donc :
- la classe Etape : les points d'assemblage, il s'agit des étapes d'une tâche
- la classe Bras : les cases occupées par un bras de robot
- la classe PointMontage : il s'agit d'un point de montage auquel peut s'attacher un robot

Toutes ces classes sont liées entre elles. Par exemple, un robot est rattaché à un point de montage, il possède un bras et va chercher à effectuer des tâches. Ces tâches sont elles-mêmes composées d'étapes. Ainsi, pour atteindre une étape, un robot va donc faire des mouvements au sein de la grille.

A certaines classes, nous avons associé des méthodes. Nous avons par exemple la méthode is_stuck() rattachée à la classe Robot. Cette méthode permet de savoir si un robot est bloqué et va permettre de démarrer notre solution en cas de conflit. La méthode distance() de ItemCase, quant à elle, permet de calculer la distance euclidienne entre deux cases de la grille.

Le diagramme de classe ci-dessous répertorie toutes nos classes ainsi que les méthodes qui leurs sont associées.

![Diag_Classe__2_](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Diag_Classe__2_.png)

__Diagramme de classes__

# Notre résolution

Tout d’abord, nous avons cherché à attribuer les robots à des points de montage afin d’optimiser la couverture des robots sur la grille. Pour cela, nous avons voulu évaluer les points de montage en fonction de la densité de tâches environnantes et donc du nombre de points pouvant être potentiellement gagnés au départ du point de montage. Pour cela, nous avons défini un point de gravité pour chacune des tâches : il s’agit des coordonnées moyennes de chaque point d’assemblage de la tâche. Cela nous a permis de relier plus facilement les tâches aux points de montage.
Nous avons également ajouté une variable de proximité afin d’empêcher les robots d’être tous localisés dans la même zone et d’être, au contraire, distribuer sur toute la grille.


Une fois les robots répartis sur la grille, il nous fallait alors leur attribuer des tâches à accomplir. Pour ce faire, nous avons déterminé un facteur d’attractivité de nos tâches. Ce facteur correspond à un rapport entre les points  gagnés en effectuant la tâche avec la distance entre le premier et le dernier point d’assemblage de cette tâche.

Afin de trouver une solution à notre problème, nous simulons tout d'abord les différents mouvements de nos robots. A chaque étape, le but est de réussir à déterminer le prochain déplacement à effectuer afin de réaliser une tâche attribuée.

Pour déterminer les mouvements des robots dans la grille, nous avons dans un premier temps affecté à chaque case des grilles un poids. Ce poids permet de déterminer la nature de la case. 
Les poids affectés sont :
	0 pour un point de montage
	-1 pour le bras d’un autre robot (même si celui-ci est sur un point d’assemblage)
	1 pour les cases occupées par le bras du robot étudié
	100 pour une case vide
	150 pour un point d’assemblage (étape d’une tâche)

Le chemin d’un robot va être déterminé en fonction de la distance euclidienne entre la pince du robot à sa cible, un point d’assemblage. Ce chemin va également prendre en compte les poids attribués précédemment et ne pas passer par des cases interdites comme par exemple les points de montage et les cases occupées par d’autres robots.
Nous préférons utiliser un algorithme moins coûteux en temps d’exécution bien que donnant des solutions moins optimales afin de gagner en temps de calcul. Nous utiliserons par la suite un algorithme de recherche du plus court chemin de type A star lorsqu’il y aura des conflits.

Le chemin calculé va également prendre en compte la rétractation du bras du robot. Nous allons en effet rechercher si une case occupée par le bras du robot est plus proche du point d’assemblage que la pince du robot en utilisant la distance de Manhattan. Si une telle case est trouvée, le robot va donc se rétracter jusqu’à la case et chercher son chemin vers le point d’assemblage à partir de cette case plutôt que de continuer à avancer.

Lorsqu’un robot va rencontrer un obstacle (autres bras de robot, point de montage, bord de la grille…), celui-ci va alors attendre pendant 1 tour. Pendant cette attente, une variable que nous appelons stuck va être augmentée.
Un algorithme de recherche du plus court chemin de type A star va être utilisé afin de déterminer le chemin le plus court entre le robot et sa destination, celui-ci prend en compte les poids que nous avons affecté précédemment aux cases. L’algorithme de recherche du plus court chemin ne va pas s'exécuter sur l’ensemble de la grille mais sur une portion réduite de celle-ci afin de réduire le temps de calcul. Pour cela, nous avons créé une variable d'élargissement qui va nous permettre de définir un secteur d'analyse pour la recherche du plus court chemin. Lorsque la variable stuck est augmentée, cela va également nous permettre d’augmenter le facteur d'élargissement en le multipliant par deux et donc d’élargir le périmètre de recherche de notre plus court chemin.
Si après une attente de plusieurs tours le robot n’a toujours pas trouvé de chemin adapté pour atteindre sa destination, c’est-à-dire si la variable stuck a atteint un maximum, nous cherchons un chemin différent. Dans ce cas, le robot va se rétracter jusqu’à son point de montage et recommencer sa recherche de chemin depuis le début.


# Exemple de résolution sur une grille quelconque

## Résolution classique

Nous allons à présent expliqué le fonctionnement de notre algorithme sur une petite grille quelconque.

![Grille_vide](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Grille_vide%20(1).jpg)

__Schéma d'une grille quelconque__

La grille que nous allons étudier est une grille faisant 7 cases x 7 cases, elle possède 3 points de montage et 3 points d'assemblage. Nous souhaitons réaliser les 3 tâches associées à cette grille.
Tout d'abord, afin de pouvoir associer les points de montage aux différentes tâches, nous calculons le barycentre de chacune des tâches.
Pour les tâches 2 et 3, nous utilisons le calcul du milieu d'un segment ((x1 + x2)/2 ; (y1 + y2)/2).

![2_-_barycentres](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/2_-_barycentres.jpg)

__Schéma de notre grille avec les barycentres associés à chaque tâche__

Une fois que les barycentres sont trouvés, nous calculons la distance entre ceux-ci et les différents points de montage à l'aide de la formule AB² = (xB - xA)² + (yB - yA)².

On trouve donc :

Tâche 1, barycentre (1;3):
- Point de montage (2;2) : d = (1-2)² + (3-2)² = **2**
- Point de montage (4;4) : d = (1-4)² + (3-4)² = 10
- Point de montage (7;6) : d = (1-7)² + (3-6)² = 45

     
Tâche 2, barycentre (3;4,5):
- Point de montage (2;2) : d = (3-2)² + (4,5-2)² = 7,5
- Point de montage (4;4) : d = (3-4)² + (4,5-4)² = **1,25**
- Point de montage (7;6) : d = (3-7)² + (4,5-6)² = 18,25

Tâche 3, barycentre (2,5;3):
- Point de montage (2;2) : d = (2,5-2)² + (3-2)² = **1,25**
- Point de montage (4;4) : d = (2,5-4)² + (3-4)² = 3,25
- Point de montage (7;6) : d = (2,5-7)² + (3-6)² = 29,25

On associe ensuite chaque tâche avec le point de montage le plus proche. C'est-à-dire, les tâches 1 et 3 sont associées au point de montage (2;2) tandis que la tâche 2 est associée au point de montage (4;4). C'est donc sur ces 2 points de montage que nos robots seront attachés.

![5_-_robot_et_tâche](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/5_-_robot_et_t%C3%A2che.jpg)

__Schéma de notre grille avec les robots associés à leur point de montage__

Une fois que les robots sont associés à leur point de montage et que les tâches à effectuer par chacun d'eux ont été décidé, nous allons calculer un ratio entre le nombre de point rapporté par la tâche et la distance calculée précédemment afin de déterminer la tâche à réaliser en première.

![6_-_robot_et_ratio](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/6_-_robot_et_ratio.jpg)

__Schéma de notre grille et calcul des ratios pour les différentes tâches__

Le robot 1 situé au point de montage (2;2) va donc réalisé la tâche 3 en premier puisque son ratio (point/distance) est meilleur. Le robot 2 du point de montage (4;4) va lui réalisé la tâche 2.

Une fois que les tâches à réaliser ont été déterminée, les 2 robots se mettent en mouvement. Pour cela, ils vont chercher la plus courte distance euclidienne entre le point d'assemblage qu'ils veulent rejoindre et leur pince.

![MOOV_1](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/MOOV_1.jpg)

__Schéma - Premier mouvement des robots__

Au second tour, le robot 1 a pu rejoindre le point d'assemblage (1;3), le premier point d'assemblage de sa tâche. Il poursuit ensuite en direction de son second point d'assemblage.

![Moov_2](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Moov_2.jpg)

__Schéma - Deuxième mouvement des robots__

Au tour suivant, le robot 2 a rejoint son premier point d'assemblage (5;6). Afin d'atteindre son deuxième point d'assemblage, il va a présent se rétracter et repartir depuis son point de montage. En effet, celui-ci est plus proche du point d'assemblage (1;3) que la pince du robot 2.

![Moov3](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Moov3.jpg)

__Schéma - Troisième mouvement des robots__

Après 2 tours, le robot 1 a atteint le deuxième point d'assemblage de la tâche 3. Il a donc fini cette tâche. Le score total est donc augmenter de 15 points.
Le robot 1 a une deuxième tâche d'assignée, la tâche 1. Il va donc l'effectuer.

![Moov6](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Moov6.jpg)

__Schéma - Cinquième mouvement des robots__

Alors que le robot 2 a fini de se rétracter et est reparti en direction du point d'assemblage (1;3), le robot 1 a quant a lui atteint ce point d'assemblage est a pu réaliser la tâche 1. Le score total gagne donc 5 points de plus. 
Le robot 1 n'a plus de tâche à réaliser. Il va donc maintenant se rétracter jusqu'à son point de montage afin de libérer de la place pour d'autres robots.

![Moov10](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Moov10.jpg)

__Schéma - Huitième mouvement des robots__

Le robot 1 s'est complètement rétracté. Le robot 2 a atteint le point d'assemblage (1;3) et a donc accompli sa tâche. Toutes les tâches ont été réalisées. Le score total est donc de 15 + 5 + 10 = **30**.

![Moov13](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Moov13.jpg)

__Schéma - Dixième mouvement des robots__

## Cas d'une collision

Nous voulons à présent montrer le déroulé de notre algorithme en cas de collision entre 2 robots. Nous nous plaçons dans la même grille que précédemment.

![Collision_setup](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Collision_setup.jpg)

__Schéma de la situation de départ de notre collision__

![Collision_2](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Collision_2.jpg)

__Schéma collision - Etape 1__

![Collision_3](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Collision_3.jpg)

__Schéma collision - Etape 2__

![Collision_4](https://github.com/slavi010/polyhash-2020/blob/master/image_readme/Collision_4.jpg)

__Schéma collision - Etape 3__

# Détails de notre solution en fonction des grilles A, B, C, D, E et F

Nous avons donc vu le fonctionnement général de notre code. Les seules choses qui peuvent diverger d’un cas à un autre sont des paramètres d’options , comme par exemple le choix des points de montage, l’assignement d’un robot à une nouvelle tâche et le choix de la prochaine étape. Ces options varient en fonction des configurations de chaque fichier afin d’avoir le meilleur dénouement et score final. 

Le fichier d’entrée A est cependant particulier. En effet, au vu de sa petite grille et de sa complexité tout à fait réalisable par un humain, nous avons donc résolu à la main le problème afin d’économiser du temps de calcul et se concentrer sur des cas plus complexes.