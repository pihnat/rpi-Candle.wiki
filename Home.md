Welcome to the Candle wiki!

This version of Candle runs very well on a Raspberry Pi 4. It can run on a raspi3 too but it's very sluggish - stick with a raspi4.

# **How to run Candle on a raspi:**
Run the raspi web browser & download the zip file from
https://github.com/pihnat/Candle
(for example the current version is  Candle_1.1.8_for_raspi4.zip)

Open File Manager and double click the **Downloads** folder. Double click the zip file you just downloaded.
Click the **Extract files** button.

![](https://github.com/pihnat/Candle/blob/master/wiki/images/Extract1.jpg)

I wasn't sure where to put the unzipped Candle folder but to be sure things would run with the right permissions I just selected the Home folder.
Now click the Extract button.

Just before you run Candle check if the "ask options on launch" popup box is disabled. In File Manager go to the Edit menu and select Preferences. Make sure the box "Don't ask options on launch executable file" is ticked.
 
To run Candle open the Candle folder in File Manager and double click Candle.

Desktop shortcut:
If you want a shortcut on the Desktop to run Candle firstly do a right click somewhere the desktop and select "Create a New Empty File". Name it Candle.
Right click the file and select Text Editor. Type the following into the file and save it (pay attention to upper and lower case characters):

[Desktop Entry]
Type=Application
Encoding=UTF-8
Name=Candle
Exec=/home/pi/Candle/Candle
Terminal=false

How to build Candle for the Raspberry Pi using qt5: