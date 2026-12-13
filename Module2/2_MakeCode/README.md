# Module 2 — Jeu de course interactif

## Description de l'exercice

Dans ce module, j'ai poursuivi mes expérimentations avec la carte Adafruit en développant un petit jeu interactif à partir de son anneau lumineux.

J'ai décidé de créer une course entre trois couleurs : le vert, le bleu et le mauve. Le joueur doit choisir la couleur qu'il souhaite encourager avant de lancer la course. Chaque couleur avance ensuite à une vitesse différente, déterminée aléatoirement, jusqu'à ce qu'une d'entre elles atteigne la ligne d'arrivée.

## Ce que j'ai réalisé

J'ai programmé un système de course dans lequel trois couleurs évoluent indépendamment les unes des autres sur l'anneau lumineux.

Le bouton A permet de changer la couleur sélectionnée parmi les trois possibilités, tandis que le bouton B déclenche la course.

J'ai utilisé la génération de nombres aléatoires pour attribuer une vitesse différente à chaque couleur au début de chaque partie. Cela permet de rendre les résultats imprévisibles et de renouveler l'expérience à chaque utilisation.

J'ai également programmé un système qui détecte lorsqu'une couleur atteint la fin de la course. Selon le résultat, le joueur reçoit une rétroaction visuelle et sonore : une animation lumineuse et une mélodie pour la victoire, ou un signal rouge accompagné d'un son pour la défaite.

## Ce que j'ai appris

Cette expérimentation m'a permis d'approfondir ma compréhension des variables, des conditions et des boucles dans un programme interactif.

J'ai notamment appris à gérer plusieurs éléments indépendamment dans une même boucle, en utilisant des variables distinctes pour suivre leur position, leur vitesse et leur progression.

J'ai également exploré la génération aléatoire et la création de rétroactions sonores et visuelles pour rendre une interaction plus dynamique.

## Résultat

Le résultat est un petit jeu de course interactif sur l'anneau lumineux de la carte Adafruit. Chaque partie propose une course différente et permet au joueur de choisir son participant avant le départ.

---

# Réflexions personnelles

## 1. Ce que j'ai trouvé le plus intéressant

### Une course interactive avec des vitesses aléatoires

L'expérimentation que j'ai trouvée la plus intéressante a été la création d'un petit jeu de course avec les DEL de la carte Adafruit. J'ai aimé l'idée de transformer quelque chose d'assez simple, comme un anneau lumineux, en un jeu interactif dans lequel l'utilisateur peut participer.

J'ai particulièrement apprécié travailler avec la génération de nombres aléatoires. Chaque couleur possède sa propre vitesse, ce qui fait que le résultat de la course change à chaque partie. Cela rend le jeu moins prévisible et plus amusant.

J'ai également expérimenté avec les interactions physiques. Le premier bouton permet de choisir la couleur que l'on souhaite encourager, tandis que le deuxième déclenche la course. J'ai ajouté des effets sonores et des animations lumineuses pour rendre la victoire et la défaite plus faciles à reconnaître.

Cette expérimentation m'a permis de découvrir comment combiner plusieurs fonctionnalités pour créer une expérience plus complète. J'ai notamment travaillé avec les variables, les conditions, les boucles et les nombres aléatoires.

J'aimerais éventuellement explorer davantage les possibilités de création de petits jeux interactifs avec les capteurs et les composants physiques.

## 2. Ce que j'ai trouvé le plus difficile

### Gérer plusieurs actions simultanément

Comme j'avais déjà fait de la programmation dans le passé, ce projet ne m'a pas semblé particulièrement dépaysant. Cependant, j'ai tout de même rencontré quelques défis.

Ce que j'ai trouvé le plus difficile dans cette expérimentation a été de gérer le fonctionnement des trois couleurs pendant la course. Je devais faire en sorte que chacune avance à sa propre vitesse, sans que les mouvements des autres soient affectés.

Pour y arriver, j'ai créé des variables distinctes pour chaque couleur, notamment pour leur position, leur vitesse et leur temps d'avancement. J'ai utilisé des conditions pour déterminer quand chaque couleur devait avancer d'une position.

J'ai aussi dû réfléchir à la logique de fin de partie. Le programme devait détecter quelle couleur atteignait la ligne d'arrivée en premier, puis vérifier si elle correspondait à celle que l'utilisateur avait choisie au départ.

Cette expérimentation m'a demandé de mieux organiser mon code et de comprendre comment plusieurs variables pouvaient fonctionner ensemble dans une même boucle.

J'ai ainsi pu approfondir ma compréhension des conditions, des boucles et de la gestion des variables dans un projet interactif.

Une notion que j'aimerais continuer à explorer est la gestion de plusieurs événements et actions dans un même programme, afin de créer des interactions encore plus complexes.

## Fichiers du projet

Voir le dossier [code](code/).
