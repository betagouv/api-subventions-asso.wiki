L'API Asso est portée par la DJEPVA, elle a pour objet de partager toutes les infos administratives d'une association.
Elle est nourrie par les données issues de la base de données SIRET de l'INSEE et de la base de données RNA.

L'API Asso permet de faire une jointure entre les deux bases et donc lier un RNA à un SIRET. Cette information est incomplète dans les deux bases RNA et SIRET.

Comment la jointure pour une fiche association est construite :
1. Dans la base de données RNA il peut y avoir un SIREN ou non.
2. Dans la base SIREN il peut y avoir un RNA ou non.
3. Si dans la fiche RNA il y a un numéro de SIREN alors le couple RNA SIREN est sauvegardé.
4. Sinon, je regarde dans toutes les fiches SIREN si le numéro de RNA apparaît.
5. Si on trouve une fiche SIREN avec le numéro RNA recherché, alors le couple RNA SIREN est sauvegardé.
6. Sinon, on part du principe que l'association n'a pas de SIREN.

Fraîcheur des données :
- RNA : récupération des données 2 fois par jours pour les nouvelles associations et 1 fois par mois pour les données de mises à jour d'une association ( ces données ne sont pas remontées dans l'export journalier )
- BASE SIRET : récupération des données 1 fois par semaine


