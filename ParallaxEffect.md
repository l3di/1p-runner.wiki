# Descriptif
Le parallaxe permet de simuler plusieurs profondeurs de plans, et donc plusieurs vitesses de défilement quand notre personnage se déplace.

ex. Lors du déplacement de notre player, les montagnes au loin ne bougeront que très peu alors que des maisons en arrière plan iront plus vite, mais moins vite que le déplacement de notre player, etc.

# Setup
## Setup
**Cam** : la caméra active utilisée pour votre jeu (glisser-déposer votre caméra ici)

**Pixels Per Unit** : le nombre de pixels par unité de vos visuels

## Configuration
**ParallaxFactor** : Le facteur de déplacement de votre plan.

> 0 = ne bouge pas<br>
> ...<br>
> 1 = bouge aussi vite que votre caméra

**Total Background Sprites Length** : La longueur totale de l'arrière plan.<br>
_A renseigner si votre arrière plan est composé de plusieurs sprites **juxtaposés**, se calcule en additionnant les **length** (voir ci-dessous) des différents sprites._

## Play Mode Debug
**Length** : la taille, en unité du monde, de votre sprite