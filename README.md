# Heavenly Designs

A visuals, performance and combat plug-in for **LET IT DIE**, built on [Mod Drive 9000](https://github.com/kevinsnagy-del/ModDrive9000). Its options are under **Options, then Mod Drive 9000, then Heavenly Designs**. It works in the base game and in POSTMORTEM.

## Features

### Quality pack
Applied to your game's settings files by the installer (the originals are backed up):
- texture pool 1024 MB;
- 2048 shadows;
- a high-precision lighting buffer (no banding in dark scenes).
- the in-game graphics steps go further: High shadows 2048 instead of 1120, Low anti-aliasing = the best FXAA, High = MLAA;

### Graphics
A page of its own (Heavenly Designs, then Graphics). Every row starts at the game's own setting and changes at once, without a restart:
- **Texture filtering:** sharp (characters, weapons and their detail maps filtered at angles, no hard line where a detail map changes detail level) or the game's own; used from the next start. Each Textures step keeps its own texture sizes.
- **Render resolution:** draw the 3D scene at 90 % down to 50 % for more frames on a weak PC; the HUD stays sharp.
- **Anisotropic filtering**, **temporal anti-aliasing**, **shadow edge quality**, **depth of field**, **draw distance**, **light shafts**, **heat haze**, **glass and effects drawn after the blur**.
- **Lens flares:** off while the fog is on (they show a square in fog), always on, or always off.

The game's own graphics menu still owns anti-aliasing type, ambient occlusion, bloom, shadows, textures, motion blur and vsync.

### Performance
- **Frame-rate cap:** game default, 90, 120, 144, 165, 240 or unlimited. Menus keep their normal speed at any frame rate.

### Faster loading
- A map load waits at most **5 s** for textures instead of 20 s.
- **Faster loading:** a frame cap during loads, so the loading work gets the time instead of drawing.
- **Remember missing localization files:** the game stops looking for the same missing files on every load.
- **Skip package re-verification:** level packages are no longer read twice.
- **Quick server replies:** menus that talk to the game's offline server open faster.

### Skips
- **Skip transition summaries:** the summary screen when you take an escalator continues by itself.

### Loot
- **Instant drops:** a kill drops its reward as the enemy dies, not two seconds later.
- **Reward pickup:** dropped kill coins and SPIRIT fly to you instead of scattering.

### Camera
- **Field of view:** the game's 80 degrees, from 10 narrower to 30 wider.
- **Camera distance:** 70 % to 150 % of the game's distance.
- Aiming, cutscenes and menus keep the game's own camera.
- **Shoulder swap:** while aiming, A (LT + A) moves the camera to the other shoulder; the side is remembered.

### Combat
Each is its own switch:
- **Improved targeting:** the lock-on camera follows the target, and a flick of the right stick (or a mouse swipe) moves the lock to the next enemy. A lock is dropped when the enemy stays behind a wall, and mushroom beasts are not picked.
- **Improved defence:** a dodge through an attack, or just out of its reach, is a perfect dodge. Attack right after one, or after a Perfect Guard, to counter.
- **Posture break:** press guard just before a hit to deflect it. Deflects and your own hits fill the enemy's posture bar, and a full bar opens the enemy for a finisher. Blocking without deflecting fills your own bar. Bare fists can guard and deflect too.
- **Stealth finisher:** behind an unaware enemy, either attack button finishes it with that weapon (replaces the back drop).
- **Deflect sound** and **Perfect dodge sound:** choose the sound each one plays.
- **Off-screen attack warning** (off by default): an enemy attacking you from outside the screen makes that edge of the screen glow red.

### killer7 look
Off until you switch it on. It turns the game into flat, hard-edged comic pictures:
- **Every wall, floor and thing in one clean colour,** with pictures, posters and screens left as they are.
- **People and enemies** in flat colours for skin, hair and clothes, with hard steps of light. Or leave them as the game draws them.
- **Gear** with one clean colour for each part, or random colours.
- **Flat light** (on by default): only the look's own light decides which side is bright and which is dark. Switch it off and the game's own lamps light the surfaces again.
- **Your own colours** for 27 kinds of surfaces, things, characters, shadows and ink lines.
- **Random colours on each floor** (off by default): walls, floors and ceilings get one of 46 matching sets every time you reach a floor. In a party everybody who has it on sees the same one.
- **Shading:** across the screen as in killer7, or from floor to ceiling.
- **Effects** (on by default): blood, weapon trails, sparks and your heart, with or without drifting smoke and dust.
- **Ink lines** with a width of their own and a brush style, **black shadows**, colour and strength, each with a slider. Shadows of people and things are off by default.
- **Reset:** one row puts the whole look back to how it came.
- It needs DirectX 9, which is what the game runs on, and a graphics card with some room to spare. So far it was tried on one card (RTX 3060 Laptop).

### Killer7 camera
- A low, tilted camera behind your fighter. It turns to where your fighter looks and tips with the ground on slopes and stairs.
- **Angles as in killer7:** running, eye level, over the shoulder, close, looking up, wide, far, from above, or running towards the camera. Or the place decides and the picture cuts between them.
- Choose how far away it stands, which side your fighter is on, and whether it stays locked in a fight.
- **First person aim:** while you aim, you see your fighter's hand and the weapon at the lower right of the picture. It works with the Magnum, assault rifle, rocket launcher and bow (the sniper rifle keeps its own scope), with or without the camera above. You stand still while aiming, or walk, as you choose.

### Atmosphere
- **Darkness** and **fog**, each 0-100.
- **Fog colour** (grey, white, green, red, black), a **clear radius** around you, fog that **reacts to movement**, and a **fog layer**.
- **Flickering lights** and a **lantern** (a light around you).
- **Film grain** (0-100), **light glow** (bloom, %), **ink outlines**, and a **colour tone** (neutral, cold, sickly, sepia, blood).
- **Colour saturation**, 0-200 %: 0 % is black and white, 100 % is the game's own look, 200 % makes colours twice as strong.
- **Randomized floor atmosphere:** each floor rolls one preset: Clear, Dusk, Morning Mist, Ground Fog, Toxic Haze, Blood Moon, Blackout, Silent Hill or The Abyss.
- **Atmosphere events from other mods:** POSTMORTEM's depth gloom and floor events (blackouts, fog nights, blood moons) can dress the floor through Heavenly Designs.

### Presets
- **Three preset slots:** save all your Heavenly settings and switch between them.

### Measuring
- Load times and the slowest server requests, recorded for anyone who wants to see where the time goes.

## Getting more out of the graphics
None of this is needed; it is what works well with LET IT DIE:
- **Textures:** in the game's own graphics menu, **High** shows nearly all of the game's art (most of it is 2048 px); **Mid** halves most of it. **Ultra** adds only a few 4096 px world textures.
- **Supersampling (sharper image, smoother edges):** NVIDIA DSR / DLDSR or AMD VSR in the graphics driver's control panel, then pick the larger resolution in the game. It costs a lot of GPU time.
- **ReShade** (reshade.me) can add SMAA or sharpening on top (choose DirectX 9 in its setup); it is its own program with its own licence and not tested with these mods.

## Install

**You do not need to download anything from this page.** Heavenly Designs is in the mod list of the [Mod Drive 9000](https://github.com/kevinsnagy-del/ModDrive9000) app:

1. Install [Mod Drive 9000](https://github.com/kevinsnagy-del/ModDrive9000) and close the game.
2. In the app, under **Mods**, find **Get more mods**, tick **Heavenly Designs** and choose **Add selected**. It is downloaded, checked and added to the game for you.

*By hand instead (only if the app cannot download it):* take `HeavenlyDesigns-<version>.zip` from [Releases](../../releases), unzip it into the LET IT DIE folder, then choose **Apply mods to the game** in the app.

**Updates and removal:** in `ModDriveInstaller\ModDrive9000.exe`, under **Mods**. The settings files go back to the originals.

LET IT DIE belongs to GungHo Online Entertainment / Supertrick Games. This is an unofficial fan project.
