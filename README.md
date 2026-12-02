# Flag Fight

*Raise the flag. Hold it for five minutes.*

A real-time strategy game in the classic base-building style, in a single HTML file with no build step and no assets.

**Play online:** https://mohamed-elkhayat.github.io/ironclad-front/ (once GitHub Pages is on)

Or download `index.html` and open it in a browser to play solo offline.

## How to win
- **Raise your flag on a flagpole and keep it flying for 5:00.**
- Your flag waits on a stand beside your Command Post. **Click the flag to select it, then right-click a flagpole**: the nearest soldier fetches it, carries it there and raises it. Or right-click one of your soldiers to pick the bearer. You can also select infantry and press **F**. Only infantry can carry it.
- At the flagpole he hauls the flag up (4 seconds), then he is free to go. The flag keeps flying without him.
- **Any enemy infantryman** who reaches the pole pulls your flag down (4 seconds; your timer pauses meanwhile). An enemy carrying their own flag replaces yours instead.
- Flags are used up. Once taken, the stand is empty; build a new **Battle Flag** in the Build tab ($600, 20 s). If the bearer dies on the way, that flag is lost.
- Choose **1 flagpole** (map center) or **2** (A and B) before the match; a flag flying on either pole wins.
- Flagpoles are always marked on the map, shaded until one of your units is nearby.
- Destroying every enemy building and combat unit also wins.

## Gameplay
- Build **Power Plants** to keep the grid up. Low power halves production speed, slows turrets and takes the radar offline.
- An **Ore Refinery** comes with a Harvester. Harvesters gather ore automatically and turn it into credits.
- **Barracks** train Riflemen (good against infantry) and Rocketeers (good against armor).
- The **War Factory** builds Light Tanks, Heavy Tanks, Howitzers (long range, splash damage, needs a Radar Dome) and extra Harvesters.
- The **Radar Dome** turns on the minimap. **Gun Turrets** defend the base.

## Two players
1. Open the game at https://mohamed-elkhayat.github.io/ironclad-front/ and tap **Host a match**.
2. Send your friend the invite link (Share or Copy). It looks like `…/ironclad-front/#join-ABCD`.
3. Your friend opens it and taps **Join match ABCD**, or types the code under **Two players**.

No accounts are needed. The two browsers connect directly (WebRTC); the free PeerJS service only introduces them. The host's browser runs the battle, so the host should keep the game open and in front. If the friend leaves, the AI takes over their side.

**Watching:** both players can invite viewers. Tap the live-match tag at the top right (**Invite viewers**) to share or copy a watch link (`…#watch-ABCD`); the host's waiting screen has one too. Viewers open it and tap **Watch match**, or type the code and tap **Watch**. They see the whole map without fog, a score panel for both sides, and can join any time, even mid-match, but cannot give orders. Up to 8 viewers per match.

Some mobile networks block direct connections. If joining times out, try Wi-Fi on one or both phones.

When the game runs as a claude.ai artifact, it uses claude.ai's live room instead.

## Phones and tablets
Tap a unit to select it, then tap the ground to move or an enemy to attack. Drag scrolls the map, and pinching zooms. The on-map buttons cover the rest: **Select** (the next drag box-selects), **Army**, **Attack** (attack-move), **Stop** and **Clear**. To place a building, tap where it goes, then tap the outline again to confirm.

## Controls
| Input | Action |
|---|---|
| Left-click / drag | Select (units, buildings, your flag, flagpoles) |
| Right-click | Move, attack, send the selected flag, set a rally point |
| Double-click | Select all units of that type on screen |
| Esc | Deselect or cancel |
| A, then click | Attack-move |
| S / Q | Stop / select whole army |
| Ctrl+1–9, 1–9 | Assign / recall control groups |
| Arrows, screen edges, wheel | Scroll the map (touch: drag) |
| Ctrl+wheel, +/−, pinch | Zoom |
| H / P | Jump to base / pause |

Right-click a build button to cancel it. Select a Barracks or War Factory and right-click the ground to set a rally point.

The enemy AI builds its own economy and base, defends itself and sends attack waves that grow over time. There are three difficulty levels.
