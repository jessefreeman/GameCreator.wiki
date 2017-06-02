# Rendering Fonts

Drawing fonts to the display works in a similaraly to sprites. In fact, fonts are simply sprites who’s character acsii values are mapped over to sprite IDs. When you call `DrawFont()` and pass in text, the Font Chip converts each character to a sprite ID and draws it to the display. You can refernce a font by its name, which is set during the font import step as a game loads up. Let’s look at a simple font draw call:

`apiBridge:DrawFont("Hello World", 0, 0, "large-font", 0)`

Here you can see the `DrawFont()` method accepts a the text to display, an x and y position as well as the font’s name and finally a color offset value. The following will display this:

![image alt text](images/RenderingFonts_image_0.png)

Since fonts are comprised of indevidual sprites, each character will count against the total number of sprites allowed on the screen at one time. Dynamic fonts are very exepensive because of this and should be used sparingly when possible. Ideally, fonts and text should be displayed in the tilemap whenever possible.

If your game is using the Screen Buffer Chip you can draw fonts directly into the buffer by taking advantage of the `apiBridge:DrawFontToBuffer()` method call. Here is an example of two different fonts displaying their full set of characters in the tilemap.

![image alt text](images/RenderingFonts_image_1.png)

