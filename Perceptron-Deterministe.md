# Perceptron Deterministe
Les sources sont diponibles ici : [0_binary_deterministic](https://github.com/ymir-0/NeuralNetworkTuto/tree/master/neuralnetworktuto/1_perceptron/0_binary_deterministic)
* 0_binary_deterministic.py : le script qui instancie le réseau, calcul les statistiques et exécute les tests
* input : le dossier qui contient les données d'entrainement et de test
## Présentation et principe
Il s'agit d'un type réseau de neurone assez simple.
Ici, il servira à reconnaitre les chiffre de 0 à 9.
![architecture perceptron](https://image.ibb.co/moPJ7G/architecture_perceptron.png)
* Entrée : il s'agit de l'équivalent d'une rétine.
Elle est constituée 'une liste de cellules, chacune correspondra à un pixel de l'image.
On appelle donc 'Rn' une cellule de la **R**étine correspondant au **n**-ième pixel de l'image.

Les images utilisées ici sont en noir & blanc et ont une taille de 6 pixels en ligne et 5 en colonne (donc 30 pixels).
La rétine contient donc aussi 30 cellules (de R0 à R29).
Du coup, pour remplir la rétine : 
** On part de l'image noir & blanc.
** Ensuite, on transforme l'image en binaire 0=blanc et 1=noir.
** Pour finir, on parcours l'image de gauche à droite et de haut en bas.
Chaque pixel remplira une case de la rétine.
* Sortie : 