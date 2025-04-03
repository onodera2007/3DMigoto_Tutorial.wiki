First delete everything you don't need, then import the model into here!
# How to delete
Toggle edit mode, just click L on the model and then click Delete Vertices (if there are leftover vertices you need to click Mesh, Cleanup, Remove Loose Elements)
# How to connect vertex to vertex?
First switch to vertex mode, then select the vertex (it's best to click on it with shift pressed) and just press F. Then switch to UV edit to move the vertex to the same color as the adjacent part, the most important thing to remember is that the texture overflows if you export it directly, like this:
![](https://raw.githubusercontent.com/onodera2007/3DMigoto_Tutorial/refs/heads/main/picture/%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE%202025-04-01%20060413.png)  
So you need to switch the object mode and select the modified model, click “Modifier”, “Add Modifier”, “Edit”, “Data Transfer”, the mixing mode is Mixed, and then select the model that has not been modified, click “Surface Data”, ‘Color’, click “Apply” and then you can (if it still does not work, you need to change the mixing mode to Multiply). “Click ”Apply", then you can do it (if it still doesn't work, you need to change the mixing mode to Multiply).
# How to export?
Click on “File”, ‘Export’, “Exports Mod Folder” to find the folder that opens automatically in gui_collect, then select the game to export and you're good to go, just click F10 if you still have the game on!  