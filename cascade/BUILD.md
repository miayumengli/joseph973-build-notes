# Cascade / Continuous Elevator — Build Notes

Source video: "CASCADE ELEVATOR Explanation - By Joseph973 | VEX Override" (8:04, posted 2026-11-06).
https://www.youtube.com/watch?v=mkzAkOmhDP8

Photos: Joseph973's public Drive folder, saved in [photos/](photos/).
https://drive.google.com/drive/folders/16uBx1WKUQm2ZZ1jJzMJFYxUOqFX3MKRt

Tags: "(video m:ss)" = said in the video. "(photo NAME)" = seen in that photo. "(estimated from photo)" = our read of a photo, not confirmed.

## Read this first

The video and photos only cover the slides: two ways to make C-channels slide past each other, plus oiling and side play. The photos show two bare 2-stage slides lying flat on a desk. There are no pulleys, no string, no motor and no rubber bands in any photo. The video talks about cascade and continuous rigging but never shows or measures it. So this doc can tell you how to build the slides. The rigging part is only the idea. You will have to pick sizes yourselves.

The video gives no numbers at all: no lengths, hole counts, motor, cartridge, pulley or sprocket sizes.

## Video chapters

| Time | Chapter |
|---|---|
| 0:00 | Sliding on top design |
| 1:28 | Interlocking channel design |
| 3:33 | Reducing friction |
| 5:20 | Minimizing side play |
| 5:46 | Rigging and stringing |

## Cascade vs continuous

**Cascade.** Each stage is tied by string to the next stage (video 5:51). When the motor pulls stage 1, stage 1 pulls stage 2, and so on. All stages go up at the same time (video 6:04). Most teams do this (video 5:51).

**Continuous.** One long string runs from the motor, around all the stages, and back to the motor (video 6:09). It lifts the last stage first, then the next one, and so on. Really it lifts whichever stage has the least friction first (video 6:19). The upside is a slightly lower center of gravity, since only the top stage is up early. He says that in practice it "probably doesn't have that much of an effect" (video 6:41).

**Which to pick.** Cascade is often nicer. Each string is short, so you can tune the stretch on each one. With continuous, stretch adds up along one long string (video 6:45–6:56). Kevlar string barely stretches, and a lot of teams use it (video 6:57).

**Powered down or gravity down.**
- Powered up only: pulleys on the top only. Gravity brings it down (video 7:33).
- Powered both ways: you string it down too. That needs pulleys at the top and the bottom and is more complex (video 7:26–7:31).
- If gravity brings it down, don't let it drop too fast. The string can jump off the pulleys (video 7:40).
- Pulleys usually go right on the ends of the stages (video 7:18).

## The two slide styles

**A. Sliding on top.** Each channel slides on top of the one below it. The moving channel rides on the flange of the fixed one (video 0:15; photo PXL_20261105_010139250, PXL_20261105_010158073). A bearing flat with a spacer on a screw keeps the two in line (video 0:24). For which way the open sides face, see step 3.
- Plus: you can put screws in the edge holes, not just the middle holes. That makes it easy to mount pulleys and hard stops (video 0:54).

**B. Interlocking.** The two channels slide interlocked with each other instead of on top (video 1:29–1:37; photo PXL_20261105_015019797, PXL_20261105_015122531). Which channel faces which way is not clear in the photos; see Open questions. Small black square plastic parts set the gap (video 1:46). He says they come in the Clawbot / Hero Bot kit, or whatever competition kit you have (video 1:49–1:53).
- Minus: screw heads hit the other channel, so hard stops, pulleys and string are harder to mount (video 2:40). Some teams use a screw with a very thin spacer in place of the black squares (video 3:12).
- He says it "works really really well" (video 1:42).

PXL_20261105_015137703 shows both prototypes next to each other.

## Parts list

Counts are for one 2-stage slide set like the ones in the photos. None of these are from the video.

