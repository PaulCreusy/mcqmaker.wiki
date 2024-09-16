# MCQMaker Wiki Français

Bienvenue sur le wiki français de MCQMaker !

Cette page contient les informations nécessaires sur l'installation et l'utilisation de MCQMaker.

## Présentation

MCQMaker est un logiciel avec une interface graphique qui vous permet d'importer, de créer, de modifier et de gérer des QCM dans différents formats tels que txt, docx, pdf ou xml pour Moodle. Il est conçu pour faciliter et accélérer la création et la gestion des QCM pour les enseignants.

> :warning: **Avertissement**  
> MCQMaker n'est pas un logiciel d'apprentissage à l'aide de QCMs, d'autres très bons outils existent déjà dans ce domaine comme Anki ou bien Quizlet. Son objectif est de proposer à ses utilisateurs une manière simple et rapide de générer sous toutes sortes de formats des QCMs à l'aide de fichiers de questions.

Un cas d'utilisation possible serait, par exemple, un professeur de langue qui souhaiterait donner à ses élèves toutes les semaines un QCM avec 10 questions de grammaire, 10 de vocabulaire et 10 de culture civilisationnelle. Avec MCQMaker, il est possible de créer un fichier de questions correspondant à chacune de ces catégories avec 100 questions dans chaque fichier. L'application permet ensuite au professeur de créer une configuration qui indique qu'il faut générer un QCM avec 10 questions de chaque catégorie, les mélanger entre elles mais en gardant des parties distinctes et en les sauvegardant pour éviter de donner deux fois la même question aux élèves. Le QCM peut ainsi être généré chaque semaine en quelques clics une fois les questions préparées et exporté par exemple au format docx de Word avec la mise en forme décidée par le professeur. Si le professeur souhaite utiliser des QCMs déjà existants, tels que des annales de concours, il peut importer les questions directement dans MCQMaker à l'aide d'un menu dédié depuis un PDF par exemple.

## Installation

### Installation Windows

