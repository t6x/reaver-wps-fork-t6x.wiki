![](http://pix.toile-libre.org/upload/original/1498586362.png)

 We are very happy to present you the new **option -p** that allows you to send an **arbitrary sting**. 
 
	`-p, --pin=<wps pin>             Use the specified pin (may be arbitrary string or 4/8 digit WPS pin)`   

It can be used against those Access Points that do not respect the WPS checksum rule on the last digit of the PIN.  
For example: D-Link used as a default PIN in some devices `22222222`. It is not a legitimate WPS PIN.  
 If you try to use **option -p** to send this PIN with a version prior to **1.6b**; **reaver** would automatically correct it and send the "legal" WPS PIN (`2222228` for instance).  
 Since **reaver 1.6b** the user can send the string that he wants, like a non legitimate PIN such as `22222222`. He can even send an "empty" PIN!  
 That sounds crazy?...  
... Have a look at this document!: [Obtaining the WiFi password in a few seconds using WPS](https://hg658c.wordpress.com/2015/06/20/obtaining-the-wifi-password-in-a-few-seconds-using-wps/)  
 The author shows how he manages to crack an Huawei router immune to _pixiewps_ and WPS brute force. He does so by sending a blank PIN.  
 And he also shows in the document the faulty configuration
```
BusyBox vv1.9.1 (2014-02-08 20:26:13 CST) built-in shell (ash)
Enter 'help' for a list of built-in commands.

# nvram show  | grep wps_device_pin  
size: 2659 bytes (30109 left)
wps_device_pin=
#
```
 As you can see the variable `wps_device_pin` is declared but is not defined."Logically" the PIN value is "NULL" (none, an "empty" PIN).  
 This is not an isolate case... In this video you will see how I manage to crack a ZTE router immune to known methods by sending a blank string with `-p ""`: [Cracking ZTE ZXHN H218N (jazztel) with new option "arbitrary strings" from Reaver 1.6b](https://www.youtube.com/watch?v=qaEcEX6pCnw)   

The screen shot just below shows that sending a PIN does not lead anywhere against this PA  

![](http://pix.toile-libre.org/upload/original/1498591013.png)  

But if I send a blank PIN **I crack the device in 2 seconds**  
   
![](http://pix.toile-libre.org/upload/original/1498591642.png)  

Thanks to **binarymaster** for proposing and coding - see [#133](https://github.com/t6x/reaver-wps-fork-t6x/pull/133)  - this exciting new feature! 