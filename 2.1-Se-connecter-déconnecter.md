##### <code>POST</code> /login

Cet appel est nécessaire pour obtenir un `access_token`. Ce token est nécessaire pour tous les appels subséquents au service.

###### Entrée (_body_)

Le `content-type` doit être absolument `application/x-www-form-urlencoded` (Type par défault d'un POST d'un formulaire)
```
email: String
password: String
```

###### Sortie
```JSON
{
    "email": "john.smith@mail.com",
    "name": "John Smith",
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiI1M2VjMWVhMmQ3N2FhZmU3N2Q4YzM3YjgiLCJleHAiOjE0MDg2NzI4ODI4ODV9.5wLLC8kqaQyPGWKAidYZpsMz5XJtwk2Np1KmYEusizY",
    "id": "53ec1ea2d7121fe77d8c37b8"
}
```

##### <code>GET</code> /logout
Vide la session et redirige vers `/login`