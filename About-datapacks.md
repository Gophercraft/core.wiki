Datapacks are the way Gophercraft realms load content.

All datapacks are essentially folders containing text files. The folder can be archived as a ZIP, but if so it must use forward-slashes '/'.

The most important datapacks are **Base Datapacks.** These are extracted from a game content archive using the Gophercraft Wizard.

The base datapack !db.zip contains fundamental information about a game client. Without this you won't get very far. It is a relatively small zip file.

The base datapack !maps.zip contains bulk map geometry, and is of course much larger. You don't need to extract this, but when you do, creature AI gets smarter and your world becomes more robust against cheaters.

You'll also need a **Content Datapack**. These packs contain creature, item and gameobject templates, spawn positions and scripts.

[Content datapack for Alpha](https://github.com/Gophercraft/datapack-alpha)

[Content datapack for Vanilla](https://github.com/Gophercraft/datapack-vanilla)

You can clone or download these repositories as zips and put them in your world's Datapacks folder.