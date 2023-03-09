### So you are wondering how do I use this? well you have come to the right place.

# Set up

First set up the eyelids shading nodes as such.
1. Replace Principled BSDF with the eyelids addon
2. Then add a texture coordinate and mapping node (Alternatively you can use the squidnodes eye transform)
3. Connect the UV of the texture coordinate to the vector input
4.Then take the output and put it into the 2 vector slots (I will get into the second one latter)
![image](https://user-images.githubusercontent.com/125368730/218757850-3209063e-54e4-4060-9a20-449c316079bc.png)

## You may notice it still doesn't quite work yet
That's because we need to go to the eyelids material properties and change a few settings

### For Cycles
1. First head to the materials properties 
2. Scroll down and find Viewport Display > Settings

![image](https://user-images.githubusercontent.com/125368730/218759103-ecf9bb39-7697-4d43-bc1b-a1e8ff36df07.png)

3. Change the Blend mode and shadow mode to Aplha clip
4. Set the Clip Threshold anywhere from 0.025 to 0.4 though I recommend 0.1 (anything higher will make it fully transparent) 

### For Eevee
1. Go to the materials settings and change the blend and shadow mode to Alpha clip
2. Set the Clip Threshold anywhere from 0.025 to 0.4 though I recommend 0.1 (anything higher will make it fully transparent)

**_And there it should work now with no input textures required_**

# How to use
## Inputs
### Vector
* The first vector input is used in the setup of the node
* However the second input is for if you want to control it differently when eyelines are visible, when not in use the mapping vector should be input as 
well.
* The mapping node can be used to change the Location, Rotation, and Scale of the eyelid texture
### Eyelines
* 0-1, where 0 is of and 1 is on and any number in-between is a fade
* Eye-Line tint _(For extra customization)_, roots too squidnodes tint which in this case changes the color of the Eye-Line
### Closed-Open
* 0-3, where 0 is closed and 3 is fully open. 1 is squinting, 2 looks closed at first how ever it is just hidden (when the location on the mapping node =0)
### Left-right
* Default is 0.5, increasing the value high enough will fully open the left eye and lowering will do vise versa.
* L_R Offset is used to get an in-between of being fully opened and the opposite eye 

## Demonstration 

https://user-images.githubusercontent.com/125368730/218945511-67853b56-6559-4a0f-b4e5-4987db3b4d6d.mp4



