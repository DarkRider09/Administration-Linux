# Administration Linux: Mise en place d’un serveur VPN sécurisé avec StrongSwan, FreeRADIUS et LDAP

## Contexte
Projet réalisé dans le cadre du cours "Administration Linux" en Licence 3, en groupe de 3 personnes.

## Objectif
Objectif général : Mettre en place un VPN sécurisé pour l’entreprise.
Objectifs spécifiques :
- Installer StrongSwan
- Configurer FreeRADIUS
- Intégrer LDAP comme base centralisée des utilisateurs
- Tester l’accès une ressource dans le réseau de l’entreprise

### Technologies utilisées
- StrongSwan : Solution VPN IPsec open source.
- FreeRADIUS : Serveur AAA.
- LDAP : Annuaire centralisé pour les utilisateurs.

### Processus :
1. Connexion utilisateur
2. Authentification via FreeRADIUS
3. Vérification dans LDAP
4. Accès autorisé/refusé

### OS : 
Ubuntu, Logiciels : StrongSwan, FreeRADIUS, OpenLDAP et postes clients
(Windows, linux, Android)