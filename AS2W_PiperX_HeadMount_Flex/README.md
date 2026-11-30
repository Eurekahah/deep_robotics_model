# AS2-W X + Piper X, compliant head-mount variant (`AS2W_PiperX_HeadMount_Flex`)

Copy of `../AS2W_PiperX_HeadMount/` with a lumped 6-DOF passive compliance joint
inserted between the six-bolt center deck and the aluminum bracket. The rigid
head-mount asset and the original `../AS2W_PiperX/` asset are untouched.

## Contents

| Path | What |
|---|---|
| `urdf/AS2W_PiperX_HeadMount_Flex.urdf` | Composed URDF, 35 links / 34 joints (24 actuated + 6 passive + 4 fixed) |
| `urdf/meshes/` | Same 27 STL meshes as the original asset |
| `usd/` | Local conversion cache, not committed; regenerate on the target machine |

`AS2W_PIPERX_HEADMOUNT_FLEX_CFG` converts the URDF on first load. Do not copy the
`usd/` directory between Windows and Linux: it caches absolute asset paths.

## Structure

```
base_link
  -> bracket_joint_x / y / z          (prismatic, passive)
  -> bracket_joint_roll / pitch / yaw (revolute, passive)
  -> bracket_link                     (rigid aluminum L-bracket)
  -> bracket_arm_fixed                (fixed, 0.20 0 0.0652)
  -> arm_base_link                    (Piper X base)
```

* All six passive joints are lumped at the six-bolt deck mount,
  `xyz = (0, 0, 0.0798)` in `base_link`.
* `bracket_link` is a rigid L bracket: a 30 x 60 x 69 mm riser plus a
  210 x 60 x 8 mm top plate. The long top plate is what cantilevers to the head
  and what the compliance is meant to represent.
* The arm base stays at `(0.20, 0, 0.145)`, identical to the rigid head-mount
  variant, so the two variants differ only by the compliant connection.
* URDF has no native D6 joint, so the six DOFs are serialized as three
  prismatic joints followed by three revolute joints. The order introduces a
  small cross-coupling for large rotations; with the +/-0.035 rad range it is
  negligible.

## Passive parameters (placeholders)

| Joint | Stiffness | Damping | Range |
|---|---|---|---|
| `bracket_joint_x` / `_y` | 150000 N/m | 200 N/(m/s) | +/-4 mm |
| `bracket_joint_z` | 200000 N/m | 300 N/(m/s) | +/-4 mm |
| `bracket_joint_roll` / `_pitch` | 1800 Nm/rad | 25 Nm/(rad/s) | +/-0.035 rad |
| `bracket_joint_yaw` | 900 Nm/rad | 12 Nm/(rad/s) | +/-0.035 rad |

These values are engineering placeholders, not measurements. They are mirrored
in `AS2W_PIPERX_HEADMOUNT_FLEX_PASSIVE_STIFFNESS` /
`AS2W_PIPERX_HEADMOUNT_FLEX_PASSIVE_DAMPING` and written into PhysX explicitly
when the articulation is created. Replace them after a bench stiffness/damping
identification of the real aluminum bracket.

## Geometry check

Measured against `base_link.STL` with downward ray casts:

| Quantity | Value |
|---|---|
| Bracket top plate | z = 0.137..0.145 m, x = -0.005..0.205 m |
| Head apex | z = 0.13266 m at x ~= 0.199 m |
| Top plate underside -> head apex | **4.3 mm** |
| JT128 lidar top | z = 0.1242 m -> 12.8 mm below the plate |
| Deck surface under the riser | z = 0.0760 m |
| Six-bolt mount plane | z = 0.0798 m |

The 4.3 mm apex clearance is intentionally tight, but it is tight enough that a
3 mm plate tolerance or a few millimetres of arm-load deflection can close it.
Options if that is unacceptable: thin the plate locally over the apex, add an
underside relief pocket, or raise the plate (which also raises the arm base and
breaks the direct comparison with the rigid variant).

The plate covers x = 0.156..0.205 m of the JT128 footprint, so it shades the rear
sector of the lidar. That is a sensing consideration, not a collision.

## Training task

Registered in
`source/rl_training/rl_training/tasks/manager_based/locomotion/velocity/config/wheeled/as2w_piperx_headmount_flex/`:

* `History-Adaptation-AS2W-PiperX-HeadMount-Flex-v0`
* `History-Adaptation-AS2W-PiperX-HeadMount-Flex-play-v0`
* `Visualize-AS2W-PiperX-HeadMount-Flex-v0`

Actor/critic isolation:

* The six passive joints are excluded from the actor policy input, from the
  history encoder input, and from the action space (action stays 16-D).
* They are included in the critic by default. Switch with
  `INCLUDE_COMPLIANT_IN_CRITIC` in `.../as2w_piperx_headmount_flex/profile.py`.
* `privileged_env_params_v4(..., excluded_joint_regex=r"^bracket_joint_.*")`
  keeps the privileged vector at 54 dimensions despite the extra passive joints.

Checkpoint dimensions verified with a 1-env smoke run:

| Item | Value |
|---|---|
| Sim DOF | 30 (24 actuated + 6 passive) |
| Action | 16 |
| Policy observation | 83 |
| History | 70 x 10 |
| Privileged | 54 |
| Critic (`INCLUDE_COMPLIANT_IN_CRITIC=True`) | 152 = 98 + 54 |
| Critic (`False`) | 140 = 86 + 54 |

## Render check

```powershell
python scripts/tools/render_as2w_piperx_headmount_views.py --variant flex
```

Outputs:

* `docs/imgs/as2w_piperx_headmount_flex_views.png`
* `docs/imgs/as2w_piperx_headmount_flex_side_detail.png`
* `docs/imgs/as2w_piperx_headmount_flex_profile.png`

## Open items

* Bench-measure the real bracket stiffness and damping, then replace the
  placeholders and re-train.
* Optionally randomize stiffness/damping over a plausible range for sim2real.
* Compare `INCLUDE_COMPLIANT_IN_CRITIC=True/False` as an ablation.
* Export the deploy policy and compare rigid vs. compliant sim2sim behaviour.
