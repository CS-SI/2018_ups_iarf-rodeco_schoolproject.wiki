Ordre du jour
=============
1. Présentation de l’état de l’art sur le stereo matching 
2. Le data set drone
3. Milestones pour la prochaine release
4. Limitation de l’utilisation de matlab pour effectuer mesure/comparaison de données
5. Outils reconstructions de surface (Mesh)
6. **Explications des travaux déjà faites par le client.**
7. **Mise au point de l'état du jour**


Présentation de l'état de l’art
===============================
Lors de la réunion, une première version de l'état de l’art sur le stereo matching a été présentée au client.
Nous avons discuté sur le contenu, le format et la taille de ce premier livrable, ainsi que sur les résultats obtenus de la comparaison des algorithmes étudiés lors de ce premier bloc.
La date de livraison de ce premier livrable a été fixée le vendredi 09 Novembre 2018, cette livraison se fait sur le Github de projet https://github.com/CS-SI/2018_ups_iarf-rodeco_schoolproject, un nouveau répertoire doit être créé pour ce but.
Un bordereau de livraison va être fourni par le client suite à la réception du livrable .

Le data set Drone
=================
Information fournie plus tard par le client .

Milestones pour la prochaine release 
====================================
Un retour sur l’arbre de produit: 

Lors de la réunion nous avons décidé d’organiser le prochain release comme :
1. Pour la partie classification : Effectuer un état de l’art des méthodes de classifications disponible pour le problème
2. Pour la partie reconstruction : Effectuer un état de l’art des méthodes de reconstruction de surface à partir de nuages de points
3. Conception et réalisation d’une sortie netCDF pour S2P avec un manuel utilisateur

Limitation de l’utilisation de matlab
=====================================
C’est préférable d’utiliser d’autres outils de reconstruction (mesh) , et pour la 
représentation 3D des nuages de points.
Les outils proposés par le client sont python et la bibliothèque MatplotLib .

Outils reconstructions de surface (Mesh)
========================================
Des outils de reconstruction 3D étaient proposés par le client; cloudCompare pour 
les nuages de points avec l’utilisation de la bibliothèque CGAL, aussi Open Scene 
Graph comme alternatifs à MeshLab.

Une discussion des problèmes techniques rencontrés avec l’utilisation de Meshlab, un issue sur le Github sera levé pour résoudre ces problèmes, toutes les données 
nécessaires doivent être fournies par les étudiants.

Explications des travaux déjà faites par le client
================================================== 
Des travaux ont déjà été effectués par le client pour la construction d’une surface avec une triangulation de Delaunay. Des problèmes avec les coins (angle de rue, bâtiment et sol) entraînent des triangulations manquantes ou de formes erronées. Le client a essayé une solution à base de ligne de visée de façon similaire à la méthode de reconstruction proposé par Salman.

Mise au point de la spécification
=================================
Trois parties principales doivent être faites en parallèle :
1. une partie Classification avec comme livrable : un état de l’art, un code et un manuel d’utilisateur.
2. une partie Reconstruction (Mesh) avec les mêmes livrables que la première tâche   
pour la partie classification : possibilité de travailler avec la classification non supervisée ou la classification semi supervisée.

un état de l’art non exhaustif sur la partie classification doit être fournie.

La documentation nécessaire pour de la partie NetCDF, classification de nuages de points et l’outil OTB sera fourni par le client prochainement. 

Date de la prochaine réunion
============================
La prochaine réunion a été programmée pour le 20/12/2018 à 8H ou entre 12H et 14H selon les disponibilités de salles