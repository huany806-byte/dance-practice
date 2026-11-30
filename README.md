# Dance Practice
A two-player collaborative dance game inspired by a duet dance practice video. Players join a shared room, follow timed arrow prompts, and earn a shared score when both respond correctly. A Node.js server using the ws WebSocket library synchronizes the game and limits rooms to two players.

## Setup
Deploy this repository as a Render Web Service using `npm install` and `npm start`. Replace `SERVER` in script.js with the Render service's `wss://` URL. Enable GitHub Pages from the main branch root. Share the room link with a second player.

For local testing, run `npm install` and `npm start`, then serve the frontend separately (for example `python3 -m http.server 8000`) and open http://localhost:8000 in two tabs using the same room URL.

## Resources
ChatGPT was used to brainstorm the concept, generate the HTML/CSS/JavaScript and Node.js WebSocket implementation, and explain deployment. Example prompt: “Help me make a two-player dance game where both players press the correct arrow keys within a limited time.” Gameplay references: Friday Night Funkin' and Dance Dance Revolution. Character names are used in a fan-inspired game; no affiliation is implied.
