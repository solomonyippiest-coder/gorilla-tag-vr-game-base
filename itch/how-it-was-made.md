# Hollow Pines: how it was made, and everything in it

Hollow Pines is a wordless multiplayer horror game that runs in a web browser: on a VR headset, a computer or a phone. It was built by Claude, an AI made by Anthropic, working step by step from one person's ideas, requests and play-testing. There's no game engine like Unity or Unreal behind it. The whole game is a single HTML file, about 3.7 MB, that you can open in a browser.

This is the story of how it came together, and a tour of what's inside.

---

## Part 1: How it was made

### One file, no engine

The first request was simple: a base for a Gorilla Tag-like VR game in one HTML file that a Meta Quest 3 could open easily. That one-file rule stayed for the whole project. Everything lives inside that single page:

- **three.js** (an open-source 3D library) draws the world.
- **WebXR**, built into the Quest Browser, puts you inside it in VR.
- **PeerJS** connects players to each other for multiplayer.
- **Web Audio** plays every sound.

Both libraries are copied into the file itself, so the game never has to download anything else. You can save it, send it, or host it anywhere.

### Nothing borrowed

Early on, the request was to grab Gorilla Tag's assets and modify them. Claude said no, since those belong to the game's studio, and made everything from scratch instead. No 3D models, images or music from other games are in Hollow Pines.

- **Every texture is painted by code.** Bark, leaves, rock, wood planks, log walls, rusted metal, snow, ice, monster skin and bone are all drawn pixel by pixel when the game loads, using math: noise, stripes, cracks and grain. There are no image files.
- **Every model is built from shapes.** The apes, the monsters, the trees, the cabin and the caves are assembled from boxes, cylinders, cones and spheres, then shaped further in code. The cave walls are lumpy because each corner of the rock is pushed inward by a smooth random function. It only ever pushes into the rock, never out, so you can't see through a wall by pressing your face against it.
- **The sounds are real recordings, all public domain (CC0)**, from Freesound.org: rain, wind, crickets, footsteps on wood, grass, mud, snow and ice, roars, screams, drips and frogs. They're compressed and packed inside the page. Until they finish loading, synthesized stand-ins play, so the game is never silent.

### Moving with your arms

In VR you don't use a thumbstick. You put your hands on the ground and push yourself along, swinging your arms like an ape. This is the same idea as Gorilla Tag's movement, written from scratch.

- Your hands collide with the world. When a hand hits something, it stays put and your body moves instead.
- Fling your arms fast and you launch yourself. You can climb walls, jump gaps and scramble up trees.
- You're ape-sized: your head sits low, and your hands reach the floor at about where your hips are in real life.

Making this feel right took real testing. Claude ran the game in Meta's official Quest 3 emulator, with simulated arm swings pushing the virtual ape through the levels. That's how it found that the original jump barriers in the Run were taller than an ape's eye line and the gaps were too wide to clear. Both were cut down to fit an ape.

### No words, anywhere

One rule came in partway through: **no text at all.** Signs became little pictures (a tree, a cave mouth, reeds for the bog, a snowflake for the ice). The settings buttons are icons. The room code for multiplayer is a row of colours, not letters. The only exception is the credits board in the lobby, added later on request.

### Building the scares

Horror was the next big request: a scary game in the spirit of games like Big Scary and Capuchin, but original. Each monster got its own way of hunting you:

- Some **see** you.
- Some **hear** you: footsteps, splashes and voices all count.
- One **follows** you through tunnels too tight to turn around in.

Every one of them has a jumpscare: the screen fills with its face, it screams, and you're sent back to safety. Then came louder footsteps, a scream that tracks where the monster is in 3D, heartbeats that speed up as it gets close, and a red vignette that creeps in from the edges of your view.

### The Run, and its song

The biggest single addition was the Run: a massive hall at the end of the tight tunnels where a huge monster chases you, timed to a song.

- **The monster keeps pace with the music.** It speeds up in the loud parts and eases off in the quiet break.
- **Slowing down is fatal.** If you fall too far behind the pace, it catches up fast.
- **Survive to the end and you're out.** The exit door opens on the song's last beat.

At first Claude wrote an original 190 BPM chase song for it in code: drums, bass, chords and melody all synthesized live. Later, the game's creator added "KAIZO BEAST" as the chase music. The giant now bursts out right on that song's drop, about ten seconds in.

### Everyone can play

The game kept growing in who it could reach:

- **VR:** opening the page in the Quest Browser goes straight into VR.
- **Computers:** keyboard and mouse.
- **Phones and tablets:** a thumbstick for your left thumb, drag to look, and jump and sprint buttons.
- **Multiplayer:** all three kinds of player can share a room. Players connect to each other directly through PeerJS, with no game server in between.
- **Voice:** voice chat is optional, and your ape's mouth moves when you talk.

### Making it fast

When the game felt laggy, Claude measured everything before changing anything. The game's own code turned out to be almost free; nearly all the time went into drawing. The fixes, roughly in order of impact:

1. **Cheaper default graphics.** A bumpy-surface effect alone doubled the cost of every frame, and computers were also drawing at double resolution. Everyone now starts on Medium, without either, which made each frame 5 to 7 times cheaper.
2. **Draw only what you can see.** Forests and caves were being drawn even when they were behind you, or on a different map entirely. The world was cut into 24-metre tiles, and each map only draws its own scenery. That cut the triangles drawn each frame by 55 to 98 percent depending on the area.
3. **Simpler lighting** on most surfaces, with no shine except on the water.
4. **Shaders built up front.** Every shader is prepared while the game loads, so nothing freezes the first time a monster appears.
5. **Automatic resolution.** On computers and phones the game watches its own frame rate and lowers or raises the resolution to stay at 30 fps or better.

### Testing

Claude can't put on a headset, so it tested the game with scripts in a browser running in the cloud:

- **Simulated play:** test scripts walked, crawled, jumped and got caught through every map.
- **Hole checks:** a thousand points were sampled across floors and walls to find gaps you could fall through.
- **Before-and-after screenshots:** every map was compared after each change.
- **VR emulation:** the game ran in Meta's Quest 3 emulator with simulated arm swings.
- **Real touch input:** phone controls were tested with two-finger multitouch.
- **Recorded bot playthroughs:** a bot played every map, and its footage became the demo videos.

Human testing came from BOB.

---

## Part 2: Everything in the game

### The Outpost (the lobby)

A log cabin in the rain, warm and lamplit. Everyone starts here.

- **The marimba:** eight wooden bars along the north wall. Hit them with your hands in VR, or tap or click them, to play a tune.
- **The radio:** a small table radio that plays soft music when you turn it on.
- **The mirror:** it shows your ape and everyone around you. Look into it long enough and sometimes something else is standing right behind you.
- **The panels:**
  - **Room:** host or join a multiplayer room by colour code.
  - **Your colour:** pick your ape's fur colour.
  - **Graphics:** choose Low, Medium or High.
- **The credits board:** who made the game.
- **Four doors:**
  - north to the Woods;
  - west to the Bog;
  - south to Black Ice;
  - east through a rocky annex down to the caves.
- **A hidden stone:** find it and press it, or type 1 2 3 3 2 3 on a keyboard, and something very wrong happens. We won't spoil it.

### The Woods

A dark pine forest in a storm.

- Rain hisses on everything. There's a campfire, fireflies drifting between the trunks, and an owl somewhere.
- **The beast** wanders here between the trees. If it sees you, it comes for you.

### The Bog

A swamp of black water and dead trees.

- Rotten boardwalks on posts cross the water, with a few planks missing and others sagging.
- A stilt hut stands in the middle. You can climb its posts or jump up the crates.
- Frogs croak, bubbles rise, and the water splashes when you step in it.
- **The listener** lives here. It's blind and hunts by sound, so walk softly. Splashing and running draw it straight to you.

### Black Ice

A frozen lake under falling snow, ringed by snow-covered pines.

- Wind howls across the open ice.
- The ice cracks under your feet, louder when you run.
- **Another listener** waits out on the lake.

### The Deep

A huge cavern behind the lobby's rock annex.

- Stalagmites, stone pillars, glowing mushrooms, dripping water and bats.
- Metal tunnels with rusted pipes and flickering lamps run through the rock.
- **The crawler** hunts here: a fast, legless thing that drags itself along on two long arms and shrieks when it finds you.
- A low black hole in the north wall leads to the Throat.

### The Throat

Tunnels so tight you have to crawl.

- It's nearly dark. The walls press in, and roots hang from the ceiling.
- **The lurker** lives in a den down here, red-eyed and patient. Sometimes it follows you.
- As it gets close you'll hear its breathing slow down and deepen, your heartbeat climbs, and red creeps in from the edges of your sight.
- At the end of the tunnels, the space opens up.

### The Run

A vast torchlit hall that twists and turns for almost 600 metres, with gaps to jump and barriers to vault.

- When you step in, the gate slams shut behind you and the song starts.
- On the drop, **the giant** bursts out behind you: a huge head full of teeth and red eyes, dragging itself on enormous arms that slam into the floor.
- Keep moving. It matches the song's pace. Slow down or fall into a gap and it gets you.
- Last until the song ends and a door opens at the far end, back to safety.

Secret: on a keyboard, type **919191** anywhere to jump straight to the start of the Run.

### Your ape

- Furry, with a face that moves. Its mouth opens when you talk on voice chat.
- Pick your fur colour in the lobby.
- High-five or boop other players by touching hands or heads.

### Sound

Almost every sound is a real recording:
- rain on the cabin roof and on the trees;
- different footsteps on wood, grass, mud, snow, ice and rock;
- distant thunder, creaking timber, owls, frogs and dripping caves.

The monsters' sounds are placed in 3D, so you can tell where they are with your ears. That matters, because often you hear them before you see them.

---

## Credits

- **Game:** Claude (Anthropic)
- **Idea & direction:** the creator
- **Music:** KAIZO BEAST, by whoever made it
- **Game testing:** BOB
- **Sound effects:** public domain (CC0) recordings from Freesound.org
- **Libraries:** three.js (MIT licence) and PeerJS (MIT licence)
