---
name: SCHOOL:ONE
description: 한 장의 유인물이 수업기록·과제·공지로 갈라지는 학교 인쇄물의 언어
colors:
  ink-green: "#14342A"
  paper: "#F7F8F2"
  ink: "#1A211D"
  red-pen: "#C02F14"
  red-pen-light: "#FF8A6B"
  paper-on-ink: "#E8EAE2"
  ink-soft: "#48534C"
  ink-muted: "#5C6760"
  rule: "#C6CABE"
  paper-shade: "#E4E7DC"
  ink-green-deep: "#0D241C"
  ink-green-mid: "#1E6B4F"
  status-done: "#14713F"
  status-late: "#96530A"
  status-info: "#1C5C9E"
  sub-social: "#1E6B4F"
  sub-eng: "#1C5C9E"
  sub-sci: "#0E7490"
  sub-math: "#96530A"
  sub-kor: "#9B2C4F"
  paper-bright: "#FCFDF8"
  marker-yellow: "#FFE96B"
  marker-red: "#FFB3C7"
  marker-green: "#A8EFC8"
  ink-blue: "#1C4C86"
  ink-olive: "#4F6B2A"
  ink-slate: "#3A3F3B"
  ink-ochre: "#6B4A0E"
  ink-brick: "#8A2716"
typography:
  wordmark:
    fontFamily: "Wanted Sans Variable, sans-serif"
    fontSize: "clamp(3.4rem, 9vw, 8.2rem)"
    fontWeight: 800
    lineHeight: 0.9
    letterSpacing: "-0.045em"
  wordmark-sm:
    fontFamily: "Wanted Sans Variable, sans-serif"
    fontSize: "clamp(3rem, 6.4vw, 5.6rem)"
    fontWeight: 800
    lineHeight: 0.9
    letterSpacing: "-0.045em"
  tagline:
    fontFamily: "MaruBuriSemiBold, MaruBuri, serif"
    fontSize: "clamp(1.15rem, 2.1vw, 1.85rem)"
    fontWeight: 600
    lineHeight: 1.34
    letterSpacing: "-0.02em"
  display:
    fontFamily: "MaruBuriBold, MaruBuri, serif"
    fontSize: "clamp(2.1rem, 4.9vw, 4.5rem)"
    fontWeight: 700
    lineHeight: 1.16
    letterSpacing: "-0.03em"
  display-sm:
    fontFamily: "MaruBuriBold, MaruBuri, serif"
    fontSize: "clamp(2rem, 4.4vw, 3.4rem)"
    fontWeight: 700
    lineHeight: 1.22
    letterSpacing: "-0.03em"
  headline:
    fontFamily: "MaruBuriSemiBold, MaruBuri, serif"
    fontSize: "clamp(1.7rem, 3.3vw, 2.5rem)"
    fontWeight: 600
    lineHeight: 1.28
    letterSpacing: "-0.02em"
  hero:
    fontFamily: "MaruBuriBold, MaruBuri, serif"
    fontSize: "2.1rem"
    fontWeight: 700
    lineHeight: 1.24
    letterSpacing: "-0.02em"
  stat:
    fontFamily: "MaruBuriBold, MaruBuri, serif"
    fontSize: "1.625rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  section:
    fontFamily: "MaruBuriSemiBold, MaruBuri, serif"
    fontSize: "1.5rem"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "-0.02em"
  subhead:
    fontFamily: "MaruBuriSemiBold, MaruBuri, serif"
    fontSize: "1.3rem"
    fontWeight: 600
    lineHeight: 1.34
    letterSpacing: "-0.015em"
  title:
    fontFamily: "Wanted Sans Variable, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 700
    lineHeight: 1.45
    letterSpacing: "-0.01em"
  body:
    fontFamily: "Wanted Sans Variable, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.72
    letterSpacing: "0"
  small:
    fontFamily: "Wanted Sans Variable, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: "0"
  micro:
    fontFamily: "Wanted Sans Variable, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "0.14em"
  diagram:
    fontFamily: "Wanted Sans Variable, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "0.08em"
rounded:
  none: "0px"
  sm: "2px"
  seal: "999px"
