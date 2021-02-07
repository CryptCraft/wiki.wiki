# Place all concerns that need addressing at the next coder meeting.

## Upcoming

* Java/Kotlin
* Groovy/KTS
* PR reviews are stalling
* CryptMaster is on CurseForge now, do we want to provide a public issue tracker?
  - Who do we provide support for?
  - Should this project be moved to a public code repo? If so monorepo or single CryptMaster repo?
* ktlint setup guide/template? Which gradle plugin to use (spotless?)?
* Collaboration on specific aspects of the mod is clunky -- would it help to have subteams with their own channels/group chats for features like the combat system that have several people working on them at the same time?

## 2021-02-03

* _(Pending YES)_ Architectury for all?
* _(Tabled)_ GUI system talks, Compose UI & CryptGui
* _(Pending Artists)_ Mod licensing recommendations
* _(Tabled)_ Extract CryptMaster to its own repo
* _(Tabled)_ Extract CryptGui to its own repo
* _(Pending ForgifiedLoom)_ ForgifiedLoom and ForgeGradle concerns
  * Support (FL devs are great to talk to and quick to fix issues, while FG has more existing tutorials and has Forge's support)
* _(Pending Yarn+Mojmap combo)_ What mappings should we use? (MCP, Yarn, and/or Mojmap)
  * Usability with ForgifiedLoom/ForgeGradle
    * Both can do all three, but ForgeGradle can only support Yarn via third-party additions like [tterrag's maven](https://www.tterrag.com/yarn2mcp/) (his Yarn-only mappings _should_ be up to date if you check the maven for the nightly builds, but the MCP+Yarn ones are outdated).
  * _(Pending Artists)_ License concerns (Especially for Mojmap)
  * Completeness (MCP vs Yarn; Mojmap missing param names)
    * The developers for ForgifiedLoom are hoping to allow Mojmap to be supplemented by Yarn to add parameter names, but this is not currently available.
* _(MultiMC trial with TofuToons)_ Distribution (curseforge slowness issues, modrinth, modpack distribution)
* _(Xenoflux handling CI)_ Distributing dependencies (cursemaven, maven, architectury common)
* _(Post in #only-code and ping me to pin it!)_ Progress updates, informing eachother of work done (quick showcase?)