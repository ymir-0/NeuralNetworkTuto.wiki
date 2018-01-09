# Evolution par rapport au 'Perceptron Binaire Déterministe'
Le perceptron précédent avait une fonction d'activation brutale : on passait d'un coup de 0 à 1 une fois le seuil atteint.

![activation binaire](https://upload.wikimedia.org/wikipedia/commons/d/d9/Dirac_distribution_CDF.svg)

Cela assurait d’être cohérent avec les images apprises à l'entrainement mais ne laisser pas beaucoup de marge pour interpréter interpréter une image légèrement différente.

Une des alternatives est de remplacer le saut brutal par un changement continu.
La fonction la plus utilisée est la sigmoïde ([Sigmoïde (mathématiques)](https://fr.wikipedia.org/wiki/Sigmo%C3%AFde_(math%C3%A9matiques)) et [Sigmoid function](https://en.wikipedia.org/wiki/Sigmoid_function)), mais il en existe d'autres ([Fonction d'activation](https://fr.wikipedia.org/wiki/Fonction_d%27activation) et [Activation function](https://en.wikipedia.org/wiki/Activation_function)).

![probabilité sigmoïde](https://image.ibb.co/m3GHNR/simo_de_proba.png)

Le principe est le suivant : 
* Sur l'abscisse, on garde la somme des poids 'En'.
* Par contre l'ordonnée donne une probabilité 'p' d'activer le neurone.
Le réseau va choisir un nombre aléatoire 'a' et activer le neurone si a ≤ p.

![zones probabilité](https://image.ibb.co/kXd8U6/simo_de_zones.png)

On remarque alors logiquement 3 cas possibles, dépendant des valeurs de 'En' :
1. 'En' est faible donc on se retrouve sur la partie gauche du graphe. Il y a eu peu de neurones déterminants activés, donc la probabilité d'activation est faible.
2. 'En' est élevé donc on se retrouve sur la partie droite du graphe. Il y a eu beaucoup de neurones déterminants activés, donc la probabilité d'activation est forte.
3. 'En' est moyen donc on se retrouve sur la partie centrale du graphe. Il y a eu quelques neurones déterminants activés, donc la probabilité d'activation dépendra fortement de cette quantité neurones actifs.

L’inflexion de la courbe peut-être ajustée : 

![sigmoïde évolution](https://image.ibb.co/eijPmm/sigmo_de_evolution.gif)

* Plus elle est forte, plus on se rapproche du modèle binaire précédent (avec donc les mêmes avantages et inconvénients).
* A l'inverse, plus elle faible, plus on aura de souplesse pour reconnaitre une image non passée à l'entrainement. Mais à l'inverse, on aura une chance de passer à côté d'une image apprise. Si on pousse le cas à l’extrême, c'est à dire pas d’inflexion, on obtient une droite qui reste à l'horizontal à une hauteur de 1/2. Cela veut dire que qu'elle que soit l'image fournie (apprise ou non), elle aura 1/2 chance d'activer le neurone. Ce comportement est bien sur incohérent et à éviter.

La difficulté consiste donc à trouver une inflexion moyenne qui permet à la fois de rester cohérent sur les images d'entrainement mais aussi de garder une souplesse sur les cas non conformes.
# Evolution par rapport au 'Perceptron Binaire Déterministe'
