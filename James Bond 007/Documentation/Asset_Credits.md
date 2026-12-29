# DB5 Character Assets

| Asset | Folder | Status |
| --- | --- | --- |
| High Quality Spy Man (hughestech) | 01_Spy_Man | FBX downloaded and import verified (93 bones, 9 meshes, body color texture embedded at 2048x2048; unused spotlight image absent) |
| Tactical Soldier 02 (Dolphin Studio) | 02_Tactical_Soldier_02 | FBX downloaded and import verified (101 bones, 10 meshes, 57 embedded images, none missing) |
| Adobe Mixamo | 03_Mixamo_Animations | 27 FBX files imported successfully (including X Bot reference); each has 65 bones and one action |
| Pistol and rifle props - Weapons Sampler (akuyzer) | Weapons | FBX and GLB downloaded/extracted; both GLB and FBX variants passed import; all linked textures present |

## Use in Blender
- Bond source: 01_Spy_Man/BrettHughes.fbx. Body color is linked to the packed 2048x2048 texture. The unused missing spotlight image is not connected to a character material.
- For Bond, use Running.fbx, Descending Stairs.fbx, Shooting Pistol.fbx, and the pistol idle, walk, and run motions in Pistol_Handgun_Locomotion.
- For guards, use Rifle Walk.fbx, Rifle Aiming Idle.fbx, and Rifle Death.fbx as pose and motion references.
- Props: use the GLB files for verified packed PBR materials or the supplied FBX files.
- The soldier rig and Mixamo source rig have different bone counts. Retarget motion and check weights, scale, IK, and hand-prop placement before animation. Ragdoll requires a separate simulation.
- Files are local to the project. No third-party source assets should be published to a public GitHub repository unless the license explicitly permits it.
- See IMPORT_CHECK.json for per-file Blender import results. No film scene file has been modified.
- The third-party assets do not count as original student modeling.


