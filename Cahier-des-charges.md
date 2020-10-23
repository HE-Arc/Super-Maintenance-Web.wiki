# But du projet
Le but de l'application est de faciliter la maintenance d'un parc de machines d'une entreprise.

# Description

## Page d'accueil
La page d'accueil ([maquette](#accueil)) affiche la liste des machines avec leurs identifiants, leurs états (active, à l'arrêt) et leurs statistiques de production. Si une machine est en panne, il est également indiqué si un technicien est déjà en charge de la panne ou non.
Les statistiques de production permettent de détecter des problèmes sur une machine. Ils sont rafraîchis quotidiennement.

## Rapports de maintenance / panne
Il est possible de visualiser les rapports des techniciens. Ces rapports sont remplis via l'application mobile, développée dans le cours "Développement Mobile".

Il y a deux types de rapports différents : 
* Rapport de maintenance
* Rapport de panne

Le temps d'exécution d'une maintenance est chronométré sur l'application mobile. Le chronomètre démarre lorsque le formulaire est ouvert et se stoppe lorsque le formulaire est envoyé. 

### Rapport de maintenance
Il s'agit d'une liste de cases à cocher dans laquelle le technicien indique ce qu'il a effectué durant la maintenance.

### Rapport de panne
Il s'agit d'un formulaire dans lequel le technicien décrit la panne et indique comment il l'a résolu. Une photo peut-être ajoutée si nécessaire.

## Liste de maintenances pour un technicien
Une fois "authentifié" sur l'application mobile, la liste des pannes qu'il doit résoudre et des maintenances qu'il doit effectuer s'affiche sur son écran.

## Attribution des maintenances
Un calendrier ([maquette](#calendrier)) est à disposition pour visualiser les maintenances prévues déjà attribuées et attribuer de nouvelles maintenances aux techniciens.
Pour ajouter une maintenance, l'utilisateur clique sur un jour pour ouvrir une boîte de dialogue non modale. Il doit ensuite entrer une description du travail à faire et définir le technicien qui est chargé de l'effectuer.
Une liste déroulante affiche les x maintenances prévues à la date la plus proche du jour actuel, sur la droite de la page. Il est possible de filtrer les événements par machine dans cette liste.

## Attribution des pannes
Les machines en panne apparaissent sur la page d'accueil. Il est possible d'attribuer une panne directement depuis la page d'accueil.
Elles ne peuvent pas être définies dans le calendrier comme une maintenance, car elles doivent être résolues au plus vite et ne sont normalement pas prévues des semaines en avance (on effectuera une maintenance avant la panne si l'on voit l'état de la machine se dégrader).

## Visualisation les rapports de maintenances et de pannes
Une page permet de visualiser les rapports de maintenance ([maquette](#rapports-de-maintenance)) et de pannes effectués ([maquette](#rapports-de-maintenance)). La liste des maintenances s'affiche sur la gauche de la page et le formulaire, avec le technicien en charge, le temps et la date d'exécution, sur la droite.

## Création des utilisateurs
Les utilisateurs sont entrés en dur dans la base de données. Si le temps le permet en fin de projet, nous ajouterons la possibilité de créer de nouveaux utilisateurs depuis l'application.

## Création des tâches de maintenance
Les tâches de maintenances sont entrées en dur dans la base de données. Si le temps le permet en fin de projet, nous ajouterons la possibilité de créer de nouvelles tâches depuis l'application.

# Maquettes

## <a name="accueil"></a>Page d'accueil
![accueil](https://github.com/HE-Arc/Super-Maintenance-Web/blob/master/documentation/images/Accueil.png?raw=true)

## <a name="calendrier"></a>Page de planification des maintenances
![planification](https://github.com/HE-Arc/Super-Maintenance-Web/blob/master/documentation/images/Planification.png?raw=true)

## <a name="rapport-de-pannes"></a>Page de visualisation des rapports de panne
![pannes](https://github.com/HE-Arc/Super-Maintenance-Web/blob/master/documentation/images/Pannes.png?raw=true)

## <a name="rapports-de-maintenance"></a>Page de visualisation des rapports de maintenance
![maintenances](https://github.com/HE-Arc/Super-Maintenance-Web/blob/master/documentation/images/Maintenances.png?raw=true)