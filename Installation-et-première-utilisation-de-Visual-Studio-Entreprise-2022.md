<h1>1. Installation et configuration de Visual Studio</h1>

<h2>1A. Télécharger Visual Studio Entreprise 2022</h2>
Le but est de travailler avec "Visual Studio Entreprise 2022".<br>
Cette étape de téléchargement part du principe que vous avez un abonnement Azure.<br>
Vous pouvez le récupérer avec votre compte Azure. Une fois connecté, cherchez le service "Education" (si vous ne le trouvez pas, sélectionnez "Tous les services" puis recherchez "Education") cliquez dessus puis sélectionnez "Logiciels" (dans les ressources pédagogiques). Vous devriez voir environ 90 logiciels (si vous n'en avez que 5, c'est que votre compte n'est pas reconnu : vérifiez que vous vous êtes connecté avec l'adresse mail donnée lors de votre inscription au CNED). Triez sur les noms (en cliquant sur l'entête de la colonne) et sélectionnez "Visual Studio Entreprise 2022". À droite, cliquez sur "Afficher la clé" et notez-la : vous en aurez besoin plus tard. Cliquez sur "Télécharger".<br>
Si votre compte Azure n'est pas encore activé alors que vous êtes inscrit au CNED depuis plus d'une semaine, contactez le service client ou, laissez un message dans la zone d'échange de la matière, si elle est disponible.<br><br>

<strong>Important :<br>
Ne téléchargez pas une autre version que celle préconisée ("Visual Studio Entreprise 2022" qui peut aussi porter le nom "Visual Studio Entreprise Edition 2022") car vous risqueriez de rencontrer des difficultés par la suite. 
Donc, ne téléchargez PAS "Visual Studio Code" ou "Visual Studio Community" ou "Visual Studio Mac" ou une version spécifique C++.</strong>

<h2>1B. Installer Visual Studio</h2>
Double cliquez sur le fichier téléchargé pour lancer l'installation.<br>
Si une fenêtre s'ouvre de déclaration de confidentialité (ou toute autre fenêtre demandant une confirmation), cliquez sur "Continuer"  (ou tout autre bouton qui permet de poursuivre l'installation).<br>
Dans la fenêtre qui s'ouvre, onglet "Charges de travail", sélectionnez juste "Développement .NET Desktop" et, à droite, gardez de ce qui est coché mais surtout, contrôlez que "Outils de développement .NET Framework 4.8" est coché (vous pouvez voir le nom complet en mettant la souris dessus sans cliquer).<br>
Inutile de modifier les informations des autres onglets. Cliquez sur "Installer". Attendez la fin de l'installation (c'est assez long). Si une fenêtre s'ouvre proposant de se connecter, créer un compte ou ignorer, alors c'est que vous êtes déjà à l'étape 1 du "1C. Créer un projet" : allez directement à cette étape (un peu plus loin).<br>
Normalement une fenêtre s'ouvre "Installation effectuée" : cliquez sur OK.<br>
Vous pouvez ensuite fermer "Visual Studio Installer".

<h2>1C. Créer un projet</h2>
S'il ne s'est pas lancé automatiquement après l'installation, lancez Visual Studio Entreprise 2022.

<h3>Étape 1 : fenêtre de connexion</h3>
Lorsque la première fenêtre apparait, cliquez directement sur "Ignorer pour le moment". Plus loin, vous verrez comment enregistrer le produit afin de ne plus avoir cette demande et surtout pour ne pas être limité dans l'utilisation de Visual Studio.<br>
En effet, Visual Studio Entreprise est un produit commercialisé. C'est grâce à l'abonnement souscrit par le CNED que vous pouvez le récupérer gratuitement, dans le cadre de votre formation.

<h3>Étape 2 : personnaliser votre expérience Visual Studio</h3>
La nouvelle fenêtre permet de paramétrer l'environnement.<br>
Au niveau du combo "Paramètres de développement", sélectionnez "C#" puisque tous les projets seront faits dans ce langage.<br>
Il est possible de choisir l'aspect graphique de la fenêtre, plus précisément les couleurs : vous pouvez garder le choix par défaut ou prendre un autre choix. Vous pourrez changer cette configuration par la suite.<br>
Cliquez ensuite sur "Démarrer Visual Studio".

<h3>Étape 3 : ouverture ou création d'un projet</h3>
Lors des prochaines ouvertures de "Visual Studio", les 2 étapes précédentes ne seront plus demandées. Vous arriverez directement à cette étape.<br>
Pour vous en persuader, fermez Visual Studio et ouvrez-le à nouveau.<br>
À cette étape, il est possible, entre autres, d'ouvrir un projet existant, d'ouvrir un dossier ou bien sûr de créer un nouveau projet.<br>
Cliquez sur "Créer un projet" (en bas à droite).

