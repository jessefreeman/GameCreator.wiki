# Rendering The Screen Buffer

The Screen Buffer Chip allows you to composite bitmap data at run-time and renders it to the display. It is similar to tilemap in that it allows you to create an area of pixel data larger than the current display’s resolution and sample only data you can see. This is done by modifying the scroll x and y position. When used in conjunction with a tilemap, you can create a large image in memory and modify it between frame renders.

You will need to make sure you’re game already supports the Screen Buffer Chip in its data.json by adding the following:

    "PixelVision8.Chips.ScreenBufferChip":
    {
        "backgroundColor":-1,
        "viewPortWidth":256,
        "viewPortHeight":240
    }

Once activated, you can copy over the tilemap to the screen buffer by calling `apiBridge:RebuildScreenBuffer()` in your game’s Init() method. Once the screen buffer is ready, you can copy it to the display by calling `apiBridge:CopyScreenBuffer()`. You can also use this API instead of calling the `Clear()` method since `CopyScreenBuffer()` completely replaces the display with the buffer’s pixel data. If there are transparent color references in the buffer, they are filled in with the background color. Here is an example of a tilemap being drawn to the display using the screen buffer.

![image alt text](images/RenderingScreenBuffer_image_0.png)
As you can see, the contents of the screen buffer are wrapping. If you sample a region that is larger than the buffer’s dimensions, it samples additional pixels to fill the viewport.

The screen buffer allows you to render an entire tilemap into memory and helps optimize rendering larger tilemaps. This is also useful for tilemaps where tiles do not need to change or need to be constantly updated. The advantage here is that only the data visible to the screen is copied over to the display when calling `CopyScreenBuffer()`. Here is an example of how this works.

![image alt text](images/RenderingScreenBuffer_image_1.png)


You can define the screen buffer’s `x`, `y`, `width`, and `height `values to control what pixel data the buffer samples and how it is displayed. Modifying the screen buffer's dimensions allow you to emulate older 8-bit system’s rendering tricks such as splitting the screen to render moving objects below a static navbar. You can also move the screen buffer’s scroll value via the dedicated `apiBridge:ScrollTo()` method which requires an `x` and `y` value. Changing the scroll value allows you to move the background which is a technique seen in side scrolling games.


![image alt text](images/RenderingScreenBuffer_image_2.png)

When rendering sprites to the display, by default, they appear above the screen buffer. By changing the sprite’s layer order, you can change this to render the sprite behind the screen buffer.