spacing:
  xs: "6px"
  sm: "12px"
  md: "20px"
  lg: "36px"
  xl: "64px"
  section: "112px"
components:
  button-primary:
    backgroundColor: "{colors.ink-green}"
    textColor: "{colors.paper}"
    rounded: "{rounded.none}"
    padding: "15px 30px"
  button-primary-hover:
    backgroundColor: "{colors.ink-green-deep}"
    textColor: "{colors.paper}"
  button-secondary:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "14px 28px"
  button-mark:
    backgroundColor: "{colors.red-pen}"
    textColor: "{colors.paper}"
    rounded: "{rounded.none}"
    padding: "15px 30px"
  input-field:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "9px 2px"
  sheet:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "{spacing.lg}"
---

# Design System: SCHOOL:ONE

## Overview

**Creative North Star: "인쇄된 학습지"**

한국 고등학교에서 매 수업 손에 쥐는 물건은 프린트물이다. 문항 번호가 왼쪽에 붙고, 답을 적을 자리는 밑줄로 비어 있고, 표는 괘선으로 갈리고, 왼쪽 위 모서리는 스테이플로 물려 있다. 교사의 빨간 볼펜과 결재란의 도장만이 검은 인쇄 위에 다른 색으로 얹힌다. SCHOOL:ONE이 없애려는 것이 바로 이 종이이므로, 제품은 그 종이의 문법으로 말한다. 향수가 아니라 인계다.

지면은 형광등 아래 갓 뽑은 복사용지다. 따뜻한 크림색이 아니라 밝고 서늘한 회백색이며, 잉크는 순검은색이 아니라 마른 등사 잉크의 먹녹이다. 먹녹은 악센트가 아니라 지면을 통째로 뒤집는 색이다. 한 구획 전체가 먹녹으로 잠기고 그 위에 종이색 글자가 얹힌다. 빨강은 교사의 볼펜과 승인 도장에만 쓰이며, 화면의 10%를 넘지 않을 때만 신호로 작동한다.

깊이는 그림자로 만들지 않는다. 인쇄에서 깊이는 두 판이 어긋나 겹칠 때 생기며, 이 시스템의 유일한 입체 장치는 흐림 없는 단단한 오프셋이다. 부유하는 판, 유리, 발광은 종이에 존재하지 않으므로 이 시스템에도 없다.

**Key Characteristics:**
- 형광등 아래 복사용지 지면, 마른 등사 잉크의 먹녹, 채점 볼펜의 주홍 하나
- 괘선과 문항 번호가 격자를 만든다. 떠 있는 카드가 아니라 구획된 지면
- 모서리는 직각. 둥근 것은 도장뿐
- 깊이는 흐림 없는 인쇄 오프셋
- 제목은 명조, 본문은 산스. 인쇄물의 격과 화면의 또렷함

## Colors

형광등이 켜진 교실에서 복사용지와 마른 잉크가 만드는 대비. 지면과 구조는 차분하지만 **손으로 표시하는 것과 상태를 알리는 것에는 진짜 채도를 쓴다.** 형광펜은 실제로 형광이고, 과목은 시간표처럼 색으로 갈리며, 제출 완료와 미제출은 서로 다른 색상이다. 채도를 전부 눌러 회녹색으로 만들면 지면이 아니라 먼지가 된다.

### Primary
- **먹녹 Dried Ink Green** (`{colors.ink-green}`): 지면을 뒤집는 색. 헤더, 푸터, 강조 구획, 기본 버튼처럼 영역 전체를 잠근다. 악센트로 조금씩 쓰지 않는다.
- **깊은 먹녹 Deep Ink** (`{colors.ink-green-deep}`): 먹녹 표면의 눌린 상태와 호버.

### Secondary
- **채점 주홍 Red Pen** (`{colors.red-pen}`): 교사의 빨간 볼펜과 승인 도장. 승인, 마감 임박, 미제출, 오프셋 그림자에만 쓴다. 지면 위에서만 쓸 수 있다. 접힌 지면(`{colors.paper-shade}`) 위에서도 4.5:1을 넘도록 이 값으로 정했다.
- **밝은 주홍 Red Pen on Ink** (`{colors.red-pen-light}`): 먹녹 지면 위에서 주홍이 필요할 때의 대체값. 먹녹 위 주홍은 2.59:1로 읽히지 않으므로 반드시 이 값으로 바꾼다.

