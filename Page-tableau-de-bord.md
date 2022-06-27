**Objectif** : 

Permettre aux utilisateurs d'avoir un aperçu général des prochaines tâches, des prochains événements, des messages non-lus... Et lui permet de naviguer vers ces pages.

**Questions au client** : 
- Possibilité de modifier son profil ?

**Composants à développer** : 
- Toast de notification de messages non-lus
- Prochaines tâches à réaliser / corriger
- Prochains événements
- Une sidebar globale pour la navigation entre les pages

# User stories
## En tant qu'apprenant, je veux lire mes prochaines tâches à réaliser :
Etant sur la page tableau de bord

Alors mes prochaines tâches apparaissent au centre à gauche de l'écran dans la section "Mes tâches"

## En tant qu'enseignant, je veux lire les tâches que j'ai assignées qui terminent prochainement : 
Etant sur la page tableau de bord

Alors les prochaines tâches apparaissent au centre à gauche de l'écran dans la section "Mes tâches"

## En tant qu'enseignant, je veux voir toutes les tâches que j'ai assignées:
Etant sur la page tableau de bord

Quand je clique sur le bouton "Tâches" dans la sidebar ou sur le lien cliquable "Voir plus" en dessous de la section "Mes tâches"

Alors j'arrive sur la page "Mes tâches" avec toutes mes tâches que j'ai assignées

## En tant qu'utilisateur, je veux lire mes prochains événements :
Etant sur la page tableau de bord

Alors les prochains événements apparaissent au centre à droite de l'écran dans la section "Mes événements"

## En tant qu'utilisateur, je veux voir tous mes prochains événements : 
Etant sur la page tableau de bord

Quand je clique sur le lien cliquable "Calendrier" dans la sidebar ou sur le lien cliquable "Voir plus" en dessous de la section "Prochains événements"

Alors j'arrive sur la page "Mon calendrier" avec tout les événements auxquels je participe.

## En tant qu'utilisateur, je veux savoir combien j'ai de message non lus : 
Etant sur la page tableau de bord

Alors le nombre de message non-lus apparait dans le toast de notification, ou dans la sidebar sur le coin du bouton "Messages" sous la forme d'une bulle.

## En tant qu'utilisateur, je veux voir tous mes prochains événements : 
Etant sur la page tableau de bord

Quand je clique sur le lien cliquable "Messages" dans la sidebar ou sur la notification de messages non-lus

Alors j'arrive sur la page "Messages" avec tout les conversations.

# Diagramme cas d'usage
![Diagramme cas d'usage de la page tableau de bord](https://i.ibb.co/G9PvFXG/Activity-diagram-Dashboard-drawio.png)