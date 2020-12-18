# Améliorations
## Ajout d'une page de connexion
A la base du projet, nous étions parti sur une application web sans gestion d'utilisateur ni de connexion. Nous avons fait ce choix car une application comme la nôtre est faite pour une utilisation interne à l'entreprise.  
Après avoir discuté avec Mr. Grunenwald et Mr. Visinand, même si l'application va rester à l'interne de l'entreprise, il serait quand même préférable d'avoir une gestion d'utilisateurs et de connexion.

## Ajout d'une page de gestion de techniciens
Nous avons mis une priorité très basse à la gestion des techniciens à partir du site car nous étions parti sur l'idée que l'intégration d'une application comme la nôtre dans une entreprise allait utiliser des données déjà existantes (ERP par exemple).

## Création d'une panne depuis l'application web
La création des pannes se fait actuellement sur l'application mobile car, en général, on constate une panne quand on est devant la machine. A l'utilisation, il serait peut-être pratique d'ajouter cette fonctionnalité sur l'application web. 

## Application responsive
Nous avons fait pour que notre application soit responsive mais certaines pages, comme la vue d'une maintenance, voient certains de leurs champs texte qui se superposent, il faudrait adapter spécifiquement ceux-ci.

## Fenêtre modale
A la création et modification d'une maintenance à partir du calendrier, une fenêtre modale s'ouvre. pour la fermer, il faut soit cliquer sur la croix ou presser ESC.
Comme discuté à la présentation, ce serait plus "User friendly" de pouvoir quitter la fenêtre en cliquant à côté de la fenêtre.

## Chargement des données
Dans plusieurs pages (Calendrier, maintenance réalisée et panne réalisée) lors du chargement de la page, on voit le message "Aucun élément à afficher" avant que les éléments chargent. Ca serait plus propre d'afficher une icone de chargement. 

## Verbe Get, Post ... et les autres
Dans notre code, nous utilisons uniquement des get et des post. Nous avons pensé à la fin du projet qu'il aurait été plus propre d'utiliser également des Delete et Put. Ca nous aurait évité d'utiliser des noms comme "maintain_delete". 

# Bugs connus
## Ordre des machines dans la vue générales
Lorsqu'une machine est en panne et n'a pas encore de technicien attribué, si on y attribue un technicien, la machine n'apparaît plus au même endroit dans la page. Nous n'avons pas corrigé ce bug tout de suite car ce n'est que de l'affichage. Ca ne dégrade pas l'expérience de l'utilisateur.  