### Neutral
- **복사용지 Copy Paper** (`{colors.paper}`): 기본 배경. 형광등 아래의 차가운 회백.
- **접힌 지면 Paper Shade** (`{colors.paper-shade}`): 표의 머리행, 교차 줄무늬, 비활성 영역.
- **먹 Ink** (`{colors.ink}`): 지면 위 본문. 순검정이 아니라 종이에 스민 먹빛.
- **흐린 먹 Faded Ink** (`{colors.ink-soft}`): 지면 위 보조 문구와 라벨.
- **더 흐린 먹 Muted Ink** (`{colors.ink-muted}`): 메타 정보와 캡션. 지면 위 5.0:1로, 본문 대비 하한을 지키는 가장 옅은 값이다.
- **역상 지면 Paper on Ink** (`{colors.paper-on-ink}`): 먹녹 위 본문. 회색이 아니라 종이색에서 뽑은 값.
- **괘선 Rule** (`{colors.rule}`): 1px 인쇄 괘선, 표와 구획의 경계.
- **밝은 지면 Paper Bright** (`{colors.paper-bright}`): 먹녹 위 버튼의 호버처럼 종이가 한 단계 밝아지는 자리.

### Tertiary
형광펜과 필기 잉크. 학생이 손으로 남기는 것에만 쓰며, UI의 상태색으로 전용하지 않는다.

- **형광펜 노랑·분홍·초록** (`{colors.marker-yellow}` / `{colors.marker-red}` / `{colors.marker-green}`): 교사가 문장에 표시한 중요·시험·과제 자국. 실제 형광펜의 채도를 그대로 쓴다. 파스텔로 눌러 놓으면 표시가 아니라 얼룩이 된다.
- **필기 잉크** (`{colors.ink-blue}` / `{colors.ink-olive}` / `{colors.ink-slate}` / `{colors.ink-ochre}` / `{colors.ink-brick}`): 손필기 펜 색과 학생 번호 칩. 모두 종이 위에서 흰 글자와 4.5:1 이상을 유지하는 어두운 잉크다.

### Named Rules
**The Red Pen Rule.** 주홍은 교사가 손으로 표시하는 자리에만 쓴다. 승인, 마감, 미제출, 오프셋 그림자. 어떤 화면에서도 10%를 넘기지 않으며, 장식으로 쓰는 순간 신호이기를 그만둔다.

**The Live Status Rule.** 상태는 명도가 아니라 색상으로 구분한다. 제출 완료는 초록(`{colors.status-done}`), 미제출과 마감은 주홍(`{colors.red-pen}`), 지각은 황토(`{colors.status-late}`), 예정과 안내는 청(`{colors.status-info}`). 먹녹으로 통일하면 한눈에 갈리지 않는다.

**The Subject Color Rule.** 과목은 시간표의 관습대로 색으로 구분한다. 통합사회 초록, 영어 청, 과학 청록, 수학 황토, 국어 자주. 과목 배지와 교시 칩, 갈래 도해가 같은 색을 공유해 화면 사이의 연결을 만든다.

**The Flooded Field Rule.** 먹녹은 영역을 통째로 잠글 때만 쓴다. 12px 아이콘 배경이나 얇은 테두리에 흩뿌리면 이 시스템이 아니다.

**The No Gray on Color Rule.** 색이 깔린 지면 위의 글자는 회색이 될 수 없다. 먹녹 위 본문은 `{colors.paper-on-ink}`, 주홍이 필요하면 `{colors.red-pen-light}`.

## Typography

**Display Font:** MaruBuri (마루 부리, 네이버) — 화면에서 읽히도록 만든 한글 명조
**Body Font:** Wanted Sans Variable (원티드 산스)
**Label Font:** Wanted Sans Variable, 대문자 트래킹 0.14em

