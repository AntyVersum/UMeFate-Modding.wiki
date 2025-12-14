## Mods Tree

Mods directory contains various files and the data structure.

## Root directory

Root directory consist of directories, referring to modder's name. Each modder (author) may have number of mods directories, inside their own directory. 

_Mods/[Author]/[ModName]/_

For an example:

_Mods/UMeFate/UI_MainMenu/_

<img width="287" height="570" alt="image" src="https://github.com/user-attachments/assets/87f2085c-4b73-4bac-aa1d-eb24ac200d59" />


Root directory also contains modsPriority.json file, which can define order of loaded mods. If mod is not specified in the list, it will be loaded in unspecified order, after priority mods.

## Mod Directory

Each mod can optionally contain following directories: Icons, Localisation, Layout, Lua. And also config.json (Required, but currently can be empty. Left for the future use) and readme (for modders use, to write some info).

* Icons direcotry contains config.json, which defines an ID and and local relative path to specific icon. These icons may be in nested directories for an organisation purpose.
* Localisation directory contain language files. For an example each UI element has relevant text and tooltip for coresponding ID.
* Layout directory specifies the structure of the UI. Typically starts with root.json and coresponding root directory. Followed by higher level UI structure.
* Lua directory contains mechanics and behaviours. For an example, how UI button behaves. Or how characters are spawning.

## Mods Pirority

Mods initialisation and execution order can be defined in `Mods/modsPriority.json` file. Any mods that are not defined in that list, will have lower priority and execution order is not guranteed. However, certain files order may be depending on the set naming convention. Relevant modding sections may have notes regarding ordering and naming convention.

## Mods Disabling

Specific mods can be disabled by defining them inside `Mods/modsDisabled.json` file.