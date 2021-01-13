# Géo-informatique et représentation 3D

L'idée de ce wiki est de partager les notions que nous avons acquises lors d'un TD avec notre professeur émérite Gilles Gesquières, à propos de la **représentation de données spatiales en 3D**. nous vous proposons donc un petit tutoriel pour réussir (on l'espère) à représenter des données spatiales en trois dimensions grâce à l'outil **iTowns**.

## iTowns : C'est quoi ? 

iTowns est un outil framework web Javascript/webGL pour la visualisation de données géographiques 3D. 
Un framework web est une infrastructure de développement, aussi appelé socle d'application, qui permet à un développeur de s'appuyer sur des fonctionnalités déjà créées pour coder son application cartographique. Pour iTowns, ce socle est principalement en Javascript, le langage de programmation web le plus courant.
> Si vous ne voyez pas trop de quoi il est question, il suffit de tester par vous-même pour voir le résultat et la qualité de cet outil, et le tutoriel que l'on vous propose en plus des ressources complémentaires vous facilitera la tâche, même aux grands débutants. 


[iTowns](http://www.itowns-project.org/) est développé grâce au partenariat entre l'IGN et Oslandia. Il est gratuit, peut être utilisé librement, et propose même un bon nombre d'[exemples](http://www.itowns-project.org/itowns/examples/index.html), de tutoriels et de documentation pour pousser au maximum l'utilisateur à maîtrise l'outil et le code.
Les exemples proposés vous motive à poursuivre ce tuto ? Commençons.

## Première étape : installation de NodeJS et de iTowns 👍 

### Serveur personnel à défaut de barmaid : NodeJS

Pour afficher notre représentation en 3D, nous avons besoin d'un serveur pour afficher notre petite application web que nous avons créée. 
Or, les serveurs sur internet sont majoritairement payant, et oui, il faut payer l'hébergement de son application... 
Une alternative est donc de créer un serveur sur son propre ordinateur. Il sera privé, donc seul votre PC pourra visualiser l'application, mais au moins l'application fonctionnera et pourra être visualisée.
 
Pour transformer notre ordi en petit serveur nous utilisons [NodeJS](https://nodejs.org/en/download/), et il faut donc que vous l'installiez.

### Framework d'iTowns 

Une fois NodeJS installé sur votre machine, il s'agit de récupérer le framework d'iTowns sur son [Git-Hub](https://github.com/iTowns/itowns).
Il vous suffit de cliquer sur le cadre code en vert et de télécharger le fichier zip. 

Vous pouvez dézipper le fichier où vous voulez.
Mais nous vous conseillons de copier ce fichier dans un répertoire proche de la racine du disque dur, avec donc le moins de répertoires intermédiaires. Par exemple comme ceci : 

    C:\3DMap\itowns-master

### installation du framework 

L'installation de iTowns va se dérouler dans le terminal de commandes de votre OS. On utilise windows, mais il suffira d'adapter les commandes pour Linux ou Mac si vous utilisez un de ces systèmes d'exploitation. 

Nous commençons donc par lancer le terminal de commande de windows :
1. soit dans la **barre de recherche** 
2. soit en utilisant **windows + R**, et en écrivant **cmd** pour commande dans la fenêtre.

La fenêtre du terminal apparaît. 

Le terminal a un fonctionnement qu'il faut bien appréhender pour réussir sans accros son installation. 
Il faut en effet indiquer à votre terminal où doit être appliqué ce que vous lui demandé, comme lorsque nous programmons un gps pour se déplacer. 
Par défaut le terminal vous propose de travailler sur le répertoire dédié à vos informations utilisateurs, bien loin de l'endroit où vous avez collé votre framework. 

La commande **cd** vous permet de naviguer au sein de votre disque dur pour accéder directement au répertoire avec lequel vous souhaitez travailler. Par exemple en tapant : 

    cd C:\3DMap\itowns-master

Si vous travaillez sur un autre disque dur, il suffit de taper ceci pour vous déplacer dessus : 

    D:

Le terminal vous affiche en début de ligne le répertoire cible et il se modifie après chacune des commandes présentées. 

Il s'agit désormais de travailler sur le répertoire contenant notre framework. On va lancer l'installation de celui-ci via la fonction npm : 

    npm install

Diverses informations apparaissent à l'écran, comme des barres de chargement, mesurant l'avancé de l'installation des différents composant de notre framwork. A la fin du processus, vous êtes censés avoir la confirmation de l'installation du framework. Il n'est pas impossible que des messages d'avertissement apparaissent comme **WARN**, mais ils ne présentent pas ou peu de risques pour la suite. 

Si vous avez des messages d'erreur de type **ERRO**, il peut y avoir plusieurs raisons : 
1. Vous avez nommé un de vos répertoire sensiblement comme celui du framework, ce qu'il vaut mieux éviter dans l'absolue.
2. Vous avez un conflit de droit d'écriture sur votre disque dur. Windows protège en effet un maximum l'écriture et l'installation de fichiers sur le disque dur où il est lui-même installé pour éviter qu'il soit corrompu par un programme externe. 

Pour ce dernier point, il faut que vous donniez le droit à votre programme de réaliser cette installation. Veillez premièrement à ce que votre session soit administrateur. 
Ensuite sachez que Windows connait les répertoires pouvant être modifiés par des programmes externes, il faut donc appliquer cette [méthode](https://youtu.be/M2BWTJXDJXY) pour donner ce droit de modification et d'écriture à vos programmes. 

Enfin, si vous possédez un second disque dur sur votre ordinateur, celui-ci est normalement exempté de restrictions de droit, et il suffira de déplacer votre répertoire dessus pour installer le framework d'iTowns.



     



