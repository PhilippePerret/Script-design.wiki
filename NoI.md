# Notes d'implémentation

## Utilisation

**DERNIER NUMÉRO DE NOTE : 3**

* Prendre le dernier numéro de note pour composer la nouvelle,
* créer la nouvelle note comme un titre de niveau 3
* enregistrer la page puis cliquer sur le lien à côté du titre pour afficher l'URL.
* copier l'URL dans le code à l'endroit voulu

## Notes

### N0001

Si la lettre est déjà utilisée dans params.MapLetters (donc dans sectionMap), on passe à la suivante. De cette manière, on peut avoir des lettres qui sont d'ordinaire utilisées pour les commandes/menus de `Tabulator`.

### N0002

Avec le nouveau système d'évènement, la propriété `shiftKey` de `evt` n'est plus (pas ?) mise à `true` lorsque l'on fait des majuscules. Il faut donc vérifier de cette manière pour savoir si la touche est pressée. Mais on ne peut pas le faire systématiquement, car `shiftKey` est `true` avec les flèches, par exemple.

### N0003

`Tabulator.SectionMaps` est une `Map` qui mémorise les « cartes » de tous les éléments utilisés comme Tabulators. Elle permet de ne pas avoir à tout refaire chaque fois, et surtout de conserver des informations importantes, par exemple le gestionnaire de keyUp/Down utilisé avant l'activation d'un nouveau tabulator ou le tabulator précédent.

Les clés de cette `Tabulator.SectionMaps` sont les `ID` des DOMElements qui se comportent comme des Tabulators. Ce sont ces éléments qui ont été envoyés à la méthode `Tabulator.setupAsTabulator`.
Les valeurs sont les « sectionMap » définis la première fois que ces DOMElements sont envoyés. Ils contiennent notamment les lettres actives et la méthodes qu'elles doivent déclenchées.

En plus de ces lettres actives, la sectionMap possède les propriétés : 

```
objet_id               ID du DOMElement principal qui se comporte comme un Tabulator

previous_objet_id      ID du DOMElement précédent (en activité quand le DOMElement courant a
                       été activé.

iMaxLetter             L'index maximum de lettres. i.e. le nombre de lettres actives - 1.

previousWindowOnKeyUp  Le gestionnaire de keyUp avant l'activation du DOMElement courant

```
