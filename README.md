# Gear Lab · Family Mechanisms

Can two machines travel the same distance in one turn but reach the halfway point at different times? Build a slider-crank and a Scotch yoke to find out.

This hands-on course uses one reusable Gear Lab V1 baseplate, 14 printed pieces and six 20–30 minute sessions. You can also explore all five mechanisms in a browser without a printer.

**[Printable workbook](Mechanisms_Lab.pdf)** · **[Print plates](Plates/)** · **[Replacement parts](Parts/)** · **[Interactive HTML file](index.html)**

## Try the first experiment in your browser

Open the GitHub Pages site linked in the repository’s **About** section, or download [index.html](index.html) and open it in a browser. The simulation runs offline with no installation.

1. Select **The slider-crank** and choose **20 mm crank**.
2. Set the slider to **90°** and note the distance from the rightmost position.
3. Switch to **The Scotch yoke**. Set the angle to **90°** again.
4. Compare both mechanisms at **180°**. Can you explain where the difference went?

<details>
<summary>Check your prediction</summary>

At 90°, the slider-crank has traveled about 23 mm and the yoke has traveled 20 mm. At 180°, both have traveled 40 mm. The connecting link tilts as the crank turns, while the yoke’s slot lets the pin move vertically without pushing the bar sideways.

</details>

## Six family sessions

Take turns building, measuring and explaining. Before turning the handle, predict what will move. Use page 9 of the workbook to record what actually happened.

| Session | Build | Question to investigate |
| --- | --- | --- |
| 1 | Lever | Why is a door easier to push near the handle than near the hinge? |
| 2 | Crank-rocker | Which crank makes a windshield wiper sweep farther? |
| 3 | Slider-crank | How does crank radius change a piston’s stroke? |
| 4 | Scotch yoke | How does a slot replace a connecting link? |
| 5 | Eccentric cam | What makes a follower return when the cam turns away? |
| 6 | Model garage door | Can one turn open the door 40 mm and close it again within 2 mm of the start, three times in a row? |

## Print and build

**The physical builds require an existing Gear Lab V1 baseplate.** The board measures 200 × 130 mm and has 19 columns by 12 rows of sockets on a 10 mm grid. The baseplate is separate from this expansion. No V2 parts are required.

Bring a metric ruler, pencil and paper. Begin with page 2 of the [workbook](Mechanisms_Lab.pdf). Print each of the first two plates once.

| Plate | Pieces | Contents |
| --- | ---: | --- |
| [01 · Motion](Plates/01_Motion.stl) | 11 | Lever, two crank wheels, short pin, four guides, link, rocker and slider |
| [02 · Yoke and cam](Plates/02_Yoke_and_cam.stl) | 3 | Slotted yoke, follower and eccentric cam |
| [03 · Optional V1 parts](Plates/03_Optional_V1.stl) | 2 | Print only if you need an axle and crank for the cam lesson |

Suggested starting settings for a Bambu Lab P2S are PLA, a 0.4 mm nozzle, 0.20 mm layers, four walls and 20% infill. Use millimeters at 100% scale, keep the supplied orientations and leave supports off. The [individual STLs](Parts/) are spares.

- **Orient the board.** Place a long edge nearest you. Count from the near left socket at (1, 1), moving right for columns and away from you for rows.
- **Check the fit.** The lever should pivot freely on a tall guide. The short pin should sit just below the crank wheel’s top face. Clear any first-layer lip before trying again.
- **Work safely.** Use adult supervision and hand power only. Keep small parts away from young children and fingers clear of moving joints. Stop if anything binds.

The printable designs have passed digital mesh and motion checks. Physical fit and durability remain unverified. The animation assumes free movement and continuous contact with the cam.

## Regenerate the parts

The [Python model generator](Source/build.py) is optional. Run it in a working copy because it overwrites the generated STL files in `Parts/` and `Plates/`.

```sh
python3 -m pip install numpy trimesh shapely manifold3d mapbox-earcut
python3 Source/build.py
```

## Publish with GitHub Pages

Keep `index.html`, `README.md`, `Mechanisms_Lab.pdf` and the three folders together at the repository root. In **Settings → Pages**, publish from the root of the branch containing these files. Add the resulting site URL to the repository’s **About** section so visitors can launch the interactive lab.
