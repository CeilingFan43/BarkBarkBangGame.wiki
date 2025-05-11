---------------------------------------------------------------------------------
## Gameplay Loop / First 5 Minutes

Players will hit play on the homepage and be taken to a 3D landscape forest setting. The Ui around the player will display a health bar and battery energy bar alongside a display of the in-game time. Through WASD the character model will begin to move around the screen, the 2d trees will always be facing the player as they move, and the scene is illuminated by the torch the character holds. In the remaining hand the player holds an axe, which through experimenting with the mouse, creates a swing action on left click. As the player explores the map they will encounter the primary antagonist, the werewolves. The werewolves have two main appearances, bipedal and quadrupedal, and deal and different degree of damage. When the character model comes into contact with the werewolves, one hit damage will be taken. If the health reaches halfway, the player model will change, appearing with wolf ears and tail. Showing the player, they are turning into a werewolf as they take damage. If the player continues to take damage, the model will change again when health has 1/3 remaining. The model will change, getting wolf claws and eyes. The axe will no longer be usable until health is restored over 1/3. The player can walk over randomly spawning wolfbane, automatically restoring one health. With the axe equipped the player can also damage the werewolves via swinging the weapon. If a werewolf is struck three times they will die and pose no threat to the player. As the game progresses the in-game time will change, up until it reaches 7 am which triggers the win game feature. When the player reaches 7am, the werewolves will burn in the morning sun. If the player takes enough damage to die, it will trigger the lose feature, showing the player model as a werewolf themself. The player will have an option to restart the game, exit to main menu or command “Q” to close the game entirely.  Alongside this, the players flashlight will slowly lose power as they progress. As the clock turns the power bar will slowly go down, reaching zero within each in game hour. If the bar reaches zero the player will be in darkness, making it harder to see enemies and more vulnerable to taking damage. Throughout the map, there is randomly spawning batteries, which charge the flashlight. To do so, the player will walk over the batteries, automatically refilling the charge bar. As the player progresses throughout the scene and learns the controls, they will notice the time progression and how it affects the enemies. The werewolves will begin to spawn more as the time progresses closer to game end. Batteries and wolfsbane will also become more scarce as the time progresses. This is the gameplay loop for the game.  


---------------------------------------------------------------------------------
## Mechanics

### Movement

Player: WASD movement, no jump movement
Enemy: WASD movement, no jump movement
### Stamina

Player can sprint until stamina bar reaches zero or at low health.

### Combat

Left click to attack, enemy takes three damage to kill.

### Enemies

Track players and will lunge to attack. 

### Enemy Spawning

Enemies randomly spawn around set spawning locations, increasing with time.

### Enemy Health

Enemies have three health.

### Health

Player has x health, Player transforms slightly once if at half health, player again transforms at 1/3rd health, player fully transforms upon death.

### Healing

Player walks over randomly spawning wolfsbane that heal the player for 20% health.

### Player Death
Player transforms into werewolf when health reaches 0.
### Enemy Death
Enemies turn to ash
### Torch Battery Life
Torch has units of battery that deplete with a rate * Time.deltaTime
### Battery Collection
When a player collides with a battery object, the battery gets picked up and replenishes a portion of the battery level.
### Gameplay Duration
roughly 5-10 mins for the player to survive.
### Game Start Function
Player health and time set, starting timer and enemy spawners. Instancing health and battery pickups.
### Game End Function
'You died' screen in the case of death. 'You ran out of time' in the case of player survival.
### Replay / Save System
No current save system, replaying from the start when reloading or dying.
### Note Collection
Players can interact with and collect notes to garner story details.


---------------------------------------------------------------------------------
## Keybinds

* Move Forward - W
* Move Left - A
* Move Back - S
* Move Right - D
* Sprint - Shift
* Torch - F 
* Attack - Left Mouse click


---------------------------------------------------------------------------------
## Easter Eggs
if you walk too far you will get hit by a wolf in a car