# Navigation

* Utiliser le joystick gauche pour se déplacer.

# Interactions

## Spatialisation sonore

* Utiliser la spatialisation du son pour repérer un objet dans l'espace. Si la spatialisation n'est pas assez forte, on utilise le volume du son pour guider le joueur dans la bonne direction
* Quand un objet est visible, il transmet un son au joueur.
* Jouer le son du matériau touché par le raycast.

## Haptique

* le raycast de la manette droite devient un lidar qui scanne devant nous pour avoir la topologie de la piece / des objets ( 6eme sens du joueur) ( si possible, changer la couleur des objets interessant)
* le raycast de la manette gauche nous donne la profondeur avec la puissance de la vibration ( simule une canne )
* À une certaine distance d'un objet / mur, les mains commencent à vibrer ( la puissance est en lien avec la proximité)

## visuel 

* quand la main traverse un objet, elle devient rouge 

## Grab des objets

* pour interagir avec un objet ( clé, porte, autre) il faut le grab 

# UI

* Idée de menu principal : lorsque le joueur ouvre le jeu, il est immédiatement plongé dans le noir et lorsqu'il passe le raycast sur une des options du menu, une annonce sonore indique quelle est cette option. (idée ++ : le joueur possede le raycast sur son casque l'obligeant a se tourner pour selectionner une option)
* Afficher des sous-titres pour les voix et les sons.
* Afficher un chronomètre pour mesurer le temps mis par le joueur à s'échapper.

 # Idées de puzzle / énigmes 👍  : 

* Première salle : il y a une porte et une clef, c'est un tuto.
* Faire un terminal, et chaque bouton fait un bruit différent, répéter une suite de chiffre (potentiellement mettre les son pour chaque bouton).
* Faire un labyrinthe
* Screamer (+ le narrateur nargue le joueur)
* Papiers qui racontent l'histoire du héros
* Dans le labyrinthe, le narrateur dit au joueur "Tiens une minimap !", sauf qu'il a oublié qu'on était aveugle, "Vas à gauche" pour tomber dans un cul-de-sac.

# Narration / Scénario

* Le narrateur est un acolyte du super-héros. Il lui décrit ce qui se trouve dans une salle lorsque le joueur entre dans celle-ci.
# Ancienne version :
# Navigation

* Utiliser le joystick gauche pour se déplacer.

# Interactions

## Spatialisation sonore

* Utiliser la spatialisation du son pour repérer un objet dans l'espace. Si la spatialisation n'est pas assez forte, on utilise la fréquence d'émission du son pour repérer l'objet dans l'espace : s'il est en face de nous, le son est plus grave.
* Quand un objet est visible, il transmet un son au joueur.
* Jouer le son du matériau touché par le raycast.

## Haptique

* Utiliser un raycast pour la puissance de la vibration en fonction de la distance de l'objet.
* À une certaine distance de la clé, les mains commencent à vibrer

# UI

* Idée de menu principal : lorsque le joueur ouvre le jeu, il est immédiatement plongé dans le noir et lorsqu'il passe le raycast sur une des options du menu, une annonce sonore indique quelle est cette option. (idée ++ : le joueur possede le raycast sur son casque l'obligeant a se tourner pour selectionner une option)
* Afficher des sous-titres pour les voix et les sons.
* Afficher un chronomètre pour mesurer le temps mis par le joueur à s'échapper.

 # Idées de puzzle / énigmes 👍  : 

* Première salle : il y a une porte et une clef, c'est un tuto.
* Faire un terminal, et chaque bouton fait un bruit différent, répéter une suite de chiffre (potentiellement mettre les son pour chaque bouton).
* Faire un labyrinthe
* Screamer (+ le narrateur nargue le joueur)
* Papiers qui racontent l'histoire du héros
* Dans le labyrinthe, le narrateur dit au joueur "Tiens une minimap !", sauf qu'il a oublié qu'on était aveugle, "Vas à gauche" pour tomber dans un cul-de-sac.

# Narration / Scénario

* Le narrateur est un acolyte du super-héros. Il lui décrit ce qui se trouve dans une salle lorsque le joueur entre dans celle-ci.