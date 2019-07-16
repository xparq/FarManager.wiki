_(The original log/notes of finding issue #2 and #3, copied here so that I can delete my local copy...)_

Env.:
    Client: Windows7/64, FAR: 3.0.5419/32
    Server: Samba 2:4.5.12+dfsg-2/armhf, on Raspbian stretch (kernel: 4.14.50)

----------------------------------------------------------------------
I've seen soooo many problems with symlinks over Samba (in general, not related to FAR)!... :-/ 
The last one, which triggered adding an explicit warning to my SMB shares is symlinks being
silently replaced on write with a copy of the linked original file! :-/

(Tested with local and off-tree, relatieve and abs links, and also on NTFS and ext3 backend fs types.)

And I couldn't even google it, as if it only happened to me! :-o
Strange. Looks like it's really may not be Samba after all then...

---------------
BTW, for no apparent reason, Samba also started putting the f'cked `x`
bit back on updated files, again, after not having been done for sooo long! :-(

---------------
JESUS! OK, I found it out:

1. FAR Manager does all this, not Samba! :-o BUT ONLY SOMETIMES! :-o :-)
   I mean it seems to always break the links, but not always screwing the `x` bit.

   E.g. it did not for this file, when it was on a share! :-o  Wait, but now I can't even reproduce it at all! :-o

   OK... Because it also depends on the backend filesystem type! :DDD F'ck!
   FAR falters on ext3 shares, but seems to go OK on NTFS.

   On extfs, FAR seems to _create_ files OK, with `644`, though.

   It only adds the `x` bit on subsequent saves, setting the mode to `674` for some reason
   (unlike in NTFS dirs -- because it probably can't do so there, perhaps the ntfs-3g FUSE driver overrides the mode.)


2. E.g. Multi-Edit (ME) writes OK, also to extfs volumes.
   It keeps the x bit, if it was set, and doesn't add it, if it wasn't.

3. Even NOTEPAD preserves the file permissions properly! :-o

4. Others than FAR also seem to f'ck up the symlinks though, e.g. NOTEPAD is failing, too.
   But ME, again, does fine, when its "Attribute-safe network save" option is set (in the "Files" prefs.)!

   (But... but... Wait, now I can't reproduce the problem again with NOTEPAD either!
   I have the test dirs in my local setup.)