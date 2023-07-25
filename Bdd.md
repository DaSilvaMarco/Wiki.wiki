connexion à la bdd via tunnel ssh:

- refresh-mfa-aws.sh pour demander une connexion au bastion
- rentrer le token de l'authenticator
- se connecter au bastion avec ssh bastion-offprod
- configurer l'IDE pour se connecter à la BDD
  - ajouter une BDD dans l'IDE classiquement
  - récupérer le password, username, endpoint de amazon aws et les c/c dans l'IDE
  - onglet ssh/ssl, use ssh tunnel, ec2-user@bastion-offprod:22
  - cliquer sur la bulle [x sur x] et définir les bdd que l'ont veut afficher
