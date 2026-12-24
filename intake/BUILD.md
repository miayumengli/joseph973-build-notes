# Joseph973 Override Intake: Build Notes

Draft, 2026-12-24. For team 18884G.

## Sources

- Video: "INTAKE Explanation - By Joseph973 | VEX Override", https://www.youtube.com/watch?v=ckjUo5vu9CU (4:41, posted 2026-08-31). Times below like "(video 1:44)" point here.
- Photos: Joseph973's Drive folder, https://drive.google.com/drive/folders/1829IbCZ0hj4SmVvCuBDIY9jPioimxsnO. This is the same photo set his site gives out after the email signup (the "close up photos" link in the video description). Copies are in `photos/` with the original names. "(photo 175051354)" means `photos/PXL_20260811_175051354.jpg`.
- One short clip from the same folder shows the intake picking up a pin off the floor and passing it up to the claw: [PXL_20260811_174744544.TS.mp4](photos/PXL_20260811_174744544.TS.mp4).

How to read the tags:

- "(video m:ss)": he says it in the video.
- "(photo NAME)": you can see it in that photo.
- "(estimated from photo)": we measured or counted it off a photo. Check it on the real parts.

The Drive folder holds the whole robot, not just the intake. Only about 14 of the 65 photos show the intake. See the photo index at the end.

## What the intake does

It picks up both Override game pieces off the floor: pins and cups (video 0:33-0:49). Pins are easy. Cups are hard to pick up without a jam (video 0:41-0:49). He says it almost never jams (video 2:41, 4:20).

The idea is a fast counter roller low at the front, soft flex wheels above it, and a fast top roller that grabs the top of a cup. Foam pads on the floor make one side of a cup grip more than the other. That makes the cup tip one way and go in (video 1:13-2:13).

## How it is laid out (front to back)

1. **Counter roller.** A shaft right at the front, close to the floor. The shaft runs all the way across (video 0:16). It carries 12 loose omni wheel rollers, starting at the sprocket end. The last part of the shaft at the far end is bare (photo 175057757, photo 174733258). It spins fast (video 4:05).
2. **Front flex wheel roller.** A shaft just above and behind the counter roller with 5 flex wheels (photo 175045040, photo 175051354). Most are "half cut" flex wheels. One is a full flex wheel with a lot cut out of it so it is very soft (video 0:16-0:24).
3. **Funnels.** A curved polycarbonate sheet on each side. They bend in toward the middle and guide pieces into the rollers. They are a bit flexible (video 2:24-2:32; photo 175051354, photo 175057757).
4. **Floor plate and foam pads.** A polycarbonate floor sits behind the counter roller. Two foam pads are stuck on it at uneven spots (video 1:23, 1:38; photo 175051354).
5. **Top roller.** A second shaft higher up and further back, with 2 wheels, one near each end (photo 175045040). It grabs the top of a cup. It is geared to spin fast (video 1:44-1:54). He added it after cups kept getting stuck and spinning (video 1:30-1:38). He shows this roller on screen at 1:33 and touches it at 1:49.
6. **Front frame.** A C-channel across the front with two angled C-channel braces. It holds the front flex wheel shaft (photo 175045040). In two photos he lifts this frame by hand, so the front roller seems to float up and down (photo 175051354, photo 175057757).
7. **Drive.** A gear pair on one side, then chains to the rollers (video 3:38-4:05; photo 175041337, photo 175128967).

## Parts list

Counts come from the photos unless a time is given. Sizes we could not confirm are marked.

| Part | Size | Count | Source |
|---|---|---|---|
| Omni wheel rollers (taken off omni wheels), slid onto one shaft | same as omni wheel rollers; which omni size not known | 12 | (photo 175057757, counted) |
| Shaft for counter roller | spans the intake width | 1 | (photo 174733258) |
| Flex wheels, cut to half width | about 2 to 2.5 in. diameter (estimated from photo); durometer not known | about 4 | (video 0:16; photo 175045040) |
| Flex wheel, full width, with material cut out | same diameter as the others (estimated from photo) | 1 | (video 0:20-0:24) |
| Flex wheels on top roller | about 2 to 2.5 in. (estimated from photo); width and durometer not known | 2 | (photo 175045040) |
| Shafts for front flex roller and top roller | spans the intake width | 2 | (photo 175045040) |
| Gear, large | 60T (estimated from photo) | 1 | (photo 175041337; video 3:40) |
| Gear, small | 36T (estimated from photo) | 1 | (photo 175041337; video 3:40) |
| Chain and sprockets | sizes not confirmed | several runs, on both sides | (photo 175045040, photo 175057757) |
| U-channel piece over the C-channel to support a shaft | short; length not known | 1 | (video 3:47-3:56) |
| Polycarbonate sheet, curved, for funnels | not measured | 2 | (photo 175051354) |
| Polycarbonate sheet for floor | not measured | 1 | (photo 175051354) |
| Foam pads | about 1 in. wide (estimated from photo); thickness not known | 2 | (video 1:23; photo 175051354) |
| C-channel for front frame, plus 2 angled braces | lengths not counted | 3 | (photo 175045040) |
| Motor | V5 motor; cartridge not confirmed | 1 or more, not confirmed | (video 1:44, 3:38 say "200 RPM") |
| Bearings, collars, spacers, screws, nuts | standard | as needed | (photo 175045040) |

