**Objectif** :

Page de calendrier, sur laquelle s'affichent les différents événements, rendez-vous de l'utilisateur. Permet également aux enseignants de créer des événements.

**Questions au client** : 
- Les étudiants peuvent-ils créer des événements ?
- Les dates de rendu des tâches apparaissent ?

**Composants à développer** : 
- Le calendrier + la navigation du calendrier
- Les événements du calendrier
- La modale de création d'événement
- Une sidebar globale pour la navigation entre les pages

# User stories
## En tant qu'utilisateur, je veux lire mes événements du mois :
Etant sur la page du calendrier

Tout mes événements du mois s'affiche sur le calendrier.

## En tant qu'utilisateur, je veux voir mes événements d'un autre mois : 
Etant sur la page calendrier

Quand je clique sur le bouton suivant ou précédent en haut du calendrier, le changement de mois se fait.

Alors le calendrier me montre les événements d'un mois différent.

## En tant qu'utilisateur, je veux accéder à la création d'événements :
Etant sur la page calendrier

Quand je clique sur le bouton "Créer un événement"

Alors une modale s'ouvre avec un formulaire pour créer un événement et un bouton de confirmation.

## En tant qu'utilisateur, je veux créer un événement personnel :
Etant sur la modale de création d'événement

Quand je remplis les champs obligatoires du formulaire et que je clique sur le bouton de confirmation

Alors le modale de création d'événement s'ouvrant par dessus la page de calendrier, se ferme et l'événement apparait à la date prévue.

## En tant qu'utilisateur, je veux supprimer un événement :
Etant sur la page calendrier

Quand je clique sur l'icone fermer d'un événement une modale de confirmation s'ouvre et que je confirme

Alors le modale de confirmation se fermer, et l'événement a disparu

## En tant qu'enseignant, je veux inviter des personnes à un événement
Etant sur la modale de création d'événement

Quand je remplis les champs obligatoires du formulaire, j'ajoute les adresses mails / identifiants des étudiants à inviter dans le champ "Invitations", et que je clique sur le bouton de confirmation

Alors la modale d'invitation se ferme, et l'événement apparait à la date prévue avec les invités

# Diagramme cas d'usage
![Diagramme cas d'usage de la page calendrier](https://i.ibb.co/MDdfqTC/Activity-diagram-Calendar-drawio.png)