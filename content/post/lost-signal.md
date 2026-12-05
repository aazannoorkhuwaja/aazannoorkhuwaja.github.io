+++
title = "What Do You Build When the Theme Is ‘Lost’?"
description = "How our team turned a game-jam theme into Lost Signal: Escape Pluto, a three-flight Android adventure drawn entirely in code, and what shipping it to a real phone taught me."
date = 2026-12-04T18:00:00+05:00
showAuthor = false
showTableOfContents = false
showWordCount = false
categories = ["Projects"]
tags = ["Game Development", "Godot", "Android", "Game Jam"]
featureimage = "/img/writing/lost-signal-banner.svg"
featureimagealt = "Cover showing a small icy planet, a drifting astronaut and a broken signal"
articletype = "Project story"
+++

The game opens at night in Pakistan. At SUPARCO Mission Control, the night shift is listening to a routine weather report from Pluto Station when the station falls silent partway through.

Three astronauts launch to find out why. Without the station's landing beacon, they see an ice ridge too late, the hull splits, and the ship's parts scatter across the surface. The astronauts are Abbas Ahmed, Mushaf Ali Mir and me, the three members of our team, **bunyan al marsoos**. We made *Lost Signal: Escape Pluto* for the Coder's Cup '26 game jam.

### Three themes, one idea

The jam gave us three themes: **LOST**, **TINY WORLD** and **DON'T TOUCH**. We chose LOST as our main theme and used the other two to support it.

- **Lost** became the story and the core mechanic. The crew has lost its signal, its route and its ship. You start almost blind, and the first job is to find a torch that brings the map online.
- **Tiny world** became the setting: a small, top-down Pluto of ice ridges, craters and rocks, where every landmark matters because there is so little of it.
- **Don't touch** became the danger: meteors, electrical hazards and fractured ice. Touching them costs a life.

Each of us plays one flight. Abbas has the easy level and five parts to find. I have the medium level, with six parts and three fractured ice patches across the route. Mushaf's hard level has seven parts and six fractures between him and the way home.

### From two prototypes to one game

The first commit in the repository holds two separate Godot prototypes, each a different start on the idea. Within half an hour, one of them had become the game and the other was deleted as superseded. A jam doesn't leave time to keep two directions alive.

### A game drawn entirely in code

There isn't a single image file in the game. The terrain, the crashed ship, the astronaut, the lighting and the heads-up display are all drawn by code, using about a hundred of Godot's 2D drawing calls plus a small fog shader. The sound effects are synthesized, and the text uses Godot's built-in font.

![Lost Signal on a phone: the astronaut follows a scanner line toward the engine core, with the parts counter, lives, mini-map, joystick and SCAN button on screen](/img/writing/lost-signal/first-flight.jpg)

To make being lost something you can actually play, the screen gives you just enough to navigate by. **Gold** marks the next component, **green** is you and **blue** is the ship. The **SCAN** button gives you a bearing to your target, then takes five seconds to recharge.

### The phone was the real opponent

The jam entry had to run on an Android phone held sideways, and most of the early commits are about making that work:

- **A fixed landscape canvas.** The game is designed at 1280 × 720 and scales to fit the screen without stretching.
- **The Compatibility renderer.** It's Godot's OpenGL-based renderer and the safer choice across Android phones.
- **A tougher touch joystick.** A second finger tapping SCAN must not take over the joystick.
- **Fewer draw calls.** Dust that is off-screen is no longer drawn, which matters on low-end phones.

### A bot that plays the whole campaign

One part of the project plays the game by itself. It runs Godot without a window and loads the real game scene. Then it lays a grid over each level, marks live wires, meteor lanes and fractured ice as blocked, and uses A* pathfinding to walk the astronaut to every part and back to the ship.

Along the way it checks the things that are easy to break late in a jam:

- Scores add up across the three flights.
- Replaying a level doesn't count its points twice.
- A second finger doesn't steal the joystick.
- Hazards cost exactly one life and send you back to a safe point.
- Restarting really does reset the game.

After each late change, a single command could replay all three flights and tell us whether something had broken.

Even the gameplay GIF in the README is real. A GitHub Action records it from the actual game rather than from a mock-up.

### What we used

The repository's credits say that ChatGPT and Codex assisted with design, code, the interface, sound generation, testing, Android packaging and documentation. The automated play-through is how we checked that the result held together.

### What I learned

- **Design for the device first.** Every phone problem we fixed early was one we didn't have to fight at the end.
- **A theme is a design constraint, not decoration.** "Lost" decided the controls, the map, the scanner and the story.
- **Automate the boring check.** A bot that plays every level is faster and more thorough than another manual play-through at the end of a jam.

### Play it

[Download the Android APK](https://github.com/aazannoorkhuwaja/lost-signal-escape-pluto/releases/download/pluto-campaign/LostSignal.apk) · [Watch the gameplay video](https://github.com/aazannoorkhuwaja/lost-signal-escape-pluto/releases/download/pluto-campaign/LostSignal-demo.mp4) · [View the repository](https://github.com/aazannoorkhuwaja/lost-signal-escape-pluto)
