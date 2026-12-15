# Format Layer: Blender to Motor (glTF 2.0)

To export **independent clips for motor**, give each movement a named Blender
Action, stash the finished Actions and restore the object's intended local
transform. **No Action needs to be active at export.** Motor decides which
clips play, how fast they run and how they mix.

This workflow uses rigid objects, without bones or skinning. It was tested
with Blender 5.1.1, glTF exporter 5.1.19 and motor's `cgltf` importer.

[Export checklist](#export-checklist) · [Clips in Blender](#authoring-independent-clips) · [Playback in motor](#playing-clips-in-motor) · [Extras](#motor-extras) · [Troubleshooting](#troubleshooting)

## Export checklist

Choose **File > Export > glTF 2.0**. Start with **glTF Separate** so you can
inspect the JSON. Keep the `.gltf`, its referenced `.bin` and any external
textures together under the same relative paths in motor's IO database.
The importer also registers `.glb`.

| Blender setting | Recommended value | Why |
| --- | --- | --- |
| Animation > Animation Mode | **On**, **Actions** | Export the object's active and stashed Actions. **Active actions merged** produces a single animation instead. |
| Animation > Bake & Merge > Merge Animation | **No Merge** | Keep the example's three Actions separate. For a shared Action spanning multiple objects, use **Actions** to group its slots by Action. |
| Animation > Rest & Ranges > Use Current Frame as Object Rest Transformations | **Off** | Blender uses frame 0 instead of the current playhead position. Check the pose at frame 0. |
| Animation > Sampling Animations | **On**, Sampling Rate **1** | Sample every frame. A full turn needs intermediate orientations. |
| Animation > Optimize Animations > Optimize Animation Size | **On** | Constant channels can be reduced to their endpoints. Disable temporarily to inspect every sample. |
| Custom Properties | **On** for [motor extras](#motor-extras) | Not required for ordinary transform keys. |
| Cameras / Punctual Lights | As needed | Include cameras and Sun or Point lights. The importer does not support spotlights. |

With **Selected Objects** or a collection filter, include all animated targets,
parents, cameras, lights and shot markers needed by the scene.

## Authoring independent clips

1. Set the object's local translation, rotation and scale to the pose you want
   when no clip contributes. For the teapot the scale is `(0.3, 0.3, 0.3)`.
2. In **Dope Sheet > Action Editor**, create and name an Action. Key the
   properties it should control. Each clip can start at frame 0.
3. Choose **Stash Action**. An empty Action Editor is expected. Blender keeps
   the Action linked to the object on a muted NLA track. Leave the track muted
   and the strip itself unmuted. Use one strip per track for this workflow.
4. Restore the base pose, choose **New** and repeat for each movement.
   Create a new Action for a new clip, not another slot in the same Action.
5. Check the object's local transform at frame 0 before exporting. You can
   leave an Action active if that frame gives you the intended base pose.
   Otherwise, stash it and restore the base pose. Stashing alone does not
   reset the transform.

**Stash** keeps a clip available without playing it in the NLA stack.
**Push Down** puts it on a regular NLA track that can affect playback.
To edit a stashed clip, select its strip in the NLA Editor, enter Tweak Mode
with `Tab`, then leave Tweak Mode before exporting. See Blender's
[Action Editor](https://docs.blender.org/manual/en/5.1/editors/dope_sheet/modes/action.html)
and [glTF export guide](https://docs.blender.org/manual/en/5.1/addons/import_export/scene_gltf2.html).

### Example: one satellite, three clips

| Action | Keyed property | What motor should play |
| --- | --- | --- |
| `satellite.appear` | Uniform scale from 0 to 0.3 | Grow once on arrival. |
| `satellite.rotate` | Local Z rotation from 0 to 360 degrees in Blender | Repeat while visible. |
| `satellite.disappear` | Uniform scale from 0.3 to 0.0001 | Shrink once before detaching. See [zero scale](#zero-scale-and-missing-rotation). |

Leaving `satellite.appear` active also exported all three clips in this
example, but the node's base scale was **zero** at frame 0. With all three
stashed and the base scale restored, the exported node scale was **0.3**.

### Two clips on the same object

In `motor_suites/techniques/working/03_wire_animation/scene.gltf`,
`mids.animation.a` animates three nodes and `mids.animation.b` also rotates
`mids.head`. In `animations[]`, both clips reference the same head node via
`channels[].target.node` and use the path `rotation`. Different axes do not
create separate glTF channel paths.

## Transformation

A glTF transform channel **replaces one local component**. It is not a delta
to multiply onto the original transform. For example, a rotation track replaces
the node's rotation and keeps its rest translation and scale. The parent's
transform still applies.

Motor initializes each clip's TRS composer from the target node's local
translation, rotation and scale. The mixer receives complete local poses.
Do not apply the original local transform a second time. Additive mixing
is a separate choice made with `motor.mix_mode`.

**Do I need a rest Action?** No. Motor reads the rest pose from the glTF
node, not from a specially named clip. A rest Action can be an authoring aid,
but an active or stashed one can export as another weighted clip. Keep it
out of the export unless you intend to play it.

## Playing clips in motor

Find the clip by name in `scene_item::animations` for the imported asset.
One `animation_clip_node` supplies time to all tracks in an animation and
its weight to the affected objects' mixers.

- **Weight:** The importer initializes every clip weight to `1.0`. For
  exclusive playback, set the desired clip to `1.0` and the others to `0.0`
  before the first graph update. Setting the time alone does not select a clip.
- **Time:** By default clips follow the imported start node's clock. Use
  `connect_time_is()` to drive a clip from another source. If that source
  is a wire node, schedule it before the clip. See [Wire System](Wire-System).
- **Normalized time:** On versions with `set_input_mode_sec_is()`, set
  `input_mode::normalized` on the float input to map `0..1` to the clip's
  first and last key times. Otherwise supply seconds. The millisecond input
  is not normalized.

For example, one `0..1` ramp over one second plays the entire 5.04-second
rotation in one second. Repeat the ramp for each revolution. The clip maps
the time; the application or a `trigger_filter_node` controls repetition.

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

Set clip properties on the **Action datablock**, not the animated object,
orbit Empty or NLA strip. Verify them in `animations[].extras`.

- `outer.ring.kick` in the planet demo uses `"motor.mix_mode": "additive"`.
  The application still supplies the trigger, clip time and weight.
- `"motor.play_mode": "loop"` is **not implemented**. It does not loop
  an orbit. Drive the clip's time input with a repeating signal instead.

## Troubleshooting

### Zero scale and missing rotation

**Workaround:** End `satellite.disappear` at **`(0.0001, 0.0001, 0.0001)`**
instead of zero, then hide or detach the object in motor. Only the last
scale key of the disappearing clip needs to change. No extra rest Action
or scale key in `satellite.rotate` is needed.

**Symptom:** The teapot rotates in Blender, but `satellite.rotate` does
nothing in motor. The exported channel contains two identical quaternion
samples with `STEP` interpolation.

In the Blender 5.1.1 test, the exporter sampled the Actions in name order.
`satellite.disappear` ended at scale `(0, 0, 0)`. The next Action,
`satellite.rotate`, keyed only rotation, so the scale stayed at zero. At frame
60 Blender's Z angle was about 179 degrees, but the sampled matrix had no
orientation left to extract. Turning off optimization produced 122 identical
quaternions instead of two. It did not recover the turn.

| Sampling order (without the `satellite.` prefix) | Final scale of `disappear` | Rotation exported |
| --- | --- | --- |
| `appear -> disappear -> rotate` | `0` | 2 identical samples (`STEP`) |
| `appear -> b_rotate -> disappear` | `0` | 122 samples, full turn (`LINEAR`) |
| `appear -> disappear -> rotate` | `0.0001` or `0.00001` | 122 samples, full turn (`LINEAR`) |

Renaming the Action only changes which clip gets sampled first. It is not
a reliable fix. Changing the active Action affected the node's base pose,
but did not fix the missing rotation. If the end scale must be exactly zero,
key the intended scale `(0.3, 0.3, 0.3)` at frame 0 of `satellite.rotate`.
This adds a scale channel to the rotation clip.

See [motor #193](https://github.com/aconstlink/motor/issues/193) for the
reproduction and [glTF-Blender-IO #1047](https://github.com/KhronosGroup/glTF-Blender-IO/issues/1047)
for the upstream discussion of [Action order](https://github.com/KhronosGroup/glTF-Blender-IO/issues/1047#issuecomment-730736257).
Blender's [pose reset between Actions](https://github.com/KhronosGroup/glTF-Blender-IO/pull/1737)
applies to bones, not to the rigid object in this example.

### Inspect the export before debugging the graph

1. **Missing clip:** Check the exported objects, Action names and NLA strips.
   In `animations[]`, follow the channel's `target.node` to `nodes[]` and
   check `target.path` (`translation`, `rotation` or `scale`).
2. **Unexpected pose:** Check the node's base transform and the clip weights.
   For a full turn, the endpoints can represent the same orientation. Inspect
   a sample near the middle, not just the first and last.
3. **Unexpected timing:** Follow `channel.sampler` to the animation's
   `samplers[]`. Its `input` and `output` index the file's `accessors[]`.
   Inspect the time range in seconds, sample counts and interpolation.
   The JSON describes the accessors; the actual samples are in the buffer.
4. **Missing or different motion:** Prefer sampled `LINEAR` transform tracks.
   The current importer expects one output per input and skips glTF
   `CUBICSPLINE` tracks with tangent data. It does not implement `STEP` as
   a hold between keys. For constraints such as Follow Path on a transformed
   Empty, check the exported transforms at intermediate frames as well.
