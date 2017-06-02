# Lua API

All Lua games have access to a set of APIs that communicate directly with the Pixel Vision 8 engine. These are exposed via the APIBridge. This bridge allows you to access the native properties and methods of the core framework. While the engine itself contains lots of separate system working together, only a small subset of these are exposed to the APIBridge. Additional APIs can be accessed through other bridges which are automatically loaded by each chip. 

## Game Lifecycle

The game has several built-in methods you can implement to hook into the engine as it runs. These are the main methods:

<table>
  <tr>
    <td>Name</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>Init()</td>
    <td>This is called when a game is initialized. It is only called once when the game is first loaded.</td>
  </tr>
  <tr>
    <td>Update()</td>
    <td>This is called when the game is updated before the draw call. Use this method for non-visual updates, such as calculations, input detection, etc.
</td>
  </tr>
  <tr>
    <td>Draw()</td>
    <td>This is used for render logic. Place draw calls in this method.</td>
  </tr>
  <tr>
    <td>Reset()
</td>
    <td>This is called when a game is reset.</td>
  </tr>
</table>


Be sure to check out the source code for each of the demo games to see how all of this works.

The APIBridge is automatically exposed to game scripts. 

## Properties

These properties are read only. You can call any of these properties from the APIBridge like so:

	local value = apiBridge:propertyName

Here is a full list of each of the properties available in the APIBridge:

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>displayHeight</td>
    <td>int</td>
    <td>The height of the screen in pixels.</td>
  </tr>
  <tr>
    <td>displayWidth</td>
    <td>int</td>
    <td>The width of the screen in pixels.</td>
  </tr>
  <tr>
    <td>displayWrap</td>
    <td>bool</td>
    <td>Sets the display to wrap sprite pixel data when outside of the screen’s boundaries</td>
  </tr>
  <tr>
    <td>inputString</td>
    <td>string</td>
    <td>Returns the keyboard input entered this frame.</td>
  </tr>
  <tr>
    <td>mousePosition</td>
    <td>Vector</td>
    <td>The current mouse position in pixel coordinates.</td>
  </tr>
  <tr>
    <td>mouseX</td>
    <td>int</td>
    <td>Current x position of the mouse on the screen.</td>
  </tr>
  <tr>
    <td>mouseY</td>
    <td>int</td>
    <td>Current y position of the mouse on the screen.</td>
  </tr>
  <tr>
    <td>paused</td>
    <td>bool</td>
    <td>A flag for whether the engine is paused or not.</td>
  </tr>
  <tr>
    <td>scrollX</td>
    <td>int</td>
    <td>The horizontal scroll position of the screen buffer. 0 is the left side of the screen.</td>
  </tr>
  <tr>
    <td>scrollY</td>
    <td>int</td>
    <td>The vertical scroll position of the screen buffer. 0 is the top side of the screen.</td>
  </tr>
  <tr>
    <td>spriteHeight</td>
    <td>int</td>
    <td>The height of the sprites in pixels.</td>
  </tr>
  <tr>
    <td>spriteWidth</td>
    <td>int</td>
    <td>The width of the sprites in pixels.</td>
  </tr>
  <tr>
    <td>timeDelta</td>
    <td>float</td>
    <td>The time difference between the last frame.</td>
  </tr>
</table>


## Methods

The following methods help expose different aspects of Pixel Vision 8’s chips. You can call any of these API methods like so:

	apiBridge:MethodName(arguments)

Here is a full list of each of the methods available in the APIBridge:

### ButtonDown ( int button, int player )

#### Summary

Determines if a is down on the current frame. Each has a unique ID.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>button</td>
    <td>int</td>
    <td>Button ID to test.</td>
  </tr>
  <tr>
    <td>player</td>
    <td>int</td>
    <td>Id for which player's controller to test. It's set to 0 by default for single player game.</td>
  </tr>
</table>


### ButtonReleased ( int button, int player )

#### Summary

Determines if a was just released on the previous frame. Each has a unique ID.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>button</td>
    <td>int</td>
    <td>Button ID to test.</td>
  </tr>
  <tr>
    <td>player</td>
    <td>int</td>
    <td>Id for which player's controller to test. It's set to 0 by default for single player game.</td>
  </tr>
</table>


### ChangeBackgroundColor ( int id )

#### Summary

Changes the background color.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>id</td>
    <td>int</td>
    <td>id to render text with. Uses color ids from the color chip.</td>
  </tr>
</table>


### Clear ( )

#### Summary

Clears the display with the current background color.

### DrawBufferData ( int[] pixelData, int x, int y, int width, int height )

#### Summary

