### Voici comment fonctionne notre algortihme résolvant des rubik's cube.

Notre première idée était de réoudre le cube comme il est résolu en blind (résolution à l'aveugle) car on n'aurait pas besoin de coder les mouvements pour changer la représentation du cube dans le code. On aurait seulement eu besoin d'une représentation du cube mélangé et on aurait pu résoudre le cube. On a codé cette idée avec la méthode Pochmann (méthode basique de blind) mais c'était très lent ( ~300 mouvements pour une résolution), donc on a commencé à se renseigner sur des méthodes de blind plus rapides. On a trouvé la méthode [Beyer-Hardwick](https://www.speedsolving.com/wiki/index.php/Beyer-Hardwick_Method) pour résoudre les arêtes. Elle est très rapide, on a donc décidé de l'utiliser. Ensuite, Lucas a eu la brillante idée que l'on a un avantage sur les speedcubers en blind : on peut modifier la représentation du cube dans notre "tête" (c'est-à-dire le programme pour nous). On revenait sur notre première décision de ne coder aucune mouvements mais cela était nécessaire pour aller plus vite. On avait donc besoin de la méthode la plus rapide pour résoudre les coins. Il a de nouveau eu une idée brillante : résoudre les coins d'un 3x3x3 revient à résoudre un 2x2x2 ! On a donc décidé d'utiliser la méthode [Orthega](https://www.speedsolving.com/wiki/index.php/Ortega_Method) pour résoudre les coins. Ceci est l'idée principale de notre algorithme, voici des explications plus détaillées :

**N'oubliez pas que ce n'est absolument pas la méthode la plus rapide pour résoudre un cube, c'est seulement la méthode la plus simple pour nous avec nos connaissances basiques en programmation.**

### Première étape : résoudre les coins

Comme nous avons expliqué, nous résolvons les coins en utilisant la méthode Orthega. Le principe est d'amener tous les coins blancs sur la face blanche, tous les coins jaunes sur la face jaune et ensuite il n'y a que 5 cas pour résoudre les coins.

- On a choisi de placer les coins blancs en premier.
- On vérifie s'il y a des coins déjà bien placés.
- Ensuite, tant que tous les coins blancs ne sont pas bien placés :
  - On vérifie d'abord si le coin Jaune-Vert-Orange (appelé JVO dans le programme) a du blanc (c'est-à-dire si l'un de ses "stickers" est blanc).
  - Si oui, on regarde où il y a de la place pour placer le coin sur la face blanche.
    - On réalise les mouvements correspondants pour placer le coin sur la face blanche avec son sticker blanc sur la face blanche.
  - Sinon, on regarde un autre coin jusqu'à trouver un coin possédant du blanc et on répète les étapes précédentes.
- Quand tous les coins blancs ont leur sticker blanc sur la face blanche, tous les coins jaunes sont sur la face jaune.
- On doit maintenant orienter les coins (mettre les stickers jaunes des coins sur la face jaune).
- La méthode Orthega nous donne les méthodes à utiliser (c'est comme des [OLL](https://www.speedsolving.com/wiki/index.php/OLL) mais sans se soucier des arêtes donc les algorithmes sont plus courts). On détecte donc le cas en regardant où sont placés les stickers jaunes et on réalise l'algorithme correspondant.
- On regarde ensuite les couleurs des coins pour savoir dans lequel des 5 coins de la méthode Orthega nous sommes.
- On applique l'algorithme correspondant.

Les coins sont maintenant résolus !

### Seconde étape : résoudre les arêtes

Comme nous avons précédemment expliqué, on utilise la méthode Beyer-Hardwick pour résoudre les arêtes. Le principe est d'utiliser une arête en tant que buffer, regarder où cette arête doit aller ensuite regarder quelle arête est à cet emplacement et on regarde où elle doit aller. Chaque combinaison de 2 arêtes (car même si on regarde 3 arêtes, on ne place que celle à la place du buffer, la première, et celle présente à la place de la précédente) est référencée donc on a juste à appliquer les mouvements correspondants et la première arête (celle à la place du buffer), et la deuxième (celle à l'emplacement de la première) seront envoyés dans leur emplacement. On continue ce procédé jusqu'à ce que le cube soit résolu.

- On regarde premièrement s'il y a déjà des arêtes bien placées.
- On regarde s'il y a des arêtes inversées (arêtes à leur emplacement mais retournées sur elles-mêmes), on les résoudra plus tard.
- On regarde l'arête présente dans l'emplacement du buffer (emplacement de l'arête BLEUE-ROUGE).
  - Si l'arête est le buffer (arête BLEUE-ROUGE), on trouve deux emplacements libres (emplacements où ce ne sont pas les bonnes arêtes présentes à cet endroit) et on applique l'algorithme correspondant pour ramener une nouvelle arête à la place du buffer.
  - Si l'arête n'est pas le buffer, on regarde où cette arête doit aller : 
    - Si l'arête à cet emplacement est le buffer (arête BLEUE-ROUGE), on trouve un emplacement libre pour cette arête et on applique l'algorithme correspondant qui va envoyer la première arête à sa place, envoyer le buffer à l'emplacement libre et envoyer l'arête à cet emplacement à l'emplacement du buffer.
    - Si l'arête n'est pas le buffer, c'est un cas normal et on regarde où cette arête doit aller et on applique les mouvements correspondants.
- On répète ces étapes tant que les arêtes ne sont pas toutes bien placées.
- On va maintenant traité le problème des arrêtes inversées, s'il y en avait une au début de la résolution, le buffer (arête BLEUE-ROUGE) est forcément inversée à la fin. S'il y en avait plus d'une au début, cela dépend des cas.
- Le but est d'amener les arêtes inversées sur la face jaune et d'utiliser des algorithmes les inversant ensemble.
- Si une arête inversée est déjà sur la face jaune, on n'y touche pas.
- Si une arête inversée est sur le reste du cube, on vérifie quel emplacement est libre sur la face jaune, et on réalise quelques mouvements pour l'emmener à cette emplacement.
- Selon le nombre d'arêtes inversées et où elles sont placées, on utilise différents algorithmes (algorithme inversant deux arêtes face à face, algorithme inversant deux arêtes côte à côte ...)
- Quand toutes les arêtes sont inversés :

#### Le rubik's cube est résolu ! ENFIN !

### Mouvements pré-résolution

La méthode précédente donnait des résultats bien plus rapides (80-100 mouvements par résolution) mais on voulait être plus rapide. Notre algorithme n'est pas parfait est dû à la façon avec laquelle il est codé (toujours regarder les coins dans le même ordre ...), un léger changement au début de la résolution peut avoir une différence énorme plus tard. On a donc pensé à tester une combinaison de 2 mouvements avant de résoudre le cube pour voir l'impact que ça aurait sur le reste de la résolution. On teste ainsi toutes les combinaisons de 2 mouvements possibles avant de résoudre le cube et on garde la résolution la plus courte (en prenant en compte les mouvements pré-résolution bien sûr). On résout donc 262 cubes, comme résoudre un cube est assez rapide, ce n'est pas un problème.
On applique donc chacun de ses couples de mouvements avant de résoudre le cube et on garde la résolution la plus courte :

```
R concatened with L, L', L2, F, F', F2, D, D', D2, U, U', U2, B, B', B2
R' concatened with L, L', L2, F, F', F2, D, D', D2, U, U', U2, B, B', B2
R2 concatened with L, L', L2, F, F', F2, D, D', D2, U, U', U2, B, B', B2
L concatened with F, F', F2, D, D', D2, U, U', U2, B, B', B2
L concatened with F, F', F2, D, D', D2, U, U', U2, B, B', B2
L2 concatened with F, F', F2, D, D', D2, U, U', U2, B, B', B2
F concatened with R, R', R2, L, L', L2, D, D', D2, U, U', U2, B, B', B2
F' concataned with R, R', R2, L, L', L2, D, D', D2, U, U', U2, B, B', B2
F2 concatened with R, R', R2, L, L', L2, D, D', D2, U, U', U2, B, B', B2
B concatened with R, R', R2, L, L', L2, D, D', D2, U, U', U2
B' concatened with R, R', R2, L, L', L2, D, D', D2, U, U', U2
B2 concatened with R, R', R2, L, L', L2, D, D', D2, U, U', U2
U concatened with R, R', R2, L, L', L2, F, F', F2, D, D', D2, B, B', B2
U' concatened with R, R', R2, L, L', L2, F, F', F2, D, D', D2, B, B', B2
U2 concatened with R, R', R2, L, L', L2, F, F', F2, D, D', D2, B, B', B2
D concatened with R, R', R2, L, L', L2, F, F', F2, B, B', B2
D' concatened with R, R', R2, L, L', L2, F, F', F2, B, B', B2
D2 concatened with R, R', R2, L, L', L2, F, F', F2, B, B', B2
```

Chaque solution de mouvement est aussi optimisée. Comme le principe est d'ajouter plein de petites résolutions de cas ensemble, il se peut que des mouvements s'annule (un R suivi d'un R' etc), on supprime alors tous ces mouvements inutiles de la solution.

Pour ce qui est de compter les mouvements afin de savoir quelle résolution est la plus courte, on compte tous les mouvements "2" comment deux mouvements. Notre robot peut faire tourner des faces opposées (faces R et L, faces U et D ou faces B et F) en même temps, ceci est très intéressant car les mouvements M, S et E (qui deviennent respectivement L'R, F'B et D'U) sont assez utilisés dans la méthode Beyer-Hardwick. On peut donc faire deux mouvements en même temps, ainsi RL comptera comme un seul mouvement, R2L ne comptera que comme deux mouvements etc.

Utiliser ces mouvements pré-résolution est très intéressants et descend la moyenne à 65 mouvements par résolution envrion (comptage normal des mouvements, R2 = 1 mouvement etc).

Par exemple, nous avons laissé notre programme tourné pendant des heures afin de trouver le mélange résolu le plus rapidement possible, le voici :
```
Mélange (face bleue devant, jaune au-dessus): B R' D' R U2 L2 B2 D B2 L2 D2 F R F2 D' B2 L2 B D F2 L2 B2 R' B' D2
Résolution (même orientation du cube, sans les mouvements pré-résolution): R2UF'U'FDL2U'L2U2F2U'F2UFLF2B2R'F'RF2B2L'ULDU'F'UFD'UL'U2BRDU'B'U2BD'UR'U2B'L'F2B2RBR'F2B2LB'DRL'B'R'LD'RL'BRLFB'D2F'B
Résolution (même orientation du cube, avec les mouvements pré-résolution): L'B' R2U'L'FUFUF'D'URL'B2R'LUR'LF'RF'BU'FUFB'L'R2FB'D2F'B (la résolution est assez folle d'ailleurs !)
```

Vous pouvez voir que les deux premiers mouvements "L'B'" sont ***TRES*** intéressants et divise la taille de la résolution par deux !

#### C'est tout pour notre algorithme !