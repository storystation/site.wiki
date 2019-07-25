## CONNEXION

| LOGO           |
| ----------     |
| CONNEXION      |
| mail/pseudo :  |
| mdp :          |
| CONNEXION      |
| Créer compte ? |

### Action : Utilisateur se connecte

- e-mail + mdp ?
- e-mail / pseudo + mdp ?

Site > Serveur > BDD

Réponse :
```
{
   "connexion" : "OK",
   "token" : token
}
```

### Action : Utilisateur crée un compte

| LOGO        |
| ----------  |
| INSCRIPTION |
| mail :      |
| pseudo :    |
| mdp :       |
| CONNEXION   |

- e-mail + mdp ?
- e-mail + pseudo + mdp ?

Site > Serveur > BDD

```
{
   "user" : {
      "id" : "id",
      "mail" : "email",
      "password" : "mdp",
      "token" : "token",
      "pseudo" : "pseudo"
   }
}
```

Réponse :
```
{
   "connexion" : "OK",
   "token" : token
}
```

## DASHBOARD

| LOGO                     |
| ----------               |
| Bonjour PSEUDO           |
|                          |
| Statistiques :           |
| Parties jouées : 2       |
| Taux de réussite : 70 %  |
| Temps passé : 2 h 34 min |
|                          |
|    NOUVELLE HISTOIRE     |

Site > Serveur > BDD

```
{
   "user" : {
      "id" : "id",
      "pseudo" : "pseudo",
      "games" : "4",
      "success_rate" : "INT"
   }
}
```

## NOUVELLE HISTOIRE

| LOGO                        |
| ----------                  |
| Nom perso : INPUT           |
|                             |
| Activation des modules :    |
|                             |
| Module1 oui/non (SWITCH)    |
| Module2 oui/non (SWITCH)    |
| (Non dispo pour daltoniens) |
| ...                         |
|                             |
|            JOUER            |

Site > Serveur > BDD  
Site > Serveur > Embed  
Embed > Serveur > Site  

A DEFINIR 

```
{
   "story" : {
      "id" : "id",
      "user_id" : "id",
      "character_name" : "nom",
      "module_1" : BOOL,
      "module_2" : BOOL,
      ...
   }
}
```

A DEFINIR : Voir > [Serveur > Spec story](https://github.com/storystation/server/wiki/Spec-story)

## MODULES ?
- distance ?
- mélange des couleurs ?