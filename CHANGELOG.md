# Changelog

## 1.6.0
- Needs Mod Drive 9000 1.9.0.
- **The Comic look is now the killer7 look,** and the only one: No More Heroes and Killer Is Dead are gone. If you had one of those on, you now see the killer7 look.
- **People and enemies are part of it:** skin, hair and clothes each have one flat colour, with hard steps of light. Row "Look: characters" puts them back to the way the game draws them.
- **Gear** has a clean colour for each of its parts, or random colours. Your decals, blood and dirt no longer smear them.
- **Blood, fireworks, weapon trails and sparks** can be seen again. Most of them were missing.
- **Shading across the screen,** as in killer7, beside floor to ceiling shading.
- **Random colours on each floor** pick from 46 matching sets of wall, floor and ceiling.
- **Your own colours** can be chosen for 27 kinds of surfaces, such as brick, metal or wood.
- **Shadows are off by default** now. When on, they reach the whole body and lost the teeth at their edges.
- **"Look: reset all its settings"** puts every row of the look back. Y resets a single colour row now.
- Enemies no longer blink.

**Killer7 camera**
- **Angles as in killer7:** running, eye level, over the shoulder, close, looking up, wide, far, from above, and one where you run towards the camera. Or the place decides.
- It stays behind your fighter in a calm way. In a fight it stays locked or you turn it, as you choose.
- Choose how far away it stands and which side your fighter is on.
- **First person aim:** your fighter's head and hat no longer get into the picture, the Magnum is always held the same way, and damage and experience numbers stand at the fighter, not in front of your eyes. New rows: walk while aiming, and how reloading is shown.

**Fixed**
- The game could crash when you reset the killer7 camera's row "turns along".

## 1.5.11
- **Comic look:** the game drawn like a comic, in three styles: killer7, No More Heroes and Killer Is Dead. Choose one under Heavenly Designs > Comic look. Strength, black shadows, flat surfaces, colour and ink lines each have their own slider, and shadows on walls and floors can be switched off. Off by default. Needs DirectX 9, which is what the game normally uses.
- **Your own colours for the Comic look:** pick one for walls and floors, things, characters, shadows or ink lines, or give a single surface its own colour in a text file.
- **Killer7 camera:** a low, tilted camera that follows behind your fighter, fixed or with cuts between angles. It tips with the ground on slopes and stairs.
- **Killer7 camera: first person aim** (a row of its own, off by default): while you aim, you see your hand and the weapon at the lower right of the picture. For the weapons the game lets you aim: Magnum, assault rifle, rocket launcher and bow. The sniper rifle keeps its own scope and the Red Napalm gun the game's own camera.
- **Look: flat light** (on by default): walls, floors, things and characters are lit by the look alone, one clean tone for each side. Off: the light of the game's own lamps comes back, evened out.
- **Look: line width** and **Look: brush lines** shape the look's ink lines; choosing a colour for them switches them on.
- The Comic look was tried on one graphics card so far (RTX 3060 Laptop). If it looks wrong on yours, please send a report.
- The Renderer and MSAA rows are gone. DirectX 11 never got as far as the title screen, so the game stays on DirectX 9.

## 1.5.10
- Needs Mod Drive 9000 1.8.8.
- **Three preset slots:** save all your Heavenly settings and switch between them.
- **Colour saturation**, from 0 % (black and white) to 200 %.
- The fog wisps are gone.
- Lock-on no longer picks an enemy a boss still keeps hidden.
- A counter right after a stagger does the damage it should. Both bonuses were counted twice.
- Fixed a crash at a change of floors.

## 1.5.9
- Needs Mod Drive 9000 1.8.7.
- **In a party, posture and stealth follow the host's settings,** so an enemy is groggy for everyone or for no one.
- Cancelling attacks into a guard or dodge works without Posture break.
- The darkness sliders no longer flash the picture. Lamps keep their flicker after a loading screen.
- Your settings are safe when another program holds their file while the game starts.
- The button layout no longer jumps back and forth when you play with the mouse.
- Wisps no longer switch off other sounds of the game.
- A lock-on ends when you step into an elevator.
- Pictures, lights and fighters changed by Heavenly are only put back while they are still the same ones. This could damage the game's memory after a loading screen.
- Stealth finishers work without making the enemy groggy first.

