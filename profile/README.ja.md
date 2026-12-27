<p align="center">
  <img src="https://raw.githubusercontent.com/tonewright/.github/main/profile/banner.png" alt="Tonewright: Overtone, Timbre" width="100%">
</p>

<h3 align="center">DirectX 12 版『鳴潮』のMODツールとオープンソースライブラリ</h3>

<p align="center"><a href="https://github.com/tonewright/.github/blob/main/profile/README.md">English</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.zh-CN.md">简体中文</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.ko.md">한국어</a> · <b>日本語</b> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.de.md">Deutsch</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.uk.md">Українська</a></p>

<p align="center">
  <a href="https://tonewright.dev/"><img src="https://img.shields.io/github/v/release/tonewright/overtone-releases?filter=Timbre*&display_name=release&label=%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89&labelColor=161920&color=d9c08a&style=for-the-badge" alt="ダウンロード"></a>
  <a href="https://tonewright.dev/guides.html"><img src="https://img.shields.io/badge/%E3%82%AC%E3%82%A4%E3%83%89-161920?style=for-the-badge" alt="ガイド"></a>
  <a href="https://discord.gg/QrD7CSGAbC"><img src="https://img.shields.io/badge/Discord-161920?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/orgs/tonewright/projects/1"><img src="https://img.shields.io/badge/%E3%83%AD%E3%83%BC%E3%83%89%E3%83%9E%E3%83%83%E3%83%97-161920?style=for-the-badge" alt="ロードマップ"></a>
</p>

## Overtone と Timbre

<table>
  <tr>
    <td width="50%" valign="top"><h3>Timbre</h3>MODマネージャーです。ファイルや GameBanana からMODをインストールし、キャラクターに着せた状態を3Dで表示します。MODのオン・オフを切り替え、Overtone を最新の状態に保ちます。</td>
    <td width="50%" valign="top"><h3>Overtone</h3>MODローダーです。ゲーム内にMODを表示し、ゲーム内メニューから衣装、スイッチ、表情を変更できます。</td>
  </tr>
</table>

どちらも無料のベータ版で、Windows 10 と 11 に対応しています。初めての方は[はじめに](https://tonewright.dev/getting-started.html)を、すでにMODをお持ちの方は[WWMI からの移行](https://tonewright.dev/from-wwmi.html)をご覧ください。ガイドは英語です。

## お知らせとヘルプ

- [リリース](https://github.com/tonewright/overtone-releases/releases)：各バージョンの変更点
- [ロードマップ](https://github.com/orgs/tonewright/projects/1)：開発中の機能と今後の予定。👍 で投票できます
- [Discord](https://discord.gg/QrD7CSGAbC)：質問、MOD、お知らせ
- [Issues](https://github.com/tonewright/overtone-releases/issues)：不具合の報告

## オープンソースライブラリ

<table>
  <tr><th colspan="2" align="left">ゲームファイルとMOD</th></tr>
  <tr><td><a href="https://github.com/tonewright/urtext">Urtext</a></td><td>Unreal Engine 製ゲームの pak、IoStore コンテナ、アセットをエンジンなしで読み込む</td></tr>
  <tr><td><a href="https://github.com/tonewright/tessitura">Tessitura</a></td><td>ゲームのテクスチャをデコード、縮小、エンコードする</td></tr>
  <tr><td><a href="https://github.com/tonewright/stave">Stave</a></td><td>Overtone のMODファイルを読み込み、編集、検証する</td></tr>
  <tr><td><a href="https://github.com/tonewright/lexicon">Lexicon</a></td><td>MODファイルのショートカットキーを読み込み、テクスチャ名を検証する</td></tr>
  <tr><th colspan="2" align="left">メッシュと動き</th></tr>
  <tr><td><a href="https://github.com/tonewright/inlay">Inlay</a></td><td>GLB モデルを読み込み、作成、編集する</td></tr>
  <tr><td><a href="https://github.com/tonewright/contour">Contour</a></td><td>スキンウェイトを転送し、変形後のメッシュのディテールを復元する</td></tr>
  <tr><td><a href="https://github.com/tonewright/legato">Legato</a></td><td>スケルタルアニメーションにスプリングと布の動きを加える。CPU と GPU に対応</td></tr>
  <tr><td><a href="https://github.com/tonewright/baton">Baton</a></td><td>スキニングされたメッシュを Blender から Rust に渡し、頂点ウェイトを書き戻す</td></tr>
  <tr><th colspan="2" align="left">ランチャー</th></tr>
  <tr><td><a href="https://github.com/tonewright/prelude">Prelude</a></td><td>Windows ゲームを検出、起動、追跡する。Windows と、Proton を使う Linux に対応</td></tr>
  <tr><td><a href="https://github.com/tonewright/backline">Backline</a></td><td>自作のランチャーから Overtone をインストール、修復、削除する</td></tr>
  <tr><th colspan="2" align="left">汎用</th></tr>
  <tr><td><a href="https://github.com/tonewright/tacet">Tacet</a></td><td>整数の条件から、重複、漏れ、適用されないルールを見つける</td></tr>
  <tr><td><a href="https://github.com/tonewright/metronome">Metronome</a></td><td>Rust リポジトリのクレートの順序、ファイルサイズ、ライセンスヘッダー、ドキュメントのリンクを1つのテストで検証する</td></tr>
  <tr><td><a href="https://github.com/tonewright/lumen">Lumen</a></td><td>Timbre と Overtone のダークテーマ。デザイントークンと React コントロール</td></tr>
</table>

1.0 までは API が変わる可能性があるため、タグかコミットを固定してください。Lumen は TypeScript、Baton は Rust と Python、その他は Rust で書かれています。ライセンスは GPL-3.0-or-later、Tacet のみ MIT です。
