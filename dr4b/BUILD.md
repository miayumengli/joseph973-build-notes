# Double Reverse 4-Bar (DR4B): Build Notes from Joseph973

Source video: "How to Build a Double Reverse 4-bar | VEX Override" by Joseph973, 5:23 long, posted 2026-07-07.
https://www.youtube.com/watch?v=yeSnvilI__k

Photos: the public Drive folder for the video (34 photos, 7 short clips), saved in `photos/` and `photos/clips/`.
The folder covers his whole early-season robot, not only the lift. About 20 photos show the DR4B.

How to read the tags:

- "(video m:ss)" means he says it in the video at that time. The transcript is in `_src/transcript.txt`.
- "(photo 075640243)" means you can see it in that photo. All photo names start with `PXL_20260608_`, so the tag drops that part.
- "(estimated from photo)" means I measured it off a photo by counting holes or comparing to a known part. Treat these as starting points and check them.

The video gives almost no numbers. Most sizes here are estimates. The "Open questions" list at the end has the things to check.

Grayscale detail crops made from the photos are in `photos/crops/`.

---

## 1. How it works

A DR4B is two 4-bars stacked on top of each other (video 0:25).

- A single 4-bar keeps the end piece vertical, but the end swings forward and back as it rises (video 0:34 to 0:53).
- The second 4-bar is mounted backwards on top of the first one. Its swing cancels the first one's swing. The top moves straight up and down (video 0:56 to 1:07).
- He says it's good for stacking because the lift goes straight up (video 1:09).
- His downsides: it uses a lot of parts, it's big and heavy, and it's hard to build (video 0:09 to 0:14).

The three parts of the lift, used in the steps below:

- **Tower:** vertical channels fixed to the chassis. The lower 4-bar pivots on them.
- **Middle stage:** a vertical piece on each side that joins the lower 4-bar to the upper 4-bar. It stays vertical.
- **Carriage:** the vertical piece at the top of the upper 4-bar. The claw mounts here.

### How the middle stage is driven: gears

His middle stage is linked by **two meshed gears on each side**, not by chain or a standoff link (video 4:56, photo 075820632, photo 075640243).

- The lower gear is fixed to the top bar of the lower 4-bar. The upper gear is fixed to the bottom bar of the upper 4-bar (video 4:56: "gear on the top one, gear on the bottom one"). The video doesn't say which bar each gear locks to. In the close-up, each gear is screwed to a C-channel that runs off toward the front (photo 075640243). The exact bars are my reading of the photos (estimated from photo 075640243, photo 075820632).
- Two meshed gears turn in opposite directions. That makes the upper 4-bar fold the opposite way from the lower one, which is the "reverse" part.
- **The motor rides on the middle stage.** On each side a motor sits at the top of the middle stage. A small pinion on the motor drives the upper large gear (photo 075640243, photo 075820632, photo 075734353).
- Turning that gear opens both stages at once. So the one drive point at the middle runs the whole lift.

Why he put the motors there (video 1:54 to 2:53):

- You can also put the motors lower down, either inside or outside the arm. He points to the spots but doesn't name them (video 1:58 to 2:03). Lower down probably means on the tower.
- He didn't, because every gear between the motor and the arm adds slop. A little slop at the bottom turns into a lot at the top of a tall arm (video 2:05 to 2:37).
- Downside: the lift has to carry the motors the whole time (video 2:39).
- Upside: tighter control from the motors, so he needs **no rotation sensor** on the arm (video 2:42 to 2:48).

![Middle stage gear drive, close up](photos/crops/middle_stage_gear_drive.jpg)

![Rear view, both drive sides](photos/crops/rear_view_both_drives.jpg)

---

## 2. Parts list

Counts are for the lift only. The claw and wrist on the carriage are not included.

| Part | Size | Count | Source |
|---|---|---|---|
| V5 Smart Motor (11 W) | 200 rpm (18:1) cartridge | 2, one per side | video 2:53, photo 075820632 |
| Pinion gear, on motor | looks like 12T, with metal insert | 2 | estimated from photo 075640243 |
| Large gear | looks like 84T | 4, two per side | estimated from photo 075640243, photo 075820632 |
| Lift bars (lower and upper 4-bars) | C-channel, 2 holes wide, about 20 holes between pivots | 8, four per stage (two per side) | estimated from photo 075647396 |
| Tower verticals | C-channel | 2 or more | estimated from photo 075816984 |
| Middle stage verticals | C-channel or angle | 2 | estimated from photo 075640243 |
| Cross-bracing between the two middle stages | angle bars in an X, plus a cross shaft | 1 set | photo 075820632 |
| Rubber bands | size not shown | equal count each side, each band no longer than 7.5 in and no wider than 0.25 in | video 1:40, photo 075801426, Override manual v2.1 <R19> f |
| Screws with spacers, as band posts | not shown | 3 per side on the lower stage (only one side is clear in the photos) | estimated from photo 075647396, photo 075801426 |
| Zip ties | small | many | video 1:35, photo 075801426 |
| Shafts, bearings, collars, screws, nylock nuts | not shown | as needed | — |

