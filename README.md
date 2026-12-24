# The Adam Parable

**Play it at [adamparable.christmas](https://adamparable.christmas)**

A Christmas present for my brother Adam, Christmas 2026. It's a little first-person game in the style of *The Stanley Parable*, set in a 3D copy of our house. I'm the narrator, and every line is recorded in my own voice.

## The story

It's Christmas morning. Adam wakes up before noon (a miracle), and the house is empty. There's no family and no noise, only the cats. The narrator sends him off to find everyone.

He never finds them. The narrator drops clues that go nowhere: the coats are all still here, and the garage is locked from the inside. Every ending is something dumb that happens instead.

## What's in it

- **The whole house, all three floors**: the top floor, the main floor and the basement, built from my hand-drawn floor plans and photos of every room. Every texture is a photo of the real thing in that spot. Family photos are blurred.
- **92 voice lines**, all recorded on December 24, 2026, with subtitles.
- **10 endings.** Each one has its own title card, and the menu counts how many you've found. Find all ten for one last card.
- **Things you can actually do**: pick up Milo and carry him around (Adam calls him Rufus), get stuck in the upstairs bathroom, open the fridge and the kitchen cupboard, try every locked door, and stand next to the litter boxes for far too long.
- **Doors the narrator admits aren't built**: Alissa's room (a tornado), Adrian's room (he's always asleep in there) and the cantina (bugs).
- It runs in a browser on a computer or a phone, with a title screen, a pause menu and saved progress.

## How to play

- **Computer**: WASD to walk, mouse to look, Shift to hurry, click or E to use things, Esc to pause.
- **Phone**: drag on the left side to walk and on the right side to look. Tap things to use them. There's a pause button in the corner.
- Turn the sound on. Found endings are saved in the browser, and "Reset progress" on the title screen clears them.

<details>
<summary><b>The ten endings (spoilers)</b></summary>

1. **Too Cold**: say yes three times at the front door and go outside in your socks.
2. **Five More Minutes**: get back into bed.
3. **Rufus**: carry Milo back to Adam's room and put him down.
4. **Leftovers**: open the fridge and have some.
5. **New Year's Resolution**: work out with the weights in the basement.
6. **Don't Open the Cantina**: try the cantina door three times.
7. **Nose Blind**: hang around the litter boxes.
8. **Hide and Seek**: stay in the parents' closet.
9. **Just One More Game**: sit down at the PS5 in the game room.
10. **Locked Out**: try all six locked doors.

</details>

## How it was made

I made it over December 21 to 24, 2026, working with Claude (Claude Code) as the programmer. I supplied the floor plans, room photos, inside jokes, script and voice. The script lived in a shared doc where I rewrote every line in my own words, typos included on purpose. The game is built with [three.js](https://threejs.org) and bundled into one self-contained HTML file of about 15 MB, with every texture and voice line inside it.

This repo only holds that finished file (`index.html`). The source is in the `adamParable` project folder on my PC: the code is in `game/src`, the script is `game/script.md` and the recordings are in `game/voice`.

### Updating the site

1. In `adamParable/game`, run `node tools/build.mjs`. That writes a new `adamParable/AdamParable.html`.
2. Copy it over `index.html` in this repo, then commit and push. GitHub Pages updates in a minute or two.
3. If the title screen changed, also run `node tools/site-images.mjs` in `adamParable/game`. It remakes the tab icon (`favicon.png`, `favicon.ico`, `apple-touch-icon.png`) and the link-preview picture (`preview.jpg`) in this repo.

The site is hosted on GitHub Pages. The domain `adamparable.christmas` is registered at Namecheap and has to be renewed every year.

Merry Christmas, Adam.
