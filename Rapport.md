# Chain of Responsibility Snake
Étude d'un modèle - cours Modèle de conception réutilisable

> Fournier Robin, Gabrielli Alexandre, Mbassi Vladimir, Póvoa Tiago,  Rouff Soit Rueff Christoph 

## Introduction
Nous avons choisi de réaliser un "snake like", le serpent sera composé de plusieurs éléments qui correspondront à des Handlers, la tête du serpent sera l'entrée de notre chaîne de responsabilité; lorsqu'un objet entre dans la tête du serpent il entre en même temps dans la chaîne de responsabilité. 

## Rappel du modèle
La chaîne de responsabilité est un modèle comportementale. Il laisse passer des requêtes au travers de Handlers. Chaque maillon de la chaîne est responsable de décider si refuser la requête ou la transmettre plus loin.

## Choix d’implémentation

### Interface DoubleLinkedHandler
Nous avons choisi de réaliser une interface Handler pour que le code soit plus facile à réalisé , ainsi toutes class implémentant cette interface est un Handler. 

Puis, afin de limiter la duplication de code, nous avons implémenté une base class SnakeSegment. Tous les types de segments tel que head, tail, et les segments qui gèrent les couleurs héritent de ça.

### Interface Request
Une requête est une interface de ce qui peut être passé par la chaîne. Dans notre modèle, elle peut être consommé par le handler correspondant, ou passé à la suite.

### Class Food
Chaque objet pouvant être mangé est une food. Elle est composée d'un handler (qui sera utilisé dans la chaîne si mangé), et d'une coordinate pour la positionner sur le terrain.

### Déplacements
Afin de gérer les mouvements du snake, nous avons une liste de positions dans le SnakeManager. Dans l'ordre, chaque position correspond à un noeud. De manière générale, on peut imaginer cette liste comme l'historique de où s'est trouvé la tête à un instant donné.

Si on désire ajouter ou supprimer des noeuds, on va ajouter (devant) une nouvelle coordonnée ou retirer la finale.

## Problèmes rencontrés
Séparer correctement le modèle de l'affichage. Affichage en Swing.

## Conclusion
todo