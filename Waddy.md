# About

A simple WAD editor like Wally. Supports create new WAD and edit existing WAD.

# Usage

![waddy](https://github.com/khanghugo/gchimp/blob/master/docs/screenshot_waddy_populated.png)

Drag and drop a WAD to open a WAD. Or go to Menu > Open.

To import textures, drag and drop texture files into an opened WAD. Supported formats are png, jpeg, jpg, and bmp.

To save a WAD, go to Menu > Save.

To delete or export a texture, right click the texture.

## Tricks
* You can find texture with CTRL+F
* You can select multiple textures to export or delete.
* You can open multiple windows of Waddy by simply dropping another WAD file (and close it if it feels too cluttered).
* Middle click a texture to open it in another viewport.
* "Clipboard" option will copy the texture into clipboard then you can paste it inside your photo editor of choice.
* Conversely, you can paste into Waddy with Ctrl V from a selection of an image inside your photo editor of choice (works best on Linux, Windows is questionable but I did test that it works).
* You can press ESC and DEL. You know what they do.

# Need-to-know(s)

I don't know how to use the egui framework so the RAM usage is at least 4x the WAD file. So a 200MB WAD file would have gchimp use 1GB of RAM.