| Part | Size | Count | Source |
|---|---|---|---|
| C-channel, 1x2x1 style, brand new and straight | 35 holes (full length) on the style B outer channel; others not counted | 4 (2 per side) | (photo PXL_20261105_010139250, PXL_20261105_015019797); profile and 35-hole count (estimated from photo PXL_20261105_015019797, counted by the notch every 5 holes) |
| Cross brace between the two sides | length not given | 2 per stage (about 4 total) | (estimated from photo PXL_20261105_010220167) |
| Bearing flat, black, 3 holes (style A guide and hard stop) | 3-hole | 2 (one per side) | (photo PXL_20261105_010147952, PXL_20261105_010158073) |
| Spacer on the bearing flat's top screw (style A) | thickness not given | 2 | (video 0:28); (estimated from photo PXL_20261105_010158073) |
| Black square plastic guide with a hex pocket (style B) | kit part | about 5 per side | (video 1:49); count (estimated from photo PXL_20261105_015019797) |
| Screws and keps nuts | 8-32 assumed | as needed | (photo PXL_20261105_010147952); thread size not confirmed |
| Light oil, e.g. 3-in-One, or grease | — | a little | (video 4:20; photo PXL_20261105_010147952) |
| Paper towel | — | 1 | (video 4:20) |
| String (Kevlar suggested), pulleys, motor | not given | not given | (video 6:57, 7:18); not in any photo |

## Build steps

### Before you start

1. Pick the straightest C-channels you have. New out of the box is best. Even a small bend causes a lot of friction (video 3:35).
2. Our tip, not from the video: lay each channel on a flat table and look down its length. Set aside any that rock or bow.

### Style A: sliding on top

3. Take the fixed (outer) channel. In the photos the slide lies flat on a desk, with each channel standing on its edge and the open sides facing in toward the middle of the frame (photo PXL_20261105_010139250).
4. Stack the moving channel on the fixed one so the two slide on their flange surfaces, "on top of each other" (video 0:15–0:19; photo PXL_20261105_010158073).
5. Near the end of the fixed channel, bolt a 3-hole bearing flat to the fixed channel's face. Use the bottom two holes with keps nuts (photo PXL_20261105_010147952, PXL_20261105_010158073).
6. Put a screw with a spacer in the bearing flat's top hole. It should sit over the moving channel's edge and hold it in (video 0:24; estimated from photo PXL_20261105_010158073). He says the spacer happens to give "just the perfect distance" with a little wiggle room (video 0:30).
7. Do the same on the other side.
8. Add cross braces between the left and right fixed channels, and between the left and right moving channels (photo PXL_20261105_010220167). Keep the frame square.
9. Add hard stops at the top and bottom of the travel (video 0:39). The bearing flat itself acts as one stop in the photos (estimated from photo PXL_20261105_010220167).
10. Add more stages the same way if you need more height (video 0:47).

### Style B: interlocking

11. Take the fixed channel. Its exact orientation is hard to read from the photos; see Open questions.
12. Bolt the black square guides to one channel's face, close to its flange. A screw goes through each guide's hex pocket (photo PXL_20261105_015122531). Space them along the full length. He used about 5 per side and says you could use more (video 2:11; estimated from photo PXL_20261105_015019797).
13. Slide the other channel's edge into the gap between the guides and the first channel's edge. He says the C-channel fits "just like perfectly" in that gap (video 1:59–2:06; photo PXL_20261105_015127226).
14. Add a bearing flat at one end as a hard stop (estimated from photo PXL_20261105_015019797, left end).
15. Add cross braces on each stage (photo PXL_20261105_015029829).
16. Add top and bottom hard stops. Watch for screw heads hitting the other channel (video 2:56).

### Both styles: oil it

17. Put a few drops of oil on a paper towel. Grease works too, but picks up more dust (video 4:20).
18. Rub it on part of the sliding faces. Not the whole length (video 4:40).
19. Slide the stage back and forth "like a hundred times" to spread it (video 4:44). Add more oil if needed.
20. Do this on every stage (video 4:56).

### Rigging (idea only; no photos)

21. Cascade: tie a string from each stage to the next one so each stage pulls the next one up (video 5:53).
22. Continuous: run one string from the motor, around every stage, and back to the motor (video 6:09).
23. Mount pulleys right on the stage ends (video 7:18). Top only if gravity brings it down. Top and bottom if you power it down (video 7:26).

