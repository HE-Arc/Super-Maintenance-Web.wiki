# Améliorations
## Ajout d'une page de connexion
A la base du projet, nous étions parti sur une application web sans gestion d'utilisateur ni de connexion. Nous avons fait ce choix car une application comme la nôtre est faite pour une utilisation interne à l'entreprise.  
Après avoir discuté avec Mr. Grunenwald et Mr. Visinand, même si l'application va rester à l'interne de l'entreprise, il serait quand même préférable d'avoir une gestion d'utilisateurs et de connexion.

## Ajout d'une page de gestion de techniciens
Nous avons mis une priorité très basse à la gestion des techniciens à partir du site car nous étions parti sur l'idée que l'intégration d'une application comme la nôtre dans une entreprise allait utiliser des données déjà existantes (ERP par exemple).

## Création d'une panne depuis l'application web
La création des pannes se fait actuellement sur l'application mobile car, en général, on constate une panne quand on est devant la machine. A l'utilisation, il serait peut-être pratique d'ajouter cette fonctionnalité sur l'application web. 

## Fenêtre modale
A la création et modification d'une maintenance à partir du calendrier, une fenêtre modale s'ouvre. pour la fermer, il faut soit cliquer sur la croix ou presser ESC.
Comme discuté à la présentation, ce serait plus "User friendly" de pouvoir quitter la fenêtre en cliquant à côté de la fenêtre.

## Verbe Get, Post ... et les autres
Dans notre code, nous utilisons uniquement des get et des post. Nous avons pensé à la fin du projet qu'il aurait été plus propre d'utiliser également des Delete et Put. Ça nous aurait évité d'utiliser des noms comme "maintain_delete". 
Le projet atteint actuellement le niveau 1 de maturité de Richardson.

# Bugs connus
## Chargement des données
Dans les pages maintenance réalisée et panne réalisée, "Aucun élément à afficher" s'affiche avant l'icône de chargement.

Correction : afficher le loader dans le page de la maintenance ou de la panne. Le loader est actuellement affiché dans la page globale, qui décide si une maintenance ou une panne sera affichée.

## Ordre des machines dans le filtre
Les machines sont initialement affichées dans l'ordre chronologique. Lorsque l'on sélectionne une autre machine et que l'on revient sur la sélection globale, l'ordre est indéfini. Cela est dû au fonctionnement des clés (attribut key) dans VueJS. Les éléments déjà chargés ne sont pas régénérés et s'affichent où ils étaient précédemment.

Correction : rafraîchir les éléments indépendamment de leur clé.

## Rafraichissement des maintenances dans le calendrier
Lorsqu'on modifie une maintenance de le calendrier (nom de la machine et/ou nom du technicien), la fenêtre pop-up a clic de la maintenance ne se met pas à jour. Cela est dû à l'architecture du calendrier. lorsqu'on clic sur la maintenance cela crée la fenêtre et ensuite ça la cache pour la montrer au prochain clic. il faudrait détruire la fenêtre et la recréer à chaque clic. Nous n'avons malheureusement pas eu le temps de finaliser ceci.

## Ordre des machines dans la vue générale
Lorsqu'une machine est en panne et n'a pas encore de technicien attribué et que l'on y attribue un technicien, la machine n'apparaît plus au même endroit dans la page. 

Correction : aucune proposition de correction pour le moment.

