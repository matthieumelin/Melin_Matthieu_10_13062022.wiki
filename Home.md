# Learn@Home
Learn@Home est une application qui met en relation des enfants en difficulté scolaire avec des enseignants bénévoles. Projet 10 de la formation d'OpenClassRooms ([Développeur d'application - JavaScript React](https://openclassrooms.com/fr/paths/516-developpeur-dapplication-javascript-react)) dans lequel je dois me mettre dans la peau du chef de projet et définir les besoins de l'application.

À partir des besoins du client, définis lors d'une première réunion, j'ai créé une documentation GitHub contenant pour chaque page de l'application : l'objectif de la page, les questions que je dois préciser avec le client, les composants essentiels qui doivent être développés, des user stories et un diagramme de cas d'usage.

J'ai également réalisé avec [Figma](https://www.figma.com) une première ébauche d'une maquette dynamique. Enfin, j'ai commencé à remplir un [projet GitHub (Kanban)](https://github.com/matthieumelin/Melin_Matthieu_10_13062022/projects/1) avec les principales tâches à réaliser.

**Documentation :**
- [Home (organisation application et stack technique)](https://github.com/matthieumelin/Melin_Matthieu_10_13062022/wiki)
- Pages de l'application : [Connexion](https://github.com/matthieumelin/Melin_Matthieu_10_13062022/wiki/Page-de-connexion) | [Tableau de bord](https://github.com/matthieumelin/Melin_Matthieu_10_13062022/wiki/Page-tableau-de-bord) | [Tâches](https://github.com/matthieumelin/Melin_Matthieu_10_13062022/wiki/Page-tâches) | [Chat](https://github.com/matthieumelin/Melin_Matthieu_10_13062022/wiki/Page-chat) | [Calendrier](https://github.com/matthieumelin/Melin_Matthieu_10_13062022/wiki/Page-calendrier)

**Liens utiles :**
- [Répo GitHub](https://github.com/matthieumelin/Melin_Matthieu_10_13062022)
- [Maquette Figma](https://www.figma.com/file/n3uhcyboNdRjqeDfaNMPHw/Learn%40Home?node-id=0%3A1)
- [Kanban du projet](https://github.com/matthieumelin/Melin_Matthieu_10_13062022/projects/1)

# Organisation de l'application
L'application se compose de d'une page de connexion menant à un tableau de bord. Une sidebar de navigation permettant de naviguer entre les différentes pages, tel que le tableau de bord, le calendrier, la liste des tâches et la messagerie instantanée.
Deux types d'utilisateurs sont possibles, enseignants ou apprenants, les utilisateurs non enregistrés n'ont aucun accès à l'ensemble de l'application hormis la page de connexion, d'inscription, changement de mot de passe / mot de passe oublié.

![Schéma de l'application](https://i.ibb.co/ww9391Y/Sch-ma-d-application-Learn-Home-drawio-1.png)

# Stack technique
Une première proposition de stack est à prévoir avec le client en fonction du budget et des exigences.

**Front end** : Une application React.js avec du [TypeScript](https://www.typescriptlang.org)/[ReScript](https://rescript-lang.org) pour un code plus fiable et maintenable. Possibilité de créer dans le futur une application mobile avec l'aide de [React Native](https://reactnative.dev), pour le CSS l'utilisation du module [Styled-Components](https://styled-components.com), une utilisation des librairies comme [Tailwind CSS](https://tailwindcss.com) / [Material UI](https://mui.com) peut être possiblement utilisée pour être plus efficace.
[GraphQL](https://graphql.org) pour communiquer avec le Back end sans fetch toute l'API et typer statiquement les requêtes.

**Database** : Si des relations entre les différentes tables doivent être faite une utilisation simple de [MySQL](https://www.mysql.com/fr/) peut-être envisager, sinon [PostgreSQL](https://www.postgresql.org) peut aussi très bien faire l'affaire, car cette stack est plus puissante et gère aussi bien le relationnel mais en utilisant l'orienté objet.
Sinon une utilisation de [MongoDB](https://www.mongodb.com/fr-fr) qui est du [NoSQL](https://fr.wikipedia.org/wiki/NoSQL)

**Back end** : Une simple API [Node.js](https://nodejs.org/en/) qui va gérer plusieurs tables de la base de données : les utilisateurs (avec son profil, ses contacts, etc..), ses tâches, événements. Pour le back end du chat le [Socket.io](https://socket.io) permettant une communication bidirectionnelle en temps réel entre les clients web et et les serveurs.