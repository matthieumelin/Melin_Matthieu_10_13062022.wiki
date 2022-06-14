**Objectif** : 

Page de connexion permettant aux utilisateurs (apprenants et enseignants) de s'inscrire, de se connecter, de récupérer un mot de passe perdu...

**Questions au client** : 
- Inscriptions ouvertes ou fermées (via URL ou code d'invitation ?)
- Connections et inscriptions séparée pour les deux types de profils (apprenants et enseignants) ?
- Quel mode de récupération du mot de passe ? (mail, téléphone, etc..)
- Quels informations à demander durant l'inscription ?
- Autres profils (Parents) ?
- Ajouter des conditions générale d'utilisation

**Composants à développer** : 
- Eléments du formulaire (input, radio, button...)
- Captcha (Google ReCaptcha par exemple)
- Modale formulaire

# User stories
## En tant qu'utilisateur, je veux accéder au formulaire d'inscription :
Etant donné que j'arrive sur la page de connexion, je vois un formulaire de connexion, un bouton "Se connecter" et un lien cliquable en dessous de celui ci
"Je ne possède pas de compte" permettant d'aller sur la page d'inscription, ainsi qu'un lien cliquable "Mot de passe oublié ?" permettant d'aller sur la page pour faire un changement de mot de passe.

Quand je clique sur le lien cliquable "Je ne possède pas de compte"

Alors j'arrive sur un second formulaire avec plusieurs champs "Email", "Mot de passe", "Confirmer mot de passe", "Captcha", "Accepter les CGU", etc..

## En tant qu'apprenant, je veux m'inscrire pour accéder au site :
Etant donné que je suis sur le formulaire qui contient plusieurs champs "Email", "Mot de passe", "Confirmer mot de passe", "Captcha", "Accepter les CGU", etc..

Quand je remplis correctement ces champs puis que j'appuie sur le bouton de confirmation

Alors je vois sur mon écran que mon inscription a bien été prise en compte, et que je reçois un mail me confirmant mon inscription sur l'application.

## En tant qu'enseignant, je veux m'inscrire pour accéder au site :
Etant donné que je suis sur le formulaire qui contient plusieurs champs "Email", "Mot de passe", "Confirmer mot de passe", "Captcha", "Accepter les CGU", etc..

Quand je remplis correctement ces champs, que je coche la case "Je suis un enseignant" puis que j'appuie sur le bouton de confirmation.

Alors je vois sur mon écran que ma demande d'inscription a bien été prise en compte, et je recevrais un mail me confirmant mon inscription sur l'application dès qu'un administrateur l'aura validé.

## En tant qu'utilisateur, je veux me connecter pour accéder au site :
Etant donné que j'arrive sur la page de connexion, je vois un formulaire de connexion, un bouton "Se connecter" et un lien cliquable en dessous de celui ci
"Je ne possède pas de compte" permettant d'aller sur la page d'inscription, ainsi qu'un lien cliquable "Mot de passe oublié ?" permettant d'aller sur la page pour faire un changement de mot de passe.

Quand je remplis correctement les deux champs du formulaire "Email" et "Mot de passe"

Alors j'arrive sur la page principale de l'application en étant connecté.

## En tant qu'utilisateur, je veux accéder au formulaire de récupération de mot de passe :
Etant donné que j'arrive sur la page de connexion, je vois un formulaire de connexion, un bouton "Se connecter" et un lien cliquable en dessous de celui ci
"Je ne possède pas de compte" permettant d'aller sur la page d'inscription, ainsi qu'un lien cliquable "Mot de passe oublié ?" permettant d'aller sur la page pour faire un changement de mot de passe.

Quand je clique sur le lien "Mot de passe oublié ?"

Alors j'arrive sur un nouveau formulaire avec un champ pour rentrer son email et un bouton de confirmation.

## En tant qu'utilisateur, je veux récupérer mon mot de passe pour me connecter :
Etant donné que je suis sur le formulaire de récupération de mot de passe.

Quand je remplis correctement le champ email et que je clique sur le bouton de confirmation.

Alors je vois sur mon écran que la demande du changement de mot de passe à bien été prise en compte, et je reçois un mail avec un lien pour modifier mon mot de passe.

## En tant qu'utilisateur, je clique sur le lien pour modifier mon mot de passe : 
Etant donné que j'ai reçu un mail avec un lien pour modifier mon mot de passe, que j'ai cliqué dessus et que je suis maintenant devant un formulaire avec deux champs "Nouveau mot de passe" et "Confirmation du mot de passe" et un bouton de confirmation.

Quand je remplis correctement les champs et que je clique sur le bouton de confirmation.

Alors je vois sur mon écran que mon changement de mot de passe a bien été pris en compte, et je suis de retour sur la page de connexion.

# Diagramme cas d'usage
![Diagramme cas d'usage de la page connexion](https://i.ibb.co/djHH6f0/Activity-diagram-Connection-drawio.png)