Pour installer MCQMaker sous Windows, rendez-vous sur la page [releases](https://github.com/PaulCreusy/mcqmaker/releases) du répertoire et téléchargez la dernière version Windows fournie. Déplacez ensuite le fichier zip téléchargé dans le dossier dans lequel vous souhaitez installer MCQMaker et décompressez-le.

Entrez dans le dossier et démarrez l'application en double cliquant sur le fichier `MCQMaker.exe`.

### Installation MacOS

Pour installer MCQMaker sous MacOS, rendez-vous sur la page [releases](https://github.com/PaulCreusy/mcqmaker/releases) du répertoire et téléchargez la dernière version Linux fournie. Déplacez ensuite le fichier zip téléchargé dans le dossier dans lequel vous souhaitez installer MCQMaker et décompressez-le.

Entrez dans le dossier et démarrez l'application en double cliquant sur le fichier `MCQMaker`.

Lors de la première utilisation, une pop-up d'avertissement peut apparaître en bloquant le démarrage. Cela se produit car MCQMaker n'a pas encore été officiellement certifié par Apple. Pour éviter cela, faites un clic droit sur le fichier `MCQMaker` et cliquez sur `Ouvrir`, puis ouvrir à nouveau quand la pop-up s'ouvre.

Vous pouvez ensuite glisser et déposer MCQMaker dans vos applications.

### Installation Linux

Pour installer MCQMaker sous Linux, rendez-vous sur la page [releases](https://github.com/PaulCreusy/mcqmaker/releases) du répertoire et téléchargez la dernière version Linux fournie. Déplacez ensuite le fichier zip téléchargé dans le dossier dans lequel vous souhaitez installer MCQMaker et décompressez-le.

Entrez dans le dossier et démarrez l'application en double cliquant sur le fichier `MCQMaker`.

### Installation du répertoire Github

#### Cloner le répertoire

> ⚠️ **Attention**  
> Avant de réaliser cette procédure, gardez en tête que celle-ci est surtout destinée aux développeurs voulant consulter ou éditer le code de l'application ou aux utilisateurs pour lesquels aucune version compilée n'est fournie. Python3 est nécessaire pour lancer le logiciel avec cette installation.

Pour installer le répertoire github sur votre ordinateur, il existe deux procédures possibles : la connexion par HTTPS ou bien par clé SSH.

La connexion HTTPS demandera votre identifiant et votre mot de passe github pour télécharger les données depuis le serveur alors que la procédure est automatique pour la clé SSH si vous en avez créé une au préalable. Vous trouverez plus d'informations sur les clés SSH et github sur cette [page](https://docs.github.com/fr/authentication/connecting-to-github-with-ssh). Si vous ne connaissez pas les clés SSH, la procédure HTTPS est recommandée.

Pour installer le répertoire en HTTPS, entrez la commande : `git clone https://github.com/PaulCreusy/mcqmaker.git`

Pour installer le répertoire en SSH, entrez la commande : `git clone git@github.com:PaulCreusy/mcqmaker.git`

#### Environnement virtuel

Pour gérer les packages de MQCMaker, vous voudrez peut-être utiliser un environnement virtuel. Dans le cas contraire, vous pouvez sauter cette étape.

Installez tout d'abord le package d'environnement virtuel pour Python avec la commande : `pip install virtualenv`

Créez ensuite l'environnement virtuel avec la commande : 
```bash
python -m virtualenv mcqmaker_venv
```

Pour le démarrer utilisez l'une des commandes suivante : 

- sous *Windows* : 
```bash
mcqmaker_venv\Scripts\Activate.ps1
```
- sous *MacOS* ou *Linux* : 
```bash
source mcqmaker_venv\bin\activate
```

#### Installer les packages requis

Pour installer les packages requis, rendez vous dans le dossier `mcqmaker` avec votre terminal et entrez la commande : 
```bash
pip install -r requirements.txt
```

#### Lancement

Pour lancer l'application, rendez vous dans le dossier `mcqmaker` avec votre terminal et entrez la commande : 
```bash
python3 MCQMaker.py
```

## Pour bien commencer

Cette section présente les principales fonctionnalités de l'application et les procédures à suivre pour les utiliser.

### Réglage de l'application

Avant de commencer à utiliser l'application, nous vous conseillons de régler la langue. Plus d'informations sont disponibles à la section [réglage de la langue](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#r%C3%A9glage-de-la-langue).

Il est également possible de modifier les dossiers utilisés par l'application mais vous pouvez effectuer cette opération plus tard. Plus d'informations sont disponibles à la section [réglage des dossiers](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#r%C3%A9glage-des-dossiers).

### Les QCMs

Afin de générer un QCM sous l'un des quatre formats d'export, txt, docx, xml et h5p, il faut tout d'abord créer la base de données. Pour cela il existe deux possibilités, soit en passant directement par le menu de [création de QCM](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#cr%C3%A9ation-dun-qcm), soit en [important un QCM](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#import-dun-qcm) déjà existant. Ensuite, vous pourrez [générer un QCM](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#export-dun-qcm) dans les formats d'export de votre choix en utilisant les bases de données que vous aurez créées.

#### Création d'un QCM

Pour créer un QCM, rendez-vous dans le menu `Créer un QCM`.

![Screenshot from 2023-08-14 09-53-59](https://github.com/PaulCreusy/mcqmaker/assets/91625562/7097023c-22b1-457e-8015-4a7fd14d8b30)

La première étape est de créer un dossier de questions. Ces dossiers ont pour but de faciliter le choix des fichiers dans les menus en permettant par exemple de les regrouper par thème. Plus d'informations sur la création de dossiers sont disponibles à la section [création de dossiers](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#cr%C3%A9ation-de-dossiers).

Choisissez ensuite `Nouveau` dans le second menu déroulant et entrez le nom de votre fichier de questions dans la zone de droite. Ne cliquez pas immédiatement sur `Sauvegarder la base de données`, cliquez sur les zones de textes nouvellement apparues pour entrer votre première question, ses différentes options et la bonne réponse. Vous pouvez ajouter autant de questions que vous le souhaitez. Plus d'informations sur ces opérations sont disponibles à la section [création de fichiers de questions](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais/#cr%C3%A9ation-de-fichiers-de-questions).

![Screenshot from 2023-08-14 10-43-08](https://github.com/PaulCreusy/mcqmaker/assets/91625562/e84d8e14-3b0f-436f-b9d9-a0135e03dc88)

> :pencil: **Navigation rapide**  
> Tous les menus de MCQMaker supportent l'usage de `Tab` et `Shift+Tab` pour passer à la case suivante ou à la case précédente. Cela peut vous permettre de rentrer vos questions beaucoup plus rapidement.

#### Import d'un QCM

Pour importer un QCM, rendez-vous dans le menu `Importer un QCM`.

![Screenshot from 2023-08-14 13-59-55](https://github.com/PaulCreusy/mcqmaker/assets/91625562/d2de9deb-f8b0-436d-b32b-f4fadad67e6a)

Vous pouvez ensuite copier-coller le texte à importer dans la zone de gauche ou bien charger un fichier en cliquant sur le bouton `Importer un QCM` juste au-dessus, le texte sera ensuite importé dans la zone dédiée pour que vous puissiez le modifier si besoin. Cochez si besoin la case `Réponses indiquées` si le texte contient les réponses du QCM. Cliquez ensuite sur le bouton `Lancer l'analyse` pour analyser votre texte et détecter les questions. Vous trouverez plus d'informations sur les types de format supportés pour l'analyse dans la section [formats supportés par l'analyse](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#formats-support%C3%A9s-par-lanalyse).

Le résultat s'affichera sous forme de texte dans la zone de droite. Vérifiez-le rapidement pour corriger les erreurs dans la zone de gauche si besoin. Vous pouvez alors, comme dans le menu de création de QCM, sélectionner un dossier et entrer un nom de fichier puis cliquer sur le bouton `Convertir en base de données`. Vous serez alors redirigé dans le menu de création de QCM avec toutes vos questions importées pour effectuer les dernières corrections.

![Screenshot from 2023-08-14 14-09-35](https://github.com/PaulCreusy/mcqmaker/assets/91625562/298ade3e-6e51-4abe-90fa-1d702612380c)

> :pencil: **Conseils pour faciliter l'analyse**  
> Faites attention à bien nettoyer le texte avant le texte avant import pour le rendre le plus régulier possible et enlever par exemple les phrases de consigne. Le résultat sera ainsi bien meilleur.


#### Export d'un QCM

> :pencil: **Bases de données par défaut**  
> MCQMaker est fourni avec plusieurs fichiers de questions de démonstration, nous vous conseillons de les utiliser pour vos premières manipulations afin de vous familiariser avec ce menu et les formats d'export.

Pour créer un QCM, rendez-vous dans le menu `Générer un QCM`.

![Screenshot from 2023-08-14 14-25-05](https://github.com/PaulCreusy/mcqmaker/assets/91625562/12d54e49-0626-4f62-9a6b-232704f0dca5)

Ce menu contient beaucoup d'options différentes mais toutes ne sont pas nécessaires pour une première utilisation. Cette section se concentrera sur l'essentiel, vous trouverez plus d'informations dans la section [menu de génération de QCM](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-de-g%C3%A9n%C3%A9ration-de-qcm).

Nous allons ici générer un QCM à l'aide des fichiers de démo présents dans MCQMaker. Commencez par rentrer un nom pour le QCM dans la zone dédiée en haut à gauche de l'écran. Sélectionnez ensuite le dossier `Demo MCQs` dans le menu déroulant `Choisir un dossier` puis sélectionnez l'un des fichiers de démo. Entrez le nombre de questions souhaité et cliquez sur le `+`. Ce nombre de questions peut ensuite être modifié dans la liste des fichiers utilisés qui apparaît en dessous. Vous pouvez maintenant réitérer l'opération avec un autre fichier, afin d'ajouter une nouvelle base de données de questions à votre QCM. Le nombre total de questions est affiché dans le menu de gauche et des cases à cocher vous permettent également de choisir de mélanger ou non les questions. Une fois tous les paramètres réglés, cliquez sur le bouton `Générer le QCM`.

![image](https://github.com/PaulCreusy/mcqmaker/assets/91625562/737a1d74-105f-4111-b2f4-c563e4f43bb5)

Une fenêtre apparaît alors avec le choix des formats d'export pour le QCM. Choisissez les formats désirés et cliquez sur `Lancer la génération`. Plus d'informations sur les formats de sortie sont disponibles dans la section [formats de sortie](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#formats-de-sortie).

Vous trouverez ensuite votre QCM dans un dossier portant le nom du QCM à l'intérieur de votre dossier d'export. Il s'agit par défaut du dossier `Export` présent dans le dossier de MCQMaker.

### Les classes

![image](https://github.com/PaulCreusy/mcqmaker/assets/91625562/90bcd890-ca8d-4abd-be84-864c67c577a4)

Dans MCQMaker les classes vous permettent de sauvegarder la liste des questions utilisées lors de la génération en sélectionnant une classe et cette option dans le menu de génération de QCM. Cela vous permet de générer plusieurs fois des QCMs avec le même fichier de questions pour les mêmes personnes en étant sûr que les mêmes questions ne seront pas données deux fois. En effet, en sélectionnant une classe avec des données dans le menu de génération de QCM, vous pourrez voir que le nombre maximal de questions diminue sur certains fichiers. L'explication est que certaines de ces questions ont déjà été utilisées et ne sont donc plus disponibles pour une génération future.

Ce menu vous permet de voir les données stockées dans vos classes et d'en créer de nouvelles. Vous trouverez plus d'informations à ce sujet dans la sections [menu de gestion des classes](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-de-gestion-des-classes).

## Guide détaillé

Cette section présente en détails toutes les fonctionnalités des menus de MCQMaker.

### Mise à jour

#### Mise à jour automatique

Pour mettre à jour MQCMaker, exécutez le programme `Update.exe` situé dans le dossier de MCQMaker. Indiquez que vous souhaitez effectuer la mise à jour et patientez quelques instants. Un popup vous indiquera que la mise à jour a bien été effectuée ou que vous possédez déjà la dernière version de MCQMaker.

#### Mise à jour manuelle

Si cette procédure de mise à jour automatique échoue, vous pouvez également effectuer une mise à jour manuelle de MCQMaker.

Il vous est également possible d'effectuer une mise à jour manuelle du logiciel si vous le souhaitez. Pour cela, rendez-vous sur cette [page](https://github.com/PaulCreusy/mcqmaker/releases) et téléchargez la version que vous voulez installer. Vous n'aurez ensuite qu'à remplacer les dossiers `data`, `Classes`, `Export`, `Question Database` et `Templates` pour ceux que vous utilisiez dans la version précédente, afin de récupérer toutes vos données antérieures.

### Menu principal

Voici le menu principal de MCQMaker, il vous permet d'accéder aux différents menus de l'application : 

- [Menu paramètres](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-des-param%C3%A8tres)
- [Menu de génération de QCM](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-de-g%C3%A9n%C3%A9ration-de-qcm)
- [Menu d'import de QCM](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-dimport-de-qcm)
- [Menu d'édition de la base de données](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-dimport-de-qcm)
- [Menu d'édition des classes](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-dimport-de-qcm)

![menu_principal](https://github.com/PaulCreusy/mcqmaker/assets/91625562/b59261bf-f4c9-42e5-a2cb-87fc3f24a8d4)

### Menu des paramètres

Pour changer les paramètres de l'application, rendez-vous dans le menu **Paramètres** en cliquant sur la roue dentée en bas à droite de l'écran.

![menu_paramètres](https://github.com/PaulCreusy/mcqmaker/assets/91625562/da73bb79-7bdc-465f-9b4b-de8183f77427)

Depuis ce menu, vous pouvez changer la langue de l'application parmi celles proposées ainsi que les dossiers d'export de QCMs, de bases de données ainsi que celui de stockage des classes.

#### Réglage de la langue

Pour changer la langue cliquez sur le bouton de sélection de la langue et choisissez celle que vous désirez. Pour le moment deux langues sont disponibles, l'anglais et le français. Une fenêtre de confirmation vous demandera ensuite de valider votre choix. La validation déclenchera la fermeture de l'application et la langue choisie sera appliquée au prochain démarrage.

> ℹ️ **Changement de langue**  
> Le changement de langue entraînera la fermeture de l'application et toutes les données en cours de manipulation non sauvegardées seront perdues.

#### Réglage des dossiers

Par défaut, MCQMaker crée ses propres dossiers pour contenir les données de classes, les questions des QCMs et les QCMs générés, au même endroit que celui où se trouve l'exécutable de l'application. Néanmoins, afin d'offir à l'utilisateur plus de flexibilité, il est possible de changer ces dossiers par défaut.

Pour ce faire, créez un nouveau dossier à l'endroit désiré et cliquez ensuite sur le bouton de modification du dossier que vous souhaitez changer. Un explorateur de fichier s'ouvrira alors, vous permettant de sélectionner le dossier.

### Menu de génération de QCM

![Screenshot from 2023-08-14 14-25-05](https://github.com/PaulCreusy/mcqmaker/assets/91625562/6718b83c-dc45-4761-838e-2fcb83d8d444)

#### Gestion des configurations

Les configurations vous permettent de sauvegarder des paramétrages de génération de QCM afin de les créer plus rapidement si vous souhaitez en réaliser plusieurs sur la même structure.

Vous pouvez sauvegarder une configuration une fois le QCM paramétré en cliquant sur le bouton `Sauvegarder la configuration`.

Vous pouvez charger une configuration cliquant sur le bouton `Charger une configuration` et en choisissant le fichier correspondant dans l'explorateur.

> :warning: **Sauvegarde de configuration**  
> Si vous ne sauvegardez pas votre configuration avant de générer un QCM, celle-ci disparaîtra juste ensuite.

#### Choix du template

Afin de permettre la génération en `docx`, sélectionnez le template Word que vous souhaitez utiliser. Un template par défaut a été fourni dans le dossier `Templates`, mais vous pouvez le modifier, en particulier son style, tant que les conventions suivantes sont conservées :
- pour afficher le titre du QCM, si vous souhaitez le spécifier, la syntaxe `{NAME_MCQ}` doit être utilisée.
- pour afficher la liste des questions, les indicateurs `### LIST_QUESTIONS_START ###`, pour indiquer le début de cette liste, et `### LIST_QUESTIONS_END ###`, pour indiquer sa fin, doivent être présents.
- pour chaque question, les conventions suivantes sont utilisées :
  - `{ID_QUESTION}` pour afficher le numéro de la question
  - `{QUESTION}` pour afficher la question
  - `{LIST_OPTIONS}` pour afficher toutes les options en colonne

#### Options de génération

Vous avez également la possibilité de personnaliser le QCM créé notamment à l'aide des trois cases à cocher :
- `Mélanger par parties` permet de mélanger les questions au sein d'un même fichier de la base de données.
- `Mélanger toutes les questions` permet de mélanger toutes les questions du QCM, que ce soit au sein d'un même fichier de la base de données ou entre ces fichiers.
- `Stocker les données dans la classe` permet d'enregistrer dans la classe sélectionnée les questions utilisées pour cette génération, ce qui permet d'éviter des doublons pour le prochain QCM.

#### Choix de la classe

Pour choisir une classe, cliquez sur le bouton `Choisir une classe` puis sélectionnez-la dans le menu déroulant. Cette action limitera automatiquement le nombre de questions des fichiers choisis pour correspondre au nombre de questions restantes pour la classe.

#### Sauvegarde dans les classes

Pour sauvegarder les données dans une classe, choisissez une classe et cochez la case `Stocker les données dans la classe`. Cette case est cochée par défaut quand une classe est choisie.

#### Formats de sortie

Les formats de sortie possibles sont :

- `txt`, un export en fichier texte très modulable.
- `h5p`, un format spécial pour l'exporter dans l'exercice [fill in the blanks](https://h5p.org/fill-in-the-blanks) ou bien [single choice set](https://h5p.org/single-choice-set) pour intégrer les questions dans un site web. Notez que pour exporter correctement en fill in the blanks, la question doit contenir `...` dans le texte.
- `xml`, un export pour Moodle.
- `docx`, un export sous Word facilement modifiable correspondant au template fourni par l'utilisateur.

> :information_source: **Génération sous format Word**  
> Le format `docx` n'est disponible que si vous avez sélectionné un template au préalable.

### Menu d'import de QCM

![Screenshot from 2023-08-14 13-59-55](https://github.com/PaulCreusy/mcqmaker/assets/91625562/5e2baf51-c4c6-4e97-a923-0519decc206c)

#### Formats de fichiers supportés en import

Les formats de fichiers supportés en import sont : 

- `PDF`
- `docx`
- `txt` ou tout autre format texte

#### Formats supportés par l'analyse

La fonction d'analyse de l'import a été créée dans le but d'être la plus pratique possible, elle ne demande donc pas de formatter le texte dans un format précis mais nécessite de respecter plusieurs points : 

- La mise en forme doit être la plus régulière possible, éviter les textes parasites entre les questions ou les changements de conventions.
- Si les réponses sont fournies, celles-ci doivent se trouver entre chaque question sur une ligne à part ou bien sur la même ligne que la question.
- Les réponses sont détectées soit par le numéro de la réponse, soit par leur contenu. Tout autre type de réponse ne marchera pas.
- Les questions ne doivent pas contenir de retour à la ligne.

> Exemple de format possible  
> 1. What region is Lille located in?  
>   a) Normandy  
>   b) Brittany  
>   c) Hauts-de-France  
>   d) Auvergne-Rhône-Alpes  

> Exemple de format possible  
> What region is Lille located in? a) Normandy b) Brittany c) Hauts-de-France d) Auvergne-Rhône-Alpes

> :information_source: **Exemple de fichier à importer**  
> La page [Import MCQ Example](https://github.com/PaulCreusy/mcqmaker/wiki/Import-MCQ-Example) contient un exemple de texte pouvant être utilisé pour un import de QCM.

### Menu de création de QCM

![Screenshot from 2023-08-14 09-53-59](https://github.com/PaulCreusy/mcqmaker/assets/91625562/b3a11408-fd31-4f3c-be1a-3185e06997b4)

#### Création de dossiers

Pour créer un dossier, cliquez sur `Nouveau` dans le menu déroulant des dossiers. Entrez ensuite le nom du dossier à créer puis cliquez sur `Créer le dossier`. Le nouveau dossier sera ensuite automatiquement sélectionné.

#### Suppression de dossiers

Pour supprimer un dossier, sélectionnez-le avec le menu déroulant et cliquez sur la poubelle à côté de son nom.

> :warning: **Attention**  
> Cette suppression est définitive et elle entraînera la suppression de tous les fichiers contenus dans ce dossier.

#### Création de fichiers de questions

Vous pouvez créer un fichier dans un dossier de la base de données à partir de ce menu ; pour cela, vous pouvez sélectionner le nom du dossier souhaité, puis choisir `Nouveau`. Vous pouvez ensuite spécifier le nom de ce nouveau fichier, qui ne soit pas un nom déjà pris par un fichier de ce même dossier, puis le sauvegarder avant ou après avoir inséré quelques questions dans la base de données à partir du menu du bas. Cette fonctionnalité est détaillée juste ensuite.

#### Edition d'un fichier de questions

![Screenshot from 2023-08-14 10-43-08](https://github.com/PaulCreusy/mcqmaker/assets/91625562/49cffd02-43a6-4295-aa1f-7149ac032063)

Vous pouvez éditer un fichier, que ce soit un nouveau ou un précédemment sauvegardé à l'aide de la partie inférieure de l'écran. Chaque question est affichée dans cette partie, en étant affectée à un numéro, et les choix de réponses possibles sont affichés en dessous, chacun associé à une case à cocher signifiant qu'il s'agit de la bonne réponse. Vous pouvez ajouter une option en cliquant sur le bouton `Ajouter une option` situé à la fin de la liste d'options déjà existantes.

Vous pouvez également supprimer une question en cliquant sur le bouton poubelle situé à la fin de chaque question. 

Vous pouvez finalement rajouter une question en cliquant sur le bouton `Ajouter une question` situé en bas de l'écran.

#### Détection des erreurs

Lors de la sauvegarde d'un fichier, plusieurs vérifications sont effectuées sur le contenu que vous aurez rentré :

- tout d'abord, une question où rien n'a été entré dans la zone de texte intitulée `Question` ne sera pas prise en compte, et donc non sauvegardée, même si des informations sont contenues dans les champs d'options.
- ensuite, un message d'erreur apparaîtra si aucune bonne réponse n'a été sélectionnée, interrompant la sauvegarde de la totalité de la base de données. L'utilisateur devra sélectionner une bonne réponse dans la question considérée puis sauvegarder à nouveau le fichier.
- finalement, une option vide ne sera pas considérée et donc non sauvegardée. S'il s'agissait de l'unique bonne réponse à la question, le même message d'erreur que précédemment sera affiché.

#### Suppression de fichiers de questions

Pour supprimer un fichier de question, sélectionnez-le avec les menus déroulants et cliquez sur la poubelle à côté de son nom.

> :warning: **Attention**  
> Cette suppression est définitive.

### Menu de gestion des classes

![Screenshot from 2023-08-14 14-51-31](https://github.com/PaulCreusy/mcqmaker/assets/91625562/79ac6284-2cd3-4c95-85d3-8e8d99c11f38)

#### Création de classe

La partie de droite de ce menu permet de créer une nouvelle classe, après avoir spécifié son nom dans la zone de texte correspondante. Vous ne pourrez pas créer une classe ayant le même nom qu'une classe déjà existante.

#### Classes existantes

La partie en haut à gauche du menu vous permet de sélectionner une classe déjà existante. Le contenu de la classe sélectionnée sera affiché dans la partie inférieure de la fenêtre. Pour chaque fichier de la base de données, le ratio du nombre de questions utilisées par rapport au nombre total de questions sera indiqué à côté. Vous pouvez réinitialiser les données de cette classe en cliquant sur le bouton dédié : cela signifie que toutes les questions de tous les fichiers de la base de données seront de nouveau accessibles à la classe.

> :warning: **Attention**  
> Réinitialiser les données d'une classe est une action irréversible.

## Annexes

Cette section contient quelques annexes et suggestions pour vous aider à exploiter MCQMaker à son plein potentiel.
<!--
### Utiliser ChatGPT
-->