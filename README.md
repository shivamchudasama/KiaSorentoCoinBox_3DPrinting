# Kia Sorento Coin Box — rod-free hinge

A 3D-printable coin and mechanical-key holder for the Kia Sorento. It is a tray with a hinged lid, about 175 × 48 mm. The original model needs two Ø2.41 mm metal rods for its hinge. This repo replaces them with printed hinges, offered in three variants, and engraves the Kia logo on the lid.

![Keyed hinge close-up](CoinBox/keyed/coin_keyed_hinge.png)

## Hinge variants

| Variant | How it works | What to print |
|---|---|---|
| **keyed** | The lid has flatted pins. They drop into slotted knuckles only while the lid is held open at 45°, and a narrow neck clicks them into place. At any other angle the lid can't come out. | `coin_keyed_tray.stl` + `coin_keyed_lid_logo.stl` |
| **snap** | Round lid pins press through a narrow throat into C-shaped sockets. | `coin_snap_tray.stl` + `coin_snap_lid_logo.stl` |
| **print_in_place** | Cone pins sit in cone sockets with 0.35–0.4 mm clearance. The box prints already assembled, with the lid open at 90°. | `coin_print_in_place_logo.stl` |

The lid opens to 96° in every variant.

## Coin slots

The original tray's four coin slots are sized for US coins (Ø24.86 / 21.82 / 18.52 / 19.66 mm, left to right). Here they are re-bored for Indian coins at **Ø28 / 24.2 / 23 / 26 mm**, about 0.8 mm larger than the coins. Each slot keeps its original 8° lean. The two end slots stay against the end walls and grow toward the middle. The two middle slots keep the wall between them and grow apart. Every slot grows toward the front, and the rim gets a 0.8 mm chamfer. 2 mm horns with rounded tips carry each slot's wall round to 240°. That leaves an opening 0.85 × the slot diameter wide: wide enough for a finger, and at least 2 mm narrower than the smallest coin in that slot, so the coins can't slide out sideways. Each slot's floor is level all the way to the opening. All walls stay at least 1.6 mm thick. To change the sizes, edit `SLOT_D` (diameters) and `SLOT_WRAP` (wrap angle) in the script.

To check the fit with your own coins before printing the whole tray, print `CoinBox/coupon/coin_slot_coupon.stl`. It's a 5 mm slice of the tray's base (about 15 g of PLA) with all four slots in place, laid flat and ready to print. `COUPON_Y` sets how much of the tray's height the slice takes.

## Lid top

The lid's flat top is plain, with the Kia logo (`Original/KiaLogo.stl`) engraved 0.6 mm deep, 60 × 15 mm, centred and reading from the front. `LOGO_W`, `LOGO_DEPTH` and `LOGO_DZ` set its size, depth and position.

![Lid top](CoinBox/snap/coin_snap_lid_top.png)

The logo is cut into the surface and never raised, so it doesn't affect hinge clearances.

## Tray base (keyed, snap)

The keyed and snap trays' flat base has the B3D Labs mark (`Original/B3D_Labs.svg`) engraved 0.6 mm deep, 16 × 19 mm. It sits centred between the two middle coin slots, where the floor is about 6 mm thick. It reads correctly when you roll the tray over along its long side, with the top of the logo toward the front. The base is the tray's print face, so the engraving prints as gaps in the first layers. Its 0.83 mm strokes can close up with heavy first-layer squish (elephant's foot). `TRAY_LOGO_H`, `TRAY_LOGO_DEPTH`, `TRAY_LOGO_X` and `TRAY_LOGO_VARIANTS` set its size, depth, position and which variants get it.

![Tray base](CoinBox/snap/coin_snap_tray_bottom.png)

## Files

```
Original/coin.STEP           original model (SolidWorks 2024 export, inches) — never modified
Original/B3D_Labs.svg        B3D Labs mark, engraved on the keyed and snap trays' base
make_rodless_hinge.py        generator + geometric checks (CadQuery)
CoinBox/<variant>/
  coin_<variant>.step                 both bodies, plain lid (no logo)
  coin_<variant>_tray.stl             keyed / snap (B3D logo engraved on the base)
  coin_<variant>_lid_logo.stl         keyed / snap
  coin_print_in_place_logo.stl        print_in_place, assembled
  coin_<variant>_logo.glb             animated assembly (opens / closes)
  coin_<variant>_hinge.png            hinge close-up
  coin_<variant>_lid_top.png          lid top preview (engraved logo)
  coin_<variant>_tray_bottom.png      keyed / snap: tray base preview (engraved B3D logo)
CoinBox/coupon/
  coin_slot_coupon.stl                coin-fit test: 5 mm slice of the tray, all four slots
```

GitHub's built-in viewer shows the STLs in 3D. To watch the GLBs animate, open them in a glTF viewer such as Windows 3D Viewer, Blender, or [gltf-viewer.donmccurdy.com](https://gltf-viewer.donmccurdy.com/).

The STL, STEP and GLB files are stored with **Git LFS**. Install it (`git lfs install`) before cloning, or the files arrive as pointer stubs.

## Regenerating

You need Python with `cadquery`, `trimesh` and `matplotlib`:

```sh
pip install cadquery trimesh matplotlib
python make_rodless_hinge.py                  # all variants
python make_rodless_hinge.py keyed snap       # selected variants
python make_rodless_hinge.py coupon           # coin-fit test slice only (not in the default run)
```

Every fit dimension, including pin diameter, socket clearance, keying angle and logo depth, is a constant at the top of the script. Edit them there to tune the hinge for your printer. The script prints PASS/FAIL for each geometric check (interference, clearance, retention, wall thickness) and exits with status 1 if any check fails.
