<p align="center">
  <img src="docs/assets/open-peg-banner.svg" alt="RePegged — Peggle in the browser" width="100%">
</p>

# RePegged

Play **Peggle Deluxe, Peggle Nights and Peggle Extreme** in your browser using your own PC game files. Aim with a mouse or touch screen, play a two-player Duel or invite up to three friends to a Peg Party.

**The browser game runs on [PegglePort](https://github.com/mattsumi/peggleport) by [mattsumi](https://github.com/mattsumi).** PegglePort is an unofficial C++20 and SDL3 desktop port of PopCap’s games for Windows, macOS and Linux. RePegged brings that engine to the web with WebAssembly, touch controls, browser saves and room links.

[Quick start](#quick-start) · [Online play](#online-play) · [Project origins](#project-origins) · [Nights research](#peggle-nights-research) · [Contributing](CONTRIBUTING.md)

## Quick start

You need **Python 3.9 or newer** and at least one of the three games installed. The repository includes the browser engine. The game files, artwork and audio come from your own installation.

1. [Download the ZIP](https://github.com/billyke2000s/RePegged/archive/refs/heads/main.zip) and extract it, or clone this repository.
2. On Windows, open the [`browser`](browser/) folder and double-click **`Play Peggle.bat`**. You can also run `python browser/server.py` from the repository root.
3. Choose an installed edition in the tab that opens. Keep the server window open while you play.

The launcher checks your Steam libraries. If a game is missing, point it at the folder **containing** the game folders. For example, if the game is in `D:\SteamLibrary\steamapps\common\Peggle Nights`, run this from the repository root.

```powershell
python browser/server.py --games "D:\SteamLibrary\steamapps\common"
```

**Where are my saves?** The browser stores saves and replays under the site address. Use the same browser profile, address and port each time. The default is [localhost:8000](http://localhost:8000/). Clearing site data removes your saves.

## Online play

Choose **Online → Create Room → Open Room**, then share the link or room code. **Duel** takes two players. **Peg Party** takes three or four.

- **At home**, open the launcher using the host PC’s network address before creating the room. A `localhost` link points each player back to their own device.
- **Over the internet**, the host needs an HTTPS address that forwards WebSockets. Remote players select their own game files. See the [room setup and browser limitations](browser/README.md).

The server can serve installed game files to devices on your local network. Use a trusted network. The project’s [testing notes](browser/README.md#what-was-checked) cover Chromium. Real phones and matches over the public internet still need testing.

## Project origins

RePegged [started as **Open Peg**](https://github.com/billyke2000s/RePegged/commit/830b704c10d6575684119e0e0014f5d262c4b011), a project to study the Windows games and write an independent HTML and JavaScript version. The playable PegglePort build came later. Both versions live here.

| If you want to… | Start here |
| --- | --- |
| Play the WebAssembly version or host a room | [Browser launcher and controls](browser/README.md) |
| See what changed from desktop PegglePort | [Browser patch](browser/source/browser.patch) and [build script](browser/source/build.sh) based on [PegglePort `c4a343f`](https://github.com/mattsumi/peggleport/commit/c4a343f88c7be7bc68dd6cc9da00571e8bcb7b5b) |
| Explore the independent JavaScript version | [Nights engine](engine/), [Deluxe and Extreme gameplay](play.js) and [browser implementation notes](docs/browser-port.md) |
| Look up a Windows function by address | [Pseudocode guide](Decompiled/README.md) and [source explorer](Decompiled/index.html) |

**PopCap Games** created Peggle. This is an unofficial fan project, independent of PopCap and Electronic Arts. Matthew Toro (mattsumi) released PegglePort under the [MIT licence](browser/LICENSE). See the [library licences](browser/THIRD_PARTY.md) for its dependencies.

**[Team Popwork’s Thunderball](https://github.com/teampopwork/Thunderball)** is a separate decompilation of the English Steam release of Peggle Deluxe 1.01. Its address map supplied possible function names for Deluxe. The executable builds differ, so those names are clues that need checking. See [third-party notices](THIRD_PARTY_NOTICES.md).

## Peggle Nights research

[Quick start](#quick-start) runs the **PegglePort** browser game. The [JavaScript rewrite](#run-the-independent-html-and-javascript-version) runs separately.

| Version | What we measured |
| --- | --- |
| **Browser game** | **58%** of reviewed code matched to PegglePort (estimate). |
| **JavaScript rewrite** | **26.3%** fully rebuilt and **35.1%** partly rebuilt. |
| **Windows original** | **3,147 of 3,147** identified game functions have pseudocode. |

The two builds count different functions and weight them by code size. Neither figure measures gameplay accuracy.

<details>
<summary><strong>Browser game</strong> · Feature chart</summary>

The [function comparison](Decompiled/Nights/browser-game.tsv) names the PegglePort code that does each job. It covers 1,617 functions and lists 569 common helpers separately. Reviewers corrected some matches during a spot check, so the figures are estimates.

**58% matched** · 22% partial · 7% uncertain · 13% missing

[Open the full chart](docs/assets/browser-game-status.svg)

![PegglePort matches by feature, from ball physics to the level editor](docs/assets/browser-game-status.svg)

</details>

<details>
<summary><strong>JavaScript rewrite</strong> · Function map</summary>

Each tile represents one Windows function needed for the rewrite. Larger tiles mean more code. A function counts as fully rebuilt only when the JavaScript version does its whole job.

**26.3% fully rebuilt** · 35.1% partly rebuilt · 38.6% not rebuilt

[Open the full chart](docs/assets/html-rebuild-status.svg) · [Function list](Decompiled/Nights/rebuilt.tsv) · [Implementation evidence](Decompiled/Nights/evidence.tsv) · [Behaviour notes](docs/nights-spec/README.md) · [Status report](docs/reverse-engineering-status.md)

![Functions rebuilt fully, partly or still missing in the independent Nights engine](docs/assets/html-rebuild-status.svg)

</details>

<details>
<summary><strong>Windows original</strong> · File map</summary>

Ghidra’s pseudocode helps explain the Windows game. It can get names, types and control flow wrong, and it can’t be compiled as PopCap’s original C++ project. Generating pseudocode doesn’t rebuild a function in either browser version.

The headline counts game functions. The tiles show the size of installed files in bytes, including artwork and audio.

[Open the full map](docs/assets/reverse-engineering-status.svg) · [Installed files](Decompiled/Nights/installed-files.tsv) · [Pseudocode guide](Decompiled/README.md)

![Installed Peggle Nights files and functions with decompiler output](docs/assets/reverse-engineering-status.svg)

</details>

## Run the independent HTML and JavaScript version

For this version, use Windows, Python 3.10 or newer and at least one installed Steam edition. Run these commands from the repository root. Port 8001 keeps this launcher separate from the browser game above.

```powershell
python -m pip install -r requirements.txt
python setup.py
python -m http.server 8001 --bind 127.0.0.1
```

Open [localhost:8001](http://localhost:8001/) and choose an edition. Setup builds data for each game it finds and leaves your installation untouched. Use `python setup.py --games Nights` for Nights alone or pass `--install-root "D:\SteamLibrary\steamapps\common"` for another library. Nights board music needs [FFmpeg](https://ffmpeg.org/) with `libopenmpt` on your PATH.

### Checks for the JavaScript version

Use Node.js 20 or newer. The Nights rules check uses synthetic boards. The browser checks also need Chrome and the corresponding local game data.

```powershell
npm ci
npm run nights
npm run nights-browser
npm run verify
npm run regression
npm run scoring
npm run smoke
npm run source-viewer
```

These checks exercise the browser implementation. The [Nights specification](docs/nights-spec/README.md) identifies which behaviours have also been compared with the Windows game. Deluxe and Extreme remain approximate.

Read the [contribution guide](CONTRIBUTING.md) before submitting changes. Keep game executables, PAK archives, extracted assets and local saves out of commits.
