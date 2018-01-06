# Perceptron Binaire Déterministe
Les sources sont disponibles ici : [0_binary_deterministic](https://github.com/ymir-0/NeuralNetworkTuto/tree/master/neuralnetworktuto/1_perceptron/0_binary_deterministic)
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
### Entrainement
Pour que le réseau de neurones puisse apprendre à associer chaque image à un chiffre, il faut l'entrainer.
L'algorithme utilisé est celui de [Widrow-Hoff](https://www.cs.princeton.edu/courses/archive/spring13/cos511/scribe_notes/0411.pdf). On peut le résumer comme ceci : 
1. Initialiser le réseau en prenant des valeurs aléatoires pour les poids et les seuils.
2. Mélanger aléatoirement l'ensemble des chiffres. Par exemple : 5;3;2;9;4;8;0;7;6;1
3. Récupérer les réponses du réseau. Par exemple : 7;8;6;4;9;2;5;1;0;3
4. Si le réseau se trompe au moins une fois : 
4. 1. Pour chaque erreur, on réajuste les poids et les seuils
4. 2. On revient à l'étape 2
5. On s’arrête car le réseau est entrainé
Une fois l'entrainement fini, on peut afficher l'évolution de l'apprentissage
(à chaque séquence aléatoire de chiffres, on compte les erreurs).

![évolution apprentissage](https://image.ibb.co/nzgHmb/training_Evolution.png)

On remarque que : 
* Au départ, le réseau ne connait aucun chiffre (10 erreur au tour 0)
* Le système à globalement tendance à apprendre de manière continue.
Il faut ici 7 tours pour apprendre les chiffre.
On reste en général en dessous de 20 tours : 
l'initialisation étant aléatoire, on peut parfois avec plus de chance que d'autres.
* Toutefois, il se peut que parfois le réseau régresse un peu dans l'apprentissage. Par exemple, ici, entre les tours 4 et 5 on passe de 2 erreurs à 3.

On peut aussi essayer de voir une tendance sur le répartition des poids.

![répartition des poids pour le chiffre 5](https://image.ibb.co/hkpRwb/digit_5.png)

On prend ici le chiffre 5 et pour chaque pixel (1 en vert et 0 en bleu) et le place à une hauteur qui correspond à son poids.
On remarque que les poids des pixels '1' sont en général positifs et pour négatifs '0'.

![répartition des poids pour le chiffre 6](https://image.ibb.co/kxxDbb/digit_6.png)

Pour le chiffre 6, on vois aussi la même tendance.

![répartition des poids pour tous les chiffres](https://image.ibb.co/csO89w/digit_ALL.png)

La tendance n'est parfois pas aussi net pour certains chiffres, mais si on regroupe tous les poids pour tous les chiffres sur un même graphe, la tendance devient évidente.
On remarque une certaine symétrie dans la répartition : 
* Pour les bits '1', la majorité des poids se trouve entre 0 et 0.2 avec quelques piques au dessus.
* Pour les bits '0', la majorité des poids se trouve entre 0 et -0.2 avec quelques piques au dessous.

Cela peut se comprendre facilement : 
* Les pixels '1' représentent la présence d'une 'tache' que le 'cerveau' interprétera.
Donc cette présence nous rapprochera d'un chiffre (alors qu'une absence nous en éloignerai). 
* Les pixels '0' représentent l’absence d'une 'tache' que le 'cerveau' n'interprétera pas.
Donc cette absence ne nous induira pas en erreur (alors qu'une présence le ferai). 
## Limites
Ce réseau présente des avantages : 
* Simple à mettre en œuvre : il n'y a que 2 couches.
* Apprentissage relativement rapide.
* Les chiffres mémorisé seront toujours reconnus.

Mais il y a aussi des limites.
En effet une image légèrement différente ne sera probablement pas reconnue.

![images non apprises](https://image.ibb.co/eCZqpw/images_non_apprises.jpg)

Ici, on vois dans l'ordre : 
* Une image qui pour nous pourrais être un 3 ou un 9 n'est reconnue par le réseau que comme un 3
* Ce pour nous est un 2 n'est pas reconnu
* Par contre le 7 est reconnu