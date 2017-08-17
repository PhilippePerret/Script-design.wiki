# Notes d'implémentation

## Utilisation

**DERNIER NUMÉRO DE NOTE : 9**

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

### N0004

Ce qu'il faut comprendre, c'est que pour le moment au moins, les brins ne sont pas classables dans le panneau. Donc, les déplacer ne sert pas à les classer mais à : 

* les entrer ou les sortir d'un parent (lorsque le brin n'a pas de parent, si on le descend ou on le monte, il entre d'abord dans le brin qui le suit ou le précède),
* les faire changer de type en passer d'une liste à l'autre (c'est la raison pour laquelle tous les titres de types de brin sont affichés.

À l'avenir, on pourra imaginer que l'ordre des brins sera conservé.

### N0005

Le déplacement des brins dans le panneau des brins est un processus assez complexe puisqu'il permet :

* de définir le parent du brin déplacé,
* de définir le type du brin déplacé.

Les cas qui peuvent se produire sont les suivants :

```

FLECHE BAS + CMD

  => déplacement du brin vers le bas

  • 1. Le brin courant possède un parent
    + 1.1. On le fait sortir de son parent en le faisant passer sous son parent.
  • 2. Le brin courant ne possède pas de parent
    + 2.1 Le nœud suivant est un brin
      - 2.1.1 Le brin courant possède des enfants.
        => On le déplace après le brin suivant.
      - 2.1.2 Le brin courant ne possède pas d'enfants.
        => On le met comment enfant du brin suivant.
    + 2.2 Le nœud suivant est un titre de type
      => On passe le brin courant sous ce titre et on change son type de brin.
    + 2.3 Il n'y a pas de nœud suivant.
      => Rien à faire.

```

Et pour la flèche haut :

```
Flèche Haut + CMD

  => Déplacement du brin courant vers le haut.

  • 1. Le brin courant possède un parent
    => On le fait sortir de son parent en le plaçant AVANT son parent.
  • 2. Le brin courant ne possède pas de parent
    + 2.1 Il n'y a pas de nœud avant
      => On ne fait rien.
    + 2.2 Le nœud avant est un DIV de titre de type
      => On remonte le brin courant, qui passe donc dans le type précédent.
    + 2.3 Le nœud avant est un brin
      - 2.3.1 Le brin courant a des enfants
        => On le déplace avant le brin précédent
      - 2.3.2 Le brin courant n'a pas d'enfants
        => On le met dans les enfants du nœud précédent.

```

### N0006

**Principe de l'association des parags**

Ce principe concerne l'association des parags entre eux, en sachant qu'un parag ou que plusieurs parag d'un panneau peuvent être associés à un ou plusieurs parags d'un autre panneau. Par exemple, un parag du synopsis pourra être décomposé en plusieurs parags dans le scénier, et tous ces parags sont associés. Ou plus exactement, le parag du synopsis est associé avec chacun des parag du scénier (mais les parags du scénier ne sont pas associés entre eux).

Dans la suite, on appelle « parag seul » un parag qui est le seul parag d'un panneau donné envoyé à une certaine méthode (le panneau, bien sûr, peut contenir d'autre parag). Par exemple, dans l'exemple précédent avec le scénier, le parag du synopsis est un « parag seul ».

On appelle « parag non seul », au contraire, un parag qui appartient à une liste de plusieurs parags *du même panneau* envoyés à une certaine méthode.

Principe appliqué par la méthode `Relatives#associate` pour associer les parags

Pour rappel, cette méthode est la seule méthode responsable de l'association des parags. Elle reçoit une liste de parags qu'il faut associer entre eux.

Principe : **Tous les « parags seuls » sont associés avec tous les autres parags fournis.**

Cela sous-entend donc qu'aucun « parag non seul » ne peut être associé, ni avec les parags de son panneau fournis, ni avec les parags d'un autre panneau fournis.

### N0007

Forme de la donnée relatives enregistrée.

Pour que la donnée à enregistrer soit moins conséquente, on utilise des noms très réduit. À la base, la  donnée *relatives* d'un parag se présente ainsi :

```json

"<PARAG ID>": {"t": "<PAN 1 LETTRE>", "r":{ ... définition relatifs ... }}

```

> Noter que l'ID du parag est un `String` (JSON ne supporte pas les clés numérique.

> Le "t" correspond au panneau de parag en question ("t" comme "tableau").

> Le "r" correspond aux données des relatives proprement dites.

La valeur `r` a la forme :

```json

"r":{"<PAN 1 LETTRE>":[liste ID], "<PAN 1 LETTRE>":[liste ID], etc.}

```

Le PAN 1 LETTRE est défini dans PANNEAUX_DATA :

```js

Projet.PANNEAUX_DATA[panneau]     = 'la_lettre'
Projet.PANNEAUX_DATA['la_lettre'] = 'le_panneau'

```

### N0008

Ce qu'on appelle un « Panneau », dans Script-design, est bien plus qu'un simple panneau d'affichage. C'est un macro-élément permettant de développer le projet. Un synopsis est un panneau, un scénier est un panneau, le manuscrit est un panneau.

Ils s'appellent « Panneau » simplement parce que chacun de ces macro-éléments peut être affiché dans un panneau. Ce sont ses éléments qui sont affichés, des `Parags`, diminutif de `Paragraphe`. Cf. note N0009.

### N0009

Un « parag » est un élément de Panneau (cf. note N0008 ci-dessus). Il pourrait s'appeler « paragraphe » si c'était réellement un paragraphe. Mais en réalité, un `parag` est comme un paragraphe mais il peut comporter plusieurs retours-chariots, alors qu'un retour-chariot met fin à un paragraphe dans le monde réel du texte.