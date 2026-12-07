# ChessSparring

ChessSparring is a Windows desktop application for practising openings, endgames and positions from your own games against Stockfish or another UCI chess engine.

I built ChessSparring because I learn an opening best by playing it from both sides. I try an idea, see how the engine responds, then go back and try something else. If the engine finds a reply I hadn't considered, I flip the board and try playing its side.

**Ctrl+Home** takes you straight back to the training position. You can keep the evaluation and engine line hidden while you think, then turn them on when you want to investigate a move.

## Try a first session

Save the following as `Evans.pgn` and open it with **Open PGN**.

```pgn
[Event "Evans Gambit practice"]
[Site "?"]
[Date "????.??.??"]
[Round "-"]
[White "?"]
[Black "?"]
[Result "*"]
[ECO "C51"]

1. e4 e5 2. Nf3 Nc6 3. Bc4 Bc5 4. b4 Bxb4 *
```

1. Select **Fixed — 5 seconds** and leave fixed depth unchecked. Enable **Autosave session** if you want to keep your attempts.
2. Open the file. ChessSparring goes to the position after **4...Bxb4**, with White to move.
3. Play **5.c3** and continue against the engine for a few moves. You can drag a piece or click its starting square and destination.
4. Press **Ctrl+Home** and try **5.O-O** instead. Both continuations appear in the game tree.
5. To practise as Black, return with **Ctrl+Home**, flip the board with **Ctrl+F**, and click **Start Engine**. The engine plays White's fifth move and you answer as Black.

Flipping the board changes the view. **Start Engine** assigns the engine the side whose turn it is.

## Working with games and variations

Open a multi-game PGN to choose a game by player, rating or ECO code. The game picker stays open so you can switch games without reopening the file. For an endgame or a study, you can open a PGN with `SetUp` and `FEN` headers.

The **move list** shows the selected line in standard algebraic notation, one move number per row. Select text and press **Ctrl+C** to copy it, or use **Ctrl+A** followed by **Ctrl+C** for the whole line.

The **game tree** shows the main line and variations, including nested variations imported from a PGN. Click a move inside a variation to display the position after that move. The move list follows the selected branch, so you can step through its continuation or play a new one.

## Engine controls

| Setting | Behaviour |
| --- | --- |
| Fixed | The engine gets five seconds per move. |
| Custom | Choose the number of seconds per move. |
| Infinite | Play both colours while the engine analyses each position you enter. |
| Fixed depth | The chosen search depth takes precedence over the time setting. |
| Stop | End the engine session and keep the current position on the board. |

The principal variation appears in algebraic notation with move numbers. The evaluation bar and engine line can be shown or hidden independently. A positive score favours White, even with Black at the bottom of the board. The clocks show the time spent on the current move and the total session time.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Left / Right | Go back / forward one ply |
| Up / Down | Select the previous / next line in the session |
| Ctrl+Home | Return to the training position |
| Ctrl+F | Flip the board |

## Saving your work

- **Save Game** opens a Save dialog for the current line through the position on the board. Go to the last move first if you want the full continuation.
- **Autosave session** collects the lines you play, including engine replies. Shared moves appear once, with alternatives in parentheses. The program writes the PGN when you click **End Session** or close ChessSparring with autosave enabled.
- **End Session** starts a fresh session from the position on the board.

The default destination is the `games` folder beside `ChessSparring.exe`. A typical filename is `analysisC51_20261207_143025.pgn`. The ECO code is omitted when unavailable or when the session covers several codes.

ChessSparring stores preferences in `%LOCALAPPDATA%\ChessSparring\options.xml`, including the engine path, time and depth settings, and checkbox selections.

## Build from source

ChessSparring is written in C# using Windows Forms and targets **.NET Framework 4.7.2**.

1. Open `ChessSparring.sln` in Visual Studio on Windows with the **.NET desktop development** workload and the .NET Framework 4.7.2 targeting pack installed.
2. Restore the NuGet packages. ChessSparring uses **Jint 3.1.6** to run **chess.js 0.10.3** locally. The code uses the API from that version of chess.js.
3. Check the runtime files below. For files included in the Visual Studio project, set **Build Action** to **Content** and **Copy to Output Directory** to **Copy if newer**.
4. Build the solution and run `ChessSparring.exe`. Keep the accompanying DLLs and resource folders together when moving the application.

### Runtime files

All paths below are relative to `ChessSparring.exe`. Check the build output for these files and supply any missing resources before running the application.

| Path | Purpose |
| --- | --- |
| `chess.js` | Chess rules, move validation and notation |
| `merida\` | Twelve PNGs named `wk.png`, `wq.png`, `wr.png`, `wb.png`, `wn.png`, `wp.png` and the corresponding six files beginning with `b` |
| `engines\sf18\stockfish-windows-x86-64-avx2.exe` | Default Stockfish 18 executable for AVX2-capable processors |
| `sound\click.mp3` | Optional move sound |
| `games\` | Saved PGNs. Created on demand in a writable application folder. |

Use the engine selection button to choose a compatible UCI executable. ChessSparring remembers your selection and tries the default Stockfish path if the selected engine is unavailable at startup.

## Credits

ChessSparring was developed by Lars Norqvist. It uses the Merida chess pieces, [chess.js](https://github.com/jhlywa/chess.js) for chess rules and notation, [Jint](https://github.com/sebastienros/jint) for JavaScript execution, and [Stockfish](https://stockfishchess.org/) as its default sparring partner.
