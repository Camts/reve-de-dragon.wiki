# Règles

Attention ! l'implémentation ne suit pas totalement les règles du jeu officiel de la seconde édition, le maître du jeu a adapté quelques règles.

# Codage

Le logiciel est écrit en javascript, exécutable avec Node-Webkit (NodeJS + Chromium) :

* interface de type web (HTML, CSS, javascript), basée sur AngularJS
* accès au disque dur pour conserver les données du personnage, et les préférences d'interface (%APPDATA%/reve-de-dragon)

# Utiliser

Il n'y a rien à installer, il y a juste à dézipper :

* Télécharger [node webkit](https://nwjs.io/downloads/)
* Le dézipper ou vous vouler (disons par exemple *c:*)
* Cela a créé le répertoire *c:/nwjs-${version}-${os}-x64*
* Le renommer en *c:/rdd* (pour l'exemple)
* Aller dans *c:/rdd*
* Lancer la commande suivante, cela crée le sous-répertoire *reve-de-dragon*
    * git clone https://github.com/Camts/reve-de-dragon.git
* Créer un fichier exécutable :
    * Si sur windows : *FeuillePerso.bat* contenant "start nw reve-de-dragon"
    * Si sur linux : *FeuillePerso.sh* contenant "nw reve-de-dragon &" *(non testé)*

# Fonctionnalités

En plus de celles que l'on voit directement :

* un click sur le nom d'une caractéristique ou d'une compétence met sa valeur et son nom dans le cadre *Jet de dés*
* les encadrés en pointillés indiquent qu'il y a plus à voir en passant la souris au dessus :
    * dans les cadres *Jet de dés* et *Combat* : aide à l'ajout d'XP
    * dans le cadre *Compteurs* pour fumer de l'herbe de lune
* bulles d'aide : il y en a à divers endroits pour expliciter ce que fait un bouton ou pour donner des informations supplémentaires (exemples : facteurs temps et résistance sur les caractéristiques qui en ont, XP pour monter au niveau suivant sur les caractéristiques et les compétences, ...)
* les heures son affichées textuellement par leur nom, et graphiquement lorsque l'on passe la souris au dessus du nom (heure de naissance, cadre *Date*, pour chaque blessure)
* les icônes *engrenage* :
    * dans le coin haut droit de certains cadres, en passant la souris dessus, un panneau d'options concernant spécifiquement ce cadre apparaît
    * dans le coin haut droit de l'application : fait apparaître le panneau *préférences et modes d'affichage*, détails ci-dessous
* préférences :
    * *Transparence image de fond* : on peut changer d'image de fond en mettant dans le répertoire *%APPDATA%/reve-de-dragon un* fichier image appelé "bg.png" ou "bg.jpg"
    * *Compétences au dessus de* : par défaut à -11, masque les compétences ayant une valeur inférieure strictement
    * *Regrouper les compétences* : switch entre la vue par défaut (un cadre par type de compétences : générales, combat, ...) et la vue aggrégée (toutes les compétences dans un seul cadre, ordonnées alphabétiquement)
* modes d'affichage :
    * *Placer les cadres* : fait apparaître le système de zones dans lesquelles sont placés les cadres, on peut alors ajouter de nouvelles zones horizontalement ou verticalement, supprimer les zones vides, déplacer les cadres de zones en zones
    * *Remplir/voir l'archétype* : remplace totalement l'affichage par une vue spécifique aidant au remplissage de l'archétype des compétences
* l'icône *cadrant de montre* tout en haut à droite : affiche les heures du jour
* l'icône *trophée* tout en haut à droite : affiche l'avancement du personnage en terme de gains
    * de niveaux et XP en caractéristiques
    * d'XP en compétence
    * de niveaux en archétype
* l'icône *chapeau de magicien* tout en haut à droite (présente que si haut-rêvant) : remplace totalement l'affichage par une vue spécifique aux terres médianes du rêve :
    * montée/descente
    * carte des terres médianes
        * les cases sur lesquelles un sort a été mis en réserve sont mises en évidence avec un dégradé bleu
        * chaque case a une bulle d'aide donnant son nom, ainsi que le sort mis en réserve le cas échéant
    * déplacements au click sur les cases adjacentes à la case actuelle sur la carte
    * rappel des compétences draconiques
    * résolution des rencontres
    * version réduite du cadre *Compteurs* avec seulement les données intéressantes
    * cadres des sorts :
        * création, modification de sorts (la description pouvant être longue, elle se fait dans un format incluant quelques règles de base du format markdown, les règles markdown supportées sont rappelées)
        * une fois un sort sélectionné avec l'icône *oeil*, la partie lancement de sort est activée, et la carte affiche les cases du type nécessaire au sort ainsi que les bonus de case

# Evolutions

* Qui seront apportées :
    * bug fumer : il manque la perte d'endurance (hors blessure), à appliquer que si pas résisté
    * mise en réserve d'un sort : manque le bouton "mettre en réserve sans redescendre", cela consomme 1 point de rêve supplémentaire
    * plusieurs sets d'armure (ex : aventure, ville, habits)
    * heures à droite : mettre en vert l'heure actuelle
* Pas sûr :
    * terres médianes : navigation libre sans perte de fatigue ni déclenchement des sorts en réserve
    * cadre dernière information, phrase plus role-play (à fournir par le MJ)

# En cours

Dans la branche *pnjs*

Interface de PNJs pour le MJ pendant les phases de combat.

Pour la lancer, créer le fichier exécutable *PNJs.bat* contenant "start nw reve-de-dragon pnjs" à côté de *FeuillePerso.bat*