## Tuning and failure tips

- **Gravity test.** Hold the slide up and let go. It should slide down on its own. If you have to force it, there is too much friction (video 3:52, 4:09; clip PXL_20261105_015103452.mp4).
- **Bent channel.** If one spot binds, swap that channel for a new one (video 3:38).
- **Side play.** Keep side-to-side wiggle as small as you can. Some wiggle is needed or it will bind. Aim for "a tiny bit" (video 5:19–5:44). Clips PXL_20261105_010158921.TS.mp4 and PXL_20261105_015050850.mp4 show the slides moving.
- **String stretch.** Use Kevlar so it stays tight (video 6:57). With cascade you can tune the stretch on each string on its own (video 6:50).
- **String falls off.** If it drops too fast on the way down, the string can come off the pulleys. Slow it down when you practice (video 7:40).
- **Oil vs grease.** Oil collects less dust (video 4:25).

## Photo index

| File | What it shows |
|---|---|
| [PXL_20261105_010139250.jpg](photos/PXL_20261105_010139250.jpg) | Style A, whole slide, collapsed |
| [PXL_20261105_010147952.jpg](photos/PXL_20261105_010147952.jpg) | Style A, bearing flat guide close-up; oil bottle |
| [PXL_20261105_010158073.jpg](photos/PXL_20261105_010158073.jpg) | Style A, bearing flat from the end, top screw with spacer |
| [PXL_20261105_010158921.TS.mp4](photos/PXL_20261105_010158921.TS.mp4) | Style A sliding (3 s clip) |
| [PXL_20261105_010220167.jpg](photos/PXL_20261105_010220167.jpg) | Style A, extended |
| [PXL_20261105_015019797.MP.jpg](photos/PXL_20261105_015019797.MP.jpg) | Style B, side view, black square guides |
| [PXL_20261105_015029829.jpg](photos/PXL_20261105_015029829.jpg) | Style B, extended |
| [PXL_20261105_015050850.mp4](photos/PXL_20261105_015050850.mp4) | Style B sliding (7 s clip) |
| [PXL_20261105_015103452.mp4](photos/PXL_20261105_015103452.mp4) | Slide held upright, falling under gravity (3 s clip) |
| [PXL_20261105_015122531.jpg](photos/PXL_20261105_015122531.jpg) | Style B, guide close-up from above |
| [PXL_20261105_015127226.jpg](photos/PXL_20261105_015127226.jpg) | Style B, low angle along the channel |
| [PXL_20261105_015137703.jpg](photos/PXL_20261105_015137703.jpg) | Both styles side by side |

## Open questions

1. Channel lengths. Not in the video. One channel in PXL_20261105_015019797 counts to 35 holes, but that is a rough photo count. The other channels were not counted. Pick lengths for your own robot.
2. Style B orientation. The photos do not clearly show which channel the guides bolt to, or which way each channel faces. Test-fit with real parts before you build a full stage.
3. Exact name of the black square guide in style B. It looks like a square plastic plate with a hex nut pocket. He only calls it a piece "from the claw bot, hero bot kit" (video 1:49). Check against the kit parts list.
4. Spacer thickness on the style A bearing flat screw. Not stated. Not clear in the photos.
5. What the cross braces are. They look like long round standoffs or shafts with black ends (photo PXL_20261105_010139250). Not confirmed.
6. Screw size and length. Assumed standard 8-32. Not checked.
7. Motor, cartridge, pulley or sprocket size, string type and length, gear ratio. Not given. Only "Kevlar" is mentioned (video 6:57).
8. Rubber bands. Not mentioned and not shown.
9. Where on each stage the string ties off for cascade. Not shown.
10. Number of stages for the Override robot. The prototypes are 2 stages. He says you can add as many as you want (video 0:47).
11. The video says more photos are on his site (description link site.roboticscoaching.com/elevator). It sits behind an email signup. We did not open it. It may have the rigging photos.
12. The video mentions hard stops "up there" and "down here" (video 0:39) but the photos only clearly show the bearing flat stop. Where the second stop goes is not clear.
