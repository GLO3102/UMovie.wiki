##### <code>POST</code> /signup

Cet appel permet l'ajout d'un nouvel utilisateur unique dans la base de données.

###### Entrée (_body_)

Le `content-type` doit être absolument `application/x-www-form-urlencoded` (Type par défault d'un POST d'un formulaire)
```
name: String
email: String
password: String
```

###### Sortie
```JSON
{
    "email": "john.smith@mail.com",
    "name": "John Smith",
    "id": "53ec1ea2d7121fe77d8c37b8"
}
```

L'`id` est l'identifiant unique de l'utilisateur.