# MCQMaker French Wiki

Welcome to the French wiki for MCQMaker!

This page contains the necessary information about the installation and usage of MCQMaker.

## Presentation

MCQMaker is software with a graphical interface that allows you to import, create, modify, and manage multiple-choice questions (MCQs) in various formats such as txt, docx, pdf, or xml for Moodle. It's designed to facilitate and expedite the creation and management of MCQs for teachers.

> :warning: **Warning**  
> MCQMaker is not a learning software using MCQs; other excellent tools already exist in this field, such as Anki or Quizlet. Its goal is to offer its users a simple and quick way to generate MCQs in various formats using question files.

One possible use case might be a language teacher who wants to give their students a weekly MCQ with 10 grammar, 10 vocabulary, and 10 cultural questions. With MCQMaker, it's possible to create a question file corresponding to each of these categories with 100 questions in each file. The application then allows the teacher to create a configuration indicating the need to generate an MCQ with 10 questions from each category, mixing them while keeping distinct sections and saving them to avoid giving the same question to students twice. The MCQ can thus be generated weekly in a few clicks once the questions are prepared and exported, for example, in Word docx format with formatting decided by the teacher. If the teacher wishes to use existing MCQs, such as contest papers, they can import the questions directly into MCQMaker using a dedicated menu, for example, from a PDF.

## Installation

### Windows Installation