This draws pixel data directly to the screen buffer. It's the raw drawing API that most buffer drawing methods use.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>pixelData</td>
    <td>int[]</td>
    <td>An int array of color data that will be converted into pixels.</td>
  </tr>
  <tr>
    <td>x</td>
    <td>int</td>
    <td>X position to place pixel data on the screen buffer. 0 is left side of screen.</td>
  </tr>
  <tr>
    <td>y</td>
    <td>int</td>
    <td>Y position to place pixel data on the screen buffer. 0 is the top of the screen.</td>
  </tr>
  <tr>
    <td>width</td>
    <td>int</td>
    <td>Width of the pixel data.</td>
  </tr>
  <tr>
    <td>height</td>
    <td>int</td>
    <td>Height of the pixel data.</td>
  </tr>
</table>


### DrawFont ( string text, int x, int y, string fontName, int letterSpacing )

#### Summary

Draws a font to the display as sprites. This is an expensive draw call since each character is an individual sprite. Use DrawFontToBuffer() for better performance.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>text</td>
    <td>string</td>
    <td>String that will be rendered to the display.</td>
  </tr>
  <tr>
    <td>x</td>
    <td>int</td>
    <td>X position where starts on the screen. 0 is left side of screen.</td>
  </tr>
  <tr>
    <td>y</td>
    <td>int</td>
    <td>Y position where starts on the screen. 0 is top side of screen.</td>
  </tr>
  <tr>
    <td>fontName</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>letterSpacing</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### DrawFontToBuffer ( string text, int column, int row, string fontName, int letterSpacing )

#### Summary

Draws a font to the screen buffer. This allows you to display more without adding extra draw calls. This may be slow to render a lot of at once so don't call during the draw method.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>text</td>
    <td>string</td>
    <td>String that will be renderer to the screen buffer.</td>
  </tr>
  <tr>
    <td>column</td>
    <td>int</td>
    <td>Column position to draw tile to the screen buffer. 0 is the left of the screen.</td>
  </tr>
  <tr>
    <td>row</td>
    <td>int</td>
    <td>Row position to draw tile to the screen buffer. 0 is the top of the screen.</td>
  </tr>
  <tr>
    <td>fontName</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>letterSpacing</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### DrawPixelData ( int[] pixelData, int x, int y, int width, int height, bool flipH, bool flipV, bool flipY, int layerOrder, bool masked )

#### Summary

This draws pixel data directly to the display. It's the raw drawing API that most display drawing methods use.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>pixelData</td>
    <td>int[]</td>
    <td>An int array of color data that will be converted into pixels.</td>
  </tr>
  <tr>
    <td>x</td>
    <td>int</td>
    <td>X position to place pixel data on the screen. 0 is left side of screen.</td>
  </tr>
  <tr>
    <td>y</td>
    <td>int</td>
    <td>Y position to place pixel data on the screen. 0 is the top of the screen.</td>
  </tr>
  <tr>
    <td>width</td>
    <td>int</td>
    <td>Width of the pixel data.</td>
  </tr>
  <tr>
    <td>height</td>
    <td>int</td>
    <td>Height of the pixel data.</td>
  </tr>
  <tr>
    <td>flipH</td>
    <td>bool</td>
    <td>This flips the pixel data horizontally.</td>
  </tr>
  <tr>
    <td>flipV</td>
    <td>bool</td>
    <td>This flips the pixel data vertically.</td>
  </tr>
  <tr>
    <td>flipY</td>
    <td>bool</td>
    <td>Flip the position. This corrects the issue that Y is at the bottom of the screen.</td>
  </tr>
  <tr>
    <td>layerOrder</td>
    <td>int</td>
    <td>Defines if the sprite is above or below the background layer. -1 is below and 0 is above. It's set to 0 by default.</td>
  </tr>
  <tr>
    <td>masked</td>
    <td>bool</td>
    <td>Defines whether the transparent data should be ignored or filled in with the background color.</td>
  </tr>
</table>


### DrawScreenBuffer ( )

#### Summary

Draws the screen buffer to the display. The buffer uses its own view port width and height as well as scroll x and y offsets to calculate what is rendered.

### DrawSprite ( int id, int x, int y, bool flipH, bool flipV, bool aboveBG, int colorOffset )

#### Summary

Draws a sprite to the display.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>id</td>
    <td>int</td>
    <td>Index of the sprite inside of the sprite chip.</td>
  </tr>
  <tr>
    <td>x</td>
    <td>int</td>
    <td>X position to place sprite on the screen. 0 is left side of screen.</td>
  </tr>
  <tr>
    <td>y</td>
    <td>int</td>
    <td>Y position to place sprite on the screen. 0 is the top of the screen.</td>
  </tr>
  <tr>
    <td>flipH</td>
    <td>bool</td>
    <td></td>
  </tr>
  <tr>
    <td>flipV</td>
    <td>bool</td>
    <td>This flips the sprite vertically. Set to false by default.</td>
  </tr>
  <tr>
    <td>aboveBG</td>
    <td>bool</td>
    <td>Defines if the sprite is above or below the background layer. Set to true by default.</td>
  </tr>
  <tr>
    <td>colorOffset</td>
    <td>int</td>
    <td>This value offsets all the color ID's of the sprite. Use this to simulate palette shifting.</td>
  </tr>
