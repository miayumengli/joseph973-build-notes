# Ratcheting Claw (Joseph973, VEX Override)

Build notes for the ratcheting claw from Joseph973's video.

- Video: [RATCHETING CLAW Explanation - By Joseph973 | VEX Override](https://www.youtube.com/watch?v=mbBB18LPQ2Y) (3:03, posted 2026-10-16)
- Photos: [Google Drive folder](https://drive.google.com/drive/folders/1NRfsEBwDPu3PkT5ZEpUilkiwnT1Oh-4_), saved in `photos/`

**About the sources.** The video has no build steps and no part numbers. Its captions are auto-generated and read like a machine translation (for example "ratchet pliers", "engine", "unzip"). Times below come from those captions, so treat the wording as rough. I also checked frames from the video itself against the photos. Most numbers here are estimates from the photos. Check them against a real build. See "Open questions" at the end.

How numbers are tagged:
- (video m:ss): said in the video at that time
- (photo Pn): seen in that photo
- (estimated from photo): measured or counted by eye, could be off

## Photos

| Label | File | What it shows |
|---|---|---|
| P1 | [PXL_20261015_204332621.jpg](photos/PXL_20261015_204332621.jpg) | Front view, claw closed. Two wheel stacks. Ratchet gears and pawls at the bottom. |
| P2 | [PXL_20261015_204336356.jpg](photos/PXL_20261015_204336356.jpg) | Back view. Motor on top, two meshed gears, two pivot sprockets, bent mounting bar. |
| P3 | [PXL_20261015_204339069.jpg](photos/PXL_20261015_204339069.jpg) | Three-quarter view from one side. Motor, chain, gears. |
| P4 | [PXL_20261015_204343258.jpg](photos/PXL_20261015_204343258.jpg) | Three-quarter view from the other side. Motor port, motor marked "10L". |
| P5 | [PXL_20261015_204350867.jpg](photos/PXL_20261015_204350867.jpg) | Top-down with the claw on its side. Three wheels per shaft, ratchet gears, motor. |
| P6 | [PXL_20261015_204359289.jpg](photos/PXL_20261015_204359289.jpg) | Claw pushed open by hand. Both arms swung out. Rubber band bundle across the arms. |
| P7 | [PXL_20261015_204407990.jpg](photos/PXL_20261015_204407990.jpg) | Top-down, claw closed. Both chains, arm plates, rubber bands. |
| P8 | [PXL_20261015_204411880.jpg](photos/PXL_20261015_204411880.jpg) | Close-up of one arm: pawl, ratchet gear, band, pivot gear. |
| P9 | [PXL_20261015_204418450.jpg](photos/PXL_20261015_204418450.jpg) | Close-up of the other side: ratchet gear, standoff, large zip ties (these look like the stoppers). |

## What it does

The claw has two arms. Each arm has a vertical shaft with flex wheels on it. One motor does two jobs:

- **Forward:** the wheels on both arms spin inward and pull the game element in, like an intake (video 0:23–0:29).
- **Backward:** a small ratchet on each wheel shaft locks. The wheels can't spin, so the chain swings the whole arm outward. The claw opens (video 0:31–0:51).

A rubber band pulls the arms closed again (video 1:31–1:38).

## How the ratchet works

1. The motor turns one of two gears that mesh with each other. Because they mesh, the two arms always move at the same time, in opposite directions (video 1:12–1:18, photo P2).
2. Each gear shares a pivot axle with a sprocket. A chain runs from that sprocket out to a sprocket on the wheel shaft at the end of the arm (video 1:18–1:21, photos P2, P7).
3. Each arm swings on that same pivot axle (estimated from photo, P6).
4. Each wheel shaft has a small gear at its lower end. A metal pawl on the arm rests on it. A rubber band holds the pawl against the gear (video 1:22–1:29, photos P1, P8).
5. Forward: the pawl clicks over the gear teeth. The wheels spin freely (video 0:40–0:41).
6. Backward: the pawl catches a tooth. Now the wheel shaft is locked to the arm. The chain pull has nowhere to go except to swing the arm, so the claw opens (video 0:42–0:45).

## Parts list

Counts are for the whole claw (two arms). Most sizes are estimates.

| Part | Size | Count | Source |
|---|---|---|---|
| V5 smart motor | 11W body (estimated); cartridge unknown | 1 | photos P2, P4 |
| Large gear, 3D printed | same size on both sides, roughly 36–48 teeth | 2 | photos P2, P6 (tooth count estimated from photo) |
| Sprocket at pivot (looks printed) | unknown teeth | 2 | photos P2, P7 |
| Sprocket on wheel shaft (looks printed) | about the same size as the pivot sprocket | 2 | estimated from photo, P1, P7 |
| Plastic roller chain loop | VEX chain, 6P or 8P not confirmed | 2 | photos P1, P7 |
| Flex wheel, 6-spoke | 2.5 or 3 in (measured about 2.75 in) | 6 (3 per arm) | video 1:55 ("three levels"); size estimated from photo P7 |
| Flex wheel inserts / hubs (look printed) | to fit the shaft | 6 | photos P1, P5 |
| Small ratchet gear | about 12 teeth | 2 (one per wheel shaft) | photos P1, P8, P9 (teeth estimated from photo) |
| Pawl: small bent metal tab | cut from a plate or bar, end bent down | 2 | photos P1, P8 |
| Metal shaft for each wheel stack | looks like thin square shaft; long, about 5–6 in | 2 | estimated from photo, P1 |
| Pivot shafts | short | 2 | photo P2 |
| Spacers along the wheel shaft (look printed) | long | several | photo P1 |
| Shaft collars | standard | at least 2 (top of each wheel shaft) | photos P1, P3 |
| Arm plates / C-channel pieces | about 5–7 holes pivot to wheel shaft | 2 arms | estimated from photos P6, P7 |
| Bearing flats, screws, nyloc nuts, keps nuts | standard | many | photos P2, P6 |
| Standoffs | short and medium | several | photos P6, P9 |
| Flat bar, bent in the middle (mounting / base) | about 10+ holes | 1–2 | photos P2, P6 (hole count estimated from photo) |
| Rubber bands, small | for pawls | 2 or more | video 1:27–1:29, photo P8 |
| Rubber bands, for closing | wrapped around the back of the motor | several | video 1:31–1:38, photos P2, P6, P7 |
| Zip ties, large | used as stoppers | 2 or more | video 1:41; photo P9 (looks like) |
| Zip ties, small | hold bands in place | many | photos P8, P9 |

## Build steps

These steps are worked out from the photos. The video does not give an order.

### 1. Base and gears

1. Build a short base from C-channel or angle. It holds the two pivot axles side by side (photos P2, P6).
2. Put one large gear on each pivot axle. Set the spacing so the two gears mesh (photo P2).
3. Spin one gear by hand. The other should turn the opposite way with no binding.
4. Add the bent flat bar across the back. The middle has a vertical standoff (photo P6). This looks like the mount to the robot. Check how your robot will hold it.

### 2. Motor

1. Mount the motor on top of the base, above the two gears (photos P2, P3, P7). He says the motor turns the two gears (video 1:13–1:15). The photos and video don't show how its shaft connects. The simplest guess is that it drives one of the two pivot axles directly.
2. In the photos the motor is also held by rubber bands wrapped around its body (photos P2, P4). These are the closing bands from step 7, not just motor mounts.
3. Plug in the cable. The port faces outward in photo P4.

### 3. Pivot sprockets

1. Stack one sprocket on each pivot axle, right above the gear (photo P2).
2. The gear and sprocket must turn together. Lock them to the axle.

### 4. Arms

1. Build two arms from plate or C-channel with bearings at both ends (photos P7, P8).
2. One end goes on the pivot axle. The arm must swing freely on it. It should not be locked to the axle (estimated from photo, P6).
3. The other end holds the wheel shaft. Pivot to wheel shaft is about 5–7 holes (2.5–3.5 in) (estimated from photos P6, P7; the two photos disagree).
4. Mirror the second arm.

### 5. Wheel stacks and chain

Do this for each arm.

1. Slide the wheel shaft through the arm's outer bearing.
2. From the bottom up, the stack in photo P1 is: bottom flex wheel, small ratchet gear, arm plate, sprocket, middle flex wheel, long spacer, top flex wheel, shaft collar (photos P1, P3, P5).
3. Wheels sit at three heights (video 1:55). Set the heights to match where your game element is widest or easiest to grip (video 1:57–2:02). The video shows it holding a game element at 2:00–2:06.
4. Wrap a chain from the pivot sprocket to the wheel sprocket (photos P1, P7). Tension it so it doesn't skip when the arm swings.

### 6. Ratchet pawls

Do this for each arm.

1. Make a small pawl from a piece of metal plate. Bend one end down so it can sit on the gear teeth (photos P1, P8).
2. Mount it on a screw near the ratchet gear so it can rock. Photo P8 shows a round spacer under it.
3. Hook a small rubber band so it pulls the pawl onto the gear (video 1:25–1:29, photo P8).
4. Test by hand. Spin the wheel shaft one way: it should click. Spin it the other way: it should lock.
5. Which way locks matters. When the motor runs "open", both pawls must lock. When it runs "intake", both must click. Mirror the pawls left and right.

### 7. Closing bands and stoppers

1. Run rubber bands across both arms so they pull the arms together. Joseph973 wrapped them around the back of the motor (video 1:33–1:38, photos P6, P7).
2. Add large zip ties as stoppers so the arms can't close all the way (video 1:41–1:47, photo P9).
3. Adjust the stoppers so the closed gap is a bit smaller than the game element. The claw should still squeeze tight (video 1:47–1:54).
4. Small zip ties keep the bands from sliding off (photos P8, P9).

### 8. Test

1. Run the motor forward. Both wheel stacks should spin inward. The arms should stay closed.
2. Run it backward. Both pawls should lock and both arms should swing open together.
3. Stop the motor. The bands should pull the arms closed.

## Tuning and failure tips

- **Stoppers.** If the arms close all the way, the claw has trouble grabbing. Leave a gap, but keep it tight (video 1:43–1:54).
- **Wheel height.** Put the three wheel levels where they grip the game element best (video 1:56–2:02).
- **Speed.** The caption here reads "if I rev my 200 rpm, it's faster" (video 2:40–2:44). It's garbled. It may mean his build runs at 200 rpm, or that switching to 200 rpm would make it faster.
- **Size.** He calls it bulky because it needs a lot of flex wheels (video 2:34–2:38).
- **Pawl band.** The pawl is held only by a rubber band (video 1:27). If the claw won't open, check that the band is still pulling the pawl onto the gear.
- **Pawl direction.** If one arm opens and the other spins, that pawl is backward. Flip it.

## Other ways to build it (video 2:10–2:33)

- Replace each chain with a gear train along the arm. The caption says "second gear and third gear down" (video 2:16–2:18), which sounds like pivot gear, middle gear, wheel gear. Put the ratchet on one of those gears.
- Or put the ratchet on the gears at the back.
- He says the gear-train version may be more compact.

## Open questions

1. **Motor cartridge.** Not shown. The motor is marked "10L" (photo P4). It is unclear if that means anything. The 200 rpm line (video 2:40) is garbled and could go either way.
2. **Motor size.** Looks like an 11W motor. Its width is about 2.1 in next to the wheels, which fits an 11W (estimated from photo P7). Not confirmed.
3. **Gear tooth counts.** The two large gears look the same size. Two counts from photos P2 and P6 gave about 36 and about 48, so the real number is unknown. They look 3D printed, so they may not match a stock VEX gear.
4. **Sprocket teeth.** Not readable in the photos. Both sprockets look about the same size.
5. **Chain type.** 6P or 8P not confirmed.
6. **Ratchet gear.** About 12 teeth. Its shape suggests it may be printed. Not confirmed.
7. **Pawl.** The exact part, length, and pivot point are not clear. It looks like a cut and bent metal tab.
8. **Motor coupling.** Not visible in the photos or the video. It may go straight into one pivot axle or drive through another gear.
9. **Arm build.** Hole counts and exact channel/plate sizes are not readable. Pivot-to-shaft measured 2.5 in in one photo and 3.4 in in another.
10. **Wheel size and durometer.** Measured 2.3–3.2 in across three photos. The best one (P7, wheel and flat bar at the same depth) gave 2.75 in. So it is a 2.5 or 3 in flex wheel. Durometer unknown.
11. **Shaft type.** The wheel shafts look like thin square shaft with printed spacers and inserts (photo P1). Not confirmed.
12. **Number and size of closing bands.** Several bands are visible, but the count and size are not clear.
13. **Mounting.** How the claw attaches to the robot is not shown. The bent flat bar with a standoff may be the mount.
14. **Joseph973's own write-up.** The video links to `site.roboticscoaching.com/ratcheting-claw` for photos "and all the details" (video 1:05–1:09). We did not use it; it needs an email signup.
