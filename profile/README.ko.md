<p align="center">
  <img src="https://raw.githubusercontent.com/tonewright/.github/main/profile/banner.png" alt="Tonewright: Overtone, Timbre" width="100%">
</p>

<h3 align="center">DirectX 12용 명조: 워더링 웨이브 모드 도구와 오픈 소스 라이브러리</h3>

<p align="center"><a href="https://github.com/tonewright/.github/blob/main/profile/README.md">English</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.zh-CN.md">简体中文</a> · <b>한국어</b> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.ja.md">日本語</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.de.md">Deutsch</a> · <a href="https://github.com/tonewright/.github/blob/main/profile/README.uk.md">Українська</a></p>

<p align="center">
  <a href="https://overtone.tools/"><img src="https://img.shields.io/github/v/release/tonewright/overtone-releases?filter=Timbre*&display_name=release&label=%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C&labelColor=161920&color=d9c08a&style=for-the-badge" alt="다운로드"></a>
  <a href="https://overtone.tools/guides.html"><img src="https://img.shields.io/badge/%EA%B0%80%EC%9D%B4%EB%93%9C-161920?style=for-the-badge" alt="가이드"></a>
  <a href="https://discord.gg/QrD7CSGAbC"><img src="https://img.shields.io/badge/Discord-161920?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://github.com/orgs/tonewright/projects/1"><img src="https://img.shields.io/badge/%EB%A1%9C%EB%93%9C%EB%A7%B5-161920?style=for-the-badge" alt="로드맵"></a>
</p>

## Overtone과 Timbre

<table>
  <tr>
    <td width="50%" valign="top"><h3>Timbre</h3>모드 관리자예요. 파일이나 GameBanana에서 모드를 설치하고, 캐릭터에 입힌 모습을 3D로 보여주고, 모드를 켜고 끄고, Overtone을 최신 상태로 유지해요.</td>
    <td width="50%" valign="top"><h3>Overtone</h3>모드 로더예요. 게임에 모드를 표시하고, 게임 안 메뉴에서 의상, 스위치, 표정을 바꿀 수 있어요.</td>
  </tr>
</table>

둘 다 무료이고 베타 버전이며, Windows 10과 11에서 쓸 수 있어요. 처음이라면 [시작하기](https://overtone.tools/getting-started.html)를, 이미 모드가 있다면 [WWMI에서 옮겨 오기](https://overtone.tools/from-wwmi.html)를 읽어 보세요. 가이드는 영어로 되어 있어요.

## 소식과 도움말

- [릴리스](https://github.com/tonewright/overtone-releases/releases): 버전별 변경 사항
- [로드맵](https://github.com/orgs/tonewright/projects/1): 지금 만들고 있는 것과 다음 계획. 👍로 투표할 수 있어요
- [Discord](https://discord.gg/QrD7CSGAbC): 질문, 모드, 소식
- [Issues](https://github.com/tonewright/overtone-releases/issues): 문제 신고

## 오픈 소스 라이브러리

<table>
  <tr><th colspan="2" align="left">게임 파일과 모드</th></tr>
  <tr><td><a href="https://github.com/tonewright/urtext">Urtext</a></td><td>언리얼 엔진 게임의 pak, IoStore 컨테이너, 에셋을 엔진 없이 읽기</td></tr>
  <tr><td><a href="https://github.com/tonewright/tessitura">Tessitura</a></td><td>게임 텍스처 디코딩, 축소, 인코딩</td></tr>
  <tr><td><a href="https://github.com/tonewright/stave">Stave</a></td><td>Overtone 모드 파일 읽기, 편집, 검사</td></tr>
  <tr><td><a href="https://github.com/tonewright/lexicon">Lexicon</a></td><td>모드 파일의 단축키 읽기와 텍스처 이름 검사</td></tr>
  <tr><th colspan="2" align="left">메시와 움직임</th></tr>
  <tr><td><a href="https://github.com/tonewright/inlay">Inlay</a></td><td>GLB 모델 읽기, 만들기, 편집</td></tr>
  <tr><td><a href="https://github.com/tonewright/contour">Contour</a></td><td>스킨 웨이트 전송과 변형된 메시의 디테일 복원</td></tr>
  <tr><td><a href="https://github.com/tonewright/legato">Legato</a></td><td>애니메이션 스켈레톤의 스프링과 천 움직임. CPU나 GPU에서 실행</td></tr>
  <tr><td><a href="https://github.com/tonewright/baton">Baton</a></td><td>스킨이 적용된 메시를 Blender에서 Rust로 넘기고 버텍스 웨이트를 다시 쓰기</td></tr>
  <tr><th colspan="2" align="left">런처</th></tr>
  <tr><td><a href="https://github.com/tonewright/prelude">Prelude</a></td><td>Windows 게임 찾기, 실행, 추적. Windows와 Proton을 쓰는 Linux 지원</td></tr>
  <tr><td><a href="https://github.com/tonewright/backline">Backline</a></td><td>직접 만든 런처에서 Overtone 설치, 복구, 제거</td></tr>
  <tr><th colspan="2" align="left">범용</th></tr>
  <tr><td><a href="https://github.com/tonewright/tacet">Tacet</a></td><td>정수 조건에서 겹치는 규칙, 빠진 경우, 적용되지 않는 규칙 찾기</td></tr>
  <tr><td><a href="https://github.com/tonewright/metronome">Metronome</a></td><td>Rust 저장소의 크레이트 순서, 파일 크기, 라이선스 헤더, 문서 링크를 테스트 하나로 검사</td></tr>
  <tr><td><a href="https://github.com/tonewright/lumen">Lumen</a></td><td>Timbre와 Overtone의 어두운 테마: 디자인 토큰과 React 컨트롤</td></tr>
</table>

1.0 전에는 API가 바뀔 수 있으니 태그나 커밋을 고정해 주세요. Lumen은 TypeScript, Baton은 Rust와 Python, 나머지는 Rust로 작성했어요. 라이선스는 GPL-3.0-or-later이고, Tacet만 MIT예요.
