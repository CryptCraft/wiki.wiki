# What you **need** to know before you get started!

## The Basics
* Minecraft version: 1.16.5
* Mod loader: Forge
* IDE: IntelliJ
* Style guide: [Android](https://source.android.com/setup/contribute/code-style)
* Configuration file format: TOML
* Gradle plugin: Forgified Loom
* Mappings: Yarn (PLEASE document anything that Yarn mapping fails to cover!)
  * If you are insistent using Mojmap mappings, please message @CoderLead in Discord to let us know
* Language: Kotlin is heavily encouraged but optional.
  * You can still use Java if you need to.
  * The effort of learning Kotlin is less than the effort it takes to program in Java


## The details
* MIT will be used for code licensing
* CC-BY 2.0 will be used for asset licensing
* MultiMC is currently undergoing a trial run (by TofuToons and Coders) as our distribution method
* Hosting of the distributables will occur on a public mono-repository on github
  * Discussion is continuing on how developers can extract their repos out of the mono-repo.
* Xenflux is setting up Continuous Integration to handle distribution dependencies
* We should use KTS buildscripts instead of groovy (build.gradle)
  * Xenflux can help you make the switch, which does not take very long.
* We will support the Architectury API, if you wish to use it.
  * If you do this and it's possible your code will be depended on by another developer, you *must* provide support for your API to those other developers if they do not use Architectury.
  * Consider installing the [Architectury plugin for IntelliJ IDEA](https://plugins.jetbrains.com/plugin/16210-architectury) if you wish to use the Architectury API.

## Some Nitty Gritty
* At the developer's discretion, you are encouraged to use "cnc_" as the prefix for your Mod ID unless you want to support your code, without prefix, outside of the project. If you do go this route, please ensure proper documentation so other CnC developers understand what your Mod ID is.
* When naming your mixin, please use the convention of <name of class><type of mixin>
* To avoid conflicts with other functions inside and outside of this project, it's recommended you name your functions with a project prefix such as cnc_ or something similar to cryptgui_ or cryptmaster_ where necessary. You may also use the @Unique annotation.
* Maintain both common and forge directories in the monorepo file structure.


## Currently used mods
* [Simple Voice Chat](https://github.com/henkelmax/simple-voice-chat)
* [Create](https://www.curseforge.com/minecraft/mc-mods/create)

## Code Reviews
If you're pushing code that will touch anyone else's code or any other part of this project, get a code review. You should always try to get your code reviewed by someone who did not review your last commit.

This has a dual purpose of preventing code deterioration through isolated pairings while also helping shuffle us around and interact with each other enough that we all get to know each other better :)

# Installing IntelliJ IDEA
Head to the download [here](https://www.jetbrains.com/idea/download/) and grab the Community edition. Ain't nobody got time to *pay* for developer tools!
![Install image](https://i.imgur.com/5UPLjfw.png)

No checkboxes necessary!

# Github time!
(Required) [Learn how to use Github!](https://guides.github.com/activities/hello-world/)

(Optional) Grab [Sourcetree](https://www.sourcetreeapp.com/) to manage your code. It's *way* easier to visualize branches, check working copies, and managing merges with this software.

Make sure you understand the Github terminology because up next, you'll need to [fork the prototype repository](https://github.com/CryptCraft/early-prototypes)

![FORK IT](https://i.imgur.com/4baLXqh.png)

and then create a feature branch, starting with "feature/" all lower case, and hyphens - between words. So if I wanted to add my butt as a feature, it would look like this

![MY BUTT!](https://i.imgur.com/JmeqxcK.png)

then you'll want to immediately issue a pull request, or PR

![PULL REQUEST](https://i.imgur.com/m65Ponv.png)

Be sure to copy the URL of the next page and paste it into our #pull-requests channel.

The URLs look like this: https://github.com/CryptCraft/early-prototypes/pull/##

![](https://i.imgur.com/AtsHbFi.png)