**Character:** 교과서와 유인물의 본문이 명조였던 기억을 제목이 가져가고, 표와 폼에서 또렷해야 하는 몫은 산스가 가져간다. 국내 서비스의 기본값이 된 Pretendard와 골격이 다른 산스를 고른 것은 흔한 인상을 피하기 위한 결정이다.

### Hierarchy

이 14단계가 전부다. 코드에는 `--fs-*` 토큰으로 존재하며, 리터럴 크기를 새로 쓰지 않는다.

- **Wordmark** (`--fs-wordmark`, `clamp(3.4rem, 9vw, 8.2rem)`): 랜딩 첫 화면의 워드마크 락업. SCHOOL과 :ONE을 두 줄로 나누며 각 줄은 `white-space:nowrap`으로 절대 끊지 않는다.
- **Wordmark-sm** (`--fs-wordmark-sm`, `clamp(3rem, 6.4vw, 5.6rem)`): 앱 로그인 화면의 워드마크. 같은 락업을 절반 폭 패널에 맞춘 값이다.
- **Tagline** (`--fs-tagline`, `clamp(1.15rem, 2.1vw, 1.85rem)`): 워드마크 바로 아래 한 줄. 워드마크가 선 화면에서 설명은 이 한 줄로 끝낸다.
- **Display** (`--fs-display`, `clamp(2.1rem, 4.9vw, 4.5rem)`): 랜딩의 지면 표제. 한 화면에 하나. 한글은 `word-break:keep-all`로 낱말 중간에서 끊지 않는다.
- **Display-sm** (`--fs-display-sm`, `clamp(2rem, 4.4vw, 3.4rem)`): 닫는 지면의 표제.
- **Headline** (`--fs-headline`, `clamp(1.7rem, 3.3vw, 2.5rem)`): 구획 표제. 문항 번호를 같은 크기로 품는다.
- **Hero** (`--fs-hero`, 2.1rem): 로그인 좌측 표제, 수업 코드 입력처럼 고정 크기 표제.
- **Stat** (`--fs-stat`, 1.625rem): 지표 수치.
- **Section** (`--fs-section`, 1.5rem): 앱 화면 제목.
- **Subhead** (`--fs-subhead`, 1.3rem): 소제목, 슬라이드 표제.
- **Title** (`--fs-title`, 1.125rem): 행과 카드의 제목.
- **Body** (`--fs-body`, 1rem): 본문. 측정폭 65–75ch.
- **Small** (`--fs-small`, 0.875rem): 보조 문구, 메타, 캡션.
- **Micro** (`--fs-micro`, 0.75rem): 라벨, 배지, 표 머리행, 문항 번호. 하한이다.
- **Diagram** (`--fs-dg` 12px / `--fs-dg-lg` 14px): SVG 도판 라벨. viewBox 단위이므로 화면에서는 그보다 크게 렌더된다.

### Named Rules
**The Item Number Rule.** 문항 번호(`1.`, `2.`)는 순서가 실제로 정보일 때만 붙이고, 표제와 같은 크기로 제목 안에 넣는다. 이 제품에서 순서는 정보다. 수업은 승인을 거쳐 세 갈래로 갈라지고 학생 화면에서 다시 만나며, 번호는 그 경로의 좌표다. 순서가 없는 목록에 번호를 붙이면 장식이 된다.

**The Wordmark Lockup Rule.** 워드마크는 SCHOOL / :ONE 두 줄 락업이다. 각 줄은 끊지 않으며, 콜론은 채점 주홍, ONE은 밝은 먹녹으로 갈라 로고 자체가 "여럿을 하나로 모은다"를 말한다. 워드마크가 선 화면에서 나머지 글자는 모두 같은 흰색(또는 먹빛) 하나로 물러난다.

**The Serif Stays Big Rule.** 명조는 표제에만 쓴다. 표, 폼, 라벨, 14px 이하 어디에도 명조를 내리지 않는다.

**The Ramp Only Rule.** 글자 크기는 `--fs-*` 토큰으로만 지정한다. 새 리터럴 값을 쓰고 싶으면 램프에 단계를 추가하고 이 문서를 함께 고친다.

