---------------------------------------------------------------------------------
## Asset Conventions
### 2D Art
* All textures and UVs must be 512x512
* Both .JPG and .PNG format is ok for textures but .PNG is preferred
* Normal textures can not have transparent backgrounds / any transparency as it glitches the model when applied in Maya.


### 3D Art
* Player Character and Enemy models must be below 2000 tris
* Textures must be applied in Lambert format in Maya
* All models must be saved as .fbx when transferring from maya to unity


### FBX Export Process
* Make sure everything is prepped for export, have the model be named in a format like `PlayerCharacterFullHealthModel` + and have its texture named in the `PlayerCharacterTwigTexture` format + make sure all textures attached to the model are Lamberts
* While the model you're exporting is selected click through all the lil buttons in attached image below

![image](https://github.com/user-attachments/assets/38ac41aa-857a-4231-8f94-5dbf33ee4a8d)
* Select the whole model you want to make a fbx and click
File -> Export Selection -> Set file type to FBX -> In `'Options...'` on the right make sure `'Include texture info'` in _'include options'_ and `'Embed Media'` in _'Embed Media'_ are ticked -> Save to wherever you want where it won't get lost but make sure to name it something like " PlayerCharacterModelUnity " -> Once saved send it to the discord in the 3D channel and @ Declan so he can add it into the game and I (Cass) will add it to the art repo



### Tech
* Unity Version - 2022.1.7f1
* Folders for; Materials, Textures, Scripts, Animations, Models, Prefabs and Scenes.
### Sound
* All sound files must be saved as .mp3 or smth


---------------------------------------------------------------------------------
## Naming Standards

### Files
All files use PascalCase and must describe asset type (eg texture, model, uv etc) + what its for (eg PlayerCharacter, Werewolf, PillboardTree), the order doesn't matter though. No spaces or _ 
e.g  PlayerCharacterHairTexture
WolfsbaneMoodboard
TurnaroundWolfWolf
LevelDesignMockup

### Scripts
* PascalCase - Used for Script names Functions
* camelCase - Used for variable names within scripts

### Folders
Folders are also probs just PascalCase , unsure if doing _ or not

