<p align="center">
  <img src="https://raw.githubusercontent.com/tonewright/.github/main/profile/banner.png" alt="Tonewright: Overtone, Timbre" width="100%">
</p>

<h3 align="center">Mod tools for Wuthering Waves on DirectX 12, and open-source libraries</h3>

<p align="center"><b>English</b> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.zh-CN.md">简体中文</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.ko.md">한국어</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.ja.md">日本語</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.de.md">Deutsch</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.uk.md">Українська</a></p>

<p align="center">
  <a href="https://overtone.tools/"><img src="https://img.shields.io/github/v/release/tonewright/overtone-releases?filter=Timbre*&display_name=release&label=Download&labelColor=161920&color=d9c08a&style=for-the-badge" alt="Download"></a>
  <a href="https://overtone.tools/guides.html"><img src="https://img.shields.io/badge/Guides-161920?style=for-the-badge" alt="Guides"></a>
  <a href="https://discord.gg/QrD7CSGAbC"><img src="https://img.shields.io/badge/Discord-161920?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/orgs/tonewright/projects/1"><img src="https://img.shields.io/badge/Roadmap-161920?style=for-the-badge" alt="Roadmap"></a>
</p>

## Overtone and Timbre

<table>
  <tr>
    <td width="50%" valign="top"><h3>Timbre</h3>The mod manager. It installs mods from a file or from GameBanana, shows each one on its character in 3D, turns them on and off, and keeps Overtone up to date.</td>
    <td width="50%" valign="top"><h3>Overtone</h3>The mod loader. It draws your mods in the game and lets you change outfits, switches and expressions from an in-game menu.</td>
  </tr>
</table>

Both are free and in beta, for Windows 10 and 11. New here? Read [Getting started](https://overtone.tools/getting-started.html). Already have mods? Read [Coming from WWMI](https://overtone.tools/from-wwmi.html).

## News and help

- [Releases](https://github.com/tonewright/overtone-releases/releases): what changed in each version
- [Roadmap](https://github.com/orgs/tonewright/projects/1): what is being built and what comes next. Vote for an item with 👍
- [Discord](https://discord.gg/QrD7CSGAbC): questions, mods and news
- [Issues](https://github.com/tonewright/overtone-releases/issues): report a problem

## Open-source libraries

<table>
  <tr><th colspan="2" align="left">Game files and mods</th></tr>
  <tr><td><a href="https://github.com/tonewright/urtext">Urtext</a></td><td>Reads the paks, IoStore containers and assets of Unreal Engine games, without the engine</td></tr>
  <tr><td><a href="https://github.com/tonewright/tessitura">Tessitura</a></td><td>Decodes, shrinks and encodes game textures</td></tr>
  <tr><td><a href="https://github.com/tonewright/stave">Stave</a></td><td>Reads, edits and checks the files of an Overtone mod</td></tr>
  <tr><td><a href="https://github.com/tonewright/lexicon">Lexicon</a></td><td>Reads keyboard shortcuts and checks texture names in mod files</td></tr>
  <tr><th colspan="2" align="left">Meshes and motion</th></tr>
  <tr><td><a href="https://github.com/tonewright/inlay">Inlay</a></td><td>Reads, builds and edits GLB models</td></tr>
  <tr><td><a href="https://github.com/tonewright/contour">Contour</a></td><td>Transfers skin weights and restores a mesh's detail after it deforms</td></tr>
  <tr><td><a href="https://github.com/tonewright/legato">Legato</a></td><td>Spring and cloth motion for animated skeletons, on the CPU or the GPU</td></tr>
  <tr><td><a href="https://github.com/tonewright/baton">Baton</a></td><td>Passes a skinned mesh from Blender to Rust and writes its vertex weights back</td></tr>
  <tr><th colspan="2" align="left">Launchers</th></tr>
  <tr><td><a href="https://github.com/tonewright/prelude">Prelude</a></td><td>Finds, starts and tracks Windows games, on Windows and on Linux with Proton</td></tr>
  <tr><td><a href="https://github.com/tonewright/backline">Backline</a></td><td>Installs, repairs and removes Overtone from your own launcher</td></tr>
  <tr><th colspan="2" align="left">General</th></tr>
  <tr><td><a href="https://github.com/tonewright/tacet">Tacet</a></td><td>Finds overlaps, gaps and dead rules in conditions over whole numbers</td></tr>
  <tr><td><a href="https://github.com/tonewright/metronome">Metronome</a></td><td>Checks a Rust repository's crate order, file sizes, licence headers and doc links in one test</td></tr>
  <tr><td><a href="https://github.com/tonewright/lumen">Lumen</a></td><td>The dark theme of Timbre and Overtone: design tokens and React controls</td></tr>
</table>

APIs may change before 1.0, so pin a tag or a commit. Lumen is written in TypeScript, Baton in Rust and Python, the others in Rust. The licence is GPL-3.0-or-later; Tacet's is MIT.