## Build steps

These steps follow the order of the robot from front to back. He did not give a build order, so this is our order. It assumes the drivetrain frame is already built.

1. **Build the counter roller.** Slide 12 omni wheel rollers onto one shaft, packed tight against each other (photo 175057757). Add a sprocket on one end for the chain. The rollers start right next to the sprocket. The last part of the shaft at the other end has no rollers (photo 175057757, photo 174733258). Mount it at the very front, as low as you can without dragging on the tiles (photo 174733258, photo 175057757). Photos: 175057757, 174733258, 175034702 (the last one is the robot on its side, looking at both front shafts).

2. **Make the flex wheels.** Cut flex wheels to about half width (video 0:16). Take one full flex wheel and cut material out of it so it squishes a lot (video 0:20-0:24). He wants them "super super squishy" (video 0:24). Photos: 175051354, 175057757.

3. **Build the front frame.** Put a C-channel across the front. Add two C-channel braces at an angle from the ends of the cross piece back to the side rails (photo 175045040). Photo: 175045040.

4. **Mount the front flex wheel roller.** Put the 5 flex wheels on one shaft with spacers between them (photo 175045040). Mount the shaft in the front frame, just above and behind the counter roller. Add a sprocket on the end for the chain (photo 175051354). Check that the frame can lift up and come back down, like in the photos (photo 175051354, photo 175057757). Photos: 175045040, 175051354, 175057757.

5. **Add the floor plate.** Fit a polycarbonate plate behind the counter roller so pieces slide up and back on it (photo 175051354). Photo: 175051354.

6. **Stick on the foam pads.** Put two foam pads on the floor plate, near the front, at uneven spots. Seen from the front, one is left of center and the other is right of center. They are not mirror images of each other (photo 175051354, photo 174733258). He says to put them in random places so the cup gets uneven grip (video 1:23). The cup touches the foam right there (video 1:38). Photos: 175051354, 175057757. Video frame at 1:46 shows a cup sitting on a pad.

7. **Add the funnels.** Bend a polycarbonate sheet into a curve for each side. Bolt the outer front end to a screw or standoff that sticks out past the front corner. Let the curve run in toward the flex wheels (photo 175051354, photo 175057757). Keep them a little flexible (video 2:32). Photos: 175051354, 175057757, 174733258.

8. **Build the top roller.** Put 2 wheels on a shaft, one near each end (photo 175045040). Mount it higher and further back than the front flex roller, where it can catch the top of a cup (video 1:44). Photos: 175045040, 175123355.

9. **Gear and chain it.** On one side there is a large gear driving a smaller one, about 60T to 36T (estimated from photo 175041337). He points at this pair and says it just makes it go faster (video 3:40-3:47). Run chains from there to the top roller, the front flex roller and the counter roller (video 3:56-4:05; photo 175041337, photo 175128967). Photos: 175041337, 175128967, 175123355.

10. **Brace the gear shaft.** He says he could not use a screw there because the shaft has to go to the other side (video 3:47; the caption reads "screwd", so the exact word is unclear). So he put a short piece of U-channel over the C-channel to hold the shaft steady and keep the gears from skipping (video 3:47-3:56). Photo: 175041337 (the shaft next to the gear pair).

11. **Set the speeds.** Use these as targets:
    - Base intake speed: 200 RPM (video 1:44, 3:38).
    - Top roller: 400 RPM (video 1:54).
    - Counter roller: "quite a bit faster" than the rest. He does not remember the number (video 4:05).

12. **Test.** Feed pins and cups in every direction (video 2:49-3:21). Watch the clip `PXL_20260811_174744544.TS.mp4` to see what a good pickup looks like.

## Key numbers

| Item | Value | Source |
|---|---|---|
| Base intake speed | 200 RPM | (video 1:44, 3:38) |
| Top roller speed | 400 RPM | (video 1:54) |
| Counter roller speed | faster than 200 RPM; exact value not given | (video 4:05) |
| Gear pair on the side | about 60T to 36T, which is 1.67 times faster | (estimated from photo 175041337) |
| Rollers on counter roller shaft | 12 | (photo 175057757, counted) |
| Flex wheels on front roller | 5 | (photo 175045040) |
| Wheels on top roller | 2 | (photo 175045040) |
| Flex wheel diameter | about 2 to 2.5 in. | (estimated from photo 175057757, using 0.5 in. hole spacing; the C-channel is closer to the camera, so the wheels may be a bit bigger than they look) |
| Foam pads | 2 | (photo 175051354) |

