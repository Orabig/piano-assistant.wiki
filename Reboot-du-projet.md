J'ai décidé de reprendre le projet.

A l'heure actuelle, l'ensemble raspberry + carte interface Midi est dans un boitier imprimé en 3D.
carte SD (S5) de 32Gb
Le raspberry boote directement sur le projet piano assistant. Correctement branché, il capture les notes tapées au clavier, affiche les évènements midi en direct, les affiche à l'écran (en mode texte), affiche les notes enfoncées dans une autre fenetre, et tente de deviner les accords joués. Il y a aussi un système rudimentaire de gestion d'enregistrement de tablature. (photo)

```
└┘ MIDI EVENTS (midi) ────┐┌─ ./scores/coeur_grenadine.song ──────────────────────────────────────────────────────────────────────────────┐
│9 1 62 0                 ││                                                                                                              │
│9 1 38 0                 ││┌──────────────────┬──────────────────┬──────────────────┬──────────────────┐                                 │
│9 1 58 35                │││ G                │ Bm7              │ C7M              │ Am7            D │                                 │
│9 1 55 29                ││├──────────────────┼──────────────────┼──────────────────┼──────────────────┤                                 │
│9 1 58 0                 │││ G                │ Bm7              │ C7M              │ Am7            D │                                 │
│11 1 64 72               ││├──────────────────┼──────────────────┼──────────────────┼──────────────────┤                                 │
│11 1 64 40               │││ G                │ F#7              │ Am7              │ Esus4         E7 │                                 │
│11 1 64 0                ││├──────────────────┼──────────────────┼──────────────────┼──────────────────┤                                 │
│9 1 31 35                │││ C                │ G/B              │ Am7              │ D                │                                 │
│9 1 43 19                ││└──────────────────┴──────────────────┴──────────────────┴──────────────────┘                                 │
│9 1 59 28                ││                                                                                                              │
│9 1 62 23                ││┌──────────────────────────────────────────────────────────────────────────────┐                              │
│9 1 55 0                 │││ D                                                                            │                              │
│9 1 59 0                 ││└──────────────────────────────────────────────────────────────────────────────┘                              │
│9 1 62 0                 ││                                                                                                              │
│9 1 31 0                 ││┌──────────────────┬──────────────────┬──────────────────┬──────────────────┐                                 │
│9 1 43 0                 │││ G                │ Bm7              │ C            C7M │ Am             D │                                 │
└─────────────────────────┘│├──────────────────┼──────────────────┼──────────────────┼──────────────────┤                                 │
┌─ CHORDS (chords) ───────┐││ G                │ Bm7              │ C            C7M │ Am             D │                                 │
│A7                       ││├──────────────────┼──────────────────┼──────────────────┼──────────────────┤                                 │
│A7                       │││ Am               │ B7               │ Em             D │ G                │                                 │
│A7                       ││├──────────────────┼──────────────────┼──────────────────┼──────────────────┤                                 │
│F#                       │││ C7M              │ -                │ Bm7              │ -                │                                 │
│B7                       ││├──────────────────┼──────────────────┼──────────────────┼──────────────────┤                                 │
│B7                       │││ Am7              │ -                │ D7               │ -                │                                 │
│B                        ││└──────────────────┴──────────────────┴──────────────────┴──────────────────┘                                 │
│B7                       ││                                                                                                              │
│B7                       ││                                                                                                              │
│B7                       ││                                                                                                              │
│Bm7                      ││                                                                                                              │
│Bm7                      ││                                                                                                              │
│D                        ││                                                                                                              │
│D                        ││                                                                                                              │
│G                        ││                                                                                                              │
│G                        ││                                                                                                              │
└─────────────────────────┘└──────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
┌─ CONTROL (ihm) ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│     Song_3      Song_0      Song_2      Song_4      Song_000      Song_1     >coeur_grenadine<                                          │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
```


Note : après scan du réseau, le raspberry ne semble pas accessible en wifi, malgré le dongle connecté. Je le reboote, et j'ai le temps de lire le nom du host (crocoberry2), mais pas son IP. Je le rebranche en ethernet pour le retrouver avec un nouveau scan. Il apparait maintenant sous 2 IPs

192.168.0.29
192.168.0.16
Je peux me connecter sur les deux IP avec le login "pi" et un mot de passe perso simplifié

A chaque fois, le programme se lance automatiquement (il est présent à la fin de /home/pi/.profile)

# Première étape : installer un GUI

Sur ce premier prototype, je me rends compte que je vais être très vite limité en mode texte.

Je décide donc d'installer une interface graphique minimale sur le rapsberry.
- L'objectif est d'être capable d'avoir un mode d'affichage assez performant pour afficher des fenetres, des images, des graphiques...
- Par contre, je ne veux pas que l'utilisateur interagisse avec le raspberry avec un clavier ou une souris.

Je décide donc d'installer un environnement graphique minimum pour être capable d'afficher un navigateur en mode "kioske", qui permettra de fournir le GUI d'une application tournant en tache de fond.

J'ai suivi les instructions sur cette page : https://die-antwort.eu/techblog/2017-12-setup-raspberry-pi-for-kiosk-mode/

(toute la procédure d'installation a été réalisée en ssh à distance)

2 anomalies pendant l'installation
* l'étape "apt-get install... openbox" a installé toute la suite libre office. Sans doute parce que raspbian avait déjà ces packages installés
* les modifications du démarrage de openbox ne sont pas prises en compte. Je pense que ce n'est pas openbox qui est lancé, mais le bureau standard

# Reflexion pour la suite

Plusieurs hypothèses :
* Réaliser l'application en client lourd (graphique) avec python par exemple
* Fait une webapp dans un chromium lancé au démarrage, qui communique (websockets) avec un backoffice qui s'occupe notamment de la communication hardware avec le clavier
* Réaliser une application avec Electron (electronjs.org). 