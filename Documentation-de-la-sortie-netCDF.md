Dans le but de simplifier la manipulation de données sortant du satellite to stereo pipeline une sortie netcdf est généré avec le reste des sortie du logiciel. Cette sortie consiste en un ensemble de fichier nommées data.nc qui peuvent se retrouver dans les différents répertoires de tuile en sortie de s2p. Il y a un fichier par tuile.

# Prérequis

Pour utiliser s2p avec la sortie netcdf il est néscessaire de posséder le paquet libnetcdf, au moins à la version 4.1.3 (dernière version sur ubuntu Trusty).
Sur ubuntu
`apt-get install libnetcdf-dev`
Le code de netcdf est diponible aux liens suivants:
* [Dernière version](https://github.com/Unidata/netcdf-c/releases)
* [4.1.3](https://www.unidata.ucar.edu/software/netcdf/release-notes-4.1.3.html)


# Description du fichier

## Dimensions
### width
Determine la position de la valeur d'une variable dans la longueur de l'image.
### height
Determine la position de la valeur d'une variable dans la hauteur de l'image.
### sight
Determine la vue à laquelle correspond la valeur d'une variable.

## Variables

### longitude(width, height)
Donne la longitude correspondant à un pixel de l'image de référence situé à la position donnée par le couple (width, height).
### latitude(width, height)
Donne la latitude correspondant à un pixel de l'image de référence situé à la position donnée par le couple (width, height).
### altitude(width, height)
Donne l'altitude correspondant à un pixel de l'image de référence situé à la position donnée par le couple (width, height).
### selected_sights(width, height, sight)
Indique pour un pixel de l'image de référence situé à la position de (width, height) si la vue sight a été utilisé par un entier égal à l'indice de la vue dans la dimension sight plus un.
### height_pos_secondary_image(width, height,sight)
Donne la position en hauteur dans l'image secondaire correpondant à la vue sight pour le pixel de l'image de référence positionné en (width, height).
### width_pos_secondary_image(width, height, sight)
Donne la position en longueur dans l'image secondaire correpondant à la vue sight pour le pixel de l'image de référence positionné en (width, height).
### sight_ecefx_direction(width, height, sight)
Donne la composant en x dans le système de coordonné ECEF du vecteur directeur de la ligne de visée de sight pour le pixel positionné en (width, height).
### sight_ecefy_direction(width, height, sight)
Donne la composant en y dans le système de coordonné ECEF du vecteur directeur de la ligne de visée de sight pour le pixel positionné en (width, height).
### sight_ecefz_direction(width, height, sight)
Donne la composant en z dans le système de coordonné ECEF du vecteur directeur de la ligne de visée de sight pour le pixel positionné en (width, height).

## Global Attributes

### height_pos_complete_reference
Donne la position en hauteur de la hauteur 0 dans l'image de référence complète.
### width_pos_complete_reference
Donne la position en longueur de la longueur 0 dans l'image de référence complète.