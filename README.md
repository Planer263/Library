# Game Library

Static site (no build step). Drop the contents of this folder in a GitHub repo and enable
Settings -> Pages -> Deploy from branch -> / (root). Open the resulting URL.

## Structure
- index.html                    the library + PeerJS party system
- games/eggarena.html           Egg Arena (patched to auto host/join a transferred party)
- games/crater-commanders.html  Crater Commanders (same patch)
- games/lowpoly-links.html      Lowpoly Links mini-golf (same patch; max 6 players per room)

## How the party transfer works
1. Leader creates a party (PeerJS id gl-CODE); friends join with the 5-letter code.
2. Leader clicks a game -> library broadcasts {game, gameCode} to every member and shows a countdown.
3. Leader opens games/x.html?gl=1&host=1&code=GAMECODE ; members open ...?gl=1&join=GAMECODE
   (members retry for ~60s while the host spins up). The game's own lobby then contains the whole party.
4. The "Game Library" pill inside each game returns to the library; the party id is kept in
   sessionStorage, so the leader re-opens gl-CODE and members auto-reconnect.

## Adding a game
Add an entry to the GAMES array in index.html, then add the three-line bridge to your game:
read ?gl, ?host/?code (create a party with that code) or ?join (retry-join that code). See the
"Game Library bridge" block at the end of the scripts in the two included games.
- games/rocketgoal.html         Fullscreen iframe of https://rocketgoal.io/ (no party auto-join)
- games/henhouse-siege.html      Henhouse Siege co-op wave defence (PeerJS host-authoritative, up to 8 players)
