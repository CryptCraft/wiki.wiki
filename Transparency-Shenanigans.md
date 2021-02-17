### Quick Note
I'm calling it "transparency" since that's what most people have been calling it. Also, this entire article is an oversimplification, I know :P

# Hello!
There seems to be some rather common misconceptions surrounding if we can do transparency for things like the Slimes, or maybe spirits, etc. I've made this little write-up to help dispel some (but not all) of those concerns and talk about why it's a problem to begin with.

## But first, the TL;DR
Transparency is possible! Please don't worry about that! It's just a little glitchy and has a bit of a performance impact. Most of the issues people have been having with transparency are either due to my own personal mistake (sorry) or not actually a problem when you use the assets in the game. That said, there are some important problems that we can't _easily_ resolve with code, so please read on.

## Addressing the common concerns
There's a handful of problems with transparency, but here are the two main ones:
1. **It doesn't look right in Blockbench! (Things are invisible, etc.)**
   - Blockbench doesn't always render things right because its rendering system is fundamentally different from Minecraft's rendering system, which leads to strange discrepancies. That said, some visual artifacts in Blockbench *are* also present in the game, but not always. Case in point: **Please test your work in the game before trying to work around it in Blockbench since it might actually be fine and you could be sabotaging that nice effect you wanted to do.**
2. **It doesn't look right in Minecraft on Simple Museum puppets! (Things are opaque, etc.)**
   - Okay yeah, this one is entirely my fault. Supporting transparency was a low priority at the time but now it's at the top of my list. That said, it's an easy fix. No really, the fix is literally one line of code that I need to change and then you'll suddenly have access to proper transparency (and all of the wacky problems it causes). However, I'm a bit stressed and need a break, so please be patient with me.

Now, despite addressing these issues, transparency is still buggy as hell! But before you get your pitchforks out and start stabbing your computer for not rendering things right, please read on.
## A crash course on rendering except not really
Minecraft renders everything on one of a handful of Render Layers. There's layers for opaque things, layers for transparent things, layers for semi-transparent things (this is the one we want), heck there's even a layer specifically for the enchantment effect, as well as one for the outline effect on mobs.

Now, these layers can be roughly simplified into three types:
 - Opaque Layer
    - On this layer, everything is entirely opaque and transparency is completely ignored, making many parts of the image black. Things like dirt, stone, etc. use this layer.
 - Cutout Layer
    - On this layer, transparency is defined as a binary state. Either entirely invisible, or entirely opaque. Things like leaves, skeletons, etc. use this layer.
 - Translucent Layer
    - On this layer, transparency can be seen in its full glory. Things like stained glass, vanilla slimes, and many special effects use this layer.

Here's a (kinda awful) visual diagram if that's more your jam:

![](https://i.imgur.com/tDjVT1T.png)

Easy enough, right? Transparency is supported by the game, it's all good.

## Except...
The fundamental visual effect of transparency is surprisingly hard for computers to pull off. I won't go into the details, but basically the computer has to carefully render everything on the screen in the correct order to make transparency look accurate. The objects furthest away are rendered first, followed by the closer objects, etc. This is very time consuming, and if you want perfect transparency you have to sacrifice your framerate.

To put it another way: **Computer smart, but computer sometimes make user sad when framerate go down because computer think too hard.**

So what does computer do? Computer take shortcuts.

I honestly don't really know the details of these shortcuts, but I do know that it makes lots of things look weird. To test it, I spawned a giant slime and angled my camera in ways to show off the issue:

![](https://i.imgur.com/xKafJ5v.png)

In the above image you can see how the vanilla slime's transparent layer causes translucent blocks like water and stained glass to disappear. You can also see how both the slime and the stained glass are making the clouds disappear.

![](https://i.imgur.com/b4C5MOz.png)

In the above image, I'm showing the exact same area from the previous image, but from entirely within the slime's translucent layer. You can see how the translucent blocks are completely gone, as are the clouds.

![](https://i.imgur.com/DG8iPqg.png)

![](https://i.imgur.com/QC2eHLE.png)

In the above two images, you can see that this issue also affects tile entities with special renderers. Chests and signs are a great example, since their rendering uses special effects (like the chest's opening animation, or the sign's text).

## So... what does this mean for us? Are we screwed?
No, we're fine! All this means is that transparency will need to be handled carefully. The reason vanilla slimes work is because they have an opaque center cube that almost entirely hides the problem; transparency is just used to sell the effect and add depth. We only need to work around the issue slightly to pull it off.

In my opinion, I think *not* using transparency will make things look far worse than the mild glitches it causes, but that's subjective.

Once I update Simple Museum to support transparency, I'd like everyone to test their slime ideas to see if it works in the context of the game before we make any final decisions. Yes we won't be able to pull off *some* visual effects, but we don't need to completely throw transparency out the window to make it work.

## Thanks for reading!
Please ping me on Discord if you have any specific questions or concerns. I'm just a hobbyist so I might not know how to answer some things, but I'd like to be helpful.

<3 Denim

### Addendum: Fabulous
Fabulous (the quality setting that's higher than Fancy and Fast) can mostly resolve the issue due to how it drastically changes rendering. Trouble is, Fabulous is an optional setting, it can't catch *every* issue, and it's disabled when using shaders (Optifine may have ways of solving the problem itself, but Optifine is kind of a wildcard when it comes to rendering so I'm pretty wary). Regardless, I think it would be preferable to design things as if these workarounds didn't exist in order to minimize potential issues and maximize compatibility for the sake of users.