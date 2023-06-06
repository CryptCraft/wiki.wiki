# Crypts & Creepers - Prototyping 101 [DRAFT]
Welcome to this little (but hopefully helpful!) guide to help you with getting into Minecraft Modding, and prototyping for C&C.  

The aim of this guide is to provide information on getting setup for making a mod, and to give you some basic information and tips based on our experiences.

While I will try to explain some common/core concepts that you will most likely need to understand to mod effectively, this won't be a complete tutorial guide on modding. I do want to make more in depth resources for specific or more advanced things, but the goal of this particular guide is to help you get setup and ready for the basics.

> _**While I may link to relevant pages for various terms used in this guide, you aren't expected to download anything from all of these pages unless specified.**_  
> _So don't worry if you find yourself on a random Github repo and unsure if you need to download anything or not!_

---

## Prerequisites
To start, you'll need to make sure you have an IDE to do your coding in.  
We **highly** recommend [IntelliJ IDEA](https://www.jetbrains.com/idea/) (The Community Edition is free and extremely powerful as is)  
<br>

---

## Setup
To actually get modding, you'll need to get yourself a Project setup with [Gradle](https://gradle.org/).  
Gradle is simply a tool that automates a lot of tasks and building for us.  

For C&C, we're going to be targeting [Architectury](https://modrinth.com/mod/architectury-api) support, as this allows us to easily make a mod for both Forge and Fabric modloaders.  
Because of this, we use [Architectury Loom](https://github.com/architectury/architectury-loom) for our needs. This is just a special version of Gradle made specifically for this task, with some additional tools and features.

As intimidating as this all may sound, getting setup is actually pretty straightforward!  
Below are the two main methods we recommend you use for getting Architectury Loom, and your modding environment, setup.


### Minecraft Development Plugin
IntelliJ allows us to use Plugins to add additional features for making our coding lives easier.  
One such plugin is the [Minecraft Development Plugin.](https://mcdev.io/) I would highly recommend installing this plugin either way, as it has some quality of life features that can be handy for Minecraft modding.

With this plugin installed, when you go to create a New Project in IntelliJ, you'll have a Minecraft option which has a number of options for setting up a basic starting template for a number of mod or plugin loaders.

![](https://i.imgur.com/gqYUV5L.png)  
As shown above, I would recommend selecting **_Architectury_** as your Platform. The various **_Version_** properties should automatically choose the latest versions, so these should be fine to leave as is unless you have specific requirements.

There are some additional options you can adjust while creating a project too;

![](https://i.imgur.com/bIx6tFT.png)  
**_Optional Settings_** are handy and can be set as you like, but these can also be changed later.
###### _(Please note that Repository here only changes the links within the relevant mod metadata files, and doesn't control to the actual repository you use for Version Control)_

![](https://i.imgur.com/a7uSheI.png)  
**_Build System Properties_** has some settings that are worth setting.  

* **Group ID** is used to define, and setup, the base packages your classes will be within. Unless you have a preference, it may be wise to default to `dev.cryptcraft` for consistency across prototypes.  

* **_Artifact ID_** is used as your Mod ID. **Remember to keep this lowercase, and do not use spaces or special characters outside of `-` and `_`**  

* **_Version_** is simply the version number of your mod. It is recommended that you stick to [Semantic Versioning](https://semver.org/).  
###### _(While the Semantic Versioning page is quite long and full of words, the Summary should give you the basic understanding. This isn't **vital** though.)_


### Template
<span style="color:cyan">**ToDo Finish Template**</span>

<br>

---

## Common Modding Concepts and Tips
Before you get started, understanding some concepts about Minecraft Moddings will help you a lot.  
> **Mod IDs and Identifiers/Resource Locations**  
> Mod IDs are simply a unique string that is used to define and refer to your mod. They must be lowercase, and cannot contain spaces or special characters outside of `-` and `_`.  

Your Mod ID is used in quite a few places, most commonly when registering objects and referencing assets under your mod's namespace.   

This means you will usually find yourself using your Mod ID in `Identifier`s (also known as `ResourceLocation`s in other mappings.) which are what we use to define a path to a particular asset or object, within a specified namespace.  

For example. Creating an ```Identifier``` as follows;
```java
new Identifier("my-mod", "textures/some_texture.png");
```
will create an identifier that refers to an asset located at `assets/my-mod/textures/some_texture.png`.

<br>

> **Registration**  
> Registries are where we tell Minecraft about our brand new shiny Item, Block, or most other types of content, that we want to add to the game.

Registration happens as the game loads, and as such isn't typically something we can adjust once the game is done loading.

When working with Architectury, we want to specifically [use their registry methods](https://docs.architectury.dev/api/registry), but if working with specifically Forge or Fabric, make sure to look into and use their methods as they can vary.

<br>

> **Events**  
> A lot of the time when you want to "Make X do Y when Z happens", you'll want to have an Event Listener.

An Event is how Minecraft sends out information about a particular thing happening in the game, with information about what happened.  
An Event Listener is either a function or a Class with multiple functions that "listens" for and reacts to Events, and then executes code with information about said Event.

Common interactions and mechanics such as Entity Interaction, Explosions, Deaths etc. have Events in all mod loaders, but what events are available will differ between Architectury, Forge, and Fabric, so if you're unsure if an event exists for your use case, it's good to explore the event packages for your mod loader or ask someone!

Just because something doesn't have an existing event, doesn't mean it's impossible to execute code when it happens thanks to Mixins (But don't worry about those until it's necessary)

<br>

> **Common, Server, and Client code (aka Sides)**  
> Minecraft is essentially split into two halves; The Server side and the Client side.  
> These sides vary rarely have access to the same information as each-other without some help.

While working with Minecraft, you'll become familiar with having to write code specifically for particular "Sides" of the game loop.

To put it simply, while _"Physical Server"_ and _"Physical Client"_ are used to refer to what you would typically associate with these terms (A Multiplayer Server, and the client the player uses to play), we particularly have to consider the **Logical Server** and **Logical Client**.  

The **Logical Server** is where the game's logic is run, handling stuff like Entities and their AI, Inventories, Block and Item registries etc.  
While the **Logical Client** is where we do primarily Rendering tasks.

You'll learn more about these and how to sync information between them, but the important thing to remember at the moment is that while the _"Physical Server"_ has access to **Logical Server** code, the _"Physical Client"_ can handle both **Logical Server** and **Logical Client** code, specifically in Single Player.

<br>

> **Networking**  
> Networking is the solution to our Sides issues. _(Mostly)_

While our logic and data is split between the Logical Server and Logical Client, this can cause issues with desync.  
For example, if we have a mod that lets the player keep coins in a wallet, if we don't tell the Client how many coins the player has (even in Single Player) then the Client can't accurately display that information in a Wallet UI if we decide to have one.

This is where **Networking** comes in. Networking refers to sending data between the Server and Client, using **Packets**.  
**Packets** are essentially custom messages we send that contain data. It's good to think about the process of how a packet is handled;  

A packet is created with data, and you tell your Network Handler if you want to send the packet to the Server, or which player(s).  
The packet then **encodes** the data into the buffer (there's a lot of handy functions for this, don't worry).  
Once the packet is received by the destination, the data is **decoded** from the buffer.  
Finally the packet "executes", which allows you to tell it what to do with the data now that it's been received at the destination.

Specifics on Packets and Networking are somewhat similar between Mod Loaders, but there are a few approaches so it can be easy to get a little lost or be intimidated by **Networking**.  
But when working with Architectury, I'd recommend following their suggested approach from their [Networking Documentation](https://docs.architectury.dev/api/networking).  
**Remember that your packets need to be registered on both sides.**

An imporant thing to note is **to be careful about having Client or Server specific code in your packet execution step.** Since packets are handled on both sides, it can be very easy for your packet to cause crashes with very little info about the issue, so I'd advise you try to handle packet execution logic in a function outside your packet class, especially if you want to use this information for Rendering, like a GUI/Screen.

<br>

---

## Modding Resources
[Architectury API Documentation](https://docs.architectury.dev/api/introduction)  
[Fabric Tutorials (Very similar concepts to Architectury)](https://fabricmc.net/wiki/start#tutorials_for_developing_with_fabric)  
[Forge Community Wiki](https://forge.gemwire.uk/wiki/Main_Page)  