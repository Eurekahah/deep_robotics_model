# AS2-W X + Piper X, head-mount variant (`AS2W_PiperX_HeadMount`)

Copy of `../AS2W_PiperX/` with exactly one geometric change: the Piper X base is
moved from the middle of the AS2-W body to just above the front sensor hood
(the "head"). The original `AS2W_PiperX` asset is left untouched.

## Contents

| Path | What |
|---|---|
| `urdf/AS2W_PiperX_HeadMount.urdf` | Composed URDF, 28 links / 27 joints / 54 mesh references |
| `urdf/meshes/` | Same 27 STL meshes as the original asset |

No USD is committed. `AS2W_PIPERX_HEADMOUNT_CFG` generates it on first load into
`usd/` next to this file.

## Mount change

```
base_to_arm (fixed)
  parent base_link -> child arm_base_link
  xyz = (0.20, 0, 0.145)   rpy = (0, 0, 0)
```

The original mount was `xyz = (0, 0, 0.0798)`. All link names, joint names,
axes, limits, inertials and meshes are unchanged, so the control/teleop/RL code
can address this robot with the same body and joint convention.

### Why 0.20 / 0.145

Downward ray casts on `base_link.STL` (5 mm grid) give the front hood profile:

| Quantity | Value |
|---|---|
| Head apex | z = 0.1326 m at x ~= 0.20 m |
| Head height under the new plate footprint | z = 0.1140..0.1326 m |
| New Piper X plate footprint | x in [0.1415, 0.24], y in [-0.04, 0.04] |
| Plate bottom -> head apex clearance | **12.4 mm** |
| Original plate footprint | x in [-0.0585, 0.04], y in [-0.04, 0.04] |

The plate is deliberately kept parallel to the body (`rpy = 0`) and 12.4 mm
above the head apex. This leaves room for the top skin of the aluminum bracket
without raising the arm more than necessary.

### Bracket not modeled yet

The real robot uses an aluminum bracket bolted to the six holes on the flat
middle deck and cantilevered forward to the head. This asset does **not** model
that bracket geometry: `base_to_arm` is still a rigid fixed joint. For rigid-body
dynamics this is equivalent to an infinitely stiff bracket; it does not reproduce
the bracket compliance / arm-tip vibration. See the parent docs for the
compliant-mount options if that is needed later.

## Numbers

| Quantity | Value |
|---|---|
| Total mass | 27.561 kg (unchanged) |
| Zero-pose CoM (base frame) | (0.0240, -0.0003, -0.0830) m |
| Original zero-pose CoM | (0.013, 0.000, -0.087) m |
| Zero-pose bbox | x [-0.298, 0.476], y +-0.246, z [-0.510, 0.442] m |
| `arm_base_link` (zero pose) | (0.200, 0, 0.145) m |
| Elbow `arm_link3` (zero pose) | (-0.082, 0, 0.307) m |
| `gripper_base` (zero pose) | (0.298, 0, 0.362) m |
| Finger tip `gripper_link1` (zero pose) | (0.432, 0, 0.374) m |

The 1.56 kg arm moving 0.20 m forward shifts the whole-body CoM forward by about
11 mm and up by about 4 mm; the standing pose is otherwise unchanged.

## Render check

```powershell
python scripts/tools/render_as2w_piperx_headmount_views.py
```

Outputs:

* `docs/imgs/as2w_piperx_headmount_views.png` - four orthographic views, zero and ready poses.
* `docs/imgs/as2w_piperx_headmount_side_detail.png` - close-up of the head/mount gap.
* `docs/imgs/as2w_piperx_headmount_profile.png` - measured `base_link` top profile with both plate footprints.

## Task namespace

The original task family stays `AS2W-PiperX`. This variant is registered
separately in
`source/rl_training/rl_training/tasks/manager_based/locomotion/velocity/config/wheeled/as2w_piperx_headmount/`:

* `History-Adaptation-AS2W-PiperX-HeadMount-v0`
* `History-Adaptation-AS2W-PiperX-HeadMount-play-v0`
* `Visualize-AS2W-PiperX-HeadMount-v0`

The 6-DOF passive bracket compliance is a separate asset and task family,
`AS2W_PiperX_HeadMount_Flex`, so the rigid version stays a clean control group.
