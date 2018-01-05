# Perceptron Deterministe
Les sources sont diponibles ici : [0_binary_deterministic](https://github.com/ymir-0/NeuralNetworkTuto/tree/master/neuralnetworktuto/1_perceptron/0_binary_deterministic)
* 0_binary_deterministic.py : le script qui instancie le réseau, calcul les statistiques et exécute les tests
* input : la dossier qui contient les données d'entrainement et de test
## Présentation et principe
Il s'agit d'un type réseau de neurone assez simple.
Ici, il servira à reconnaitre les chiffre de 0 à 9.
![architecture perceptron](https://image.ibb.co/moPJ7G/architecture_perceptron.png)
* entrée : il s'agit de l'équivalent d'une rétine.
Elle est constituée 'une liste de cellules, chacune correspondra à un pixel de l'image.
On appelle donc 'Rn' une cellule de la **R**étine correspondant au **n**-ième pixel de l'image.
* sortie : 