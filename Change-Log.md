Version 0.4.04 (2019.06.04)

* Multiple answers in custom offers
* More flexibility in names, icons, and multipliers for answers
* Hotkeys for offering/resolving custom offers
* More stream deck support
* Ability for streamer/mods to place spark board below the stream
* More control over spark buttons
* Better mod layout
* Easier mod view toggle
* More variety in automated Fortnite offers
* More control over some keywords
* More mod settings saved across page refreshes
* New preset custom offers for GTA5, Paladins, Rocket League
* Network and performance improvements
* Many other bug fixes, small new features, and UI improvements
* More help and documentation

Version 0.3.07 (2019.04.30)
* More traffic reduction (should help with lagging streams)
* Save keywords across sessions
* Improved handling of UI while disconnected
* Improved display of stream state for owner/mods
* Improvements to how the installed app is labeled and handles pinning.
* Installer improvements
* Streamdeck plugin support for connect/disconnect
* Spark board state cleaned up in a few cases, and defaults to on
* Fixes for anon users
* Misc small bug fixes
* Other UI cleanup, improvements, and more customization
* Improvements to online docs ( https://github.com/wahoo-studios/mixguess/wiki )

Version 0.3.05 (2019.04.20)
* Removing hotkeys for disconnect/reconnect

Version 0.3.04 (2019.04.19)

* Separate permissions for running games vs. configuring things
* Disconnect/Reconnect button, with hotkeys.  This is somewhat experimental, still.
* Traffic reduction from game client to mixer (should help with lagging streams)
* Misc bug fixes
* Misc UI cleanup, improvements, and more customization

Version 0.3.03 (2019.04.10)

* More customization of Chat Bot
* Test mode on spark buttons for mods
* More keyword support in spark messages
* More clear button cooldown
* AutoFeed status display in upper right
* Fix to leaderboard not updating when it should
* Fix to channel status not updating
* Misc UI improvements and fixes
* Performance improvements in network and CPU usage for both game client and viewer
* Improved autoupdater (for next time you autoupdate)

Version 0.3.02 (2019.04.02)

* Installer and autoupdater
* More spark button improvements and customization power
* Some performance improvements
* Save moderator permissions
* Let moderators opt out of moderator UI
* Misc bug fixes and better error handling
* Many small UI fixes and cleanup
* Chatbot sign-in is part of startup flow
* More messaging about what's happening with offers even if you didn't guess

mixguess_2019_03_21:
* Improved spark button customization
* Better support for 0-spark buttons
* Support for whispered chat bot messages on spark buttons
* Offer resolutions are shown now even if you didn't bet
* Better handling of hosting (still some known issues)
* Many UI improvements, including no obscured tooltips

mixguess_2019_03_18:
* Interim build to test more button customization

mixguess_2019_03_11:
* Customizable spark buttons
* Spark button fixes
* Chatbot output changes and streamlining
* Other UI improvements and small bug fixes
* More debug logging for tracking issues

mixguess_2019_03_07:
* Interim build to test channel one bugs
* Prototype customization of spark buttons

mixguess_2019_03_01:

* ability to disable the built-in spark board
* small UI improvements

mixguess_2019_02_28:

* fixes to spark interaction with leaderboard
* saving round win leaderboard across sessions
* chatbot command handling improvements
* misc UI improvements


mixguess_2019_02_27:

* added a basic spark board inside MixGuess:

	- built-in spark buttons:  give 20K, 50K, 75K, 100K, 500K
	- each of these is celebrated by the MixGuess Chat bot ("Nice! Marmosetofdeath just dropped 50K sparks!")
	- if you click one of these, it earns you a special icon in the mixguess leaderboard, as a way to show off (for that round only)
	- Each of these also has a satisfying particle effect in our UI
	- For 10K sparks, you can give all players 10 Stars.
	- The star gift is called out over the stream in our UI (particles, "Marmosetofdeath gave everyone a gift of 10 stars!")

* fixed fortnite autofeed going inactive after a few hours
* chatbot defaults to not showing offer resolution messages, since they were annoying
* slightly longer window for "too recent" bets
* channel currency integration improvements
* !mixguess command for chatbot to explain what MixGuess is
* fixed string translation issues
* improved positioning on Edge
* misc UI improvements
