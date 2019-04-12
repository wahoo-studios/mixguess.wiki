<div align="center">

# MixGuess with Automated Fortnite
</div>

## **Overview**

MixGuess has logic to automate offers and round management when the streamer is playing Fortnite.

The backend for this is driven by WatchFor, the tech behind HypeZone.

## **Help**

We’re happy to be there in chat when you’re trying this out.  We can help watch for problems, solve some problems remotely, and explain to chat if something is wonky.  Let Steve (stay@wahoo.com, [@WahooBunny](https://mixer.com/wahoobunny) on Mixer) know if you need anything.

## **Setup**

* Make sure your channel game is set to Fortnite.

## **Startup**

* Run start.bat
* Authenticate with mixer.
* The “Start” button should light up
  * Below the Start button should be text saying what channel the automated system will be watching.  If this is not showing your channel name, let us know.
* Press Start.

You don’t need to do anything after that.  There’s a bunch of UI, but you should ignore it and it will run itself (including automatically starting up, and automatically starting new rounds).

## **Troubleshooting Fortnite Automation**

* If your channel game is set to Fortnite when you start MixGuess, it should automatically engage the Fortnite automated system.
* You can check to see if Watch For knows what’s happening:

  * Open the settings menu and turn on the “Stats Bar” setting.  Close the settings menu.``

  * Check to see if “Receiving W4 Data” is true in the Stats Bar at the bottom of the screen.``

* If there’s still a problem, try making sure “Allow Watch For” is on in settings, and hit “Check Game on Channel”.
* Note : Fortnite offers won’t show up until you’re on the bus!
* Check with Steve ([@WahooBunny](https://mixer.com/wahoobunny)) or Mike Blouin for help!

## **Usage**

There will be an initial delay before the first round auto-starts.  You can go ahead and play, and MixGuess will eventually figure out what’s going on and start offering things to guess on.

Everything’s automated.  Even if something goes wrong, it *should* just start a new round.

You should never have to restart the GC or end/start rounds manually.  New offers won’t start arriving until you’re on the bus.

## **Modes**

We only reliably support **Solo** mode.

Squad/Duos kinda works, but the Watch For system doesn’t reliably detect these modes, so weird stuff happens like rounds resolving late.

Any other modes, like Playground mode and other new modes in Season 7, are not handled by Watch For and won’t work for the guessing game.

## **Notes on Offers**

* Correct guesses are rewarded with simple multipliers, e.g. x2, x3, x4…  we pay out more for the bigger events like Victory Royale.
* Multipliers change as offers get more “risky”, like a Top 5 offer compared to a Top 50 offer.

## **A Note about bad Mixplay disconnects:**

In the past, we’ve seen some surprise mixplay disconnects.  We try to handle those now - if the GC loses connection with Mixer, it should reconnect and keep going with the current round.  Players may have their UI reset to the initial welcome screen - when they click through to the game, they should still have their same star count and active guesses.  This handling is new - we’re still watching this issue.

## **For Best Results**

* Don’t let any images/UI (like shoutouts, follow notifications, giveaway announcements, etc.) appear in the upper-right quadrant of the stream over (or near) the Fortnite scoreboard.  This will do bad things, like ending rounds early.

* HUD at 100% scale works best

* A stream with a high resolution and good bitrate will work best.

## Good
<blockquote class="imgur-embed-pub" lang="en" data-id="9uca5mM"><a href="//imgur.com/9uca5mM">View post on imgur.com</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>



## Bad

<blockquote class="imgur-embed-pub" lang="en" data-id="9uca5mM"><a href="//imgur.com/9uca5mM"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>

![](<blockquote class="imgur-embed-pub" lang="en" data-id="9uca5mM"><a href="//imgur.com/9uca5mM"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>)

(low stream quality)


(follow notification, shoutout obscuring HUD)


(permanent UI in upper right)

## **Other Issues**

Sometimes bad data arrives, and offers are **resolved too early**.  This should almost never happen now.

Sometimes bad data ends a round too soon.  This should almost never happen now.

Please don’t manually manage offers or start/end rounds unless necessary, since it can confuse the automated system.

