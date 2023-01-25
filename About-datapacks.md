# What's a datapack?

Datapacks are the way Gophercraft realms load game content.

All datapacks are essentially folders containing text files. The folder can be archived as a ZIP, but if so it must use forward-slashes '/'.

The most important datapacks are **Base Datapacks.** These are extracted from a game content archive using the Gophercraft Wizard.

The base datapack !db.zip contains fundamental information about a game client. Without this you won't get very far. It is a relatively small zip file.

The base datapack !maps.zip contains bulk map geometry, and is of course much larger. You don't need to extract this, but when you do, creature AI gets smarter and your world becomes more robust against cheaters.

You'll also need a **Content Datapack**. These packs contain creature, item and gameobject templates, spawn positions and scripts.

[Content datapack for Alpha](https://github.com/Gophercraft/datapack-alpha)

[Content datapack for Vanilla](https://github.com/Gophercraft/datapack-vanilla)

You can clone or download these repositories as zips and put them in your world's Datapacks folder.

# Pack.txt

All datapacks contain a Pack.txt, a file which contains basic metadata.

Example:

```c
{
  Name "Name your pack"
  Author "Credit your authors here"
  Description "Yada yada tell us about what this does"
  MinCoreVersion 0.5.2 // the current Gophercraft core version this is tested against.
  PackVersion "version string for this project"
  URL "put URL to project home (optional)"
  Depends
  {
    "Name of a pack this pack depends on" 
  }
}
```
