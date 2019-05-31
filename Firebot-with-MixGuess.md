# Using Button Commands with Firebot

By using the "Button Commands" feature in MixGuess you can hook any Firebot command to a MixGuess spark button. <br>

_If needed, you can download Firebot_ [**here.**](https://crowbartools.com/tools/firebot/)
We assume you already know how to use Firebot.

## Walkthrough
In this example, we'll show you how to set up a button to **call a command when a user presses a MixGuess spark button**.

The first step is creating the command in Firebot.

### Create a Command in Firebot
Open the Edit command menu and add a new command:

_Commands -> New command_ <br>
![](https://i.imgur.com/ytrc50o.jpg) 

Type the chat command you would like to use for the new command in the box labeled "trigger."

For our example, we will be using the command "!50ksparks" <br>

![](https://i.imgur.com/T7MdnWR.jpg)

Next, we need to set **permissions** for the command by selecting one of the options under the "Permissions" heading. The account you are using for the MixGuess chatbot must have the proper permission for the command to run. You have the option of allowing all users of a specific group to run the command, or you can limit the command to just the MixGuess bot by selecting "Individual" and typing in the name of the bot you are using for MixGuess.

In our case, our bot is a channel moderator, and we want to be able to run the command from other mod accounts, so we select "Group" and check the "Moderators" box.

Once we have a command, we need to hook up an **effect**. For this example, we will be adding a sound. <br>

![](https://i.imgur.com/dhYvBm9.jpg)

Click on "New Effect" under the Effects header and then click on "Select or search for an effect..." on the window that opens up. You will see an extensive list of all the effects you can add to commands in Firebot. Scroll through this list until you find "Play Sound" and click on it

Pick a sound to play by clicking on "Choose File" in the menu that appears and browsing to a sound file on your computer selecting it, and clicking open.

Once you have picked the audio file, click on the "Save" button in the "Edit Effect" menu. 

Close the "Edit Command" menu by pressing "Save Changes" button.

You now have a command that will play a sound effect whenever a valid user types "!50ksparks" in chat.

### Assigning Existing Button Effects 
**_(Skip this section if you don't need to copy an effect from an existing Firebot button.)_**

You may **already have effects** you've set up on **existing MixPlay buttons**. If this is the case, you can create a command using the effects you've already configured.

Start by copying the effects from your existing button:

_Buttons -> "edit" in the upper right corner of the button with the effect you want to use - > Three verticle dots to the right of "Effects" ->  "Copy all effects"_ <br>
![](https://i.imgur.com/3JQYt6p.jpg)

Once you've copied the effects, close the edit button menu.

Now create your new command: <br>
![](https://i.imgur.com/bkvozkU.jpg)

_Commands -> New command -> type command in box labeled "trigger"_

Set the permissions for your new command as described in the section above.

Then assign the effects to the new command:

_Three verticle dots on right side of the "Effects" header -> Paste Effects_

Finally, save your new command by clicking the "Save Changes" button.

### MixGuess Settings
Make sure the Bot in MixGuess is enabled. Even if all other features of the bot are disabled, the bot itself needs to be on for button command to work.

This should be set to on:

_Settings->Chat Bot Settings->Enable Bot_ <br>
<img src="https://i.imgur.com/T9BGHWB.jpg" width="28" height="28"> <img src="https://i.imgur.com/Icrn6ST.jpg" width="28" height="28"> <img src="https://i.imgur.com/oelNEdI.jpg" width="" height="28"> <img src="https://i.imgur.com/Icrn6ST.jpg" width="28" height="28"> <img src="https://i.imgur.com/AKn1N1P.jpg" width="" height="34"> <br>

### Setting up the Button Command
Now we're ready to set the command for the button.

Open the Customize Spark Buttons menu in MixGuess:

_Settings->Customize Spark Buttons_<br>
<img src="https://i.imgur.com/T9BGHWB.jpg" width="28" height="28"> <img src="https://i.imgur.com/Icrn6ST.jpg" width="28" height="28"> <img src="https://i.imgur.com/nArqzGM.jpg" width="" height="28"> <br>

Press the "edit" button for the button you'd like to customize.

Press the  "Button Commands" button on the Customize Button.

Enter your command ("!50ksparks" in our example) under where it says "Button Command String" and press enter (or close the menu). <br>
<img src="https://i.imgur.com/wDRx3Bd.jpg" width="" height="220"> <br>

Now when a player presses the button the bot will send a chat command "!50ksparks" to chat, triggering the effect in Firebot.

Seeing the "!50ksparks" command in chat every time a player presses a button can add a lot of clutter to chat though. Setting the bot to whisper the command fixes this.

**IMPORTANT**

**YOU _MUST_ WHISPER THE COMMAND IF YOU ARE USING THE SAME ACCOUNT FOR THE MIXGUESS CHATBOT AND FIREBOT OTHERWISE FIREBOT WILL IGNORE THE COMMANDS.**

### Whispering the Button Command
Open the Edit Button Command Menu and set "Whisper Button Command" to On. <br>
<img src="https://i.imgur.com/G4EMaH2.jpg" width="" height="40"> <br>

_Settings->Customize Spark Buttons->Edit->Button Commands_ <br>
<img src="https://i.imgur.com/T9BGHWB.jpg" width="28" height="28"> <img src="https://i.imgur.com/Icrn6ST.jpg" width="28" height="28"> <img src="https://i.imgur.com/nArqzGM.jpg" width="" height="28"> <img src="https://i.imgur.com/Icrn6ST.jpg" width="28" height="28"> <img src="https://i.imgur.com/WjBd2yt.jpg" width="" height="28"> <img src="https://i.imgur.com/Icrn6ST.jpg" width="28" height="28"> <img src="https://i.imgur.com/aDSOvIC.jpg" width="" height="28"> <br>

This will tell the bot to whisper the command, but it needs to know who to whisper the command to in order to work. Type the name of the bot you are using with Firebot in space under "Target Chat Bot Name" and then hit enter or close the menu.

The button will now whisper the command each time the button is pressed!