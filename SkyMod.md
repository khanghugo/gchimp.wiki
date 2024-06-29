# About

This program will create skybox model out of given textures

# Usage

![screenshot](https://github.com/khanghugo/gchimp/blob/master/docs/screenshot_skymod_empty.png)

Each of the option has its own tooltip worth checking out if you are curious.

**You can drag and drop 6 textures onto the program and it will pick them up.**

Those textures just need to be named correctly (having suffix "bk", "dn", ...)

# Need-to-knows

Pretty much any image format is supported. Displaying the image is another thing. So, if you drag in some images and they don't display, just try converting and see if that works.

Due to my laziness, this part is not multithreaded for the GUI so pressing "Run" would hang the process. It still works. Just need to check the folder to see its working in process.

~~There is seam between textures. This is caused by texture filtering. So far I have only eliminated vertical seam. I have yet to know how to eliminate vertical seam so let's wait for that.~~ Should be working perfectly. The fix for the seam would be texture being scaled in a way such that each side loses 2 pixels of the original texture.