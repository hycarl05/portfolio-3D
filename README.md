# Huck the Disc: 3D portfolio

A 3D portfolio built with Three.js and themed around ultimate frisbee. As you scroll, a glowing disc flies down a floodlit night stadium. It stops at stations for About, Skills, Projects, Experience, Values and Contact. The end zone has **Huck Lab**, a small disc-throwing game with real flight physics.

## Run it

It's a single static file. Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Make it yours

All content is plain HTML in `index.html`. Replace the sample name, degree, projects, experience, email and links. The header initials, logo and jumbotron update from the `<h1>` name automatically. Match photos live in `img/` and appear in the About panel and on the jumbotron.

## Features

- Scroll-driven camera and disc flight along Catmull-Rom curves
- Stadium: floodlight beams, crowd with phone lights, jumbotron scoreboard (DEV vs BUGS), bloom
- Skills playbook drawn on the turf as cones and chalk routes
- Stall count that ticks up while you stop scrolling
- Live disc telemetry and a field minimap
- Huck Lab: drag to throw, choose backhand or forehand, hit the rings. Flight uses angle-of-attack lift and drag (Hummel, 2003) plus late fade

## Deploy on GitHub Pages

Settings → Pages → Deploy from branch → `main` / root.
