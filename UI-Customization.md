<div align="center">

# UI Customization
</div>


MixGuess offers a customizable experience using a **configuration file**. To enable custom ui, **edit the file named “themes.json” in the “custom” folder**. 

## **Correct Formatting** <br>
This file must be valid JSON, which has very strict rules for structure and formatting. Extra or missing commas as well as missing quotation marks will cause this to fail. There are many **online JSON validators** that can be used for free to check your file and some will show you where possible errors may lie. This will not change the green color found on mod and owner-only options and menus.

## **How to Use**

The “themes.json” file contains a list of customizable options that can be used to personalize the user experience. Any changes to this file must be made **before launching the game client.**

Each customization attribute is optional. In the case that they are missing from the file or blank (e.g. “”) the app default will be used. See a list of examples that can be copied and pasted in the “Examples” section below.

![](https://i.imgur.com/kJ9Iyyb.png)

**“default”** is required to be the top element of the file.

**“credits”** defines how the game’s currency will be displayed.
<br>
<br>

## **Change Stars Image** <br>
* **“Image”** is the filename of the image to be used in place of the default stars icon.

  * Try to keep this file small to conserve storage space and bandwidth.``
  * The target size is 40x40.``
  * This file must be located in the “custom” folder (the same as the themes file).``

![](https://i.imgur.com/G5l7ptk.png) ![](https://i.imgur.com/eW7uvFO.png) ![](https://i.imgur.com/QkjqQij.png)
<br>
<br>

  ## **Change Stars Name** <br>                     
* **“text”** is the name that will appear to the players in place of “Stars” when displayed in text form. This should be plural for consistency.

![](https://i.imgur.com/KGnajeK.png)
![](https://i.imgur.com/pLMnMqr.png)
![](https://i.imgur.com/fAvfZT0.png)
<br>
<br>

## **Change Stars Sound** <br>
* **“sound”** is the sound that will play when currency is given to the player as well as when the player places a guess.`
  * Try to keep this file small to conserve storage space and bandwidth.`
  * This sound should be short (less than half a second) and should sound decent when layered over itself multiple times.`
  * This file must be located in the “custom” folder (the same as the themes file).`
  * **“colors”** contains a list of colors to be used in place of the default purple scheme. Colors are written as a full html color code (i.e. #ff12ab).`
<br>
<br>

## **Change Button Colors** <br>
* **“buttonGradient1”** and **“buttonGradient2”** are used to change the colors of the buttons and interactable elements of the experience.
  * It is recommended to keep these a darker color to contrast against the light icons on the top-left buttons.`
  * **“buttonGradient2”** is usually slightly lighter than **“buttonGradient1”**`
  * **“buttonGradient1”** is on the left side and **“buttonGradient2”** is on the right side of the button.`

![](https://i.imgur.com/em6gOV3.png) ![](https://i.imgur.com/v8qIuha.png) ![](https://i.imgur.com/TjaTsLd.png)
<br>
<br>

## **Change Menu Outline Color** <br>                
* **“menuOutline”** is the color that appears around menus and some menu items.
 * It is recommended to keep this a lighter color than the **“menuBackground”**.`
   
![](https://i.imgur.com/wNUSdWq.png) ![](https://i.imgur.com/gjy7DpF.png) ![](https://i.imgur.com/5sLYhlP.png)
 <br>
<br>

## **Change Menu Background Color** <br>                   
* **“menuBackground”** is the color that appears behind menus and some menu items.
  * It is recommended to keep this a darker color than most all other elements.`

![](https://i.imgur.com/iJ5KEQr.png) ![]([https://i.imgur.com/CCMFZ83.png) ![](https://i.imgur.com/jGlkRiB.png)
<br>
<br>

## **Change text Color** <br>                     
* **“text”** is the standard color for text in this game.
  * It is recommended to keep this a light color.`
  * This will not affect color formatted text (using ^|τ etc.).`

![](https://i.imgur.com/qMJUNsp.png) ![](https://i.imgur.com/gvWM1BB.png) ![](https://i.imgur.com/aQUmyqf.png)
<br>
<br>

## **Change Stars Text Color** <br>
* **“currency”** is the color that will be used for all text when referring to the currency as well as the player’s currency count.
  * It is recommended to keep this a bright, saturated color.`

![](https://i.imgur.com/ln2YrPS.png) ![](https://i.imgur.com/rBUYnFx.png) ![](https://i.imgur.com/99kmmc2.png)
<br>
<br>                           

## **Examples**

**A theme with some blank options:**
```Javascript
{
	"default": {
		"credits": {
			"image": "",
			"text": "",
			"sound": ""
		},
		"colors": {
			"buttonGradient1": "#aacbff",
			"buttonGradient2": "#c4fff4",
			"menuOutline": "",
			"menuBackground": "",
			"text": "#00703d",
			"currency": "#003670"
		}
	}
}
```

**A theme with some missing options:**
```Javascript
{
	"default": {
		"credits": {
			"text": "Twinkle Twinkles",
		},
		"colors": {
			"currency": "#ffffff"
		}
	}
}
```

**A theme using all customization options:**
```Javascript
{
	"default": {
		"credits": {
			"image": "lava.png",
			"text": "Lava Drops",
			"sound": "sizzle.mp3"
		},
		"colors": {
			"buttonGradient1": "#c30405",
			"buttonGradient2": "#dc6465",
			"menuOutline": "#c30405",
			"menuBackground": "#1e2837",
			"text": "#ffffff",
			"currency": "#c30405"
		}
	}
}
```

## **Troubleshooting UI Customization**

**File Error**

If the app cannot open or read the file due to corruption or lack of access, you will see a message on the screen and the following message in the debug console of the game client:

  |    Could not apply a custom theme._       |
  | :------------- |

  |    There was an error opening the file: C:...custom/themes.json._       |
  | :------------- |

## **JSON Error**

This file must be a properly formatted JSON file in order to work. If there is an error in the file, a similar message to the following will appear on the screen:

![](https://i.imgur.com/4dOTE10.png)

**There will also be a message in the debug console of the game client:**


  |   Could not apply a custom theme._      |
  | :------------- |

  |   There was an error importing the file: C:...custom/themes.json._      |
  | :------------- |

  |   Please ensure that the file is valid JSON._      |
  | :------------- |