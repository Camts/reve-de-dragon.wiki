# Règles

Attention ! l'implémentation ne suit pas totalement les règles du jeu officiel de la seconde édition, le maître du jeu a adapté quelques règles.

# Codage

Le logiciel est écrit en javascript, exécutable avec Node-Webkit (NodeJS + Chromium) :
* interface de type web (HTML, CSS, javascript), basée sur AngularJS
* accès au disque dur pour conserver les données du personnage, et les préférences d'interface

# Utiliser

Il n'y a rien à installer, il y a juste à dézipper

* Télécharger [node webkit](https://nwjs.io/)
* Le dézipper ou vous vouler (disons *c:*)
* Cela a créé le répertoire *c:/nwjs-${version}-${os}-x64*
* Le renommer en *c:/rdd* (pour l'exemple)
* Aller dans *c:/rdd*
* Créer un fichier exécutable :
    * Si sur windows : *FeuillePerso.bat* contenant "start nw feuille"
    * Si sur linux : *FeuillePerso.sh* contenant "nw feuille &" *(non testé)*
* Faire le git clone dans *c:/rdd/feuille* qui contient donc la branche *master*

# A venir

## Correction de bug

* Rêve actuel max faux

## Evolutions

* Qui seront apportées :
    * 1 endu perdu => 1 fatigue perdue
    * compétence : dire combien de point d'XP manquants pour niveau suivant
    * fumer : bouton échec, perte d'endurance hors blessure que si pas résisté
    * mise en réserve d'un sort : si sans descendre +1 point de rêve
    * plusieurs sets d'armure (ex : aventure, ville, habits)
    * heures à droite : mettre en vert l'heure actuelle
* Pas sûr :
    * terres médianes : navigation libre sans perte de fatigue ni déclenchement des sorts en réserve
    * cadre dernière information, phrase plus role-play (à fournir par le MJ)

## La branche **refactor**

Refactor complet de la gestion des scopes AngularJS afin de réutiliser le code de la feuille de personnage pour avoir une interface de PNJs pour le MJ pendant les phases de combat