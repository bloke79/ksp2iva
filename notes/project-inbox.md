# Project inbox: IVA Redux

Briefs planned in the Claude project and approved by Matt. The runner reads this file and never edits it.

- **Approval:** an item counts as approved only once it is on `main`, because Matt merged the pull request that added it.
- **Order:** take open items from the top, before anything in `notes/runner-next.md`.
- **Ids:** each item has a fixed id (`IVA-001`, `IVA-002` and so on) that is never reused.
- **Finished or parked:** start the commit subject with the id (`IVA-001: ...`), and list the id in `notes/runner-next.md` under "Inbox done" or "Inbox parked". Carry both lists forward every run. Never repeat an id that is on either list or that already starts a commit subject on `main`.
- **Limits:** the runner's hard rules and `CLAUDE.md` still apply. If an item clashes with them, park it and say why.

## IVA-001: Document the ring support that is already on main

**Why.** Ring interiors, the hub room, ladders and spin gravity were merged on 2026-11-05 (12531d4), but the docs still describe the mod without them. Someone building an interior from the guide would not know the feature exists.

**Type.** Docs only, one chunk. No C#, no Unity, no change to any marker, key or default. Describe what the code on `main` does today.

**What to change**
1. `README.md`, "Making an interior for your part":
   - Add a `HubAddress` row to the key table. It is optional, and is only used when the interior has all three ring markers. It is the Addressables address of a hub room prefab, loaded on the pod frame. If it fails to load, only the hub is lost. Source: `CustomInterior.cs` (`JsonKeys`, `ParseDesign`) and `IVAPlugin.cs` (`StartHubLoad`, `OnHubLoaded`).
   - Add the ring and ladder markers to the list of markers IVA reads.
2. `docs/INTERIOR-GUIDE.md`:
   - Add marker rows for `IVA_RingAxis_0/1` and `IVA_RingRadius` (all three are needed, and they replace `IVA_ColAxis` in a ring) and `IVA_Ladder_<n>_0/1/Radius` (0 is the ring end, 1 is the hub end, `Radius` is optional). Source: `FreeMove.cs` (`HasRingMarkers`, `Build`, `ReadLadders`).
   - Explain in a short paragraph how a part tells IVA it is spinning: `IvaSpinRadPerSec`, `IvaSpinFrame` and `IvaSpinAngleDeg`. Source: the header comment of `RingSpin.cs`.
   - Correct the rule that says "Fixed interiors only for now; a spinning ring interior is separate work". Keep the advice not to rotate a fixed interior against its hull.
3. `STATUS.md`: under "In progress", replace the "Ring interior" line that says it is held on `iva-ring`. It was merged in 12531d4 and has not been built in Unity from `main` or flown from `main` since, as far as the repo shows.
4. `CHANGES.md`: add one bullet for ring interiors under 1.0.0. If the gate lists this file as other work in progress, leave the file alone and put the proposed bullet in `notes/runner-next.md` instead. That still counts as finished.

**Leave out.** Anything that is not in the code on `main`, including planned or prototype hub work.

**Done when**
- Every key in `JsonKeys` has a row in the README key table, and nothing in the table is missing from the code.
- Every ring and ladder marker named in the docs appears in `FreeMove.cs`.
- `git diff --stat` shows only `.md` files.
- Every setting, key and marker named in the changed docs exists in the code on `main`.

**Do not build the mod for this item.** Nothing compiled changes, and a build would replace whichever IVA build is installed for testing.

**For Matt to fly.** Nothing.

## IVA-002: Move to KSP2 Redux 26w47a

**Why.** The mod is built for 26w43b (Unity 6000.6.0f1). The current beta snapshot, 26w47a, uses Unity 6000.6.8f1. A 26w43b build has loaded and run on 26w47a, but a release should be built and checked on the version it says it supports.

**Type.** Toolchain, version references and a clean build. No new feature, no change to interiors, markers or settings, and no version bump.

**What to do**
1. Read the `Version Info:` and `Initialize engine version:` lines in the current game log. If the game has moved past 26w47a, use that version throughout. If the matching Unity editor or SDK template isn't available, park the item and name what is missing.
2. Compile `Code/*.cs` against the installed game's own assemblies as well as the SDK project, following `notes/2026-10-31-26w43b-api-diff.md`. The usual check only sees the SDK project's copy. Write the result to a new `notes/` file, and put any wrong assumption in `notes/api-corrections.md`.
3. Make a new SDK project from the matching template beside the current one. Keep the current one unchanged for going back, and update `unityProject` and `unityVersion` in `mod.config.json`. Merging this item approves the SDK tool and Unity downloading the packages that template needs, and nothing else.
4. Go through the hand fixes listed in `CLAUDE.md` under "26w43 SDK fixes". Apply only those the new template still needs, and use its real SDK package instead of the patched copy if it builds.
5. Run **IVA > Set Up Interiors** and build with the new Unity version. Check that every interior in the catalogue is in the bundle and that the shader compiles.
6. Check for a key clash: 26w46a moved the game's mute shortcuts to Numpad Divide and Numpad Multiply, which the alignment tool uses for scale. Report whether both fire in IVA and suggest a fix. Don't change the keys in this item.
7. Update the supported version in `README.md`, `CLAUDE.md`, `STATUS.md`, `BACKLOG.md` (section 5) and `mod.config.json`, and add a line to `CHANGES.md`. Leave dated notes alone.

**Don't replace the installed build.** If the installed IVA isn't a build from `main`, or hasn't been flown yet, keep the new build out of the game folder and say where it is.

**Done when**
- The build log shows the new Unity version and no errors, and the compile against the installed game is clean.
- No supported-version line in the files above still says 26w43b or 6000.6.0f1.
- `notes/runner-next.md` says how to go back to the old project.

**For Matt to fly.** One stock pod: enter IVA, look through each window view, unbuckle, open a locker, go through a hatch, leave IVA. Then a lander on the pad: unbuckle and walk.
