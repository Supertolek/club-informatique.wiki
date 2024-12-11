# Comment fonctionne Github?

**Github** est un site web pour rendre son code accessible à tous et pour travailler dessus en équipe.

**Github utilise le gestionnaire de versions **git**, qui est le plus répandu pour ce cas d'utilisation.

## Qu'est-ce que git?

Git est un gestionnaire de versions, c'est-à-dire qu'il enregistre plusieurs versions d'un répertoire à des moments donnés.

Git utilise un système de **branches** pour pouvoir apporter des modifications sans tout de suite les appliquer au projet initial.  
Le projet principal est contenu dans la branche **main**. C'est cette branche que vous voyez lorsque vous accédez à un répertoire Github.

### Comment fonctionnent les branches?

Les branches d'un répertoire Github peuvent être visualisées sous forme d'un arbre.

![mermaid-diagram-2024-11-30-151222](https://github.com/user-attachments/assets/51d18122-05c6-4186-bc1c-449be17df445)

L'arbre commence par la branche main, et lors de la création d'une branche, on voit un trait qui part sur le côté pour revenir dans la branche main.  
Dans chaque branche, il y a plusieurs points représentant chaque commit.

C'est ainsi que les modifications sont ajoutées.

### Comment utiliser git?

⚠️Avant tout, il faut créer un fork du répertoire.

Git s'utilise initialement avec la ligne de commande (cmd).  
Il y a beaucoup de commandes disponibles, mais les plus importantes sont:
- `git clone`
- `git commit`
- `git branch`
- `git checkout`

Tout d'abord, lorsqu'on utilise git, il faut créer une copie du répertoire sur son ordinateur.  
C'est à ça que sert la commande `git clone`. Elle s'écrit `git clone https://site_web.com/chemin/du/répertoire.git`.  
Pour créer une copie de ce répertoire, il faut donc écrire `git clone https://github.com/Supertolek/club-informatique.git`.

Ensuite, on peut continuer avec Visual Studio Code, qui donne une interface à git.

### Les commit

Pour enregistrer une version du programme, il faut faire un commit, qui possède un titre et une description.  
Ce commit aura enregistré les modifications localement, mais pas sur le répertoire en ligne.  
Pour mettre à jour le répertoire en ligne, il faut faire un push:  
Dans vs code, dans la section source control, cliquer sur les ... et choisir l'option push.  
Pour mettre à jour le répertoire local, il faut aller au même endroit et choisir pull.  
_L'option sync fait les deux en même temps_

Pour appliquer les modifications dans le répertoire hôte, il faut faire une pr (pull request).

## Autres éléments utiles

La commande git remote (à exécuter dans un dossier): initialise juste le dossier git depuis un répertoire distant, à utiliser si clone a mal fonctionné ou si le dossier git a été supprimé.