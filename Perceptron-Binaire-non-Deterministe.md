Les sources sont disponibles ici : [1_binary_no_deterministic](https://github.com/ymir-0/NeuralNetworkTuto/tree/master/neuralnetworktuto/1_perceptron/1_binary_no_deterministic)
* 1_binary_no_deterministic.py : le script qui instancie le réseau, calcul les statistiques et exécute les tests
* input : le dossier qui contient les données d'entrainement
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
# Analyses des résultats
Les graphes précédents sur l'évolution de l'apprentissage et la répartition des poids restent valides.
La nouvelle part d'aléatoire sur l'activation des neurone a tendance à rendre l'apprentissage parfois un peu plus long et à disperser un peu plus les poids.
Mais ces changements ne sont pas significatifs.
## Évolution de l'incertitude
Chaque neurone a maintenant, en plus de son seuil d'activation, une facteur d'incertitude qui lui permet de s'adapter au cas non appris.
Dans le code implémenté, ce facteur est calculé de façon à ce que le taux d'erreur sur les données d'entrainement soit au alentours de 0.1%. Il y aurait plein d'autres façon de calculer ce facteur, mais cette méthode et simple et donne quelques résultats intéressants.

On peut donc, pour chacun des 10 neurones, afficher son seuil et son incertitude.

![poids et incertitude des neurones](https://image.ibb.co/fkVE46/thresholds_Uncertainties_Repartition.png)

Il ne semble pas y avoir de corrélation entre ces 2 données.

Pour en être sur on peut on peut tracer l'évolution de l'incertitude (ordonnée) en fonction du seuil (abscisse) : 

![incertitude en fonction du poids](https://image.ibb.co/gwiCrm/threshold_Uncertainty_Correlation.png)

Mais m^me dans ce cas, aucune corrélation de se dégage en les 2 paramètres.

Il semble donc que les poids et l'incertitude d'un neurone soient bien des facteurs indépendants.
## Évolution des erreurs
On peut essayer de voir comment le réseau s'adapte aux variations de données.
Pour cela, on applique la méthode suivante : 
1. Pour tous les neurone correspondant à 1 chiffre (donc de 0 à 9)
1. 1. Pour un nombre de pixels NP allant de 0 à la taille de l'image (ici, 6lignes*5colonnes=30pixels)
1. 1. 1. Exécuter autant de test que voulu (ici 1000 test)
1. 1. 1. 1. Intervertir un nombre NP de pixels au hasard.

![exemple d'intervertion de pixels](https://image.ibb.co/cxcQcR/Exemple_Intervertion_Pixels.jpg)

1. 1. 1. 2. essayer d'activer le neurone courant.
S'il ne s'active pas, on compte 1 erreur.

Une fois tout ces tests faits, on peut, pour chaque pixels, tracer le nombre d'erreur moyen en fonction du nombre de pixels intervertis.
On remarque alors 4 tendances, en probabilité d'apparition : 
1. Évolution "amortie"

![évolution amortie](https://image.ibb.co/euV3xR/error_Evolution_Armortized_Digit_5.png)

Le nombre d'erreur augmente vite au début (peu de pixels intervertis) et se tasse très vite au taux d'erreur maximal.
Cela n'est pas la meilleure évolution souhaitée : la fiabilité du neurone baisse vite, m^me si peu de pixels changent.

2. Évolution "logistique"

![évolution logistique](https://image.ibb.co/nw3Z46/error_Evolution_Logistic_Digit_4.png)

Au départ, pour un faible nombre de pixels intervertis, l'erreur augmente peu. Par contre, à partir d'un certains seuil, on retrouve l'évolution amortie.
Ce type de courbe est le meilleur car le plus proche du comportement naturel souhaité.

3. Évolution (quasi-)"linéaire"

![évolution quasi-linéaire](https://image.ibb.co/jDAQBm/error_Evolution_Linear_Digit_9.png)

Ici, l'erreur évolue proportionnellement au nombre de pixels intervertis.
Ce type de courbe est aussi un bon exemple de comportement naturellement attendu.

4. Stagnation

![évolution erreur globale](https://image.ibb.co/btF3xR/error_Evolution_Stagnation_Digit_8.png)

Ici, l'erreur se stabilise vers 50% des qu'un faible nombre de neurones est modifié.
C'est le pire cas possible car alors n'importe quelle image pourrait être vue comme valide, peu importe ce qu'elle contient.

On peut aussi regrouper l'évolution des erreurs de tous les chiffres sur un même graphe.

![évolution erreur globale](https://image.ibb.co/cbO1j6/error_Evolution_Digit_All_0_1.png)

On remarque que chaque neurone a son propre comportement qui ne dépend pas de celui des autres.

On peut partir d'un seuil d'erreur initial plus élevé (ici ~40%)

![évolution erreur importante](https://image.ibb.co/mWHSP6/error_Evolution_Digit_All_37.png)

On remarque alors que l'erreur augmente plus faiblement avec les pixels intervertis.
Mais cela n'a pas d’intérêt puisque le taux de reconnaissance reste faible.