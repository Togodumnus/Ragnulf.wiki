Une fois notre structure choisi nous avons dû trouver un algorithme de résolution adapté, plusieurs choix avaient l'air intéressant : 

- Méthode de Petrus
- Méthode de Fridrich (CFOP)
- Méthode "mathématique" issue de la théorie des groupes
- ...

Après avoir éliminé la résolution mathématique (dans un premier temps) pour sa relative difficulté, nous avons décidé d'opter pour la méthode CFOP, qui nous paraissait intéressante au niveau du nombre de mouvements requis, et de son déroulement qui était plus compréhensible à nos yeux. 

# La méthode CFOP 

:orange_book: La méthode CFOP est une méthode de résolution inventée par plusieurs "cubers" vers 1981. Elle est aussi connu sous le nom de "Méthode de Fridrich"  après que Jessica Fridrish l'ai popularisé via sa publication sur son site internet en 1995. Elle est la méthode la plus utilisé en speedcubing depuis 2000 environ. :orange_book:

source : https://www.speedsolving.com/wiki/index.php/CFOP

CFOP signifie : Cross, F2L, OLL, PLL  (Prononcez C-F-O-P ou C-fop) 

Comme vous l'avez deviné, son nom vient des 4 étapes qui la composent. 

# Première étape : La croix " Cross " 

Le but est de créer une croix sur la face blanche, et de bien placer les cubes arêtes commune a la face blanche pour chaque face. Comme sur ces images 


![ss__2016-01-10_at_08.46.12_](https://gitlab.univ-nantes.fr/E132397K/Ragnulf/uploads/9db61784d3ac60444e4f5a301130ca59/ss__2016-01-10_at_08.46.12_.jpg)

# Deuxième étape : Les deux premières couronnes " F2L : First two Layers " 

Cette étape consiste à placer correctement les deux premières couronnes du cube 


![ss__2016-01-10_at_08.46.30_](https://gitlab.univ-nantes.fr/E132397K/Ragnulf/uploads/ce4939477fe74b36da318e2b6d247ec2/ss__2016-01-10_at_08.46.30_.jpg)

# Troisième étape : orientation de la dernière couronne " OLL : Orientation of the Last Layer " 

Cette étape consiste à faire complètement la face supérieure 

![ss__2016-01-10_at_08.46.44_](https://gitlab.univ-nantes.fr/E132397K/Ragnulf/uploads/15db8704dec007976cb8bf8715a48d8d/ss__2016-01-10_at_08.46.44_.jpg)

# Quatrième étape : permutation de la dernière couronne " PLL : permutation of the Last Layer "

Cette étape consiste finir le cube en mettant aux bon endroits les cubes arêtes et cubes coins, qui sont sur la bonne couronne mais pas aux bons emplacements.

![ss__2016-01-10_at_08.47.36_](https://gitlab.univ-nantes.fr/E132397K/Ragnulf/uploads/cf0200896f65b370a24ecced6d6436fd/ss__2016-01-10_at_08.47.36_.jpg)

# Heuristique 

Chaque fonction cherche une suite de mouvements à effectuer afin de résoudre son étape pour obtenir à la fin un cube fini. Ainsi à chaque étape on concatène les nouveaux mouvements aux anciens pour arriver à la liste de mouvements finaux. Cependant nous nous sommes dit que cette concaténation pouvait entraîner la création de mouvements inutiles ! En effet si les mouvements issus de la première fonction se termine par un mouvement U et que les mouvements issues de la deuxième fonction commencent par un mouvement U' par exemple, il se trouve que le mouvement résultant est le mouvement nul,  nous avons donc eu pour idée de créer un script qui chasserait les raccourcis à travers la chaîne de mouvements finale ! Vous pouvez voir les détails dans ce fichier [heuristique](https://gitlab.univ-nantes.fr/E132397K/Ragnulf/tree/master/heuristique#quelques-stats).


