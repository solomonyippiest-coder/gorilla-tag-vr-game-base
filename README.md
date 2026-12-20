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

- **Quick play:** the globe button on the lobby's north wall (right of the woods door) puts you in a public room. The first player hosts, later players join (up to 8), and if the host leaves someone reopens the room.
- **Private rooms:** the keypad's four-colour code, as before.
- Quick play joins strangers, and the mic is on by default.
- Online play uses the public PeerJS cloud and TURN servers. It has only been tested against a local PeerJS server.

## VR movement

Hands grab only when pushed into a surface. A weak push does not launch you, so standing still no longer bounces.
