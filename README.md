# 🐟 Boids Flocking — 크레이그 레이놀즈의 군집 알고리즘 인공생명 시뮬레이션

> **Craig Reynolds의 Boids 알고리즘** 기반 — 수백 개의 빛나는 삼각형 입자가 마치 물고기 떼·새떼처럼 유기적으로 군집 비행하며 화면을 돌아다닙니다. 마우스 커서가 다가가면 *포식자를 피하듯* 급격히 흩어졌다가 다시 부드럽게 뭉치는 **창발(emergence)** 인공생명 시뮬레이션.

[🇰🇷 한국어 (기본)](#) · [🇺🇸 English](#english)

---

## 🎬 라이브 데모 (Live Demo)

> **👉 [https://sigco3111.github.io/boids-flocking/](https://sigco3111.github.io/boids-flocking/)** — 브라우저에서 바로 실행 (60fps · Canvas 2D)

| | |
|---|---|
| ![Demo](https://img.shields.io/badge/Live-Demo-222222?style=for-the-badge&logo=githubpages&logoColor=white) | [![Repo](https://img.shields.io/badge/GitHub-sigco3111%2Fboids--flocking-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sigco3111/boids-flocking) |
| ![Status](https://img.shields.io/badge/Status-Live-22C55E?style=flat-square) | ![Stack](https://img.shields.io/badge/Stack-Canvas_2D-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| ![License](https://img.shields.io/badge/License-MIT-F1C40F?style=flat-square) | ![Deps](https://img.shields.io/badge/Dependencies-0-9CA3AF?style=flat-square) |

### 🎮 빠른 사용법

1. 위 데모 링크 클릭 → 브라우저에서 페이지 열기
2. **자동 군집 비행** — 페이지 로드 즉시 수백 개 입자가 유기적으로 응집·정렬·분리
3. **마우스 이동** — 커서 주변 입자들이 *포식자 회피*처럼 급격히 흩어짐
4. **마우스 클릭(홀드)** — 강한 회피 반경 발동, 떼가 결정적으로 분산
5. **마우스 떼기** — 보이드들이 자연스럽게 재응집하여 떼 형태로 복귀

---

## 🤖 생성 정보 (How this was made)

이 프로젝트의 코드는 아래 모델과 프롬프트를 이용해 **자동으로 생성**되었습니다.

### 📝 사용된 프롬프트 (원문)

```
크레이그 레이놀즈의 Boids 알고리즘을 적용하여 수백 개의 빛나는 삼각형 입자들이 마치 물고기 떼나 새떼처럼 유기적으로 군집 비행을 하며 화면을 돌아다니되, 마우스 커서가 다가가면 포식자를 피하듯 급격히 흩어졌다가 다시 부드럽게 뭉치는 생동감 넘치는 인공생명 시뮬레이션을 캔버스에 구현해줘.

Implementation Advice: Use HTML5 Canvas or Three.js. Implement the three core Boids rules: Separation, Alignment, Cohesion. Add a fourth rule for "Fleeing" from the mouse coordinates. 모든 의존관계의 코드를 하나의 HTML에 담는 형태로 코드 작성.
```

### 구현 핵심 기술

| 항목 | 접근법 |
|---|---|
| **3-규칙 Boids** | Separation(분리) · Alignment(정렬) · Cohesion(응집) — Craig Reynolds 1986 |
| **Fleeing (4번째 규칙)** | 마우스 좌표에서 멀어지는 가속도를 4번째 규칙으로 가산, 포식자 모사 |
| **이웃 검사** | Spatial Hash Grid로 N² → O(N) 충돌 검사 (수백 마리 60fps) |
| **시각화** | HTML5 Canvas 2D + 삼각형 폴리곤 + 가산 블렌딩 발광 |
| **속도 안정성** | max-speed / max-force 상한으로 부드러운 가속·감속 |
| **관성 + 댐핑** | 흩어진 후 자연스러운 재응집 (튀지 않는 organic 모션) |

### 생성 환경

| 항목 | 값 |
|------|-----|
| **AI 도구** | OpenCode CLI |
| **모델** | `MiniMax-M3` |
| **입력 방식** | 위 프롬프트 1-shot |
| **방식** | 단일 HTML + ESM CDN 인라인 임포트 |
| **후처리** | 사람이 README 작성 및 구조 정리 |

---

## ✨ Features

- 🐟 **수백 개 보이드** — Boids 4-규칙 (Separation/Alignment/Cohesion/Fleeing)
- 🦅 **자연스러운 군집** — N² → O(N) Spatial Hash Grid로 60fps 안정
- 💥 **포식자 회피** — 마우스 접근 시 *급격한 흩어짐* → 4번째 규칙 (Fleeing)
- 🔄 **자동 재응집** — 흩어진 후 부드러운 댐핑으로 떼 형태로 복귀
- 🎨 **빛나는 삼각형** — 가산 블렌딩 + 마우스 방향 그라데이션
- 📊 **HUD** — 보이드 수 · FPS · 마우스 거리 실시간 표시
- ⌨️ **H 또는 ×** — 컨트롤 가이드 표시/숨김 (페이지 하단)
- 📦 **제로 의존성** — 단일 HTML, Canvas 2D만 사용
- 🌌 **유기적 창발** — 단순 4규칙만으로 *떼 지성* 출현 (Emergence)

---

## 🚀 실행 방법 (Quick Start)

### 방법 1: 로컬 서버 (권장)
```bash
cd path/to/boids-flocking
python3 -m http.server 8000
# → http://localhost:8000 접속
```

> ⚠️ `index.html` 더블클릭은 CORS / ESM 제약으로 일부 모듈이 차단될 수 있어요. **로컬 서버 권장.**

### 방법 2: 라이브 데모
별도 설치 없이 바로 확인:
👉 **https://sigco3111.github.io/boids-flocking/**

---

## 🎮 조작법 (Controls)

| 입력 | 효과 |
|---|---|
| **자동 비행** | 페이지 로드 즉시 무한 군집 비행 (플레이 없이도 진행) |
| **마우스 이동** | 포식자 위치 — 주변 보이드들이 급격히 흩어짐 (Fleeing) |
| **마우스 클릭(홀드)** | 강한 회피 반경 — 떼가 결정적으로 분산 |
| **마우스 떼기** | 보이드들이 자연스럽게 재응집하여 떼 형태로 복귀 |
| **H** 또는 우상단 × | 컨트롤 가이드 표시/숨김 |

---

## 🛠️ 기술 스택 (Tech Stack)

| 영역 | 사용 기술 |
|---|---|
| **렌더링** | HTML5 Canvas 2D Context |
| **시각화** | 삼각형 폴리곤 + 가산 블렌딩 |
| **물리** | 4-규칙 Boids (분리·정렬·응집·회피) |
| **이웃 검사** | Spatial Hash Grid (셀 기반 O(N)) |
| **색상** | HSL 실시간 보간 (방향·속도 기반) |
| **루프** | `requestAnimationFrame` + FPS 모니터 |
| **의존성** | 없음 (Vanilla JS) |

---

## 🎨 디자인 결정 (Design Choices)

브레인스토밍 단계에서 내린 결정:

| 결정 포인트 | 선택 | 이유 |
|---|---|---|
| **시각화** | HTML5 Canvas 2D (Three.js 아님) | 2D 시뮬레이션에 가장 가볍고, 4규칙만으로 충분한 인상 |
| **Boids 규칙 수** | 4 (3 + Fleeing) | Reynolds의 3규칙에 사용자 입력 반응성 추가 |
| **이웃 검사** | Spatial Hash Grid | N² → O(N) — 수백 마리 60fps의 핵심 |
| **회피 강도** | 마우스 거리 반비례 (탐폰 효과) | 가까울수록 강한 회피 — *포식자* 느낌 강화 |
| **재응집 속도** | 부드러운 댐핑 (튀지 않게) | 단순 `max-speed`가 아닌 `max-force` 상한 |
| **시각 톤** | 어두운 배경 + 빛나는 삼각형 | 자연 관찰 + 네온 미학 양립 |
| **인터랙션 깊이** | 2단 (마우스 hover + click) | 단순 vs 강회피 둘 다 시도 가능 |
| **페어 효과** | 방향 그라데이션 | 각 보이드가 *어디로 향하는지* 시각화 |

### 직접 커스터마이즈하고 싶다면

`index.html` 상단에서 다음 상수를 조정하면 분위기를 바꿀 수 있어요:

```js
const CONFIG = {
  BOID_COUNT: 300,        // 보이드 수 (성능 트레이드오프)
  MAX_SPEED: 2.2,         // 보이드 최대 속도 (너무 빠르면 군집 효과 사라짐)
  MAX_FORCE: 0.05,        // 보이드 회전력 상한 (튀지 않게)
  PERCEPTION_RADIUS: 50,  // 이웃 인식 반경
  SEPARATION_RADIUS: 25,  // 분리 강제 적용 거리
  FLEE_RADIUS: 120,       // 마우스 포식자 영향 반경
  FLEE_STRENGTH: 0.08,    // Fleeing 가중치 (높을수록 격렬한 흩어짐)
  PALETTE: 'cyan-magenta',// cyan-magenta / outrun / mono
  // ... 더 많은 옵션은 코드 내 주석 참조
};
```

> **추천 실험**: `BOID_COUNT`를 1000으로 늘리고 `MAX_FORCE`를 0.02로 낮추면 *수천 마리 떼*의 매크로 패턴이 살아납니다. `FLEE_STRENGTH`를 0.2로 올리면 마우스 회피가 *폭발적 흩어짐*으로 전환.

---

## 🗺️ Roadmap

- [x] **v0.0** — 저장소 초기화 + 코딩미션 1차 README
- [x] **v0.1** — Boids 3규칙 (Separation / Alignment / Cohesion) + Spatial Hash Grid
- [x] **v0.2** — Fleeing 4번째 규칙 (마우스 포식자) + UI 폴리시
- [x] **v0.3** — 색상 그라데이션 + HUD + 컨트롤 가이드
- [x] **v1.0** — GitHub Pages 배포 + 라이브 데모 + README 다층 구조화 ✅
- [ ] **v1.1 (예정)** — 3D 모드 (Three.js 전환, 깊이감 있는 떼 비행)
- [ ] **v1.2 (예정)** — 환경 장애물 (지형 · 먹이 · 다른 종과의 경쟁)
- [ ] **v2.0 (예정)** — 개체 간 통신 시뮬레이션 (음파 · 비주얼 큐)

---

## 📂 프로젝트 구조

```
boids-flocking/
├── README.md        # 이 문서 (다층 구조 + 한/영 통합)
└── index.html       # 단일 HTML (모든 코드 인라인, Canvas 2D)
```

> **단일 파일 구조 채택 이유** — 시뮬레이션 데모 성격 + Canvas 2D만으로 충분 + 즉시 공유 가능. 빌드 단계 없이 파일 하나만 열면 어디서든 실행됩니다.

---

## 📜 License

MIT © 2026 sigco3111

---

## 🇺🇸 English

### Overview

**Boids Flocking** is an emergent artificial-life simulation based on **Craig Reynolds' Boids algorithm (1986)**. Hundreds of glowing triangles flock and school organically across the screen — separation, alignment, cohesion, plus a 4th **Fleeing** rule that sends them scattering from the mouse *as if evading a predator*. The hallmark **emergent** behavior of Reynolds' algorithm emerges from these 4 simple rules.

### AI Generation

The code in this repository was authored via **OpenCode CLI** using the **MiniMax-M3** model with the prompt shown in the Korean section above. All design choices and prompt engineering were performed by the repository owner.

| Item | Value |
|---|---|
| **Model** | `MiniMax-M3` |
| **Runtime** | OpenCode CLI |
| **Output** | Single HTML (Canvas 2D, Vanilla JS) |
| **License** | MIT |
| **Dependencies** | None |

### Features

- 🐟 **Hundreds of boids** — 4 rules: Separation / Alignment / Cohesion / Fleeing
- 🦅 **Natural flocking** — Spatial Hash Grid brings N² → O(N) so 60fps holds
- 💥 **Predator avoidance** — Mouse cursor triggers sharp Fleeing response
- 🔄 **Auto re-flocking** — Spring-damped cohesion pulls the school back together
- 🎨 **Glowing triangles** — Additive-blend with directional HSL gradient
- 📊 **HUD** — Boid count, FPS, mouse distance live-updated
- ⌨️ **H or ×** — Toggle control guide overlay
- 📦 **Zero dependencies** — Single HTML, Canvas 2D only

### Controls

| Input | Effect |
|---|---|
| **Auto** | Boids start flocking immediately on page load |
| **Mouse move** | Predator position — nearby boids scatter (Fleeing rule) |
| **Mouse hold** | Stronger flee radius — school decisively disperses |
| **Mouse release** | Boids naturally re-coalesce into flock form |
| **H** or top-right × | Toggle controls guide |

### Quick Start

```bash
python3 -m http.server 8000
# → http://localhost:8000
```

Or just open the live demo: **https://sigco3111.github.io/boids-flocking/**

### Stack

- **Canvas 2D** — HTML5 rendering + additive blending
- **Boids 4 rules** — Separation · Alignment · Cohesion · Fleeing
- **Spatial Hash Grid** — Cell-based O(N) neighbor lookup
- **HSL gradients** — Direction & speed-based color
- **Vanilla JS** — Zero dependencies

### Roadmap

- [x] **v0.0** — Initial repo + coding-mission v1 README
- [x] **v0.1** — 3 Boids rules + Spatial Hash Grid
- [x] **v0.2** — Fleeing 4th rule (mouse) + UI polish
- [x] **v0.3** — Color gradient + HUD + control guide
- [x] **v1.0** — GitHub Pages deploy + live demo + multi-layer README
- [ ] **v1.1 (planned)** — 3D mode (Three.js port for depth)
- [ ] **v1.2 (planned)** — Environment obstacles (terrain · food · competing species)
- [ ] **v2.0 (planned)** — Inter-agent communication (sound waves · visual cues)

### Customize

Top of `index.html`:

```js
const CONFIG = {
  BOID_COUNT: 300,         // perf tradeoff
  MAX_SPEED: 2.2,          // max speed (too high kills flock pattern)
  MAX_FORCE: 0.05,         // turn limit (lower = smoother)
  PERCEPTION_RADIUS: 50,   // neighbor detection range
  SEPARATION_RADIUS: 25,   // separation force range
  FLEE_RADIUS: 120,        // mouse predator influence range
  FLEE_STRENGTH: 0.08,     // Fleeing weight (higher = explosive scatter)
  PALETTE: 'cyan-magenta', // cyan-magenta / outrun / mono
};
```

> **Tip**: Bump `BOID_COUNT` to 1000 with `MAX_FORCE: 0.02` for macro-level school patterns. Set `FLEE_STRENGTH: 0.2` for explosive predator-style dispersal.

### License

MIT © 2026 sigco3111

---

## 🙏 Credits

- **Craig Reynolds** — 1986 Boids 알고리즘 원저자 (PSU)
- **HTML5 Canvas 2D** — 시각화 엔진
- **Spatial Hash Grid** — 이웃 검사 최적화
- **인공생명(Artificial Life) / 창발(Emergence)** — 미학 영감
- **AI 생성** — OpenCode CLI + `MiniMax-M3`
- **코딩미션 참조 페이지**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)

---

<p align="center">
  <sub>🐟 Built with Craig Reynolds' Boids · Canvas 2D · sigco3111 · MIT · AI-generated by MiniMax-M3</sub>
</p>
