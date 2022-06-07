Bienvenue dans la documentation de l'API Data.Subvention ! 
Vous trouverez ici des explications sur le fonctionnement de l'API, vous trouverez également un guide d'intégration de l'API.

En cas de question sur l'API, n'hésitez pas à nous contacter à contact@datasubvention.beta.gouv.fr.

## Démarrage rapide de l'intégration

### Ce que vous devez savoir 

L'API est en cours de développement et son évolution est assez rapide. En principe nous ne faisons pas de modification bloquante pouvant rendre votre intégration obsolète. Néanmoins, les nouvelles fonctionnalités qui sortent régulièrement peuvent engendrer des effets de bord non désirés. Nous ne pouvons que vous encourager à vous tenir au courant des mises à jour.

L'API est une API HTTP accessible [ICI](https://api-subvention-asso-prod.osc-secnum-fr1.scalingo.io/).   
Vous pouvez également retrouver le Swagger [ICI](https://api-subvention-asso-prod.osc-secnum-fr1.scalingo.io/docs).   

Elle comprend une partie qui est accessible sans authentification qui contient :
- Des routes pour l'inscription, la connection, etc
- Des routes qui fournissent des données ouvertes (/open-data/xyz)

La seconde partie est accessible uniquement après authentification. Toutes les routes sont accessibles suite à une authentification sauf les routes dites "admin"; qui elles ne sont accessibles qu'aux administrateurs de la plateforme.   

À l'heure actuelle, l'API utilise exclusivement le format JSON pour ses entrées comme pour ses sorties. Plusieurs formats devraient être acceptés dans le futur (pas de date de prévu pour le moment).

Si vous développez votre intégration avec TypeScript, vous pouvez retrouver tous les types de retour [ICI](https://github.com/betagouv/api-subventions-asso/tree/PROD/packages/dto).

### Partie 1 : Inscription à la plateforme

Pour pouvoir utiliser l'API, vous devez disposer d'un compte utilisateur sur notre plateforme.
La plateforme étant dédiée principalement aux agents de l'État, vous devez avoir une adresse mail gouvernementale pour pouvoir vous inscrire.

Vous pouvez vous inscrire soit : 
- Via la plateforme : https://datasubvention.beta.gouv.fr/auth/signup
- Via l'API : [/auth/signup](https://api-subvention-asso-prod.osc-secnum-fr1.scalingo.io/docs/#/Authentification%20Controller/Signup)

Une fois inscrit, vous recevrez un mail pour activer votre compte.
Une fois votre compte actif, vous pourrez commencer à utiliser la plateforme.

### Partie 2 : Connexion à la plateforme

Pour le moment, l'api ne fait pas de distinction entre un utilisateur de la plateforme et un consommateur de l'api (une autre api, un logiciel, ext...).   
Vous devez donc vous connectez comme un utilisateur lambda pour avoirs accès à votre token d'authentification.

**`/!\ /!\ /!\ Un token d'authentification n'est valide que deux jours suivant la dernière requête à l'api /!\ /!\ /!\`**

Cette limitation est liée à la non-distinction entre un utilisateur lambda et une autre plateforme.   
Si vous consommez au moins une fois tous les deux jours l'api alors votre token ne devrais pas changer.

Lien vers la documentation : [/auth/login](https://api-subvention-asso-prod.osc-secnum-fr1.scalingo.io/docs/#/Authentification%20Controller/Login) 

À la connexion, l'api vous renvoie un token et une date d'expiration ([Voir ici](https://github.com/betagouv/api-subventions-asso/blob/PROD/packages/dto/auth/LoginDtoResponse.ts)). Ce token est votre token d'authentification.

Pour authentifier vos prochaines requêtes à l'api, vous devez passer ce token via l'une de ces possibilités : 
 - Un attribut token dans le body de votre requête
 - Un attribut token dans la query de votre requête
 - Un attribut x-access-token dans les headers de votre requête (Cette solution est la plus élégante)

### Partie 3 : Votre première requête

Pour l'exemple, nous allons récupérer les informations sur l'association MOUVEMENT ATD QUART MONDE (RNA: W751003066).


`
curl --location --request GET 'API_LINK/search/association/W751003066' --header 'x-access-token: TOKEN_AUTH'
`

Vous devriez recevoir une réponse au format :
```
{
   sucess: true,
   association: // Les données sur l'association
}
```

### Partie 4 : Comprendre le retour
Les données retournées dans via l'api ont un format qui permet d'identifier d'où viens la donnée et ça date de mises à jour.

Une donnée est représentée via le format :
```
interface ProviderValue<T=unknown> {
    provider: string,
    type: string,
    last_update: Date,
    value: T,
}
```

Si plusieurs sources peuvent fournir la même donnée, alors le format est une liste contenant des objets (au format précédent), pour vous donnée un peu plus de contexte, admettons que vous souhaitez retrouver l'adresse d'un établissement X.   
En interne de notre API nous allons demander à plusieurs fournisseurs (Autres APIs ou donnée RAW qui sont stockées chez nous).

Chaque fournisseur va nous transmettre une donnée, une fois que tous les fournisseurs nous auront répondu, nous allons créer un tableau contenant toutes les données.   
Le tableau sera ordonné d'abord par un indice de confiance que nous lui avons attribué, si deux données ont un score de confiance équivalent, elles seront alors ordonnées par date de mises à jour.

Donc pour l'exemple, voici à quoi pourrait ressembler l'attribue adresse retournée par notre api :

```
adresse : [
    {
        value: {
            numero: 5,
            type_voie: "RUE,
            voie: "du monde ",
            code_postal: 66666,
            commune: "Aillieur",
        },
        provider: "BASE RNA <Via API ASSO>"
        last_update: 2022-01-01,
        type: "object"
    },
    {
    value: {
            voie: "5 rue du monde",
            code_postal: 66666,
            commune: "Aillieur",
        },
        provider: "BASE SIREN <Via API ASSO>"
        last_update: 2021-01-01,
        type: "object"
    },
    ...
]

```


### Partie 5 : Temps de réponse, limite et disponibilité du service

Le temps de réponse de notre service dépend malheureusement de la rapidité d'autre APIs, nous ne pouvons pas garantir un temps de réponses.
Nous avons néanmoins mis en place un système de cache, qui permet de limiter (une fois la mise en cache effectuée), la latence de réponses.

Il n'y a pour le moment aucune limite, le service étant installée sur un système cloud permettant de scaler les performances en fonction des besoins, le seul limite technique est la capacité à notre MongoDB de répondre rapidement. Néanmoins, si vous prévoyez de fortement consommée notre APIs, n'hésitez pas à nous contacter pour que l'on puisse ensemble établir un plan d'action.

Le service est disponible 24H/24H et 7J/7J
