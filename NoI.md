# Notes d'implémentation

## Utilisation

**DERNIER NUMÉRO DE NOTE : 2**

* Prendre le dernier numéro de note pour composer la nouvelle,
* créer la nouvelle note comme un titre de niveau 3
* enregistrer la page puis cliquer sur le lien à côté du titre pour afficher l'URL.
* copier l'URL dans le code à l'endroit voulu

## Notes

### N0001

Si la lettre est déjà utilisée dans params.MapLetters (donc dans sectionMap), on passe à la suivante. De cette manière, on peut avoir des lettres qui sont d'ordinaire utilisées pour les commandes/menus de `Tabulator`.

### N0002

Avec le nouveau système d'évènement, la propriété `shiftKey` de `evt` n'est plus (pas ?) mise à `true` lorsque l'on fait des majuscules. Il faut donc vérifier de cette manière pour savoir si la touche est pressée. Mais on ne peut pas le faire systématiquement, car `shiftKey` est `true` avec les flèches, par exemple.