# Descriptif
DetectPlayer permet de détecter quand le player passe dans une zone de détection. Dès que le player est détecté, l'évènement OnPlayerEnter est lancé.

# Setup
## Le détecteur
La zone de détection est composé:
* d'un Empty Object, 
* sur lequel vous mettez un composant de type Collider2D (BoxCollider2D, CircleCollider2D,...)<br>Il faut y préciser qu'il s'agit d'une Trigger (=déclencheur) en cochant le paramètre `IsTrigger`. A defaut, le collider fonctionnera comme une boite de collision et empêchera notre player de passer à travers.
* et ajouter le script DetectPlayer

![](https://i.imgur.com/e2IjXjR.png)

## Le Player
Il faut que sur le player, le Tag soit mis à `Player`.

![](https://i.imgur.com/buG6Tep.png)

# Paramétrage

![](https://i.imgur.com/rEq1p2R.png)

## On Player Enter
Ici vous pouvez ajouter toutes les tâches à exécuter quand votre player rentre dans la zone.
L'évenement ne fourni pas de paramètre, il n'y a donc pas d'appels dynamiques de disponibles. (voir intro)

## On Player Exit
Ici vous pouvez ajouter toutes les tâches à exécuter quand votre player sort de la zone.
L'évenement ne fourni pas de paramètre, il n'y a donc pas d'appels dynamiques de disponibles. (voir intro)

## Only Work Once
Vous pouvez faire en sorte que la détection ne fonctionnera que 1 seul fois en cochant `Only Work Once`

# Variantes
## DetectPlayerAndWaitForInput

Version spécifique du [Detect Player](https://github.com/l3di/1p/wiki/DetectPlayer) permettant de définir une zone d'interaction indépendante du `PlayerController`. Dès que le player rentre dans la zone de détection, il est possible d'interagir avec un bouton (`InputName`) préalablement défini dans le **InputManager**. Dès que l'input a été détecté, l'évènement (`OnInputWhileInArea`) présent sera déclenchée. Cet évènement ne transmets aucun paramètre dynamiquement.

Finalement, vous pouvez choisir si cet évènement ne peut être que lancé 1x (`OnlyAllowEventOnce`) ou de façon illimité,tant qu'on est dans la zone.

![](https://i.imgur.com/ly5ZfbC.png)
