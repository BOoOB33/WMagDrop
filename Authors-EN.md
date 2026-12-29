# W MagDrop L4N 1.2.0 · Weapon mod guide

**For a built-in magazine, step 1 is enough.** Steps 2 and 3 are for custom magazines, casings and speedloaders. Players still need L4N, the matching DLL and the VPK. The host must enable this version of the VPK.

## 1　Add events to your viewmodel QC and compile the viewmodel first

Find the reload `$sequence` that plays in game, such as `reload_layer`. Put the events inside its braces alongside the existing events. Choose the example that fits your animation. **20, 26 and 35 are example frame numbers.** Use the frame where the magazine or casing comes free. `8100` identifies a silent marker and is the same across weapon slots.

Recompile the viewmodel with NekoMDL and put the output back in `models/v_models` in your weapon mod. Skip this step if the compiled MDL already contains the events. You do not need an extra QCI or a manual VPK scan.

### Partial and empty reloads

Drop a magazine on frame 20 if rounds remain, or on frame 26 if empty. Put both lines in a shared sequence. With separate sequences, put the second line in the actual empty reload, such as `reload_empty_layer`.

```qc
{ event 8100 20 "WMD.mag 1" }
{ event 8100 26 "WMD.mag_empty 1" }
```

For a tactical reload that retains the old magazine, keep only the second line. To use the weapon’s original impact sound instead, a regular magazine-fed gun can use just this line. A shared sequence triggers it in both states.

```qc
{ event 5004 20 "weapon.ImpactHard" }
```

If the same sequence has a silent magazine marker, the marker controls the state and timing of the drop. This prevents duplicates. The weapon still plays the `5004` sound. Remove that sound event if you want a silent drop.

### Dual pistols

Use two distinct frames per state. The earlier event drops the right-hand magazine, the later one the left. Duplicate events for the same state on the same frame merge.

```qc
{ event 8100 15 "WMD.mag 1" }
{ event 8100 18 "WMD.mag 1" }
{ event 8100 20 "WMD.mag_empty 1" }
{ event 8100 23 "WMD.mag_empty 1" }
```

### Revolver casings and speedloaders

For six silent casings followed by one silent speedloader, use these lines in the empty reload. Omit the second line for casings alone.

```qc
{ event 8100 26 "WMD.Shells 6" }
{ event 8100 35 "WMD.Loader" }
```

Set the count to 1–8 in one event. Only the earliest matching casing event is used. Without a count, a revolver ejects one casing on a partial reload or six when empty. The legacy `WMD.Empty N` marker still overrides the empty count. To drop a speedloader only when empty, put its event in a separate empty reload sequence.

For silent casings and a speedloader with the original sound, use this pair. If both `WMD.Loader` and `5004` are present, one speedloader drops at the `WMD.Loader` frame and the sound plays at the `5004` frame.

```qc
{ event 8100 26 "WMD.Shells 8" }
{ event 5004 35 "weapon.ImpactHard" }
```

### Grenade launcher

The default is one spent casing per reload. For more, specify a count such as `WMD.Shells 3`. On a modded grenade launcher, `5004` alone plays sound only.

```qc
{ event 8100 26 "WMD.Shells" }
```

## 2　Bind custom drops

Extract the complete `模型工程` folder outside your weapon mod. Keep the 20 slot folders and their shared `工具` folder together. Choose the stock weapon being replaced. For example, use `8108 M16` for an M16 replacement or `8101 马格南` for a revolver replacing the Magnum.

Open **1 源文件** in that slot. Match the original SMD’s scale, origin and orientation. Bind both the visible mesh and collision hull to `root`. Put these SMDs beside the QC. Keep the idle animation in `SMD` and the project files in `QCIs`.

| Part | Visible mesh | Collision hull |
| --- | --- | --- |
| Regular magazine | Keep the original `w_….smd` name | Keep the original `w_…_hull.smd` name |
| Dual pistols, left | `w_pistol_a_dual_l.smd` | `w_pistol_a_dual_l_hull.smd` |
| Empty magazine | `empty.smd` | `empty_hull.smd` |
| Dual pistols, empty left | `empty_l.smd` | `empty_l_hull.smd` |
| Spent casing | `shell.smd` | `shell_hull.smd` |
| Speedloader | `loader.smd` | `loader_hull.smd` |

A single custom magazine serves both states. For two designs, replace the regular template and add the empty pair. Adding only a casing or speedloader excludes untouched magazine templates from the build. Regular weapons can fall back to the built-in magazine for their slot. The four shotgun slots need custom parts. The grenade launcher has a built-in casing. Supply separate casings and speedloaders for other weapons. Missing parts are skipped individually. Previously bound MOJAVE casings and speedloaders still work.

## 3　Compile and merge the output into your mod

1. Install Python 3.10 or newer and NekoMDL. The preferred compiler path is `Left 4 Dead 2/nekomdl-v2.3.0/nekomdl.exe`. If detection fails, set the `L4D2_GAME` environment variable to the folder containing `left4dead2.exe`.
2. Double-click **2 自动编译.cmd** inside your slot. Select the weapon mod folder containing `models` or click **选择 V 模型 MDL** to choose the compiled viewmodel, such as `v_rifle.mdl` for the M16. You can also drag one folder or compiled MDL onto the script. QC, SMD and VPK files are not accepted.
3. The tool reads material paths from the viewmodel and uses them in a temporary build QC. It leaves your source QC unchanged and does not copy textures. To specify paths manually, edit `$cdmaterials` in the magazine QC first, launch the script, cancel the picker, then type `Y` and press Enter.
4. Find **成品/models** in your slot folder. Previous builds move to `备份`. Merge `成品/models` into your weapon mod root and keep the required materials in your mod. Check the layout below. Each drop needs matching `.mdl`, `.vvd`, `.dx90.vtx` and `.phy` files.
5. Move obsolete drop files for this slot out of your mod. Pack the weapon VPK as usual. The compiler produces a folder, so packaging remains a separate step.

```text
Weapon mod/
├─ models/v_models/
├─ models/wmagdrop_custom/
└─ materials/
```

**Multiplayer tip**　The host uses the actual sequence number. Other viewers match local sequence names and ammo state. Prefer `reload`, `reload_empty` and their `_layer` variants. For per-round revolver animations, use consecutive `reload1` through `reloadN` names with matching casing counts. Unusual names, random sequences or mismatched ammo counts can cause skips or timing differences. Remote sequence numbers were simulated on one PC. Live two-PC sessions and dedicated servers remain unverified.
