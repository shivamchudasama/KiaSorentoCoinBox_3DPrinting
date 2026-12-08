# CLAUDE.md

## Routine

After a **significant change** — one that makes something in this file wrong or incomplete (files added/renamed/reorganized, a new convention adopted, git/LFS setup changed) — say which section is affected and ask:

> Would you like to modify `CLAUDE.md` accordingly?

Do not ask on turns that change nothing here (questions, inspection, small edits that fit existing conventions). Keep this file lean — only what's needed to understand the repo.

## Repository nature

3D-printable coin + mechanical-key holder for a Kia Sorento. The source is a downloaded SolidWorks 2024 STEP export (no native CAD file). It holds two solids: the **tray** (larger) and the **lid**. They are hinged along X, with the axis at Y 26.42, Z −20.04 mm.

The original hinge needs two Ø2.41 mm metal rods. `make_rodless_hinge.py` (CadQuery) fills those bores and generates three rod-free variants:
- **keyed:** flatted lid pins drop into slotted knuckles at 45° open.
- **snap:** round pins in C-sockets.
- **print_in_place:** cone pins, printed assembled with the lid open 90°.

All variants also get the lid's underside pocket (67 × 39 × 3.7 mm) filled in, which the script calls `shrink_pocket`. Only a strip at the hinge edge stays open, because the tray's back wall swings through it. The fill has a 45° rear face so it prints without support. `POCKET_FILL_Z` sets where the fill starts.

The tray's four coin slots are straight bores, leaning 8° in X, with flat floors at Y 0 and the rim at Y 22.86. The originals were sized for US coins (Ø24.86 / 21.82 / 18.52 / 19.66 mm, −X to +X). `resize_slots` re-bores them for Indian coins at `SLOT_D` = 28 / 24.2 / 23 / 26 mm and keeps the lean. Each slot's edges on the `SLOT_KEEP` sides stay in place, and `SLOT_DZ` then shifts slot 2 by 0.8 mm toward the back. What's left of the old bore and its rim round is filled first, and the rim gets an even 0.8 mm chamfer. Each bore opens into the tray cavity, so `slot_horns` adds `SLOT_HORN_T` (2 mm) walls with rounded tips either side of the opening until the bore is walled round `SLOT_WRAP` (240°), leaving an opening of 0.85 × Ø. It also makes the slot floor level all the way to the opening. Any face of the added solid that is coplanar with the tray makes OCC drop the fuse silently, so the floor fill is raised 0.3 mm into the bore. The old slots are measured from horizontal CAD sections. Tessellation is useless for this: OCC meshes the B-spline slot walls with vertices only at their ends. The wall check casts rays from each slot axis and ignores the pointed tips where a slot opens into the tray cavity.

The lid's flat top (plane at Y 29.85, 163 × 42 mm) comes in three styles (`STYLES`):
- **grain** (Voronoi pebbles) and **stitched** (grain + a dashed stitch line 3 mm inside the edge) are a leather texture. It is applied to the mesh only, so the STLs and GLBs carry it and the STEP stays smooth. A 2 mm border stays flat because the lid is only 1.07 mm thick at its front edge. Parameters: the `TEX_*` / `STITCH_*` constants.
- **logo** is a plain top with `Original/KiaLogo.stl` engraved. That STL is a flat extrusion; its mid-height section is mirrored left-right (it reads backwards from its +Z, `LOGO_MIRROR`), scaled to `LOGO_W` (60 mm), and cut `LOGO_DEPTH` (0.6 mm) into the CAD lid. The cut lands where the lid is 6.9 mm solid. It is centred on the top and reads from the front with the hinge behind (logo +Y → lid −Z). The cut lid is meshed like any part; the assembly STEP still holds the smooth lid.

All styles are cut in only, never raised, so hinge clearances are unaffected. The leather preview PNG draws the leather rows with +Z up, i.e. seen from below (mirrored); the logo row is drawn as read from above.

Every geometric check the script makes prints PASS/FAIL. All fit dimensions are constants at the top of the script.

- The STEP is in **inches**; CadQuery imports it in mm.
- Run the script with the PowerShell `python`, which has cadquery, trimesh and matplotlib. Do not pass `-I`, because it hides the user site-packages. The Bash shell's python has no cadquery.
- Don't call `.clean()` on booleans with the imported tray: it makes the solid invalid.

## Layout

- `Original/coin.STEP` — original model; never modified.
- `Original/KiaLogo.stl` — Kia logo outline (20.1 × 5.0 × 0.6 mm extrusion) for the `logo` style.
- `make_rodless_hinge.py` — generator + checks. `python make_rodless_hinge.py [keyed|snap|print_in_place|coupon ...]`; with no argument it builds the three variants but not `coupon`.
- `CoinBox/<variant>/` — generated output (`<style>` is `grain`, `stitched` or `logo`):
  - `coin_<variant>.step` — both bodies, smooth.
  - STLs — keyed/snap: `coin_<variant>_tray.stl` + `coin_<variant>_lid_<style>.stl`; print_in_place: one assembled `coin_print_in_place_<style>.stl` (lid at 90°).
  - `coin_<variant>_<style>.glb` — animated assembly with that style's lid.
  - `coin_<variant>_hinge.png` (hinge close-up) and `coin_<variant>_leather.png` (relief of all three lid tops) previews.
- `CoinBox/coupon/coin_slot_coupon.stl` — coin-fit test print. It's a level slice of the resized tray between `COUPON_Y` (Y −1.2 to 3.8, so 5 mm tall) with all four slots in place, rotated Z-up so it sits flat on the bed. Only the tray is involved; the lid and hinge are not built.
- `README.md` — GitHub-facing description; embeds the `keyed` hinge PNG and the `snap` leather PNG. Update it when variants, styles or output names change.
- `.codex/` — another tool's local config; git-ignored, not part of the model.

## Git

Remote: `github.com/shivamchudasama/KiaSorentoCoinBox_3DPrinting`, branch `main`.

All generated output in `CoinBox/` is committed, about 330 MB. The STL, STEP (`*.step` and `*.STEP`), GLB, 3MF and PDF files go to Git LFS through `.gitattributes`. PNGs are ordinary blobs. LFS free tier is 1 GB storage / 1 GB/month bandwidth, so every regeneration that changes the STLs/GLBs costs about 300 MB of storage. Regenerate and commit outputs deliberately, not on every tweak.
