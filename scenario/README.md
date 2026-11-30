# Scénario

Le scénario suit une personne qui découvre *L’Imitateur*, prend des décisions dans la forêt, puis voit les conséquences de ses choix au bilan de la manche.

## Scène 1 — L’arrivée des joueurs

![Lobby du prototype avec le bouton Prêt](./images/01-lobby.png)

**Ce que l’interacteur voit**

- En entrant dans l’installation, la personne voit quatre postes. Elle s’installe devant un écran libre, prend la manette et met son casque.
- À l’écran, elle voit le titre sur des images de forêt, puis les postes A à D dans le lobby. Elle découvre son propre rôle au moment du tirage.

**Ce que l’interacteur entend**

- Dans son casque, elle entend la musique du menu, les confirmations des boutons, les bips du décompte et le son de révélation commun aux quatre rôles.

### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Le décompte atteint zéro | Le lobby s’efface et les noms des rôles commencent à défiler | Un bip de départ retentit et la musique baisse. Des bips suivent le défilement | Le jeu attribue un rôle à chaque poste |
| Le défilement s’arrête | Après une courte pause, le rôle attribué apparaît en rouge | Le son commun de révélation se fait entendre | La personne découvre son rôle et garde cette information pour elle |
| La révélation se termine | La forêt remplace l’écran de tirage | Le son du tirage cesse | La personne prend le contrôle de son personnage. **Passage à la scène 2** |

### Tableau des actions

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Sélectionner **Jouer** | La personne est devant le menu principal | Le lobby affiche les quatre postes | Un son confirme l’appui | La personne peut se déclarer prête |
| Appuyer sur **Prêt** | La personne est dans le lobby | Le bouton devient vert et le décompte s’affiche | Un son confirme l’appui, puis le décompte émet des bips | Le départ est lancé dès qu’un joueur est prêt |
| Annuler sa préparation | La personne appuie de nouveau sur **Prêt** avant la fin du décompte | Le bouton reprend son apparence initiale et le décompte se réinitialise | Un son confirme l’appui | Le départ est annulé dans le prototype à un seul poste actif |

## Scène 2 — La partie dans la forêt

![Vue du Radio-opérateur dans la forêt](./images/03-exploration.png)

**Ce que l’interacteur voit**

- La personne se retrouve seule dans une forêt sombre. Elle voit le temps qu’il lui reste et les commandes de son rôle.
- Un signal **Regroupement** peut apparaître avec le nom d’un autre poste. Les silhouettes se ressemblent et l’Imitateur peut lui aussi envoyer ce signal. La personne doit décider si elle suit le repère ou continue seule.

**Ce que l’interacteur entend**

- Elle entend les sons liés à ses déplacements et à ses actions. Un bip radio attire son attention lorsqu’un signal arrive.

### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| Un autre poste envoie un signal | Le type de signal, le poste émetteur et une direction approximative apparaissent | Un bip radio signale le message | La personne peut décider de suivre le repère, de répondre ou de s’éloigner |
| Le Radio-opérateur est éliminé alors qu’il porte la radio | Sa radio tombe au sol | — | Un autre soldat peut la récupérer et poursuivre l’extraction |
| Le décompte d’arrivée de l’hélicoptère atteint zéro | L’invite **Embarquer** apparaît pour les soldats dans la clairière | Un signal annonce l’arrivée | Chaque soldat encore en jeu peut embarquer |
| La personne est éliminée pendant que la manche continue | Son état s’affiche et la vue passe à celle d’un soldat | — | La personne perd le contrôle de son personnage et devient spectatrice. **Passage à la scène 3** |
| La manche se termine pendant que la personne joue encore | Le bilan s’affiche | La musique de fin démarre | La personne découvre le résultat de la manche. **Passage à la scène 3** |

