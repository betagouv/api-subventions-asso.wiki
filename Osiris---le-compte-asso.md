C'est quoi Osiris et le compte asso ?

Osiris : Un outil utilisable uniquement par les services instructeurs dans le but d'équiper tout le pipe d'instruction d'un dossier, de la réception des pièces jusqu'aux évaluations un an après le projet, en passant par la validation ou refus et la mise en paiement via CHORUS.

Les données avant de parvenir aux instructeurs dans Osiris transitent par le compte asso.

Le Compte asso : est le front dédié aux associations pour déposer leurs demandes de financement. Osiris est la partie backoffice pour les instructeurs.

Ces deux outils sont portés par la DJEPVA et essentiellement ( quasi exclusivement ) utilisés par la DJEPVA.

## Les données du Compte Asso :
Côté compte asso on a qu'un seul type de fichiers en export, au format CSV.
Ces fichiers contiennent deux données essentielles pour faire des "jointures" : le numéro de dossier LCA ( identifiant du dossier dans le compte asso que l'on va retrouver dans les dossiers Osiris ), le numéro de SIRET qui identifie un établissement appartenant à une association ( parce que ce n'est pas l'association qui fait une demande mais l'un des établissements de l'association ).

On retrouve entre autres et pas toujours rempli (nous listons ici les données qui nous semblent pertinentes pour notre démarche):
* Le nom du dispositif de financement, et le sous-dispositif. 
* On sait si c'est une demande pluri-annuelle et du coup l'année ou le financement démarre et se finit.
* La date de création et la date de transmission de la demande au service instructeur.
* L'identifiant du créateur ( souvent une adresse mail ).
* Le service instructeur
* L'état du dossier dans le pipe de demande d'instruction et au delà
* Le CRF pour Compte Rendu Financier

## Les données de Osiris :
Les données Osiris sont exportées en trois fichiers. Les données de ces fichiers peuvent être liées ("jointure"). Dans le fichier actions on a le numéro LCA ( dans la colonne numéro de dossier compte asso ). On retrouve cette colonne dans le fichier dossiers. Dans actions et évaluations on retrouve une colonne numéro action osiris qui fait référence à la colonne du même nom dans le fichier actions.

### Partie dossiers
Un dossier représente une demande de subvention.

### Partie actions
Une demande de subvention est liée à la mise en place de une ou plusieurs actions ( par exemple deux recrutements, l'un puis l'autre ).

### Partie actions évaluation
Un an après une action, elle est évaluée.