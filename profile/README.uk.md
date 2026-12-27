<p align="center">
  <img src="https://raw.githubusercontent.com/tonewright/.github/main/profile/banner.png" alt="Tonewright: Overtone, Timbre" width="100%">
</p>

<h3 align="center">Інструменти для модів Wuthering Waves на DirectX 12 і бібліотеки з відкритим кодом</h3>

<p align="center"><a href="https://github.com/tonewright/.github/blob/main/profile/README.md">English</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.zh-CN.md">简体中文</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.ko.md">한국어</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.ja.md">日本語</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.de.md">Deutsch</a> · <b>Українська</b></p>

<p align="center">
  <a href="https://tonewright.dev/"><img src="https://img.shields.io/github/v/release/tonewright/overtone-releases?filter=Timbre*&display_name=release&label=%D0%97%D0%B0%D0%B2%D0%B0%D0%BD%D1%82%D0%B0%D0%B6%D0%B8%D1%82%D0%B8&labelColor=161920&color=d9c08a&style=for-the-badge" alt="Завантажити"></a>
  <a href="https://tonewright.dev/guides.html"><img src="https://img.shields.io/badge/%D0%9F%D0%BE%D1%81%D1%96%D0%B1%D0%BD%D0%B8%D0%BA%D0%B8-161920?style=for-the-badge" alt="Посібники"></a>
  <a href="https://discord.gg/QrD7CSGAbC"><img src="https://img.shields.io/badge/Discord-161920?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/orgs/tonewright/projects/1"><img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D0%BD%D0%B8-161920?style=for-the-badge" alt="Плани"></a>
</p>

## Overtone і Timbre

<table>
  <tr>
    <td width="50%" valign="top"><h3>Timbre</h3>Менеджер модів. Встановлює моди з файлу або з GameBanana, показує їх на персонажах у 3D, вмикає й вимикає моди та оновлює Overtone.</td>
    <td width="50%" valign="top"><h3>Overtone</h3>Завантажувач модів. Показує ваші моди в грі. Вбрання, перемикачі й міміку можна змінювати в меню просто під час гри.</td>
  </tr>
</table>

Обидві програми безкоштовні, перебувають у бета-версії та працюють на Windows 10 і 11. Якщо ви тут уперше, прочитайте [Перші кроки](https://tonewright.dev/getting-started.html). Якщо вже маєте моди, прочитайте [Перехід із WWMI](https://tonewright.dev/from-wwmi.html). Посібники англійською.

## Новини й допомога

- [Випуски](https://github.com/tonewright/overtone-releases/releases): що змінилося в кожній версії
- [Плани](https://github.com/orgs/tonewright/projects/1): що розробляється зараз і що буде далі. Голосуйте за допомогою 👍
- [Discord](https://discord.gg/QrD7CSGAbC): запитання, моди й новини
- [Issues](https://github.com/tonewright/overtone-releases/issues): повідомити про проблему

## Бібліотеки з відкритим кодом

<table>
  <tr><th colspan="2" align="left">Файли гри й моди</th></tr>
  <tr><td><a href="https://github.com/tonewright/urtext">Urtext</a></td><td>Читає pak-файли, контейнери IoStore та асети ігор на Unreal Engine без самого рушія</td></tr>
  <tr><td><a href="https://github.com/tonewright/tessitura">Tessitura</a></td><td>Декодує, зменшує та кодує ігрові текстури</td></tr>
  <tr><td><a href="https://github.com/tonewright/stave">Stave</a></td><td>Читає, редагує й перевіряє файли мода Overtone</td></tr>
  <tr><td><a href="https://github.com/tonewright/lexicon">Lexicon</a></td><td>Читає комбінації клавіш і перевіряє назви текстур у файлах модів</td></tr>
  <tr><th colspan="2" align="left">Меші й рух</th></tr>
  <tr><td><a href="https://github.com/tonewright/inlay">Inlay</a></td><td>Читає, створює й редагує моделі GLB</td></tr>
  <tr><td><a href="https://github.com/tonewright/contour">Contour</a></td><td>Переносить ваги скінінгу та відновлює деталі меша після деформації</td></tr>
  <tr><td><a href="https://github.com/tonewright/legato">Legato</a></td><td>Рух пружин і тканини для анімованих скелетів, на CPU або GPU</td></tr>
  <tr><td><a href="https://github.com/tonewright/baton">Baton</a></td><td>Передає меш зі скінінгом із Blender у Rust і записує ваги вершин назад</td></tr>
  <tr><th colspan="2" align="left">Лаунчери</th></tr>
  <tr><td><a href="https://github.com/tonewright/prelude">Prelude</a></td><td>Знаходить, запускає й відстежує ігри для Windows, у Windows та в Linux через Proton</td></tr>
  <tr><td><a href="https://github.com/tonewright/backline">Backline</a></td><td>Встановлює, відновлює й видаляє Overtone з вашого власного лаунчера</td></tr>
  <tr><th colspan="2" align="left">Загальні</th></tr>
  <tr><td><a href="https://github.com/tonewright/tacet">Tacet</a></td><td>Знаходить перетини, прогалини й правила, що ніколи не спрацьовують, в умовах над цілими числами</td></tr>
  <tr><td><a href="https://github.com/tonewright/metronome">Metronome</a></td><td>Одним тестом перевіряє порядок крейтів, розміри файлів, заголовки ліцензій і посилання в документації репозиторію Rust</td></tr>
  <tr><td><a href="https://github.com/tonewright/lumen">Lumen</a></td><td>Темна тема Timbre та Overtone: дизайн-токени й компоненти React</td></tr>
</table>

До версії 1.0 API можуть змінюватися, тому зафіксуйте тег або коміт. Lumen написано на TypeScript, Baton на Rust і Python, решту на Rust. Ліцензія: GPL-3.0-or-later, для Tacet MIT.
