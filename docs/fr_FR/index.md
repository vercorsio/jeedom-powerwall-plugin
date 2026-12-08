Introduction
===
Bienvenue sur la page de documentation du plugin Powerwall Tesla de Jeedom ! 

Avec ce plugin l'utilisateur peut accéder à son Powerwall Tesla et intéragir avec les données remontées par l'API proposée par Tesla.

# Installation et connexion {#installation}

> Tesla réserve désormais l'accès aux données de vos produits à son API officielle, la **Fleet API**. Comme pour le plugin Tesla, il faut utiliser vos propres clés : celles d'une "application" que vous créez sur le site développeur de Tesla.

La connexion se fait en deux étapes : avoir une application Fleet API qui donne accès aux produits Energy, puis connecter le plugin avec les clés de cette application. La page de configuration du plugin sur votre Jeedom vous guide et vous donne les informations propres à votre installation.

Après avoir téléchargé le plugin depuis le market, activez-le en cliquant sur "Activer" :

<img src="../images/powerwall-plugin-activation.png" width="100%" style='border-radius:5px'/>

## 1. Une application Fleet API {#application}

### Vous utilisez déjà le plugin Tesla {#avec-plugin-tesla}

Réutilisez l'application que vous avez créée pour le plugin Tesla : un seul compte développeur, une seule application, et le même domaine. Sur [developer.tesla.com](https://developer.tesla.com/fr_FR/dashboard), modifiez votre application :

 - dans **URI de redirection autorisé(s)**, ajoutez `https://<votre domaine>/plugins/powerwall/redirect/` (par exemple `https://monjeedom.freeboxos.fr/plugins/powerwall/redirect/`). L'URI `https://jeedomteslaplugin.firebaseapp.com/redirect/` déjà déclarée pour le plugin Tesla sert aussi au mode manuel du plugin Powerwall ;
 - dans **API et champs d'application**, cochez en plus *Informations sur les produits Energy* et *Commandes des produits Energy*.

> Tesla compare les URI caractère par caractère : n'oubliez pas le `/` final. Après une modification, Tesla peut mettre quelques minutes à la prendre en compte.
>
> Ajouter des champs d'application ne déconnecte pas le plugin Tesla.

### Vous n'utilisez pas le plugin Tesla {#sans-plugin-tesla}

