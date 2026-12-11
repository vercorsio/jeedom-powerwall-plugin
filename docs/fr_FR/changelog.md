<a name="v2.0.0"></a>

# 2.0.0 (2026-12-11)

L'ancienne API utilisée par le plugin n'est plus ouverte aux applications tierces : cette version passe à l'API officielle de Tesla (Fleet API). **Il faut reconnecter le plugin à votre compte Tesla** depuis sa page de configuration.

### Nouveautés

 - **Connexion par l'API officielle de Tesla (Fleet API)** : le plugin utilise une application que vous créez sur [developer.tesla.com](https://developer.tesla.com/fr_FR/dashboard), avec les champs d'application *Informations sur les produits Energy* et *Commandes des produits Energy*. La page de configuration vous guide pas à pas et vérifie la clé publique et l'enregistrement de votre application.
 - **Même application que le plugin Tesla** : si le plugin Tesla est configuré sur votre Jeedom, le bouton **Reprendre les réglages du plugin Tesla** recopie son Client ID, son Client Secret, son domaine et sa région. Ajoutez alors dans votre application l'URI de redirection du plugin Powerwall et cochez les deux champs d'application *Energy*.
 - **Plugins Tesla et Powerwall connectés ensemble** : les deux plugins demandent les mêmes champs d'application à Tesla (voiture et *Energy*). Tesla remplace les droits de l'application à chaque connexion : sans cela, connecter un plugin retirait ses droits à l'autre, qui se déconnectait à son renouvellement de jeton suivant. Seuls les champs *Energy* sont indispensables au plugin Powerwall.
 - **Connexion sans copier-coller** : en mode **automatique**, Tesla renvoie directement vers votre Jeedom (`https://<votre domaine>/plugins/powerwall/redirect/`), qui termine la connexion. Le mode **manuel** (page `jeedomteslaplugin.firebaseapp.com` et code à copier) reste disponible.
 - **Données du Powerwall par l'API officielle** : l'état en direct (charge, énergie restante, puissances de la maison, du solaire, du réseau et de la batterie, état du réseau) est lu toutes les 5 ou 30 minutes, et les réglages du site (mode, réserve de secours) à l'enregistrement de l'équipement puis une fois par jour. Ces lectures sont gratuites.
 - **Pilotage du Powerwall** : réserve de secours, mode (autoconsommation ou optimisation tarifaire), surveillance des orages, export vers le réseau et charge depuis le réseau, avec leurs commandes info. Ces commandes sont payantes et comptent dans le plafond mensuel du plugin.
 - Nouvelle commande **Backup Reserve** : la réserve de secours du Powerwall, en %.
 - **Mode simulation**, dans la configuration du plugin : sans appeler Tesla, le plugin affiche les exemples de la documentation de Tesla (site « My Home »), pour découvrir le plugin sans Powerwall.
 - Le **mode image** (la maison animée) est le widget par défaut des nouveaux Powerwall.
 - Page de l'équipement : boutons **Lire** pour afficher la réponse brute de Tesla (état en direct, informations du site).
 - **Widget animé** : il montre la réserve de secours sur la jauge de la batterie, les coupures du réseau et Storm Watch (activé ou alerte en cours). Il est aussi utilisé par l'application mobile.
 - Nouvelles commandes **Island Status** (état d'îlotage du Powerwall) et **Storm Watch Active** (alerte orage en cours).
 - **Situation simulée**, dans la configuration du plugin : en mode simulation, choix des flux renvoyés (exemple de Tesla, export solaire, nuit, coupure du réseau, Storm Watch) pour voir chaque état du widget.

### Améliorations

 - **Coût de l'API Tesla** : le plugin compte ses appels payants (historiques, réglages du Powerwall) et les refuse au-delà d'un plafond mensuel réglable dans sa configuration (1 € par défaut). L'état en direct et les informations du site sont gratuits.
 - **Droits vérifiés à la connexion** : si Tesla n'accorde pas les droits *Energy* (non cochés dans l'application ou sur la page d'autorisation), la connexion est refusée avec un message qui l'explique, au lieu de réussir sans pouvoir lire le Powerwall.
 - **Plugin autonome** : le plugin Powerwall n'a plus besoin du plugin Tesla et ne touche plus à sa configuration. Chacun se connecte et rafraîchit ses propres jetons ; la clé publique déjà publiée par le plugin Tesla est réutilisée telle quelle, jamais remplacée.
 - **Jeton d'accès** rafraîchi automatiquement quelques minutes avant son expiration.
 - **Sécurité** : les actions de la page de configuration sont réservées aux administrateurs.

### Correctifs

 - **Page de l'équipement** : elle ne s'affichait plus (erreur PHP sur `getPowerwall`).
 - **Recherche des Powerwall** : elle ne plante plus quand on la relance, et ne propose plus de Powerwall fictif.
 - **Widget animé** : les pourcentages des échanges sont calculés dans toutes les situations (certaines affichaient « not implemented » ou des valeurs fausses), sans division par zéro quand la maison ne consomme rien. Le widget se met à jour dès que les valeurs changent, avec ses animations (il ne changeait qu'au rechargement de la page), plusieurs widgets sur la même page ne mélangent plus leurs animations, et le widget est plus léger (image de la maison chargée à part).

<a name="v0.0.1"></a>
# 1.0.0 (2023-02-10)

<img src="../images/powerwall_icon.png" alt="klaxon" width="150px"/> 

**Ceci est la première version **stable** publiée sur le market de Jeedom**

- **HOME**: Affichage de la puissance instantanée de la consommation
- **SOLAR**: Affichage des données de production solaire
- **GRID**: Affichage des données de consommation et revente d'électricité au réseau
- **POWERWALL**: Affichage des données de charge et décharge de la batterie 
- Possibilité d'afficher un mode image qui permet d'avoir une vue synthétique des échanges entre les différents éléments
- le curseur à gauche du powerwall indique le niveau de la batterie:
  - en rouge si inférieur à 20%
  - en jaune si compris entre 20% et 40%
  - en vert si supérieur à 40%
- les pastilles de couleurs indiquent le sens des flux (charge/decharge et achat/vente)
- Indication de la répartition des flux : 
   - Par exemple au niveau des panneaux solaires (SOLAR), le widget affiche le pourcentage qui est utilisé pour charger le powerwall et le pourcentage qui est utilisé pour la consommation de la maison.
   - Coté consommation, le widget affiche précisément la répartition de l'origine de électrons (SOLAR, POWERWALL et GRID)  

- les données de puissance des différentes sources sont disponibles comme Info sur l'équipement
- Au choix, l'acquisition des données peut se faire toutes les 5 minutes ou toutes les 30 minutes (cron5 et cron30)

<img src="../images/prod-decharge-achat.gif" alt="klaxon" width="100%" style='border-radius:5px'/> 


> Note
>
> Un grand merci à `Florent`, premier beta testeur, pour sa confiance.