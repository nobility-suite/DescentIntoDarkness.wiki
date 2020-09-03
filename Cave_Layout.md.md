
# Painters and Layout Settings
- these settings define the cave floor, walls, and blocks inside the cave 
## baseBlock
 - Defines the background block which the cave is generated through
 - defaults to stone
```
ExampleCave:
  baseBlock: dirt
  ```
## airBlock
- Defines the block which exists inside the cave 
- defaults to air
```
ExampleCave:
  airBlock: water
  ```
- multiple levels can be specified based on y-level
```
ExampleCave:
  airBlock:
    lava: 0-70
    air: 71-255
  ```
## transparentBlocks
- Defines blocks as "transparent" meaning they can be overwritten by structures 
```
ExampleCave:
  transparentBlocks:
    - minecraft:water
    - minecraft:kelp 
 ```
##  painterSteps
- painterSteps define specific or random decoration blocks in the wall, floor, and ceiling of a cave
- multiple paintersteps can be written and will be run in the order they are written
```
ExampleCave:
  painterSteps:
  ```
  ### replace_all
  - replaces a specifiedll the blocks in the cave with the specified block
  - can be changed to a percentage of blocks randomly changed by adding a decimal at the end
```
ExampleCave:
  painterSteps:
  - replace_all minecraft:stone minecraft:dirt 0.5
  ```
  - this would replace 50% of the stone blocks in a cave with dirt
  ### replace_floor
  - replaces a specified block in the cave floor with the specified block
```
ExampleCave:
  painterSteps:
  - replace_floor minecraft:dirt minecraft:grass_block 0.8
  ```
  - this would replace 80% of the dirt blocks on the floor with grass blocks
  -   ### replace_ceiling
  - replaces a specified block in the cave ceiling with the specified block
```
ExampleCave:
  painterSteps:
  - replace_ceiling minecraft:stone minecraft:andesite 0.1
  ```
  - this would replace 10% of the stone blocks on the ceiling with andesite
  