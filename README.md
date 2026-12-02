# Dustline

Browser tactical shooter (Three.js). Offline vs bots, or online with friends.

## Put it on GitHub Pages

1. Create a repository and upload every file in this folder (keep them at the top level, next to `index.html`).
2. Repository **Settings → Pages → Build and deployment**: Source = "Deploy from a branch", Branch = `main`, folder `/ (root)`. Save.
3. After a minute the game is live at `https://<your-username>.github.io/<repo-name>/`.

No build step and no server needed.

## Online play

- **Host online**: your browser runs the match and shows a 5-character room code (also in the pause menu, with a "Copy invite link" button).
- **Join online**: friends enter the code, or just open the invite link (`...?join=CODE`).
- Up to 10 players. Bots fill every empty slot and take over if someone leaves.
- The host picks game type (Search & Destroy / Team Deathmatch), mode and bot difficulty.
- The match keeps running while the host's pause menu is open or the tab is in the background, but it ends for everyone if the host closes the tab.
- Cheat codes are disabled in online matches.

How it works: players connect directly over WebRTC using [PeerJS](https://peerjs.com/). PeerJS's free public broker (`0.peerjs.com`) is only used for the handshake; its public STUN/TURN servers help players behind home routers connect. Very strict school or office networks can block WebRTC; if a friend can't connect, try a different network or have someone else host.
