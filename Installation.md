# Requirements

You'll need the [Serialized Dictionary Lite](https://assetstore.unity.com/packages/tools/utilities/serialized-dictionary-lite-110992) plugin by Rotary Heart.  This is used to store the layer data from the editor in a format that can be accessed during runtime.

# Installation

Here are two ways to install this tool, based on whether you're interested in contibuting/forking it or just using it.

## The Easy Way

If you're not interested in contributing to the source, then it's much easier to simply copy the `Assets/Plugins` folder into your Unity project's `Assets` folder.

## As a Git Submodule

If you want to install this in a way you can contribute to the source, do the following:
* Create a "Submodules" folder in your project's root folder.
* Clone this project into it:  
  `git clone https://github.com/marcpeterson/MetaSpritePlus.git`
* Go into your `Assets` folder and make a symlink into the MetaSpritePlus "Editor" folder:  
  `mklink /d /j MetaSpritePlus ..\Submodules\MetaSpritePlus\Assets\Plugins\MetaSprite\Editor`

Now you can edit the source as you use it in your project, yet still push changes to GitHub.
