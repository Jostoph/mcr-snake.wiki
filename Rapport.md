# Chain of Responsibility Snake

## introduction
Nous avons choisi de réaliser un "snake like", le serpent sera composé de plusieurs éléments qui correspondront à des Handlers, la tête du serpent sera l'entrée de notre chaîne de responsabilité; lorsqu'un objet entre dans la tête du serpent il entre en même temps dans la chaîne de responsabilité. 


## choix d’implémentation

### interface Handler
Nous avons choisi de réaliser une interface Handler pour que le code soit plus facile à réalisé , ainsi toutes class implémentant cette interface est un Handler. 
## interface Eatable
Chaque objet pouvant être manger implémente cette interface, elle force ainsi les class qui l'implémente à posséder le minimum de fonction requis pour passer dans notre chaîne de responsabilité
