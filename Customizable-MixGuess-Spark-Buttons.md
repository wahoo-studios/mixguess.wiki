**Create your own customized spark buttons in MixGuess.**

## **Benefits of MixGuess spark buttons:**

* **Mobile** and **console** versions are **automatically** generated without any extra effort
* The **screen size** of your stream remains as **large** as possible.
* Spark buttons can **affect and improve the MixGuess game**

## **Editing Spark Buttons**

Start by pressing the settings button <br>
![](https://i.imgur.com/n3ySbZx.png)  

and then press the **"Customize Spark Buttons"** button. <br>
![](https://i.imgur.com/aFV9vn2.png)

Note: You can press and **test** each button. You can see the impact of the button (e.g. output in chat), but sparks are not actually donated.



## **Edit, Add, Delete, and Hide**

Press the **"edit"** button to make changes. <br>
![](https://i.imgur.com/DEgoboX.png)

## **Hide and Unhide**
You can toggle the button on and off <br>
![](https://i.imgur.com/WrzJJ39.png)

## **Button Press Effect**
You can turn on and off the spark effect that appears when the viewer presses the button<br>
![](https://i.imgur.com/XO9SX5N.png)

This is the effect that will be turned on and off<br>
![](https://i.imgur.com/BiTz7YG.png)

## **Button Icon**
This icon shows up in the MixGuess leaderboard when a viewer presses the button during a round.  If a viewer wins a round with one of these icons in the leaderboard, that icon is carried into the long-term daily wins leaderboard.

This is designed as a way to for users to show off in MixGuess leaderboards that they've donated sparks to the channel.

Paste any unicode character in the text box.
![](https://i.imgur.com/fuQRDWD.png)

## **Spark Cost**
Adjust the amount that is donated when a viewer presses the button.<br>
![](https://i.imgur.com/4ha0rvO.png)

## **Button Label**
You can adjust what is written on the button.<br>
![](https://i.imgur.com/KHCY8S6.png)

## **Button Tooltip**
This is the text the viewer will see when they hover over the button with the mouse cursor. This is your chance to give a little more explanation. <br>
![](https://i.imgur.com/LisHyE7.png)

## **Chat Message**
This is the message that will appear in chat when the user presses the donate button.<br>
![](https://i.imgur.com/7i9DjPa.png)

You can use Keywords in the message to do things like use the viewer's name. <br>
**Keywords**
- [icon] the button icon
- [player] the viewer who pressed the button
- [sparks] the spark cost of the button
- [presscount] the number of times the button has been pressed, out of the number needed
- [needcount] the number of presses needed to run the final chatbot command

**Example use of keywords:**
*[icon]* *[player]* spent *[sparks]* sparks to press the dance button for the *[presscount]*/*[needcount]* time.

## **Create a Blank Space**
If you change the button type from "standard" to "space", a blank space will appear in the spark button layout.<br>
![](https://i.imgur.com/9suocVM.png)

## **Button Cooldown**
A cooldown keeps the viewers from rapidly pressing the same button over and over. This is where you can adjust these settings. <br>
![](https://i.imgur.com/qssYgQq.png)

**Cooldown with Group**<br>
If this switch is on, the button cools down with a group of other buttons.  This cooldown period applies to all viewers. If one viewer presses the button, no one can press it again during the cooldown period.<br>
![](https://i.imgur.com/qssYgQq.png)

**Button Cooldown Value**<br>
This is a global cooldown for all users for this button.<br>
![](https://i.imgur.com/GTKfDVE.png)

**Individual User Cooldown Value**<br>
This cooldown only applies to individual users, i.e. to keep individual users from pressing the button too frequently. <br>
![](https://i.imgur.com/CibWzW3.png)

**Which Cooldown is Used?**<br>
These cooldown values can overlap, and if any is still active, the button is disabled.  For instance, if the global cooldown has ended, but an individual user's cooldown is still active, then that user will have to wait to use the button again.

## **Button Commands**<br>
Here you can edit details about sending a command to a bot (e.g. to Mix It Up)
![](https://i.imgur.com/ncfXXhL.png)

**Whisper Command** <br>
Switch this on if you want the command to be whispered.<br>
NOTE: Mix It Up won't listen to whispered commands by default - you have to turn this on in Mix It Up settings.
TODO: Add instructions here, or link to another page about how.
![](https://i.imgur.com/De5glx2.png)

**Target Chat Bot** <br>
The name of the chat bot that will be sent this command<br>
![](https://i.imgur.com/r0PMlSN.png)

**Press Count** <br>
You can require more than one button press before the command is sent.  Each time the button is pressed, the other messaging and effects for the button will still happen, but 'this' command will not be sent until the required count is reached.<br>
NOTE:  It's a good idea to include the keywords [presscount] and [needcount] in your button's chat message output so users know what's going on.  For instance:  "[player] pressed this for the [presscount]/[needcount] time".  You may also want to warn them in the tooltip or button label that this is a button that requires multiple presses to take full effect.
![](https://i.imgur.com/CAWlr9r.png)

**Button Command Delay** <br>
Description here. <br>
![](https://i.imgur.com/r0PMlSN.png)

**Button Command String** <br>
Description here. <br>
![](https://i.imgur.com/c6DUAJ5.png)



