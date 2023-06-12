# Frontend

Bullet Hell arcade videogame with competitive online capabilities.

# Index

- [Introduction](#Introduction)
- [Documentation](#Documentation)
- [Core Gameplay](#Core-gameplay)
- [Controls](#Controls)
- [Attributions](#Attributions)
- [Author](#Author)

# Introduction

The videogame has been designed using [Godot](https://godotengine.org/), in its most stable version at the moment **(3.5.2)**, and using [GDScript](https://gdscript.com/) as programming language.

In this repository, you can see the source code of the application.

# Documentation

In the [PDF document](https://github.com/Mario999X/ProyectoFinalDAM_MarioResa/blob/main/docs/Proyecto_Desarrollo_de_aplicaciones_IES_Luis_Vives-Mario_Resa.pdf) of the project, a GDD style section has been written documenting the video game in its general aspects and design decisions taken.

In Godot there is no specific format to document the code, such as JavaDoc or Kdoc, so we have tried to briefly explain key values or functions with simple comments.

# Core Gameplay

The main activity of the game will be to hold out as long as possible while avoiding any contact with enemies.

The player will be able to shoot projectiles that can eliminate one type of enemy bullets and all the enemies themselves. Other types of projectiles can only be dodged.

The player will have infinite bullets, but a limited magazine, which will force him to be cautious when opening fire.

The time limit provided will be 90 seconds.

The score will go up as follows:
- Destroy single enemy bullet: 3 points
- 1 second resisted: 1 point
- Destroy individual enemy ship: 10 points
- Resist the full 90 seconds: 1000 additional points (always before applying the difficulty multiplier).

Difficulty levels seriously affect the player's stamina, but also the final score obtained:
- Easy: 3 Hits - x2 to the score.
- Medium: 2 Hits - x4 to the score.
- Difficult: 1 Hit - x7 to the score.

# Controls

### Keyboard and Mouse

- **W**: Move up.
- **A**: Move left.
- **S**: Move down.
- **D**: Move right.

- **Esc**: Pause.

- **Left Mouse click**: Shoot.

# Attributions

### Itch.io

- <a href="https://gamesupply.itch.io/ultimate-space-game-mega-asset-package" title="Space Mega Asset Package"> Ultimate Space Game Mega Asset Package by Game Supply Guy - Itch.io</a>

- <a href="https://deep-fold.itch.io/space-background-generator" title="Space Background Generator"> Space Background Generator by Deep-Fold - Itch.io</a>

### Flaticon

- <a href="https://www.flaticon.com/free-icons/loading" title="loading icons">Loading icons created by th studio - Flaticon</a>
    - [Specific Icon](https://www.flaticon.com/free-icon/sync_2767294?term=loading&page=1&position=13&origin=tag&related_id=2767294)
- <a href="https://www.flaticon.com/free-icons/space" title="space icons">Space icons created by Freepik - Flaticon</a>
    - [Specific Icon](https://www.flaticon.com/free-icon/galaxy_3919942)

# Author

[Mario Resa](https://github.com/Mario999X)
