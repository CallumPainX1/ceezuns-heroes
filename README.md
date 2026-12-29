<!-- Made by tools/github/make_page.mjs from the words of the in-game menu. Change the words there, not here. -->
<div align="center">

<img src="images/banner.png" alt="Ceezun's Heroes" width="100%">

# Ceezun's Heroes

**18 heroes, one mod, one jar.** Find their powers in your world, collect the Infinity Stones and stop another Earth from falling on yours.

[![Latest version](https://img.shields.io/github/v/release/CallumPainX1/ceezuns-heroes?style=for-the-badge&label=version&color=e62429)](https://github.com/CallumPainX1/ceezuns-heroes/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/CallumPainX1/ceezuns-heroes/total?style=for-the-badge&color=f0a030)](https://github.com/CallumPainX1/ceezuns-heroes/releases)
![Minecraft 26.3](https://img.shields.io/badge/minecraft-26.3-3c8527?style=for-the-badge)
![Fabric](https://img.shields.io/badge/loader-fabric-dbb68a?style=for-the-badge)

### [⬇ Download the latest version](https://github.com/CallumPainX1/ceezuns-heroes/releases/latest/download/ceezuns_heroes.jar)

[Install](#install) · [Heroes](#the-heroes) · [Infinity Saga](#the-infinity-saga) · [Incursions](#incursions) · [Items](#items) · [Commands](#commands) · [Questions](#questions)

</div>

<table>
<tr><td width="50%"><img src="images/shots/incursion.jpg" alt="Another Earth over yours: an incursion"><br><sub>Another Earth over yours: an incursion</sub></td><td width="50%"><img src="images/shots/war-machine.jpg" alt="War Machine marks his targets"><br><sub>War Machine marks his targets</sub></td></tr>
<tr><td width="50%"><img src="images/shots/panther-temple.jpg" alt="The Panther Temple"><br><sub>The Panther Temple</sub></td><td width="50%"><img src="images/shots/gamma-lab.jpg" alt="The Gamma Lab"><br><sub>The Gamma Lab</sub></td></tr>
<tr><td width="50%"><img src="images/shots/card-house.jpg" alt="Gambit's card house"><br><sub>Gambit's card house</sub></td><td width="50%"><img src="images/shots/menu.jpg" alt="Every hero is explained in the game"><br><sub>Every hero is explained in the game</sub></td></tr>
</table>

## Install

<p align="center"><img src="images/section-install.png" alt="install" width="100%"></p>

1. Install **Java 25** or newer if your launcher does not bring its own, and [Fabric Loader](https://fabricmc.net/use/installer/) for **Minecraft 26.3**.
2. Put [Fabric API](https://modrinth.com/mod/fabric-api) for 26.3 in your `mods` folder.
3. [Download Ceezun's Heroes](https://github.com/CallumPainX1/ceezuns-heroes/releases/latest/download/ceezuns_heroes.jar) and put it in the same folder.
4. Start the game. **Ceezun's Heroes** on the pause screen opens the menu with every hero, quest and item.

<details>
<summary><b>Where is my mods folder?</b></summary>

- **Windows:** press <kbd>Win</kbd> + <kbd>R</kbd>, type `%appdata%\.minecraft\mods` and press Enter
- **Mac:** `~/Library/Application Support/minecraft/mods`
- **Linux:** `~/.minecraft/mods`
- **CurseForge, Modrinth and other launchers:** open the profile, then its folder, then `mods`

</details>

### It keeps itself up to date

When the game starts, the mod looks here for a newer version, downloads it in the background and puts it in place once you close the game. The next time you play, you have it. It tells you when it does.

To turn that off, set `"autoUpdate"` to `false` in `config/ceezuns_heroes_update.json`.

### Playing with friends

The server and everybody on it need the mod, all in the **same version**. Servers update themselves in the same way, when they are restarted.

## The heroes

<p align="center"><img src="images/section-heroes.png" alt="the heroes" width="100%"></p>

You are one hero at a time: a new power takes the old one away. Every hero locks on to whoever is nearest to your crosshair, and the abilities are always on the same keys:

| <kbd>R</kbd> | <kbd>Right click</kbd> | <kbd>V</kbd> | <kbd>Z</kbd> | <kbd>B</kbd> | <kbd>G</kbd> | <kbd>U</kbd> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Ability 1 | Ability 2 | Ability 3 | Ability 4 | Ability 5 | Sixth ability, for those who have one | Suit on and off |

Change them under Options → Controls. The ones on this page are the ones it comes with.

<table>
<tr><td width="33%" align="center"><a href="#spider-man"><img src="images/heroes/spiderman.png" alt="Spider-Man"></a><br><b>Spider-Man</b><br><sub>Bitten by a radioactive spider</sub></td><td width="33%" align="center"><a href="#spider-man-1127"><img src="images/heroes/spiderman1127.png" alt="Spider-Man 1127"></a><br><b>Spider-Man 1127</b><br><sub>The spider that bit the wrong universe</sub></td><td width="33%" align="center"><a href="#miles-morales"><img src="images/heroes/milesmorales.png" alt="Miles Morales"></a><br><b>Miles Morales</b><br><sub>Anyone can wear the mask</sub></td></tr>
<tr><td width="33%" align="center"><a href="#insomniac-spider-man"><img src="images/heroes/insomniacspiderman.png" alt="Insomniac Spider-Man"></a><br><b>Insomniac Spider-Man</b><br><sub>Be greater</sub></td><td width="33%" align="center"><a href="#iron-man"><img src="images/heroes/ironman.png" alt="Iron Man"></a><br><b>Iron Man</b><br><sub>A flight suit powered by the Reactor</sub></td><td width="33%" align="center"><a href="#war-machine"><img src="images/heroes/warmachine.png" alt="War Machine"></a><br><b>War Machine</b><br><sub>Tony Stark's tech, painted for war</sub></td></tr>
<tr><td width="33%" align="center"><a href="#dr-doom"><img src="images/heroes/drdoommod.png" alt="Dr Doom"></a><br><b>Dr Doom</b><br><sub>Sorcerer-king in an iron mask</sub></td><td width="33%" align="center"><a href="#stormbreaker"><img src="images/heroes/thors_weapons.png" alt="Stormbreaker"></a><br><b>Stormbreaker</b><br><sub>Forged in a dying star</sub></td><td width="33%" align="center"><a href="#thor"><img src="images/heroes/thor.png" alt="Thor"></a><br><b>Thor</b><br><sub>Whosoever holds this hammer</sub></td></tr>
<tr><td width="33%" align="center"><a href="#wolverine"><img src="images/heroes/wolverine.png" alt="Wolverine"></a><br><b>Wolverine</b><br><sub>He always heals</sub></td><td width="33%" align="center"><a href="#deadpool"><img src="images/heroes/deadpool.png" alt="Deadpool"></a><br><b>Deadpool</b><br><sub>He knows he is in a game</sub></td><td width="33%" align="center"><a href="#hulk"><img src="images/heroes/hulk.png" alt="Hulk"></a><br><b>Hulk</b><br><sub>The angrier he gets, the harder he hits</sub></td></tr>
<tr><td width="33%" align="center"><a href="#captain-america"><img src="images/heroes/captainamerica.png" alt="Captain America"></a><br><b>Captain America</b><br><sub>The shield always comes back</sub></td><td width="33%" align="center"><a href="#doctor-strange"><img src="images/heroes/strange.png" alt="Doctor Strange"></a><br><b>Doctor Strange</b><br><sub>Master of the mystic arts</sub></td><td width="33%" align="center"><a href="#black-panther"><img src="images/heroes/panther.png" alt="Black Panther"></a><br><b>Black Panther</b><br><sub>The suit remembers every hit</sub></td></tr>
<tr><td width="33%" align="center"><a href="#gambit"><img src="images/heroes/gambit.png" alt="Gambit"></a><br><b>Gambit</b><br><sub>Stick them with cards. Snap your fingers.</sub></td><td width="33%" align="center"><a href="#ant-man"><img src="images/heroes/antman.png" alt="Ant-Man"></a><br><b>Ant-Man</b><br><sub>Any size he likes</sub></td><td width="33%" align="center"><a href="#god-emperor-doom"><img src="images/heroes/godemperordoom.png" alt="God Emperor Doom"></a><br><b>God Emperor Doom</b><br><sub>He sits above every world</sub></td></tr>
</table>

### Spider-Man

<img src="images/heroes/spiderman.png" alt="Spider-Man" width="100%">

> Agile, 24 hearts. Fast, hard to catch and hardly ever on the ground. He swings, sticks to walls and ties people up in webs.

**Where:** Find a laboratory in forests, plains, savannas, taigas or deserts. Upstairs, behind the iron door with the warning stripes, right click the spider in its glass case. Its bite makes you one of the Spider-Men at random: you cannot choose which.

<details>
<summary><b>🕷️ Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Puts the suit on, or takes it off. |
| <kbd>R</kbd> | **Latch Leap** | Webs a target up to 30 blocks away and flies at it feet first. Hits whoever stands next to it as well. 2 hearts. |
| <kbd>Right click</kbd> | **Web Swing** | Hold it with an empty hand to swing, and let go to fly on. Tap it for a web zip: a web from each hand yanks you forward, and you keep the speed. Steer with the movement keys, and jump to reel yourself in. Hang still for a few seconds and you turn upside down; you can sway gently like that, and a fast swing or letting go flips you upright. |
| <kbd>V</kbd> | **Web Pull** | Yanks a target, or dropped items, to you. 2 hearts. |
| <kbd>Z</kbd> | **Web Up** | Sticks a target to the ground for 4 seconds, and a player for 1. Whoever is flying falls out of the sky. |
| <kbd>B</kbd> | **Spider Sense** | For 2 seconds everything near you slows right down, and threats glow red. Creatures cannot hit you; other players still can. |
| Always on | **Wall Crawling** | Swing into a wall and you stick to it. Crawl with the movement keys, jump to leap off, sneak to let go. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for a laboratory in forests, plains, savannas, taigas or deserts.
2. Go upstairs, through the iron door with the warning stripes.
3. Right click the spider in its glass case.
4. Press <kbd>U</kbd> to suit up.

**Losing it:** Becoming another hero takes the powers away, and the spider is back in its case.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Spider-Man 1127

<img src="images/heroes/spiderman1127.png" alt="Spider-Man 1127" width="100%">

> Agile, 24 hearts. Not the friendly one. He swings like a wrecking ball, holds his poses in the air and hits very, very hard. Every move sets up the next.

**Where:** Find a laboratory in forests, plains, savannas, taigas or deserts. Upstairs, behind the iron door with the warning stripes, right click the spider in its glass case. Its bite makes you one of the Spider-Men at random: you cannot choose which.

<details>
<summary><b>🕸️ Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Puts the suit on, or takes it off. |
| <kbd>R</kbd> | **Uppercut** | Swings at a target up to 30 blocks away and punches it straight up into the air. You go up after it, ready for the next move. 2 hearts at most. |
| <kbd>Right click</kbd> | **Web Swing** | Hold it with an empty hand to swing, and let go to fly on. Tap it for a web zip. He is heavier than the other Spider-Man: he falls faster, turns wider and gets thrown further. |
| <kbd>V</kbd> | **Web Slam** | Webs a target, hauls it up over your head, spins it round and round and slams it into the ground in front of you. Hurts whoever stands where it lands. 2 hearts at most. |
| <kbd>Z</kbd> | **Drive-by Kick** | Locks on up to 30 blocks away, swings in from the side and kicks the target flying, and you keep going. 3 hearts at most. |
| <kbd>B</kbd> | **Meteor Drop** | Only in the air. Webs the ground and yanks you down fists first. The higher you were, the harder and wider it hits, and anybody in the air near you is taken down with you. 3 hearts at most. |
| Always on | **Combos** | Every different move that hits the same target within 5 seconds of the last makes the next one 25% stronger. Try Uppercut, Web Slam and Drive-by Kick, or Uppercut and then Meteor Drop. |
| Always on | **Wall Crawling** | Swing into a wall and you stick to it. Crawl with the movement keys, jump to leap off, sneak to let go. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for a laboratory in forests, plains, savannas, taigas or deserts.
2. Go upstairs, through the iron door with the warning stripes.
3. Right click the spider in its glass case.
4. Press <kbd>U</kbd> to suit up.

**Losing it:** Becoming another hero takes the powers away, and the spider is back in its case. Its next bite is random again.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Miles Morales

<img src="images/heroes/milesmorales.png" alt="Miles Morales" width="100%">

> Agile, 24 hearts. A fast street fighter who stays right in your face. Red and pink electricity runs through his fists and his feet, and every blow leads into the next one.

**Where:** Find a laboratory in forests, plains, savannas, taigas or deserts. Upstairs, behind the iron door with the warning stripes, right click the spider in its glass case. Its bite makes you one of the Spider-Men at random: you cannot choose which.

<details>
<summary><b>⚡ Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Puts the suit on, or takes it off. |
| <kbd>Left click</kbd> | **Venom Fists** | With an empty hand, four clicks are four different blows: a jab, a cross, a spinning kick, and an electric palm that knocks them back. You step in on your own from 5 blocks away. Wait more than a second and it starts over with the jab. |
| <kbd>Right click</kbd> | **Web Swing** | Hold it with an empty hand to swing, and let go to fly on, twisting as you go. Tap it for a web zip. Steer with the movement keys, and jump to reel yourself in. |
| <kbd>R</kbd> | **Flurry** | Dashes to a target up to 16 blocks away and hits it six times, faster than anybody can block. It does 2 hearts, and the last one leaves them staggering for over a second. |
| <kbd>V</kbd> | **Web Dropkick** | Webs the chest of a target up to 28 blocks away and pulls you in feet first for 2 hearts. If it sends them into a wall, they are stunned for a moment. This is how you start a fight. |
| <kbd>Z</kbd> | **Counter** | You raise your guard for a second. If somebody hits you in that time, it does nothing to you: you slip behind them and drive an elbow into them for 1 heart, and they are stunned for a moment. If nothing comes, you can try again after 20 seconds. Hitting somebody yourself lowers your guard. |
| <kbd>G</kbd> | **Leg Sweep** | Spins low over the ground and takes the legs from everybody around you, for 1 heart. They lie on the floor for a moment, and the next blow that hits them there does 50% more. From up to 12 blocks away you slide in to your target first. |
| <kbd>B</kbd> | **Venom Punch** | Teleports you right to a target up to 20 blocks away, so it cannot miss, and puts everything into one electric punch. It does 2 hearts, or 3 if they are on the floor, and sends them flying. |
| Always on | **Full Combo** | Web Dropkick to get to them, then left clicks. Flurry while they are close, and as they stagger, Leg Sweep to put them on the floor. Finish with the Venom Punch, which hits half as hard again down there. Press the next key a moment early and it follows as soon as it can. If they hit back, Counter. |
| Always on | **Wall Crawling** | Swing into a wall and you stick to it. Crawl with the movement keys, jump to leap off, sneak to let go. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for a laboratory in forests, plains, savannas, taigas or deserts.
2. Go upstairs, through the iron door with the warning stripes.
3. Right click the spider in its glass case.
4. Press <kbd>U</kbd> to suit up.

**Losing it:** Becoming another hero takes the powers away, and the spider is back in its case. Its next bite is random again.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Insomniac Spider-Man

<img src="images/heroes/insomniacspiderman.png" alt="Insomniac Spider-Man" width="100%">

> Agile, 24 hearts. He takes one of them up into the air and does not let them down until he is done, and four metal arms on his back take care of the rest. Made for fighting a whole crowd at once.

**Where:** Find a laboratory in forests, plains, savannas, taigas or deserts. Upstairs, behind the iron door with the warning stripes, right click the spider in its glass case. Its bite makes you one of the Spider-Men at random: you cannot choose which.

<details>
<summary><b>🕷️ Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Puts the suit on, or takes it off. |
| <kbd>Left click</kbd> | **Air Combo** | With an empty hand, keep clicking: two punches, then an uppercut that takes you both up into the air. Up there you hit them four more times, and the last one smashes them into the ground. As long as you go on hitting, neither of you comes down. |
| <kbd>Right click</kbd> | **Web Swing** | Hold it with an empty hand to swing, and let go to fly on. You are faster than the other Spider-Men, you flip off your webs, and you dive head first on the way down. Tap it for a web zip. Steer with the movement keys, and jump to reel yourself in. |
| <kbd>R</kbd> | **Web Strike** | Zips to a target up to 28 blocks away, kicks it for 2 hearts and flips off again, leaving both of you in the air for the Air Combo. Every 6 seconds. |
| <kbd>V</kbd> | **Spider-Rush** | The metal arms carry you forward for up to 20 blocks, straight through everybody in the way, for 2 hearts each. Locked on to somebody, you follow them. Small walls do not stop you. |
| <kbd>Z</kbd> | **Spider-Whiplash** | The arms grab as many as 6 people within 7 blocks, throw them up over your head and slam them into the ground, for 2 hearts each. It works in the air too, and is a good way to bring somebody down. |
| <kbd>G</kbd> | **Spider-Shock** | The arms shoot out at your target and as many as 3 others in front of you, up to 16 blocks away, and electrocute them: 1 heart each, and stunned for 2 seconds (players for less than one). Then they are pulled closer. |
| <kbd>B</kbd> | **Spider-Barrage** | You slide in from up to 12 blocks away, and all four arms go wild on everybody in front of you: eight blows, together 3 hearts each, and the last one sends them flying. |
| Always on | **Full Combo** | Web Strike to get to them, then left clicks to beat them up in the air, and Spider-Whiplash to slam them down. Against many: Spider-Shock to stun them and pull them together, Spider-Rush through all of them, and Spider-Barrage to finish. Press the next key a moment early and it follows as soon as it can. |
| Always on | **Wall Crawling** | Swing into a wall and you stick to it. Crawl with the movement keys, jump to leap off, sneak to let go. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for a laboratory in forests, plains, savannas, taigas or deserts.
2. Go upstairs, through the iron door with the warning stripes.
3. Right click the spider in its glass case.
4. Press <kbd>U</kbd> to suit up.

**Losing it:** Becoming another hero takes the powers away, and the spider is back in its case. Its next bite is random again.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Iron Man

<img src="images/heroes/ironman.png" alt="Iron Man" width="100%">

> Blaster, 26 hearts. The only suit that shows you the world through its helmet. It flies, and it hits hard from far away.

**Where:** Find the crashed escape pod, 1,000 to 4,000 blocks from where the world starts. Look for the smoke and the red beacon, then right click the suit.

<details>
<summary><b>🚀 Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Builds the suit around you, or takes it off. You need the Reactor on you. It repairs you once nothing has hurt you for 8 seconds. |
| <kbd>R</kbd> | **Wrist Rocket** | A rocket off the wrist that chases whoever is in the brackets. 4 hearts. |
| <kbd>Right click</kbd> | **Repulsor** | Blasts from the palms with an empty hand. There is no cooldown, so keep clicking, but aim well: they only bend a little towards whoever is close to your crosshair. A single blast is light and does not slow anybody down. Keep the button down for a second longer and let go to fire both at once. |
| <kbd>V</kbd> | **Laser** | One press fires a huge red laser for a second. It stays on whoever is in the brackets, wherever they run, and burns through everybody else in the way. Aimed at nobody, it cuts plants, leaves, glass, ice and wood. 4 hearts. |
| <kbd>Z</kbd> | **Catch and Slam** | Fly flat out at whoever is in the brackets, grab them and carry them where you look. Fly them into a wall or the ground, or press it again to dive. You only have them for 2 seconds: after that the suit takes you both down. 2 hearts. |
| <kbd>B</kbd> | **HUD Overload** | Hack whoever is in the brackets. For 4 seconds about half of their attacks go wrong, and they never know which. Does nothing to Doctor Doom, God Emperor Doom or whoever holds the Stormbreaker or an Infinity Stone: there is nothing in them to hack. |
| <kbd>Space ×2</kbd> | **Flight** | Press jump twice to fly. Look where you want to go, sprint to boost, sneak to brake and hover. |
| <kbd>Y</kbd> | **Scanner** | Searches for buildings and biomes, and puts waypoints on your helmet display. Its Music button opens the suit's own speakers: paste a YouTube link and everyone within 48 blocks hears it, no AirPods needed. Its Options button has a switch for night vision and one for every part of the display. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for a crashed escape pod, 1,000 to 4,000 blocks from where the world starts. It has smoke and a red beacon.
2. Right click the suit inside to take the Reactor.
3. Press <kbd>U</kbd> to suit up. Keep the Reactor on you: whoever carries it owns the suit.

**Losing it:** Whoever carries the Reactor owns the suit. Drop it, die or become another hero, and anybody can pick it up.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### War Machine

<img src="images/heroes/warmachine.png" alt="War Machine" width="100%">

> Blaster, 26 hearts. The heavy one. He flies like Iron Man, all in red, but carries far more: a gun on his shoulder, missiles, a sonic cannon and an airstrike. His helmet finds ores, blocks and people.

**Where:** Find the Playboy Mansion, 1,000 to 4,000 blocks from where the world starts. Two beams of light swing over it, red and white, so look for them at a distance. The suit stands behind glass in the showroom beside the drive: right click it.

<details>
<summary><b>💥 Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Builds the suit around you, or takes it off. You need the Reactor on you. It repairs you once nothing has hurt you for 8 seconds. |
| <kbd>R</kbd> | **Missile Barrage** | Pods rise behind your shoulders and mark up to six people near your crosshair. Twelve missiles pour out, shared between them, and chase them down. 3 hearts for all of them. |
| <kbd>Right click</kbd> | **Shoulder Minigun** | Hold right click with anything in your hand and the gun on your shoulder swings out and sprays whoever is in the brackets, following them on its own. You can run, fly and use every other weapon while it fires. Each hit is light and pushes nobody. After 6 seconds it is too hot and needs 4 to cool: the bar under your sight shows how hot it is. |
| <kbd>V</kbd> | **Bunker Buster** | One huge rocket from the tube on your left shoulder. It drills into whatever it hits, or into whoever it hits and goes with them, and a second later it explodes. Blocks are not damaged. 4 hearts. |
| <kbd>Z</kbd> | **Sonic Cannon** | Both gauntlets open and send out a shockwave. It hurts everybody in front of you within 18 blocks, throws them back and slows them for 2 seconds. 1 heart. |
| <kbd>B</kbd> | **Airstrike** | Point at a spot up to 40 blocks away, or at whoever is in the brackets. A second later nine missiles come down in a line across it. The mark follows a locked target, and a few of the missiles go after them. 3 hearts. |
| <kbd>G</kbd> | **Repulsor** | Blasts from the palms with an empty hand. There is no cooldown, so keep tapping, but aim well: they only bend a little towards whoever is close to your crosshair. A single blast is light and does not slow anybody down. Keep the key down for a second longer and let go to fire both at once. |
| <kbd>Space ×2</kbd> | **Flight** | Press jump twice to fly. Look where you want to go, sprint to boost, sneak to brake and hover. |
| <kbd>Y</kbd> | **Scanner** | Opens his own menu. Ores: switch on the ones you want and they light up through walls within 20 blocks. Players: click anybody and a live ping follows them on your display, with their distance and direction. Block ESP: search for any block and see it through walls. The Music button opens the suit's own speakers. The Options button has a switch for night vision and one for every part of the display. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for the Playboy Mansion, 1,000 to 4,000 blocks from where the world starts. It is in open country: plains, meadows, savannas, deserts or light woods.
2. At a distance, watch the sky: a red and a white beam swing over the roof for as long as the suit is there.
3. Go up the drive with the lit edges and in at the open front of the black showroom on the left.
4. Right click the suit in its glass case and stand still while it closes round you.
5. Press <kbd>U</kbd> to take it off or put it on. Keep the red Reactor on you: whoever carries it owns the suit.
6. No luck? If the land was explored before this update, an operator can build one with /ceezunheroes warmachine mansion place.

**Losing it:** Whoever carries War Machine's Reactor owns the suit. Drop it, die or become another hero, and anybody can pick it up.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Dr Doom

<img src="images/heroes/drdoommod.png" alt="Dr Doom" width="100%">

> Blaster, 26 hearts. Magic and armour together. He appears in front of people, drains them and heals himself with it.

**Where:** Find the Doom Mask in a chest of an ancient city. It is rare: about 3 in 100 of the main chests have one. Wear it to become Doom.

<details>
<summary><b>🎭 Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>H</kbd> | **Transform** | Becomes Doom, or powers him down. |
| <kbd>R</kbd> | **Heavy Punch** | Teleports you to whoever you look at, up to 20 blocks away. 1 heart. |
| <kbd>Right click</kbd> | **Beam** | Hold it with an empty hand to charge a beam that keeps on hurting. A quick tap does nothing. 3 hearts for all of it. |
| <kbd>V</kbd> | **Seekers** | Four fast, invisible bolts chase one target and explode on it. They never break blocks. 4 hearts together. |
| <kbd>Z</kbd> | **Health Steal** | Drains whoever you look at for 5 seconds and gives their health to you. Press again to let go. 2 hearts, and you get 1. |
| <kbd>B</kbd> | **Health Refresh** | Four golden hearts at once. |
| <kbd>Left Alt</kbd> | **Thrusters** | Tap for a burst into the air, and keep holding to hover. The bursts recharge. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. You need the Doom Mask. It is only found in ancient cities, and nothing else gives it.
2. Dig deep under mountains, to about Y -50, and look for the deep dark: black sculk with blue lights. Ancient cities lie in it.
3. Open every chest you find there. About 3 in 100 of the main chests hold the mask, so you may need more than one city.
4. Sneak and stay off the sculk. Noise wakes the Warden, and it hits very hard.
5. Wear the mask and press <kbd>H</kbd> to transform.

**Losing it:** Take the mask off and you are yourself again. Becoming another hero drops it on the ground.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Stormbreaker

<img src="images/heroes/thors_weapons.png" alt="Stormbreaker" width="100%">

> All-rounder, 30 hearts. There is one Stormbreaker in the world, and anybody can pick it up. It is a weapon and not a suit. Its powers do nothing while you have a suit on: one hero at a time.

**Where:** Find the storm altar, within about 5,000 blocks of where the world starts. Right click the axe to start pulling it out.

<details>
<summary><b>⚡ Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>Left click</kbd> | **Axe Swings** | Three different swings in a row. The third is a two-handed smash that shocks up to three enemies. |
| <kbd>R</kbd> | **Lightning Strike** | Raise the axe and call a bolt down on whatever you look at. 2 hearts. |
| <kbd>Right click</kbd> | **Lightning Beam** | Hold it for lightning straight out of the axe, which jumps on to two more enemies. 2 hearts. |
| <kbd>V</kbd> | **Throw and Recall** | Throws the axe through up to four enemies. Locked on to somebody, it chases them. Press again while it is flying to call it back. 2 hearts. |
| <kbd>Z</kbd> | **Flight** | The axe pulls you through the air. Look to steer, sprint to go faster, sneak to hover. |
| <kbd>B</kbd> | **Ground Slam** | Lifts you up and shows where you will land. Attack to dive, or sneak to cancel. 3 hearts. |
| Always on | **Odin Force** | Kill the Warden, the Wither and the Ender Dragon with Stormbreaker or Mjolnir: both count towards the same Odin Force. The lightning turns gold and does three times the damage, swings do twice as much, and every ability comes back twice as fast. In a fight with other players it gives you no advantage; against everything else it is as strong as ever. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for the storm altar, within about 5,000 blocks of where the world starts.
2. Right click Stormbreaker to start pulling it out of the altar.
3. Carry it. There is only one, and if you drop it or die, anybody can pick it up.

**Losing it:** If you drop it or die, it lies where it fell and the next person can take it.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Thor

<img src="images/heroes/thor.png" alt="Thor" width="100%">

> All-rounder, 30 hearts. Only somebody worthy can lift that hammer. He fights up close and in the air: every power is one press, and each leaves them right where the next one wants them. With the Odin Force, every power does three times the damage and comes back twice as fast.

**Where:** First be worthy: craft a Rune of Worthiness and right click with it, or defeat 200 mobs with Stormbreaker. Then find the rune site, within about 4,500 blocks of where the world starts, and right click Mjolnir on its stone. Until you are worthy it does not move.

<details>
<summary><b>🔨 Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Lightning puts the suit on you, or takes it off. |
| <kbd>Left click</kbd> | **Hammer Blows** | Left click: one down on them and one back across, with lightning on the head of the hammer. |
| <kbd>Right click</kbd> | **Hammer Hook** | Throws Mjolnir up to 30 blocks. Whoever it hits is dragged back with it and lands right in front of you. Locked on to somebody, it chases them. 1 heart. |
| <kbd>V</kbd> | **Rising Thunder** | An uppercut with the hammer that carries you both about 7 blocks into the air. You stay right beside them on the way up. With nobody there it still takes you up. 2 hearts. |
| <kbd>Z</kbd> | **Lightning Rush** | You turn into lightning and hit them from the right, from the left and from above, in less than a second. They cannot fall while it lasts, and you end up above them. With nobody in the brackets you flash 14 blocks ahead. 2 hearts. |
| <kbd>B</kbd> | **Godfall** | You rise above them and drive them into the ground, hammer first. They can hardly move for 1.5 seconds, and everybody around the crater is hurt and knocked off their feet. The higher up you start, the longer the way down. 3 hearts. |
| <kbd>R</kbd> | **Thunderclap** | Slam your hands together. The shockwave hurts everybody up to 9 blocks in front of you and blasts them away. Good to end a combo, or to get some room. 1 heart. |
| <kbd>G</kbd> | **Wrath of Thunder** | The great one: hold Mjolnir up, and the whole sky comes down on your target, wherever they are by then. Bigger and stronger for every different power that has hit them just before. It takes 60 seconds to come back. 3 hearts. |
| Always on | **Combos** | Hit the same target with different powers, less than 5 seconds apart, and each does 15% more for every other one before it. The lock stays on them wherever you send them, with a small bolt for every power that has hit. You can press the next key a little early, and it follows as soon as you are free. Try this: Hammer Hook, Rising Thunder, Lightning Rush, Godfall, then Wrath of Thunder. Every power works just as well by itself. |
| <kbd>Space ×2</kbd> | **Flight** | With Mjolnir in your hand, press jump twice to fly, and twice again to stop. You fly more than three times as fast as in creative mode, and sprinting doubles that. Jump goes up, sneak goes down. You keep flying while the hammer is thrown. Put it away and you come down unhurt. |
| Always on | **Odin Force** | The same one that Stormbreaker has: kill the Warden, the Wither and the Ender Dragon with either weapon. The lightning turns gold and does three times the damage, blows do twice as much, and every power comes back twice as fast. In a fight with other players it gives you no advantage; against everything else it is as strong as ever. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Be worthy. The quick way is a Rune of Worthiness: craft it and right click with it. The other way is to defeat 200 mobs with Stormbreaker, and Thor's page shows how far you are.
2. Look for the rune site, within about 4,500 blocks of where the world starts. A thin column of light stands over it.
3. Right click Mjolnir. The runes light up one after the other, and it comes with you.

**Losing it:** Becoming another hero takes the suit off you and sends Mjolnir back to its stone. You stay worthy, so you can lift it again. Nobody can keep Mjolnir from you while you are Thor: if you die, it is in your hand again when you respawn, and left on the ground or in a chest it flies back to you after a few seconds. Any ability key pulls it out of your inventory.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Wolverine

<img src="images/heroes/wolverine.png" alt="Wolverine" width="100%">

> Regenerator, 22 hearts. Up close there is nobody worse to meet. He heals by himself, with or without the suit, and survives a killing blow once a minute.

**Where:** Find the abandoned facility in the snow. Take the stairs down to the Weapon X tank and get in.

<details>
<summary><b>🐾 Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Puts the suit on, or takes it off. |
| <kbd>X</kbd> | **Claws** | Claws out or in, with or without the suit. |
| <kbd>R</kbd> | **Berserker Rage** | For 10 seconds you attack twice as fast, move faster and heal with every hit. It does not hurt other players more. |
| <kbd>Right click</kbd> | **Claw Lunge** | With an empty hand, leaps at a target up to 18 blocks away. A kill makes it ready again at once, so hold it to go through a whole group. 2 hearts. |
| <kbd>V</kbd> | **Feral Senses** | For 12 seconds you see everybody through walls, and the trail of where players have walked. |
| <kbd>Z</kbd> | **Tornado Claws** | Drills forward through everybody in the way, and through soft blocks. 2 hearts. |
| <kbd>B</kbd> | **Skewer** | Both sets of claws hold a target for a second and a half, then tear out for 2 hearts. In the air, you both plunge to the ground. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for the abandoned facility in the snow.
2. Heal up first, because the next part hurts.
3. Take the stairs down to the Weapon X tank and get in.
4. Press <kbd>U</kbd> to suit up.

**Losing it:** Becoming another hero takes the powers away, and the tank is whole again.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Deadpool

<img src="images/heroes/deadpool.png" alt="Deadpool" width="100%">

> Regenerator, 22 hearts. Katanas, pistols and no respect for your screen. A killing blow only makes him cross out "You Died", once a minute.

**Where:** Find the apartment building with the neon taco, in plains, meadows, savannas, forests or deserts. His flat is at the top of the stairs. Right click the suit on its rack.

<details>
<summary><b>🌮 Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Puts the suit on, or takes it off. |
| <kbd>Left click</kbd> | **Katanas** | Left click with an empty hand to cut with both katanas. |
| <kbd>R</kbd> | **Maximum Effort** | For 4 seconds you dodge every attack, up to 6 hearts from other players, and every hit is a critical one. Falling, fire and drowning still hurt. |
| <kbd>Right click</kbd> | **Bang Bang** | With an empty hand: two pistols and 12 shots, then a reload. Hold it to keep shooting. |
| <kbd>V</kbd> | **Katana Throw** | Throws both katanas. Press again to zip to the first one thrown, and once more for the second. 3 hearts for both. |
| <kbd>Z</kbd> | **Arm Off** | Cuts off his own arm, which goes and holds on to somebody's face. A new one grows back. 1 heart. |
| <kbd>B</kbd> | **Comic Panel** | Everything around you stops for 2 seconds. Your hits are counted, and all land at once when it ends. 4 hearts at most. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for the apartment building with the neon taco, in plains, meadows, savannas, forests or deserts.
2. Climb the stairs to his flat at the top.
3. Right click the suit on its rack.
4. Press <kbd>U</kbd> to suit up.

**Losing it:** Becoming another hero takes the powers away, and the suit is back on its rack.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Hulk

<img src="images/heroes/hulk.png" alt="Hulk" width="100%">

> Tank, 40 hearts. One and a half times your size, and super fast when he sprints. Fighting and being hurt fill his rage. When it runs out he is Banner again, and worn out for a while.

**Where:** Find the Gamma Lab, half buried in plains, deserts, forests or snow. Go in at the front and pull the lever at the reactor.

<details>
<summary><b>👊 Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Banner and Back** | Turns back into Banner, or into the Hulk again. |
| <kbd>Left click</kbd> | **Punches** | Left click. Slow and heavy: every third punch is with both fists, and hits everybody around as well. Hulk is a wall: he takes far more than anybody else, and hits other players softer. |
| <kbd>R</kbd> | **Hulk Out, Worldbreaker** | As Banner: turns you into the Hulk. As a very angry Hulk: both fists into the ground. 4 hearts. |
| <kbd>Right click</kbd> | **Thunderclap** | With an empty hand: throws mobs back and turns arrows round. 1 heart. |
| <kbd>V</kbd> | **Gamma Leap** | Leaps at whoever has the brackets, up to 30 blocks away, and slams them into the ground. Out of the sky as well, if they are flying. With nobody there he goes just as far, the way you look. 4 hearts. |
| <kbd>Z</kbd> | **Puny God** | Takes somebody by the leg and beats the ground with them. 2 hearts. |
| <kbd>B</kbd> | **Rip and Throw** | Tears a piece out of the ground and throws it. The world itself stays whole. 2 hearts. |
| <kbd>Space</kbd> | **Massive Jump** | Every jump goes about ten blocks up. Jump while you run and it launches you forwards more than forty as well. Coming down hurts everybody around you. The farther you fall, the harder it hits. Sneak and jump for a small hop. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for the Gamma Lab, half buried in plains, deserts, forests or snow.
2. Go in at the front and pull the lever at the reactor.
3. Press <kbd>U</kbd> to turn into the Hulk, and again to turn back.

**Losing it:** Becoming another hero takes the powers away, and the reactor runs again.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Captain America

<img src="images/heroes/captainamerica.png" alt="Captain America" width="100%">

> All-rounder, 30 hearts. Strength and speed. The fewer hearts he has left, the harder he hits and the faster he heals.

**Where:** Find the Ridge Observatory in the mountains and use the storm chamber in the ball. His shield is somewhere else: frozen into a wall in the buried fort, in the snow.

<details>
<summary><b>🛡️ Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Puts the suit on, or takes it off. |
| <kbd>Left click</kbd> | **Fists and Shield** | Left click: a punch, a kick and a shield bash, one after another. |
| <kbd>R</kbd> | **Ricochet** | The shield goes from one enemy to the next, up to five, and back to your arm. The numbers show the order. 3 hearts. |
| <kbd>Right click</kbd> | **Block and Throw** | Hold the shield up to stop whatever comes from in front, and send arrows back. Left click while you block to throw it. The meter under the crosshair shows how much more it can take: 8 hearts, or 4 seconds. When it is empty you cannot block for 18 seconds. |
| <kbd>V</kbd> | **Shield Charge** | Runs behind the shield, and everybody in the way flies aside. 2 hearts. |
| <kbd>Z</kbd> | **Vault Kick** | Both feet into somebody, who flies into the next one. Works without the shield. 2 hearts. |
| <kbd>B</kbd> | **Ground Slam** | Comes down on the ground with the shield and throws back everybody around. 3 hearts. |
| <kbd>G</kbd> | **Shield Parry** | Block a hit from up to 8 blocks away, and the icon lights up for a second. Press it in that time and the shield knocks whoever hit you off balance: they stand still for 1 second and cannot move, hit or use abilities. That is your opening for Vault Kick or Shield Charge. Ready again after 18 seconds. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Go to the mountains and find the Ridge Observatory.
2. Use the storm chamber inside the ball. That gives you his powers.
3. Press <kbd>U</kbd> to suit up.
4. For the shield, go to the snow and find the buried fort. It is frozen into a wall there.

**Losing it:** Becoming another hero puts the suit back in its chamber. The shield is an item, so you keep it.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Doctor Strange

<img src="images/heroes/strange.png" alt="Doctor Strange" width="100%">

> Controller, 30 hearts. Portals, whips of light and a cloak with a mind of its own. He is better at a distance than up close.

**Where:** Find the Turned Library, hanging over a round court in dark, birch and flower forests, swamps or jungles. Climb the stair and use the case with the cloak.

<details>
<summary><b>🔮 Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Weaves the suit on out of the amulet, and off again. |
| <kbd>Left click</kbd> | **Whips** | Left click with an empty hand. They reach farther than an arm. |
| <kbd>R</kbd> | **Portal** | Opens a portal where you look, or behind whoever you are locked on to. Anybody can go through, both ways. Press again to close it. |
| <kbd>Right click</kbd> | **Shields of Light** | Hold it with empty hands. They stop 8 hearts, or last 4 seconds, and then need 18 to come back. You walk slower meanwhile. |
| <kbd>V</kbd> | **Mirror Copies** | Four copies of you go for whoever you are locked on to for 8 seconds. All four together do 4 hearts to a player. Press again to send them at somebody else. |
| <kbd>Z</kbd> | **Turn Back Time** | Takes you back five seconds, to where you were. In a fight it gives back 4 hearts at most. |
| <kbd>B</kbd> | **Whip Slam** | Both whips round somebody, up over your head and down on to the others: 2 hearts. Brings down flyers. |
| <kbd>G</kbd> | **Crimson Bands** | Three red bands close round whoever has the brackets, up to 20 blocks away, and hold them for 2 seconds: they cannot move, hit or use abilities, and if they are flying they come down. Every 18 seconds. |
| <kbd>Space in the air</kbd> | **Cloak** | Press jump in the air and the cloak carries you. Jump rises, sneak sinks, sprint is faster. It also catches you when you fall far. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for the Turned Library, hanging over a round court in dark, birch and flower forests, swamps or jungles.
2. Climb the stair and use the case with the cloak.
3. Press <kbd>U</kbd> to suit up. The first time, you get the Time Stone as well.

**Losing it:** Becoming another hero takes the powers away, and the cloak is back in its case.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Black Panther

<img src="images/heroes/panther.png" alt="Black Panther" width="100%">

> Bruiser, 34 hearts. His suit takes in every blow and gives it all back at once. Without it he still wears the necklace that it comes from.

**Where:** Find the Panther Temple in savannas, jungles, badlands or plains, and walk in through the jaws. Eat the heart-shaped herb in the middle of the hall.

<details>
<summary><b>🐆 Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Runs out of the necklace over your body, and back into it. |
| <kbd>Left click</kbd> | **Claws** | Left click with an empty hand: claws up, claws down, and a kick all the way round. |
| <kbd>R</kbd> | **Kinetic Release** | Lets out everything the suit has taken in, all around you. The fuller it is, the farther and harder it hits. Full, it does 4 hearts, every 30 seconds. |
| <kbd>Right click</kbd> | **Spear** | Throws the spear at whoever you are locked on to. Press again to call it back, and it hurts on its way out. 2 hearts, there and back. |
| <kbd>V</kbd> | **Pounce** | Pins somebody to the ground, rakes them, and springs off backwards. Anybody who is flying is held and raked up in the air. 2 hearts. |
| <kbd>Z</kbd> | **Panther Senses** | Everybody near is outlined through walls, and you are faster. |
| <kbd>B</kbd> | **Brace** | Hold it to cross your arms. Nothing hurts you, and the suit takes it all in, for 8 hearts or 4 seconds. Then it needs 18 seconds; let go early, and only 1. You walk slowly meanwhile. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for the Panther Temple in savannas, jungles, badlands or plains.
2. Walk in through the jaws.
3. Eat the heart-shaped herb in the middle of the hall.
4. Press <kbd>U</kbd> to suit up.

**Losing it:** Becoming another hero takes the powers away, and the herb grows again.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Gambit

<img src="images/heroes/gambit.png" alt="Gambit" width="100%">

> All-rounder, 30 hearts. He charges playing cards with energy until they glow, sticks them to people, and sets them all off at once. He has no shield, no healing and no flight, and without cards on somebody his Snap does nothing.

**Where:** Find the card house, a rose-coloured New Orleans townhouse with black iron balconies, in swamps, forests, meadows or plains. Take the glowing deck from the round table inside.

<details>
<summary><b>🃏 Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Cards run up your body and leave the coat behind. |
| <kbd>Left click</kbd> | **Bo Staff** | Left click with an empty hand or the Bo Staff item: a jab, a sweep, and a spin over your head. |
| <kbd>Right click</kbd> | **Charged Card** | Flicks a glowing card at whoever you are locked on to, up to 30 blocks. It sticks to them. 1 heart, every 4 seconds. |
| <kbd>R</kbd> | **Sleight of Hand** | Spins round somebody close and slips a card onto their back. 1 heart, every 6 seconds. |
| <kbd>V</kbd> | **Staff Vault** | Plants the staff, flies over to them and kicks them with both feet. 1 heart, every 9 seconds. |
| <kbd>Z</kbd> | **Charged Slam** | Drives the staff into the ground, and the blast throws everybody near you up. 2 hearts, every 15 seconds. |
| <kbd>B</kbd> | **Snap** | Click your fingers, and every card you have on anybody explodes: 1 heart for each, up to 3. It knocks flyers out of the air. Every 12 seconds. |
| <kbd>G</kbd> | **Royal Flush** | Throws the whole deck. It whirls round them for 2 seconds and follows them wherever they go. 4 hearts, every 60 seconds. |
| Always on | **How it fits together** | Stick a card on from far away, vault in, slip a second one on, slam them up, throw the third, and Snap. Cards stay on for 6 seconds after the last one landed, everybody can see them glow, and none stick to somebody who is blocking. |

</details>

**Losing it:** Becoming another hero takes the powers away, and the deck goes back on its table.

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### Ant-Man

<img src="images/heroes/antman.png" alt="Ant-Man" width="100%">

> Agile, 24 hearts. Tiny and hard to hit, or five times as tall as a player. The ants help out as well.

**Where:** Find the Pym Lab, a steel and glass ant as big as a house, in plains, forests, taiga, savannas or deserts. Go in under its head and take the tiny suit from the glass case.

<details>
<summary><b>🐜 Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>U</kbd> | **Suit** | Throws the tiny suit up, grows it and steps in. Press again and it shrinks back into your hand. |
| <kbd>Left click</kbd> | **Fists** | Left click with an empty hand: a straight punch, a hook, and an uppercut that you shrink and grow behind. |
| <kbd>R</kbd> | **Shrink** | Small, and back again. You are faster, you hit harder and most mobs miss you. Your first blow while you are small does 2 hearts more, every 6 seconds. |
| <kbd>Right click</kbd> | **Pym Disc** | Makes a target a quarter of its size, slow and weak for 3 seconds. Not the Ender Dragon, the Wither or the Warden. 1 heart. Every 20 seconds. |
| <kbd>V</kbd> | **Giant** | A giant for up to 22 seconds. Long arms, blows that hit everybody around, and a stomp when you land from a jump. The stomp does 3 hearts. |
| <kbd>Z</kbd> | **Flying Ant** | Calls a flying ant and rides it wherever you look. Jump goes up, sneak goes down. Press again to get off. |
| <kbd>B</kbd> | **Ant Swarm** | Your ants swarm over a target, bite it and slow it down. 2 hearts over 6 seconds. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Look for the Pym Lab, a steel and glass ant as big as a house, in plains, forests, taiga, savannas or deserts.
2. Go in under its head.
3. Take the tiny suit from the glass case.
4. Press <kbd>U</kbd> to suit up.

**Losing it:** Becoming another hero takes the powers away, and the suit is back in its case.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

---

### God Emperor Doom

<img src="images/heroes/godemperordoom.png" alt="God Emperor Doom" width="100%">

> Controller, 30 hearts. He brings everybody to their knees, tears the ground out of the earth and rules from a throne room in a world of its own.

**Where:** Stop an incursion. One of the players who fought in it, chosen at random, is given his white mask. Put it on to become him.

<details>
<summary><b>👑 Abilities</b></summary>

| Key | Ability | What it does |
| :---: | --- | --- |
| <kbd>R</kbd> | **Kneel** | Everyone within 30 blocks is forced to their knees. It stops whatever move they are in the middle of. They cannot move or attack for 2 seconds, and whoever flies is pulled down without being hurt by the fall. |
| <kbd>Right click</kbd> | **Judgement** | A white beam from the sky, up to 30 blocks away. It follows them and keeps hitting: 4 hearts for a player. A creature it takes down to 4 hearts, and finishes one that has no more than that. |
| <kbd>V</kbd> | **Doombots** | Touch the ground, and three huge Doombots climb out of white portals and fight for you for 20 seconds. Each has 150 hearts and hits hard enough to send people flying. Look at one and press again to swap places with it. All three together do 6 hearts to a player. |
| <kbd>Z</kbd> | **Stolen Power** | Aim at another hero to take two of their five abilities, chosen at random, for 6 seconds. An evil hero loses the one attack it has. |
| <kbd>B</kbd> | **Battleworld** | Tears the ground for 20 blocks around into the sky with everybody on it. Nobody can leave, and every evil hero and 6 Doombots come for the one you chose, while you float outside and watch. After 5 seconds everything that stands on it starts to fall apart and every cave in it fills up, and within a minute it is flat: nobody can hide. You cannot attack or be hurt until it ends. It lasts until that one is dead or only 2 of the evil heroes are left. Then it breaks, hurts everybody else on it, and the real ground with its buildings is just as it was. All of it together does 6 hearts to a player. |
| <kbd>G</kbd> | **Throne Room** | Takes you to your throne room, where only you can attack, build or use anything. Visitors can only look, and go home when you leave. Press again to go back to where you were. You can leave for it once a minute, and come back any time. |
| <kbd>Space ×2</kbd> | **Flight** | Jump twice to fly, and again to stop. Sprint to go faster. Standing still in the air, he crosses his arms. |
| Always on | **Unbowed** | Always on. When a lot of damage hits him in a few seconds, he blasts everybody around him away and gets 1 heart back, at most every 12 seconds. When something slows or holds him, such as Spider-Man's web, he has a 70% chance to break free. |

</details>

<details>
<summary><b>🗺️ How to get the power, step by step</b></summary>

1. Craft an Incursion Beacon and start an incursion with it. The Incursions page has every step.
2. Fly to the other Earth, break the five anchors and then the core before time runs out.
3. When it is stopped, one of the players who were up there is chosen at random and is given the white mask. If you fight alone, it is always you.
4. It is put in your inventory once you are home again. Keep a slot free for it.
5. Wear it on your head to become God Emperor Doom. Press <kbd>G</kbd> to go to your throne room.

**Losing it:** Take the mask off and you are yourself again. If you die or become another hero it falls to the ground.

</details>

<p align="right"><a href="#ceezuns-heroes">⬆ back to the top</a></p>

## The Infinity Saga

<p align="center"><img src="images/section-saga.png" alt="the infinity saga" width="100%"></p>

1. Do every quest in Avengers, Street Level, Science & Magic and Know Your Enemy. The order is up to you.
2. Each finished quest stays finished, even when you become somebody else or die.
3. When the last one is done, the Infinity Gauntlet is yours.
4. Hold it and use it to set the stones you carry. Sneak and use it to choose the next stone.

| Stone | Power | What it does | Where |
| --- | --- | --- | --- |
| 🔵 **Space** | Teleport | Teleports you to where you look, up to 48 blocks away. Ready again after 6 seconds. | The vault under Captain America's fort |
| 🟡 **Mind** | Mind control | Look at a monster and it fights for you for 30 seconds. Players are dazed instead. Ready again after 30 seconds. | Four guards in Wolverine's facility |
| 🔴 **Reality** | Change what is real | Turns the monster you look at into a chicken. Players float and cannot see. It does not work on bosses, the Warden or named mobs. Ready again after 20 seconds. | Hunt coming soon |
| 🟣 **Power** | Raw power | A huge blast where you look, up to 40 blocks away. It does not break blocks. Ready again after 15 seconds. | Hunt coming soon |
| 🟢 **Time** | Stop time | Freezes every mob and projectile within 14 blocks for 6 seconds. Players are slowed. Ready again after 40 seconds. | Suit up as Dr Strange |
| 🟠 **Soul** | Take life | Takes life from every enemy within 12 blocks and gives you half of it as health. Ready again after 25 seconds. | Hunt coming soon |

These times are for a stone in the gauntlet. In your bare hand a stone takes half as long again. With all six in the gauntlet, each takes only half the time. There is only ever one of each stone in a world.

<details>
<summary><b>🟢 How to get the Time Stone</b></summary>

1. Become Doctor Strange. Science & Magic shows you how.
2. Put his suit on for the first time.
3. The amulet opens and gives you the stone.
4. Hold the gauntlet and use it to set the stone.
5. There is only one in the whole world. If another player has it, you have to get it from them.
6. If it is ever destroyed, the amulet gives a new one the next time Doctor Strange suits up.

</details>

<details>
<summary><b>🔵 How to get the Space Stone</b></summary>

1. Go to Captain America's buried fort in the snow. It is where his shield is frozen into a wall.
2. Blue light shines out of the floor in the middle of the hall. Right click that plate, or stand on it and press <kbd>Sneak</kbd>.
3. The plate sinks and becomes a stair. Go down it, or jump down the well in the middle: you fall slowly.
4. Walk up to the stone. A thief comes out of a gate and takes it.
5. The thief teleports whenever you come close or hit too early. That tires them out.
6. When white rings close in on them they are out of breath. Hit them then. Any attack counts.
7. Dodge the blue beams or hide behind a post, and step out of the ring on the floor before it drops you from the ceiling.
8. Do that three times and they let the stone go. If you die or leave, they put it back and you can try again.
9. There is only one in the whole world. In a group it goes to whoever lands the third hit.
10. If it is ever destroyed, it appears in the vault again and the thief comes back for it.

</details>

<details>
<summary><b>🟡 How to get the Mind Stone</b></summary>

1. Go to Wolverine's abandoned facility in the snow. It is the glass dome with four wings.
2. Somebody floats over the middle of the hall with the stone: the Handler. Nothing can hurt them yet.
3. Gold threads run from the Handler to four guards, one in each wing. Follow a thread to find its guard.
4. Fight each guard until the gold crown breaks. They are not killed, they are free. The top of the screen counts them, 0/4 to 4/4.
5. Gold light on the floor shows where the next blow lands. Step off round marks and out of the arrows, jump over rings, and move once a thin beam stops following you.
6. With all four free, go back to the hall. The Handler wakes up and takes one guard back.
7. Free that guard again. The thread tears and the Handler falls to the floor. When white rings close in on them, hit them. Any attack counts.
8. Do that three times. The third time there are two guards at once.
9. The stone flies into your hands. In a group it goes to whoever lands the third hit.
10. Freed guards stay free if you leave or die. The fight with the Handler starts again from 0/3.
11. There is only one in the whole world. If it is ever destroyed, the Handler has it again and the guards are back under control.

</details>

## Incursions

<p align="center"><img src="images/section-incursions.png" alt="incursions" width="100%"></p>

An incursion never starts by itself: somebody has to bring it down. Stop one, and one of the players who fought in it becomes **God Emperor Doom**.

<details>
<summary><b>🌍 How an incursion works, step by step</b></summary>

1. Craft an Incursion Beacon: obsidian in the corners, diamonds above and below, an ender eye between a lapis block and a redstone block.
2. Hold it and keep <kbd>Right click</kbd> pressed for three seconds. Another Earth comes down where you look, and you have 20 minutes.
3. You have to fly: go straight up out of the sky, then across to the other Earth. Iron Man, Thor, Doctor Strange and Ant-Man on his ant can do it.
4. As soon as one player gets there, everybody on the server is pulled there too, straight on to the ground.
5. Break the five anchors on the other Earth. While a gold shield is up they cannot be hurt.
6. At least three evil heroes with red eyes guard each anchor, and one of them is an elite with a gold ring: twice the health, and two attacks in a row. A red line on you means an attack is coming, and it follows you however fast you go: get behind a wall, or beat them first. Beat one and you have about 14 seconds before the next one comes.
7. Nukes fall all through the fight. You get a warning and a big red ring on the ground: you have four and a half seconds to get out of it, and flying low over it does not help. They come faster, and several at once, the more anchors you break.
8. Then destroy the core in the middle. Elite Evil Doctor Doom is there with at least three others.
9. Every incursion you stop makes the next one harder. More players bring more evil heroes, so go together.
10. Each defends itself: Spider-Man dodges, Captain America blocks from the front, Strange steps through a portal, Doom puts up a green barrier, Black Panther gives stored blows back, and Wolverine and Deadpool heal if you leave them alone. Most of them cannot defend while they wind up an attack, so hit them then. Below half health they hardly rest.
11. If time runs out you wake up on the other Earth with everything you carry. Hold the beacon and sneak there to go home.
12. Stop it, and one of the players who fought up there, chosen at random, is given the mask of God Emperor Doom.

</details>

## Items

- **Stormbreaker**: Whoever carries it has the powers of Thor: lightning, flight and throwing the axe. There is only one in the world.
- **Mjolnir**: Whoever lifts it becomes Thor. Nobody else can move it, wherever it lies. There is only one in the world.
- **Rune of Worthiness**: Right click with it and you are worthy for good, even after you die. From then on you can pick Mjolnir up as easily as Stormbreaker. It is used up.
- **Captain America's shield**: Hold <kbd>Right click</kbd> to block. Anyone can block with it and throw it, but his other moves need his powers. You keep it when you become another hero.
- **Doom Mask**: Wear it to become Doctor Doom, with his beam, seekers, thrusters and Health Steal. Take it off and you are yourself again.
- **God Emperor Doom's mask**: Wear it to become God Emperor Doom. Take it off and you are yourself again.
- **Reactor**: Whoever carries it owns the Iron Man suit. Drop it or lose it, and somebody else can take the suit.
- **War Machine's Reactor**: Whoever carries it owns the War Machine suit. It burns red, so nobody mixes it up with Iron Man's.
- **Incursion Beacon**: Hold <kbd>Right click</kbd> for three seconds to bring another Earth down on yours. It is not used up. On another Earth, hold <kbd>Sneak</kbd> and <kbd>Right click</kbd> to go home.
- **Showcase**: Press <kbd>Right click</kbd> on it to choose what to stow. A suit goes onto the armour stand, and a weapon into a glass case. A stowed suit comes off you with all its powers, so you can stow one and become somebody else. Suit up from the showcase to get it back. If you have another suit by then, the two swap places. It cannot be broken while something is in it, and anybody can use it, so mind who you let in.
- **AirPods**: Press <kbd>Right click</kbd> to open them, paste a YouTube link and press Load. Everyone within 48 blocks hears it at the same moment you do, and it gets quieter the further away they are. They need no AirPods of their own. The music goes on when you close the screen, and pauses if you stop carrying them. Iron Man's suit has them built in: press Music in his scanner. If you play something yourself, you hear yours and not theirs. The Jukebox slider in the sound settings sets how loud it is, and a button in the AirPods screen turns other people's music off. The first time you hear any, the game fetches its music player, about 155 MB. Some videos cannot be played because their owner does not allow it.

They are all in the creative tab **Ceezun's Heroes**.

## Commands

There is one, for operators: `/ceezunheroes`. Press <kbd>Tab</kbd> after it to see what it can do, such as giving a power, taking it away, or placing a building:

```
/ceezunheroes warmachine suit on <player>
/ceezunheroes warmachine mansion place
/ceezunheroes stormbreaker give <player>
/ceezunheroes mjolnir give <player>
/ceezunheroes mjolnir rune <player>
```

## Questions

<details>
<summary><b>I cannot find a building</b></summary>

Buildings only appear in land that nobody has been to yet, so in an older world you have to travel. An operator can also place one with `/ceezunheroes`.

</details>

<details>
<summary><b>The game refuses to start with it</b></summary>

Check that you have Fabric API for Minecraft 26.3, and take out the old separate jars (`spiderman`, `iron_suit`, `drdoommod`, `thors_weapons`, `wolverine`, `airpods`): they are all in this one now.

</details>

<details>
<summary><b>I found something broken</b></summary>

[Tell me about it](https://github.com/CallumPainX1/ceezuns-heroes/issues) with what you did, what happened, and the file `logs/latest.log` from your game folder.

</details>

## Credits

- Stormbreaker and Mjolnir models and textures: **Szombie**
- Shield model and texture: **LynusCorridor6942**
- Music player: [MCEF Modern](https://github.com/DimasKama/mcef-modern), LGPL-2.1

<sub>A fan project, made for fun. It is not made, approved or supported by Marvel, Disney, Mojang or Microsoft, and the characters belong to their owners.</sub>