**The 12px Floor Rule.** 글자는 12px(0.75rem) 아래로 내려가지 않는다. 인쇄물의 작은 라벨을 흉내 내려다 화면에서 읽히지 않는 것이 이 세계의 가장 쉬운 실패다.

## Layout

지면은 최대 1180px, 읽는 구획은 68ch에서 멈춘다. 좌우 여백은 모바일 20px, 데스크톱 40px.

구조의 단위는 카드가 아니라 **구획된 지면**이다. 구획은 1px 괘선으로 갈리며, 배경색이 바뀌는 자리에서만 경계가 사라진다. 표는 세로 괘선 없이 가로 괘선만으로 행을 가른다.

랜딩은 세 갈래 통로 구조를 쓴다. 하나의 원본(수업 한 차시)이 승인 지점에서 갈라져 세 개의 병렬 통로(수업기록·과제·공지)로 흐르고, 학생 화면에서 재결합한다. 통로는 가로 스크롤 스냅으로 하나씩 걸어 들어가며, 좁은 화면에서는 세로로 쌓이되 순서와 번호를 유지한다.

수직 리듬: 구획 사이 112px, 구획 안 덩어리 사이 36px, 붙은 요소 사이 12px. 표제 위 공간은 항상 아래보다 넓다.

앱은 좌측 236px 고정 레일과 본문. 860px 이하에서 레일은 하단 탭으로 내려간다.

## Elevation & Depth

이 시스템에는 흐린 그림자가 없다. 종이 위에서 깊이는 두 인쇄판이 어긋나 생기며, 그것을 그대로 쓴다.

### Shadow Vocabulary
- **인쇄 오프셋 Print Offset** (`box-shadow: 4px 4px 0 {colors.red-pen}`): 기본 실행 버튼과 승인이 걸린 요소. 흐림 0. 눌리면 오프셋이 0으로 줄고 요소가 그만큼 이동한다.
- **얕은 오프셋 Shallow Offset** (`box-shadow: 2px 2px 0 {colors.ink-green}`): 지면 위 강조 구획과 도장 배지.

### Named Rules
**The Zero Blur Rule.** `box-shadow`의 blur는 언제나 0이다. 흐림이 들어가는 순간 종이가 아니라 떠 있는 판이 된다.

## Shapes

모든 모서리는 직각(`0px`)이다. 입력 필드, 버튼, 구획, 표, 배지까지 예외가 없다.

둥근 것은 **도장**뿐이다. 승인 표시는 원형(`999px`) 주홍 테두리에 -8도로 기울어 찍힌다. 도장은 이 시스템에서 유일하게 회전과 곡선이 허용된 요소이며, 그래서 눈에 띈다.

빈칸은 밑줄로 표시한다. 입력 필드는 사방 테두리 대신 아래쪽 1px 괘선만 두고, 초점이 가면 괘선이 2px 먹녹으로 굵어진다. 유인물의 빈칸이 그렇게 생겼다.

## Components

### Buttons
- **Shape:** 직각(0px). 라벨은 대문자 트래킹 0.14em.
- **Primary:** 먹녹 지면에 종이색 글자, 15px 30px. 인쇄 오프셋 그림자(주홍, blur 0).
- **Hover / Focus:** 배경이 깊은 먹녹으로. 눌리면 오프셋이 0이 되고 버튼이 4px 이동해 도장이 눌리는 감각을 만든다. 초점은 2px 주홍 외곽선, offset 2px.
- **Secondary:** 지면색 배경에 1px 먹 테두리, 그림자 없음.
- **Mark (주홍):** 승인과 발송처럼 되돌리기 어려운 실행에만. 주홍 지면에 종이색 글자.

### Cards / Containers
- **Corner Style:** 직각(0px).
- **Background:** 지면색 또는 먹녹. 중간 회색 배경은 쓰지 않는다.
- **Shadow Strategy:** 기본은 그림자 없음. 강조가 필요하면 얕은 오프셋.
- **Border:** 1px 괘선.
- **Internal Padding:** 20px, 넓은 구획은 36px.
- **금지:** 구획 안에 또 구획을 넣지 않는다. 안쪽 내용은 괘선으로 가른다.

