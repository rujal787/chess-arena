CHESS ARENA — CANVA EMBED

Files:
- index.html: standalone chess interface. It loads chess.js and Stockfish 19 Lite Single-threaded from public CDNs.
- Internet is required to load those libraries and the engine.

HOST IT:
1. Create a free GitHub repository.
2. Upload index.html to the repository root.
3. In GitHub: Settings -> Pages -> Deploy from a branch -> main -> /(root) -> Save.
4. Wait for the Pages URL, usually https://YOUR-USERNAME.github.io/REPOSITORY/.
5. Open that URL and test a game before using it in Canva.

ADD TO CANVA:
1. Open your Canva presentation.
2. Apps -> search "Embed" (or "Embeds").
3. Paste the public GitHub Pages URL and add it to the slide.
4. Resize the embed. Test in Present mode; Canva's embed support can vary by content and account.

ENGINE:
The app uses Stockfish 19 Lite Single-threaded at maximum search depth 24 by default. It is a very strong engine, but no honest conversion guarantees a specific Chess.com bot rating such as 3200. The app is not affiliated with Chess.com or Stockfish.
