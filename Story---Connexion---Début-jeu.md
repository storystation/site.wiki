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
   "connexion" : "OK"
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
      "email" : "email",
      "mdp" : "mdp",
      "token" : "token",
      "pseudo" : "pseudo"
   }
}
```

Réponse :
```
{
   "connexion" : "OK"
}
```

## DASHBOARD

| LOGO               |
| ----------         |
| Bonjour X          |
| Refaire histoire ? |
| - Histoire 1       |
| - Histoire 2       |
| - Histoire 3       |
| NOUVELLE HISTOIRE  |

```
{
   "user" : {
      "id" : "id",
      "pseudo" : "pseudo"
   },
   "story" : {
      "id" : "id",
      "user_id" : "pseudo",
      "status" : "status",
   },
   {
      "id" : "id",
      "user_id" : "pseudo",
      "status" : "status",
   }, ...
}
```

## NOUVELLE HISTOIRE

distance
mélange des couleurs