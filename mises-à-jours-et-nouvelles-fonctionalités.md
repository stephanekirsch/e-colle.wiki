**4/06/2016:** 
### Création d'une branche compatible-django-1.8 
pour pouvoir faire tourner sur un serveur avec une version de django 1.8 et éventuellement des version de python 3.2 ou 3.3 (django 1.9 ne fonctionne qu'avec une version de python >= 3.4).
Cette branche ne suivra pas l'évolution de la branche principale.

___

**22/06/2016:**
###  Création d'une branche ECTS 
qui permet, en plus des autres fonctionnalités, de gérer les fiches de crédits et attestations ECTS des étudiants pour les professeurs des classes. Le professeur principal définit les matières ECTS ainsi que leurs coefficients par semestres et leurs enseignants. Les différents enseignants peuvent alors attribuer les notes (A,B,C,D,E,F) à chaque étudiant de la classe pour chaque semestre dans leur(s) matière(s). Le professeur principal peut ensuite éditer les fiches de crédits ainsi que les attestations au format pdf.

Cette branche sera très prochainement fusionnée avec la branche principale, avec la possibilité dans le fichier settings.py d'utiliser ou pas cette fonctionnalité. Les fichiers de documentation seront mis à jour en conséquence.

___

**27/06/2016:**
### Branche ECTS par défaut
La branche ECTS est devenue la branche master. On a cependant le choix dans le fichier settings de ne pas utiliser les fonctionnalités relatives aux ECTS.
L'ancienne branche master est devenue la branche v1.0 (la nouvelle branche master correspondant à la version 1.1)

___

**20/08/2016:**
### Version 1.2
La version 1.2 (Version master actuelle) permet la gestion des langues vivantes pour les élèves, les groupes de colle et le colloscope (plus de détails dans la documentation)