# Schéma SQL

![Diagramme sans nom drawio](https://github.com/user-attachments/assets/6b3565cf-3434-4968-98c2-e2a5030b6739)

# Relations entre les Tables

## Prof
La table `Prof` représente les professeurs. Chaque professeur a un identifiant unique (`idprof`), un prénom (`firstname`) et un nom de famille (`lastname`).

## Groupe
La table `Groupe` représente des groupes d'élèves. Chaque groupe a un identifiant (`idgroup`) et un nom de groupe (`nomGroupe`).

- **Relation avec Prof** : Un groupe est associé à un professeur via une relation `ManyToOne`. Cela signifie qu'un professeur peut enseigner à plusieurs groupes, mais chaque groupe est attribué à un seul professeur.

## Eleve
La table `Eleve` représente les élèves. Chaque élève a un identifiant unique (`ideleve`), un prénom (`firstname`) et un nom de famille (`lastname`).

- **Relation avec Groupe** : Un élève est associé à un groupe via une relation `OneToOne`. Cela signifie qu'un groupe peut avoir un seul élève, et chaque élève appartient à un seul groupe.

## Categorie
La table `Categorie` représente des catégories d'activités. Chaque catégorie a un identifiant unique (`idcategorie`) et un nom de catégorie (`nomcategorie`).

## Activity
La table `Activity` représente des activités qui peuvent être associ
