# Here lies all answered design concerns

## Our main design doc (onto which all of this should be added) is here: https://docs.google.com/document/d/1c0IN6LQzO1bpiRqByDjFxG2S_LSJBucbHkAtw3Y1JAQ

### Once a concern has been answered, it should be placed into the doc and removed from this page. Think of this page as the mid-meeting, editable buffer space before the information gets properly sorted into the final doc.

* What is the priority of developing this mod for use by the public?
  * It’s low priority to be done (by the public) after it’s stream-ready.
    * There are still some public-ish things we will want in the private version of the game.
    * Primarily, the game should still be playable without DM support.
      * This means combat will require AI.
      * Quest tracking will need to work from start to end.
      * A map population system must be built.
  * Once the mod is fully playable on a Stream, we can release it to the public
    * This will require us to select a maintainer.
    * This will give issue tracker and PR access to the public.

* Does every party have its own DM?
  * We don’t know yet but focus priority on 1 DM role
    * Run a test session to see optimal DM strategies
    * May lead to sub-DM powers

* How do we handle object destruction during combat?
  * There will be no environment destruction at all
  * There will be a discussion about dealing with combat-created trees

* How does redstone interact in a turn-based system?
  * No redstone should be involved during combat
  * Mobs (and thus combat) will be in a redstone-free zone

* How do out-of-combat mobs operate?
  * Tabled for design discussions later but...
  * There will probably be simple pathing. Consider possibility of including time-based routines, ambushing, and patrols.

* How does fleeing combat work?
  * Tabled for design discussions later but...
  * Combat should have an invisible radius. Once left, the user (or party?) counts as fled.

* How do enemies act when combat has been fled?
  * Do they return to whence they came? Yes!
  * Do they get all their health back? Yes!
  * Does their party get resurrected? Yes! On a respawn timer.

* What options does the DM have when controlling a mob?
  * User story will be made for this but...
  * They should have all the controls a player has.

* Should we allow some kind of limited building?
  * No.

* How does a DM's powers relate to that of content authors? Is it equivalent?
  * Do they have the same powers as server OPs?
    * Probably, but server OPs are encouraged not to participate or interfere with gameplay.
  * How does a user become a DM?
    * (Dave's answer) Set by OP.
  * How does the DM interact with combat?
    * "The same way a player interacts with combat"
      * Does have the caveat that a DM can change who they are in control of while a player cannot.

* Server stability
  * Can we handle more than 25 players?
    * We do not know. We should have a monthly pile-on where we figure this out over time.
  * What kind of server will we end up with?
    * Ross will figure some of this out

* Will there be any objectives related to combat outside of “defeat enemy?”
  * No