Note: 200 RPM through a 60T-to-36T pair gives about 333 RPM, not 400. So the 400 RPM top roller must also use a sprocket step-up somewhere. We could not see where.

## Tuning and failure tips

- **Cup spins in place.** Before he added the top roller, cups would get stuck and just spin in circles (video 1:30-1:38; he shows the top roller at 1:33 and 1:49). The fix was the foam pads plus the fast top roller (video 1:38-1:54).
- **Cup lying flat and square to the intake.** It has to tip one way to go in. Uneven foam pads make it pick a side (video 1:13-1:23).
- **Hardest direction.** One cup direction is the hardest. Clean the counter roller and it gets better. His was dirty in the video and struggled a bit (video 3:21-3:30).
- **Speed.** He found that slower intakes jam less this year because they have more power (video 1:59). But the top roller and counter roller should be fast (video 1:44, 4:05).
- **Gears skipping.** Support long shafts near the gears. He used a U-channel piece over the C-channel (video 3:47-3:56).
- **Soft wheels.** Keep the flex wheels very soft. Cut material out if needed (video 0:20-0:24).
- **Flex wheels across the whole shaft?** He thinks that would probably work too but saw no need (video 2:17).

## Photo index

Intake photos (use these):

| Photo | What it shows |
|---|---|
| [175051354](photos/PXL_20260811_175051354.jpg) | Front view, front frame lifted by hand. Counter roller, 5 flex wheels, funnels, both foam pads. Best overall view. |
| [175057757](photos/PXL_20260811_175057757.jpg) | Low front view, frame lifted. Easiest photo for counting the 12 rollers. |
| [174733258](photos/PXL_20260811_174733258.jpg) | Low front view, frame down. Counter roller height off the floor. |
| [175045040](photos/PXL_20260811_175045040.jpg) | Top view. Front frame and braces, 5 flex wheels, top roller with 2 wheels, chains. |
| [175047893](photos/PXL_20260811_175047893.jpg) | Front view from a bit higher. |
| [175041337](photos/PXL_20260811_175041337.jpg) | Side drive: gear pair, chains, front frame arm. |
| [175128967](photos/PXL_20260811_175128967.jpg) | Same side from another angle. Gear pair and chain runs. |
| [175123355](photos/PXL_20260811_175123355.jpg) | Three-quarter view of the whole intake. |
| [174729632](photos/PXL_20260811_174729632.jpg) | Three-quarter view of the same gear side, from further away. |
| [175034702](photos/PXL_20260811_175034702.jpg) | Robot on its side. Both front shafts and their sprockets seen end on. |
| [175007125](photos/PXL_20260811_175007125.jpg) | Robot tipped over. The two front shafts show end on at the right edge. |
| [175105084](photos/PXL_20260811_175105084.jpg), [175117876](photos/PXL_20260811_175117876.jpg), [175135354](photos/PXL_20260811_175135354.jpg) | Wider views of the robot. The intake is only a small part of each photo. |
| [PXL_20260811_174744544.TS.mp4](photos/PXL_20260811_174744544.TS.mp4) | Clip: intake picking up a pin and passing it up to the claw. |

Other photos in the folder are not the intake:

- `PXL_20260606_*` (14 photos): an earlier drivetrain from June.
- All other `PXL_20260811_*` and all `PXL_20260812_*` photos: the whole robot, the lift, the claw and drivetrain close-ups.

## Open questions

1. Which motor drives the intake, and how many? Which cartridge? He only says "200 RPM" (video 1:44, 3:38).
2. Where does the 400 RPM for the top roller come from? The 60T-to-36T pair alone gives about 333 RPM from 200.
3. Are the side gears really 60T and 36T? We estimated this from their size ratio (about 1.6 to 1.7) and a rough tooth count in photos, not from the parts.
4. What are the counter roller's sprocket sizes and real speed? He doesn't remember (video 4:05).
5. Which omni wheel size did the rollers come from? Why is the far end of the counter roller shaft bare?
6. Flex wheel diameter and durometer. We estimate about 2 to 2.5 in. The photos can't show durometer.
7. Which of the 5 front wheels is the full flex wheel with cutouts? The photos don't make it clear.
8. Does the front frame pivot? Where is the pivot? Is there a rubber band or spring holding it down? We saw it lift in two photos but could not find the pivot or any band. No rubber band numbers are known.
9. Gap (compression) between the flex wheels and the counter roller, and between the top roller and the floor. Not given anywhere.
10. Chain size (regular or high strength) and sprocket tooth counts.
11. Foam type, size and thickness, and the exact pad positions.
12. Lengths and hole counts of the front C-channel, the braces and the shafts.
13. Funnel sheet thickness and cut shape.
14. These photos are from 2026-08-11. The video is from 2026-08-31. Small changes in between are possible.
