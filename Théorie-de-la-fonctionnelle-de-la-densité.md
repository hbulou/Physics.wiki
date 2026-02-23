# théorie de la fonctionnelle de la densité (DFT) appliquée aux atomes et aux molécules.

cf N. H. March en 1982

## Résumé de la publication : "Electron Density Theory of Atoms and Molecules" (1982)

L'article de N. H. March explore les fondements et les applications de la théorie de la densité électronique pour décrire les systèmes atomiques et moléculaires à l'équilibre.

## Concepts Fondamentaux

L'auteur s'appuie sur le théorème de Hohenberg et Kohn, qui stipule que l'énergie de l'état fondamental d'un système à plusieurs électrons est une fonctionnelle unique de sa densité électronique $\rho(r)$. L'énergie totale $E[\rho]$ est décomposée en trois parties principales :
* L'énergie cinétique des particules individuelles.
* L'énergie électrostatique classique (interactions noyau-électron, électron-électron et noyau-noyau).
* L'énergie d'échange et de corrélation, qui regroupe les effets quantiques complexes.

## Le Potentiel Chimique ($\mu$)

Un point central du document est l'équation d'Euler, qui démontre que le potentiel chimique est constant dans tout le nuage électronique d'un système en équilibre. March explore la relation entre ce potentiel chimique et des propriétés physiques mesurables comme le potentiel d'ionisation ($I$) et l'affinité électronique.

## La Théorie de Thomas-Fermi (TF)

L'article utilise le modèle statistique de Thomas-Fermi pour mettre en évidence des régularités physiques :
* Relations d'énergie : Des rapports constants entre l'énergie cinétique et les énergies potentielles dans les atomes lourds.
* Propriétés d'échelle : Des comportements prévisibles pour les molécules tétraédriques et octaédriques.
* Limites : L'auteur mentionne le "théorème de Teller", qui prouve que le modèle de Thomas-Fermi pur ne peut pas expliquer la liaison moléculaire (les molécules ne seraient pas stables dans ce modèle).

## Améliorations et Corrections

Pour pallier les lacunes du modèle de Thomas-Fermi, March discute :
* Les corrections de gradient : L'introduction de termes dépendant de la variation de la densité ($\nabla\rho$) pour mieux décrire les systèmes réels.
* Le comportement asymptotique : Une analyse de la densité électronique à grande distance du noyau, montrant comment elle décroît de manière exponentielle en fonction du potentiel d'ionisation.

## Conclusion de l'article

L'étude souligne que bien que les modèles simples comme celui de Thomas-Fermi fournissent une base solide pour comprendre les tendances générales, des corrections précises (gradient, corrélation) sont nécessaires pour une description quantitative exacte de la chimie moléculaire.

--------------------------------------------------------

# Self-consistent first-principles technique with linear scaling

[10.1103/PhysRevB.51.10157](https://link.aps.org/doi/10.1103/PhysRevB.51.10157)


Hernandez & Gillan

## Résumé : Self-consistent first-principles technique with linear scaling (1995)

Cet article présente un nouvel algorithme pour les calculs de structure électronique de premier principe (ab initio) dont le coût de calcul augmente de manière linéaire avec la taille du système.

## Le Problème de l'Échelle $O(N^3)$

Traditionnellement, les méthodes de calcul de structure électronique (comme celles basées sur les orbitales de Kohn-Sham) ont un coût qui augmente de façon cubique avec le nombre d'électrons ($N^3$). Cela limite drastiquement la taille des systèmes simulables (souvent à quelques centaines d'atomes).

## L'Approche par Matrice Densité

Au lieu de travailler avec des orbitales délocalisées, Hernández et Gillan utilisent la matrice densité $\rho(\underline{r}, \underline{r}')$. Leur méthode repose sur un principe clé : la matrice densité d'un isolant ou d'un semi-conducteur est spatialement localisée (elle décroît rapidement avec la distance).

### Innovations méthodologiques

1. **Fonctions de Support Localisées** : La matrice densité est exprimée à l'aide de fonctions de support $\phi_{\alpha}(\underline{r})$ qui ne sont non nulles que dans des régions sphériques localisées autour des atomes.

2. **Paramètres Variationnels $L_{\alpha\beta}$** : Ils introduisent une matrice de paramètres $L$ ayant une portée spatiale finie.

3. **Minimisation Variationnelle** : L'énergie totale est minimisée simultanément par rapport aux fonctions de support et aux paramètres $L_{\alpha\beta}$ via une méthode de gradients conjugués.

## Implémentation Pratique
* **Calcul en Espace Réel** : Contrairement aux méthodes classiques utilisant des ondes planes, tous les calculs (énergie cinétique, potentiels) sont effectués sur une grille dans l'espace réel.
* **Conditions de Bord Périodiques** : Bien que travaillant en espace réel, l'algorithme supporte les conditions périodiques pour éviter les effets de surface.
* **Utilisation du Pseudopotentiel** : L'implémentation utilise des pseudopotentiels locaux (ici, le modèle d'Appelbaum et Hamann pour le silicium).

## Tests et Résultats sur le Silicium

Les auteurs ont testé leur méthode sur du silicium cristallin (c-Si) :
* **Convergence** : L'énergie converge rapidement vers la valeur exacte à mesure que l'on augmente le rayon des régions de support ($R_{reg}$) et la portée de la matrice $L$.
* **Précision** : Une précision de 0,05 eV par atome est atteinte avec un rayon de support de 2,55 Å.
* **Performance linéaire** : Pour les systèmes dépassant environ 100 atomes, le régime de calcul linéaire devient effectif, offrant un avantage clair sur les méthodes conventionnelles.

## Conclusion et Portée

Cette méthode est particulièrement prometteuse pour les simulations de grande envergure en physique de la matière condensée. Elle permet d'envisager des simulations impliquant des milliers d'atomes avec une précision "ab initio", tout en étant naturellement adaptée au calcul parallèle.