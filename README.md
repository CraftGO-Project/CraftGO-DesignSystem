<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo.svg">
    <img alt="CraftGO DesignSystem" src="assets/logo.png" width="650">
  </picture>
</p>
<!-- /logo -->

# CraftGO-DesignSystem

CraftGO 화면의 디자인 기준입니다. 모듈의 웹패널 화면을 만들기 전에 [DESIGN.md](DESIGN.md)를 읽습니다.

| 파일 | 내용 |
|---|---|
| [DESIGN.md](DESIGN.md) | 배치, 탭과 팝업, 색, 글자, 부품, 아이콘, 글, 로고 기준 |
| [tokens.css](tokens.css) | Apple 스타일 색 코드와 모서리·그림자 값 (밝은·어두운 화면) |
| [icons/](icons/) | 아이콘 442개 (24px PNG). 원본 묶음은 [icons.zip](icons.zip) |
| [icons-preview.png](icons-preview.png) | 아이콘을 이름과 함께 한 장에 모은 그림 |

## AI 코딩 도구에 읽히기

모듈 레포의 `DESIGN.md`가 이 레포를 가리킵니다. 직접 읽힐 때는 이 주소를 줍니다.

```
https://raw.githubusercontent.com/CraftGO-Project/CraftGO-DesignSystem/main/DESIGN.md
```

## 고칠 때

실제 패널의 모양이 바뀌면 `DESIGN.md`와 `tokens.css`를 같이 고칩니다. 둘의 색 값은 같아야 합니다.

## 라이선스

[CraftGO License](LICENSE)입니다. CraftGO에서만 쓸 수 있습니다. 아이콘은 예외로, Kryston Schwarze의 coolicons v4.1이고 CC BY 4.0을 따릅니다([표시](icons/LICENSE.md)).