### Inputs / Fields
- **Style:** 배경 없음, 아래쪽 1px 괘선만. 유인물의 빈칸.
- **Focus:** 아래 괘선이 2px 먹녹으로. 배경은 그대로.
- **Error:** 괘선이 2px 주홍으로 바뀌고 아래에 주홍 문구. 문제와 복구 방법을 함께 적는다.

### Navigation
- **Style:** 상단 얇은 인쇄 헤더. 좌측에 로고, 우측에 문서번호 형식의 메타. 아래 1px 괘선.
- **States:** 기본은 흐린 먹, 호버는 먹, 현재 위치는 먹녹 + 아래 2px 밑줄.
- **Mobile:** 앱 레일은 하단 탭. 랜딩 헤더는 로고와 실행 하나만 남긴다.

### Seal (승인 도장)
교사 승인이 완료된 것을 표시하는 서명 요소. 원형 주홍 2px 테두리, -8도 회전, 안쪽에 대문자 라벨. 승인 이전 상태에는 절대 나타나지 않는다. 이 제품에서 승인은 가장 중요한 사건이므로 표시도 가장 강하다.

### Rule Grid (괘선 격자)
표와 명단의 기본형. 가로 괘선만으로 행을 가르고 세로 괘선은 두지 않는다. 머리행은 접힌 지면색 바탕에 라벨 서체. 행 호버는 접힌 지면색.

## Do's and Don'ts

### Do:
- **Do** 먹녹을 구획 전체에 붓는다. 헤더, 푸터, 강조 띠는 통째로 잠긴다.
- **Do** 주홍을 교사가 손으로 표시하는 자리에만 쓴다(승인, 마감, 미제출, 오프셋).
- **Do** 그림자의 blur를 0으로 유지한다.
- **Do** 입력 필드를 아래 괘선만으로 만든다.
- **Do** 색 지면 위 본문에 `{colors.paper-on-ink}`를 쓴다.
- **Do** 표제 위 공간을 아래보다 넓게 둔다.
- **Do** 문항 번호를 순서가 정보인 곳에만 붙인다. 번호는 표제와 같은 크기로 제목 안에 넣고, 제목 위에 뜨는 작은 라벨로 두지 않는다.
- **Do** 상태 표시를 정적으로 둔다. 살아 있는 데이터가 아닌 것에 맥동 애니메이션을 붙이지 않는다.

### Don't:
- **Don't** Inter, Roboto, 시스템 기본 글꼴을 쓰지 않는다. 제목은 MaruBuri, 본문은 Wanted Sans.
- **Don't** 파랑이나 보라 계열 그라데이션 배경을 쓰지 않는다. 국내 에듀테크가 이미 파랑이고, 그 인상은 이 제품의 것이 아니다.
- **Don't** 구획 안에 구획을 중첩하지 않는다.
- **Don't** 색이 깔린 지면 위에 회색 본문을 올리지 않는다.
- **Don't** 튕기는 바운스나 되돌아오는 오버슈트 이징을 쓰지 않는다. 종이는 튕기지 않는다.
- **Don't** 웃는 학생이나 교실 스톡 사진을 쓰지 않는다. 제품이 실제로 하는 일을 화면으로 보여준다.
- **Don't** 상태색을 먹녹이나 회색으로 통일하지 않는다. 제출 완료·미제출·지각·예정은 서로 다른 색상이어야 한다.
- **Don't** 형광펜과 과목색의 채도를 낮추지 않는다. 지면이 차분한 것과 표시가 흐린 것은 다르다.
- **Don't** 둥근 모서리를 쓰지 않는다. 승인 도장과 펜 색 스와치(잉크 방울)만 예외다.
- **Don't** 제목 위에 트래킹된 작은 라벨(아이브로)을 얹지 않는다. 머리글이 필요하면 괘선 사이의 문서 머리글로 만든다.
- **Don't** 먹녹 지면 위에 `{colors.red-pen}`을 올리지 않는다(2.59:1). `{colors.red-pen-light}`로 바꾼다.
