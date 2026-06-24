# gltf 2.0 module

For testing this module, only Blender exports are used.

## Transformation

As of Blender 5.1.1, the Blender exports gltf transformations not as I expected and I would like to take a note here.

I thought, if a node has a transformation and any channel is animated, the animation is relative. But it is actually not the case. The channels' spline data is absolute, so the local transformation, needs to be reset for that channel. 

For example: If you animate the translation of a node, the nodes' transformation stores the inital translation. But that translatio needs to be replaced by the animation, so that the usual `transform = local_transform * animated_transform`. So effectively, local_transform approaches the identity matrix, depending on how many channels are animated.

I suppose this is for the case, no animation is used or implemented in the target application, so the model can be rendered in its initial position. So the channel animation targeting a node is not relative to the nodes' transformation, but the targeted channel needs to be reset. 

In general, if Blender gltf export is used, default usage to simple TRS transformations and do not use complex constraint based animations. There are still issues if constraints are used in subframes like putting a path in a empty node, transform the empty and let some object follow that path.

As a little side node, even if you export a gltf file from Blender and import it back into Blender, the scene is not displayed correctly. Sometimes some scene features are missing.

Static parent-child transformations work just fine.