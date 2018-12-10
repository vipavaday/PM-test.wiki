# Phase de réflexion et d'analyse du problème

Afin de mener à bien ce projet pour lequel j'ai disposé de deux journées consécutives de travail, j'ai trouvé important de réaliser une maquette me permettant d'avoir une vision plus claire et plus tangible de l'objectif à atteindre à l'issue de ce projet, ainsi que de ma progression. Pour ce faire, j'ai utilisé l'outil Adobe XD ©, ce qui m'a permis de me représenter les principales interactions de l'utilisateur avec l'interface restant à implémenter.

[Lien vers la maquette Adobe XD](https://github.com/vipavaday/PM-test/tree/master/Mockups)

Afin de réaliser cette maquette, je me suis appuyé sur mes expériences passées de navigation sur le web en général, mais aussi sur l'interface proposé par [TheMovieDB](https://www.themoviedb.org/) qui est le site mettant à disposition l'API en entrée de mon application.

Une fois la maquette suffisamment avancée pour être exploitable, et bien que tous les écrans n'y aient pas été représentés, j'ai décidé de privilégier le développement afin de m'assurer la capacité d'implémenter les fonctionnalités clés en priorité plutôt que de designer l'application dans son intégralité et de manquer de temps pour l'implémentation.

J'ai alors rapidement parcouru la [documentation](https://www.themoviedb.org/documentation/api) disponible pour l'API à utiliser.

# Réponse aux besoins

* Application développée avec Angular 7 

* L'utilisateur peut rechercher une série ou un film et obtient les 10 premiers résultats correspondants

* Les résultats de recherche peuvent être filtrés par type de média (Film/Série TV) et par date (période)

* Dans les résultats de recherche s'affichent les informations principales concernant le contenu (date de parution, titre, durée, affiche)

* L'utilisateur peut accéder à plus d'informations à partir de la vue des résultats de recherche (réalisateur, note moyenne, principaux acteurs)

* L'utilisateur peut ajouter les contenus à sa liste de contenus à voir ou à sa liste de contenu déjà vus depuis les résultats de recherche (Icônes de part et d'autres du lien "More Infos"), ceux-ci sont stockés localement dans le localStorage


# Difficultés rencontrées

* J'ai mis un certain temps à me remémorer les différentes subtilités et spécificités du framework (je n'avais pas eu l'occasion d'utiliser cette technologie depuis un certain temps)

* J'ai probablement passé trop de temps sur la phase de maquettage par rapport au temps disponible

# Echecs

* J'aurais souhaité implémenter des tests unitaires en suivant une approche de type TDD mais j'ai du y renoncer faute de temps

* J'ai manqué de temps pour fiabiliser mes services correctement en termes de gestion des cas d'erreur

* Il reste encore quelques éléments qui viennent altérer la qualité de l'expérience utilisateur (interface partiellement responsive, conservation des résultats de recherche lorsque l'on revient en arrière à partir de la page de détail d'un contenu)