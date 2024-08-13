# How to create a datapack to add tips to your Minecraft world

This guide will show you how to create a datapack to add tips to your Minecraft world.

## Data Pack Structure

*If you are mod developer, you can skip this step and go to the next one.*

If you are not familiar with data packs, you can learn more about them on the [Minecraft Wiki](https://minecraft.wiki/w/Data_pack). Create a data pack is not difficult, but it requires some knowledge of the game's file structure.

The data pack structure is as follows:

```
DataPackName/
├── data/
│   └── your_namespace/
│       └── tips/
│           └── tip1.json
│           └── tip2.json
│           └── ...
├── pack.mcmeta
```

To understand the structure of a data pack, you need to know the following:
### DataPackName:
The name of your data pack (e.g., `MyTipsPack`).

### your_namespace:
The namespace of your data pack (e.g., `mytips`). The namespace is a unique identifier for your data pack, must be lowercase, and can only contain letters, numbers, and underscores. 
<br><br>Please, do not use the `minecraft` or other mod namespaces.
<br><br>You data pack can have multiple namespaces, but it is recommended to use only one. For example, if you want to create a vanilla like tips data pack with multiple categories, you can create multiple folders named `vanilla_creative`, `vanilla_survival`, or `minecraft_pvp`, `mytips_quest`, etc.

### tips:
The folder where you will store your tips.

### JSON files:
Each tip is stored in a JSON file. The file name is the tip's name, and the content is the tip's text. The file name must be unique and must not contain spaces or special characters.

For more information about tip structure, see the [Tip Structure](Tip-Structure.md) page.

### pack.mcmeta:
The file that contains the data pack's metadata. This file is required for the data pack to work. The content of this file is as follows:

```json
{
    "pack": {
        "pack_format": 9,
        "description": "My Tips Data Pack"
    }
}
```

The `pack_format` is the version of the data pack format. To know the pack format version, you can refer to the [Pack Format](https://minecraft.wiki/w/Pack_format#List_of_data_pack_formats) page on the Minecraft Wiki.

You can refer to the [Minecraft Wiki](https://minecraft.wiki/w/Data_pack#pack.mcmeta) for more information.

## Loading the Data Pack

To load the data pack, you need to place the data pack folder in the `datapacks` folder of your world save. You can find the `datapacks` folder in the main world folder. For single-player worlds, the folder is located in the `.minecraft/saves/WorldName/datapacks` directory. For multi-players servers, the folder is located in the `world/datapacks` directory.

After placing the data pack in the `datapacks` folder, you need to reload the world or server to apply the changes. You can do this by typing the following command in the chat:

```
/reload
```

After reloading the world or server, the data pack will be loaded, and the tips will be available in the game.

## Uninstalling the Data Pack

To uninstall the data pack, you need to remove the data pack folder from the `datapacks` folder of your world save. After removing the data pack, you need just need to use the `/reload` command to apply the changes. The mod will automatically remove the tips from the game and will not affect the world save.