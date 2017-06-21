Welcome to the reaver-wps-fork-t6x 1.6b wiki!

![](http://pix.toile-libre.org/upload/original/1498011423.png)

**What to do if I cannot merge this repository when I do git pull?**  

 In case you get merge errors when doing git pull, try the following steps  
`git merge --abort`  
`git fetch off` (where off is the name of the upstream repo)  
`git branch -m master master-old_local` (rename your master branch to master-old_local)  
`git checkout off/master`  
`git checkout -b master`  
... and you have current master

**My USB with a Ralink WiFi Chip barely associate and I cannot send correctly a single PIN... Any solution?**  

There is a known issue with the devices that uses **rt2800usb** drivers (chips RT3070, RT3272, RT3570, RT3572 etc) . 
There is unfortunately right now no solution. You can try to use *bully*: it works a little better with this chipsets.

**What can i do when reaver is blocked with the message "*AP rate limitng*"?**

Wait until the the Acces Point stop blocking the WPS or reboot the Acess Point. No, reaver has no option to unblock routers. If you find a way to reboot remotely a router or to revert the WPS state remotely, open an issue to share your method and we will be very glad to introduce it in reaver.  