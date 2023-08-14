# MCQMaker Wiki Français

Bienvenue sur le wiki français de MCQMaker !

Cette page contient les informations nécessaires sur l'installation et l'utilisation de MCQMaker.

## Présentation

## Installation

### Installation Windows

Pour installer MCQMaker sous Windows, rendez-vous sur la page [releases](https://github.com/PaulCreusy/mcqmaker/releases) du répertoire et téléchargez la dernière version Windows fournie. Déplacez ensuite le fichier zip téléchargé dans le dossier dans lequel vous souhaitez installer MCQMaker et décompressez-le.

Entrez dans le dossier et démarrez l'application en double cliquant sur le fichier `MCQMaker.exe`.

### Installation MacOS

Pour installer MCQMaker sous MacOS, rendez-vous sur la page [releases](https://github.com/PaulCreusy/mcqmaker/releases) du répertoire et téléchargez la dernière version Linux fournie. Déplacez ensuite le fichier zip téléchargé dans le dossier dans lequel vous souhaitez installer MCQMaker et décompressez-le.

Entrez dans le dossier et démarrez l'application en double cliquant sur le fichier `MCQMaker`.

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

Il est également possible de modifier les dossiers utilisés par l'application mais vous pouvez également effectuer cette opération plus tard. Plus d'informations sont disponibles à la section [réglage des dossiers](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#r%C3%A9glage-des-dossiers).

### Les QCMs

##### Création d'un QCM

##### Import d'un QCM

##### Export d'un QCM

### Les classes

#### Création d'une classe

#### Principe de fonctionnement

#### Suppression des données

## Guide détaillé

### Mise à jour

### Menu principal

Voici le menu principal de MCQMaker, il vous permet d'accéder aux différents menus de l'application : 

- [Menu paramètres](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-des-param%C3%A8tres)
- [Menu de génération de QCM](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-de-g%C3%A9n%C3%A9ration-de-qcm)
- [Menu d'import de QCM](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-dimport-de-qcm)
- [Menu d'édition de la base de données](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-dimport-de-qcm)
- [Menu d'édition des classes](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-dimport-de-qcm)

![menu_principal](https://github.com/PaulCreusy/mcqmaker/assets/91625562/b59261bf-f4c9-42e5-a2cb-87fc3f24a8d4)

### Menu des paramètres

Pour changer les paramètres de l'application rendez-vous dans le menu **Paramètres** en cliquant sur la roue dentée en bas à droite de l'écran.

![menu_paramètres](https://github.com/PaulCreusy/mcqmaker/assets/91625562/da73bb79-7bdc-465f-9b4b-de8183f77427)

Depuis ce menu, vous pouvez changer la langue de l'application parmi celles proposées ainsi que les dossiers d'export de QCMs, de bases de données ainsi que celui de stockage des classes.

#### Réglage de la langue

Pour changer la langue cliquez sur le bouton de sélection de la langue et choisissez celle que vous désirez. Pour le moment deux langues sont disponibles, l'anglais et le français. Un pop-up de confirmation vous demandera ensuite de valider votre choix. La validation déclenchera la fermeture de l'application et la langue choisie sera appliquée au prochain démarrage

> ℹ️ **Changement de langue**  
> Le changement de langue entraînera la fermeture de l'application et toutes les données en cours de manipulation non sauvegardées seront perdues.

#### Réglage des dossiers

Par défaut, MCQMaker crée ses propres dossiers pour contenir les données de classe, les questions des QCMs et les QCMs générés, au même endroit que celui où se trouve l'exécutable de l'application. Néanmoins afin d'offir à l'utilisateur plus de flexibilité, il est possible de changer ces dossiers par défaut.

Pour ce faire, créez un nouveau dossier à l'endroit désiré et cliquez ensuite sur le bouton de modification du dossier que vous souhaitez changer. Un explorateur de fichier s'ouvrira alors, vous permettant de sélectionner le dossier.

### Menu de génération de QCM

### Menu d'import de QCM

### Menu de création de QCM

### Menu de gestion des classes

## Divers

### Utiliser ChatGPT
