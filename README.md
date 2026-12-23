# Hollow Pines

A wordless multiplayer horror game for VR headsets (Meta Quest), computers and phones. You're an ape: in VR you move by swinging your arms, Gorilla Tag style. Everything (the game, three.js, PeerJS, the sounds and the song) is in one file, `index.html`.

**Play:** https://hollow-pines-014d3d0f.deed.page/ (open it in the Quest Browser for VR)

## What's in it

- **The Outpost:** the lobby cabin, with a marimba, a radio, a mirror, the room, colour and graphics panels, and a credits board.
- **The Woods:** a rainy forest and a wandering beast.
- **The Bog:** black water, boardwalks, and a listener that hunts by sound.
- **Black Ice:** a frozen, cracking lake.
- **The Deep:** a cavern and its crawler.
- **The Throat:** tight tunnels, and the lurker.
- **The Run:** outrun a giant down a huge hall until the song ends.
- **Sky Islands:** a trail of floating islands to jump along. Fall off and you start again.
- **Ancient Dunes:** a desert with a pyramid to climb, columns, obelisks and palms.

The maps are joined by stone portals: walk into one to travel to the map on its sign.

Multiplayer works across VR, computer and phone players through PeerJS. Voice chat is optional.

## Controls

- **VR:** swing your arms to move. Your ape arms reach farther than your real ones. A hand grabs a surface only when it pushes into it and lets go when you pull away, so a hard shove down hops you into the air.
- **Computer:** WASD to move, mouse to look, Space to jump, Shift to sprint, C to creep.
- **Phone:** thumbstick on the left, drag to look, tap to interact, and buttons to jump and sprint.

**Volume:** four speaker icons on the lobby's west wall (muted, quiet, medium, loud). It starts at medium and remembers your choice.

Secrets: type 919191 to jump to the Run. 1 2 3 3 2 3 does something else.

## Files

- `index.html`: the whole game.
- `media/`: demo videos of a bot playing every map, on a computer and on a phone.
- `itch/`: the itch.io page kit: cover, screenshots, page text (`itch-page.md`) and a long write-up (`how-it-was-made.md`). For the itch upload, zip `index.html` on its own.

## Credits

- **Game:** Claude (Anthropic)
- **Idea & direction:** the creator
- **Music:** KAIZO BEAST
- **Game testing:** BOB
- **Sound effects:** CC0 recordings from Freesound.org
- **Libraries:** three.js and PeerJS (both MIT licence)

## Multiplayer

- **One big lobby:** you join automatically on your first tap or key press (no player limit). The first player hosts; if the host leaves someone reopens it. The globe button retries.
- **Private rooms:** the keypad's four-colour code, as before.
- Quick play joins strangers, and the mic is on by default.
- Online play uses the public PeerJS cloud and TURN servers. Two players have been tested joining through the real cloud, but from one computer, not from two different networks.
- Other players' voices are twice as loud as before and carry farther.

## VR movement

Hands grab only when pushed into a surface. A weak push does not launch you, so standing still no longer bounces.

## 3D models

There are no model files. Apes, monsters and hands are sculpted by code when the game loads: muscles, bones and carved hollows are blended into one skin, shaded in the creases and tied to the skeleton. Each has a lighter version for when it is far away. This adds about two seconds of loading on a desktop computer.
