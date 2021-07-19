# Place all concerns that need addressing at the next coder meeting. Please sign your concern so you can represent it during the meeting. Thank you!

# Upcoming

* Making repos public - @DenimRed
  * What might need to stay private?
  * There's been mention of getting people interested in behind-the-scenes development of the project. If we make things public, having detailed documentation (particularly javadocs and comments) will prove _doubly_ valuable in that regard.
  * Getting other teams to make issues would be great, though they would need GitHub accounts to do so.
  * Most of our work isn't necessarily visible. Making full use of GitHub's milestones may help display our actual progress, instead of just relying on releases and #code-showcase posts.

* Multi-Prototype Project structure - @RyanV97
  * How should we properly structure our folders for multiple prototypes? Should they all be in the same gradle project, or split into multiple gradle project folders? Should we use a gradle multi-project module setup, and does that work with Architecture/ForgifiedLoom? 

* Re-evaluate mappings decision - @DenimRed
  * Projects like [Crane](https://github.com/architectury/crane/) will be able to fix the issue of missing parameter/lvt names for Mojang's mappings, and Forge has adopted the official mappings as their default of choice.

## 2021-04-03

* Consistent Mod IDs
  * Prefix? (e.g. `cnc_blocks`, `cnc_entities`)
  * Java package naming? (e.g. `org_cryptcraft_blocks`)
    * Note: `.` is not allowed in mod ids.
  * Length is important (builders and other teams may need to type it a lot in commands and other places)
* Mixin guidelines (naming convention to avoid conflicts, on interfaces too?)
* For common game objects (blocks, items, entities, etc.): Separate mods or one big mod?
* Monorepo file structure (common/forge directories)
* Mohist


## 2021-02-07

* Java/Kotlin
* Groovy/KTS
* PR reviews are stalling
* CryptMaster is on CurseForge now, do we want to provide a public issue tracker?
  - Who do we provide support for?
  - Should this project be moved to a public code repo? If so monorepo or single CryptMaster repo?
* ktlint setup guide/template? Which gradle plugin to use (spotless?)?
* Collaboration on specific aspects of the mod is clunky -- would it help to have subteams with their own channels/group chats for features like the combat system that have several people working on them at the same time?
* Internal documentation (i.e. documenting things we're building, or formats for JSON resource files we create)
  - Separate wiki in CryptCraft?

## 2021-02-03

* Architectury for those who want it
* _(Tabled)_ GUI system talks, Compose UI & CryptGui
* CC-BY 2.0 for artist licensing
* MIT for code licensing
* _(Tabled)_ Extract CryptMaster to its own repo
* _(Tabled)_ Extract CryptGui to its own repo
* We will use ForgifiedLoom
* We will use Yarn mapping and comment on any mappings that don't make sense.
  * There is the possibility of having some Mojmap in as well but we will try to avoid if possible.
* MultiMC trial with TofuToons is our current distribution method
* Xenoflux handling CI for Distributing dependencies (cursemaven, maven, architectury common)
* Please post progress updates and work finished in #only-code and ping me to pin it!