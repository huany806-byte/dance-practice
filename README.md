# Dance Practice
A two-player cooperative rhythm game inspired by a dance performance. Both players follow the same chart over the same video. The Node.js WebSocket server manages two-person rooms, readiness, synchronized start times, note judgments and a shared score out of 1000. The front end is hosted on GitHub Pages and the server on Render. Run `npm install` and `npm start` on the server. Both players use the same six-digit room code and arrow keys; hold long notes until their tails reach the target.

## Resources and AI disclosure
ChatGPT assisted with HTML/CSS/JavaScript, Node.js/WebSocket implementation, visual design, portrait edits and beatmap generation. Example prompts: “Make a two-player rhythm game with different arrow charts and hold notes,” “Use a dark angel and devil theme without slogans,” and “Analyze the music beats and create two charts.” Librosa (https://librosa.org/) detected beats from the supplied recording; FFmpeg (https://ffmpeg.org/) compressed the video. Fonts: Google Fonts (Cinzel Decorative, Orbitron, Rajdhani). Video reference: https://www.bilibili.com/video/BV1h1kcBfEuJ/ (TF Family 2026 New Year concert, DAY2). Portraits and recording supplied by the student; confirm permission before public redistribution. Automatic beat detection is approximate. Network latency and browser autoplay can affect timing.

### Classroom demo update
60-second excerpt starting at 50 seconds; identical simplified charts for both players. AI assistance: analyzed the uploaded MP4 audio using spectral onset and periodicity analysis, revised room-code matching and video-clock rendering. Prompt: simplify both charts, align arrows with music, shorten the demonstration, and replace link matching with six-digit room codes.

### Manual beatmap
The student tapped beats while listening to the 50–110 second excerpt. ChatGPT converted those recorded timestamps into identical simplified charts, removed closely spaced taps and added hold notes in longer gaps. Arrows use the video playback clock. Prompt: retain hold notes and align the easy chart with my manually recorded beats.
