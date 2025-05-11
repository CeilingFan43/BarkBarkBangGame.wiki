---------------------------------------------------------------------------------
## Tech/Unity Standards 

**Unity Version - 2022.1.7f1**

**Using PascalCase for script names, models. Using camelCase for local variable names in scripts**

**Importing fbx files for models**

**Project Structure: Assets -> Folders for Scripts, Models, Materials etc.**

**Version Control standards: Ignoring Library and temp folders through gitignore.**

**Commenting function and variable information, grouping by function.**

---------------------------------------------------------------------------------
## Bug Report

**Bug Description**

Upon death, player model becomes merged with wolf model.

**Ver. Alpha 0.1**


**To Reproduce**

1. Go to play game
2. Allow player to be killed by enemies
3. Look at game end screen
4. See player model merged with wolf

**Expected behaviour**
Player model should become wolf model, not merge with it.

**Screenshots**

<img width="332" alt="Image" src="https://github.com/user-attachments/assets/33777c68-ec3e-4451-99a9-1b414c07ca2d" />


**Desktop System**

- Windows10
---------------------------------------------------------------------------------

**The bug**

Trees not fully visible from certain angles 

**Version**
- Ver. Alpha 0.1

**To Reproduce**
Steps to reproduce the behaviour:
1. Go to 'play game'
2. Click WASD to move around the scene
4. See the trees disappear 

**Expected behaviour**
That trees visually follow the player model

**Screenshots**
N/A

**Desktop System**
- Windows10

---------------------------------------------------------------------------------
**The bug**

Upon contact with enemies, player model floats above 

**Version**
- Ver. Alpha 0.2

**To Reproduce**
Steps to reproduce the behaviour:
1. Go to 'play game'
2. Click WASD to move around the scene
4. Allow enemy to approach and attack player
5. See player stuck over scene

**Expected behaviour**
Player would maintain gravity and return to earth

**Screenshots**
N/A

**Desktop System**

- Windows10
---------------------------------------------------------------------------------

**The bug**

Upon swapping models at half health, the new model sits vertically and remains static (doesn't rotate with camera movement)

**Version**
- Ver. Alpha 0.1

**To Reproduce**
Steps to reproduce the behaviour:
1. Go to 'play game'
2. Take damage and hit half health
4. Model swaps to horizontal model

**Expected behaviour**
The new model follows the same movement method and look as the first one.

**Screenshots**
![image](https://github.com/user-attachments/assets/1a207d08-7990-4e8f-86e7-70c476cebd3e)


**Desktop System**
- Windows10

---------------------------------------------------------------------------------

## Bug Tracking 

### Bug Tracking Template

### Bug Report 1

- Upon death, player model becomes merged with wolf model.
- Medium Urgency, can be fixed later in development but impacts playtesting
- Status: Fixed, Navmesh issues upon revising code solved the issue

### Bug Report 2

- Trees not fully visible from certain angles
- Low urgency, mostly aesthetic which slightly impacts player visibility
- Status: Fixed, texture settings resolved issue

### Bug Report 3

- Player floats above scene when taking damage
- High urgency, stalls overall gameplay
- Status: not resolved





