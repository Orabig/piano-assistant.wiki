J'ai décidé de reprendre le projet.

A l'heure actuelle, l'ensemble raspberry + carte interface Midi est dans un boitier imprimé en 3D.
carte SD (S5) de 32Gb
Le raspberry boote directement sur le projet piano assistant. Correctement branché, il capture les notes tapées au clavier, affiche les évènements midi en direct, les affiche à l'écran (en mode texte), affiche les notes enfoncées dans une autre fenetre, et tente de deviner les accords joués. Il y a aussi un système rudimentaire de gestion d'enregistrement de tablature. (photo)

# Première étape : installer un GUI

Sur ce premier prototype, je me rends compte que je vais être très vite limité en mode texte.

Je décide donc d'installer une interface graphique minimale sur le rapsberry.
- L'objectif est d'être capable d'avoir un mode d'affichage assez performant pour afficher des fenetres, des images, des graphiques...
- Par contre, je ne veux pas que l'utilisateur interagisse avec le raspberry avec un clavier ou une souris.

Je décide donc d'installer un environnement graphique minimum pour être capable d'afficher un navigateur en mode "kioske", qui permettra de fournir le GUI d'une application tournant en tache de fond.

J'ai suivi les instructions sur cette page : https://die-antwort.eu/techblog/2017-12-setup-raspberry-pi-for-kiosk-mode/

(toute la procédure d'installation a été réalisée en ssh à distance)