Gear ratio: 12T driving 84T is **7:1** (estimated from photo 075640243). With a 200 rpm motor that's about 29 rpm at the middle gear. This only holds if the tooth counts are right.

How I checked the tooth counts: I couldn't count the teeth. Instead I measured the gears against the 0.5 in hole pitch on the bar next to them in photo 075640243. The large gear came out about 3.4 in across and the pinion about 0.56 in. An 84T gear is 3.5 in and a 12T is 0.5 in (pitch diameter). A 72T gear would be 3.0 in. So 84T and 12T fit best (estimated from photo).

---

## 3. Build steps

### Step 1. Build the towers

Mount two vertical towers on the chassis, one per side, behind the intake (estimated from photo 075816984, photo 075820632).

- The lower 4-bar's two pivots go on each tower, one above the other.
- Vertical spacing between the two lower pivots: about 3.5 to 4 holes (estimated from photo 075647396). The middle stage needs the same spacing for its lower pivots, or the 4-bar won't be a true parallelogram.
- Brace the two towers to each other.

Photos: [075816984](photos/PXL_20260608_075816984.jpg), [075820632](photos/PXL_20260608_075820632.jpg).

### Step 2. Build the lower 4-bar

Each side has two parallel bars from the tower to the middle stage.

- Pivot to pivot is about 20 holes (about 10 in) (estimated from photo 075647396). The bars run a few holes past the middle-stage pivots.
- Both bars on a side must have the **same pivot spacing**. If they don't, the middle stage tilts as it rises.
- Use screw joints or shafts with bearings at every pivot. Keep the joints tight, because slop at the bottom grows at the top (video 2:22).

Photos: [075647396](photos/PXL_20260608_075647396.jpg), [075657228](photos/PXL_20260608_075657228.jpg), [075801426](photos/PXL_20260608_075801426.jpg).

![Lower stage bars and band posts, arm level](photos/crops/lower_stage_bars_and_bands.jpg)

### Step 3. Build the middle stages and gears

On each side, one vertical piece carries two large gears, one above the other, meshed together (photo 075640243, photo 075820632).

- Lock the **lower gear** to the top bar of the lower 4-bar. It turns with that bar.
- Lock the **upper gear** to the bottom bar of the upper 4-bar.
- If the gears are 84T, their axles sit **7 holes (3.5 in) apart**, because an 84T gear has a 3.5 in pitch diameter. This comes from the VEX gear size, not the video. Check the mesh before you drill or cut anything.
- The gear is screwed to its bar so the two turn together (photo 075640243).
- Use **two** gears. One gear alone won't reverse the upper stage. To make the lift taller you can stretch the middle stage and use four gears in a row. Never add just one, or the upper stage spins the wrong way (video 5:01 to 5:14).

Photos: [075640243](photos/PXL_20260608_075640243.jpg), [075643158](photos/PXL_20260608_075643158.jpg), [075820632](photos/PXL_20260608_075820632.jpg), [075848274](photos/PXL_20260608_075848274.jpg).

### Step 4. Mount the motors on the middle stage

- One motor per side, at the top of the middle stage (photo 075640243, photo 075820632).
- A pinion on each motor shaft meshes with the upper large gear (photo 075640243).
- If it's 12T on 84T, the motor shaft sits **4 holes (2 in)** from the upper gear's axle. VEX gears have 24 teeth per inch of pitch diameter, so the center distance is (12 + 84) / 48 = 2 in. This comes from the VEX gear size. The photo looks about right (estimated from photo 075640243).
- The two motors are mirror images of each other. To turn the lift the same way, one of them will likely need to be reversed in code (estimated from photo 075820632).
- Cartridge: 200 rpm. He tried 100 rpm and it was too slow. 200 rpm worked because his banding is good (video 2:53 to 3:08).

