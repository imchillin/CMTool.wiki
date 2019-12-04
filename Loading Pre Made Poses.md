With new version of CMTool came ability to save and load Posing Matrix poses. This guide will try to explain how to load them into your game.

## Setup

If you haven‘t made any poses yet, or have reinstalled CMTool you will have to create a folder for them in your „Documents“ folder. Default path is as follows: „C:\Users\ *YourUsername* \Documents\ **CMTool\Matrix Saves**“ where you substitute *YourUsername* for the your PC‘s username, and  **CMTool\Matrix Saves** you might have to create yourself if it isn‘t there.

> **If „Matrix Saves” folder does not exists you need to create it yourself.** You can also just open up CMTool and save a pose through it, the folder will then be created for you.

You can change where they are saved in the „Customization“ tab of the tool, but there‘s often no need to change default save folders.

When you have the folder you can put the pose files there, they have a `cmp` extension, see below. You can get poses from our Discord server or from [XIV Mod Archive](https://www.xivmodarchive.com/search/advanced/?sortby=time_posted&sortorder=desc&type=11).

![SaveLocation](Loading%20Pre-Made%20Poses.assets/SaveLocation.png)

## Loading The Pose

First of all position your actor roughly in the area where you want them to pose, then enable GPose mode in game and freeze them by pressing `2` or using the in-game menu.

Then open CMTool, go to „Posing Matrix“ tab and open „Save & Load“ submenu from the left. Now toggle „Enable Editing“ option (1). Then click on the „Load CMP File“ button (2).

![SetupAndLoad](Loading%20Pre-Made%20Poses.assets/SetupAndLoad.png)

Select the pose (1), and open it (2).

![LoadScreen](Loading%20Pre-Made%20Poses.assets/LoadScreen.png)

There, now your character is using the premade pose, for comparison a before and after picture.

![SimpleLoad](Loading%20Pre-Made%20Poses.assets/SimpleLoad.png)

> If your actor‘s haircut is off quickly enabling and disabling the physics (toggle under „Enable Editing“ toggle) tends to fix that. 

## Advanced Loading

Often times face/head poses transfer badly between actors of different race and gender, as fixing the face can be very tedious you can avoid that by not loading the head bones from the pose. 

To do this you need to firstly pose the head as you want it to be, use either in-game menu or refer to [[Basic posing | Basic Posing]] guide for info on how to pose your character. When you are satisfied, freeze your character and open the CMTool once again.

In the „Save & Load“ tab of „Posing Matrix“ click on the „Select All“ button under the „Advanced Loading“ submenu (1). Then unselect option for „Head“ (2), and click on the „Advanced Load CMP File“ (3). Select the pose as before.

![AdvancedAutism](Loading%20Pre-Made%20Poses.assets/AdvancedAutism.png)

Now you have loaded a portion of the pose without distorting the head, simple comparison of before and after loading the pose. Some minor changes might need to be done to the neck to make it look natural.

![LoadWithoutHead](Loading%20Pre-Made%20Poses.assets/LoadWithoutHead.png)

## Moving And Rotating The Character

It might be necessary for you to move or rotate your character to get them in place, for simplicity here‘s a quick recap of how it‘s done.

In the „Actor Data“ menu you can raise and move your character using the provided position options (1). In order to rotate the character use the rotation cube (2) or rotation sliders below it (**Click on the „Freeze Rotation“ button to enable the rotation sliders**). 

![MoveAndRotate](Loading%20Pre-Made%20Poses.assets/MoveAndRotate.png)

![MoveActor](Loading%20Pre-Made%20Poses.assets/MoveActor.png)