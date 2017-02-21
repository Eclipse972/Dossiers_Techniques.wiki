C'est une partie que je ne maitrise pas. 
# Les paramètres
J'ai lu quelque part qu'une des première règle est "Ne pas faire confiance à l'utilisateur". Il n'y a que deux paramètres support et page qui peuvent être bidouillés. Dans un premier temps ils sont convertis en entier lors de leur extraction. Ensuite si la valeur est fantaisiste je renvoie vers une page du site. Pour le support on affiche la liste des supports. Pour la page on renvoie la page mise en situation.

# Les images
Si l’image n'existe pas elle est remplacée par un fichier pas2photo.png

# Les fichiers
Si le fichier dans le répertoire /fichier n'sxiste pas un lien vide est renvoyé.