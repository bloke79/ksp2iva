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
4. `CHANGES.md`: add one bullet for ring interiors under 1.0.0. **Matt's PC had an uncommitted edit to this file on 24 December.** If the gate lists it as other work in progress, leave the file alone and put the proposed bullet in `notes/runner-next.md` instead. That still counts as finished.

**Leave out.** The turning hub drum, `[Movement] HubDrumSpin` and floating from the hub into a tunnel. They are on the local branch `iva-ring-hubsplit`, not on `main`.

**Done when**
- Every key in `JsonKeys` has a row in the README key table, and nothing in the table is missing from the code.
- Every ring and ladder marker named in the docs appears in `FreeMove.cs`.
- `git diff --stat` shows only `.md` files.
- `HubDrumSpin` appears nowhere in the changed docs.

**Do not run `build-mod.ps1` for this item.** Nothing compiled changes, and a build from `main` writes to `mods\__Testing\IVA`, the same folder that holds the hub test build when it is installed for the Space Parts playtests.

**For Matt to fly.** Nothing.
