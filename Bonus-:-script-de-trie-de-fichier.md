# Description du script
Si je faisais un résumé simple de ce script ce serait un gestionnaire de fichiers qui permet de déplacer des fichiers d'un dossier source à un dossier destination. Si on va plus dans les détails, j'ai utilisé le CLI (interface en ligne de commande) click qui me permet de définir des décorateurs à une fonction qui agissent sur celle-ci comme des paramètres. Il permet l'utilisation de paramètres lors du lancement du script avec une interface d'aide. Pour ce qui est de la gestion des fichiers j'ai utilisé 2 bibliothèques, os et shutil qui sont toutes les deux très utiles pour la modification et le déplacement de fichier. os sera plus utilisé pour vérifier si des fichiers existent déjà ou pour donner les chemins d'accès aux différents fichiers et dossiers. shutil sera quand à lui utilisé pour déplacer les fichiers du dossier source au dossier destination. En clair mon script permet le déplacement de plusieurs fichiers contenu dans un dossier source vers un dossier destination, tout cela via un CLI clair et documenté avec des informations sur les paramètres possible.

# Pourquoi l'utilisation de ces librairies ?
## Pour la librairie click
J'ai voulu m'exercer à l'utilisation des décorateurs et pour cela j'ai trouvé la bibliothèque click qui permet de créer des applications CLI (interface en ligne de commande). Les CLI sont très souvent utilisés pour exécuter des programmes et effectuer des tâches liées au système d’exploitation (OS), comme la création et la gestion de fichiers. Ce sont des compétences très pratique en python.
## Pour la librairie os et shutile
Sachant que nous avons déjà utilisé la librairie os dans les tps du cours et qu'elle est très souvent sitée lorsque l'on parle d'utiliser les fonctionnalités dépendantes d'un système d'exploitation.
# Mode d'emploie 
Lorsque l'on va lancer le script avec l'aide de la commande python on va pouvoir passer en paramètre un fichier source, un fichier destination et une option disant ce que l'on veut faire. Comme ceci :  
![image](https://github.com/He202120/DEVII-Charlier-Martin/assets/92528729/73f07a52-9f3d-4b18-a20c-fe292edd6849)  
l'option --help va nous renvoyé le menu d'aide avec les options possibles. Comme ceci :  
![image](https://github.com/He202120/DEVII-Charlier-Martin/assets/92528729/0501c913-b1ee-4bc1-8ea4-f14598c8d192)  
A vous de voir ce que vous voulez faire comme option.
# Gestion des erreurs
Pour ce qui est de la gestion des erreurs j'ai du importer le module click.testing de la librairie CliRunnerqui me permet de tester les décorateurs implémentés par la bibliothèque click. Les testes sont effectués sur les différentes fonctions du script le tri,suppression,tri par numéro. Le coverage était de 90 % lors de mes testes.  
![image](https://github.com/He202120/DEVII-Charlier-Martin/assets/92528729/30f71a92-17a2-4302-aee4-8a9a7660de2d)
# Lien vers le code
[Script-tri](https://github.com/He202120/DEVII-Charlier-Martin/blob/main/Script-Tri.py)  
[Script-tri-test](https://github.com/He202120/DEVII-Charlier-Martin/blob/main/Test-Script-tri.py)
# Sources utilisées
### Pour le script
*  https://www.youtube.com/watch?v=MpdNDNTb9lE
*  https://www.youtube.com/watch?v=riQd3HNbaDk&t=4s
*  https://www.youtube.com/watch?v=ckReOQyrqB0
*  https://www.youtube.com/watch?v=8F0JkL94bo4
### Pour la gestion des erreurs
*  https://click.palletsprojects.com/en/7.x/testing/
*  https://stackoverflow.com/questions/53203500/unittest-for-click-module



