## TEKGUI: HOW TO USE IT ?

The library loads a "gui" (which is the interface) and displays it.   
But it needs a ini-file in which is described the interface you want to create.
    
#### FIRST STEP: CONFIGURE THE MAXIMUM OF RAM

You have to define the maximum of RAM which can be used to load and use your gui.   
To do so, if it doesn't exist already, create a file 'configuration.ini' in the same directory of the executable you will launch later.    
Then, on the first line of this file, write: `max_ram=x`, x being the quantity in bytes you want to allow for your programm.    
For exemple, if you want to use 10Mo, just write `max_ram=10000`

#### SECOND STEP: CREATE YOUR .INI FILE

An .ini file is divided in scopes, which contain fields, which contain datas separated by ',' (comma).

Here's an exemple:    
[scope]    
field1=data1,data2,data3    
field2=data1    
field3=data1,data2    

You can obviously give the name you want to each scope and field, as long as you respect the syntax.    
Scopes are written between '[ ]' and fields are written before a '='.

Create the file with the command: `touch gui.ini`    
Then, edit it.

#### THIRD STEP: CONFIGURE YOUR GUI

>If you haven't done it yet, please, refer to the "WIDGETS" page. It explains everything you have to know about the widgets you can create.

You can define as many widgets as you want in this file. Just be careful: they are displayed in the reversed ASCII order so, depending on their names (the scope name), some widgets can be displayed before some others, causing them to be invisible.    
For exemple, if you create 'Window' and 'Button', 'Button' will be displayed **above** 'Window'. But if you create 'Window' and 'button', 'button' will be displayed **below** 'Window'.