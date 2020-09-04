*Note*, une version comporte toujours 3 chiffres : `2.0.0` par exemple.

Pour sortir une nouvelle version de l'extension:

1. Éditer le fichier https://github.com/3liz/QgisCadastrePlugin/blob/master/CHANGELOG.md en ajoutant la nouvelle version. Attention au formatage du fichier.
1. Faire un commit `Sortie de la version X.X.X`
1. Faire un tag `git tag X.X.X`
1. `git push github master`
1. `git push github X.X.X`

Le contenu du fichier `changelog.md` est important car il se retrouve dans le `metadata.txt` et dans la release GitHub.

Le tag déclenche : 
* le lancement des tests unitaires si présents,
* la création du paquet (ZIP du plugin),
* la publication du plugin sur le plugins.qgis.org,
* la création de la release GitHub.
