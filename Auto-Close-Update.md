This update uses the bat file to close WeMod when the game closes.  
It's almost completely automatic,  
all you might need to do, is press a key on the bat window.  
to close WeMod if the game won't get detected.

I the version 1.445 and above this was changed a bit.  
The bat will now save a file and wait for this file to be deleted,  
instead of asking the user to press any key.  
This file is being scanned for in the main wemod_laucher script.  
The script will then display a message box that the game closed to fast  
and will timeout after a few seconds  
or the user can close wemod directly or keep wemod open.  