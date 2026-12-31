# nerdcules

Some of my projects: tools for AI coding assistants, a desktop layer for
[Omarchy](https://omarchy.org) (Arch Linux + Hyprland), and an Android launcher.

> **Who made these.** The ideas are mine: what each project is for, what it should do, and how it
> should look. The code and the docs are written by AI, by Claude (Anthropic) working in
> [Claude Code](https://claude.com/claude-code). Each section below says so for its project, with
> the share of commits that carry Claude's `Co-Authored-By` line.

| Project | What it is | Language | Release |
|---|---|---|---|
| [CodeGraph](#codegraph) | Code graph MCP server: who calls this, what breaks if I change it, which tests guard it | C# | [![release](https://img.shields.io/github/v/release/nerdcules/CodeGraph?include_prereleases&label=)](https://github.com/nerdcules/CodeGraph/releases) |
| [Imara](#imara) | Finds repeated functions, changes that missed a copy, and C# methods that can hang | C# | [![release](https://img.shields.io/github/v/release/nerdcules/Imara?include_prereleases&label=)](https://github.com/nerdcules/Imara/releases) |
| [Fathom](#fathom) | A Windows-inspired desktop layer for Omarchy, built for Docker, .NET and AI work | QML | [![release](https://img.shields.io/github/v/release/nerdcules/fathom?include_prereleases&label=)](https://github.com/nerdcules/fathom/releases) |
| [Tulia](#tulia) | A calm Android launcher for the Pixel 8 Pro, in three themes, with an optional Claude layer | Kotlin / Compose | – |

Keeping them up to date, with pre-releases to test and a way back: [Updates](#updates).

---

## CodeGraph

**[github.com/nerdcules/CodeGraph](https://github.com/nerdcules/CodeGraph)**  
Idea: mine · Written by: Claude, in Claude Code · 78 of 100 commits co-authored by Claude (counted 18 Nov 2026)

Gives your AI coding assistant the compiler's answers: who calls this, what breaks if I change it,
which tests guard it. It reads a codebase with its compiler (C#, TypeScript and Angular, Java, Go,
Rust, Python), stores what it finds as a graph, and serves that graph to the assistant as MCP tools.
It sets itself up for Claude Code, GitHub Copilot, Codex, Cursor, the Gemini CLI, and the Roo Code,
Kilo Code and Continue extensions.

[![A real Claude Code session replayed from its transcript: asked what breaks if GraphStore.Replace changes, Claude calls four codegraph tools and answers](images/codegraph-session.gif)](https://github.com/nerdcules/CodeGraph)

*A real Claude Code session (14 November 2026), replayed from its transcript. With CodeGraph the
assistant answered in 42 s with four codegraph calls; without it, 87 s and eight shell commands.
Details and the later run-time check are in the
[CodeGraph README](https://github.com/nerdcules/CodeGraph#readme).*

<table><tr>
<td width="50%"><img src="images/codegraph-graph-view.png" alt="The code graph opened as an Obsidian vault, in graph view"></td>
<td width="50%"><img src="images/codegraph-architecture.svg" alt="Architecture: extractors write graph.db, the MCP server and the codegraph CLI read it, the live daemon keeps it current"></td>
</tr><tr>
<td>The graph as an Obsidian vault</td>
<td>Extractors write the graph, the MCP server reads it, a daemon keeps it current</td>
</tr></table>

## Imara

<img src="images/imara-logo.svg" alt="Imara's logo: an arch held by its keystone" width="96" height="96">

**[github.com/nerdcules/Imara](https://github.com/nerdcules/Imara)**  
Idea: mine · Written by: Claude, in Claude Code · 29 of 29 commits co-authored by Claude (counted 31 Dec 2026)

*Imara* (Swahili): "strong, firm, stable." Finds places where code does the same job in several ways
and some of them are wrong. In TypeScript, JavaScript, C# and Python it lists functions that exist
more than once, and tells you before you commit when a change reached only one of the copies. In C# it
finds methods that run a program or download something in a way that can hang. How often it is right,
measured on open-source projects it had not seen, is in its
[README](https://github.com/nerdcules/Imara#limits). A VS Code extension draws all of this as you work.
Both are on the [releases page](https://github.com/nerdcules/Imara/releases), for Windows, Linux and Macs with an Apple chip.
A [Claude Code skill](https://github.com/nerdcules/Imara#for-claude-code) lets Claude check its own changes for missed copies.

[![Imara's live view in VS Code (made-up shop with three projects): a grid of files shows which ones repeat each other, two dashed squares mark copies with the old code, and a list names C# methods that can hang](images/imara-live.png)](https://github.com/nerdcules/Imara/tree/main/vscode)

*The live view of three projects, after one copy was repaired and two were not (made-up shop, real results).*

## Fathom

**[github.com/nerdcules/fathom](https://github.com/nerdcules/fathom)**  
Idea: mine · Written by: Claude, in Claude Code · 61 of 61 commits co-authored by Claude (counted 18 Nov 2026)

A futuristic, Windows-inspired desktop layer for Omarchy, built for Docker, .NET and AI work:
a desktop theme with a glassy bar, a Start menu, and the Command Deck, whose pages are the system,
containers, .NET apps and AI agents; Care (updates, failed services, disk); Sentinel (firewall
blocks, sign-ins, new devices on your network, system files); Pulse (a map of what calls what in your
stack, and Claude Code's day); Crumbs (every browser's cookies and the trackers behind them); and
Personalise. Then Alt+Tab with previews, Task view, Snap layouts, Quick settings, a mini-player, mail
notifications and a sign-in screen. Each part installs on its own, `fathom-update` follows its
releases, and its version and build number show in the deck, Start, Quick settings and the sign-in
screen.

**[0.2.0](https://github.com/nerdcules/fathom/releases/tag/v0.2.0)** (18 November 2026) adds the
laptop side of Fathom for Android, an Android home screen (private for now): pairing by QR code,
alerts the phone can act on, Sankofa's ledgers, the phone's own health kept on the laptop, and Ask
Claude, where Claude Code on the laptop explains what the health rules found. Checked in an
Omarchy 4.5.0-3 VM: 26 passed, 0 failed.

![Fathom desktop](images/fathom-desktop.png)

[![Personalise changing Fathom's accent and corners, from the promo](images/fathom-promo.gif)](https://github.com/nerdcules/fathom#promo)

*From the 92.83-second promo (17 November 2026); the tour is in the
[Fathom README](https://github.com/nerdcules/fathom#promo).*

<table><tr>
<td width="50%"><img src="images/fathom-start.jpg" alt="Fathom Start menu"></td>
<td width="50%"><img src="images/fathom-deck.jpg" alt="Fathom Command Deck"></td>
</tr><tr>
<td>Start menu</td>
<td>Command Deck</td>
</tr><tr>
<td width="50%"><img src="images/fathom-care.jpg" alt="Fathom Care"></td>
<td width="50%"><img src="images/fathom-crumbs.jpg" alt="Crumbs, showing made-up browsing"></td>
</tr><tr>
<td>Care</td>
<td>Crumbs (made-up browsing)</td>
</tr></table>

## Tulia

**[github.com/nerdcules/tulia](https://github.com/nerdcules/tulia)**  
Idea: mine · Written by: Claude, in Claude Code · 316 of 425 commits co-authored by Claude (counted 21 Dec 2026)

*Tulia* (Swahili): "be calm, settle down." A minimalist Android home-screen launcher for the Pixel 8
Pro, in Kotlin and Jetpack Compose, with three bundled themes: Void (OLED black), Aurora (glass)
and Paper (warm serif). It groups notifications by type, shows Android's Private Space, and with
your own Claude key builds new home-screen pages on request from a fixed catalog of blocks; no code
is ever downloaded. Pre-releases are published as APKs on its releases page, and
`nerdcules-update` installs them on the phone over adb (channel `prerelease`; see [Updates](#updates)).

<table><tr>
<td width="33%"><img src="images/tulia-home-void.png" alt="Tulia's Home in Void: a black screen with the clock, pinned apps as words and a "next" box"></td>
<td width="33%"><img src="images/tulia-home-aurora.png" alt="Tulia's Home in Aurora: drifting violet and teal light behind glass pills"></td>
<td width="33%"><img src="images/tulia-home-paper.png" alt="Tulia's Home in Paper: a warm page in serif type with a handwritten next-up note"></td>
</tr><tr>
<td>Void</td><td>Aurora</td><td>Paper</td>
</tr></table>

*Home in each theme, from Tulia's screenshot tests (sample data).*

## Updates

`nerdcules-update` updates my apps from their own repositories, with pre-releases to test, and goes
back when an update doesn't work out. `bin/install-update` links it into `~/.local/bin`.

```bash
nerdcules-update                     # each app: installed, channel, newest
nerdcules-update apply fathom        # install the newest on Fathom's channel
nerdcules-update rollback fathom     # back to the version before
```

Channels, how each app installs and how to add one: [UPDATES.md](UPDATES.md).

---

<sub>Ideas: mine. Code and writing: Claude, in Claude Code. Commit counts come from each repo's
history on GitHub on the date given beside each; a commit without the trailer is not a claim either way.
Screenshots are copies of the ones in each project's own repo; `bin/refresh-images` fetches
them again (sources in [images/SOURCES](images/SOURCES)).</sub>
