# Joseph973 Override mechanisms: build notes

Build notes for four VEX V5RC Override mechanisms. Team 18884G wrote them for review.

## Credit

All designs, videos and photos are by Joseph973. These pages are our notes on his work. We are not affiliated with Joseph973 or VEX Robotics. Watch his videos for the full explanation:

- Ratcheting claw: https://www.youtube.com/watch?v=mbBB18LPQ2Y
- Cascade elevator: https://www.youtube.com/watch?v=mkzAkOmhDP8
- Intake: https://www.youtube.com/watch?v=ckjUo5vu9CU
- Double reverse 4-bar (DR4B): https://www.youtube.com/watch?v=yeSnvilI__k

## What is here

- `index.html`: the landing page.
- `claw/`, `cascade/`, `intake/`, `dr4b/`: one page per mechanism, with a `BUILD.md` and web-size photos.
- `style.css`: one shared stylesheet.

The site is plain HTML. It has no build step.

## Preview locally

From this folder, run:

```
python -m http.server 8000
```

Then open http://localhost:8000 in a browser.
