# Content Index
1. Narrative structure
2. Analysis of each level
3. Gameplay
4. Controls
# Narrative structure
It follows a classic hero’s journey, where Mario sets out to rescue Princess Peach from Bowser, who has taken over the Mushroom Kingdom. Travelling through eight worlds filled with enemies, obstacles, and castles, Mario overcomes challenges using power-ups and platforming skills. Each castle presents a false Bowser until the final showdown in World 8-4, where he defeats the real Bowser and rescues the princess.

![image](https://github.com/user-attachments/assets/4711a87b-ee83-4dce-a887-4f325fe127fd)
# Analysis of each level
## Level 1
![image](https://github.com/user-attachments/assets/cdfd46fd-5ee6-45df-a321-818d72d1da38)
**Difficulty**: easy

**Items**: 13 question blocks / 11 bricks / 6 water pipes / 5 hindrances / 1 hidden map / 1 flagpole (checkpoint)

**Power-ups**: 3 magic mushrooms / 1 up mushroom / 1 starman

**Enemies**: 16 little goomba / 1 koopa troopa

**Bosses**: 0 bosses

# Gameplay
## Game Rules
* The player moves from left to right in a side-scrolling environment.
* Mario must avoid enemies, collect power-ups, and reach the flagpole at the end to complete the level.
* If Mario touches an enemy (without power-ups), he loses a life; if he touches an enemy with power-ups, he falls down one stage.
* Falling into a bottomless pit results in an instant game over.
* The level is timed, and running out of time also results in losing a life.
* Collecting 100 coins grants an extra life.
## Game Objects
### Player Character
**-States:**

Small Mario, Super Mario (if he gets a Mushroom), Fiery Mario (if he gets a flower), Invincible Mario (if he gets a starman)

![image](https://nesmaps.com/maps/SuperMarioBrothers/sprites/MarioStanding.png)
![image](https://nesmaps.com/maps/SuperMarioBrothers/sprites/SuperMarioStanding.png)
![image](https://nesmaps.com/maps/SuperMarioBrothers/sprites/FieryMarioStanding.png)
![GIF](https://nesmaps.com/maps/SuperMarioBrothers/sprites/InvincibleFieryMario.gif)

**-Actions:**

Move Left/Right – Move Mario across the screen.

Jump – Allows Mario to jump over gaps and enemies.

Crouch – Only available when in Super Mario form.

Stomp Enemy – Landing on enemies defeats them.

Break Blocks – Super Mario can break brick blocks by hitting the bottom.
### Non-Player Character
**-Goomba**

Moves left continuously until hitting a wall or falling off a ledge.

Event: Mario jumps on it → Action: It gets squashed and disappears.

![image](https://github.com/user-attachments/assets/00b12993-0d8a-4402-b6b6-089ef69519af)

**-Koopa Troopa**

Moves left continuously.

Event: Mario jumps on it → Action: It retreats into its shell.

Event: Mario hits the shell again → Action: Shell slides, knocking out other enemies.

![image](https://github.com/user-attachments/assets/fdf623b1-d91b-42ff-8caa-76946c7322ff)

**Room Objects**

Ground Tiles – Solid platforms that Mario can stand on.

Pipes – Some pipes can be entered by pressing down, leading to secret underground areas.

**Question Block**

Event: Mario hits it from below → Action: Releases a coin or power-up.

![image](https://nesmaps.com/maps/SuperMarioBrothers/sprites/QuestionBlock.gif)

Some contain:

Coins – Adds to the player’s score and grants a 1-Up after 100 are collected.

![image](https://nesmaps.com/maps/SuperMarioBrothers/sprites/CoinForBlueBG.gif)

Super Mushroom (if Small Mario) – Transforms Mario into Super Mario.

![image](https://nesmaps.com/maps/SuperMarioBrothers/sprites/MagicMushroom.png)

1-Up Mushroom – Grants an extra life.

![image](https://nesmaps.com/maps/SuperMarioBrothers/sprites/1upMushroom.png)

Fire Flower - Transforms Mario into Fiery Mario.

![image](https://nesmaps.com/maps/SuperMarioBrothers/sprites/FireFlower.gif)

Super Star (also called Starman) - Let Mario be invincible for a while.

![image](https://nesmaps.com/maps/SuperMarioBrothers/sprites/Starman.gif)

**Brick Blocks**

Event: Small Mario hits it → No effect.

Event: Super Mario hits it → Breaks the block.

Some contain hidden items, such as power-ups or coins.

![image](https://nesmaps.com/maps/SuperMarioBrothers/sprites/BrickBlockBrown.png)

**Hidden Blocks**

Invisible until hit from below.
### Scoring & Health Objects
**Coins** – Each adds 200 points; collecting 100 grants an extra life.

**Super Mushroom** – Transforms Mario into Super Mario.

**1-Up Mushroom** – Gives an extra life.
### Controller Objects
**Time Counter** – Decreases from 400 seconds.

Event: Time reaches 0 → Mario loses a life.

**Score Counter** – Increases as Mario collects coins, defeats enemies, or completes the level.

**Life Counter** – Decreases when Mario dies.

**Flagpole** – The goal of the level.

Event: Mario touches flagpole → Level ends, score awarded based on height that Mario touched of the pole.
# Controls
Key A – Move Mario to left.

Key D - Move Mario to right.

Key S  - Crouch (when Mario is Super Mario).

Key W - Jump.

Key SPACEBAR - Fire (when Mario is Fiery Mario).