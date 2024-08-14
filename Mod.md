# How to embed tips in your mod

This guide will show you how to embed tips in your mod.

## Basic Mod Structure

If your mod adds new recipes, loot tables, or any other data files, you probably have the basic mod structure.
<br>Here is an example of a basic mod structure:

```
src/
├── main/
│   └── resources/
|       └── assets/ (optional)
│           └── modid/ (optional)
│       └── data/
│           └── modid/
```

## Add Tips to Your Mod

To add tips to your mod, you need to create a `tips` folder in your mod's data folder. 
<br>Here is an example of a mod structure with tips:

```
data/
└── modid/
    └── tips/
        ├── tip1.json
        ├── tip2.json
        └── tip3.json
```

### JSON files
Each tip is stored in a JSON file. The file name is the tip's name, and the content is the tip's text. The file name must be unique and must not contain spaces or special characters.

For more information about tip structure, see the [Tip Structure](Tip-Structure) page.


# Frequently Asked Questions

### Why embed tips in your mod?
Embedding tips in your mod is a great way to provide your players with useful information about your mod. This can help them get the most out of your mod and improve their overall experience.

### Does players need to install InGameTips to use my mod?
No, players do not need to install InGameTips to use your mod. There is no dependency and you don't need any code to use InGameTips in your mod. InGameTips will automatically detect your mod and display the tips you have embedded in your mod.

### I fear players doesn't want to see my tips
Players can disable all tips from a specific mod in the common configuration file. If they don't want to see your tips, they can disable them.

### I'm using MCreator, can I embed tips in my mod?
Yes, you can embed tips in your mod created with MCreator. You just need to create a `tips` folder in your mod's data folder by using the custom code feature.