Photos: [075640243](photos/PXL_20260608_075640243.jpg), [075820632](photos/PXL_20260608_075820632.jpg), [075903114](photos/PXL_20260608_075903114.jpg).

### Step 5. Brace the two middle stages together

- He uses an X of angle bars plus a cross shaft between the left and right middle stages (photo 075820632).
- This keeps the two sides moving together and stops the lift from twisting.

Photo: [075820632](photos/PXL_20260608_075820632.jpg).

### Step 6. Build the upper 4-bar and carriage

- Two parallel bars per side, from the middle stage up to the carriage. It is the lower stage mirrored (video 1:01).
- Make the upper bars the **same pivot length** as the lower bars. The photos look like they match (estimated from photo 075647396). If they differ, the top drifts forward or back as it rises.
- Use the same pivot spacing on the carriage as on the middle stage.
- The carriage holds the rotating claw (video 3:15). That part is in the claw notes, not here.

Photos: [075647396](photos/PXL_20260608_075647396.jpg), [075734353](photos/PXL_20260608_075734353.jpg), [075736012](photos/PXL_20260608_075736012.jpg), [075838395](photos/PXL_20260608_075838395.jpg).

### Step 7. Add the rubber bands

- The bands hold the lift wherever you leave it (video 1:22 to 1:27).
- He runs them in a **triangle** around three posts on the lower stage of each side (video 1:28, photo 075801426). Two posts are on the top bar of the lower 4-bar and one is on the bottom bar (estimated from photo 075647396). Measured from the tower pivot, the top-bar posts are about 4 to 5 holes and 12 to 13 holes out, and the bottom-bar post is about 11 to 12 holes out (estimated from photo 075647396).
- A straight line between two posts also works (video 1:29).
- His bands kept slipping off the screw ends, so he **zip-tied them to the metal** (video 1:33 to 1:38).
- Use the same bands on each side (video 1:40).
- Override allows rubber bands no longer than 7.5 in and no wider than 0.25 in (Override manual v2.1, <R19> f).
- Add bands until the lift just balances against gravity (video 1:44 to 1:47).
- You can also split them, half on the lower stage and half on the upper stage (video 1:48 to 1:51).

Photos: [075801426](photos/PXL_20260608_075801426.jpg), [075759985](photos/PXL_20260608_075759985.jpg), [075753269](photos/PXL_20260608_075753269.jpg). Clip [075402715](photos/clips/PXL_20260608_075402715.mp4) shows the triangle as the lift moves.

![Band triangle on the lower stage, lift raised](photos/crops/band_triangle_raised.jpg)

### Step 8. Add a hard stop at the bottom

- The lift must hit a solid stop when it's all the way down (video 3:32 to 3:35).
- The code uses this stop to zero the lift (see Step 10).
- Where his stop sits isn't clear in the photos. See Open questions.

### Step 9. Run the wires

- Leave a small slack loop at **every pivot** (video 4:01 to 4:09).
- Too much slack snags on other robots. Too little pulls tight and can cut holes in your tubing (video 4:11 to 4:18).
- If needed, rubber band the extra wire to the frame so it stretches out when the lift rises and stays tucked when the lift is down (video 4:20 to 4:30).
- He zip-ties the wire bundle along the bars (photo 075801426, photo 075753269).

Photos: [075801426](photos/PXL_20260608_075801426.jpg), [075753269](photos/PXL_20260608_075753269.jpg), [075657228](photos/PXL_20260608_075657228.jpg).

### Step 10. Program the zeroing routine

- When the program starts, drive the lift down until it hits the hard stop. Then set that position to zero (video 3:29 to 3:37).
- After that, the motor encoders know where the lift is. No extra rotation sensor is needed (video 2:44).

---

## 4. Tuning and failure tips

From the video:

- **Lift drifts down or creeps up:** the banding is off. Add or remove bands until it holds still anywhere (video 1:22, 1:44).
- **Lift is slow or the motors work hard:** bad banding makes you need more power than you should (video 3:04 to 3:10). Fix the bands before you change the cartridge.
- **Top wobbles:** slop. Cut down the gears between the motor and the arm, and tighten the pivots (video 2:09 to 2:37).
- **Bands fall off:** zip-tie them to the metal (video 1:33).
- **Wires pulled or cut:** add slack at each pivot (video 4:01).
- **Lift position wrong after power-up:** you need the hard stop and the zeroing routine (video 3:25 to 3:51).
- **Upper stage folds the wrong way after adding gears:** you added an odd number of gears. Always add them in pairs (video 5:05).

