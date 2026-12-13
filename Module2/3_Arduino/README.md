# Module 2 — Amélioration du jeu de course

---

## Description de l'exercice

Pour ce module, je n'ai pas eu le temps de développer un nouveau concept. J'ai donc décidé de reprendre mon jeu de course du module précédent afin de l'améliorer et d'explorer une autre façon de le programmer.

Cette fois, j'ai retranscrit mon projet en C++ avec Arduino, en utilisant l'environnement de développement que j'avais à ma disposition. Le principe du jeu reste le même : trois couleurs (vert, bleu et violet) s'affrontent sur l'anneau lumineux de la Circuit Playground Express, et le joueur doit choisir son participant avant le départ.

## Ce que j'ai réalisé

J'ai repris la logique de mon premier jeu, mais j'ai réorganisé et enrichi le programme en C++.

J'ai notamment ajouté un compte à rebours lumineux et sonore avant le début de la course, ainsi que de nouvelles animations pour rendre les victoires et les défaites plus intéressantes.

J'ai également retravaillé la gestion du temps avec la fonction `millis()`, qui permet de mesurer le temps écoulé et de faire avancer chaque coureur indépendamment selon sa vitesse.

Finalement, j'ai séparé mon code en plusieurs fonctions afin de mieux organiser les différentes parties du jeu, comme l'affichage des couleurs, le déroulement de la course et les animations de fin.

## Ce que j'ai appris

Cette expérimentation m'a permis de découvrir une nouvelle façon de programmer ma carte Adafruit en utilisant le C++ et la bibliothèque Arduino.

Étant plus habituée à travailler avec VS Code, cette approche était différente de mes habitudes. Cependant, comme j'avais déjà des connaissances en C# et en programmation, je n'ai pas trouvé l'adaptation au C++ particulièrement difficile.

J'ai surtout pu approfondir mes connaissances en structuration du code, en gestion du temps et en programmation des interactions physiques.

## Résultat

Le résultat est une version améliorée de mon jeu de course initial. Le jeu possède maintenant un compte à rebours, des animations plus élaborées et une gestion du temps retravaillée.

Cette deuxième version m'a permis de reprendre une idée existante et de la faire évoluer techniquement plutôt que de repartir complètement de zéro.

---

# Réflexions personnelles

## 1. Ce que j'ai trouvé le plus intéressant

### Faire évoluer un projet avec un nouveau langage

Ce que j'ai trouvé le plus intéressant dans cette expérimentation a été de reprendre mon jeu de course et de le développer cette fois en C++ avec Arduino.

Je trouvais intéressant de pouvoir reprendre une idée que j'avais déjà réalisée, mais de découvrir comment la reconstruire autrement. Cela m'a permis de voir qu'un même projet pouvait être développé de différentes façons selon le langage et l'environnement utilisés.

J'ai également apprécié pouvoir enrichir mon jeu initial avec de nouvelles fonctionnalités, notamment le compte à rebours et les animations de fin de partie.

Cette expérience m'a permis de constater que les connaissances acquises dans un langage peuvent être réutilisées dans un autre, même lorsque la syntaxe et l'environnement de développement sont différents.

## 2. Ce que j'ai trouvé le plus difficile

### M'adapter à une nouvelle façon de programmer

Ce qui était différent dans cette expérimentation était principalement le changement d'environnement et de langage de programmation. Je suis davantage habituée à travailler avec VS Code et à utiliser d'autres langages, notamment le C#.

Le passage au C++ avec Arduino m'a donc demandé de m'adapter à une nouvelle syntaxe et à une autre façon d'interagir avec la carte électronique.

Cependant, puisque j'avais déjà des connaissances en programmation grâce au C#, je n'ai pas trouvé cette transition particulièrement difficile. Plusieurs notions m'étaient déjà familières, ce qui m'a permis de comprendre assez rapidement la structure du programme.

J'ai notamment dû me familiariser avec la bibliothèque Circuit Playground et ses fonctions pour contrôler les DEL, lire les boutons et produire des sons.

Cette expérience m'a surtout permis de constater que les connaissances acquises dans un langage de programmation peuvent être réinvesties dans un autre. Même si la syntaxe et certains outils changent, plusieurs principes de programmation restent similaires.

J'aimerais continuer à explorer le C++ et Arduino afin de devenir plus à l'aise avec la programmation de projets électroniques.

---

## Fichiers du projet

Le programme Arduino est disponible dans le dossier [code](code/).
