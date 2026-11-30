# Scénario

Dans **L’Imitateur**, trois soldats et un imposteur se retrouvent dispersés dans une forêt labyrinthique. Les soldats cherchent une clairière d’extraction et doivent y appeler l’hélicoptère. L’Imitateur peut se faire passer pour l’un d’eux et utiliser le même canal de signaux pour gagner leur confiance.

Dans l’installation prévue, chaque personne joue devant son écran, avec une manette et un casque. Les joueurs gardent le silence dans la salle et communiquent par les signaux du jeu. Les captures de ce scénarimage proviennent du prototype Unity, qui simule les quatre postes sur un seul PC.

## Scène 1 — Accueil et lobby

![Lobby avec le compte à rebours et le bouton Prêt](./images/01-lobby.png)

**Ce que l’interacteur voit**

Le titre *L’Imitateur* apparaît sur des images de forêt. Dans le lobby, la personne voit les postes A à D, le bouton **Prêt** et le compte à rebours en haut de l’écran. Les postes absents sont grisés.

**Ce que l’interacteur entend**

La musique du menu, les sons de sélection et les bips du compte à rebours.

### Tableau des actions

| Verbe d’action | Condition ou contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Sélectionner **Jouer** | Depuis le menu | Le lobby affiche les quatre postes | Son d’appui | La personne peut se déclarer prête |
| Appuyer sur **Prêt** | Dans le lobby | Le bouton devient vert et le décompte de trois secondes commence | Son d’appui, puis bips | Le départ est lancé dès qu’un joueur est prêt |
| Appuyer de nouveau sur **Prêt** | Avant la fin du décompte | Le bouton reprend son apparence initiale | Son d’appui | Le départ est annulé et le décompte revient à trois secondes |

### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Le compte à rebours atteint zéro | Le lobby s’efface progressivement | Bip de départ, puis baisse graduelle de la musique | La scène de tirage s’ouvre |

## Scène 2 — Tirage et révélation des rôles

![Révélation du rôle affiché en rouge](./images/02-tirage.png)

**Ce que l’interacteur voit**

Les noms des rôles défilent au centre de l’écran. Le mouvement ralentit, la mention « Vous êtes » apparaît, puis le rôle attribué s’affiche en rouge avec un rebond. Le nom rétrécit en remontant vers le haut de l’écran.

**Ce que l’interacteur entend**

Des bips accompagnent le défilement. Le même son de révélation joue pour les quatre rôles.

### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Le lobby disparaît | Le défilement commence | Bips rythmés | Unity attribue au hasard les quatre rôles aux quatre postes, chacun une seule fois |
| Le défilement s’arrête | Le rôle attribué apparaît après une courte pause | Son commun de révélation | La personne découvre son rôle sur son écran |
| L’animation se termine | La forêt remplace l’écran de tirage | Le son du tirage s’arrête | Chaque poste entre en jeu avec le rôle attribué |

Dans la démo sur un seul PC, cette animation est visible pour le poste A. Les quatre postes reçoivent une attribution et peuvent être consultés une fois en forêt.

## Scène 3 — Exploration et communication

![Vue du Radio-opérateur en forêt après l’envoi d’un signal](./images/03-exploration.png)

**Ce que l’interacteur voit**

La personne commence à un point de départ dans une forêt sombre. Un chrono est centré en haut et une barre d’endurance se trouve en bas. Les commandes propres au rôle apparaissent à droite. Les avatars ont la même apparence, ce qui laisse planer le doute sur l’identité de l’Imitateur.

**Ce que l’interacteur entend**

Les sons de course, les bips des signaux partagés et les retours sonores des actions.

### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| La forêt se charge | Les joueurs apparaissent à des points de départ distincts | — | Le jeu choisit la clairière active et les passages hors sentier ouverts pour la manche |
| Un soldat portant la radio est éliminé | Sa radio tombe au sol | — | Un autre soldat peut la récupérer et appeler l’hélicoptère |

### Tableau des actions

| Verbe d’action | Condition ou contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Explorer, courir ou se cacher | Pendant la manche | La vue suit le déplacement. La barre d’endurance baisse pendant la course | Sons de course | La personne cherche des repères et peut se cacher dans un buisson en s’accroupissant ou entrer dans une grotte |
| Envoyer un signal | Tous les rôles peuvent émettre | **Danger**, **Regroupement** ou **Repère** apparaît avec l’identifiant du poste | Bip radio | Les quatre postes reçoivent le signal, y compris l’Imitateur. Le secteur indiqué donne un repère approximatif |
| Ouvrir la carte ou tracer une piste | Cartographe | La carte montre les zones explorées. Le tracé apparaît temporairement | Son d’activation | La carte s’ouvre pendant sept secondes. Le tracé dure cinq secondes et peut être activé deux fois |
| Demander les coordonnées ou activer l’écho | Radio en main ou dans l’inventaire | Les coordonnées s’affichent temporairement ou des points anonymes apparaissent sur l’écho | Bip radio | Deux demandes de coordonnées sont disponibles. L’écho indique pendant cinq secondes la position relative des joueurs détectés |
| S’approcher discrètement ou attaquer | Imitateur | La main tachée et le couteau sont visibles sur son écran | Son d’activation ou de coup | La discrétion dure cinq secondes. L’Imitateur peut attaquer un soldat à proximité |
| Lancer une grenade ou poser une mine | Porteur de charge, une unité de chaque | Animation de lancer ou mine posée au sol | Son d’action, puis retour sonore à l’impact | La grenade immobilise temporairement l’Imitateur. La mine peut l’éliminer |
| Récupérer la radio | Un soldat s’approche d’une radio laissée au sol | Une invite de ramassage apparaît, puis la radio rejoint l’inventaire | Son de ramassage | Le soldat devient porteur de la radio et peut poursuivre l’extraction |

