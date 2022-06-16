**Objectif** : 

Page de chat, permettant de communiquer avec les autres utilisateurs, de consulter l'historique des messages, d'ajouter ou de supprimer des contacts.

**Questions au client** : 
- Quand on arrive sur la page, ouvre sur la dernière discussion ? Page vide ?
- Méthode d'ajout (mail/identifiant) ?
- Possible de signaler et supprimer un message ? 
- Bloquer et supprimer un contact ?
- Supprimer la conversation ?
- Possibilité d'envoyer des liens, des fichiers ?

**Composants à développer** : 
- Chat + composant message
- Liste des contacts
- La modale d'ajout de contact
- Une sidebar globale pour la navigation entre les pages

# User stories
## En tant qu'utilisateur, je veux voir la liste de mes contacts :
Etant sur la page chat

Alors tous mes contacts s'affichent en liste sur la gauche

## En tant qu'utilisateur, je veux ouvrir une conversation :
Etant sur la page chat

Quand je clique sur un des contacts

Alors la conversation s'ouvre, avec l'historique des messages

## En tant qu'utilisateur, je veux envoyer un message
Etant sur la conversation

Quand je remplis le champ message et que je clique sur le bouton d'envoi

Alors le message s'envoie et s'ajoute à l'historique des messages

## En tant qu'utilisateur, je veux ouvrir la modale d'ajout de contact
Etant sur la page chat

Quand je clique sur le bouton "+" sur la liste de contact

Alors une modale d'invitation s'ouvre

## En tant qu'utilisateur, je veux ajouter un contact : 
Etant sur la modale d'ajout de contact

Quand je remplis les champs correctement puis que je clique le bouton de confirmation

Alors une invitation est envoyée à l'utilisateur ciblé

## En tant qu'utilisateur, je veux supprimer un contact :
Etant sur la conversation

Quand je clique sur la poubelle à droite de son nom et que je confirme

Alors une modale de confirmation s'ouvre et que je confirme, le contact et la conversation disparaissent

# Diagramme cas d'usage
![Diagramme cas d'usage de la page chat](https://i.ibb.co/df0t8Kk/Activity-diagram-Chat-drawio.png)