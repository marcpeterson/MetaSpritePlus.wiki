# MetaSpritePlus (Work in Progress)

This fork adds extra import capabilities to the excellent MetaSprite importer.

The original MetaSprite is a Unity plugin that lets you import Aseprite's .ase file into Unity, as Mecanim animation clips/controllers. It also has rich **metadata support** built in, allowing one to manipulate colliders, change transforms, send messages (and much more!) easily in Aseprite.

Please note that this fork is a work-in-progress.  Although the data layer seems to be working, later changes may occur with how it is calculated and stored.

## Main differences from MetaSprite

MetaSpritePlus adds a "data" importer. This lets you define Aseprite layers as a "data" layer.  Any pixels in each frame of that layer are saved to storage as coordinates within that sprite, which can then be accessed during gameplay.  For instance, you could define a character's footsteps and emit dust particles on specific frames of animation, precisely at the pixels defined in a data layer.  Some methods are included to help extract and use this data.

## Other changes from MetaSprite
* Added code comments to help clarify what's happening.  This may help other developers add their own layer processing.
* Added option to change a pixel's location in world space.  Instead of bottom-left, representing its position in the center is more useful, especially if you flip sprites and do math or comparisons between data layer coordinates.

## Coming soon
* Split sprites by target
* Automatically trigger event on each frame with the frame number
* Can use @config("animator-layer") to target the animation clip to a layer within the animator state machine.
