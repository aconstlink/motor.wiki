# Format Layer: Blender to Motor (glTF 2.0)

This workflow targets Blender 5.1 and the cgltf importer in `motor_suites/motor`
(animation extras reviewed 2026-11-27). Start with a rigid object and ordinary object-transform
keys: no armature, skin, driver or custom property is needed for that case.

## Export checklist

Use **File > Export > glTF 2.0**. For debugging choose **glTF Separate**
and keep the generated `.gltf` and its referenced `.bin` together in the
asset directory used by Motor's IO database. The importer also registers
`.glb`; separate JSON makes missing channels and extras easier to inspect.

| Export setting | When to use it |
| --- | --- |
| Animations: on; Animation Mode: **Actions** | For separate named movements. Do not choose **Active actions merged** for this workflow. |
| Merge Animation: **No Merge** | Use when the actions must remain distinct clips rather than being grouped. |
| Custom Properties: on | Required for the `motor.*` extras below, not for ordinary transform animation. |
| Cameras: on | When the application needs imported camera nodes or a shot sequence. |
| Punctual Lights: on | When importing a Sun or Point light. Writes `KHR_lights_punctual`. The inspected importer does not implement spotlights. |

If restricting the export to selected objects or a collection, include the
animated objects, camera, lights and any shot-marker nodes you expect to use.

## Two clips on the same object

1. Select the object, open **Dope Sheet > Action Editor** and key its rotation.
   Name the first Action `mids.head.rotation.x`.
2. Choose **Stash Action**. This keeps the Action associated with the object
   on a muted NLA track. The empty Action Editor is expected; an empty strip
   with no Action assigned is *not* a stored clip.
3. On the same object choose **New** (new Action, not a slot in the old one),
   name it `mids.head.rotation.z` and key the second motion. Both Actions
   can start at the same frame. Leave the second active or stash it as well.
4. Export with the settings above. In `animations[]`, look for **two names**;
   in both entries `channels[].target` should reference the same node index
   and the path `rotation`. X/Z are names for gestures, not glTF channel paths.
   Compare `motor_suites/techniques/working/03_wire_animation/scene.gltf`.

The importer creates one `animation_clip_node` per glTF animation. Its tracks
share the clip's time; each animated object's mixer receives that clip's pose
and weight. Clips use the start-node clock by default. To drive one clip
independently, find it by name in `scene_item::animations` and connect its time
input to another source; leave the other clips on the shared clock.

## Motor extras

Use Blender **Custom Properties** with the literal dotted names below (not
a nested JSON object). The table lists keys read by `format/gltf/cgltf_module.cpp`.

| Key | Blender owner / glTF location | Type and effect |
| --- | --- | --- |
| `motor.mix_mode` | Action / `animations[].extras` | String: `blend` (default) mixes the clip pose with other weighted poses; `additive` layers its weighted change from the rest pose on top of the blend. This controls mixing, not playback time. |
| `motor.cast_shadow` | Light Data Properties (preferred), or light Object Properties; light definition extras or node extras | Boolean. Marks the imported light for shadow casting. Node is read first; an explicitly set light-data value wins, including `false`. A shared light datablock is not a separate setting per instance. The application still selects the light and renders the shadow pass. |
| `motor.type` | Shot marker's Object Properties / node extras (an Empty is sufficient) | String `camera_shot` enables parsing of the following four properties on this node. |
| `motor.seq_order` | Same shot marker | Nonnegative integer index in the returned camera sequence; defaults to 0. Use unique consecutive indices starting at 0: a duplicate overwrites the previous entry. |
| `motor.seq_start` | Same shot marker | Number, start time in **seconds**; converted to milliseconds on import. |
| `motor.seq_end` | Same shot marker | Number, end time in **seconds**, not duration or frame number. |
| `motor.camera` | Same shot marker | String, exact name of the exported **object/node** carrying the camera component, not the camera datablock's name. |

For example, put `motor.type = "camera_shot"`, `motor.seq_order = 0`,
`motor.seq_start = 0.0`, `motor.seq_end = 2.5` and `motor.camera = "cam_kicks"`
on one Empty. Inspect its `nodes[].extras` and check that the named camera node
was also exported. For a Sun, inspect the referenced
`extensions.KHR_lights_punctual.lights[]` entry when the flag was set on Light
Data. The importer option `base_name` is instead supplied by the application
in the import property sheet; it is not a Blender extra.

### Orbit and kick: two Actions, two settings

Set the custom property on the **Action datablock**, not the orbit Empty, the
ring object or its NLA strip. Export with **Custom Properties** enabled, then
find the clip by name in the exported `animations[]` and inspect its `extras`:

| Action | Example property | Status |
| --- | --- | --- |
| A satellite orbit | `"motor.play_mode": "loop"` | **Planned; currently ignored.** Author one full orbit. The intended clip-node behavior is to wrap its local time over the whole clip so all tracks restart together. Without this extra, playback stays unchanged. |
| `outer.ring.kick` | `"motor.mix_mode": "additive"` | **Implemented.** This is the exported setting in the planet demo. The app still supplies the kick timing and clip weight; the extra does not trigger the kick. |

Until the clip node supports `motor.play_mode`, drive its time input with a
repeating time signal (for example, from a `trigger_filter_node`) to loop in motor.

## Transformation

As of Blender 5.1.1, the Blender exports gltf transformations not as I expected and I would like to take a note here.

I thought, if a node has a transformation and any channel is animated, the animation is relative. But it is actually not the case. The channels' spline data is absolute, so the local transformation, needs to be reset for that channel. 

For example: If you animate the translation of a node, the nodes' transformation stores the inital translation. But that translatio needs to be replaced by the animation, so that the usual `transform = local_transform * animated_transform`. So effectively, local_transform approaches the identity matrix, depending on how many channels are animated.

I suppose this is for the case, no animation is used or implemented in the target application, so the model can be rendered in its initial position. So the channel animation targeting a node is not relative to the nodes' transformation, but the targeted channel needs to be reset. 

In general, if Blender gltf export is used, default usage to simple TRS transformations and do not use complex constraint based animations. There are still issues if constraints are used in subframes like putting a path in a empty node, transform the empty and let some object follow that path.

As a little side node, even if you export a gltf file from Blender and import it back into Blender, the scene is not displayed correctly. Sometimes some scene features are missing.

Static parent-child transformations work just fine.
