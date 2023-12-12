Puppet est un logiciel **de gestion de configuration pour les *machines / infrastructures***.

## Pourquoi Puppet

### Pouvoir configurer et restaurer son serveur

Il important d'utiliser un outil comme Puppet afin de **garder une trace** de son infrastructure.

Supposons que nous avons un serveur qui pendant plusieurs années a fonctionné, mais qu'un jour, **il tombe en panne**, il sera très compliqué **de restaurer sa configuration antérieurement à la panne**, s'il faut manuellement procéder à la réinstallation (en passant par de simples scripts shells) : 

- Ajout des utilisateurs
- Installation des dépendances
- Ajout de services
- Ouverture et feremeture de ports
- etc...

### Déployer des applications

En plus de la configuration, Puppet agit aussi comme **un outil de déploiement d'applications**.
Il est possible ainsi, de décrire les actions que sa machine doit réaliser pour faire fonctionner son application.

### Infrastructure as code

Comme expliqué précédemment, Puppet facilite surtout **la trace** pour les configurations effectuées, car les contributions sont **rédigées sous du *code***.

Ce qui peut aussi faciliter **nos tests**, pour vérifier que notre configuration possède bien le comportement souhaité.