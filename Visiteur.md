# Histoire

Le patron de conception <u>**visiteur**</u> fut appelé pour la première fois dans un livre du nom de [***Design Patterns: Elements of Reusable Object-Oriented Software***](https://en.wikipedia.org/wiki/Design_Patterns) et coécrit en 1994 par quatre informaticiens. [*Erich GAMMA*](https://en.wikipedia.org/wiki/Erich_Gamma) qui est connu pour être un des initiateurs des tests units java, JUnit et de l’environnement de développement intégré, Eclipse. [*Richard HELM*](https://en.wikipedia.org/wiki/Richard_Helm) reconnu pour ses connaissances en développement orienté objet. [*Ralph E. JOHNSON*](https://en.wikipedia.org/wiki/John_Vlissides) qui fut professeur à l'*Université de l'Illinois à Urbana-Champaign*. Et [*John VLISSIDES*](https://en.wikipedia.org/wiki/John_Vlissides) qui fut maître de nombreuses conférences et a écrit de nombreux livres et magazines sur la programmation orienté objet avant de mourir à l'âge de 44 ans en 2005.  
Ce livre est divisé en deux parties, la première est une exposition d’expérience vécue et de conseil donnés par les auteurs suivant leurs expériences personnelles, la deuxième, elle, nous donne 23 patrons de conceptions, dont celui qui nous intéresse ici <u>**visiteur**</u>, qui contiennent tous le problématique avant leur utilisation, comment ils fonctionnent, les solutions qu'ils vont régler et ce qu'ils apportent dans un projet.


# Raisons nous amenant à utiliser **Visiteur**

Le patron de conception <u>**visiteur**</u> est utilisé par les informaticiens pour résoudre certaines problématiques de développement :
* La modification d'une hiérarchie entière pour l'ajout d'une seule opération, 
* La création de méthode répéter pour différentes classes avec différents attributs, par exemple, 
* La recherche de la bonne classe sans utiliser de parcours qui peut être très long et coûteux en place et très peu intuitif, par exemple, 
* La création de méthode intrusive dans certaine classe où la méthode n'est pas intuitive, par exemple, 

# Solutions que nous apporte **Visiteur**

