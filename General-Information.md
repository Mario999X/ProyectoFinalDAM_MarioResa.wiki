# General information

## Index

- [Introduction](#introduction)
- [Soported Platforms](#soported-platforms)
- [Requirements](#requirements)
- [Applied technologies](#applied-technologies)
- [Design](#desing)
- [How the application works](#how-the-application-works)
- [Author](#author)

## Introduction

![LICENSE](https://img.shields.io/github/license/Mario999X/ProyectoFinalDAM_MarioResa?style=for-the-badge)

The great project is a video game with online competitive capabilities (without being multiplayer) using a leaderboard that any registered user can see in-game.

This project is made up of two parts, classic in software development, backend and frontend.

And the chosen name? **Sp4ce Survival!**

It is a bullet hell arcade oriented to the survival of the player where his main objective will be to obtain the greatest
possible score.

### Official Download

If you want to download the game in executable format, you must do so from the respective **itch.io** page,
click on the application icon to navigate to it:

<p align="center">
	<a href="https://mario999x.itch.io/sp4ce-survival"><img src="https://github.com/Mario999X/ProyectoFinalDAM_MarioResa/blob/main/sp4ce-survival_frontend/icon.png" height="200px"/></a>
</p>

## Supported Platforms

![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)
 
<!-- ![Mac OS](https://img.shields.io/badge/mac%20os-000000?style=for-the-badge&logo=apple&logoColor=F0F0F0) -->

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

## Requirements

### Video game

A monitor that provides a resolution of 1920×1080 or at least 1280x720 is recommended to ensure full viewing of all elements in a comfortable manner.

### Backend service

To run the production docker-compose, and thus have the service running locally, the following tools will be needed:

#### **Windows**
- [WSL2](https://learn.microsoft.com/en-en/windows/wsl/install)
- [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/)

#### **Linux**
- [Docker Desktop](https://docs.docker.com/desktop/install/linux-install/)

If you do not have a desktop environment, there is the [alternative](https://docs.docker.com/compose/gettingstarted/) of installing the necessary components separately.

## Applied technologies

[![PostreSQL](https://img.shields.io/badge/PostgreSQL-0078D6?style=for-the-badge&logo=PostgreSQL&logoColor=white)](https://www.postgresql.org/)

[![Spring](https://img.shields.io/badge/Spring-6DA55F?style=for-the-badge&logo=Spring&logoColor=white)](https://spring.io/) **v3.0.4**

[![Kotlin](https://img.shields.io/badge/Kotlin-882BFF?style=for-the-badge&logo=Kotlin&logoColor=white)](https://kotlinlang.org/) **v1.7.22**

[![JWT](https://img.shields.io/badge/JWT-black?style=for-the-badge&logo=JSON%20web%20tokens)](https://jwt.io/)

[![Godot](https://img.shields.io/badge/Godot-0078D6?style=for-the-badge&logo=GodotEngine&logoColor=white)](https://godotengine.org/) **v3.5.2**

[![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)

[![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)](https://www.postman.com/)

## Desing

### [Diagrams](https://github.com/Mario999X/ProyectoFinalDAM_MarioResa/tree/main/diagrams)

#### Class diagram

<img src = "https://github.com/Mario999X/ProyectoFinalDAM_MarioResa/blob/main/diagrams/Class_diagram.png">

Two main elements of the project are observed, *User* and *Score*.

The relationship is simple, a user can have no score associated with it, or **one** at **maximum**.

In addition, there are **two** roles for users:

- USER
- ADMIN

#### Entity-Relationship Diagram

<img src = "https://github.com/Mario999X/ProyectoFinalDAM_MarioResa/blob/main/diagrams/Entity_Relationship_diagram.png">

A user obtains a score and can store/update it.

## How the application works

Both parts are really individual elements that are part of something bigger, although the game can be enjoyed individually due to the offline support offered.

Leaving that aside, the execution of the program would occur in the following order, in particular, referring to the
possible **menus** that the user can access, and the capabilities they offer:

### Welcome Menu

The user could log in, register or play offline; if the user decided to play online, and after verifying the action performed with the backend, he/she would go to the main menu.
action performed with the backend, it would go to the main menu.

In addition, it has the options menu and the possibility to close the application.

### Main Menu

The user will be able to play, with the ability to choose a difficulty level; view their profile and see a table of scores.
scores.

In addition, it has the options menu and the possibility to close the application (in addition, if your last time playing was in online mode, a check of your account status will be performed the next time you play, and if everything is correct, you will be automatically switched to online mode).

### Profile Menu - [Online Only]

The user will be able to view the most relevant information about his account:
- Username.
- E-mail address.
- Date of creation.
- Highest score recorded.
- Date that score was obtained.

In addition, you will be allowed to do two actions:
- Change the password.
- Delete the account.

### Leaderboard Menu - [Online Only]

The user will be able to view the recorded scores of other players with a simple menu.

You will be able to view 10 scores per page, and the following information will be displayed:
- Overall position.
- User name.
- Score.
- Date of the score.

### Options menu

This is a simple menu that allows you to adjust certain game settings and is accessible from three different locations:

- Welcome menu
- Main menu
- Pause menu in the playable level

### Playable Level

The user will be able to play a game, and at the end of the game he will obtain a certain score, if the user is in online mode, he will get a
will be obtained
the current score of this one, and it will be compared, if the old one is superior to the new one, nothing will be done, but if the obtained one
is
If the old score is higher than the new one, nothing will be done, but if it is higher, it will be stored in the database. This process will be done automatically.

Depending on the selected difficulty, the final score will be multiplied by a different value.

Whenever you finish a game, you will be shown a simple menu where you can either play again or return to the main menu.
back to the main menu.

## Author

[Mario Resa](https://github.com/Mario999X)