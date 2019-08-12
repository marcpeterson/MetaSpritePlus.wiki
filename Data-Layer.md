In many animations, it's handy to know _where_ things are.  Where is a player's footstep?  Where is their hand?  Where was their previous frame's location compared to the current location?  Now you can define such data points in your Aseprite animation project itself, rather than trying to figure it out in Unity. This might save you tremendous amounts of time, help create more complex animations, and let your characters interact in more realistic ways.

In the following example I've set up a few `@data()` layers to track some data in each frame.

[[https://github.com/marcpeterson/MetaSpritePlus/raw/master/Images/aseprite-data-layers.png]]  

`@pivot` defines where the sprite should be located in relation to the game object's pivot.  

`@data("prev pivot")` is a magic data layer to track how many pixels the character moves each frame.  This requires a `@pivot` layer.  Place one pixel to represent where the pivot pixel was in the previous frame.  Use this if you have movements that need to be pixel-perfect, like keeping the feet from sliding as the character animates.

`@data("l foot pos")` and `@data("r foot pos")` are data layers I use to keep track of players left and right foot positions.  I use this to help blend different animations.  Say the player is sliding on their left foot.  At the end of the sliding animation, I'll take the location of the left foot and translate that to the left foot's position of the next animation.

## How to Use
Simply create a layer named `@data("label")`, and create pixels of any color in the frames you want that data to be available.  This will get imported to a data asset file.  You can view and tinker with this file in the Unity editor.

[[https://github.com/marcpeterson/MetaSpritePlus/raw/master/Images/data-default.png]]  

**Default data**  
Some data is automatically created for you:
* `Num Frames`: Number of Frames in the animation.
* `Distance` (x, y, z): If you have a "prev pivot" layer, then this will be filled in.  This represents the sum of all the pivot differences.  In essence, it's the total distance (in pixels) the sprite moves in the animation.
* `dims`: This contains the dimensions of the sprite in each frame.  Use this to translate data points to worldspace.

**User data**  
* `label`: Whatever `@data("label")` you've defined.  It will contain the pixel data.
The following example shows data for the `@data("l foot pos")`.

[[https://github.com/marcpeterson/MetaSpritePlus/raw/master/Images/data-l-foot-pos.png]]  

**Explanation:**
* Size: This is used by the serializable dictionary to define how many entries are in the list.  It should not be changed unless you are manually adding/removing entries. Note: this does _not_ represent the number of frames in the animation clip.  If you do not have any data in a frame, then that frame will be skipped in this list.
* Frames: Each frame of data.  This will have an Element for each frame in the Aseprite data layer that has one or more pixels defined.
* Frames->Size: how many Elements are defined.
* Frames->Element: Elements are numbered starting at 0, regardless of the frame.  The number N does _not_ correspond to the frame of animation.
* Frames->Element->Frame: Which frame this represents.  I _highly_ recommend starting your Aseprite animation on frame zero.
* Frames->Element->Coords: This contains the list of data points.  Note the values are not in pixels, but in the format Unity likes to store sprite pivot data.  Imagine your sprite has one unit of width and height (regardless of its actual dimensions).  These coordinates are the percent from the bottom left of the sprite, within its 1x1 unit.  

_Why not store coordinates as pixels?_  
Good question.  Because if your sprite is ever stretched or transformed, then this value is still valid.  With pixels you'd have to convert to sprite-space, transform them, then convert back to world space.  Defining sprite coordinates the same way Unity defines pivot coordinates keep everything aligned.

# AnimData.cs
The AnimData file defines all the data structures needed to be able to serialize this data.  Unfortunately it has extra nesting because you cannot directly serialize a Dictionary.  Instead you have to serialize an object that contains a Dictionary.  So serializing a Dictionary of Dictionaries, we need layers of objects.  If someone figures out a better way, I'm all ears...  

The following methods are available and quite useful when using data layers:
* `GetPivotDiff(_clip_, frame, flipX)`: This requires a "prev pivot" data layer.  It will calculate the distance, in real world coordinates, the character moved between `frame`-1 and `frame` in the given `clip`.  Set `flipX` to true if you're flipping the sprite on the x-axis (say your animation is for running right, but you flip it to animate running left).
* `GetNumFrames(_clip_)`: Gets the number of frames in that clip's animation (quick access to `num frames` field).
* `GetDistance(_clip_)`: Gets the overall distance, in pixels, the character moves over the entire animation (quick access to the `dims` field).
* `SpriteCoordToWorld(see code)`: Will convert sprite data into world-space.  All data is stored in coordinates in relation to the 1x1 unit the sprite dimension represents.  This method returns clip data for a given frame in world-space.
* `dataCoordDiff(see code)`: Calculates the difference, in world-space, between data points in two different animations.  This is really handy for blending animations.  Typically used in the last frame of one animation to translate how far to move the character to align something in the first frame of the next animation.