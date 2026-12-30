# W MagDrop L4N · Installation

**Right-click shoves need the matching VPK.** If the Workshop copy is older, exit the game, disable it and use the full package below. With a matching VPK installed, update only the DLL.

**You need Windows x86 L4N with plugin support, WMagDrop.dll and the Workshop VPK.** Existing subscribers also need to install the DLL separately. Steam updates the VPK only. Replace the DLL manually when a new version is released.

## Install with Steam Workshop

![Copy WMagDrop.dll into bin/neko/plugins in the game folder](../images/WMD-install-EN.gif)

1. Exit the game. Check that L4N is installed. Disable older W MagDrop cores and test packs such as `wmagdrop_shell_test.vpk`. Keep your weapon mods enabled. Back up any files you plan to replace outside the game folder.
2. Subscribe to [W MagDrop](https://steamcommunity.com/sharedfiles/filedetails/?id=3865016218) and wait for Steam to finish downloading it. Click [Download latest DLL](https://github.com/BOoOB33/WMagDrop/releases/latest/download/WMagDrop-L4N-DLL.zip) and extract `WMagDrop-L4N-DLL.zip`.
3. In your Steam Library, right-click **Left 4 Dead 2 → Manage → Browse local files**. Look for `left4dead2.exe` in the folder that opens.
4. Copy the extracted **bin** folder here and merge it with the existing **bin** folder. Keep your other plugins. Check that the DLL is in `plugins` as shown below. Keep both the ZIP and the DLL out of `addons`.
5. Launch the game and enable **WMagDrop | L4N Local** under **Add-ons**. Have the host start a local campaign. Reload a stock M16 and look down, then watch a bot reload.

```text
Left 4 Dead 2/
├─ left4dead2.exe
└─ bin/neko/plugins/WMagDrop.dll
```

**Offline option**　With L4N installed, extract [WMagDrop-L4N.zip](https://github.com/BOoOB33/WMagDrop/releases/latest/download/WMagDrop-L4N.zip) and merge both `bin` and `left4dead2` into the same game folder. This installs the DLL and `left4dead2/addons/wmagdrop_l4n.vpk` together. Use only one VPK, either the Workshop copy or the offline copy.

## Who needs it in multiplayer?

- The host must enable this version of the VPK to send reload and shove signals. Installing the files only on a joining player’s PC cannot start the effect.
- The host and anyone who wants to see drops should install all three components locally. You see drops from yourself, teammates and bots using your own weapon mods. For the same reload, you might see a custom M4 magazine while another player sees a stock M16 magazine.
- Players who do not want the effect can play without installing anything. Their weapons still reload and play their own animations and sounds.

## Missing drops?

**Even a stock M16 drops nothing.** Check the host’s VPK first, then the DLL path on your PC. Look out for an extra `bin` folder. Players do not need SourceMod, key bindings, a VPK scanner or the model projects.

**Only some weapons drop magazines.** The plugin checks the first-person viewmodel loaded on your PC. A texture-only replacement using the stock model keeps stock timing. A reanimated weapon needs a supported event in the playing reload sequence. Authors can retain the old magazine on a tactical reload and drop one only when empty. The four stock shotguns load individual shells and have no default drop. The stock grenade launcher ejects one casing. The M60 needs a separate mod that enables reloading.

**A custom part is missing.** Complete local custom models take priority. One custom magazine can serve both a partial and an empty reload. Regular guns can use the built-in magazine for their slot, and the grenade launcher has a built-in casing. Missing custom casings or speedloaders, including those without matching collision files, are skipped individually.

## Physics and test coverage

Motion and rotation are interpolated between physics steps. When the game reports a bullet impact, the plugin checks the path against the local drop’s oriented model bounds. A hit wakes the object and makes it hop and spin. Edge hits are approximate and results can differ by client.

Each PC simulates its own drops. Magazines tumble, bounce, stack and rest on nearby dropped weapons. Walking through drops leaves them alone. Look down at a nearby magazine and right-click to shove it. Drops cannot be picked up and provide no ammunition. Each stays for about 13 seconds and fades for 2 seconds. At the limit of 64, the oldest drop is removed first.

Shove physics in 1.2.2 passed offline tests with 19 models. In-game comparison is pending.

Local tests of 1.2.0 on Tum Main Files covered SG552 stacking and fading, M16 and AWP drops, eight MOJAVE casings plus one speedloader, simultaneous grenade launcher and bot AK reloads, and missing parts. Remote sequence numbers were simulated on one PC. Two-PC sessions, dedicated servers and map transitions remain unverified. Trajectories can differ. Random or unusually named sequences, different ammo counts and different weapon attachment points can cause skips or timing and position mismatches. Moving doors, lifts, some props and water are only partially supported.

**To disable the plugin**, exit the game, move its DLL out of the plugin folder and unsubscribe or remove the offline VPK. Leave L4N and other plugins in place.