La recherche de la clairière et la récupération éventuelle de la radio peuvent se faire dans l’un ou l’autre ordre. Lorsque le porteur atteint la clairière active, il peut lancer l’extraction.

## Scène 4 — Appel et extraction

![Clairière d’extraction et décompte d’arrivée de l’hélicoptère](./images/04-extraction.png)

**Ce que l’interacteur voit**

Une balise et un marquage au sol signalent la clairière. Quand l’appel est lancé, la balise devient verte et un décompte annonce l’arrivée de l’hélicoptère.

**Ce que l’interacteur entend**

Un signal sonore se fait entendre au moment de l’appel, puis à l’arrivée de l’hélicoptère.

### Tableau des actions

| Verbe d’action | Condition ou contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Appeler l’hélicoptère | Un soldat possède la radio et se trouve dans la clairière active | La balise change de couleur et le décompte de 20 secondes s’affiche | Signal de confirmation | L’hélicoptère est appelé, même si les deux demandes de coordonnées ont été utilisées |
| Embarquer | L’hélicoptère est arrivé et le soldat se trouve dans la clairière | Le soldat quitte la partie active | Son de confirmation | Son temps d’évasion est enregistré. Les autres soldats encore en jeu peuvent continuer |

### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Le décompte de l’hélicoptère atteint zéro | L’invite **Embarquer** apparaît dans la zone | Signal d’arrivée | Chaque soldat encore en jeu peut embarquer individuellement |

## Scène 5 — Passage en mode spectateur

![Vue d’un soldat depuis le poste d’un joueur éliminé](./images/05-spectateur.png)

**Ce que l’interacteur voit**

Son état est indiqué à l’écran et la caméra suit un soldat encore en jeu.

**Ce que l’interacteur entend**

Les sons de la scène et un son d’interface lors d’un changement de point de vue.

### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| La personne est éliminée ou évacuée pendant que la manche continue | Le mode spectateur s’affiche | Son d’extraction si la personne vient d’embarquer | Le contrôle de son personnage cesse et la caméra suit un soldat encore en jeu |

### Tableau des actions

| Verbe d’action | Condition ou contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Changer de point de vue | Plusieurs soldats sont encore en jeu | La caméra et le nom du poste suivi changent | Son d’interface | La personne observe un autre soldat. L’Imitateur est exclu des vues disponibles |

## Scène 6 — Résumé et nouvelle manche

![Écran de résumé avec les rôles révélés, les gagnants et les survivants](./images/06-resume.png)

**Ce que l’interacteur voit**

Un bilan indique son état final, les gagnants et les survivants. Chaque ligne révèle le rôle d’un joueur et précise son évasion ou son élimination. Deux boutons permettent de revenir au menu ou de rejouer.

**Ce que l’interacteur entend**

La musique de fin de partie et le son d’appui des boutons.

### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Tous les soldats sont sortis de la partie active ou le chrono atteint huit minutes | Le résumé révèle les rôles et l’issue de la manche | Musique de fin | Les soldats évacués gagnent. Si aucun ne s’échappe, l’Imitateur gagne s’il est encore en vie. Sinon, la manche se termine sans gagnant |
| Le bilan s’affiche | Les événements de la manche sont listés | — | Un rapport numérique conserve l’issue, les trajets, les signaux et les soupçons enregistrés |

### Tableau des actions

| Verbe d’action | Condition ou contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Sélectionner **Menu** | Depuis le résumé | Le menu principal s’affiche | Son d’appui, puis musique du menu | La personne revient à l’accueil |
| Sélectionner **Rejouer** | Depuis le résumé | L’animation de tirage s’affiche | Bips du tirage | Une nouvelle manche débute avec une nouvelle attribution aléatoire |

La rédaction du scénario a été préparée avec l’aide d’OpenAI Codex (GPT-6) à partir de la requête « maintenant aide nous à faire le read.me pour le scénario », accompagnée du lien vers *Terminal* et des règles du prototype *L’Imitateur*.
