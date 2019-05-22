**Create your customized spark buttons in MixGuess.**

### **Benefits of MixGuess spark buttons:**
* The **screen size** of your stream is not shrunk by a spark board when the buttons are not below the stream.
* **Mobile** and **console** versions are **automatically** generated without any extra effort
* Spark buttons can **affect and improve the MixGuess game**

## **Settings Location** <br>
<img src="https://i.imgur.com/n3ySbZx.png" width="28" height="28"> <img src="https://i.imgur.com/Icrn6ST.jpg" width="28" height="28"> <img src="https://i.imgur.com/wveDqqJ.png" width="" height="28"> 
<br>
<br>
Note: The Edit Spark Buttons settings can only be accessed by a player with "Edit Settings" permissions. Learn more about permissions [here](https://github.com/wahoo-studios/mixguess/wiki/Setting-Permissions).

## Spark Button Location (Feature Coming Soon!)<br>
You can choose to have the spark buttons appear in one of two locations. They can appear below the stream or appear in a modal dialog box that is accessed by clicking on the user icon in the top left. <br>

<img src="https://i.imgur.com/mcSdjuV.jpg" width="625" height=" "> <br>

When the spark buttons are below the stream, **three buttons** will appear to the left of the spark buttons for **hosts and moderators** with the correct permissions. Stream viewers (without permissions) will see a "show" button that will allow them to turn off the spark button visibility for themselves. This option allows stream viewers to see a larger stream while still engaging with MixGuess.

* Show - toggles the spark button's visibility on and off for yourself 
* Enable - toggles the spark buttons on and off for everyone
* Below - toggles the spark button's location below the stream

When the spark buttons are NOT below the stream, only two buttons appear:

![](https://i.imgur.com/7YsOiyF.jpg)


## **Customize Spark Buttons**
This menu allows you to customize and test the 15 buttons appearing in the Spark Actions menu.

![](https://i.imgur.com/DEgoboX.png) <br>
Press the **"edit"** button to make changes to a button. 

Press the test button below to the edit button to test any changes. Testing the button will let you see what it does without spending any sparks.

## **Show In UI**
![](https://i.imgur.com/WrzJJ39.png) <br>
This toggle determines if the button should appear in the Spark Action Menu. If Show In UI is set to "Off" the button will not be created.

If you would like to have a blank space in place of the button you can do so by selecting "Space" from the dropdown in the upper right of the "Customize Button" menu. 

## **Select Button Type**
![](https://i.imgur.com/9suocVM.png)<br>
This dropdown will allow you to select a "type" of button to appear in the space when it is shown. As mentioned above, one option is "Space" which will allow you to create a blank space in the menu.

## **Spark Spend Effect**
![](https://i.imgur.com/XO9SX5N.png) <br>
This toggle controls whether or not the button will play a spark spend effect when pressed. The size and length of the spark spend effect is determined by the spark cost of the button.

The effect that will be turned on or off:

![](https://i.imgur.com/BiTz7YG.png) <br>

## **Button Icon**
![](https://i.imgur.com/fuQRDWD.png) <br>
You can pick an icon that will appear next to a user's name in the leaderboard when they press the button. If the player wins the current round with an icon next to their name, the icon will be carried over with their name to the long-term leaderboard.

The icons give users a way to show off their support for the channel in MixGuess.

You can use **any unicode character** in the text box, including emoji. You can find some fun ones to copy and paste at [emojipedia](https://emojipedia.org/)

Learn more about Unicode characters at this [link](https://en.wikipedia.org/wiki/List_of_Unicode_characters).

## **Spark Cost** 
![](https://i.imgur.com/4ha0rvO.png)<br>
This entry allows you to define how many sparks the player needs to spend to use the button.

## **Button Label**
![](https://i.imgur.com/KHCY8S6.png) <br>
This is where you set the text appearing on the button.

## **Button Tooltip**
![](https://i.imgur.com/LisHyE7.png) <br>
This entry allows you to set the text the viewer will see when they hover over the button with the mouse cursor. You can use this to give the player more info about what the button does.

## **Chat Message**
![](https://i.imgur.com/7i9DjPa.png) <br>
This entry lets you specify a message to show in the chat every time a player presses the button.

### **Using Keywords**
Keywords can be used to fill in specific information automatically. Keywords represent variable information such as the name of the player that pressed the button.

**Keywords**
- [icon] the button icon
- [player] the viewer who pressed the button
- [sparks] the spark cost of the button
- [presscount] the number of times the button has been pressed before reaching the required press count
- [needcount] the number of presses needed before running the button command string (required press count)

**Examples:**

[icon] [player] just proved they are fantastic by spending [sparks] sparks!

[player] just pressed the dance party button. That's [presscount] of the [needcount] presses we need before this place gets lit!

#### Alternate Keyword Identifier
When using a keyword in a chat message you can use $ before the keyword instead of surrounding it with [].

Example:

$player spent $sparks sparks!

### **Sending Multiple Chat Commands**
It is possible to enter multiple chat commands by separating them with semicolons.

Example:

[player] just spent [sparks] sparks on a shiny new button;/whisper [player] Thanks for all the sparks!

## **Button Cooldown Settings**
![](https://i.imgur.com/qssYgQq.png)<br>
A cooldown specifies how often a button can be triggered.  All cooldown durations are listed as the number of seconds from when the button is pressed to when it can be pressed again.

**Which Cooldown is Used?**
As you will see, each button can have multiple cooldown values. If there is any question about how long a button will be in cooldown remember that the longest living cooldown always takes priority.

### **Button Cooldown Value**
![](https://i.imgur.com/GTKfDVE.png)<br>
This is how long the button will be on cooldown for *everyone* after anyone presses it.

### **Individual User Cooldown Value**
![](https://i.imgur.com/CibWzW3.png)<br>
This is how long the button will be on cooldown *only* for the user that pressed the button. Individual cooldown won't do anything unless it is longer than any other cooldown values on the button.

### **Cooldown with Group**
![](https://i.imgur.com/qssYgQq.png)<br>
All buttons with "Cooldown With Group" set to "On" will begin to cooldown for _everyone_  when anyone presses any of the buttons opting into the group.

#### **Cooldown Group Value**
This is how long all buttons using the group cooldown will be on cooldown after someone pressed one of them. The entry only appears in the Edit Button Cooldown menu when "Cooldown With Group" is set to "On."

## **Button Commands**
![](https://i.imgur.com/ncfXXhL.png)<br>
Button commands can be used to trigger events through your existing bot, such as Mix It Up.

### **Whisper Command**
![](https://i.imgur.com/De5glx2.png)<br>

Switch this on if you want the command to be whispered instead of showing up in chat. You will need to have a whisper target (see the next section) for this to work.

NOTE: Mix It Up won't listen to whispered commands by default - you have to turn this on in Mix It Up settings.  See [this page](https://github.com/wahoo-studios/mixguess/wiki/Mix-It-Up-with-MixGuess) for more info about using MixGuess with Mix It Up.

### **Target Chat Bot**
![](https://i.imgur.com/r0PMlSN.png) <br>
If you have set Whisper Command to "On" you will need to have the name of the chatbot to whisper the command to here. MixGuess will make its best attempt to pick the correct target automatically, but you can type in a different name if needed.

### **Press Count**
![](https://i.imgur.com/CAWlr9r.png)<br>
This entry lets you specify how many times players need to press the button before the button is activated and the button command string (explained below) will be sent. The button chat message and effects will still happen on each button press.

NOTE:  It's a good idea to include the keywords [presscount] and [needcount] in your button's chat message output so users know what's going on.  For instance:  "[presscount] out of [needcount] button presses needed to ROCK!".  You may also want to tell them in the tooltip or button label that this is a button that requires multiple presses to take full effect. 

### **Button Command Delay**
![](https://i.imgur.com/oEoLfUV.png) <br>
An optional delay, in seconds, can be added from the time that the button is activated to when the button command string is sent.

### **Button Command String**
![](https://i.imgur.com/c6DUAJ5.png) <br>
This is the command sent when the button is activated.

Note: The MixGuess chatbot must be enabled for the command to be sent. The text above this field displays the current chatbot state.
