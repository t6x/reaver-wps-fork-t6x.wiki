# Say "Howdy Ho!" to the "new wash" 
![](https://media.giphy.com/media/CCJkN7801DndC/giphy.gif)  
# with more accuracy and flexibility
  It is with **reaver 1.3** that was introduced for the first time in the "*wps-reaver project*" a  wps scanner called (by the time) **walsh**. There were a lack of scanner dedicated to wps crack and a it got quickly popular among the community as it is simple and fast. After some improvements Craig Heffner changed the name for "**wash**" when he published the first revision of reaver 1.4. With wash 1.6.x we kept the focus on simplicity and introduced some new features that we will present here:
## Compatibility with all supported WiFi chip 
There were a known bug in **wash** with some very common wifi chips such as the well known **RT3070**(and basically with all Ralink USB chip). Or for example with the internal chips made by atheros that use the ath9k driver (and that a bunch of them!).  
**Wash** was unable to display the correct RSSI value. Thanks to the work of [Notaz](https://github.com/t6x/reaver-wps-fork-t6x/commits?author=notaz), **wash** now displays the correct signal level with all the (supported) WiFi chips.  
## -a option
While we do a WiFi scanning focused on WPS it might be convenient to see the AP without WPS enabled too. If you use the `-a, --all` option, all the Acess Point (with or without WPS) that are detected will show up in the shell.  
![](http://pix.toile-libre.org/upload/original/1506441008.png)  
If there is not any value in the columns "WPS" and "lck" it means that the WPS in not enabled on the router. 
## -j option
The probe answer is a key element to analyze a target as it may contains crucial information such as the exact model, the serial number, the wifi chip model...
You can see here a sample with the kind of datas that can be found in the extended WPS information from a probe answer:  
![](http://pix.toile-libre.org/upload/original/1506441950.png)  
With the -j tag this information will be displayed in jsson format (one equally formed line for every router) in order to simplify the automatic parsing and scripting with wash. 
You can see in the next picture the -j option in action:  
![](http://pix.toile-libre.org/upload/original/1506442563.png)  
Notice that **wash** is logically a bit slower when you use the -j option as a probe response from the Access Point is needed. 
## Power to the user with the pipe compatibility
You can now modify "on the fly" the stdout from wash with the pipe compatibility. Let's take an example: Some users asked to introduce an eSSID filter and other asked to introduce a bSSID filter. It is now possible to do both things with a basic grep command.  
![](http://pix.toile-libre.org/upload/original/1506445383.png)  
And so much more... You could for example filter by model using the extended information from the new -j option or use a custom script to generate a default PIN with some algorithm and (why not?) colorize the stdout.  
Just close your eyes and let your imagination fly... The power is in your hands!  
As a conclusion. a special "Hoody Ho!" to r0flor who coded this news features.  

 
