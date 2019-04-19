## **Channel Currency**
**If you use a channel currency**, you have the option of awarding it to the winners of each MixGuess round. This works by having the MixGuess chatbot pass a chat command to your existing chatbot to award the currency.

For this feature to work your existing chatbot must support a command to award currency, such as "!add playerName 100"

The following controls will allow you to customize the award.

## **Settings Location**
<img src="https://i.imgur.com/n3ySbZx.png" width="28" height="28"> <img src="https://i.imgur.com/Icrn6ST.jpg" width="28" height="28"> <img src="https://i.imgur.com/N7Nx8KX.png" width="" height="28"> <img src="https://i.imgur.com/Icrn6ST.jpg" width="28" height="28"> <img src="https://i.imgur.com/eVjGsFA.png" width="" height="28"><br>

Note: The Channel Currency settings can only be accessed by a player with "Edit Settings" permissions.

## **Award Channel Currency** <br>
![](https://i.imgur.com/wt0ZXLK.png)

Set Award Channel Currency to "On" if you would like to award the winners of each round with a set amount of channel currency. If multiple winners tie for first place each winner will be awarded the full amount.

The amount of currency you wish to give each winner is set in the "Give Currency Amount" value mentioned below.

## **Give Currency Command** <br>
![](https://i.imgur.com/cuirsfH.png)

This is where you tell the MixGuess chatbot what your chat command for giving channel currency is. It is the command word you would type into chat to give someone your channel currency, "!addpoints" for example.

The message will be sent once for every winner in a round.

The command likely requires specific permissions (such as 'mod') to run. Make sure the account you've linked to the MixGuess chatbot has the appropriate permissions.

## **Give Winner Amount** <br>
![](https://i.imgur.com/Euij2YE.png)

Simply set the amount of channel currency awarded for each round winner here.

## **Whisper Award Command** <br>
![](https://i.imgur.com/fPghCC1.png)

Set Whisper Award Command to "On" if you wish to have MixGuess whisper the chat command to your bot rather than placing it in the general chat for all users to see. A whisper target will need to be specified for this feature to work. See "Currency Chatbot Name" for how to specify the chat target.

## **Currency Chatbot Name** <br>
![](https://i.imgur.com/OdxiiEZ.png)

If you have set Whisper Award Command to "On" you will need to have the name of the chatbot responsible for awarding channel currency here. MixGuess will make its best attempt to automatically pick the correct target, but you can type in a different name if needed.

## **Chat Message Preview** <br>
![](https://i.imgur.com/IVnGvmu.png)

The chat message preview allows you to see exactly what MixGuess will be sending in chat. "[winnername]" is replaced with a reference to the actual winner at the time the message is sent.

## **Troubleshooting** <br>

### Winners aren't getting currency when Whisper Award Command is on
Check to make sure the chatbot you are messaging allows commands to be whispered.

**Mix It Up**<br>
*Settings->Chat->Allow* commands to be whispered should be set to on

### Multiple winners tied for first place, but only one of them got the channel currency reward
Make sure the chat command isn't limited by a cooldown.

**Mix It Up**<br>
*Commands->Edit Command->Usage Requirements->Cooldown->Cooldown (seconds)* should be set to 0

### The add currency command works when I try it but not when MixGuess uses it

Is the chatbot enabled? Make sure "Enable Bot" is set to "On" in MixGuess: *Settings->Chat Bot Settings*

Does the command require user permissions the MixGuess chat bot account doesn't have?

**Mix It Up**<br>
*Commands->Edit Command->Usage Requirements->User Role->Permission*s (change either the command permissions or the bot account's user role on Mixer)

Are you sending messages from an account the bot is set to ignore?
This may happen if you are using the same account for MixGuess and the channel currency bot. Ensure that your bot is able to receive commands from itself.

**Mix It Up**<br>
*Settings->Chat->Ignore your bot account for commands* should be set to off if you are using the same account.