To install MCQMaker on Windows, visit the [releases](https://github.com/PaulCreusy/mcqmaker/releases) page of the repository and download the latest provided Windows version. Then, move the downloaded zip file to the folder where you want to install MCQMaker and extract it.

Navigate into the folder and start the application by double-clicking on the file `MCQMaker.exe`.

### MacOS Installation

To install MCQMaker on MacOS, go to the [releases](https://github.com/PaulCreusy/mcqmaker/releases) page of the repository and download the latest Linux version provided. Then, move the downloaded zip file to the folder where you want to install MCQMaker and extract it.

Navigate into the folder and start the application by double-clicking on the file `MCQMaker`.

### Linux Installation

To install MCQMaker on Linux, visit the [releases](https://github.com/PaulCreusy/mcqmaker/releases) page of the repository and download the latest Linux version provided. Then, move the downloaded zip file to the folder where you want to install MCQMaker and extract it.

Navigate into the folder and start the application by double-clicking on the file `MCQMaker`.

### Installation from Github Repository

#### Clone the Repository

> ⚠️ **Attention**  
> Before proceeding with this procedure, keep in mind that it's primarily intended for developers wanting to view or edit the application's code or for users for whom no compiled version is provided. Python3 is required to run the software with this installation.

To install the Github repository on your computer, there are two possible procedures: connecting via HTTPS or using SSH keys.

Connecting via HTTPS will require your GitHub username and password to download the data from the server, whereas the procedure is automatic for SSH keys if you have created one beforehand. You can find more information about SSH keys and GitHub on this [page](https://docs.github.com/fr/authentication/connecting-to-github-with-ssh). If you're unfamiliar with SSH keys, the HTTPS procedure is recommended.

To install the repository via HTTPS, enter the command: `git clone https://github.com/PaulCreusy/mcqmaker.git`

To install the repository via SSH, enter the command: `git clone git@github.com:PaulCreusy/mcqmaker.git`

#### Virtual Environment

You might want to use a virtual environment to manage the MQCMaker packages. Otherwise, you can skip this step.

Firstly, install the virtual environment package for Python with the command: `pip install virtualenv`

Then, create the virtual environment with the command:
```bash
python -m virtualenv mcqmaker_venv
```

To activate it, use one of the following commands:

- on *Windows*:
```bash
mcqmaker_venv\Scripts\Activate.ps1
```
- on *MacOS* or *Linux*:
```bash
source mcqmaker_venv\bin\activate
```

#### Installing Required Packages

To install the required packages, navigate to the `mcqmaker` folder using your terminal and enter the command:
```bash
pip install -r requirements.txt
```

#### Launching

To launch the application, go to the `mcqmaker` folder using your terminal and enter the command:
```bash
python3 MCQMaker.py
```

## Getting Started

This section introduces the main features of the application and the procedures to follow to use them.

### Application Setup

Before starting to use the application, we recommend adjusting the language. More information is available in the [language setting](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#r%C3%A9glage-de-la-langue) section.

It's also possible to modify the folders used by the application, but you can do this operation later. More information is available in the [folder settings](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#r%C3%A9glage-des-dossiers) section.

### MCQs

To generate an MCQ in one of the four export formats—txt, docx, xml, and h5p—you first need to create the database. There are two possibilities: either through the [MCQ creation menu](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#cr%C3%A9ation-dun-qcm) or by [importing an existing MCQ](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#import-dun-qcm). Then, you can [generate an MCQ](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#export-dun-qcm) in your preferred export formats using the databases you've created.

#### Creating an MCQ

To create an MCQ, go to the `Create an MCQ` menu.

![Screenshot from 2023-08-14 09-53-59](https://github.com/PaulCreusy/mcqmaker/assets/91625562/7097023c-22b1-457e-8015-4a7fd14d8b30)

The first step is to create a question folder. These folders aim to facilitate file selection in menus by, for example, allowing you to group them by theme. More information on folder creation is available in the [folder creation](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#cr%C3%A9ation-de-dossiers) section.

Next, choose `New` from the second dropdown menu and enter the name of your question file in the right zone. Instead of immediately clicking `Save the database`, click on the newly appeared text areas to enter your first question, its different options, and the correct answer. You can add as many questions as you want. More information on these operations is available in the [question file creation](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais/#cr%C3%A9ation-de-fichiers-de-questions) section.

![Screenshot from 2023-08-14 10-43-08](https://github.com/PaulCreusy/mcqmaker/assets/91625562/e84d8e14-3b0f-436f-b9d9-a0135e03dc88)

> :pencil: **Quick Navigation**  
> All MCQMaker menus support the use of `Tab` and `Shift+Tab` to move to the next or previous field. This can help you enter your questions much faster.

#### Importing an MCQ

To import an MCQ, go to the `Import an MCQ` menu.

![Screenshot from 2023-08-14 13-59-55](https://github.com/PaulCreusy/mcqmaker/assets/91625562/d2de9deb-f8b0-436d-b32b-f4fadad67e6a)

You can then copy and paste the text to be imported into the left zone or load a file by clicking on the `Import an MCQ` button just above it. The text will then be imported into the dedicated zone for you to edit if necessary. Check the `Indicated Answers` box if the text contains the answers to the MCQ. Then, click the `Launch Analysis` button to analyze your text and detect the questions. More information on supported formats for analysis is available in the [formats supported by analysis](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#formats-support%C3%A9s-par-lanalyse) section.

The result will be displayed as text in the right zone. Quickly check it to correct errors in the left zone if necessary. Then, as in the MCQ creation menu, select a folder, enter a file name, and click `Convert to Database`. You'll then be redirected to the MCQ creation menu with all your imported questions to make final adjustments.

![Screenshot from 2023-08-14 14-09-35](https://github.com/PaulCreusy/mcqmaker/assets/91625562/298ade3e-6e51-4abe-90fa-1d702612380c)

> :pencil: **Tips for Facilitating Analysis**  
> Be sure to clean the text before importing it to make it as regular as possible and remove, for example, instructional sentences. This will yield a much better result.

#### Exporting an MCQ

> :pencil: **Default Databases**  
> MCQMaker comes with several demonstration question files; we recommend using them for your initial manipulations to familiarize yourself with this menu and the export formats.

To create an MCQ, go to the `Generate an MCQ` menu.

![Screenshot from 2023-08-14 14-25-05](https://github.com/PaulCreusy/mcqmaker/assets/91625562/12d54e49-0626-4f62-9a6b-232704f0dca5)

This menu contains many different options, but not all are necessary for initial use. This section will focus on the essentials; you can find more information in the [MCQ generation menu](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-de-g%C3%A9n%C3%A9ration-de-qcm) section.

Here, we'll generate an MCQ using the demo files provided in MCQMaker. Start by entering a name for the MCQ in the dedicated area at the top-left of the screen. Then, select the `Demo MCQs` folder from the dropdown menu `Choose a folder`, and select one of the demo files. Enter the desired number of questions and click `+`. This number of questions can then be modified in the list of used files that appears below. You can now repeat the operation with another file to add a new question database to your MCQ. The total number of questions is displayed in the left menu, and checkboxes also allow you to choose whether to shuffle the questions or not. Once all settings are adjusted, click the `Generate MCQ` button.

![image](https://github.com/PaulCreusy/mcqmaker/assets/91625562/737a1d74-105f-4111-b2f4-c563e4f43bb5)

A window will appear with the choice of export formats for the MCQ. Choose the desired formats and click `Start Generation`. More information on output formats is available in the [output formats](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#formats-de-sortie) section.

You'll then find your MCQ in a folder named after the MCQ within your export folder. By default, it's the `Export` folder inside the MCQMaker folder.

### Classes

![image](https://github.com/PaulCreusy/mcqmaker/assets/91625562/90bcd890-ca8d-4abd-be84-864c67c577a4)

In MCQMaker, classes allow you to save the list of questions used during generation by selecting a class and this option in the MCQ generation menu. This enables you to generate multiple MCQs multiple times using the same question file for the same individuals while ensuring that the same questions aren't repeated. By selecting a class with data in the MCQ generation menu, you'll notice that the maximum number of questions decreases for some files. The reason is that some of these questions have already been used and are no longer available for future generation.

This menu allows you to view the data stored in your classes and create new ones. More information about this is available in the [class management menu](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-de-gestion-des-classes) section.

## Detailed Guide

This section extensively presents all the features of the MCQMaker menus.

### Update

#### Automatic Update

To update MQCMaker, run the `Update.exe` program located in the MCQMaker folder. Indicate that you want to perform the update and wait a few moments. A pop-up will inform you that the update has been successfully completed or that you already have the latest version of MCQMaker.

#### Manual Update

If the automatic update procedure fails, you can also perform a manual update of MCQMaker.

You can perform a manual update of the software if you wish. To do this, visit this [page](https://github.com/PaulCreusy/mcqmaker/releases) and download the version you want to install. Then, replace the `data`, `Classes`, `Export`, `Question Database`, and `Templates` folders with the ones you were using in the previous version to retrieve all your previous data.

### Main Menu

Here's MCQMaker's main menu, allowing access to different application sections:

- [Settings Menu](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-des-param%C3%A8tres)
- [MCQ Generation Menu](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-de-g%C3%A9n%C3%A9ration-de-qcm)
- [MCQ Import Menu](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-dimport-de-qcm)
- [Database Editing Menu](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-dimport-de-qcm)
- [Class Editing Menu](https://github.com/PaulCreusy/mcqmaker/wiki/MCQMaker-Wiki-Fran%C3%A7ais#menu-dimport-de-qcm)

![main_menu](https://github.com/PaulCreusy/mcqmaker/assets/91625562/b59261bf-f4c9-42e5-a2cb-87fc3f24a8d4)


### Settings Menu

To change the application settings, go to the **Settings** menu by clicking on the gear icon at the bottom-right of the screen.

![settings_menu](https://github.com/PaulCreusy/mcqmaker/assets/91625562/da73bb79-7bdc-465f-9b4b-de8183f77427)

From this menu, you can change the application language among those provided and the folders for exporting MCQs, databases, and storing classes.

#### Language Setting

To change the language, click on the language selection button and choose your desired language. Currently, two languages are available: English and French. A confirmation window will then ask you to confirm your choice. Confirming will close the application, and the chosen language will be applied upon the next startup.

> ℹ️ **Language Change**  
> Changing the language will close the application, and any ongoing unsaved data will be lost.

#### Folder Settings

By default, MCQMaker creates its folders to contain class data, MCQ questions, and generated MCQs, in the same location as the application's executable. However, for user flexibility, it's possible to change these default folders.

To do so, create a new folder in the desired location and then click on the folder modification button for the folder you wish to change. This action will open a file explorer, allowing you to select the folder.


### MCQ Generation Menu

![Screenshot from 2023-08-14 14-25-05](https://github.com/PaulCreusy/mcqmaker/assets/91625562/6718b83c-dc45-4761-838e-2fcb83d8d444)

#### Configuration Management

Configurations enable you to save MCQ generation settings for quicker creation if you wish to create multiple MCQs with the same structure.

You can save a configuration once the MCQ is configured by clicking on the `Save Configuration` button.

You can load a configuration by clicking on the `Load Configuration` button and choosing the corresponding file from the explorer.

> :warning: **Configuration Save**  
> If you don't save your configuration before generating an MCQ, it will disappear afterward.

#### Template Selection

To enable generation in `docx`, select the Word template you wish to use. A default template has been provided in the `Templates` folder, but you can modify it, especially its style, as long as the following conventions are maintained:
- To display the MCQ title, if you wish to specify it, use the syntax `{NAME_MCQ}`.
- To display the list of questions, the indicators `### LIST_QUESTIONS_START ###` to indicate the beginning of this list and `### LIST_QUESTIONS_END ###` to indicate its end, must be present.
- For each question, the following conventions are used:
  - `{ID_QUESTION}` to display the question number
  - `{QUESTION}` to display the question
  - `{LIST_OPTIONS}` to display all options in columns.

#### Generation Options

You also have the option to customize the created MCQ, particularly using the three checkboxes:
- `Shuffle per sections` shuffles questions within the same file in the database.
- `Shuffle all questions` shuffles all MCQ questions, whether within the same file in the database or between these files.
- `Store data in the class` saves in the selected class the questions used for this generation, preventing duplicates for the next MCQ.

#### Class Selection

To choose a class, click on the `Choose a class` button, then select it from the dropdown menu. This action will automatically limit the number of questions from chosen files to match the remaining questions for the class.

#### Saving in Classes

To save data into a class, choose a class and check the box `Store data in the class`. This box is checked by default when a class is chosen.

#### Output Formats

The possible output formats are:

- `txt`, a highly customizable text file export.
- `h5p`, a special format for exporting to the [fill in the blanks](https://h5p.org/fill-in-the-blanks) or [single choice set](https://h5p.org/single-choice-set) exercise to integrate questions into a website. Note that for proper exporting into fill in the blanks, the question must contain `...` in the text.
- `xml`, an export for Moodle.
- `docx`, an export in an easily editable Word format corresponding to the template provided by the user.

> :information_source: **Word Format Generation**  
> The `docx` format is only available if you've selected a template beforehand.

### MCQ Import Menu

![Screenshot from 2023-08-14 13-59-55](https://github.com/PaulCreusy/mcqmaker/assets/91625562/5e2baf51-c4c6-4e97-a923-0519decc206c)

#### Supported File Formats for Import

The supported file formats for import are:

- `PDF`
- `docx`
- `txt` or any other text format

#### Supported Analysis Formats

The import analysis function was designed to be as practical as possible; therefore, it doesn't require formatting the text in a specific way but requires adherence to several points:

- The formatting should be as regular as possible, avoiding extraneous text between questions or changes in conventions.
- If answers are provided, they should either be on a separate line between each question or on the same line as the question.
- Answers are detected either by the answer number or their content. Any other type of response won't work.
- Questions should not contain line breaks.

> Example of a possible format  
> 1. What region is Lille located in?  
>    a) Normandy  
>    b) Brittany  
>    c) Hauts-de-France  
>    d) Auvergne-Rhône-Alpes  

> Example of a possible format  
> What region is Lille located in? a) Normandy b) Brittany c) Hauts-de-France d) Auvergne-Rhône-Alpes

> :information_source: **Example of File to Import**  
> The page [Import MCQ Example](https://github.com/PaulCreusy/mcqmaker/wiki/Import-MCQ-Example) contains an example of text that can be used for importing MCQs.

### MCQ Creation Menu

![Screenshot from 2023-08-14 09-53-59](https://github.com/PaulCreusy/mcqmaker/assets/91625562/b3a11408-fd31-4f3c-be1a-3185e06997b4)

#### Creating Folders

To create a folder, click on `New` in the dropdown menu for folders. Then, enter the name of the folder to create and click `Create Folder`. The new folder will then be automatically selected.

#### Deleting Folders

To delete a folder, select it from the dropdown menu and click on the trash bin next to its name.

> :warning: **Attention**  
> This deletion is permanent and will result in the removal of all files contained within that folder.

#### Creating Question Files

You can create a file within a database folder from this menu. To do so, select the desired folder name, then choose `New`. You can then specify the name of this new file, which should not be a name already taken by a file in the same folder, then save it before or after inserting some questions into the database from the bottom menu. This functionality is detailed just after.

#### Editing a Question File

![Screenshot from 2023-08-14 10-43-08](https://github.com/PaulCreusy/mcqmaker/assets/91625562/49cffd02-43a6-4295-aa1f-7149ac032063)

You can edit a file, whether it's new or previously saved, using the bottom part of the screen. Each question is displayed there, assigned a number, and the possible answer choices are shown below, each associated with a checkbox indicating the correct answer. You can add an option by clicking on the `Add an option` button at the end of the existing options list.

You can also delete a question by clicking on the trash bin button at the end of each question.

Finally, you can add a question by clicking on the `Add a question` button at the bottom of the screen.

#### Error Detection

When saving a file, several checks are performed on the content you've entered:

- Firstly, a question where nothing has been entered in the text area titled `Question` will not be considered and therefore not saved, even if information is contained in the options fields.
- Secondly, an error message will appear if no correct answer has been selected, interrupting the saving of the entire database. The user will need to select a correct answer in the respective question and then save the file again.
- Finally, an empty option will not be considered and therefore not saved. If it was the only correct answer to the question, the same error message as before will be displayed.

#### Deleting Question Files

To delete a question file, select it from the dropdown menus and click on the trash bin next to its name.

> :warning: **Attention**  
> This deletion is permanent.

### Class Management Menu

![Screenshot from 2023-08-14 14-51-31](https://github.com/PaulCreusy/mcqmaker/assets/91625562/79ac6284-2cd3-4c95-85d3-8e8d99c11f38)

#### Creating a Class

The right-hand side of this menu allows you to create a new class after specifying its name in the corresponding text area. You cannot create a class with the same name as an existing one.

#### Existing Classes

The top-left part of the menu allows you to select an existing class. The content of the selected class will be displayed in the lower part of the window. For each file in the database, the ratio of the number of questions used to the total number of questions will be indicated next to it. You can reset the data of this class by clicking on the dedicated button: this means that all questions from all files in the database will be accessible again to the class.

> :warning: **Attention**  
> Resetting the data of a class is irreversible.

## Appendices

This section contains some appendices and suggestions to help you make the most of MCQMaker.