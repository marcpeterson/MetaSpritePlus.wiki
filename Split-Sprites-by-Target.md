Coming soon...

MetaSpritePlus can now take a layer, or group of layers, and treat them as their own sprite. So instead of rendering the entire sprite as a single entity each frame, layer(s) can be split off into their own sprite, yet still packed in the same atlas.

This is done via targets in the each layer name within the Aseprite file. By also setting pivots for each target, you can treat each layer as its own sprite. This can dramatically reduce the atlas size because you'll have smaller sprites with less wasted empty pixels. 

Naming convention...
In the layer's name, everything within parenthesis is used to split a sprite into its target. The target is the path on the GameObject with the sprite renderer you want. It can be an aboslute or relative path. The root of it is based off of the `spriteRootPath` setting.

### Example 1
```
right arm("/base/torso/arm r")
```
The text "right arm" is ignored but can be used in Aseprite to give layers a more intuitive name. This layer will be rendered to the sprite renderer located at "spriteRootPath/base/torso/arm r". If that object doesn't exist, or doesn't have a sprite renderer, then this layer will not appear in your animation.

### Example 2 - relative paths
The target path can be relative or absolute. If relative, then the target path of parent layers is used to calculate the final target path.
```
⊢ body("/base")
⊢ chest("torso")
⊢ right arm("arm r")
```
In this example, the "body" layer will render to the "spriteRootPath/base" object. While "chest" is rendered to "spriteRootPath/base/torso", and "right arm" is rendered to "spriteRootPath/base/torso/arm r".

### Example 3 - folders
You can also give a folder a target name, so anything inside of it will be rendered to the folder's target path.
```
body("/base")
🗀 chest("torso")
   🗀 arms
      🗀 right arm("arm r")
         ⊢ right arm("base")
         ⊢ right hand("hand")
      🗀 left arm("arm l")
         ⊢ left arm("base")
         ⊢ left hand("hand")
  🗀 ("belt")
     ⊢ belt
```
You'd end up with the following. Note how `("best")` doesn't have any text before the parenthesis. If things get wordy, and your object hierarchy is intuitively named, you might be able to keep track of things with just the target path. See the next example.

### Example 4 - pivots
```
@pivot               <-- the main, top-level pivot. it defines the location of the entire sprite.
("/base")
🗀 ("torso")
   @pivot            <-- the torso's pivot. it's the offset from the main pivot to this target.
   🗀 arms
      🗀 ("arm r")
         @pivot      <-- the pivot for "arm r". 
         ⊢ ("base")
         ⊢ ("hand")
      🗀 ("arm l")
         @pivot      <-- the pivot for "arm l".
         ⊢ ("base")
         ⊢ ("hand")
  🗀 ("belt")
     ⊢ belt
```
This example introduces pivots for each target path. This translates to an offset of that child game object from its parent. This is optional. Your animation will render without it just fine. However, you can use this with code to replace targets with different animations.

Pivot layers are defined by the pixel(s) within the layer. In each frame, the average of all pixels will define the pivot location. It's recommended to use a single pixel to represent a pivot.

Pivot layers become a positioning guide to the layer. While valuable, they may overlap something you're animating in Aseprite. Or other layers may overlap and hide it. Searching for and toggling each one on/off can be a hassle. To help, you can define a target on your pivot layer to assign it to a target outside of its hierarchy in Aseprite.

### Example 5 - pivots with target paths
```
@pivot                 <-- the main, top-level pivot. it defines the location of the entire sprite.
@pivot("/base/torso")  <-- the torso's pivot. it's the offset from the main pivot to this target.
@pivot("/base/arm r")  <-- the pivot for "arm r". 
@pivot("/base/arm l")  <-- the pivot for "arm l". 
("/base")
🗀 ("torso")
   🗀 arms
      🗀 ("arm r")    
         ⊢ ("hand")   <-- renders to "/spriteRootPath/base/torso/arm r/hand"
         ⊢ base       <-- renders to "/spriteRootPath/base/torso/arm r"
      🗀 ("arm l")
         ⊢ ("hand")   <-- renders to "/spriteRootPath/base/torso/arm l/hand"
         ⊢ base       <-- renders to "/spriteRootPath/base/torso/arm l"
  🗀 ("belt")
     ⊢ belt
```
There, that's better. Now you can quickly find and toggle pivots on and off. And when they're on they will not be hidden by any sprite layers.
