Ordre du jour
=============
1. Retour évaluations et soutenances
2. Mesh : Salman + PowerCrust
3. Classification : Random Forests (features)
4. validation méthode interpolation (linéaire? bicubique?)
5. noyau gaussien pour récupérer la pente

Retour évaluations et soutenances
================================
Les clients n’ont pas eu d’informations supplémentaires sur les horaires ou les modalités d’évaluations.
Les clients conseillent de faire une présentation partageant équitablement l'aspect théorique et les résultats obtenus.

Mesh : Salman + PowerCrust
================================
PowerCrust est très long à l'exécution et ne donne pas des résultats satisfaisant. Le changement de matériel ne changerait pas de manière significative le temps d’exécution car PowerCrust n’est pas parallélisé. 
Hypothèse sur le mauvais fonctionnement du PowerCrust : divergence de Voronoï et/ou présence de valeurs négatives.
Les clients conseillent de passer rapidement sur Salman.

Classification : Random Forests (features)
=========================================
Pour la classification par la méthode des Random Forests, les clients proposent d’utiliser le gradient calculé sur des images obtenues via une pyramide de Gauss. Cela devrait permettre de détecter les bâtis qui disparaîtront lorsque la résolution de l’image baissera. En deuxième feature, la couleur pourra être utilisée.
Pour obtenir une vérité terrain, le logiciel QGIS pourra être utilisé pour établir manuellement les vérité terrain sur les images.

validation méthode interpolation (linéaire? bicubique?)
=================================================
L’interpolation bicubique est à privilégiée.

noyau gaussien pour récupérer la pente
=====================================
La question est à reformuler via une issue sur le git.

Date de la prochaine réunion
============================
La prochaine réunion est fixée le 21/03/2019 à 8h