<p align="center">
  <img src="https://raw.githubusercontent.com/tonewright/.github/main/profile/banner.png" alt="Tonewright: Overtone, Timbre" width="100%">
</p>

<h3 align="center">Mod-Werkzeuge für Wuthering Waves unter DirectX 12 und Open-Source-Bibliotheken</h3>

<p align="center"><a href="https://github.com/tonewright/.github/blob/main/profile/README.md">English</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.zh-CN.md">简体中文</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.ko.md">한국어</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.ja.md">日本語</a> · <b>Deutsch</b> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.uk.md">Українська</a></p>

<p align="center">
  <a href="https://overtone.tools/"><img src="https://img.shields.io/github/v/release/tonewright/overtone-releases?filter=Timbre*&display_name=release&label=Download&labelColor=161920&color=d9c08a&style=for-the-badge" alt="Download"></a>
  <a href="https://overtone.tools/guides.html"><img src="https://img.shields.io/badge/Anleitungen-161920?style=for-the-badge" alt="Anleitungen"></a>
  <a href="https://discord.gg/QrD7CSGAbC"><img src="https://img.shields.io/badge/Discord-161920?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/orgs/tonewright/projects/1"><img src="https://img.shields.io/badge/Roadmap-161920?style=for-the-badge" alt="Roadmap"></a>
</p>

## Overtone und Timbre

<table>
  <tr>
    <td width="50%" valign="top"><h3>Timbre</h3>Der Mod-Manager. Er installiert Mods aus einer Datei oder von GameBanana, zeigt sie in 3D an ihrem Charakter, schaltet sie ein und aus und hält Overtone aktuell.</td>
    <td width="50%" valign="top"><h3>Overtone</h3>Der Mod-Loader. Er zeigt deine Mods im Spiel an. Outfits, Schalter und Gesichtsausdrücke änderst du über ein Menü im Spiel.</td>
  </tr>
</table>

Beide sind kostenlos, in der Beta und laufen unter Windows 10 und 11. Neu hier? Lies [Erste Schritte](https://overtone.tools/getting-started.html). Du hast schon Mods? Lies [Umstieg von WWMI](https://overtone.tools/from-wwmi.html). Die Anleitungen sind auf Englisch.

## Neues und Hilfe

- [Releases](https://github.com/tonewright/overtone-releases/releases): was sich in jeder Version geändert hat
- [Roadmap](https://github.com/orgs/tonewright/projects/1): was gerade entsteht und was als Nächstes kommt. Mit 👍 stimmst du ab
- [Discord](https://discord.gg/QrD7CSGAbC): Fragen, Mods und Neuigkeiten
- [Issues](https://github.com/tonewright/overtone-releases/issues): Probleme melden

## Open-Source-Bibliotheken

<table>
  <tr><th colspan="2" align="left">Spieldateien und Mods</th></tr>
  <tr><td><a href="https://github.com/tonewright/urtext">Urtext</a></td><td>Liest Paks, IoStore-Container und Assets von Unreal-Engine-Spielen, ohne die Engine</td></tr>
  <tr><td><a href="https://github.com/tonewright/tessitura">Tessitura</a></td><td>Dekodiert, verkleinert und kodiert Spieltexturen</td></tr>
  <tr><td><a href="https://github.com/tonewright/stave">Stave</a></td><td>Liest, bearbeitet und prüft die Dateien eines Overtone-Mods</td></tr>
  <tr><td><a href="https://github.com/tonewright/lexicon">Lexicon</a></td><td>Liest Tastenkürzel und prüft Texturnamen in Mod-Dateien</td></tr>
  <tr><th colspan="2" align="left">Meshes und Bewegung</th></tr>
  <tr><td><a href="https://github.com/tonewright/inlay">Inlay</a></td><td>Liest, erstellt und bearbeitet GLB-Modelle</td></tr>
  <tr><td><a href="https://github.com/tonewright/contour">Contour</a></td><td>Überträgt Skin-Gewichte und stellt Details eines Meshs nach der Verformung wieder her</td></tr>
  <tr><td><a href="https://github.com/tonewright/legato">Legato</a></td><td>Feder- und Stoffbewegung für animierte Skelette, auf der CPU oder der GPU</td></tr>
  <tr><td><a href="https://github.com/tonewright/baton">Baton</a></td><td>Übergibt ein Mesh mit Skinning von Blender an Rust und schreibt die Vertex-Gewichte zurück</td></tr>
  <tr><th colspan="2" align="left">Launcher</th></tr>
  <tr><td><a href="https://github.com/tonewright/prelude">Prelude</a></td><td>Findet, startet und verfolgt Windows-Spiele, unter Windows und unter Linux mit Proton</td></tr>
  <tr><td><a href="https://github.com/tonewright/backline">Backline</a></td><td>Installiert, repariert und entfernt Overtone aus deinem eigenen Launcher heraus</td></tr>
  <tr><th colspan="2" align="left">Allgemein</th></tr>
  <tr><td><a href="https://github.com/tonewright/tacet">Tacet</a></td><td>Findet Überschneidungen, Lücken und wirkungslose Regeln in Bedingungen über ganze Zahlen</td></tr>
  <tr><td><a href="https://github.com/tonewright/metronome">Metronome</a></td><td>Prüft Crate-Reihenfolge, Dateigrößen, Lizenz-Header und Doku-Links eines Rust-Repositorys in einem Test</td></tr>
  <tr><td><a href="https://github.com/tonewright/lumen">Lumen</a></td><td>Das dunkle Design von Timbre und Overtone: Design-Tokens und React-Komponenten</td></tr>
</table>

Vor Version 1.0 können sich die APIs ändern. Lege dich deshalb auf einen Tag oder Commit fest. Lumen ist in TypeScript geschrieben, Baton in Rust und Python, die übrigen in Rust. Die Lizenz ist GPL-3.0-or-later, bei Tacet MIT.
