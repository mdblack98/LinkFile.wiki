# Welcome to the LinkFile wiki!
## Mike Black W9MDB
Here are my other projects -- https://github.com/mdblack98?tab=repositories

And my youtube channel https://www.youtube.com/channel/UCbyBIQr5e3pImv_NffG893Q

The LinkFile utility is targeted for WSJT-X users who want to share a log file between WSJT-X instances (it will remove headers from File#2 to make the merge work correctly).  It can also be used on any other text files to combine them as-is (i.e. no changes).

Here's how to use it.

Let's assume you have two rig setups using -r Rig1 and -r Rig2 
So you will have two directories in Windows with separate log files
C:\Users\[username]\AppData\Local\WSJTX - Rig1\wsjtx_log.adi
C:\Users\[username]\AppData\Local\WSJTX - Rig2\wsjtx_log.adi

In Linkfile set File#1 to Rig1\wsjtx_log.adi and File#2 to Rig2\wsjtx_log.adi
Then CTRL-CLICK on file#2 -- it will merge Rig2\wsjtx_log.adi to Rig1\wsjtx_log.adi and format it correctly.
Then SHIFT_CLICK on file#2 -- it will create a hard link to Rig1\wsjtx_log.adi

Now the wsjtx_log.adi is the same file on both instances.


 
