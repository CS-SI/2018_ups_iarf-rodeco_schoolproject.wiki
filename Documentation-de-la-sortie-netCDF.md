Dans le but de simplifier la manipulation de données sortant du satellite to stereo pipeline une sortie netcdf est généré avec le reste des sortie du logiciel. Cette sortie consiste en un ensemble de fichier nommées data.nc qui peuvent se retrouver dans les différents répertoires de tuile en sortie de s2p. Il y a un fichier par tuile. La déclaration des fonctions associé à la création du fichier se trouve dans le fichier 'netcdf.h' avec a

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

# Code de la sortie
## Structure
Le fichier est associe à la structure c suivante \:
```C
typedef struct {
  char* name; \\ $chemin/nom
  int ncid; \\ Identifiant du fichier pour netcdf
  int dimids[NDIMS]; \\ tableau des identifiants de dimensions
  int varids[NVARS];\\ tableau des identifiants de variables
} ncfile;
```

## Constantes
Le fichier est défini par les constantes suivantes :
* FILE_NAME : Donne le nom du fichier .nc

Pour rajouter ou supprimer une dimension/variable/attribut au fichier il est necessaire de modifier à chaque fois la taille dans le fichier s2pcdf.h.
* NDIMS : Determine le nombre de dimensions définies dans le fichier netcdf.
* NVARS : Determine le nombre de variables définies dans le fichier netcdf.
* NATRS : Determine le nombre de variables définies dans le fichier netcdf.

## Fonctions
Toute fonction associé à la sortie netcdf commence par s2pnc_.
### s2pnc_init_netcdf_file(const char* dir_file, ncfile* ncf, int height, int length, int views, int row, int column)
Crée un fichier de sortie netcdf dans le repertoire dir_file dont les données seront enregistré dans à l'adresse de la structure ncf. Ses dimensions en hauteur, longueur et nombre de vue sont délimité par les paramètre height, length et views. Ses attributs de positions en longueur et en hauteur sont respectivement determiné par les paramètres column et row.
Attention ! ncf necessite d'être déjà alloué pour être utilisé par la fonction.
### void s2pnc_write_view(ncfile* ncf, int row, int column, int *viewId)
Ecrit dans le fichier ncf à la position (row, column) si la vue viewId a été utilisée
### void s2pnc_write_sigths_direction(ncfile* ncf, int row, int column, int viewId, double direction[3])
Ecrit dans le fichier ncf à la position (row, column) le vecteur de la ligne de visée associé à la vue viewId.
### void s2pnc_write_slave_coordinate(ncfile* ncf, int row, int column, int viewId, double *imrow, double *imcolumn)
Ecrit dans le fichier ncf à la position (row, column) la position (imrow,imcolumn) dans l'image associé à la vue viewId.
### void s2pnc_write_position(ncfile* ncf, int row, int column, double *lon, double *lat, double *alt)
Ecrit dans le fichier ncf à la position (row, column) la position du point associé (lon, lat, alt) qui sont des coordonnées en longitude, latitude et altitude
### void s2pnc_close_netcdf_file(ncfile* ncf)
Ferme le fichier ncf et libère la mémoire alloué au nom du fichier dans la structure.

## Déclaration d'objet netcdf
Chaque variable/attribut/dimension du fichier est associé à constantes, elles on respectivement un préfixe V,A ou D suivit d'un identifiant X entièrement en majuscule suivie par un suffixe _NAME pour le nom ou _IND pour l'indice.
