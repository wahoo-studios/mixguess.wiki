These are instructions for advanced usage of presets - creating preset JSON files to save time when making offers later.

## Adding New Presets

The default presets are loaded from JSON files in the “offers” folder where the MixGuess game client was installed. You can add new JSON files or edit the existing ones to add new presets.

Make sure these are valid JSON files when you’re done - we recommend using an online JSON editor that checks your changes. When creating a new offer preset file, it’s easiest to start with a copy of an existing one.

## Uploading Presets
Mods can upload preset JSON files. This allows a remote mod (who doesn’t have access to the “offers” folder where MixGuess is installed) to use their own presets. This also makes those presets available to other mods. This is not currently saved across MixGuess sessions - the next time the game client is run, it will just have the default presets loaded.

Use the same format as the preset files in the “offers” folder. Make sure the file is valid JSON before uploading. Use the from category pulldown and choose the upload new… option to upload a new preset.

## Example Preset JSON file contents
```
{
	"label" : "Example Presets",
	"offers" : [
	  {
		"summary": "win",
		"name": "Will [streamer] *win* this match?",
		"multiplier": 3,
		"lockTimer" : "45",
		"betTimer" : "0",
	  	"linkedMultiplierIsToggled" : true,
		"answers" : [
			{"active": true, "name": "Yes", "multi": 3, "icon": "YES"},
			{"active": true, "name": "No", "multi": 3, "icon": "NO"},
			{"active": false},
			{"active": false}
		]
	  },
	  {
		"summary": "1000 score",
		"name": "Will [streamer] reach *1000 score* in [time]?",
		"multiplier": 2,
		"lockTimer" : "45",
		"betTimer" : "3:00",
	  	"linkedMultiplierIsToggled" : true,
		"answers" : [
			{"active": true, "name": "Yes", "multi": 2, "icon": "YES"},
			{"active": true, "name": "No", "multi": 2, "icon": "NO"},
			{"active": false},
			{"active": false}
		]
	  },
	  {
		"name": "Will [streamer] *survive* [time]?",
		"multiplier": 2,
		"lockTimer" : "45",
		"betTimer" : "2:00",
	  	"linkedMultiplierIsToggled" : true,
		"answers" : [
			{"active": true, "name": "Yes", "multi": 2, "icon": "YES"},
			{"active": true, "name": "No", "multi": 2, "icon": "NO"},
			{"active": false},
			{"active": false}
		]
	  }
	]
}
```

**Keywords** can be used in presets. 

Click on this [link](https://github.com/wahoo-studios/mixguess/wiki/Keywords) for more information about keywords. <br>

**Feature Coming Soon!** <br>
<img src="https://i.imgur.com/MzXK2Jr.jpg" width="380"> 
<br>

You can choose the **icon to use in a preset offer** by inserting the correct icon name. You can see the icon name by **hovering over** the icon with your mouse in the select icon menu.

## Presets and Localization
Each preset fills in offer values in a single language. If there’s a localized version of the presets you want, they will be in a specific preset file marked with that language, e.g. “fifa_offers_es” for Spanish.