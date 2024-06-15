# About

A simple WAD editor like Wally. Supports create new WAD and edit existing WAD.

# Usage

![waddy](https://github.com/khanghugo/gchimp/blob/master/docs/screenshot_waddy_populated.png)

Drag and drop a WAD to open a WAD. Or go to Menu > Open.

To import textures, drag and drop texture files into an opened WAD. Supported formats are png, jpeg, jpg, and bmp.

To save a WAD, go to Menu > Save.

To delete or export a texture, right click the texture.

# Need-to-know(s)

I don't know how to use the egui framework so the RAM usage is at least 4x the WAD file. So a 200MB WAD file would have gchimp use 1GB of RAM.