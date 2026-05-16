# Arelto 

## How to play

### Game state management 

- **Exiting**: Press the `q` key to open the menu to quit and close the game.

- **Settings**: Press the `ESC` key to pause the game and bring up to the settings menu. You can also go to the main menu from here.

- **Respawn**: If you have died, you can press the `r` key to respawn.
> [!NOTE]
> This currently resets your progression, but does not reset the enemy AI. 

### Gameplay

- **Movement**: Use `WASD` to move the character around. 

- **Actions**: Use `MB1` to shoot a `Fireball` or `MB2` to shoot a `Frostbolt` towards the cursor. 

- **Leveling up**: Once you gather enough experience points, you will be given a choice between 3 upgrades to your spells.

- **Items**: Whenever an enemy dies, there is a small chance for a chest to spawn. Chests contain items that improve your stats or provide other beneficial effects. 

## RL

### The environment

The RL environment in Arelto is not like a normal Gymnasium environment. Unlike these, the Arelto game is inherently vectorized. Every enemy represents their own environment but their policy gets updated by the combined batch of experience across all enemies. However, this does break with the assumption that the experience collected by each environment is independent, as there is collision between enemy entities and their perceptive observations may include other enemy entities. 


### The MDP

#### Observations

The enemy has a raycaster with number of rays as defined in `include/constants/ray_caster.h`. For each ray the observation space contains both the distance and the entity type that the ray hit (e.g., `player`, `enemy`, `terrain` or `projectile`). Each ray can hit up to 2 targets and return the corresponding distances and types: One "blocking" type and one "non-blocking" type. This difference is that if a ray hits a blocking type, it does not continue to traverse along its direction. If it hits a non-blocking type, it adds the first non-blocking hit's type and distance to the observations, but continues to traverse along its direction until a blocking type is hit. The entity types that are blocking and non-blocking are defined in the `types.h` (see `kMaskRayHitBlockingTypes`).  

What this also means is that there are both continuous and categorical (discrete) observations. With a number of rays equal to _N_ and a history length of _M_, we then have

```math
\mathcal{O} = (\text{ray\_distances}, \text{ray\_types}),  \quad |\mathcal{O}| = 4\cdot(N M)
```

#### Actions

The action space of each enemy corresponds to something similar to WASD keyboard control. There are two dimensions, each with 3 possible values. In other words, we have a multi-discrete action space where the first dimensions corresponds to the enemy's velocity along _x_ and the second dimensions is its velocity along _y_.

```math
\mathcal{A} = (v_x, v_y), \quad |\mathcal{A}| = 2, \quad (v_x, v_y) \in (-1, 0, 1)
```
