
This page will quickly get you started in importing animation using MetaSprite.

Steps you need to do to import an aseprite file:

## 1. Put aseprite file into your project assets directory

The file extension has to be either `.ase` or `.aseprite`.

## 2. Create import settings

Before importing an aseprite file, you have to create an ASE Import Settings first. In Unity's Project tab, `Right Click -> Create -> ASE Import Settings`.

The created settings in the inspector specifies how one or more aseprite files are to be imported. One import settings is usually created and reused among same group of sprite files (e.g. all sprites of player).

The following examples will help explain things.  This is how I like to organize my Player (so far).
[[https://github.com/marcpeterson/MetaSpritePlus/raw/master/Images/heiarchy.png]]  
Our Player has its base gameoject, and a "Sprite" sub-gameobject.

Here's what my Player's base gameobject contains:  
[[https://github.com/marcpeterson/MetaSpritePlus/raw/master/Images/inspector-player.png]]  
It has the collider, animator, and PlayerController script.  Note that it _doesn't_ have a Sprite Renderer.
We put that in the dedicated Sprite sub-gameobject so it can be moved independently of the collider.  
  
Here's what my Player's Sprite gameobject contains:  
[[https://github.com/marcpeterson/MetaSpritePlus/raw/master/Images/inspector-player-sprite.png]]  
It just has a SpriteRenderer. For the `Sprite` value, I picked a decent frame to represent the payer in the editor.  
  
Finally, here's the Aseprite Importer for my Player.  
[[https://github.com/marcpeterson/MetaSpritePlus/raw/master/Images/import-settings.png]]  

Properties explained:

* Base Name: The name used in creating animation controller and prefixing the animation clip.  In this case I use "Player".  This name will be used a lot in the generated assets.
* Target Child Object: Path to the child object containing the target SpriteRenderer.  You can leave this blank if your SpriteRenderer is in the base object.  In this case, my SpriteRenderer is in the "Sprite" child object.
* Pixel Per Unit: PPU settings for the generated texture atlas.  This setting should be the same everywhere in your project.
* Pixel Origin: The original MetaSprite used the lower-left coordinate to represent a pixel's location in world space.  This can cause issues when using data layers for math, comparison, and other more complex situations.  Thus the default is to now define a pixel's location in the middle of the pixel.  This simplifies a _lot_ of things when using data layers.  Trust me.
* Default Align and Custom Pivot: Used to specify the sprite pivot.  This is only used if you do not have a `@pivot` meta layer.
* Dense Pack: Undocumented...
* Border: Also undocumented...  But I think you generally want this as 1 to create a 1-pixel border of unused pixels between all sprites in an atlas.

* Atlas Directory: Where the atlas should be output to. The name pattern is currently `<ase_file_name>.png`.
* Anim Clip Directory: Where the animation clip should be output to. The name pattern is currently `<baseName>_<tag name>.clip`.
* Anim Controller Policy: Specifies how to treat animator controller generation.
    * Skip: Don't generate animator controller.
    * Create Or Override: Create or override the controller in the given path (name pattern: `<baseName>.controller`), then add all the newly imported animation clips into it (or refreshing previous existing states).
* Anim Data Directory: Where animation data will be stored from any data metalayers.  Will be saved in `<baseName> data.asset`

## 3. Import the sprite

After you have prepared the import settings, right-clicking one or multiple Aseprite files in the Project Tab, choose `Aseprite -> Import`.

There will be a popup asking you to specify the import settings for those files. Choose one and click OK, then the import will be done in a fraction of seconds.

After that you will notice some asset files appearing in `Config/MetaSprite` directory. Those assets records the import settings you used for each file, so next time you do the import you don't need to specify the settings again.

## 4. What's next?

Now that you have familarized the basic workflow of the plugin, you can unleash its full power by taking advantage of its metadata features, so you can comment out layers/tags, control object positions, manipulating colliders, and much more. Checkout [metadata][metadata-page] page for more info.

[metadata-page]: /marcpeterson/MetaSpritePlus/wiki/Metadata