### Tableau des actions

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Explorer ou se cacher | La personne suit un sentier ou cherche un abri | La vue suit ses déplacements. L’endurance baisse si elle court | Des sons accompagnent la course | La personne choisit d’avancer, d’observer ou de rester à couvert |
| Envoyer un signal | La personne veut avertir ou rejoindre les autres | **Danger**, **Regroupement** ou **Repère** apparaît avec son identifiant | Un bip radio accompagne le signal | Les autres postes, y compris l’Imitateur, reçoivent le message |
| Ouvrir la carte | La personne joue le Cartographe | Les portions explorées de la forêt apparaissent sur la carte | Un son confirme l’ouverture | La personne choisit sa route en fonction des lieux qu’elle connaît |
| Récupérer la radio | La personne joue un soldat et s’approche d’une radio laissée au sol | L’invite de ramassage apparaît, puis la radio rejoint son inventaire | Un son confirme le ramassage | La personne peut désormais appeler l’hélicoptère dans la clairière |
| Se rapprocher discrètement ou attaquer | La personne joue l’Imitateur | Son écran montre sa main tachée et son couteau | Un son confirme l’activation ou le coup | La personne choisit quand s’approcher ou attaquer, au risque d’éveiller les soupçons |
| Appeler l’hélicoptère | La personne joue un soldat, possède la radio et se trouve dans la clairière active | La balise devient verte et le décompte d’arrivée s’affiche | Un signal confirme l’appel | La personne peut attendre à couvert ou guider les autres vers la clairière |
| Embarquer | La personne joue un soldat. L’hélicoptère est arrivé et elle se trouve dans la clairière | L’invite **Embarquer** disparaît lorsqu’elle quitte la partie active | Un son confirme l’extraction | Son temps d’évasion est enregistré. **Passage à la scène 3** |

## Scène 3 — La fin de la partie

![Bilan de la manche avec les rôles révélés](./images/06-resume.png)

**Ce que l’interacteur voit**

- Si sa partie se termine avant celle des autres, la personne voit son état et le point de vue d’un soldat encore en jeu.
- Au bilan, elle découvre les gagnants, les survivants et les rôles révélés. Elle peut comprendre ce qui s’est passé aux autres postes en lisant qui a été éliminé et qui s’est échappé.

**Ce que l’interacteur entend**

- Un son d’interface accompagne les changements de point de vue. La musique de fin commence lorsque le bilan s’affiche.

### Tableau des automatisations

| Déclenchement | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- |
| La personne est éliminée ou évacuée pendant qu’un soldat est encore en jeu | L’écran affiche son état et passe au point de vue d’un soldat | — | La personne peut observer la suite depuis son poste |
| Tous les soldats sont éliminés ou évacués, ou le chrono de la manche atteint zéro | Le bilan révèle les rôles et le résultat de chacun | La musique de fin démarre | La personne peut consulter le bilan, revenir au menu ou rejouer |

### Tableau des actions

| Verbe d’action | Condition / contexte | Effet visuel | Effet sonore | Effet interactif |
| --- | --- | --- | --- | --- |
| Changer de point de vue | La personne est spectatrice et plusieurs soldats sont encore en jeu | La caméra suit un autre soldat et son identifiant apparaît | Un son confirme le changement | La personne peut suivre un autre soldat |
| Sélectionner **Menu** | Le bilan est affiché | Le menu principal revient à l’écran | Un son confirme l’appui, puis la musique du menu reprend | La personne revient à l’accueil. **Retour à la scène 1** |
| Sélectionner **Rejouer** | Le bilan est affiché | Les noms des rôles recommencent à défiler | Un son confirme l’appui, puis les bips du tirage reprennent | Une nouvelle attribution a lieu. **Retour au tirage de la scène 1** |

## Référence

- [Compendium · Scénarisation de l’interactivité](https://t-o-f.info/aide/#/creation/interactivite/scenarisation/)

Scénario rédigé avec l’aide d’OpenAI Codex (GPT-6). Requêtes utilisées « pour le scénario, il faut 3 scènes minimum. l'arrivée des joueurs, le jeu en tant que tel, et la fin du jeu. c'est plutot le scénario du point de vue de l'intéracteur plutot que le jeu lui même. » et « tu dois suivre les règles ici » avec le lien vers le compendium.
