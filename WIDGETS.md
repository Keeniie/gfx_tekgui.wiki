## WIDGETS: WHAT ARE THEY?

There are several widgets which can be used in this library.

They are divided in "Types" which share common properties (like size, position, etc ...).    
But each type also has its own specifications.    
>Be careful and do **not** forget one of those properties (common and types-related) or it will **not** work. You also have to respect uppercase and lowercase.

#### TYPES

There are four types: Window, Button, Checkbox and Textbox.

#### COMMON PROPERTIES

| Property | Description |
| -------- | ----------- |
| Type | do **not** forget it. It can be Window, Button, Checkbox, Textbox. |
| Size | it takes width and height. Exemple: if you want a 160*50-button, size will be `Size=160*50` . |
| Position | it takes x and y of the top left corner. Same format as the size. |
| Content | it's the text you want to display. (Note that Checkbox and Textbox have their own content field - see below for details). |
| BG_type | it can be either "Color" or "Image". |
| BG_image | if you have picked "Image": it's the address of the image you want to load (cannot be an URL). |
| BG_color | if you have picked "Color": it's the color in hexadecimal-format without the _#_. (exemple: white is FFFFFF). |
| Note | Even if you have picked Color-type or Image-type, you can define both BG_image and BG_color, but the displayed one will be according to the type. |
| Color | it's the color (in hexadecimal-format) of the content. |

>Be careful: Colors must be written in uppercase. You can use [this](http://www.yellowpipe.com/yis/tools/hex-to-rgb/color-converter.php) to find the hexadecimal-format of the color you want.

#### WINDOW PROPERTIES

| Property | Description |
| -------- | ----------- |
| Desc | The window is the principal widget. You don't have to create one but it's better if you do. You can close the window (which will also close the program) by clicking on the red cross in the top right corner. |
| Child_nb | it's the number of children the window contains. |
| Child_name | it's their name. |

#### BUTTON PROPERTIES

| Property | Description |
| -------- | ----------- |
| Desc | Buttons are here to allow you to interact with your program. They are assigned to an action which is executed when you click on the button. |
| Action | it's the name of the action you want to execute if the button is pressed. The action must exist in the library, or it will result in an error and the loading of the gui won't be completed. |
| List of actions | Here's the list of available actions : "action_exit" (exit the program - it has the same effect of the red cross of the window), "action_stay" (well ... it does nothing) , "action_play_music" (it plays - and stops - the music you may have loaded). |

#### CHECKBOX PROPERTIES

| Property | Description |
| -------- | ----------- |
| Label | it's the text you want to display next to the checkbox. |
| Frame_color | it's the color (in hexadecimal-format) of the frame. |
| Cross_color | it's the color (in hexadecimal-format) of the cross when you check the box. |
| Action | there's two actions for the checkbox: "let_it_go" (which makes snow appear on the entire window) and "action_reverse_bg". The last one allows you to switch the background of every widget existing on the screen, i.e. switching between color-type background and image-type background (you **must** have declared both colors and image background if you want it to work). You can also use both actions with buttons. |

#### TEXTBOX PROPERTIES

| Property | Description |
| -------- | ----------- |
| Desc | If you click on the textbox and type something on the keyboard, it will automatically be added to that. You can write every characters existing in the ASCII table (including backspace and carriage return). If you reach the end of the textbox, you won't be able to type anymore.|
| Text | it's the text you want to display at first.  |
| Focus_color | it's the color of the frame when the textbox is focused. It allows you to see in which textbox you're writing (if you have several textboxes). |