Créez une application en suivant [la documentation du plugin Tesla](https://vercorsio.github.io/jeedom-tesla-plugin/fr_FR/#creer-application), avec ces différences :

 - **URI de redirection autorisé(s)** : `https://<votre domaine>/plugins/powerwall/redirect/` (mode automatique) et `https://jeedomteslaplugin.firebaseapp.com/redirect/` (mode manuel, en secours) ;
 - **API et champs d'application** : cochez au moins *Informations de profil*, *Informations sur les produits Energy* et *Commandes des produits Energy*. Les champs des véhicules sont inutiles au plugin Powerwall (cochez-les si vous pensez utiliser un jour le plugin Tesla).

> Ces données restent en **local** sur votre serveur Jeedom. En aucun cas elles ne sont transmises à des tiers.

## 2. Connecter le plugin {#connecter-plugin}

La page de configuration du plugin vous guide pas à pas.

**Renseigner les clés.** Renseignez le `Client ID`, le `Client Secret`, l'`URL d'origine autorisé` (le domaine de votre Jeedom) et la `Région` de votre application. Si le plugin Tesla est configuré sur votre Jeedom, le bouton **Reprendre les réglages du plugin Tesla** les recopie pour vous : rien n'est modifié dans le plugin Tesla.

> Ces trois données ne doivent en aucun cas être transmises à un tiers.

**Vérifications.** En cliquant sur "SUIVANT", le plugin vérifie :

 - la **clé publique** de votre domaine, que Tesla lit pour enregistrer votre application. Si le plugin Tesla en a déjà publié une, le plugin Powerwall la réutilise telle quelle : elle n'est jamais remplacée. Sinon, le plugin en crée une ;
 - qu'elle est **accessible depuis le réseau** ;
 - les **champs d'application** de votre application : les champs *Energy* doivent être présents ;
 - l'**enregistrement** de votre application auprès de Tesla.

**Choisir le mode de récupération du code.** Le menu **Récupération du code** propose deux modes, et affiche l'URI de redirection à déclarer chez Tesla pour le mode choisi :

 - **Automatique** : Tesla renvoie vers votre Jeedom, qui récupère le code d'authentification et termine la connexion. Il n'y a rien à copier ;
 - **Manuelle** : une page dédiée affiche le code, que vous copiez dans le plugin.

> Le mode automatique nécessite que votre Jeedom soit joignable depuis votre navigateur à l'adresse `https://<votre domaine>/plugins/powerwall/redirect/`. Si votre reverse proxy n'expose que `/.well-known/`, ou si le domaine déclaré n'est pas celui de votre Jeedom, utilisez le mode manuel.

**Autoriser le plugin.** Le bouton **Connecter mon compte Tesla** (mode automatique) ou **Récupération du code** (mode manuel) vous amène sur le site auth.tesla.com, où vous vous identifiez sur votre compte Tesla. Accordez l'accès à vos informations de profil et à vos produits Energy.

 - **En mode automatique**, Tesla renvoie vers votre Jeedom, qui affiche "Connexion réussie". Fermez cet onglet : la page de configuration du plugin se met à jour toute seule.
 - **En mode manuel**, copiez le code affiché (il est à usage unique), collez-le dans le champ `Code` puis cliquez sur "Connecter mon compte Tesla".

Le plugin obtient alors deux jetons :

 - le **jeton d'accès**, utilisé dans les échanges avec les serveurs Tesla. Il est valide 8 heures ;
 - le **jeton de rafraîchissement**, qui permet au plugin de remplacer automatiquement le jeton d'accès quelques minutes avant qu'il expire.

> **Notes**
>
>  - Le plugin Powerwall **ne nécessite pas** les identifiants de votre compte Tesla. Ne les transmettez à personne.
>  - Le plugin Powerwall et le plugin Tesla se connectent chacun de leur côté : chacun garde et rafraîchit ses propres jetons. Le plugin Powerwall fonctionne aussi sans le plugin Tesla.
>  - Votre application apparaît dans la liste des **Applications tierces** de votre compte Tesla. La supprimer retire l'accès au plugin Powerwall, et au plugin Tesla s'il utilise la même application.

## Déconnexion

Une fois connecté, le plugin affiche un bouton de déconnexion. Il efface les jetons du plugin Powerwall, qui n'est alors plus fonctionnel. Le plugin Tesla, s'il est installé, reste connecté. Pour vous reconnecter, il faudra à nouveau [connecter le plugin](#connecter-plugin).

# Configuration

Les données sont collectées toutes les 5 minutes ou toutes les 30 minutes, au choix, dans la configuration du plugin :

 - pour une collecte toutes les 5 minutes : décocher `cron30` et cocher `cron5` ;
 - pour une collecte toutes les 30 minutes : décocher `cron5` et cocher `cron30`.

## Mode simulation {#simulation}

Pour découvrir le plugin sans Powerwall, cochez **Mode simulation** dans sa configuration : le plugin n'appelle plus Tesla et affiche les exemples de la documentation de Tesla. La recherche des Powerwall trouve alors le site « My Home », même sans connexion au compte Tesla. Décochez-le pour lire votre Powerwall.

La liste **Situation simulée** choisit les flux d'énergie renvoyés : l'exemple de Tesla (le solaire et le réseau chargent la batterie), l'export du surplus solaire, la nuit sur batterie, une coupure du réseau ou une alerte Storm Watch en cours. Après un changement, cliquez sur le bouton de rafraîchissement du widget.

## Coût de l'API Tesla {#cout-api}

Tesla facture l'usage de son API au compte Tesla, pour toutes les applications et tous les plugins qui l'utilisent. L'état en direct du Powerwall et les informations du site sont **gratuits** : la collecte toutes les 5 minutes ne coûte rien. Les historiques et les réglages du Powerwall sont **payants**.

Le plugin compte ses propres appels payants et affiche leur coût estimé du mois dans sa configuration. Quand ce coût atteint le **plafond mensuel** (1 € par défaut, 0 pour n'autoriser aucun appel payant), le plugin refuse ses appels payants jusqu'au mois suivant. Le plugin Tesla a son propre plafond : chacun ne voit que ses appels. Ce que Tesla facture vraiment se lit, et se limite, sur [developer.tesla.com](https://developer.tesla.com/dashboard).

Ajouter un powerwall
==

La configuration du plugin Powerwall est accessible à partir du menu:

`Plugin > Energie > Tesla Powerwall`

<img src="../images/powerwall-plugin-menu.png" width="100%" style='border-radius:5px'/> 

Une fois connecté au compte Tesla, les Powerwalls non encore ajoutés dans Jeedom seront visibles après avoir cliqué sur `Découverte`. 

Pour créer l'équipement et les commandes associées, il faut cliquer sur `Ajouter` :

<img src="../images/powerwall-plugin-discover.png" width="100%" style='border-radius:5px'/>


Configuration d'un powerwall
==

En cliquant sur l'icone du Powerwall, on accède à son panneau de configuration, où on trouve :
 - `Nom du Powerwall` : Pour le renommer éventuellement.
 - `Objet parent` : Pour l'associer à un objet parent.
 - `Activer` et `Visible` : Pour l'activer et le rendre visible sur le dashboard de son objet parent.
 - `Identification` : Son numéro d'identification du Powerwall (lecture seule)
 - `Mode image` : Case à cocher si on souhaite afficher un widget *image* qui propose une vue synthétique des échanges d'électrons entre les différents éléments de l'installation électrique : 
     - `HOME` : la puissance instantanée de la consommation (en Watt) de la maison 
     - `SOLAR` : les panneaux solaires et leur puissance de production (en Watt)
     - `GRID` : le réseau auquel on achète et/ou vend de l'électricité
     - `POWERWALL` : la batterie Tesla qui stocke l'énérgie produite et/ou achetée.

<img src="../images/powerwall-plugin-equipment.png" width="100%" style='border-radius:5px'/> 


Widget
==
Le widget en mode image donne une idée très précise des différents flux d'électrons. Le sens de la pastille indique si la batterie se charge ou se décharge, si les panneaux solaires produisent et si l'installation vend ou achète de l'électricité au réseau.

Sous chaque élément, les pourcentages indiquent d'où vient son énergie ou où elle va, dans la couleur de l'autre élément (jaune pour le solaire, orange pour la maison, vert pour la batterie, bleu pour le réseau). Tesla ne donne que la puissance de chaque élément : le plugin en déduit les échanges dans l'ordre du Powerwall. Le solaire alimente d'abord la maison, puis la batterie, puis le réseau ; la batterie alimente la maison, puis le réseau ; le réseau alimente la maison, puis la batterie. Les échanges de moins de 10 W ne sont pas affichés.

*HOME* est toute la consommation de la maison, y compris la charge d'une voiture électrique branchée chez vous : Tesla ne donne pas la part de la voiture.

Le widget montre aussi :

 - la **réserve de secours**, par un trait orange sur la jauge de la batterie ;
 - une **coupure du réseau**, en rouge sous *GRID* ;
 - **Storm Watch** en haut à gauche : en grisé quand la surveillance des orages est activée, allumé quand une alerte est en cours.

Sur l'application mobile, le widget est le même que sur le dashboard.

<img src="../images/prod-decharge-achat.gif" width="100%" style='border-radius:5px'/> 

Par défaut les données des puissances collectées sont historisées. Un clic sur la valeur depuis le widget (mode image ou non) permet de visualiser les différents graphes :

<img src="../images/powerwall-plugin-graph.png" width="100%" style='border-radius:5px'/> 

Commandes
==

<img src="../images/powerwall-plugin-commands.png" width="100%" style='border-radius:5px'/> 

Pilotage du Powerwall {#pilotage}
--

Ces commandes action changent les réglages du Powerwall, comme dans l'application Tesla. Après chaque commande, le plugin relit les réglages du site et met à jour les commandes info correspondantes.

| Commande action | Effet | Commande info |
| --- | --- | --- |
| `Régler la réserve` | réserve de secours, de 0 à 100 % | `Backup Reserve` |
| `Changer de mode` | `Autoconsommation` ou `Optimisation tarifaire` | `Mode` |
| `Storm Watch On` / `Off` | surveillance des orages | `Storm Watch` |
| `Changer la règle d'export` | export vers le réseau : `Solaire et batterie`, `Solaire uniquement` ou `Aucune` | `Export Rule` |
| `Charge réseau On` / `Off` | charge de la batterie depuis le réseau | `Grid Charging` |

Ces commandes sont **payantes** : chacune compte dans le [coût de l'API Tesla](#cout-api) du plugin, et elles sont refusées quand le plafond mensuel est atteint. Elles demandent le droit *Commandes du produit Energy* de votre application Tesla. En [mode simulation](#simulation), elles ne changent que les réglages simulés.



Enjoy !!

:) 