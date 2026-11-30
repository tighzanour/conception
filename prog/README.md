# Programmation

## Sélection aléatoire des rôles (Nour)

Au début de chaque manche de *L’Imitateur*, les quatre postes reçoivent chacun un rôle différent. C’est comme mélanger quatre cartes et en distribuer une à chaque poste. Les cartes sont **Imitateur**, **Cartographe**, **Radio-opérateur** et **Porteur de charge**. Comme chaque carte existe en un seul exemplaire, un rôle ne peut être donné qu’à un seul poste. Chaque poste a **une chance sur quatre** de recevoir un rôle précis.

### 1. Le joueur lance la manche

Dans le lobby, le joueur appuie sur **Prêt**. Après le décompte de trois secondes, Unity mélange les quatre rôles et associe un résultat à chacun des postes A, B, C et D.

![Le lobby du prototype avec les postes A à D, le décompte et le bouton Prêt](../scenario/images/01-lobby.png)

### 2. Le joueur découvre son rôle

Quand les noms commencent à défiler, Unity connaît déjà le résultat. Le défilement ralentit, puis s’arrête sur le rôle attribué au joueur. Les quatre rôles ont la même durée d’animation et le même son de révélation.

![Le poste A découvre son rôle de Porteur de charge à la fin du tirage](./images/02-tirage.png)

### 3. Le rôle accompagne le joueur dans la forêt

La forêt utilise le résultat du tirage pour donner à chaque poste ses commandes et son équipement. Lors de la manche illustrée, le poste A a reçu **Porteur de charge**. On retrouve ce même rôle à côté de **Joueur A** dans le bilan, où les quatre attributions sont révélées.

![Bilan de la manche confirmant les quatre rôles, dont Porteur de charge pour le joueur A](../scenario/images/06-resume.png)

### Schéma du tirage

```mermaid
flowchart TD
    pret["Le joueur appuie sur Prêt"]
    chrono["Le lobby lance un décompte de 3 s"]
    melange["Unity mélange et attribue les quatre rôles"]
    revelation["Le défilement révèle le rôle du poste A"]
    foret["La forêt initialise les quatre postes"]

    pret --> chrono --> melange --> revelation --> foret
    melange -.->|"Même attribution"| foret
```

### Le code derrière le mélange

Dans `TirageRoles.cs`, les quatre rôles sont rangés dans un tableau. Le code part de la dernière case, choisit au hasard une case parmi celles qui restent et échange leurs rôles. Il recommence avec les cases précédentes. Cette méthode s’appelle le **mélange de Fisher-Yates**.

```csharp
for (int i = roles.Length - 1; i > 0; i--)
{
    int autre = Random.Range(0, i + 1);
    (roles[i], roles[autre]) = (roles[autre], roles[i]);
}
```

`EcranTirage.cs` utilise l’attribution pour afficher le rôle au bon moment. `PartieForet.cs` utilise cette même attribution pour préparer les quatre postes en début de partie.

### Ce que la démo permet de vérifier

Dans le prototype sur un seul PC, on voit d’abord le tirage du poste A. Une fois en forêt, les touches **1 à 4** permettent de passer d’un poste simulé à l’autre et de vérifier les rôles. Un test automatisé a vérifié **150 tirages sans doublon** et confirmé que chacun des rôles pouvait apparaître à chacun des quatre postes.

## Multijoueur (Bradley)

...
