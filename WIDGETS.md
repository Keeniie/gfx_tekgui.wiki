## WIDGETS: WHAT ARE THEY?

There are several widgets which can be used in this library.

They are divided in "Types" which share common properties (like size, position, etc ...).

#### TYPES

There are three types: Window, Button and Checkbox.

#### COMMON PROPERTIES

| Property | Description |
| -------- | ----------- |
| Size | it takes width and height. |
| Position | it takes x and y of the top left corner. |
| Content | it's the text you want to display. |
| BG_type | it can be either "Color" or "Image". |
| BG_image | if you have picked "Image": it's the address of the image you want to load (cannot be an URL). |
| BG_color | if you have picked "Color": it's the color in hexadecimal-format. (exemple: white is FFFFFF). |
| Color | it's the color (in hexadecimal-format) of the text displayed. |

#### WINDOW PROPERTIES

| Property | Description |
| -------- | ----------- |
| Child_nb | it's the number of children the window contains. |
| Child_name | it's their name. |

#### BUTTON PROPERTIES

| Property | Description |
| -------- | ----------- |
| Action | it's the name of the action you want to execute if the button is pressed. The action must exist in the library, or it will result in an error and the loading of the gui won't be completed. |
| List of actions | Here's the list of available actions : "action_exit", "action_stay". |