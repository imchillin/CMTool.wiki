This section will quickly introduce the main parts of the program, giving you a quick overview of the features that this tool offers. For more in-depth introduction please look at the dedicated pages of the guide.

## Actor Data

### Main Toolbar

![image-20191109200319933](UI%20Introduction.assets/MainToolbar.png)

1. This is a list of targetable PCs, NPCs, Minions, and Enemies. You can use it to switch between what actors you are editing. If no name is displayed and you see `(3)` or some other number it means that the actor has no name, and lower number means they are closer to you. Your own player character is always selected by default, and it‘s set to your PC after refreshing the list
1. Refreshes list of actors in `1.`
1. „Actor Refresh“ button allows you to refresh the actor and load changes you‘ve made to them, like race, equipment, etc.
1. GPose and Target mod allow you to make changes like position and orientation of actors in GPose mode. They now toggle automatically, so you don‘t really have to do anything with them for the most part. Toggle „Target Mode“ on, then click on a target in-game to allow CMTool to focus on them. This is good for crowded areas, but you can't use „Refresh“ while this toggle is on.
1. „Unfreeze All“ allows you to deselect all frozen and selected values on every page of CMTool. This is extremely handy for hitting before entering GPose, before leaving GPose, in between posing characters, etc. 
1. „Load Appearance“ allows you to load an existing profile in order to apply the data stored in that profile onto your target. You can load the entire thing, character data, equipment or a .dat file from Character Creator. „Save Appearance“ allows you to save a profile of all current character attributes. This only saves the „Appearance“ values of „Actor Data“ page, as well as „Equipment“ values on the respective page.
1. Reloads the process of FFXIV, useful if the game crashed and you don‘t want to lose the progress you‘ve made in CMTool. It sometimes helps when the tool behaves weirdly.
1. A ribbon of all the available pages in CMTool.
1. Allows you to save and load the state of CMTool. You can use it as a „backup“ that you can revert to when you're done messing around with the Tool. 

### Appearance Menu

![ActorData](UI%20Introduction.assets/ActorData.png)

1. Appearance menu lets you easily change your features, randomize them or even change the model your actor is using. „View“ buttons next to some options open appropriate menus so you can easily pick the values you want from the preview. Make sure to save your appearance if you aren‘t sure what you‘re doing and want to have a way of resetting the changes you‘ve made.
1. This part of the menu lets you change actor‘s position, orientation, transparency, etc.
1. This menu let‘s you change the actors animations and their speed, along with changing what body model is used for the animation.

> If you want to edit the values here you most often need to check the box next to them in order to override them, some can be changed without checking the box, but will be reset upon change. *Make sure to uncheck them when switching the actor in game or using the list in toolbar.*

## Actor Properties

![ActorProperties](UI%20Introduction.assets/ActorProperties.png)

1. Displays fine-tunable numbers relating to skin, eye, hair and limbal ring colors. Additionally, there are XYZ scale modifiers in the upper right for the actor. Make sure to know what you‘re doing before playing around with the stuff in „Advanced“ submenu.
1. Allows you to make the actor look wet or drenched.
1. Allows you to apply visuals from various Status Effects while in GPose mode.

## Equipment

![Equipment](UI%20Introduction.assets/Equipment.png)

1. In this menu you can change the actor‘s equipment, colour it etc. You can also use the „NPC Outfits & Appearances“ button to change the actors look to other NPCs. Give it a moment when you click on the button as it has to load a lot of data. „View“ buttons give you a nifty search view for them, so you can easily locate what you need
1. There tools here let you scale and finetune the colours of your main and offhand weapons/props, much like the „Actor Properties“ let you fine tune the character details.
1. Saves current equipment setup or loads it for you.

## Posing Matrix

![PosingMatrix](UI%20Introduction.assets/PosingMatrix.png)

Posing Matrix is the new experimental feature in CMTool. It allows you to fine tune the current bone position for actors while in GPose. It will only work in GPose and is quite hard to handle for most part, so be careful or you might end up with an otherworldly abomination on your hands.

1. Those sub-menus allow you to change what parts of actor’s skeleton you are editing. They can also be accessed using the buttons in box on the right (4).
1. Main skeleton editing area, with toggles to choose what bones you are rotating.
1. Save and load buttons for the bone group, there are now two save slots for each group, making it easier to edit several actors or jump between different poses.
1. Buttons for changing editing sub-menus, same as in (1).
1. Rotation sliders and cube for the bone that you have selected in (2).
1. Settings for Pose Matrix. You need to be in GPose and have editing enabled in order to edit the skeleton. Physics toggle enables and disables skeleton physics, be careful when using that, especially when you have headgear that can be raised or lowered (for example Endless Summer Glasses).
1. Use this button to detect extra bones like tail, Viera ears, specific haircut bones, etc.

## World

![World](UI%20Introduction.assets/World.png)

1. Let‘s you fine tune the camera values allowing you to take screenshots at normally unobtainable angles.
1. Filters for changing display values in GPose.
1. Allows you to control time and background music.
1. Allows you to control the weather.
1. Removes render distance restriction, so you can include faraway characters in your screenshots.