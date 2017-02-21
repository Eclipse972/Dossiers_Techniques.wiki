# Classe menu
Fichier: classe_menu.php

Le menu est afficher sur la gauche dans la page dans la balise nav. Il n'est que sur deux niveaux car j'estime qu'il n'y a pas besoin de plus.

## Les variables
- dossier: dossier du support
- T_item: tableau associatif de la forme identifiant => texte pour les items des deux niveaux
- T_page: tableau associatif de la forme identifiant => page pour la page associée à chaque identifiant. C'est le script qui sera lancé lorsqu'on appuie sur le texte du menu.
- id_item_courant: utilisé lors de la construction de l’arborescence
- id_sous_item_courant: idem

Les quatre dernières variables utilisent la numérotation de Sosa-Stradonitz qui permet d'avoir une numéro unique pour repérer chaque noeud dans un arbre binaire. De plus tout arbre peut être transformé en arbre binaire. Ces deux propriété permettent d'avoir un identifiant pour chaque noeud de n'importe quel arbre.


## Les méthodes
### Constructeur: Menu($dossier)
$dossier: dossier du support dans lequel se trouve le script qui va construire le menu.
Les tableaux sont vidés et les identifiants id_item_courant initialisé.
Ensuite le script creation_menu.php est chargé. C'est lui qui rempli les tableaux T_item et T_page.

### Ajoute_item($page, $texte)

### Ajoute_sous_item($page, $texte)

### Afficher_menu($id_item_selectionne)

### Afficher_sous_menu($id_racine,$id_item_selectionne)
# Classe support
Fichier: classe_support.php
L'objet support contient le minimum d'information à connaitre sur le support.
## Les variables
- nom: nom complet du support
- pti_nom: nom raccourci utilisable comme nom de fichier (pas de caractère accentué, ni d'espace, ...)
- image: image du support qui sera entre autre comme logo dans chaque page du dossier technique du support.
- dossier: dossier ou se trouve tout les script et autres fichier de ce suppory.
- du: Contient le texte pour l'article du. Si le support est du genre féminin il contient "de la ". Si le support commence par une voyelle il contient "de '". Cette variable utilisée dans le titre du dossier technique.
- le: analogue à la variable du.
- menu: menu associé au support. Voir la classe menu.

## Les méthodes
### Constructeur Support($nom, $pti_nom, $dossier, $du  = 'du ', $le = 'le ')
les paramètres
- nom: nom du support
- pti_nom: nom du support compatible avec un nom de fichier. Il doit être court sans espace et se limite au chifres et aux lettres.
- dossier: nom du dossier uù se trouvent tous les fichiers relatifs au support.
- du: article "de" du support. Sa valeur par défaut est 'du '.
- le: article "le" du support. Sa valeur par défaut est  = 'le '.

### Afficher_dessin_densemble()
### Afficher_eclate()
### Afficher_menu()
### Image()
### Titre()
### Execute($script)
### Afficher_nomenclature()
### Page_existe($id)

Remarque: J'ai pris le parti de ne stocker que les données indispensables. Les autres données sont générées à la volée grâce à des scripts. Ces scripts sont stockés dans le répertoire du support.