# Moderated MixGuess Guide


# Overview

MixGuess allows a Mixer streamer and/or moderators<sup>[1](#myfootnote1)</sup> to run a **guessing game** on top of a stream.  Players guess on events in the stream, earn stars, and compete on leaderboards.

**Moderators** can create, edit, and resolve custom “offers” which players guess on.

Each **round** of guessing gives players a fresh start to compete for a win in the Round Wins leaderboard.

Moderators determine when/how to resolve offers, decide when a round starts/ends, and can gift stars to players whenever they like.

Please read the **Quick Start Guide** for setting up MixGuess the first time.


# The Basics


## The Host Can Give Permission To Moderators

Channel moderators by default don’t see the special moderator UI until the host gives them permission.

In the _Settings -> Mod Permissions_ screen, the host can enable specific moderators with editor permissions.

Moderators can run the entire experience and let the host focus on hosting/playing duties.  Only moderators on a PC browser will see moderator controls.


### Streamer Only?

If the streamer will be managing the guessing game, with no mod help, we recommend starting with just a few simple offers and seeing what you can handle while you play.

<a name="creatingoffers"></a>
## Creating Offers   

Click on one of the **green slots** on the left to create/edit an offer.  Fill in details as desired.  Watch the **preview** pane on the left which shows exactly how the offer will appear to players.

You can ignore the **Preset** and **Category** pulldown menus for now, or refer to _Presets_ section below.

**Lock Timer** determines how long players have to guess on an offer before it locks.  It’s usually a good idea to put in a time here, e.g. 45 seconds, depending on the event (see details below).

**End Offer Timer** determines when the offer should expire.  Offers must still be manually resolved by a moderator, but this timer lets players see when you expect to resolve it.

Using the keyword **[time]** in the **description** will refer to this time and update as it counts down, e.g. “_get a kill in [time]_?” will translate to “_get a kill in 1:19_”

**Multiplier** determines how much a player is rewarded for a correct guess.

**Summary** only shows up when an offer is collapsed, as a way for players to remember which offer is which without having to interact with them.  (Note that moderators always see uncollapsed offers, so the summary won’t show up for you after the offer is created.)

Click the **Offer** button when you’re ready for the offer to appear to players.

If you want to save your changes but delay making this offer to players, click **Save**.  The next time you open that offer for editing, your changes will still be there.

For more details, see _Advanced Offer Editing_ below, or refer to the reference guide in-game (click on the ? icon near the top of the Edit Offer window).


## Editing Existing Offers

Mouse over an offer and click on **Edit** to edit an offer after it’s been created.

To let a timer continue as it is, leave the timer box empty.  To reset the timer to a new time, enter the new time in the timer box.  To explicitly remove a timer, enter 0 in the box.


## Resolving Offers

Mouse over an offer and click on the **Call** button.

**Yes**:  Players who guessed “yes” will get a star reward.

**No**:  Players who guessed “no” will get a star reward.

**Refund**:  All players who guessed will get their original stars back.

The “reason” text will show up to a player when they see the offer resolution animation.


## Locking/Unlocking Offers

Mouse over an offer and click on **Lock** or **Unlock** button.  Players can’t guess on locked offers.


## Enabling Other UI

Some moderator displays are turned off by default to avoid clutter.  Open the Settings menu (gear icon) to hide/show additional panels.


# Managing Rounds

You can hide and show the **End/Begin Round** button by turning on “Round Controls” in the settings menu.

**End Round** will finalize all player scores, show the round winner(s), and show the leaderboard panel with the final round scores and current round wins.

All offers must be resolved before the round can end.

**Begin Round** will clear the current round leaderboard and let you create new offers.

Each new round resets player stars, so all players have a fair chance to compete for the next round win.

# Advanced Offer Editing

You can click on the ? icon near the top of the Edit Offer window to get a pop-out **reference sheet** for editing offers.  This is a quick guide to formatting characters, special keywords, and more.

Note that an offer slot will retain your most recent edits.  You can make an offer, eventually resolve it, and then easily make the same offer in the same slot.  You may want to designate a slot for a repeating offer, like “Will Bob score in 2:00?” and simply re-offer it each time it ends or is resolved.


## Keywords

A keyword used in an offer description will automatically be filled in when displayed to the player.  These are designed to give you more flexibility when editing offers, and let you use presets without having to edit them.

**[streamer]** - the streamer’s mixer name (e.g. Will [streamer] win this match?)

**[time]** - the time before this offer will be resolved (e.g. Will Bob get a kill in [time]?)

You can also add your own keywords in _Settings -> Edit Keywords_ and then use those in your own descriptions. See [this page](https://github.com/wahoo-studios/mixguess/wiki/Keywords) for more on keywords.


## Presets

Presets help you make offers without having to fill in all the details every time.

Click the category pull-down on the right to pick a category of presets.

Then click the preset menu on the left to fill out the offer from one of the presets in that category.  You can edit an offer after filling out the details from a preset - this won’t change the preset.


### Adding New Presets (advanced)

The default presets are loaded from JSON files in the “offers” folder where the MixGuess game client was installed.  You can add new JSON files or edit the existing ones to add new presets.  

Make sure these are valid JSON files when you’re done - we recommend using an online JSON editor that checks your changes.  When creating a new offer preset file, it’s easiest to start with a copy of an existing one.


### Uploading Presets (advanced)

Mods can upload preset JSON files.  This allows a remote mod (who doesn’t have access to the “offers” folder where MixGuess is installed) to use their own presets.  This also makes those presets available to other mods.  This is not currently saved across MixGuess sessions - the next time the game client is run, it will just have the default presets loaded.

Use the same format as the preset files in the “offers” folder.  Make sure the file is valid JSON before uploading.  Use the **from category** pulldown and choose the **upload new…** option to upload a new preset.


### Presets and Localization

Each preset fills in offer values in a single language.  If there’s a localized version of the presets you want, they will be in a specific preset file marked with that language, e.g. “fifa_offers_es” for Spanish.


## Recents/Favorites

Click on the **heart icon **to access recent and favorite offers.  Any offer you’ve edited recently will show up in the list of recents.  Click on an item in the list to fill your current offer window with the same values.

We’re working on a way to mark “favorites” in this list, but it’s not done.


# Advanced Offer Resolving

Keep an eye on your active offers so you can resolve them in a timely way when events happen in a game.

If an offer has an offer timer on it (“Will Bob score a goal in 2:00?”), players will expect you to resolve that offer when the timer runs out.  To help with this, MixGuess will play a sound to remind you a timer is running out.


## Late Guesses (after the fact)

If an offer isn’t locked when the corresponding event happens in the game, a player might try to slip in a late “guess” when they already know the answer.

For example: there’s an offer about scoring a goal, and it’s not locked, and the players see the streamer score a goal, so they quickly try to slip in a guess.

This is a good reason to have **lock timers** on all offers - to force players to commit early.  If an offer has already locked by the time the event happens in the game, then there’s no problem.

But if the lock timer hasn’t yet expired, and the event happens in the game, some players will try to enter a guess after they see that event happen.

To combat this, MixGuess will automatically refund guesses that happened “too close” to when an offer is resolved.  For manual offers, this window of time is set to 3 seconds.  If a player’s guess arrived less than 3 seconds before you resolved the offer, the stars they guessed with are refunded with a message explaining why.

It’s a good practice to lock an offer immediately when you see the event happen in the game.  If you locked the offer in a timely manner, you may want to wait 3 seconds before resolving the offer, so that players who guessed correctly just _before_ the event will still get a reward instead of a refund.


## Offer Being Resolved

Players can’t make guesses on offers that are actively being resolved (e.g. a mod has clicked on the **Call** button, but hasn’t picked yes/no/refund yet).  This also helps keep players from making an obvious guess when you’re about to resolve something that just happened.


## I Need To Quickly End the Round!

It’s often easiest to quickly lock all the offers that aren’t already locked, and then take your time resolving each offer before ending the round.

<a name="giftingstars"></a> 
# Gifting Stars

Celebrating in-game events by gifting stars to all players can be a cool way to keep players connected to the streamer’s immediate experience, even if there was no offer around that event.

Everyone gets the same amount, so it’s generally fair, though more appreciated by players who have no stars on hand for upcoming offers.

Turn on the “Give Stars UI” in the setting menu to access this feature.  You can enter a message to explain why they’re getting free stars.


## Examples

Free Stars to everyone when...



*   Streamer picks up a legendary weapon
*   Streamer opens a chest
*   Streamer catches on fire
*   Streamer swears
*   Robey makes another horrible pun
*   Someone follows/subscribes to the channel

More Star Ideas:



*   The Reverse Drinking Game:  Each time streamer takes a drink, everyone gets 10 stars
*   Encouraging viewer count: I’ll give you 10% of viewer count stars
*   Encouraging sparks:  A 10K spark donation means everyone gets 10 more stars.


# Player Experience

Players don’t see you editing offers.  They just see offers appear or change when you finish editing.

A player who makes a guess on an offer will see the results of that offer when you resolve it.  A player who did _not_ guess on an offer will simply see that offer disappear when it gets resolved.

A player who guessed too recently before the resolution of an offer will see a message about their guess stars being refunded.

Any player who makes a guess in a round will show up in the round leaderboard.

Scores in the leaderboard reflect unused stars _plus_ any stars currently riding on a particular guess.


# Suggestions on Being a Good Moderator


## Writing Good Offers



*   Have a few **long-term** offers
    *   Long offers (“will I win the game?”) are nice to provide a long-arc experience, long-term interest and retention.
    *   They’re also generally easier to make.
    *   But be careful to define them clearly (what is the end of the game?)
*   But don’t make **too many long-term** offers
    *   Many offers that stick around the whole session can slow down the experience, gum things up - it’s nice to have a flow of offers that come and go and reward players continually along the way.
    *   Find offer sequences that naturally chain together, or work toward a culminating event, like
        *   _Top 10_ to _Top 3_ to _Victory Royale_.
        *   _Score 2 goals, Score 4 goals, Score 6 goals..._
    *   Look for a natural time limit:  Example: _Will the player score 3 goals before halftime?_
        *   offers without a time limit are hard to know when to resolve, and end up becoming “whole game long” offers.
    *   Use the timer system
*   Allow a viewer to **leverage knowledge** and observation skills
    *   Example: “will the player survive their next encounter” depends on the player’s health/weapons, how well she’s playing currently, how tough the competition seems today, etc.
    *   They better they know the streamer, and the more they watch, the better they’ll do in the game.
*   Use reasonable **lock timers**
    *   Always have a lock timer.  It’s hard to deal with offers that are still open when the event happens.  Lock timers help mitigate this.
    *   Lock timers longer than **45 seconds** are easier for players to react to.  45-60 seconds is a good range.
    *   Find game events that happen every few minutes, _not sooner_.
        *   If a game event is frequent, and likely to happen sooner than the lock timer, it’s not a great offer.  E.g. “get a kill” in a game where kills happen every 30 seconds is not ideal.


## More Suggested Offers


### Some Easy Offers



*   Will streamer get another kill before dying?
*   Will streamer die before the end of this fight?
*   Will streamer reach X position before dying?
*   Will an on-screen number reach X?  (kills, power, rank, materials, etc.)

Remember to add time limits to these as needed.

See also “Meta-offers” below


### Teammate Offers

Will streamer’s teammates reach the exit before streamer?


### Streamer-Coached Offers

Streamer says : “Will I make this jump?  Get your guesses in now!”  They _wait for people to make their guesses_, and lock the offer, and then try to make the jump.


### Meta-Offers

Guessing on stuff outside the game itself can mix up the action a bit and keep viewers interested in both the game and the player.


#### Streamer Actions

You can make offers about stuff the Streamer does regardless of the game they’re playing.



*   Will Streamer say a swear before the end of this level?
*   Will streamer take a drink before the match starts?


#### Channel Actions



*   Will we hit **200 viewers** before the end of the match?
*   Will we hit **1mil sparks** before the end of the match?

Making offers about activity in Chat often doesn’t work well - it sometimes goes way too fast to easily moderate.


## Coordinating

It’s nice to have more than one moderator helping out - managing many offers at once can be difficult.

Moderators can decide to “**own**” certain slots.  For example, ModDavid handles slots 1+2, which are about the streamer’s current quest and collected items, and ModMaria handles slots 3+4, which are about kills and health.

Have moderators hold their own **voice chat** while they’re watching the streamer play.  They need to be quiet enough to hear what the streamer is saying, but they can occasionally ask each other to clarify something (“Did he just get a kill?”) or resolve something (“Will you resolve the top offer for me?  I’m in the middle of something else…”) or respond to a streamer request (“He asked for a shotgun guess - will you take that one?”).


## Calling out Things to Viewers (Host or Moderators)

E.g. “Looks like everyone guessed I’ll win this match!”

“Everyone is guessing no!  Nobody wants to go against the grain?”

Leaderboard state:  “Dave is pulling ahead, guys… 1000 tickets and the next closest is 650!  Come on, Reginald, you can catch him!”

[What are some less obvious things we can call their attention too? This will partly depend on what we display.]

<a name="usingrounds"></a> 
## Using Rounds

Each round starts all players on a level playing field, with the same number of stars.  Breaking a long experience into short rounds makes the game more fun for new players, or players who have made bad guesses and have no hope of catching up in the current round.  It also makes the experience more active, celebrating each individual round winner as the rounds come and go.

We've found that 15 minutes is a good round length to shoot for, but see below for suggestions on where to end rounds.

<a name="endingrounds"></a> 
## Ending Rounds

Communicate clearly to the viewers ahead of time when and why you are going to end a round.

There are many ways you can go about defining the end of a round. It all depends on your game style and the streamed content you are playing along with.

Some example reasons for ending a round:



*   End of a game round/match/level
*   Player Death
*   Completion of a quest
*   End on a regular timer (if taking this approach it can be handy to tie this to the timer to one of your offers)

Try to pick a round ending event (or combination of events) that happens frequently enough that it allows new players to join the game and feel competitive. 


# More Info and Help

If you have questions or feedback, please get in touch with Steve ([stay@wahoo.com](mailto:stay@wahoo.com)) on the MixGuess dev team.


<!-- Footnotes themselves at the bottom. -->
## Notes

<a name="myfootnote1">1</a>: 
     We’ll use the word “moderators” or “mods” to refer to anyone moderating a game, but the host can choose which moderators have permissions to moderate the mix guess game.

