# Perceptron Deterministe
Les sources sont diponibles ici : [0_binary_deterministic](https://github.com/ymir-0/NeuralNetworkTuto/tree/master/neuralnetworktuto/1_perceptron/0_binary_deterministic)
* 0_binary_deterministic.py : le script qui instancie le réseau, calcul les statistiques et exécute les tests
* input : le dossier qui contient les données d'entrainement et de test
## Présentation et principe
### Architecture
![architecture perceptron](https://image.ibb.co/dwmQMb/architecture_perceptron.png)

Il s'agit d'un type réseau de neurone assez simple.
Ce réseau contient uniquement 2 couches : entée et sortie (pas de couche intermédiaire).
Tous les éléments d'entée sont reliés à tous les éléments de sortie.
Ici, il servira à reconnaitre les chiffre de 0 à 9.
* Entrée : 

![fonctionnement entrée](https://image.ibb.co/kXsAnG/fonctionnement_entr_e.png)

Il s'agit ici de l'équivalent d'une rétine sur laquelle on va imprimer l'image du chiffre à reconnaitre.
Elle est constituée d'une liste de cellules, chacune correspondra à un pixel de l'image.
On appelle donc 'Rn' une cellule de la **R**étine correspondant au **n**-ième pixel de l'image.
Les images utilisées ici sont en noir & blanc et ont une taille de 6 pixels en ligne et 5 en colonne (donc 30 pixels).
La rétine contient donc aussi 30 cellules (de R0 à R29).
Du coup, pour remplir la rétine : 
* * On part de l'image noir & blanc.
* * Ensuite, on transforme l'image en binaire 0=blanc et 1=noir.
* * Pour finir, on parcours l'image de gauche à droite et de haut en bas.
Chaque pixel remplira une case de la rétine.
* Liaisons : 

![fonctionnement liaisons](https://image.ibb.co/nxW37G/fonctionnement_liaisons.png)

Elles connectent chaque cellule de la rétine (entrée) à chaque chiffre (sortie).
Ce sont donc les équivalents des synapses dans un système nerveux biologique.
Tous comme certaines synapses sont plus importantes que d'autres, on associe à chaque liaisons une poids.
Plus ce poids est fort, plus la valeurs transmise au neurone 'chiffre' sera élevée et donc plus on sera proche du seuil qui active le neurone (donc le faire passer de 0 à 1).
* Sortie : 

![fonctionnement sortie](https://image.ibb.co/cpiGSG/fonctionnement_sortie.png)

Il s'agit d'une liste de neurone, chacun correspondant à un chiffre de 0 à 9.
On appelle donc 'Cn' le neurone correspondant au **C**hiffre **n** (donc on va de C0 0 C9).
Ces neurones sont strictement binaires, c'est à dire qu'il valent 0 avant un certain seuil puis 1 dès que le seuil est atteint. Ce seuil est ajusté petit à petit au court de l'entrainement. Pour chaque chiffre, son seuil associé lui est propre et est différent de celui des autres chiffres. Ainsi, on peut noté 'Sn' le **S**euil du chiffre n. Par exemple, si une une image correspondant au chiffre 2 en entrée, alors en sortie on veut C2=1 (et tout les autres Cn à 0).
### Exemple de calcul
Pour reconnaitre un chiffre, le perceptron effectue les étapes suivantes :

![exemple calcul](https://image.ibb.co/fdFxjw/calcul.png)

1. On présente l'entrée à la rétine (voir le chapitre sur l'entrée)
1. 1. On prend l'image noir & blanc que l'on transforme en binaires (noir=1 et blanc=0)
1. 2. On lit l'image de gauche à droite et de haut en bas. Chaque pixel sera placé dans une cellule de la rétine. La n-ième cellule retine est notée Rn et vaut donc 0 ou 1
2. Liaison des entrées : pour chaque chiffre
2. 1. On recupère les liaisons (et donc les poids P) vers chaque cellules 'n' de la rétine R que l'on somme. On enregistre le résultat dans EN
3. On calcul la sortie : le neurone ne sera actif que si EN est au moins égale au seuil SN.
