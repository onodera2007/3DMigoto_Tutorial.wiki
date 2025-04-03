# What's needed!
[SRMI](https://github.com/SilentNightSound/SR-Model-Importer/releases)(Requires installation of 3dmigoto.SRMI.for.development.zip and blender_3dmigoto_srmi.py)  
[gui_collect](https://github.com/Petrascyll/gui_collect/releases)  
[blender](https://www.blender.org/download/)  
[python](https://www.python.org/)  
(If you don't have python installed you need to install this connection, the others are useless!)  
# Look for the parts you need!
First you need to open both 3DMigotoLoader.exe and StarRail.exe.Click ESC on your keyboard, then click in the order shown.  
![](https://github.com/onodera2007/3DMigoto_Tutorial/blob/main/picture/屏幕截图%202025-04-03%20203530.png?raw=true)  
![](https://raw.githubusercontent.com/onodera2007/3DMigoto_Tutorial/refs/heads/main/picture/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202025-04-03%20203716.png)
(This time it's about modifying the character so click on the character, if it's about modifying something other than the character it will be talked about later.)
Then move to the character you want to modify and hit F8 (or Fn+F8),If the screen stops for a moment and then comes back that means it worked! 
(By the way, some computers can't press F1-F12 directly, you need to press Fn again to do it! Later tutorials will omit this!)  
Then it will generate FrameAnalysis-YYYYY-MM-DD-HHMMSS folder near the mod folder, then open blender, click “File”, ‘Import’, “3DMigo” in order. 3DMigoto frame analysis dump(vb.txt + ib.txt)", then select the file with the name of vb or ib (Tip: Press shift and click the beginning and the end of the selection of all, don't ask me why I have to do, because this software does not allow) and then out of the model after the deletion of do not want to keep only the part of the character model!  
Then check the name of the model in the upper right corner for 000014-vb0=90844efd-vs=6a08dde00078d704-ps=5ba2f30bd4f95a1e.txt (which is an example) for the 90844efd part, make a note of it and then open collect.py and you will be presented with this interface  
![image](https://github.com/user-attachments/assets/7659956f-f221-4ed8-886d-32e6d264097f)
You can refer to the Dumping and Result section of https://leotorrez.github.io/modding/guides/hunting for more information on how to use this.
Then it will automatically open the folder, and then just follow the method of importing files if there is no problem basically finished!