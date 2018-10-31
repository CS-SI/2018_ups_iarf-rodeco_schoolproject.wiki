Ordre du jour
============
* Discuté en pré-réunion et en réunion
* `Discuté en pré-réunion mais non en réunion`
* **Discuté en réunion mais non en pré-réunion**
1. Mise au point sur démarche
2. mise en accord sur le travail effectué
3. airbus data?
4. format du netCDF
5. `artefact(outliers/missingdata)`
6. multi scale?
7. algo meilleur mgm/msmw? **comparaisons algorithmiques**
8. Classification
9. Installation et problèmes technique

Mise au point sur la démarche proposée
======================================
La démarche présentée aux clients dans la rétrospective du 28/10/2018 portant sur la première semaine de travail a été validée. Néanmoins certaines des pistes techniques (récupération de la géométrie du capteur) ne correspondent pas aux attentes des clients (détail en partie 4). 

Mise en accord sur le travail effectué
======================================
Aucun changement de priorité majeur n’a été demandé par les clients.

Données Airbus
==============
La question de la licence pour l’utilisation des données d’airbus a été relancée.

Format NetCDF
=============
Pour la récupération des données du client une issue va être lancée sur le github du projet de façon à indiquer quelles données sont à récupérer par le client (fichier triangulation.c). La proposition des matrices d’homographies et fondamentales de retification.py ne correspondant pas à l’attendu.

Multi Scale
===========
Le principe du changement d’échelle a été mis au claire pour l’équipe par les clients, lien avec la question de l’échelle de disparité.

Ce qui a été échangé sur l’intervalle de disparité :

L’intervalle de disparité va influencer le temps et la qualité de la correspondance, trop grand il risque de rendre les correspondance incertaines, trop petit et l’objet à trouver peut se retrouver hors de la zone de recherche. Un intervalle centré peut aussi aider le temps de recherche. Dans le cadre de l’imagerie satellitaire, il est estimé initialement à partir d’informations préalables obtenues grâce à la mission SRTM(Shuttle Radar Topography Mission).
Ce qui a été échangé à propos des méthodes multi-échelles.

La méthode est basée sur le principe des pyramides gaussiennes. On dézoome l’image avec une échelle gaussienne (usuellement par facteur de 2 sur les dimensions). Grâce aux images réduites et floutées on obtient une première correspondance grossière qui permet de déterminer l’intervalle de disparité au niveau supérieur de l’échelle. Dans les implémentations actuelles, les fenêtres obtenues ne sont pas forcément strictement respectées.


Comparaison algorithmique
=========================
Il a été discuté des outils de comparaison ainsi que des axes jugés pertinents pour comparer les algorithmes dans le contexte du projet.
A propos des outils :

Pour le dataset Middleburry, il faut faire attention à la représentativité des images par rapport à une image satellitaire. Pour limiter ce problème, il a été conseillé d’utiliser les résultats obtenu par des images utilisant le quart de la résolution. 

Le dataset kitti a été proposé pour effectuer des comparaisons de carte de disparité. Comme des comparaisons n’ont pas forcément été faites entre les différents algorithmes de métrique portant sur la différence entre les cartes de disparité obtenue (% d’erreur à n pixel près).

Deux axes de comparaisons ont été discutés pour différencier les algorithmes. Si la méthode est globale ou locale et si la méthode utilise plusieurs échelles ou non. La méthode CVF (Cost Volume Filter) a été indiquée à l’équipe comme une recherche qui aiderait à comprendre le principe général des méthodes globales. Les clients ont indiqué souhaités partager des éléments sur la division entre méthode globale et locale par une issue sur le github du projet. Il a été indiqué par les clients qu’en général les méthodes globales fonctionnaient mieux pour le contexte de l’imagerie satellitaire.
Il est possible d’installer des implémentations déjà existante d’algorithme pour obtenir des cartes de disparité via s2p. Par contre il n’est pas garanti qu’un nuage de points puisse être obtenu de ceux-ci.


Classification
==============
La question des jeux de donnés à utiliser et des structures objets à soumettre à la classification a été évoquée. Pour la première question, les données obtenu par la mission sentinel-2 ont été proposées pour servir de données de test. Les points du nuage de point ont aussi été noté comme l’objet sur lequel il serait préférable d’effectuer la classification car il est possible de les associer et d’utiliser simplement les informations radiométriques de l’image.

Installation et problèmes techniques
====================================
Installation de s2p avec docker :

Il faut lier le conteneur à un espace disque de l’ordinateur en utilisant le paramètre -v de la façon suivante :
-vRepertoireSysteme:RepertoireDocker

Il faut utiliser le paramètre une première fois pour le dossier d’entrée et une seconde fois pour le dossier de sortie (en une commande).

Installation d’algorithme pour s2p :

Tous les algorithmes en paramètre de s2p ne sont pas compilés par défaut, il est nécessaire de rentrer dans le dossier 3dparty et de les compiler manuellement dans ce cas (msmw, hirschmuller_02...)

Il est aussi nécessaire de rajouter ces programmes au Path et Library Path du système avant chaque exécution de s2p via les commandes :

export PATH=/chemin : $PATH

export LD.LIBRARY.PATH=/chemin : $LD.LIBRARY.PATH

L’utilisation d’un script ou une modification de .bashrc est aussi possible.


Date de la prochaine réunion
============================
La prochaine réunion a été programmée pour le 08/11/2018 à 8H, le lieu de réunion reste à déterminer.

Commentaires
==============
Commentaires dans l'issue #2