## 1.5.8
- Needs Mod Drive 9000 1.8.5.
- The posture bars go away with the game's own HUD: no longer over the pause menu, the full map, a cutscene or the death screen.

## 1.5.7
- Needs Mod Drive 9000 1.8.3.
- Stealth finishers count as stealth attacks in the game's statistics.
- **A perfect deflect can no longer kill you** when you are almost out of health.
- **Counters leave the dead alone,** and bosses and the Forcemen are no longer put in the groggy state by mistake.
- A teammate's shot passing by no longer counts as your perfect dodge.
- **The random atmosphere is new on every floor.** From the second floor of an area on, darkness and tone stayed the last floor's.
- The mods page closes when your fighter dies with it open.
- Graphics settings changed at the title are no longer lost.
- In a party, an enemy's posture bar goes away when the host's is empty.

## 1.5.6
- Needs Mod Drive 9000 1.8.1.
- Code clean-up, no new features.

## 1.5.5
- Supports the LET IT DIE update of 14 December 2026 (game 5.0.8). Needs Mod Drive 9000 1.8.0.

## 1.5.4
- Works with Mod Drive 9000 1.7.1 or newer.
- The Renderer row can go back to the game's own choice (once switched, it was stuck on DX11 or DX9).

## 1.5.3
- Works with Mod Drive 9000 1.7.1 or newer.
- **Switching or unplugging an audio device no longer crashes the game** in the second way it could (the sound engine's error report).

## 1.5.2
- Needs Mod Drive 9000 1.7.1.
- **The audio-device freeze fix works now.** Unplugging or switching an audio device could freeze the game; the fix shipped in 1.3.5 never actually switched on.
- Naomi's fight stays bright and pink instead of turning the screen blood red.

## 1.5.1
- Supports the LET IT DIE update of 1 December 2026 (game 5.0.7). Needs Mod Drive 9000 1.7.0.

## 1.5.0
- The improved lock-on no longer jumps to another enemy in the middle of a finisher.
- After a floor change the fog finds the floor again at once.
- Needs Mod Drive 9000 1.6.0.
- **Sharper textures, for real this time:** the quality pack's texture filtering never reached the game. It is now the **Texture filtering** setting (Graphics page; sharp by default, or the game's own; used from the next start): characters, weapons and their detail maps are filtered at angles, and detail maps no longer show a hard line where their detail level changes. Texture sizes stay what each Textures step gives.
- **New Graphics page** (Heavenly Designs, then Graphics): renderer (DirectX 9 / 11, next start), texture filtering (next start), render resolution (90-50 % for weak PCs), anisotropic filtering, MSAA (DirectX 11), temporal anti-aliasing, shadow edge quality, depth of field, draw distance, light shafts, heat haze, glass and effects after the blur, lens flares. Each starts at the game's own setting and changes at once.
- **Fog:** lens flares (the daily reward box's glow, street lamps ...) switch off while the fog is on and come back when it is off. In fog they showed a square around them. The Lens flares row can also keep them on or off.
- **New: Field of view and Camera distance** (Gameplay page). Widen or narrow the view (the game's 80 degrees, -10 to +30) and move the camera closer or further away (70 to 150 %). Aiming, cutscenes and menus keep the game's camera.
- **New: Shoulder swap** (Gameplay page, on). While aiming, press A (LT + A) to aim over the other shoulder; the side is kept. The game had the code for it but switched it off. Reloading (hold A, then press LT) is not affected, and the swap press never opens a chest.
- **New option: Off-screen attack warning** (Gameplay page, off by default). An enemy attacking you from outside the screen makes that edge of the screen glow red, brighter as the blow lands.
- **Frame-rate cap:** if you changed the game's VSYNC option while a cap was set, switching the cap back to "game default" now keeps your VSYNC choice (it used to bring back the old one until the next restart).

## 1.4.1
- **Co-op:** a teammate's perfect-dodge, counter and groggy-move flash shows on their body on your screen.

## 1.4.0
- Needs Mod Drive 9000 1.5.0.
- **Frame-rate cap** (Performance page): game default, 90, 120, 144, 165, 240 or unlimited. Menus keep their normal speed at any frame rate.
- **Stronger graphics steps:** High shadows are 2048 instead of 1120. Low anti-aliasing is now the best FXAA, and High is MLAA.
- **Vulkan renderer (DXVK)** as a choice in Mod Drive 9000's Renderer setting. It is downloaded from its authors when you pick it.
- **Co-op:** a member's posture break no longer staggers an enemy the host drives, so a groggy enemy kneels on every screen.

## 1.3.8
- Needs Mod Drive 9000 1.4.9.
- **The settings are three pages now:** Atmosphere, Gameplay and Performance.
- The headphone fix row is gone; the fix always runs.
- Posture, stealth and defense no longer act on the previous floor's enemies after a ride, and the stealth finisher's hold ends with the floor.
- Your atmosphere tint applies to the new floor straight away.

## 1.3.7
- **Fixed: a boss finisher froze your fighter.** Bosses are no longer broken into a groggy state they have no finisher for (Jin-Die); they take a stagger and a damage window instead.
- Your own darkness and fog no longer flicker away for a few seconds when an atmosphere event starts.
- For POSTMORTEM's Blood Moon: the red tone and a dark red fog show even when other mods' atmosphere is switched off (it warns that the enemies are stronger).

## 1.3.6
- Needs Mod Drive 9000 1.4.5.
- For other mods: the "blood moon" tone of the atmosphere service tints the picture red through the light curves (the colour tint alone showed nothing in game).

## 1.3.5
- **Fixed: unplugging headphones froze the game.** A Windows audio bug (XAudio2) deadlocked the game when the audio device disappeared; the game now carries on.
- A counter moves your lock-on to the enemy you countered.
- The pause menu stays open during a fight, including its Debug / Mods / Multiplayer screens.
- With the A-jump button layouts, the dropkick prompt is back and shows the Y button.
- Button layouts step aside while a menu is open (A no longer jumps in menus).
- The stealth finisher holds its target.
- Removed the ride skip (it could hand control back before the elevator had arrived).
- For other mods: the atmosphere service can now set a colour tone (POSTMORTEM's Blood Moon uses it).

## 1.3.4
- For the LET IT DIE update of November 2026 (game 5.0.6). Needs Mod Drive 9000 1.4.4.
- New option: **Dodge cancels attacks** (on by default). Pressing dodge rolls at once, even in the middle of a swing, so it is easy to react with a dodge. A dodge needs stamina, as always.
- Posture bars use the game's own health bar art.
- In co-op, every player's posture is shown over their body (Let Us Die's new option "Posture bars over allies").
- Fixed: with a remapped guard button, guard cancel read the wrong button (and dodge stopped working on button layout 1).

## 1.3.3
- New option: **Guard cancels attacks and dodges** (on by default). Pressing guard raises it at once, even in the middle of a swing or a roll, so perfect guards are easier to time. Jump attacks and grabs are never cut.
- Shots from far away (crossbow bolts and other projectiles) get a slightly longer perfect guard window.
- With an A-jump button layout, the "dropkick" prompt shows whenever the dropkick is ready.

## 1.3.2
- New option: **Guard fatigue.** Holding a guard for a long time makes hits on it cost more posture, and enemies that have blocked for too long stop guarding for a moment. A perfect guard is always safe.
- New option: **Guard / dodge / jump buttons.** The game's layout, or A jump / X guard / B dodge, or A jump / B guard / X dodge, so guarding and dodging are separate buttons. A only jumps when there is nothing to interact with.
- Lock-on: switching targets can no longer drop the lock-on. If the new target is gone, the lock goes back to the last target or the nearest one.
- Co-op: an enemy's posture and posture break are the same for everyone in the party (a groggy enemy is groggy on every screen), and the floor atmosphere matches for everyone.

## 1.3.1
- Skip ride: the escalator ride is skipped for real now. The escalator's own trigger at the bottom starts the next floor as soon as you step on, instead of riding the whole way down.
- Skip ride: the elevator ride ends as soon as the next floor is ready, instead of waiting for the voice line at the end.
- Fixed: a skipped ride could leave the arrival camera somewhere off in the level.

## 1.3.0
- Needs Mod Drive 9000 1.3.8.
- New option: Stealth finisher (replaces the back drop). Sneak up behind an enemy and finish it with either weapon instead of the piledriver.
- Posture break: bare fists can guard and deflect armed hits (the game refuses a guard without a weapon).
- Posture break: a full posture bar now breaks an enemy that is guarding too (it could fill up with no finisher state following).
- Posture break: a plain block chips the attacker's posture a little (a deflect still fills far more).
- Improved defence: dodging AWAY from an attack counts as a perfect dodge when the swing would have reached you (it only counted when the hit passed through you).
- New options: Deflect sound and Perfect dodge sound (pick from the game's own guard sounds; the choice is played when you change it).
- Lock-on: a lock is released when the enemy stays out of sight behind a wall, and the lock button no longer picks mushroom beasts or enemies behind walls.

## 1.2.2
- New option: Posture break. Press guard just before a hit to deflect it: no damage, and the enemy is not interrupted, so a whole string can be deflected. Deflects and your hits fill the enemy's posture bar (above its head); a full bar breaks it -- haters are stunned and open to the finisher (no weapon mastery needed), other enemies stagger and take more damage for a moment.
- Posture break: blocking without deflecting fills your own posture bar (bottom centre); a full bar is a guard break.
- Posture break: a guard press during an attack's recovery raises the guard as soon as the swing has hit, instead of waiting for the animation.
- Improved defence: a perfect dodge now also counts against projectiles that fly past you (rockets, bullets), and a projectile guarded at the right moment is a Perfect Guard.
- The atmosphere census (a research log) is off unless you switch it on. It cost 0.1 to 0.2 s at the start of every level.
- Co-op: a perfect dodge can no longer ready a counter against a teammate.
- Improved targeting no longer locks on to enemies behind walls and floors (lock on behind you, the flick to the next target, the jump on a kill).
- Posture break: a deflect readies the counter, like a Perfect Guard (deflecting a projectile never led into a riposte).
- Posture break: an enemy's bar disappears the moment it dies, and beasts (frogs, turtles, crabs ...) have no posture bar.

## 1.2.1
- **You are invulnerable during a counter** (after a perfect dodge or Perfect Guard): from the warp until the counter attack, the ranged counter or the groggy move ends.
- **Perfect dodge works against projectiles and explosions** (fireworks, arrows, bullets, rockets): any hit that would land in the first moment of your dodge counts, and the counter goes to whoever fired it.
- **Lock-on jumps to the next enemy** when the enemy you are locked on to dies (the nearest one you can lock). Releasing the lock yourself still releases it.

## 1.2.0
- **New option: Improved defence** (on by default). A **perfect dodge** (an enemy attack that lands in the first moment of your dodge) takes no damage at all and readies a counter; so does a **Perfect Guard**. Attack right after it and you are at that enemy's side: it staggers and your attack hits 1.5x as hard. When the enemy is nearly dead (a quarter of its health or less) and your weapon's mastery has the groggy finisher, the counter is the full groggy move instead.
- **Counters with a gun, bow or other ranged weapon** do not teleport: you lock on and turn to face the enemy, it staggers, and for as long as you keep firing (up to 2.5 seconds) every shot flies straight at it and does 1.5x -- a slow magnum and an assault rifle get the same boost for the same time.
- Fixed: counters did not start with guns that shoot while moving (fireworks launcher, assault rifle, crossbow and others).
- **Improved targeting locks on behind you**: pressing lock-on with no enemy in front locks the nearest enemy around you. Mushroom beasts are never picked by it or by pointing the stick, and pressing lock-on while locked releases the lock again.
- **Improved targeting keeps the lock up to about twice as far** (28 m instead of 15).
- In a POSTMORTEM game the improved defence / targeting tuning values in settings.txt are ignored (the shipped values are used), so they cannot be raised for its leaderboard.
- Improved targeting is now on by default.

## 1.1.0
- **New option: Improved targeting** (off by default). While you are locked on (R3) the camera stays behind you and keeps the enemy in view, like Dark Souls, instead of only turning when you strafe. Point the right stick toward the enemy you want, from the one you are locked on to, to switch to it. With a mouse, swipe left or right instead (as in Dark Souls 3 / Elden Ring); the option "Mouse swipe to switch target" sets how big a swipe it takes. If no enemy lies the way you point, the lock goes to the enemy nearest to that direction, however far round it is (pointing north with the only other enemy to the south switches to it).

## 1.0.1
- Supports the LET IT DIE update of 2026-10-20 (Steam build 25923506).

## 1.0.0 (first public release)
- Quality pack: texture pool, anisotropic filtering, 2048 shadows, high-precision G-buffer.
- 5 s texture-streaming wait on map loads instead of 20 s.
- Options in the Mod Drive 9000 tab: fast loading, skips, atmosphere events.
