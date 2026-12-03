# Histoire

Le patron de conception <u>**visiteur**</u> fut appelé pour la première fois dans un livre du nom de [***Design Patterns: Elements of Reusable Object-Oriented Software***](https://en.wikipedia.org/wiki/Design_Patterns) et coécrit en 1994 par quatre informaticiens. [*Erich GAMMA*](https://en.wikipedia.org/wiki/Erich_Gamma) qui est connu pour être un des initiateurs des tests units java, JUnit et de l’environnement de développement intégré, Eclipse. [*Richard HELM*](https://en.wikipedia.org/wiki/Richard_Helm) reconnu pour ses connaissances en développement orienté objet. [*Ralph E. JOHNSON*](https://en.wikipedia.org/wiki/John_Vlissides) qui fut professeur à l'*Université de l'Illinois à Urbana-Champaign*. Et [*John VLISSIDES*](https://en.wikipedia.org/wiki/John_Vlissides) qui fut maître de nombreuses conférences et a écrit de nombreux livres et magazines sur la programmation orienté objet avant de mourir à l'âge de 44 ans en 2005.  
Ce livre est divisé en deux parties, la première est une exposition d’expérience vécue et de conseil donnés par les auteurs suivant leurs expériences personnelles, la deuxième, elle, nous donne 23 patrons de conceptions, dont celui qui nous intéresse ici <u>**Visiteur**</u>, qui contiennent tous la problématique avant leur utilisation, comment ils fonctionnent, les solutions qu'ils vont régler et ce qu'ils apportent dans un projet.

# **Définition**

le visiteur est un patron de conception de type comportemental qui parcourt des structures (ici des ensembles d'objets) ayant à la base la ou les mêmes opérations mais avec des comportements différents pour chaque classe. Il regroupe ces comportements dans une seule classe pour faciliter leur utilisation, lecture et permettre de ne pas avoir à modifier les classes d'origine.

# Raisons nous amenant à utiliser **Visiteur**

Le patron de conception <u>**visiteur**</u> est utilisé par les informaticiens pour résoudre certaines problématiques de développement :
* La modification d'une hiérarchie entière pour l'ajout d'une seule opération
* Devoir créer une méthode du même type dans plusieurs classes mais qui va agir différemment selon ces dernières, il y aura en plus à les créer dans chacune de ces classes, ce qui est long et peu intuitif, par exemple, avoir plusieurs classes de figures différentes (triangle, rectangle, cercle) qui ont une façon différente d'être exportées en XML, la méthode sera donc aussi différente
* La recherche de la bonne classe sans utiliser de parcours qui peut être très long et coûteux en place et très peu intuitif, par exemple un parcours d'une liste d'objets d'une classe et vérifier à quelle classe ils appartiennent (remplis d'une série de "if" avec des "instanceof")
* La création de méthodes intrusives dans certaines classes où elle n'est pas intuitive à l'intérieur, par exemple, vouloir exporter en XML dans une classe Rectangle ayant seulement des méthodes pour calculer l'aire, le périmètre...

# Solutions que nous apporte **Visiteur**