</table>


### DrawSprites ( int[] ids, int x, int y, int width, bool flipH, bool flipV, bool aboveBG, int colorOffset )

#### Summary

Draws a group of sprites in a grid. This is useful when trying to draw sprites larger than 8x8. Each sprite in the array still counts as an individual sprite so it will only render as many sprites that are remaining during the draw pass.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>ids</td>
    <td>int[]</td>
    <td>Ids of the sprites to draw</td>
  </tr>
  <tr>
    <td>x</td>
    <td>int</td>
    <td>The upper left corner of where the first sprite should be drawn.</td>
  </tr>
  <tr>
    <td>y</td>
    <td>int</td>
    <td>The top of where the sprite should be drawn.</td>
  </tr>
  <tr>
    <td>width</td>
    <td>int</td>
    <td>The width of the larger sprite in columns.</td>
  </tr>
  <tr>
    <td>flipH</td>
    <td>bool</td>
    <td></td>
  </tr>
  <tr>
    <td>flipV</td>
    <td>bool</td>
    <td></td>
  </tr>
  <tr>
    <td>aboveBG</td>
    <td>bool</td>
    <td></td>
  </tr>
  <tr>
    <td>colorOffset</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### DrawTextBox ( string text, int witdh, int x, int y, string fontName, int letterSpacing, bool wholeWords )

#### Summary

Draws text to the screen with each character being a sprite bound by a specific width.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>text</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>witdh</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>x</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>y</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>fontName</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>letterSpacing</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>wholeWords</td>
    <td>bool</td>
    <td></td>
  </tr>
</table>


### DrawTextBoxToBuffer ( string text, int witdh, int column, int row, string fontName, int letterSpacing, bool wholeWords )

#### Summary

Draws text to the buffer to a predefined width and word wraps.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>text</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>witdh</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>column</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>row</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>fontName</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>letterSpacing</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>wholeWords</td>
    <td>bool</td>
    <td></td>
  </tr>
</table>


### DrawTileToBuffer ( int spriteID, int column, int row, int colorOffset )

#### Summary

Draws a tile to the screen buffer. The buffer represents the rendered data from the tile map. Drawing to the buffer doesn't change the tile map, it simply alters the cached tile map in memory.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>spriteID</td>
    <td>int</td>
    <td>Tile to draw to the buffer</td>
  </tr>
  <tr>
    <td>column</td>
    <td>int</td>
    <td>Column position to draw tile to the screen buffer. 0 is the left of the screen.</td>
  </tr>
  <tr>
    <td>row</td>
    <td>int</td>
    <td>Row position to draw tile to the screen buffer. 0 is the top of the screen.</td>
  </tr>
  <tr>
    <td>colorOffset</td>
    <td>int</td>
    <td>Shift the color IDs by this value</td>
  </tr>
</table>


### DrawTilesToBuffer ( int[] ids, int column, int row, int columns, int colorOffset )

#### Summary

Draws multiple tiles to the screen buffer. The buffer represents the rendered data from the tile map. Drawing to the buffer doesn't change the tile map, it simply alters the cached tile map in memory.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>ids</td>
    <td>int[]</td>
    <td>Tile IDs to draw to the buffer</td>
  </tr>
  <tr>
    <td>column</td>
    <td>int</td>
    <td>The width of the tiles in columns being drawn to the buffer.</td>
  </tr>
  <tr>
    <td>row</td>
    <td>int</td>
    <td>Row position to draw tile to the screen buffer. 0 is the top of the screen.</td>
  </tr>
  <tr>
    <td>columns</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>colorOffset</td>
    <td>int</td>
    <td>Shift the color IDs by this value</td>
  </tr>
</table>


### GetKey ( int key )

#### Summary

Returns true while the user holds down the key identified by the key KeyCode enum parameter.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>key</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### GetKeyDown ( int key )

#### Summary

Returns true during the frame the user starts pressing down the key identified by the key KeyCode enum parameter.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>key</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### GetKeyUp ( int key )

#### Summary

Returns true during the frame the user releases the key identified by name.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>key</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### GetMouseButton ( int button )

#### Summary

Determines if the mouse button is down.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>button</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### GetMouseButtonDown ( int button )

#### Summary

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>button</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### GetMouseButtonUp ( int button )

#### Summary

