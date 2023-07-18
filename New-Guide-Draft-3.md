<p align="center"><img src="https://i.imgur.com/y8vKhbv.png"></p>

# Crypts & Creepers - Introduction to Prototyping
Welcome to this little (but hopefully helpful!) guide to help you with getting started with Minecraft Modding and prototyping for C&C.  

The aim of this guide is to provide information on getting a development environment setup for making a mod, and to give you some basic information and tips based on our experiences.

While I will try to explain some common/core concepts to try and help you understand how to make mods effectively, this won't be a complete tutorial guide on modding. We aim to make more some in depth resources for specific or more advanced topics, but the goal of this particular guide is to help you get setup and ready for the basics. I will, however, be linking you to more step-by-step tutorials and guides.

> _**While I may link to relevant pages for various terms used in this guide, you aren't expected to download anything or read everything from all of these pages unless specified. This is simply to help point you to some places with more details on particular topics.**_  
> _So don't worry if you find yourself on a random Github repo and unsure if you need to download anything or not!_

<br>

---

## Prerequisites
To start, you'll need to make sure you have an IDE to do your coding in.  
We **highly** recommend [IntelliJ IDEA](https://www.jetbrains.com/idea/) (The Community Edition is free and extremely powerful as is)  
<br>

---

## Setup
To actually get modding, you'll need to get yourself a Project setup with [Gradle](https://gradle.org/).  
Gradle is simply a tool that handles a lot of tasks and building for us.  

For C&C, we're currently targeting the [Fabric mod loader](https://fabricmc.net/), and so that is what this guide will be focused on.  
There are two methods we recommend using to get setup for prototyping; [Our Prototyping Template](#template) or [The Minecraft Development Plugin](#minecraft-development-plugin)

### Template
We've put together a simple Template to allow for quick and easy setup. The template has some adjustments made to it, and may be adapted further in the future as the project evolves and we determine things like Common Shared Libraries etc.

You can [**download or fork and clone the template**](https://github.com/CryptCraft/Prototyping-Template)  
Once you have the template on your computer, simply rename the folder as you like, and open it in IntelliJ to begin setup.  

![](https://i.imgur.com/XNV43SW.png)

IntelliJ will handle the majority of the work for you, which may take some time. Once imported, follow the README for additional setup, and some basic info on the template.

### Minecraft Development Plugin
>**Whether you wish to use this method or our template, I would highly recommend installing this plugin either way as it has some quality of life features that can be handy for Minecraft modding.**

IntelliJ allows us to use Plugins to add additional features for making our coding lives easier.  
One such plugin is the [Minecraft Development Plugin.](https://mcdev.io/)

With this plugin installed, when you go to create a New Project in IntelliJ, you'll have a Minecraft tab, which has a number of options for setting up a basic starting template for some of the various mod and plugin loaders.

![](https://i.imgur.com/nQrMFiS.png)  
> **Be warned;** The plugin can be somewhat sensitive when it generates your mod files, especially based on how you name your project.
>
> From my testing, **do not use spaces, numbers, underscores, or uppercase letters** in your Project Name. For some reason these cause your base mod files to not generate properly, missing the basic starting code they need.
> 
> A working mod class should implement ModInitializer as shown below, so if your starting code doesn't then you can just do this manually
> ![](https://i.imgur.com/yksPW5x.png)

We want to make sure we select `Fabric` as our Platform, and `1.19.2` for our Minecraft Version.  
The various other Version properties should automatically choose the latest versions, so these should be fine to leave as is unless you have specific requirements.  

**We do recommend selecting `Use Official Mappings`** to set your mappings to "Mojmap", which is our recommended mappings.  
Mappings determine what different classes, functions, and parameters are named within the Minecraft source code, and so the main reason we suggest using a specific set of mappings is so that we can more easily understand your code and helps Code Mentors provide assistance with less confusion from these things being differently named.

**JDK** needs to be `Java 17` for 1.19.2. Luckily IntelliJ can install and manage your JDK versions.

There are some additional options you can adjust while creating a project too;

![](https://i.imgur.com/2HzQ53G.png)  
**_Optional Settings_** are handy and can be set as you like, but these can also be changed later.
###### _(Please note that Repository here only changes the links within your mod metadata, and doesn't set the actual repository you use for Version Control)_

![](https://i.imgur.com/ImkUWPB.png)  
**_Build System Properties_** are some basic Project settings, which the Minecraft Plugin also uses which means it's worth setting them up;
- **Group ID** is used to define, and setup, the base package structure. Unless you have a preference, it may be wise to default to `dev.cryptcraft` for consistency across our prototypes.
- **_Artifact ID_** will be used as your Mod ID. **Remember to keep this lowercase, and do not use spaces or special characters outside of `-` and `_`**
- **_Version_** is simply the version number of your mod. It is recommended that you stick to [Semantic Versioning](https://semver.org/).  
###### _(While the Semantic Versioning page is quite long and full of words, the Summary should give you the basic understanding. This isn't **vital** though.)_
<br>

---

## Common Modding Concepts and Tips
Before you get started, understanding some concepts about Minecraft Moddings will help you a lot.  
It is also recommended that you refer to the [**Fabric Wiki Tutorials**](https://fabricmc.net/wiki/tutorial:primer) as there is a lot of information here that can help you achive most common goals when modding.

### **Your Main Mod Class(es)**  
Your Main Mod Class (and Client Mod Class) will be the initial point of contact for your mod with Fabric, also known as Entrypoints. From here we kickstart everything we need on initialisation, such as registration.

It's important that you make sure the entrypoints in your **fabric.mod.json** file match the package location and name of your Mod Classes so that Fabric can initialize your mod.

### [**Mod IDs and Identifiers/Resource Locations**](https://fabricmc.net/wiki/tutorial:terms#mod_id)  
Mod IDs are simply a unique string that is used to define and refer to your mod. They must be lowercase, and cannot contain spaces or special characters outside of `-` and `_`.  

Your Mod ID is used in quite a few places, most commonly when registering objects and referencing assets under your mod's namespace.   

This means you will usually find yourself using your Mod ID in `ResourceLocation`s (also known as `Identifier`s in other mappings.) which are what we use to define a path to a particular asset or object, within a specified namespace.  

For example. Creating an ```ResourceLocation``` as follows;
```java
new ResourceLocation("my_mod", "textures/some_texture.png");
```
will create an identifier that refers to an asset located at `assets/my_mod/textures/some_texture.png`.

### [**Registration**](https://fabricmc.net/wiki/tutorial:registry)  
Registries are where we tell Minecraft about our brand new shiny Item, Block, or most other types of content, that we want to add to the game.
Registration happens as the game loads, and as such isn't typically something we can adjust once the game is done loading.

### [**Events**](https://fabricmc.net/wiki/tutorial:callbacks)  
A lot of the time when you want to _"Do X when Y happens"_, you'll want to work with an Event.

Events are how Minecraft sends out information about a particular thing happening in the game, with information about what happened and relevant objects involved.
Common interactions and mechanics such as Entity Interaction, Explosions, Deaths etc. have Events which "fire" and run any code that is listening for these events.

Just because something doesn't have an existing event, doesn't mean it's impossible to execute code when it happens thanks to Mixins (But don't worry about those until it's necessary)

For reference:
- https://fabricmc.net/wiki/tutorial:events
- https://fabricmc.net/wiki/tutorial:mixin_introduction

### [**Common, Server, and Client code (aka Sides)**](https://fabricmc.net/wiki/tutorial:side)
Minecraft is essentially split into two halves; The Server side and the Client side.  
These sides vary rarely have access to the same information as each-other without some help.

While working with Minecraft, you'll become familiar with having to write code specifically for particular "Sides" of the game loop.

To put it simply, while _"Physical Server"_ and _"Physical Client"_ are used to refer to what you would typically associate with these terms (A Multiplayer Server, and the client the player uses to play), we particularly have to consider the **Logical Server** and **Logical Client**.  

The **Logical Server** is where the game's logic is run, handling stuff like Entities and their AI, Inventories, Block and Item registries etc.  
While the **Logical Client** is where we do primarily Rendering tasks.

You'll learn more about these and how to sync information between them, but the important thing to remember at the moment is that while the _"Physical Server"_ has access to **Logical Server** code, the _"Physical Client"_ can handle both **Logical Server** and **Logical Client** code, specifically in Single Player.

### [**Networking**](https://fabricmc.net/wiki/tutorial:networking)  

While our logic and data is split between the Logical Server and Logical Client, this can cause issues with desync.  
For example, if we have a mod that lets the player keep coins in a wallet, if we don't tell the Client how many coins the player has (even in Single Player) then the Client can't accurately display that information in a Wallet UI if we decide to have one.

This is where **Networking** comes in. Networking refers to sending data between the Server and Client, using **Packets**.  
**Packets** are essentially custom messages we send that contain data. It's good to think about the process of how a packet is handled;  

A packet is created with data, and you tell your Network Handler if you want to send the packet to the Server, or which player(s).  
The packet then **encodes** the data into the buffer (there's a lot of handy functions for this, don't worry).  
Once the packet is received by the destination, the data is **decoded** from the buffer.  
Finally the packet "executes", which allows you to tell it what to do with the data now that it's been received at the destination.

Specifics on Packets and Networking are somewhat similar between Mod Loaders, but there are a few approaches so it can be easy to get a little lost or be intimidated by **Networking**.

**Remember that your packets need to be registered on both sides.**

An imporant thing to note is **to be careful about having Client or Server specific code in your packet execution step.** Since packets are handled on both sides, it can be very easy for your packet to cause crashes with very little info about the issue, so I'd advise you try to handle packet execution logic in a function outside your packet class, especially if you want to use this information for Rendering, like a GUI/Screen.