<h3>Étape 4 : choix du type de projet</h3>
Il existe un grand nombre de types de projets.<br>
Nous n'allons travailler qu'avec deux types de projets : d'abord les applications console en C# et, plus tard, les applications "Windows Forms" en C#.<br> 
Pour le moment, regardez juste la liste proposée et ne faites aucune sélection.

<h3>Étape 5 : aide au choix du type de projet</h3>
Il est possible de sélectionner un type de projet directement dans la liste, mais il est aussi possible d'affiner la sélection en utilisant les 3 combos (listes déroulantes).<br>
Dans le premier combo, sélectionnez le langage (C#). Dans le troisième combo, sélectionnez le type de projet (Console).<br>
Remarquez que maintenant, la liste est réduite et contient, entre autres, l'élément : "Application console (.NET Framework)". Attention, sélectionnez bien celle qui porte ce nom complet, et pas juste "Application console".<br>
Après avoir cliqué sur le bon type de projet, cliquez sur "Siuvant".

<h3>Étape 6 : choix du nom et du chemin du projet</h3>
Il reste enfin l'étape où il faut donner un nom au projet et préciser son emplacement.<br>
Dans la zone de texte "Nom du projet", tapez "testConsole". Les noms de projets sont libres. Il faut cependant éviter les espaces, accents et caractères spéciaux (excepté – et _).<br>
Au niveau "Emplacement", cliquez sur "..." et sélectionnez un dossier, préalablement créé sur votre disque, dans lequel vous allez placer vos projets. Au moins vous saurez où se trouvent tous vos projets "Visual Studio". Il est conseillé de créer un dossier proche de la racine du disque et avec un chemin simple (noms des dossiers sans espace, ni accent, ni caractères spéciaux, excepté -et _), par exemple "C:\projetsVisualStudio2022".<br>
Dans la partie "Infrastructure", si ".NET Framework 4.8" n'est pas sélectionné par défaut, sélectionnez-le dans la liste.<br>
Ne modifiez pas les autres informations et cliquez sur "Créer"

<h2>1D. Fenêtre initiale du projet</h2>
Suite à la demande de création du projet, la fenêtre de travail apparait.

<h3>Contenu de la fenêtre</h3>
La fenêtre contient :<br>
— une zone principale contenant le code du fichier Program.cs ;<br>
— une zone à droite "Explorateur de solutions" contenant la liste des fichiers de la solution (on peut voir le fichier Program.cs) ;<br>
— en haut, les menus et icônes de raccourcis qui seront présentés au fur et à mesure des besoins.<br>
Les différentes zones peuvent être déplacées, ouvertes, fermées, adaptées en taille. L'affichage des différentes zones peut être demandé avec le menu "Affichage".

<h3>Notion de bloc de code</h3>
Une partie du code a déjà été automatiquement générée. Les différents éléments d'un projet seront expliqués en temps utile, mais pour le moment, sachez juste qu'un programme se découpe en blocs, repérables par un entête de bloc et des accolades (ouvrantes et fermantes) pour déterminer le contenu du bloc.

<h3>Notion d'indentation</h3>
Chaque bloc peut contenir d'autres blocs : dans ce cas, vous pouvez remarquer des décalages vers la droite. Cela permet de mieux repérer qui contient quoi.<br>
En programmation, ces décalages s'appellent aussi des "indentations". Normalement l'IDE les gère automatiquement, mais il faudra cependant surveiller qu'elles sont toujours correctes. L'ordinateur ne fait pas attention aux indentations quand il exécute un programme (sauf pour certains langages comme le Python), mais il est important de les respecter car sinon un programme devient vite illisible pour un programmeur.

<h3>Où écrire votre code</h3>
À partir du code généré dans le cas d'une application console, le code que vous allez ajouter doit pour le moment être écrit dans les accolades du bloc "static void Main(string[] args)".<br>
Il est bien sûr possible d'ajouter des lignes vides entre les accolades pour écrire le code. Vous le verrez plus loin.

<h2>1E. Enregistrer le produit</h2>
Avant de poursuivre, il est conseillé d'enregistrer la clé de Visual Studio pour pouvoir travailler tranquillement.<br>
— Allez dans le menu Aide > A propos de Microsoft Visual Studio.<br>
— En haut à droite, cliquez sur "Etat de la licence".<br>
— Dans la partie droite, cliquez sur "Déverrouiller avec une clé de produit".<br>
— Collez la clé récupérée sur Azure et cliquez sur "Appliquer".<br>
— Normalement, vous devriez obtenir le message "Licence : Clé de produit appliquée".<br>
— Cliquez sur "Fermer".


<h1>2. Premier programme</h1>
Vous allez écrire un premier petit programme.

<h2>2A. Écrire du code</h2>

<h3>Indentation</h3>
Placez le curseur à droite de l'accolade ouvrante sous "static void Main(string[] args)" et validez. Normalement une ligne a été insérée et le curseur s'est automatiquement décalé vers la droite pour respecter l'indentation (on est à l'intérieur d'un bloc).

<h3>Autocomplétion</h3>
Écrivez le code suivant dans les accolades du 'Main' et remarquez qu'en tapant le code, l'éditeur propose au fur et à mesure différentes possibilités pour vous aider lors de la frappe : c'est "l'autocomplétion".<br>
Vous pouvez à chaque fois finir de taper ou sélectionner dans la liste (ou valider pour sélectionner le choix en cours) : cela évite les fautes de frappe et cela permet aussi de savoir ce que vous avez le droit d'écrire.<br><br>

![img1](https://github.com/user-attachments/assets/75be5e5d-7d46-40cf-b614-f42fc5203851)

<h3>Sensibilité à la casse</h3>
C# est sensible à la casse : il fait la distinction entre minuscule et majuscule. Exemple : "Console" est différent de "console".

<h3>Explication du code</h3>
Console.WriteLine(...) permet de demander un affichage.<br>
Console.ReadLine() permet d'attendre une saisie au clavier (ici, c'est juste pour éviter que la fenêtre de commande se ferme juste après l'affichage).<br>
Le ";" en fin de ligne marque la fin d'une instruction. Chaque bloc est en effet composé d'autres blocs et/ou d'instructions.

<h3>Sauvegarde</h3>
Pensez à régulièrement enregistrer votre travail. Voici les différentes méthodes :<br> 
— menu "Fichier > Enregistrer (Program.cs, ou enregistrer tout)" ;<br>
— icône de la disquette (enregistre le fichier actuellement ouvert et sélectionné) ;<br>
— icône de la double disquette (enregistre tous les fichiers du projet) ;<br>
— plus rapidement en utilisant le raccourci clavier CTRL-S pour enregistrer le fichier actuellement ouvert.<br>

<h3>Exécution</h3>
Exécutez le programme en cliquant sur la flèche verte suivie du mot "Démarrer". Une fenêtre de commande doit s'ouvrir avec "premier test" affiché. Appuyez sur n'importe quelle touche, la fenêtre va se fermer.<br>
Si la fenêtre ne se ferme pas mais affiche un message précisant que le programme est terminé, alors cela vient d'un paramétrage qu'il est possible de changer mais vous pouvez aussi laisser ainsi : il suffit d'appuyer une touche pour fermer la fenêtre (comme le message l'indique).

<h2>2B. Corriger les erreurs de compilation</h2>
Visual Studio est capable de repérer des erreurs faites lors de la saisie du code, lorsque celui-ci ne respecte pas la syntaxe du langage.

<h3>Avertissement dans le code</h3>
Imaginons que vous ayez fait une erreur, en oubliant le point-virgule de la fin de la seconde ligne (enlevez-le). Vous remarquez qu'un petit soulignement rouge en forme de vague est apparu à l'endroit de l'erreur.

<h3>Avertissement dans la liste des erreurs</h3>
De même, dans la fenêtre du bas, le message d'erreur apparait "; attendu", en précisant le nom du fichier et du projet. Si vous ne voyez pas cette fenêtre, allez dans le menu "Affichage > liste d'erreurs".<br>
Si vous double-cliquez sur cette ligne d'erreur, le curseur se place automatiquement sur la ligne de code concernée. Vous pouvez aussi voir le message d'erreur en mettant la souris sur la vague rouge, sans cliquer.

<h3>Avertissement lors de l'exécution</h3>
Sans corriger l'erreur, enregistrez et lancez l'exécution.<br>
Vous allez obtenir la fenêtre d'information, vous avertissant de la présence d'erreurs. Vous pouvez soit exécuter la version précédente qui n'avait pas d'erreur (avec "oui") soit refuser d'exécuter (avec "non"). Il faut toujours choisir "Non" afin de corriger les erreurs avant de tester à nouveau (et surtout NE PAS cocher "Ne plus afficher cette boite de dialogue"). Remettez le point-virgule manquant, enregistrez et faites un nouveau test. Normalement tout doit fonctionner.