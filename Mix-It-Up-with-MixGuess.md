# Using Button Commands with Mix It Up

By using the "Button Commands" feature you can hook any Mix It Up command (even multiple commands) to a MixGuess spark button.

## Walkthrough
In this example, we'll set up a button to award channel currency for every spark spent on a button.

The first step is creating the command in Mix It Up.

### Mix It Up Commands
If you already have a channel currency, you probably also already have an "add" command, such as "!addpoints" If not, you can quickly create a new currency and add command by following the steps below.

Open the Currency/Rank/Inventory menu and click on "Add Currency/Rank."

_Side Menu->Currency/Rank/Inventory->Add Currency/Rank_

Type the name for your currency in the upper left part of the UI labeled "Currency/Rank Name" and make any adjustments to the earn rates, bonuses, etc. The rest of this doc will assume the name of the currency is "Points." Replace it with the name of your currency in any examples.

Press the "Save" button.

Mix It Up will ask you if you would like to automatically generate some commands. Say Yes. (These commands will look like !points, !addpoints, !addallpoints, and !givepoints).

Now we need to make a few adjustments to the !addpoints command.

Open the Customize Command menu for your add command.

_Side Menu->Commands->Add Points ->Edit Command (pencil in bubble icon)_

Click the stopwatch icon (cooldown) under "Usage Requirements" on the screen that opens up and set the cooldown time to 0.

Close the Customize Command window.

Once we have a command set up, we need to make sure some other settings in Mix It Up are configured correctly.

If you are using the same account for the Mix It Up bot and the MixGuess bot, make sure Mix It Up can't be set to ignore commands from the bot account. 

Make sure this setting is off:

_Settings->Chat->Ignore your Bot account for command_

If you are going to whisper the command (which we recommend), Mix It Up will need to be told to allow whispered commands.

For whispered commands to work, this option needs to be set to on:

_Settings->Chat->Allow Commands to be whispered_

Finally, make sure the bot account you are using with MixGuess has the appropriate permissions to run the command in Mixer. By default, this means the bot account will need to have mod permissions or higher.

### MixGuess Settings

Make sure the Bot in MixGuess is enabled. Even if all other features of the Bot are disabled, the bot itself needs to be on for button command to work.

This should be set to on:

_Settings->Chat Bot Settings->Enable Bot_

### Setting up the Button Command

Now we're ready to set the command for the button.

Open the Customize Spark Buttons menu in MixGuess:

_Settings->Customize Spark Buttons_

Press the "edit" button for the button you'd like to customize.

Press the  "Button Commands" button on the Customize Button.

Enter the command "!addpoints [player] [sparks]" under where it says "Button Command String" and press enter (or close the menu).

Now when a player presses the button the Bot will send a chat command "!addpoints" followed by the name of the player and the number of sparks spent on the button.

Seeing the "!addpoints" command in chat every time a player presses a button can add a lot of clutter to chat though. Setting the bot to whisper the command fixes this.

### Whispering the Button Command
Open the Edit Button Command Menu and set "Whisper Button Command" to On.
_Settings->Customize Spark Buttons->Edit->Button Commands_

This will tell the bot to whisper the command, but it needs to know who to whisper the command to in order to work. Type the name of the bot you are using with Mix It Up in space under "Target Chat Bot Name" and then hit enter or close the menu.

The button will now whisper the command each time the button is pressed!

## Advanced Tips and Tricks

## Troubleshooting


