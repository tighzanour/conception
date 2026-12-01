# Technique
## Équipements
Liste des équipements
- 1	Ordinateur fixe Windows avec carte graphique possédant 4 sorties vidéo indépendantes
- 4	Moniteurs HDMI / DisplayPort
- 4	Câbles HDMI ou DisplayPort
- 4	Manettes filaires USB (GameSir Tegenaria Lite)
- 1	Hub USB 3.0 alimenté
- 4	Casques-micros filaires
- 1	Amplificateur / distributeur audio avec 4 sorties casque
- 1	Ensemble de câbles audio et adaptateurs compatibles
- 1	Multiprise électrique
- 1	Table pour le support de l’ordinateur
- 4	Court Rideau style marionette 
- 4	Éclairage DMX
- Équipements non nécessaires
•	Vidéoprojecteurs
•	Caméras de détection
•	Capteurs de mouvement
•	Routeur et switch réseau
•	Serveur externe
•	Éclairage DMX / ArtNet
## Logiciels
Logiciels et environnements numériques
L'installation repose principalement sur Unity, qui constitue l'environnement central de développement et d'exécution du jeu. Il permet de gérer l'environnement 3D partagé, les personnages, l'attribution des rôles, les interactions, les interfaces utilisateur et les événements de la partie. Le système Input System de Unity assure la reconnaissance et la gestion des quatre manettes, tandis que la fonctionnalité Multi-Display permet de répartir les différentes vues du jeu sur les quatre moniteurs. La gestion des interfaces est effectuée avec les Canvas de Unity, et les effets sonores ainsi que les communications radio sont organisés à l'aide de ses outils audio et d'une interface audio compatible. Le système fonctionne localement sur un ordinateur Windows : aucun serveur externe ni réseau multijoueur n'est nécessaire. Les logiciels de projection, de gestion DMX, de traitement de capteurs et les protocoles de communication tels que OSC, UDP et SLIP ne sont pas requis dans cette configuration.
Liste des logiciels

Catégorie	Logiciel / système	Utilisation 
- Système d'exploitation	Windows	Gestion de l'ordinateur et des quatre affichages
- Environnement de développement	Unity	Développement et exécution du jeu
- Programmation	C#	Gestion des rôles, personnages, interactions et règles
- Gestion des manettes	Unity Input System	Reconnaissance et association des quatre manettes
- Affichage vidéo	Unity Multi-Display	Répartition des caméras sur les quatre moniteurs
- Interfaces utilisateur	Unity Canvas / UI	Création des interfaces propres à chaque rôle
- Gestion audio	Unity Audio Mixer	Organisation des effets sonores et de l'ambiance
- Gestion audio matérielle	Logiciel et pilotes de l'interface audio	Configuration des sorties du casque


## Synoptique
![synoptique]([technique/Synoptique.png](https://github.com/tighzanour/conception/blob/main/technique/Synoptique.png))

## Plans

<!--
Plans d'implantation 2D et 3D
-->

## Budget
Équipement	Quantité	Coût estimé
- Casques-micros filaires	4	220–380 $
- Amplificateur / distributeur de casques	1	72 $
- Hub USB 3.0 alimenté	1	40–60 $
- Petit rideau noir	1	17 $
- Tringle à rideau	1	14 $

BUDGET TOTAL ESTIMÉ : 417–624 $ CAD + les taxes 
- Budget cible à prévoir : 520 $ CAD
