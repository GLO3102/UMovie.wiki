Avec jQuery, ajouter un header pour toutes les requêtes est très simple avec `$.ajaxSetup`

Exemple:
```JavaScript
$.ajaxSetup({
    headers: { "Authorization": token }
});
```

Il est recommandé de storer le token dans un cookie. Utiliser [JQuery Cookie](https://github.com/carhartl/jquery-cookie/tree/v1.4.1) pour la gestion des cookies en JavaScript.

Exemple pour créer et sauvegarder un cookie avec une expiration de 60min.
```JavaScript
 var date = new Date();
 var minutes = 60;
 date.setTime(date.getTime() + (minutes * 60 * 1000));
 $.cookie('token', 'foo', { expires: date });
```

Exemple pour lire le cookie sauvegardé
```JavaScript
 var token = $.cookie('token');
```