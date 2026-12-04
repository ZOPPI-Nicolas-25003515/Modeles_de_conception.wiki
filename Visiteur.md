# **Définition**

Le <u>**visiteur**</u> est un patron de conception de type comportemental qui parcourt des structures (ici des ensembles d'objets) ayant à la base la ou les mêmes opérations mais avec des comportements différents pour chaque classe. Il regroupe ces comportements dans une seule classe pour faciliter leur utilisation, lecture et permettre de ne pas avoir à modifier les classes d'origine.

# Histoire

Le patron de conception <u>**visiteur**</u> fut appelé pour la première fois dans un livre du nom de [***Design Patterns: Elements of Reusable Object-Oriented Software***](https://en.wikipedia.org/wiki/Design_Patterns) et coécrit en 1994 par quatre informaticiens. [*Erich GAMMA*](https://en.wikipedia.org/wiki/Erich_Gamma) qui est connu pour être un des initiateurs des tests unitaires Java, JUnit et de l’environnement de développement intégré, Eclipse. [*Richard HELM*](https://en.wikipedia.org/wiki/Richard_Helm) reconnu pour ses connaissances en développement orienté objet. [*Ralph E. JOHNSON*](https://en.wikipedia.org/wiki/Ralph_Johnson_(computer_scientist)) qui fut professeur à l'*Université de l'Illinois à Urbana-Champaign*. Et [*John VLISSIDES*](https://en.wikipedia.org/wiki/John_Vlissides) qui fut maître de nombreuses conférences et a écrit de nombreux livres et magazines sur la programmation orientée objet avant de mourir à l'âge de 44 ans en 2005.  
Ce livre est divisé en deux parties, la première est une exposition d’expérience vécues et de conseils par les auteurs suivant leurs expériences personnelles, la deuxième, elle, nous donne 23 patrons de conception, dont celui qui nous intéresse ici <u>**Visiteur**</u>, qui contiennent tous la problématique avant leur utilisation, comment ils fonctionnent, les solutions qu'ils vont régler et ce qu'ils apportent dans un projet.

# Raisons nous amenant à utiliser **Visiteur**

Le patron de conception <u>**visiteur**</u> est utilisé par les informaticiens pour résoudre certaines problématiques de développement :
* La modification d'une hiérarchie entière pour l'ajout d'une seule opération
* Devoir créer une méthode du même type dans plusieurs classes mais qui va agir différemment selon ces dernières, il y aura en plus à les créer dans chacune de ces classes, ce qui est long et peu intuitif, par exemple, avoir plusieurs classes de figures différentes (triangle, rectangle, cercle) qui ont une façon différente d'être exportées en XML, la méthode sera donc aussi différente
* La recherche de la bonne classe sans utiliser de parcours qui peut être très long et coûteux en place et très peu intuitif, par exemple un parcours d'une liste d'objets d'une classe et vérifier à quelle classe ils appartiennent (remplis d'une série de "if" avec des "instanceof")
* La création de méthodes intrusives dans certaines classes où elle n'est pas intuitive à l'intérieur, par exemple, vouloir exporter en XML dans une classe Rectangle ayant seulement des méthodes pour calculer l'aire, le périmètre...

# Solutions que nous apporte le **Visiteur**

Le patron de conception <u>**visiteur**</u> permet donc de n'avoir des méthodes communes avec différents attributs en une seule et même classe mais ne simplifie pas la façon de les trouver.

## Double répartition (Double dispatch)

Pour gérer ce problème, <u>**visiteur**</u> utilise la technique de **Double Répartition**. Cette méthode consiste à ajouter une méthode a toutes les classes qui appellera leurs méthodes dans le visiteur 

![Diagramme de classe pour présenter **Visiteur](https://github.com/ZOPPI-Nicolas-25003515/Modeles_de_conception/blob/main/Diagram.png)

L’interface *Element* contient le "accept()" des classes ayant l’opération qui donc, implémentent et doivent donc de même implémenter la méthode "accept()", résultant à appeler "visit()" de Visitor en se mettant soi-même en paramètre directement.

```java

public interface Element {
   void accept(Visitor v);
}

```

Les **ConcreteElement** qui vont implémenter *Element* et donc vont appeler "visit()" dans la méthode "accept()".

```java

//Exemple de ConcreteElements

public class City {
    // ...
    public void accept(Visitor v) {
        v.visit(this);
    }
    // ...
}

public class Industry {
    // ...
    public void accept(Visitor v) {
        v.visit(this);
    }
    // ...
}

```

L’interface *Visitor* : contient la totalité des méthodes "visit()", une donc pour chaque classe implémentant *Element*.

```java

public interface Visitor<R> {
   public R visitCity(City C);
   public R visitIndustry(Industry I);
}

```

Le (ou les) **ConcreteVisitor(s)** qui implémentent l’interface *Visitor*. Ce qui implique que chaque **ConcreteVisitor** devant implémenter toutes les méthodes que *Visitor* a, donc des versions différentes d’une même méthode pour chaque.

```java

public class ConcreteVisitor implements Visitor {

   public void visitCity(City c) {
   // ...
   }

   public void visitIndustry(Industry I) {
   // ...
   }

}

```

Et enfin Client, qui lui va utiliser ce patron (donc en instanciant ces classes), **Main** joue souvent ce rôle dans des petits projets.

```java

for (Element e : graph) {
    e.accept(exportVisitor);
}

```


# Pour résumer

Le client va donc instancier un *Visitor* et va l’utiliser dans "accept()" qui a comme paramètre le *Visitor* instancié et consiste à appeler la méthode du *Visitor* correspondante selon l'*Element*, le bon **ConcreteVisitor** sera trouvé automatiquement et utilisé grâce au polymorphisme, nous pouvons aussi noter la possible option de faire des types de renvoi génériques dans les méthodes de l’interface *Visitor* pour pouvoir permettre aux méthodes qui seront implémentées de pouvoir renvoyer des types différents.

Il est donc utile pour :
* Pouvoir traiter plusieurs objets de classes différentes pour une même opération.
* Permettre une meilleure spécialisation des classes dans un même type d’opération.
* Appliquer une opération dans certaines classes mais est moins pertinentes dans d’autres et nécessite d’être modifiée.

## Avantages

* Une nouvelle méthode peut être créée fonctionnant sur un grand nombre de classes sans les modifier directement.
* On pourra avoir une version différente de l’opération dans la même classe, ce qui est aussi pratique pour la lecture du code.
* Le <u>**visiteur**</u> est capable de manier un grand nombre de types d’objet différents.

## Inconvénients

* À chaque création ou suppression d’une classe concernée par le <u>**visiteur**</u> il faudra modifier tous les <u>**visiteurs**</u> correspondant.
* Il y aura des problèmes d’accès aux attributs ou méthodes privées si ces derniers sont nécessaires d’être utilisés.

# Sources 

**_L'intégralité des informations ci-dessus sont tirées des sources mentionées ici :_**

- https://refactoring.guru/fr/design-patterns/visitor
- https://perso.liris.cnrs.fr/laetitia.matignon/index/ISI32018/cours2PatternToPrint.pdf