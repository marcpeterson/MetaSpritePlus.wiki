I'm not sure when (if ever) I'll get to these.  But this is my wishlist of additional features.

* **Break layers into separate images**  
This will facilitate sprite swapping defined in the Aseprite file.  Say you have two different arms, each animated in their own layer.  Instead of baking them into a single sprite images, this would let you split each arm into its own animation that can be turned on/off at runtime.  SubLayers sorta do this, but can be improved (like saving these layer sprites in the same atlas).  Also, this could be used to break large sprites into smaller chunks that will fit into an atlas with less wasted space.
* **Sprite reuse in atlas**  
If the same image is already in a sprite sheet, reuse it instead of storing it again.  This will significantly compress animations that have paused or repeated images.
* **Custom animator**  
Potentially out-of-scope for this project.  But Unity's animation system is a bit clunky for fine-tuned sprite animation.  It's difficult, if not impossible, to tell what frame you're on if all frames do not have the same duration.