<p align="center">
  <img src="https://raw.githubusercontent.com/tonewright/.github/main/profile/banner.png" alt="Tonewright: Overtone, Timbre" width="100%">
</p>

<h3 align="center">《鸣潮》DirectX 12 Mod 工具与开源库</h3>

<p align="center"><a href="https://github.com/tonewright/.github/blob/main/profile/README.md">English</a> · <b>简体中文</b> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.ko.md">한국어</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.ja.md">日本語</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.de.md">Deutsch</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.uk.md">Українська</a></p>

<p align="center">
  <a href="https://tonewright.dev/"><img src="https://img.shields.io/github/v/release/tonewright/overtone-releases?filter=Timbre*&display_name=release&label=%E4%B8%8B%E8%BD%BD&labelColor=161920&color=d9c08a&style=for-the-badge" alt="下载"></a>
  <a href="https://tonewright.dev/guides.html"><img src="https://img.shields.io/badge/%E6%8C%87%E5%8D%97-161920?style=for-the-badge" alt="指南"></a>
  <a href="https://discord.gg/QrD7CSGAbC"><img src="https://img.shields.io/badge/Discord-161920?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/orgs/tonewright/projects/1"><img src="https://img.shields.io/badge/%E8%B7%AF%E7%BA%BF%E5%9B%BE-161920?style=for-the-badge" alt="路线图"></a>
</p>

## Overtone 与 Timbre

<table>
  <tr>
    <td width="50%" valign="top"><h3>Timbre</h3>Mod 管理器。从文件或 GameBanana 安装 Mod，在对应角色上以 3D 显示，可启用或停用 Mod，并让 Overtone 保持最新。</td>
    <td width="50%" valign="top"><h3>Overtone</h3>Mod 加载器。在游戏中显示你的 Mod，并可在游戏内菜单中更换服装、切换开关和表情。</td>
  </tr>
</table>

两者均免费，目前为测试版，支持 Windows 10 和 11。新用户请看[入门指南](https://tonewright.dev/getting-started.html)；已有 Mod 的用户请看[从 WWMI 迁移](https://tonewright.dev/from-wwmi.html)。指南为英文。

## 动态与帮助

- [版本发布](https://github.com/tonewright/overtone-releases/releases)：每个版本的更新内容
- [路线图](https://github.com/orgs/tonewright/projects/1)：正在开发和接下来的内容，可用 👍 投票
- [Discord](https://discord.gg/QrD7CSGAbC)：提问、Mod 与最新消息
- [Issues](https://github.com/tonewright/overtone-releases/issues)：报告问题

## 开源库

<table>
  <tr><th colspan="2" align="left">游戏文件与 Mod</th></tr>
  <tr><td><a href="https://github.com/tonewright/urtext">Urtext</a></td><td>无需引擎即可读取虚幻引擎游戏的 pak、IoStore 容器和资源</td></tr>
  <tr><td><a href="https://github.com/tonewright/tessitura">Tessitura</a></td><td>解码、缩小和编码游戏纹理</td></tr>
  <tr><td><a href="https://github.com/tonewright/stave">Stave</a></td><td>读取、编辑和检查 Overtone Mod 的文件</td></tr>
  <tr><td><a href="https://github.com/tonewright/lexicon">Lexicon</a></td><td>读取 Mod 文件中的快捷键，并检查纹理名称</td></tr>
  <tr><th colspan="2" align="left">网格与动态</th></tr>
  <tr><td><a href="https://github.com/tonewright/inlay">Inlay</a></td><td>读取、创建和编辑 GLB 模型</td></tr>
  <tr><td><a href="https://github.com/tonewright/contour">Contour</a></td><td>传递蒙皮权重，并在网格变形后恢复细节</td></tr>
  <tr><td><a href="https://github.com/tonewright/legato">Legato</a></td><td>为骨骼动画添加弹簧和布料动态，可在 CPU 或 GPU 上运行</td></tr>
  <tr><td><a href="https://github.com/tonewright/baton">Baton</a></td><td>将带蒙皮的网格从 Blender 传给 Rust，再写回顶点权重</td></tr>
  <tr><th colspan="2" align="left">启动器</th></tr>
  <tr><td><a href="https://github.com/tonewright/prelude">Prelude</a></td><td>查找、启动并跟踪 Windows 游戏，支持 Windows 以及使用 Proton 的 Linux</td></tr>
  <tr><td><a href="https://github.com/tonewright/backline">Backline</a></td><td>在你自己的启动器中安装、修复和移除 Overtone</td></tr>
  <tr><th colspan="2" align="left">通用</th></tr>
  <tr><td><a href="https://github.com/tonewright/tacet">Tacet</a></td><td>找出整数条件中的重叠、遗漏和永不生效的规则</td></tr>
  <tr><td><a href="https://github.com/tonewright/metronome">Metronome</a></td><td>用一个测试检查 Rust 仓库的 crate 顺序、文件大小、许可证头和文档链接</td></tr>
  <tr><td><a href="https://github.com/tonewright/lumen">Lumen</a></td><td>Timbre 和 Overtone 的深色主题：设计令牌和 React 控件</td></tr>
</table>

1.0 之前 API 可能会变动，请固定到某个标签或提交。Lumen 使用 TypeScript 编写，Baton 使用 Rust 和 Python，其余使用 Rust。许可证为 GPL-3.0-or-later，Tacet 为 MIT。
