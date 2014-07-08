This page contains some notes from the students that worked on using a
wiki engine instead of the html pages, to make it easier to write
pages. This internship was not as successful as it could have been
since we did not integrate their code at the end. This page is kept
mainly for historical reasons.

# Compte rendu de la réunion du 16 janvier

Nous avons relu le sujet et nous avons énuméré les 3 points principaux à traiter pour la fin du projet :

1. Mode édition

2. Canal permettant de communiquer

3. Détection des élèves en difficulté

Tous ces modules doivent faire partie de l'application existante afin de faciliter la programmation et la maintenance ainsi que d'éviter la redondance d'information/code.

Au vu de la taille du projet assez conséquente, Gérald Oster nous a conseillé de nous pencher d'abord sur le 1er point qui est la partie la plus conséquente et la plus utile pour un usage futur de la JLM (les autres parties seront également traités mais dans un second temps).

Détails des trois points mentionnées ci-dessus :

**Mode édition :**
Il a pour objectif d'aider les enseignants dans l'ajout et l'édition de nouveaux exercices dans un univers déjà existant. Ce module permettra dans un premier temps d'éditer les énoncés des exercices (avec une mise en forme du style wiki), de mettre en place des exercices (code source, compilation du code, résultat à obtenir, ...), et l'exportation des exercices sous forme de package sur un serveur, permettant de faire des mises à jour depuis la JLM, et ainsi éviter des compilations à chaque édition.

**Canal permettant de communiquer :**
Permettre aux élèves et aux enseignants de participer à un chat afin d'échanger des interrogations, des solutions, ...
L'enseignant créera en amont une session auquel les élèves se connecteront, il y aura des options permettant de mettre en garde et/ou de bannir les personnes qui perturbent le canal.

**Détection des élèves en difficulté :**
Les élèves seront en permanence suivie dans l'avancement de leur exercices (temps passé sur un exercice, nombre de tentatives, ...). 
L'enseignant pourrait avoir la possibilité de voir le code de chaque étudiant afin de déterminer les endroits qui posent problème. 

Pour la prochaine séance, nous nous fixons comme objectif d'explorer l'architecture et le fonctionnement des modules permettant de gérer les exercices (où se trouve les pages d'énoncé, d'aide, ... quel fonction permet d'exécuter le code de l'élève à la volé, ...). Cela nous permettra de faire un tri des classes et méthodes qui pourront être réutilisées pour concevoir le mode édition.

# Semaine du 21 janvier au 6 février

## Travail effectué et réalisations

- Résalisation d'un éditueur wiki en java
- Recherche d'information sur le wiki en java : [ici](http://docs.oracle.com/javase/tutorial/uiswing/components/generaltext.html)

## Objectifs à court terme

- implémenter le wiki dans la JLM
- Décomposer la création d'exercice en plusieurs parties afin de pouvoir l'automatiser directement à partir de java

## Interrogations

- Il n'y a pas de documentation pour créer un Monde, donc ça peut être compliquer d'améliorer la création de monde. Eventuellement on pourra permettre l'édition sous forme de wiki de la description des mondes.
- Par quoi commencer, les leçons ou les exercices?

# Semaine du 6 février au 20 février

## Travail effectué et réalisations

- avancement de l'editeur wiki
- mise en place de la syntaxe MarkDown [http://fr.wikipedia.org/wiki/Markdown](http://fr.wikipedia.org/wiki/Markdown)
- Mise en place d'un accès privé (espace enseignant) avec mot de passe dans la JLM

## Objectifs à court terme

- Incorporer le wiki dans la JLM
- Traduire les pages html existantes en .md
- Réaliser un système permettant de mettre ligne les fichiers modifiés et que les autres applications JLM puissent récupérer ces updates

## Interrogations


