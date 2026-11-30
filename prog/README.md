# Programmation

## Sélection aléatoire des rôles (Nour)

### Objectif de la démo de faisabilité

Vérifier que le prototype Unity peut attribuer un rôle différent à chacun des quatre postes, l’annoncer à l’écran et conserver la même attribution au chargement de la forêt.

### Fonctionnement du tirage

Quand le joueur appuie sur **Prêt**, le lobby lance un compte à rebours de trois secondes. Le script `TirageRoles.cs` crée ensuite un tableau qui contient les quatre rôles, chacun une seule fois : **Imitateur**, **Cartographe**, **Radio-opérateur** et **Porteur de charge**.

Le script mélange le tableau avec l’algorithme de **Fisher-Yates**. En partant de la dernière case, il choisit au hasard une case parmi celles qui restent et échange leurs rôles. Après le mélange, les cases du tableau correspondent aux postes A, B, C et D. Chaque poste a 25 % de chances de recevoir un rôle donné.

```csharp
for (int i = roles.Length - 1; i > 0; i--)
{
    int autre = Random.Range(0, i + 1);
    (roles[i], roles[autre]) = (roles[autre], roles[i]);
}
```

### Révélation du rôle

Le rôle du poste A est déjà attribué quand le défilement commence. `EcranTirage.cs` place ce rôle à la fin de la bande. L’animation ralentit, marque une courte pause, puis révèle le rôle avec le même son et la même durée pour les quatre résultats possibles.

Une fois l’animation terminée, `PartieForet.cs` récupère le tableau du tirage et initialise les quatre postes avec leurs rôles et leurs équipements.

### Schéma du système

```mermaid
flowchart TD
    pret["Le joueur appuie sur Prêt"]
    chrono["Le lobby lance un décompte de 3 s"]
    tirage["TirageRoles.cs mélange les quatre rôles"]
    tableau["Le tableau associe un rôle à chaque poste de A à D"]
    revelation["EcranTirage.cs révèle le rôle du poste A"]
    foret["PartieForet.cs initialise les quatre postes"]

    pret --> chrono --> tirage --> tableau --> revelation
    revelation -->|"Fin de l’animation"| foret
    tableau -.->|"Même attribution"| foret
```

### Validation dans Unity

Le test automatisé a vérifié **150 tirages sans doublon** et confirmé que chaque rôle pouvait apparaître à chacun des quatre postes. Dans la démo sur un seul PC, le poste A voit la révélation initiale. Une fois en forêt, les touches **1 à 4** permettent de vérifier les rôles des quatre postes simulés.

### Références

- [Compendium · Démo de faisabilité](https://t-o-f.info/aide/#/creation/interactivite/faisabilite/)
- [Compendium · Scénarisation](https://t-o-f.info/aide/#/creation/interactivite/scenarisation/)
- [Terminal · Exemple de scénario](https://pythons-5.github.io/Terminal/#/scenario/)

Le texte et le schéma ont été préparés avec l’aide d’OpenAI Codex (GPT-6) à partir de la requête « À l’aide du compendium (notes de cours), aide-moi à expliquer la partie programmation du système de choix de rôle aléatoire et crée aussi un schéma. »

## Multijoueur (Bradley)
...

