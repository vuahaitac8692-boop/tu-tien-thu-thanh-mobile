# Tu Tiên Thủ Thành – 3D Asset Pipeline

## Runtime
The client uses Three.js r161 and `GLTFLoader` to load same-origin glTF 2.0 binary files.
Do not embed meshes or textures as base64 in `index.html`.

## Required files
- `models/characters/hero-xianxia.glb` – anime xianxia player character, humanoid rig, clips: Idle, Walk/Run, Attack, Skill, Hit, Death.
- `models/characters/enemy-basic.glb` – regular enemy, clips: Idle, Walk, Attack, Hit, Death.
- `models/characters/boss-demon.glb` – boss, clips: Idle, Walk, Attack, Skill, Hit, Death.

## Environment assets (next integration pass)
- `models/environment/bridge.glb`
- `models/environment/pagoda.glb`
- `models/environment/cherry-tree.glb`
- `models/environment/fortress-crystal.glb`

## Asset acceptance checklist
1. Stylized anime proportions and consistent art direction.
2. GLB exports with embedded textures, correct forward/up axis, origin near feet.
3. Humanoid rig uses a consistent skeleton or retargetable bone naming.
4. Keep textures at 2K for hero/boss, 1K for common enemies/props; use KTX2 only after testing.
5. Keep each model reasonably optimized for mobile; use LODs for repeated enemies.
6. Verify commercial-use license for each downloaded model and store its license/URL in `licenses/ASSET_CREDITS.md`.
7. Do not commit models whose license forbids redistribution in a public game repository.

## Compression
Use glTF Transform / Blender export to optimize GLB. If a file uses Draco or KTX2, add the matching decoder/transcoder and configure the matching loader. Current loader intentionally supports ordinary GLB first to avoid deployment breakage.

## Fallback behavior
Until a GLB is installed, the existing procedural model remains visible. A missing asset never blocks login, shop, D1, or combat logic.


## Monster models added
Added 12 animated GLB monster models from vinish.dev, licensed under CC BY 4.0.
See `licenses/MONSTERS_LICENSE.txt` and `licenses/MONSTERS_CREDITS.txt`.
The current runtime uses:
- `models/characters/enemy-basic.glb` (copy of `models/enemies/werewolf.glb`)
- `models/characters/boss-demon.glb` (copy of `models/enemies/horned-demon.glb`)
All 12 original models and preview images are retained in `models/enemies/`.
The hero model is not included in this monster pack, so the existing hero fallback remains.
