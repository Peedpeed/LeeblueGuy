# Lee Blue's House (co-op)

A dark 3D first-person horror escape game for 1-4 players. One file, no build step.

## Put it online with GitHub Pages
1. Create a new GitHub repository (public is simplest).
2. Upload `index.html` (and this README) to the repository root.
3. Go to Settings > Pages, set Source to "Deploy from a branch", pick `main` and `/ (root)`, and save.
4. After a minute your game is live at `https://<your-username>.github.io/<repo-name>/`.

## Play together
1. One player opens the page, taps **Host co-op**, picks a house and difficulty, and shares the 4-letter room code.
2. Friends open the same page, type the code, and tap **Join**.
3. The host taps **Start game**.

## How it works
- Peer-to-peer over WebRTC using PeerJS (loaded from unpkg). The free public PeerJS server only introduces the players; no game data goes through a server of yours.
- The host's browser runs the killer and the dog, so the host must keep the tab open and visible.
- Everyone shares the same house, keys, doors and containers. Other items go to whoever picks them up.
- The killer hunts whoever is nearest to him. Caught players can spectate (E switches player). The team wins when anyone unlocks the exit with all five keys.

## Co-op tools
- **Revive:** hold E next to a downed friend for about 3 seconds. The team gets 3 / 2 / 1 revives on Easy / Normal / Nightmare, and a revived player is safe from the killer for 5 seconds.
- **Pings:** G marks where you are looking (yellow), H warns of danger (red). Touch players get Ping and Warn buttons. Pings show through walls and on the map.
- **Shared map:** a room explored by anyone fills in on everyone's map, and teammates show as coloured dots.

## Spy monitor
A rare loose item (key 6). For 30 seconds it shows a small screen with what the killer sees, and the map shows him, where he is facing, and the path he is heading along. The Settings screen has an Assist option that keeps the map part always on.

## Settings and records
The Settings button has volume, look sensitivity, brightness, reduced flicker and a performance mode. Best escape times, escapes and deaths are saved per house and difficulty on your device.

## Limits
- Up to 4 players. Rooms can't be joined after the game starts.
- Some strict networks (school or office Wi-Fi, some mobile carriers) block peer-to-peer connections. There is no relay server, so those players can't connect.

## Toolbar and hiding (latest)
- The inventory panel is now a toolbar at the bottom: five slots per page, items stack (x2, x3...). Keys 1-5 use a slot, mouse wheel or I / [ ] flip pages, Q / F / R still work directly.
- Items lie on the floor and no longer spin or bob. Cabinet doors, drawers and crate lids are attached and swing or slide from real housings.
- Hiding in a wardrobe or closet now shows the inside; you can peek through the slats and turn a little left and right.

## Team tools and atmosphere
- Quick chat: press T (or the Chat button), then 1-8 for a short call such as "Run!" or "Need help!". It shows as a line at the bottom left and a bubble over the speaker.
- A team list at the top right shows each teammate as ok, hiding, downed or escaped, with how far away they are.
- Drifting dust in the torch light and a faint film grain. Both turn off with the performance setting or calm mode.

## Install as an app (Chrome)
Upload everything in this folder, keeping the structure: `index.html`, `manifest.webmanifest`, `sw.js` and the `icons` folder. Open the Pages link in Chrome and use the install icon in the address bar (or menu, Install app / Add to Home screen on Android). It then opens full screen with its own icon, and the page reloads from cache if you are offline. Single player works offline after one visit; co-op still needs a connection.