Determines if the state of the mouse button.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>button</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### LoadLib( string name )

#### Summary

Loads an external Lua script and executes it.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>name</td>
    <td>string</td>
    <td>The file should be saved as a .lua file in the Game or Lib folder.</td>
  </tr>
</table>


### LoadSong ( int id )

#### Summary

Loads a song into memory for playback.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>id</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### PauseSong ( )

#### Summary

Pauses the currently playing song.

### PlaySong ( bool loop )

#### Summary

Plays a song that is loaded in memory. You can chose to have the song loop.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>loop</td>
    <td>bool</td>
    <td></td>
  </tr>
</table>


### PlaySound ( int id, int channel )

#### Summary

Plays a sound from the sound chip.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>id</td>
    <td>int</td>
    <td>Play sound at index in the collection.</td>
  </tr>
  <tr>
    <td>channel</td>
    <td>int</td>
    <td>Define which channel to play the sound on. Each system has a limit of number of sounds it can play at a single time.</td>
  </tr>
</table>


### ReadData ( string key, string defaultValue )

#### Summary

Reads saved data based on the supplied key.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>key</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>defaultValue</td>
    <td>string</td>
    <td></td>
  </tr>
</table>


### ReadFlagAt ( int column, int row )

#### Summary

Returns the value of a flag set in the tile map. Used mostly for collision detection.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>column</td>
    <td>int</td>
    <td>Column in the tile map to read from. 0 is the left side of the map.</td>
  </tr>
  <tr>
    <td>row</td>
    <td>int</td>
    <td>Row in the tile map to read from. 0 is the top side of the map.</td>
  </tr>
</table>


### RebuildScreenBuffer ( )

#### Summary

Rebuilds the screen buffer from the tile map. This rendered the entire tile map into the buffer allowing you to cache the tile map before running the game for optimization.

### ReplaceColorID ( int[] pixelData, int oldID, int newID )

#### Summary

Replaces a single color id in a set of PixelData to a new color

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>pixelData</td>
    <td>int[]</td>
    <td></td>
  </tr>
  <tr>
    <td>oldID</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>newID</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### ReplaceColorIDs ( int[] pixelData, int[] oldIDs, int[] newIDs )

#### Summary

Replaces multiples colors in a set of PixelData.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>pixelData</td>
    <td>int[]</td>
    <td></td>
  </tr>
  <tr>
    <td>oldIDs</td>
    <td>int[]</td>
    <td></td>
  </tr>
  <tr>
    <td>newIDs</td>
    <td>int[]</td>
    <td></td>
  </tr>
</table>


### RewindSong ( )

#### Summary

Rewinds a song to the beginning.

### SaveData ( string key, string value )

#### Summary

Saves data based on a key value pair

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>key</td>
    <td>string</td>
    <td></td>
  </tr>
  <tr>
    <td>value</td>
    <td>string</td>
    <td></td>
  </tr>
</table>


### ScrollTo ( int x, int y )

#### Summary

Scrolls the screen buffer to a specific position.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>x</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>y</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### SpritesToRawData ( int[] ids, int width )

#### Summary

This method converts a set of sprites into raw pixel data. This is useful when trying to draw data to the display but need to modify it before hand.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>ids</td>
    <td>int[]</td>
    <td></td>
  </tr>
  <tr>
    <td>width</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


### StopSong ( bool autoRewind )

#### Summary

Stops the current song and auto rewinding it to the beginning.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>autoRewind</td>
    <td>bool</td>
    <td></td>
  </tr>
</table>


### ToggleDisplayWrap ( bool value )

#### Summary

This enables or disabled the display wrap which allows sprites that go off-screen to be rendered on the opposite side.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>value</td>
    <td>bool</td>
    <td></td>
  </tr>
</table>


### TogglePause ( bool value )

#### Summary

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>value</td>
    <td>bool</td>
    <td></td>
  </tr>
</table>


### UpdateTile ( int spriteID, int column, int row, int flag, int colorOffset )

#### Summary

Draws a tile into the tile map. Tiles are simply stored in the tile map, you need to render the tile map to the screen buffer in order to display it.

#### Arguments

<table>
  <tr>
    <td>Name</td>
    <td>Value</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>spriteID</td>
    <td>int</td>
    <td>Index of the sprite to use from the sprite chip.</td>
  </tr>
  <tr>
    <td>column</td>
    <td>int</td>
    <td>Column position to draw tile to. 0 is the left of the screen.</td>
  </tr>
  <tr>
    <td>row</td>
    <td>int</td>
    <td>Row position to draw tile to. 0 is the top of the screen.</td>
  </tr>
  <tr>
    <td>flag</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>colorOffset</td>
    <td>int</td>
    <td></td>
  </tr>
</table>