My own notes (not from the video):

- If the middle stage tilts as it rises, one 4-bar is not a parallelogram. Check that the pivot spacing matches on the tower, middle stage and carriage.
- If the top swings forward or back, the upper and lower bars are not the same length.
- The left and right sides must match. Uneven bands or bar lengths will twist the lift.
- Check the full height against the Override height limit. Override manual v2.1, <SG3>: no part of the robot may be taller than 50 in at any point in the match. I checked this in the copy at `intake_research/official/game_manual_2026-27_override_v2.1.pdf`. Make sure that's still the newest version. His lift at full height may be taller than that (photo 075734353). I can't measure it from the photos.

---

## 5. Photos used

DR4B photos:

| Photo | What it shows |
|---|---|
| [075640243](photos/PXL_20260608_075640243.jpg) | Close up of one middle stage: motor, pinion, two large gears, band triangle below |
| [075643158](photos/PXL_20260608_075643158.jpg) | Both middle stages from the back, lift partly raised |
| [075647396](photos/PXL_20260608_075647396.jpg) | Side view, arm about level. Best view for counting bar holes |
| [075657228](photos/PXL_20260608_075657228.jpg) | Looking up at the upper stage and wire runs |
| [075734353](photos/PXL_20260608_075734353.jpg) | Side view, lift fully raised |
| [075736012](photos/PXL_20260608_075736012.jpg) | Three-quarter view, fully raised |
| [075737118](photos/PXL_20260608_075737118.jpg) | Three-quarter view from the front, fully raised, both gear stacks visible |
| [075743055](photos/PXL_20260608_075743055.jpg) | Fully raised, side |
| [075753269](photos/PXL_20260608_075753269.jpg) | Lift low, band triangle and wire runs |
| [075759985](photos/PXL_20260608_075759985.jpg) | Lift low, band triangle |
| [075801426](photos/PXL_20260608_075801426.jpg) | Lift low, band triangle and zip ties, close |
| [075803269](photos/PXL_20260608_075803269.jpg) | Lift low, side, claw holding a game piece |
| [075816984](photos/PXL_20260608_075816984.jpg) | Lift low, side, tower and gears |
| [075820632](photos/PXL_20260608_075820632.jpg) | Back view, lift low. Both drives and the X bracing |
| [075838395](photos/PXL_20260608_075838395.jpg) | Lift partly raised, claw holding a game piece |
| [075848274](photos/PXL_20260608_075848274.jpg) | Low angle from the front, lift folded down |
| [075903114](photos/PXL_20260608_075903114.jpg) | Front view, lift folded down |
| [075918632](photos/PXL_20260608_075918632.jpg) | Lift partly raised, side |
| [075939188](photos/PXL_20260608_075939188.jpg) | Lift raised, next to a tall stack |

The other photos show the intake (075624664, 075709867, 075710860, 075712604, 075718880, 075721961, 075725487) and the claw and wrist (075631486, 075633127, 075634489, 075636972, 075650539, 075828153). Clips 075237540, 075443639, 075508440 and 075520045 show the claw and wrist. Clips 075248831, 075348322 and 075402715 show the lift moving.

---

## 6. Open questions

1. **Gear tooth counts.** The large gears look like 84T and the pinions look like 12T. I couldn't count the teeth. Count them on a real gear next to the photo, or ask him.
2. **Which bar each gear locks to.** The video only says "gear on the top one, gear on the bottom one" (video 4:56). Each gear is screwed to a C-channel (photo 075640243). I read it as lower gear on the lower stage's top bar and upper gear on the upper stage's bottom bar. Confirm in person or with a better photo.
3. **Bar lengths.** About 20 holes between pivots is an estimate from one side photo. It could be off by 2 or 3 holes either way. The upper stage length is also an estimate.
4. **Pivot spacing** on the tower, middle stage and carriage (about 3.5 to 4 holes) is an estimate.
5. **Rubber bands.** The size, the count and the exact post holes are not given or shown clearly.
6. **Hard stop.** He says to have one (video 3:33). Its location isn't clear in the photos.
7. **Motor port and direction.** Not shown. One motor has to be reversed in code.
8. **Bar type.** The bars look like C-channel, 2 holes wide. Some could be 1x3x1. Check before you buy or cut.
9. **Full height vs. the Override limit.** Not measurable from the photos. The limit is 50 in (Override manual v2.1, <SG3>).
10. **Pivot hardware.** Screw joints or shafts with bearings? The close-ups don't settle it.
