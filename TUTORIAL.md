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

[scope1]    
field1=data1,data2,data3    
field2=data1    

[scope2]    
field1=data1,data2    
field2=data1,data2,data3

You can obviously give the name you want to each scope and field, as long as you respect the syntax.    
Scopes are written between '[ ]' and fields are written before a '='.

Create the file with the command: `touch gui.ini`    
Then, edit it.

#### THIRD STEP: CONFIGURE YOUR GUI

The first thing to add, at the top of the file, is the relative path to the image you will use to display text.    
With the library comes a 'font.png' (you can find it in the 'Code' part of this github). You can use it freely.    
`font=path`

Here's some examples:    
* If your image is in the same directory as your programm: `font=font.png`
* If you have a tree like that:    
./ressources/font.png    
./tekgui    
./gui.ini    
Write `font=../ressources/font.png`

>If you haven't done it yet, please, refer to the "WIDGETS" page. It explains everything you have to know about the widgets you can create.

You can define as many widgets as you want in this file. Just be careful: they are displayed in the reversed ASCII order so, depending on their names (the scope name), some widgets can be displayed before some others, causing them to be invisible.    
For exemple, if you create 'Window' and 'Button', 'Button' will be displayed **above** 'Window'. But if you create 'Window' and 'button', 'button' will be displayed **below** 'Window'.

###### Create a widget

Here's a basic example for a button:    
>[BoutonExit]    
Type=Button    
Size=150,75    
Position=425,350    
Content=Exit    
BG_type=Color    
BG_color=444444    
Color=00FFFF    
Action="action_exit" 

#### FOURTH STEP: CREATE YOUR PROGRAMM

###### Main

You will need a 'main' to do so.    
Here's an exemple:

    int		main(int ac, char **av)
    {
      t_data	my_data;
    
      if (ac == 2)
        {
          if (create_environnment(&my_data, av[1]))
        	return (0);
          bunny_set_key_response(&key_listener);
          bunny_set_click_response(&click_listener);
          bunny_set_loop_main_function(&main_loop);
          bunny_loop(my_data.win, 60, &my_data);
          free_environnment(&my_data);
        }
      else
        my_putstr("Usage: ./tekgui <file.ini>\n");
      return (0);
    }

###### Makefile

If you don't want to bother, just take the Makefile existing on this github.    
It works.    
This github also contains the headers you will need in the directory named 'include'.    

#### FIFTH STEP: LAUNCH YOUR PROGRAM

`./tekgui gui.ini`