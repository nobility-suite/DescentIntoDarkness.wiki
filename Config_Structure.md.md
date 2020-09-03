# Overall Structure of the Configuration
This page gives you an idea of the overall structure of cave configurations. There's a bit of depth to it, but trust me, knowing this all from the start is worth it, and will save you effort in the long-run.

## Config Location
Cave configurations are located inside the `caveStyles` folder inside the Descent config folder. This folder will automatically be created the first time you run the Descent plugin, along with a single file called `default.yml` which holds the default cave style. You should **not** edit this file or your work will be lost.

Start by adding new files to the `caveStyles` folder. The files can be named anything you like, as long as they use the `.yml` file extension. Files are for organizational purposes only and a file does not necessarily have to correspond to a single cave. Create new cave styles by adding new YAML sections:
```yml
MyAwesomeCave:
  setting1: value1
  setting2: value2
```

## Inheritance
As you add more and more cave styles, without inheritance you will find yourself copy-pasting large amounts of YAML, which quickly becomes a nightmare once you have to change something, and makes your YAML look overly complicated.

To solve this, Descent supports cave *inheritance*. If you don't specify a config value for a cave, then it will look for config values in turn from the cave(s) it inherits from. More specifically, for those of you into technical details, it will recursively (depth-first) resolve all values, giving parent caves you specify first a higher priority (the example should make this clear).

*In addition, all caves implicitly inherit the default cave*.

For example, let's say you have the following config:
```yml
SharedData:
  setting1: value1
  setting2: value2
  setting3: value3

Cave1:
  inherits:
    - SharedData
  setting3: value4

Cave2:
  inherits:
    - SharedData
  setting4: value5

Cave3:
  inherits:
    - Cave1
    - Cave2
  setting1: value
```
The above caves have the following properties:
| Cave | setting1 | setting2 | setting3 | setting4 |
|--|--|--|--|--|
| SharedData | value1 | value2 | value3 | undefined |
| Cave1 | value1 (from `SharedData`) | value2 (from `SharedData`) | value4 | undefined |
| Cave2 | value1 (from `SharedData`) | value2 (from `SharedData`) | value3 (from `SharedData`) | value5 |
| Cave3 | value6 | value2 (from `Cave1`) | value4 (from `Cave1`) | value5 (from `Cave2`) |

Note: no actual value of use will end up as undefined, as the default cave defines everything needed, and all caves inherit default.

Note 2: there are a small number of settings which are not inherited from parent caves. These are only the ones which make intuitive sense, but we'll point them out anyway in the relevant parts of the wiki.

## Abstract caves
With the newfound power of inheritance, there is one natural thing to do. Put different *traits* in different caves, and whenever you define an actual cave, simply inherit from all the "partial" (aka "trait") caves including your traits.

However, there is one thing stopping you in your tracks: the cave validator. By default, Descent assumes that every cave is a valid cave that you could generate, which means that if you have certain traits that refer to things in different traits by name, the validator may fail on these "trait" caves because the things it's referring to don't exist yet. Or, more commonly, maybe you simply don't want the user to be able to generate one of these trait caves directly.

For this, there is an option, `abstract`, which disables cave these parts of the cave validator, and disables the user from being able to directly generate the cave:
```yml
MyTraitCave:
  abstract: true
```
The `abstract` option is not inherited from parent caves.