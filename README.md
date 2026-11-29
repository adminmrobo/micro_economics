**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 미시경제학 연구실 — 질문하고 실험하고 계산으로 확인하는 미시경제학

> 가진 것(제약) 안에서 원하는 것(목적)을 가장 잘 이루는 선택은 무엇이고, 그 선택들이 만나면 가격은 어디서 멈출까?

저자의 강의 노트 「미시경제학 연구실 버전1_강화판」 CH0~CH07을 **비전공 독자용 연구실 해설 페이지**로 다시 만든 시리즈입니다. 형식은 [데이터 사이언티스트를 위한 베이지안 통계학](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)과 같습니다. 박사 · 조수(하루) · 초파리 연구원 · 주판봇이 진행하고, 인턴1 시아·인턴2 모아가 대결 시작·판정과 실험 정리를, 아직 공개되지 않은 식구 X1·X2·X3가 방청석에서 질문을 맡습니다.

- **바로 보기:** https://adminmrobo.github.io/micro_economics/
- 글 · 안상선 ((주)M-Robo 대표) · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 건물 보기 — C&C 마켓 타워 (3D)

장 쪽의 맨 첫 화면은 가상의 경제연구원 **C&C(Choice & Constraint)** 의 마켓 타워입니다. 장 하나가 연구실 하나, 연구실 하나가 한 층입니다. 층 평면의 방이 곧 그 쪽의 단계(안내 데스크=3줄 요약, 단계 ①②③, 상황실=대시보드, 대결 홀, 정리 데스크, 자료실)입니다.

| 층 | 연구실 | 쪽 |
|---|---|---|
| R | 옥상 실전 연습장 | 공장·가게·보험사·거래소 시뮬레이터 |
| 9F | 기말 점검 라운지 | 기말 요약정리 및 퀴즈 (CH04~CH07) |
| 8F | 정보·계약센터 | CH07 정보경제학 |
| 7F | 공공정책·조세연구실 | CH06 후생과 공공경제 |
| 6F | 시장 청산소 · 자산운용실 | CH05 일반균형과 자산시장 |
| 5F | 전략·협상센터 | CH04 게임과 과점 |
| 4M | 중간 점검 라운지 | 중간 요약정리 및 퀴즈 (CH0~CH03) |
| 4F | 가격전략실 | CH03 시장이론 |
| 3F | 생산·원가본부 | CH02 생산자이론 |
| 2F | 소비자 행동연구실 | CH01 소비자이론 |
| 1F | 모형 설계실 | CH0 경제모형과 수학적 사고 |
| L | 로비 · 안내 데스크 | 목차 · 건물 보기(tower.html) |

3D는 three.js(jsdelivr CDN)로 그립니다. 불러오지 못하면 오른쪽 안내판만으로 그대로 이동할 수 있어요.

## 구성

| 쪽 | 단계 ①②③ | 대결 (결과) |
|---|---|---|
| [CH0](00_economic_models.html) 경제모형과 수학적 사고 | 고정과 설명 · 효율과 형평 · 제약과 최적화 | 본전을 뽑으려면 끝까지? (초파리) |
| [CH01](01_consumer_choice.html) 소비자이론 | 예산과 선호 · 최적 선택과 수요 · 가격 변화와 후생 | 반반 vs 선호 맞춤 장바구니 (초파리) |
| [CH02](02_producer_choice.html) 생산자이론 | 생산함수 · 비용최소화 · 공급과 조업중단 | 반반 vs 최소비용 배합 (초파리) |
| [CH03](03_market_power.html) 시장이론 | 한계수입과 이윤 · 사중손실과 규제 · 가격차별 | 매출 꼭대기 vs 이윤 꼭대기 (초파리) |
| [중간 정리](03m_midterm_review.html) | 장별 요약 · 원자료 문제 20 · 업무 계산 4 | — |
| [CH04](04_game_theory.html) 게임과 과점 | 내시균형 · 쿠르노 과점 · 반복과 협조 | δ = 0.4의 협조 vs 일탈 (주판봇) |
| [CH05](05_general_equilibrium.html) 일반균형과 자산시장 | 교환과 균형 · 시간과 이자율 · 위험 나누기 | 반반 섞기 vs 집중 (주판봇) |
| [CH06](06_welfare_policy.html) 후생과 공공경제 | 총잉여 · 조세 귀착 · 외부성과 피구세 | 세금 부담 예측 (초파리) |
| [CH07](07_information.html) 정보경제학 | 정보의 가치 · 역선택과 신호 · 성과급 | 예보를 살까 (조건부) |
| [기말 정리](07f_final_review.html) | 장별 요약 · 원자료 문제 20 · 업무 계산 4 | — |
| [실전 연습장](practice/index.html) | 공장 · 가게 · 보험사 · 거래소 | — |

각 장 페이지: 3D 건물 → 표지 → 히어로 → 3줄 요약 → 연구실 식구 → 왜 이 주제인가 → 단계 ①②③(가져갈 한 가지 · 왜 이 방법 · 조수가 묻는 수식 · 일상/경제학 비유 · 대화 · 실험 · 풀이와 한계 · 업무 팁 · 퀴즈 2) → 한눈에 보는 대시보드 → 대결 → 정리 → 아웃트로 → 지식 색인 → 온톨로지·서지 꾸러미 → 바닥글.

## 정확성과 감사

- 뜻이 불분명하거나 틀린 원자료 용어 20건을 바로잡았습니다. 목록과 근거는 [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)(감사보고서)와 각 쪽 바닥글 "원자료와 다르게 쓴 곳"에 있습니다.
- 모든 예시값은 다시 계산했고, 실험 데이터는 가상 단위의 설명용 모형입니다. CH05는 교육용이며 투자 자문이 아닙니다.
- 그림 지시문 20장(표지 12 · 대결 장면 8)은 16비트 RPG 픽셀아트·낮의 연구실 기준이며 프롬프트 감사(P1~P14)를 통과했습니다.

## 파일

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2권 — Varian 『Microeconomic Analysis』 강의노트 (27장)

- **바로 보기:** https://adminmrobo.github.io/micro_economics/v2/
- 저자가 Hal R. Varian 『Microeconomic Analysis』로 진행한 강의의 강의노트입니다. 노트는 2005·2008·2011년 세 번 업데이트했고, 실제 강의에는 2014·2015년에 사용했습니다.
- 장마다: 3단계 설명 → **수식 풀이를 그래프로 다시 검증**(단계마다 1개, 모두 81개) → 대결 → **복습용 동적 대시보드**(장 끝) → **파이썬 코드 생성 AI 프롬프트 3개**.
- 박사·조수(하루)·초파리 연구원·주판봇과 인턴1 시아·인턴2 모아, 방청석 X1·X2·X3가 모든 장에 나옵니다.
- 경제학 색인어: 장마다 JEL 분류 코드(미국경제학회), 개념·용어 220개마다 대표 JEL 코드를 붙였고 온톨로지 꾸러미에 `dct:subject`로 들어갑니다. 위키데이터 연결은 `src/build/link_external.py`로 확인한 것만 싣습니다.
- 건물 콘셉트: **The Market(더 마켓)** — 생산자(01~06)·소비자(07~12)·시장(13~16)·일반균형(17~21)·후생·정보(22~25) 구역과 구역 점검 r1~r5, 수학 부록(26·27), 옥상 실전 연습장.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## 다시 빌드하기

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

받은 표지는 `src/build/covers/cover_{키}.webp`(1600×900)로 넣고 다시 빌드하면 표지와 목차 썸네일이 바뀝니다.

## 권리

캐릭터 이름·설정·그림 © 안상선 ((주)M-Robo). 모든 권리 보유. 무단 복제·수정·배포·상업적 이용 금지.
교육 구성 참고: ahnboat_lab_explainer, 안상선 ((주)M-Robo), 저작자표시-비영리 4.0 국제. 이 고지는 캐릭터에 별도 이용권을 부여하지 않습니다.
2권(버전2)의 장 배열은 Hal R. Varian 『Microeconomic Analysis』 제3판을 따르지만, 해당 책의 본문·문제·증명을 옮기거나 대신하지 않습니다.

---

<a id="en"></a>

# Micro Economics Lab — Microeconomics you question, experiment, and verify with calculation

> Given what you have (constraints), which choice best achieves what you want (objectives), and where do those choices meet to stop the price?

This series rebuilds the author's lecture notes "Microeconomics Lab Version 1 (Enhanced)" CH0–CH07 as **lab commentary pages for non-specialist readers**. The format follows [Bayesian Statistics for Data Scientists](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead the way, while interns Sia and Moa handle the showdown start and verdicts plus lab wrap-ups, and the not-yet-revealed family members X1, X2, and X3 take questions from the gallery.

- **Go to the page:** https://adminmrobo.github.io/micro_economics/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you arrive through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the address to open that language directly.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## View the building — C&C Market Tower (3D)

The first screen on each chapter page is the market tower of the fictional economics institute **C&C (Choice & Constraint)**. One chapter is one lab, and one lab is one floor. The rooms on each floor's plan are the stages of that page: the lobby desk (three-line summary), stages ①②③, the control room (dashboard), the showdown hall, the wrap-up desk, and the archive.

| Floor | Lab | Page |
|---|---|---|
| R | Rooftop live-action practice range | Factory, shop, insurer, and exchange simulators |
| 9F | Final Review Lounge | Final summary and quiz (CH04–CH07) |
| 8F | Information & Contracts Center | CH07 Information Economics |
| 7F | Public policy & taxation lab | CH06 Welfare and Public Economics |
| 6F | Market Clearing & Assets Office | CH05 General Equilibrium and Asset Markets |
| 5F | Strategy & negotiation center | CH04 Games and oligopoly |
| 4M | Midterm Review Lounge | Midterm summary and quiz (CH0–CH03) |
| 4F | Pricing Strategy Lab | CH03 Market Theory |
| 3F | Production & cost headquarters | CH02 Producer theory |
| 2F | Consumer Behavior Lab | CH01 Consumer Theory |
| 1F | Model design studio | CH0 Economic models and mathematical thinking |
| L | Lobby · information desk | Table of contents · view the building (tower.html) |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still get around using the signboards on the right.

## Structure

| Page | Stages ①②③ | Showdown (result) |
|---|---|---|
| [CH0](00_economic_models.en.html) Economic Models and Mathematical Thinking | Fixing and explaining · efficiency and equity · constraints and optimization | Stay to the end to get your money's worth? (Fruit Fly) |
| [CH01](01_consumer_choice.en.html) Consumer Theory | Budget and preferences · optimal choice and demand · price changes and welfare | Fifty-fifty vs. a preference-tailored basket (Fruit Fly) |
| [CH02](02_producer_choice.en.html) Producer Theory | Production function · cost minimization · supply and shutdown | Fifty-fifty vs. least-cost mix (Fruit Fly) |
| [CH03](03_market_power.en.html) Market Theory | Marginal revenue and profit · deadweight loss and regulation · price discrimination | Revenue peak vs. profit peak (Fruit Fly) |
| [Midterm review](03m_midterm_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [CH04](04_game_theory.en.html) Games and Oligopoly | Nash equilibrium · Cournot oligopoly · repetition and cooperation | Cooperation vs. defection at δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.en.html) General Equilibrium and Asset Markets | Exchange and equilibrium · time and interest rates · splitting risk | Half-and-half mixing vs. concentration (AbaBot) |
| [CH06](06_welfare_policy.en.html) Welfare and Public Economics | Total surplus · tax incidence · externalities and Pigouvian tax | Forecasting the tax burden (Fruit Fly) |
| [CH07](07_information.en.html) Information Economics | Value of information · adverse selection and signaling · performance pay | Buy the forecast? (conditional) |
| [Final review](07f_final_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [Practice range](practice/index.en.html) | Factory · shop · insurer · exchange | — |

Each chapter page runs: 3D building → cover → hero → three-line summary → lab family → why this topic → stages ①②③ (one thing to take away · why this method · the formulas the Assistant asks about · everyday and economics analogies · dialogue · experiment · worked solution and limits · work tips · 2 quiz questions) → at-a-glance dashboard → showdown → wrap-up → outro → knowledge index → ontology and bibliography package → footer.

## Accuracy and audit

- We corrected 20 source terms whose meaning was unclear or wrong. The list and the basis are in [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit report) and under "Where we wrote differently from the source" in each page's footer.
- All example values were recalculated. The experimental data are explanatory models of fictional units. CH05 is for education and is not investment advice.
- The 20 image-generation briefs (12 cover, 8 showdown scenes) are based on 16-bit RPG pixel art in a daytime lab and passed prompt audit (P1–P14).

## Files

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Volume 2 — Lecture notes for Varian's Microeconomic Analysis (27 chapters)

- **Go to the page:** https://adminmrobo.github.io/micro_economics/v2/
- These are the lecture notes for the course the author taught using Hal R. Varian's Microeconomic Analysis. The notes were updated three times, in 2005, 2008, and 2011, and the course itself was taught in 2014 and 2015.
- Each chapter: three-stage explanation → **the formula solution re-verified with a graph** (one per stage, 81 in total) → showdown → **a dynamic review dashboard** (at the end of the chapter) → **three Python code-generation AI prompts**.
- Doctor, Assistant (Haru), Fruit Fly Researcher, AbaBot, interns Sia and Moa, and gallery members X1, X2, and X3 appear in every chapter.
- Economics index terms: each chapter carries JEL classification codes (American Economic Association), and every 220 concepts and terms carry a representative JEL code, which is included in the ontology package as `dct:subject`. Wikidata links include only those confirmed with `src/build/link_external.py`.
- Building concept: **The Market** — producer (01–06), consumer (07–12), market (13–16), general equilibrium (17–21), and welfare and information (22–25) zones, zone review r1–r5, the math appendix (26, 27), and the rooftop live-action practice range.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Rebuild

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Put the received covers at `src/build/covers/cover_{key}.webp` (1600×900) and rebuild, and the covers and table-of-contents thumbnails will update.

## Rights

Copyright in the character names, settings, and artwork © Ahn Sangsun (M-Robo Inc.). All rights reserved. Unauthorized copying, modification, distribution, or commercial use is prohibited.
Educational structure reference: ahnboat_lab_explainer, Ahn Sangsun (M-Robo Inc.), CC BY-NC 4.0 International. This notice does not grant any separate license to use the characters.
The chapter order of Volume 2 (version 2) follows the 3rd edition of Hal R. Varian's Microeconomic Analysis, but it does not reproduce or substitute for that book's text, problems, or proofs.

---

<a id="zh"></a>

# 微观经济学研究室——通过提问、实验与计算来确认的微观经济学

> 在拥有的条件（约束）内，怎样的选择最能实现想要的目标（目的）？这些选择相遇时，价格会停在哪里？

本系列将作者的讲义笔记《微观经济学研究室 版本1_强化版》CH0~CH07重新制作为面向非专业读者的**研究室解说页面**。形式与[数据科学家的贝叶斯统计学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)相同。由博士、助手（Haru）、果蝇研究员、算盘宝主持，实习生1西娅、实习生2茉雅负责对决开始与判定及实验整理，尚未公开的家人X1、X2、X3在旁听席提问。

- **直接查看：** https://adminmrobo.github.io/micro_economics/index.zh.html
- 撰文 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。通过译文版地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 查看建筑 — C&C 市场塔（3D）

研究室方面的首屏是虚构经济研究院 **C&C（Choice & Constraint）** 的市场塔。一个区域即一间研究室，一间研究室即一层。楼层平面图中的房间即该处的各个环节（服务台 = 三行摘要、环节 ①②③、指挥室 = 仪表盘、对决厅、整理台、资料室）。

| 层 | 研究室 | 页 |
|---|---|---|
| R | 屋顶实战练习场 | 工厂、商店、保险公司、交易所模拟器 |
| 9F | 期末检查休息室 | 期末总结与测验（CH04~CH07） |
| 8F | 信息·合同中心 | CH07 信息经济学 |
| 7F | 公共政策·税收研究室 | CH06 福利与公共经济 |
| 6F | 市场清算所 · 资产运用室 | CH05 一般均衡与资产市场 |
| 5F | 战略·谈判中心 | CH04 博弈与寡头 |
| 4M | 期中复习休息室 | 期中总结与测验（CH0~CH03） |
| 4F | 定价策略室 | CH03 市场理论 |
| 3F | 生产·成本本部 | CH02 生产者理论 |
| 2F | 消费者行为研究室 | CH01 消费者理论 |
| 1F | 模型设计室 | CH0 经济模型与数学思维 |
| L | 大厅 · 服务台 | 目录 · 查看建筑（tower.html） |

3D 用 three.js（jsdelivr CDN）绘制。加载失败时，仅靠右侧指示牌也能直接移动。

## 构成

| 页 | 环节 ①②③ | 对决（结果） |
|---|---|---|
| [CH0](00_economic_models.zh.html) 经济模型与数学思维 | 固定与解释 · 效率与公平 · 约束与最优化 | 要回本就坚持到底？（果蝇） |
| [CH01](01_consumer_choice.zh.html) 消费者理论 | 预算与偏好 · 最优选择与需求 · 价格变化与福利 | 五五分 vs 偏好定制购物篮（果蝇） |
| [CH02](02_producer_choice.zh.html) 生产者理论 | 生产函数 · 成本最小化 · 供给与停工 | 五五分 vs 最低成本配比（果蝇） |
| [CH03](03_market_power.zh.html) 市场理论 | 边际收益与利润 · 无谓损失与管制 · 价格歧视 | 销售额顶峰 vs 利润顶峰（果蝇） |
| [期中整理](03m_midterm_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [CH04](04_game_theory.zh.html) 博弈与寡头 | 纳什均衡 · 古诺寡头 · 重复与合作 | δ = 0.4 的合作 vs 背离（算盘宝） |
| [CH05](05_general_equilibrium.zh.html) 一般均衡与资产市场 | 交换与均衡 · 时间与利率 · 分散风险 | 五五混合 vs 集中（算盘宝） |
| [CH06](06_welfare_policy.zh.html) 福利与公共经济 | 总剩余 · 税负归宿 · 外部性与庇古税 | 预测税负（果蝇） |
| [CH07](07_information.zh.html) 信息经济学 | 信息的价值 · 逆向选择与信号 · 绩效工资 | 要买预报吗（条件） |
| [期末整理](07f_final_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [实战练习场](practice/index.zh.html) | 工厂 · 商店 · 保险公司 · 交易所 | — |

各章页面：3D 建筑 → 封面 → 主视觉 → 三行摘要 → 研究室成员 → 为什么是这个主题 → 环节 ①②③（带走的一件事 · 为什么用这个方法 · 助手会问的公式 · 日常/经济学比喻 · 对话 · 实验 · 解答与局限 · 工作技巧 · 测验 2）→ 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

## 准确性与审计

- 已修正 20 处含义不清或有误的原始资料术语。清单与依据见 [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（审计报告）以及各页页脚的“与原始资料不同之处”。
- 所有示例值均已重新计算，实验数据是虚构单位的说明用模型。CH05 仅供教育用途，不构成投资建议。
- 图像说明 20 张（封面 12 · 对决场景 8）以 16 位 RPG 像素艺术、白天研究室为基准，并已通过提示词审计（P1~P14）。

## 文件

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 第2卷 —— Varian《Microeconomic Analysis》讲义笔记（27章）

- **直接查看：** https://adminmrobo.github.io/micro_economics/v2/
- 这是作者以 Hal R. Varian《Microeconomic Analysis》进行授课的讲义笔记。笔记于2005、2008、2011年三次更新，实际授课使用于2014、2015年。
- 每章：3步说明 → **用图形重新验证公式推导**（每步1个，共81个）→ 对决 → **复习用动态仪表盘**（章末）→ **Python 代码生成 AI 提示词 3个**。
- 博士、助手（Haru）、果蝇研究员、算盘宝，以及实习生1西娅、实习生2茉雅，旁听席的 X1、X2、X3 在每一章出场。
- 经济学索引词：每章标注 JEL 分类代码（美国经济学会），每 220 个概念·术语标注一个代表性 JEL 代码，并以 `dct:subject` 收入本体包。维基数据链接仅收录经 `src/build/link_external.py` 确认的项目。
- 建筑概念：**The Market（更马克特）**——生产者（01~06）、消费者（07~12）、市场（13~16）、一般均衡（17~21）、福利·信息（22~25）区域与区域检查 r1~r5、数学附录（26·27）、屋顶实战练习场。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## 重新构建

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

收到的封面放入 `src/build/covers/cover_{键}.webp`（1600×900）后重新构建，封面与目录缩略图即会更新。

## 版权

角色名称、设定与图像 © 安相善（M-Robo 公司）。保留所有权利。禁止未经许可的复制、修改、传播与商业使用。
教育结构参考：ahnboat_lab_explainer，安相善（M-Robo 公司），署名-非商业 4.0 国际。本声明不向角色授予额外使用权。
第2卷（版本2）的章节编排遵循 Hal R. Varian《Microeconomic Analysis》第3版，但不搬运或替代该书的正文、习题与证明。

---

<a id="ja"></a>

# Bibōgaku kenkyūshitsu — shitsumon shi, jikken shi, keisan de kakunin suru bibōgaku

> Motteiru mono (seiyaku) no naka de, hoshii mono (mokuteki) o mottomo yoku kanaeru sentaku wa nani de, sono sentaku ga atsumaru to kakaku wa doko de tomaru no ka?

著者の講義ノート「ミクロ経済学研究室 バージョン1_強化版」CH0〜CH07を**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。形式は[データサイエンティストのためのベイズ統計学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)と同じです。博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットが進行し、インターン1のシア・インターン2のモアが対決の開始・判定と実験の整理を、まだ公開されていない家族X1・X2・X3が傍聴席で質問を担当します。

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/index.ja.html
- 文 · 安相宣（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — C&Cマーケットタワー（3D）

章の最初の画面は架空の経済研究院 **C&C（Choice & Constraint）** のマーケットタワーです。章一つが研究室一つ、研究室一つが一つの階です。階の平面図の部屋がそのページの段階（案内デスク＝3行要約、段階①②③、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）になります。

| 階 | 研究室 | ページ |
|---|---|---|
| R | 屋上の実戦練習場 | 工場・店・保険会社・取引所のシミュレーター |
| 9F | 期末点検ラウンジ | 期末の要約整理とクイズ（CH04〜CH07） |
| 8F | 情報・契約センター | CH07 情報経済学 |
| 7F | 公共政策・税制研究室 | CH06 厚生と公共経済 |
| 6F | 市場清算所・資産運用室 | CH05 一般均衡と資産市場 |
| 5F | 戦略・交渉センター | CH04 ゲームと寡占 |
| 4M | 中間点検ラウンジ | 中間の要約整理とクイズ（CH0〜CH03） |
| 4F | 価格戦略室 | CH03 市場理論 |
| 3F | 生産・原価本部 | CH02 生産者理論 |
| 2F | 消費者行動研究室 | CH01 消費者理論 |
| 1F | モデル設計室 | CH0 経済モデルと数学的思考 |
| L | ロビー · 案内デスク | 目次 · 建物を見る（tower.html） |

3DはThree.js（jsdelivr CDN）で描きます。読み込めない場合も右の案内板だけでそのまま移動できます。

## 構成

| ページ | 段階 ①②③ | 対決（結果） |
|---|---|---|
| [CH0](00_economic_models.ja.html) 経済モデルと数学的思考 | 固定と説明 · 効率と公平 · 制約と最適化 | 元を取るなら最後まで？（ショウジョウバエ） |
| [CH01](01_consumer_choice.ja.html) 消費者理論 | 予算と選好 · 最適選択と需要 · 価格変化と厚生 | 半々 vs 好み合わせの買い物かご（ショウジョウバエ） |
| [CH02](02_producer_choice.ja.html) 生産者理論 | 生産関数 · 費用最小化 · 供給と操業停止 | 半々 vs 最小費用の配合（ショウジョウバエ） |
| [CH03](03_market_power.ja.html) 市場理論 | 限界収入と利潤 · 死重損失と規制 · 価格差別 | 売上の頂点 vs 利潤の頂点（ショウジョウバエ） |
| [中間整理](03m_midterm_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [CH04](04_game_theory.ja.html) ゲームと寡占 | ナッシュ均衡 · クールノー寡占 · 反復と協調 | δ = 0.4の協調 vs 逸脱（アバボット） |
| [CH05](05_general_equilibrium.ja.html) 一般均衡と資産市場 | 交換と均衡 · 時間と利子率 · リスクの分散 | 半々に混ぜる vs 集中（アバボット） |
| [CH06](06_welfare_policy.ja.html) 厚生と公共経済 | 総余剰 · 税の帰着 · 外部性とピグー税 | 税負担の予測（ショウジョウバエ） |
| [CH07](07_information.ja.html) 情報経済学 | 情報の価値 · 逆選択とシグナリング · 成果報酬 | 予報を買うか（条件付き） |
| [期末整理](07f_final_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [実戦練習場](practice/index.ja.html) | 工場 · 店 · 保険会社 · 取引所 | — |

各章のページ：3D建物 → 表紙 → ヒーロー → 3行要約 → 研究室の家族 → なぜこのテーマか → 段階①②③（持ち帰る一つ · なぜこの方法 · 助手が聞く数式 · 日常・経済学のたとえ · 会話 · 実験 · 解き方と限界 · 業務のコツ · クイズ2） → 一目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

## 正確性と監査

- 意味が不明確または誤っていた原資料の用語20件を正しました。一覧と根拠は [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（監査報告書）と各ページのフッター「原資料と違えて書いた箇所」にあります。
- すべての例示値は再計算しており、実験データは架空単位の説明用モデルです。CH05は教育用であり、投資助言ではありません。
- 絵の指示文20枚（表紙12 · 対決場面8）は16ビットRPGのドット絵・昼の研究室を基準にしており、プロンプト監査（P1〜P14）を通過しています。

## ファイル

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2巻 — Varian『Microeconomic Analysis』講義ノート（27章）

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/v2/
- 著者がHal R. Varian『Microeconomic Analysis』で行った講義の講義ノートです。ノートは2005・2008・2011年に三度更新し、実際の講義では2014・2015年に使用しました。
- 章ごと：3段階の説明 → **数式の解きを図で再検証**（段階ごとに1つ、計81個） → 対決 → **復習用の動的ダッシュボード**（章末） → **Pythonコードを生成するAIプロンプト3つ**。
- 博士・助手（ハル）・ショウジョウバエ研究員・アバボットと、インターン1のシア・インターン2のモア、傍聴席のX1・X2・X3がすべての章に登場します。
- 経済学の索引語：章ごとにJEL分類コード（米国経済学会）を付け、概念・用語220ごとに代表のJELコードを付けました。オントロジー・パッケージには `dct:subject` として入ります。ウィキデータとの連携は `src/build/link_external.py` で確認したものだけを載せています。
- 建物のコンセプト：**The Market（ザ・マーケット）** — 生産者（01〜06）・消費者（07〜12）・市場（13〜16）・一般均衡（17〜21）・厚生と情報（22〜25）のエリアと、エリア点検 r1〜r5、数学付録（26・27）、屋上の実戦練習場。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## もう一度ビルドする

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

受け取った表紙は `src/build/covers/cover_{キー}.webp`（1600×900）として入れ、もう一度ビルドすると表紙と目次のサムネイルが変わります。

## 権利

キャラクターの名前・設定・絵 © 安相宣（(株)M-Robo）。すべての権利を保有。無断での複製・改変・配布・商業利用は禁止です。
教育構成の参考：ahnboat_lab_explainer、安相宣（(株)M-Robo）、CC BY-NC 4.0 国際。この表示はキャラクターに別途の利用権を与えるものではありません。
2巻（バージョン2）の章の並びは Hal R. Varian『Microeconomic Analysis』第3版に従いますが、その本の本文・問題・証明を写したり代わりにしたりするものではありません。

---

<a id="uz"></a>

# Mikroiqtisodiyot tadqiqot xonasi — savol bering, tajriba qiling, hisob-kitob bilan tekshiring

> Bizda bor narsa (cheklov) doirasida xohlaganimizga (maqsad) eng yaxshi erishadigan tanlov qanday va bu tanlovlar uchrashganda narx qayerda to'xtaydi?

Muallifning «Mikroiqtisodiyot tadqiqot xonasi versiya1_kuchaytirilgan» ma’ruza konspekti CH0–CH07 **iqtisodiy bo‘lmagan o‘quvchilar uchun tadqiqot xonasi sharhi** sifatida qayta yaratilgan seriya. Shakli [Data scientistlar uchun Bayes statistikasi](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/) bilan bir xil. Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot boshqaradi; stajyor 1 Sia va stajyor 2 Moa bellashuvni boshlash va hukm, tajriba xulosasini olib boradi, hali ochilmagan oila a’zolari X1·X2·X3 tomoshabin o‘rindig‘idan savol beradi.

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/index.uz.html
- Muallif — Ahn Sangsun ((Ltd.) M-Robo rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko‘riladi.

- Tanlash: ekranning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avto-o‘tish: koreyscha sahifaga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi versiyaga o‘tiladi. Tarjima manzili bilan kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni ko‘rish — C&C Market Tower (3D)

Bobdagi birinchi ekran tasavvuriy iqtisodiy tadqiqot instituti **C&C (Choice & Constraint)**ning bozor minorasi. Bir bob — bir tadqiqot xonasi, bir tadqiqot xonasi — bir qavat. Qavat rejasidagi xona o‘sha bosqich (qabulxona = 3 qatorli xulosa, bosqichlar ①②③, boshqaruv xonasi = boshqaruv paneli, bellashuv zali, xulosa stoli, ma’lumotlar xonasi).

| qavat | tadqiqot xonasi | bet |
|---|---|---|
| R | Tomdagi amaliy mashg‘ulot maydoni | Zavod · do‘kon · sug‘urta kompaniyasi · birja simulyatori |
| 9F | Yakuniy nazorat lounji | Yakuniy xulosa va test (CH04–CH07) |
| 8F | Axborot va shartnoma markazi | CH07 Axborot iqtisodiyoti |
| 7F | Davlat siyosati va soliq tadqiqoti xonasi | CH06 Farovonlik va jamoat iqtisodiyoti |
| 6F | Bozor kliring markazi · aktivlar boshqarmasi | CH05 Umumiy muvozanat va aktivlar bozori |
| 5F | Strategiya va muzokara markazi | CH04 O‘yinlar va oligopoliya |
| 4M | Oraliq nazorat lounji | Oraliq xulosa va test (CH0–CH03) |
| 4F | Narx strategiyasi xonasi | CH03 Bozor nazariyasi |
| 3F | Ishlab chiqarish va xarajat boshqarmasi | CH02 Ishlab chiqaruvchi nazariyasi |
| 2F | Iste’molchi xatti-harakati tadqiqot xonasi | CH01 Iste’molchi nazariyasi |
| 1F | Model loyihalash xonasi | CH0 Iqtisodiy modellar va matematik fikrlash |
| L | Lobbi · qabulxona | Mundarija · binoni ko‘rish (tower.html) |

3D three.js (jsdelivr CDN) orqali chiziladi. Yuklanmasa, o‘ngdagi yo‘nalish taxtasi bilan shu tarzda harakatlanish mumkin.

## Tuzilma

| bet | Bosqichlar ①②③ | Bellashuv (natija) |
|---|---|---|
| [CH0](00_economic_models.uz.html) Iqtisodiy modellar va matematik fikrlash | Qotirish va tushuntirish · samaradorlik va adolat · cheklov va optimallashtirish | Sarmoyani qaytarib olish uchun oxirigacha? (meva pashshasi) |
| [CH01](01_consumer_choice.uz.html) Iste’molchi nazariyasi | Byudjet va afzallik · optimal tanlov va talab · narx o‘zgarishi va farovonlik | Yarim-yarim va afzallikka mos savat (meva pashshasi) |
| [CH02](02_producer_choice.uz.html) Ishlab chiqaruvchi nazariyasi | Ishlab chiqarish funksiyasi · xarajatni minimallashtirish · taklif va faoliyatni to‘xtatish | Yarim-yarim va eng kam xarajatli aralashma (meva pashshasi) |
| [CH03](03_market_power.uz.html) Bozor nazariyasi | Chegaraviy tushum va foyda · sof yo‘qotish va tartibga solish · narx diskriminatsiyasi | Savdo cho‘qqisi va foyda cho‘qqisi (meva pashshasi) |
| [Oraliq xulosa](03m_midterm_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [CH04](04_game_theory.uz.html) O‘yinlar va oligopoliya | Nash muvozanati · Kurno oligopoliyasi · takrorlanish va hamkorlik | δ = 0,4 da hamkorlik va og‘ish (AbaBot) |
| [CH05](05_general_equilibrium.uz.html) Umumiy muvozanat va aktivlar bozori | Ayirboshlash va muvozanat · vaqt va foiz stavkasi · xavfni taqsimlash | Yarim-yarim aralashtirish yoki bir joyga to‘plash (AbaBot) |
| [CH06](06_welfare_policy.uz.html) Farovonlik va davlat iqtisodiyoti | Jami ortiqcha · soliq yuki · tashqi ta’sir va Pigu solig‘i | Soliq yukini oldindan hisoblash (meva pashshasi) |
| [CH07](07_information.uz.html) Axborot iqtisodiyoti | Axborotning qiymati · salbiy tanlov va signal · mukofot tizimi | Prognozni sotib olaymi (shartli) |
| [Yakuniy xulosa](07f_final_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [Amaliy mashg‘ulot maydoni](practice/index.uz.html) | Zavod · do‘kon · sug‘urta kompaniyasi · birja | — |

Har bir bob sahifasi: 3D bino → muqova → kirish → 3 qatorli xulosa → tadqiqot xonasi a’zolari → nega bu mavzu → bosqichlar ①②③ (bir asosiy narsa · nega bu usul · yordamchi so‘raydigan formula · kundalik/iqtisodiy o‘xshatish · suhbat · tajriba · yechim va cheklov · ish uchun maslahat · 2 ta test) → bir qarashda boshqaruv paneli → bellashuv → xulosa → yakun → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

## Aniqlik va audit

- Manba atamalaridan noaniq yoki noto‘g‘ri bo‘lgan 20 ta atama tuzatildi. Ro‘yxat va asoslari [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit hisoboti) va har bir sahifa pastidagi «manbadan farqli yozilgan joylar» bo‘limida.
- Barcha misol qiymatlar qayta hisoblandi; tajriba ma’lumotlari — tasavvuriy birlik uchun tushuntirish modeli. CH05 o‘quv maqsadida, investitsiya bo‘yicha maslahat emas.
- Rasm ko‘rsatmalari 20 ta (muqova 12 · bellashuv sahnasi 8) 16-bit RPG piksel-art va kunduzgi tadqiqot xonasi uslubida, prompt audit (P1–P14) dan o‘tgan.

## Fayllar

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2-kitob — Varian «Microeconomic Analysis» ma’ruza konspekti (27 bob)

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/v2/
- Muallif Hal R. Varian «Microeconomic Analysis» bo‘yicha olib borgan dars konspekti. Konspekt 2005, 2008 va 2011 yillarda uch marta yangilangan, haqiqiy darslarda 2014 va 2015 yillarda foydalanilgan.
- Har bobda: 3 bosqichli tushuntirish → **formula yechimini grafikda qayta tekshirish** (har bosqichda 1 ta, jami 81 ta) → bellashuv → **takrorlash uchun dinamik boshqaruv paneli** (bob oxirida) → **Python kod yaratuvchi AI uchun 3 ta prompt**.
- Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi, AbaBot, stajyor 1 Sia va stajyor 2 Moa, tomoshabin o‘rindig‘idagi X1·X2·X3 har bobda ishtirok etadi.
- Iqtisodiy atamalar indeksi: har bobda JEL tasnif kodi (AQSh iqtisodiyot assotsiatsiyasi), har 220 ta tushuncha/atamaga bitta vakillik JEL kodi berilgan va ontologiya to‘plamida `dct:subject` sifatida kiradi. Wikidata bog‘lanishlari faqat `src/build/link_external.py` bilan tekshirilganlari kiritilgan.
- Bino konsepsiyasi: **The Market (Bozor)** — ishlab chiqaruvchi (01–06), iste’molchi (07–12), bozor (13–16), umumiy muvozanat (17–21), farovonlik va axborot (22–25) hududlari, hudud nazorati r1–r5, matematik ilova (26·27) va tomdagi amaliy mashg‘ulot maydoni.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Qayta yig‘ish

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Olingan muqova `src/build/covers/cover_{kalit}.webp` (1600×900) ko‘rinishida joylansa va qayta yig‘ilsa, muqova va mundarija miniatyuralari almashadi.

## Huquqlar

Personajlar nomi, sozlamalari va rasmlar © Ahn Sangsun ((Ltd.) M-Robo). Barcha huquqlar himoyalangan. Ruxsatsiz nusxalash, o‘zgartirish, tarqatish va tijorat maqsadida foydalanish taqiqlanadi.
Ta’lim tuzilmasi uchun manba: ahnboat_lab_explainer, Ahn Sangsun ((Ltd.) M-Robo), Attribution-NonCommercial 4.0 International. Bu eslatma personajlarga alohida foydalanish huquqi bermaydi.
2-kitob (versiya 2) boblar tartibi Hal R. Varian «Microeconomic Analysis» 3-nashrini kuzatadi, lekin o‘sha kitobning matnini, mashqlarini yoki isbotlarini ko‘chirmaydi va almashtirmaydi.

---

<a id="ru"></a>

# Лаборатория микроэкономики — микроэкономика, которую проверяют вопросами, экспериментами и расчётами

> Какой выбор лучше всего достигает цели (желаемого) в рамках имеющегося (ограничений), и где останавливается цена, когда такие выборы встречаются?

Это серия **страниц-разборов для читателей без экономического образования**, переработанных из лекционных конспектов автора «Лаборатория микроэкономики, версия 1 (расширенная)», главы CH0–CH07. Формат совпадает с [Байесовской статистикой для data scientist](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; стажёры 1 Сия и 2 Моа объявляют начало поединка и вердикт, а члены семьи X1, X2, X3, которые ещё не раскрыты, задают вопросы из зала.

- **Открыть:** https://adminmrobo.github.io/micro_economics/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню вверху страницы — окно выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` — и страница откроется сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Смотреть здание — Торговая башня C&C (3D)

Первый экран раздела — Торговая башня вымышленного экономического института **C&C (Choice & Constraint)**. Одна глава — одна лаборатория, одна лаборатория — один этаж. Комнаты на плане этажа — это этапы страницы (стойка справки = сводка в 3 строки, этапы ①②③, пункт управления = дашборд, зал поединка, стол итогов, читальный зал).

| Этаж | Лаборатория | Страница |
|---|---|---|
| R | Крыша: тренировочный полигон | Симулятор фабрики, магазина, страховой компании и биржи |
| 9F | Комната итогового повторения | Итоговое резюме и квиз (CH04–CH07) |
| 8F | Центр информации и контрактов | CH07 Экономика информации |
| 7F | Лаборатория государственной политики и налогов | CH06 Благосостояние и государственные экономики |
| 6F | Рыночный клиринговый центр · управление активами | CH05 Общее равновесие и рынки активов |
| 5F | Центр стратегии и переговоров | CH04 Игры и олигополия |
| 4M | Лаунж для промежуточного контроля | Промежуточное резюме и квиз (CH0–CH03) |
| 4F | Ценовая стратегия | CH03 Теория рынка |
| 3F | Блок производства и издержек | CH02 Теория производителя |
| 2F | Лаборатория поведения потребителей | CH01 Теория потребителя |
| 1F | Лаборатория моделирования | CH0 Экономические модели и математическое мышление |
| L | Холл · стойка справки | Оглавление · смотреть здание (tower.html) |

3D рисуется с помощью three.js (CDN jsdelivr). Если не загрузилось, можно перемещаться только по указателям справа.

## Состав

| Страница | Этапы ①②③ | Поединок (результат) |
|---|---|---|
| [CH0](00_economic_models.ru.html) Экономические модели и математическое мышление | Фиксация и объяснение · эффективность и справедливость · ограничения и оптимизация | Надо ли ждать до конца, чтобы окупить? (дрозофила) |
| [CH01](01_consumer_choice.ru.html) Теория потребителя | Бюджет и предпочтения · оптимальный выбор и спрос · изменение цены и благосостояние | Пополам против корзины по предпочтениям (дрозофила) |
| [CH02](02_producer_choice.ru.html) Теория производителя | Производственная функция · минимизация издержек · предложение и остановка производства | Пополам против смеси с минимальными издержками (дрозофила) |
| [CH03](03_market_power.ru.html) Теория рынка | Предельный доход и прибыль · чистые потери и регулирование · ценовая дискриминация | Вершина выручки против вершины прибыли (дрозофила) |
| [Промежуточный обзор](03m_midterm_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [CH04](04_game_theory.ru.html) Игры и олигополия | Равновесие Нэша · олигополия Курно · повторение и сотрудничество | Сотрудничество против отклонения при δ = 0.4 (АбаБот) |
| [CH05](05_general_equilibrium.ru.html) Общее равновесие и рынки активов | Обмен и равновесие · время и процентная ставка · разделение риска | Смешать пополам против концентрации (АбаБот) |
| [CH06](06_welfare_policy.ru.html) Благосостояние и государственный сектор | Совокупный излишек · налоговое бремя · экстерналии и пигувианский налог | Прогноз налогового бремени (дрозофила) |
| [CH07](07_information.ru.html) Экономика информации | Ценность информации · неблагоприятный отбор и сигналы · вознаграждение за результат | Покупать ли прогноз (условно) |
| [Итоговый обзор](07f_final_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [Тренировочный полигон](practice/index.ru.html) | Фабрика · магазин · страховая · биржа | — |

Страница каждой главы: 3D-здание → обложка → герой → сводка в 3 строки → члены лаборатории → почему эта тема → этапы ①②③ (одно, что стоит унести · почему этот метод · формулы, о которых спрашивает ассистент · бытовые и экономические аналогии · диалог · эксперимент · разбор и ограничения · рабочие советы · 2 вопроса викторины) → дашборд «на одном экране» → поединок → итоги → outro → индекс знаний → пакет онтологии и библиографии → подвал.

## Точность и аудит

- Исправлено 20 терминов первоисточника, которые были непонятны или неверны. Список и обоснования — в [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (отчёт аудита) и в разделе «Где мы писали иначе, чем в первоисточнике» в подвале каждой страницы.
- Все примерные значения пересчитаны заново; экспериментальные данные — это объяснительные модели вымышленных единиц. CH05 — учебный материал, не инвестиционная консультация.
- 20 изображений-инструкций (обложки 12 · сцены поединка 8) выполнены в стиле 16-битного RPG-пиксель-арта и дневной лаборатории; пройден аудит промптов (P1–P14).

## Файлы

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Том 2 — Конспект лекций по «Microeconomic Analysis» Хэла Р. Вэриана (27 глав)

- **Открыть:** https://adminmrobo.github.io/micro_economics/v2/
- Конспекты курса, который автор вёл по «Microeconomic Analysis» Хэла Р. Вэриана. Конспект обновлялся три раза — в 2005, 2008 и 2011 годах; на реальных занятиях использовался в 2014 и 2015 годах.
- В каждой главе: объяснение в 3 шага → **проверка решения формулы графиком** (по одному на шаг, всего 81) → поединок → **динамический дашборд для повторения** (в конце главы) → **3 промпта для генеративного ИИ, пишущего код на Python**.
- Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот, стажёры 1 Сия и 2 Моа, а также X1, X2, X3 в зале присутствуют в каждой главе.
- Ключевые слова экономики: в каждой главе есть код классификации JEL (Американская экономическая ассоциация); к каждым 220 понятиям и терминам прикреплён основной код JEL, который попадает в пакет онтологии как `dct:subject`. Связи с Викиданными включаем только после проверки через `src/build/link_external.py`.
- Концепция здания: **The Market** — зоны производителей (01–06), потребителей (07–12), рынка (13–16), общего равновесия (17–21), благосостояния и информации (22–25), зоны проверки r1–r5, математическое приложение (26, 27) и тренировочный полигон на крыше.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Пересборка

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Полученные обложки кладутся в `src/build/covers/cover_{ключ}.webp` (1600×900); после пересборки обновятся обложки и миниатюры оглавления.

## Права

Имена персонажей, сюжет и иллюстрации © Ан Сансон (M-Robo). Все права защищены. Запрещены несанкционированное копирование, изменение, распространение и коммерческое использование.
Ссылка на учебный материал: ahnboat_lab_explainer, Ан Сансон (M-Robo), лицензия CC BY-NC 4.0. Эта заметка не предоставляет отдельного права на использование персонажей.
Порядок глав во втором томе (версия 2) следует третьему изданию «Microeconomic Analysis» Хэла Р. Вэриана, но не переносит и не заменяет текст, задачи или доказательства этой книги.

---

<a id="vi"></a>

# Phòng thí nghiệm Kinh tế vi mô — Kinh tế vi mô qua đặt câu hỏi, làm thí nghiệm và kiểm chứng bằng tính toán

> Trong những gì có (ràng buộc), lựa chọn nào đạt được điều mong muốn (mục tiêu) tốt nhất, và khi các lựa chọn đó gặp nhau, giá dừng lại ở đâu?

Đây là loạt bài giải thích phòng thí nghiệm **cho độc giả không chuyên**, làm lại từ giáo trình của tác giả 「Phòng thí nghiệm kinh tế vi mô, bản 1_bản nâng cao」 CH0~CH07. Hình thức giống [Thống kê Bayes cho nhà khoa học dữ liệu](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; thực tập sinh 1 Sia và thực tập sinh 2 Moa lo phần mở đầu đối đầu, tuyên bố kết quả và tổng kết thí nghiệm; những thành viên X1, X2, X3 chưa công bố đảm nhận câu hỏi từ khán đài.

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu tượng 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn vào bằng địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Tháp chợ C&C (3D)

Màn hình đầu tiên của phần chợ là Tháp chợ của viện nghiên cứu kinh tế hư cấu **C&C (Choice & Constraint)**. Mỗi chợ là một phòng thí nghiệm, mỗi phòng thí nghiệm là một tầng. Các phòng trong mặt bằng tầng chính là các bước của trang đó (bàn hướng dẫn = tóm tắt 3 dòng, bước ①②③, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, thư viện).

| tầng | phòng thí nghiệm | trang |
|---|---|---|
| R | Sân thực hành trên sân thượng | Trình mô phỏng nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch |
| 9F | Sảnh kiểm tra cuối kỳ | Tổng kết và câu hỏi trắc nghiệm cuối kỳ (CH04~CH07) |
| 8F | Trung tâm thông tin·hợp đồng | CH07 Kinh tế học thông tin |
| 7F | Phòng nghiên cứu chính sách công·thuế | CH06 Phúc lợi và kinh tế công cộng |
| 6F | Trung tâm thanh toán thị trường · Phòng quản lý tài sản | CH05 Cân bằng tổng quát và thị trường tài sản |
| 5F | Trung tâm chiến lược·đàm phán | CH04 Trò chơi và độc quyền nhóm |
| 4M | Phòng nghỉ kiểm tra giữa kỳ | Tổng kết và câu hỏi trắc nghiệm giữa kỳ (CH0~CH03) |
| 4F | Pricing Strategy Office | CH03 Lý thuyết thị trường |
| 3F | Trụ sở sản xuất·chi phí | CH02 Lý thuyết sản xuất |
| 2F | Phòng nghiên cứu hành vi tiêu dùng | CH01 Lý thuyết người tiêu dùng |
| 1F | Phòng thiết kế mô hình | CH0 Mô hình kinh tế và tư duy toán học |
| L | Sảnh · bàn hướng dẫn | Mục lục · xem tòa nhà (tower.html) |

3D được vẽ bằng three.js (jsdelivr CDN). Nếu không tải được, bạn vẫn có thể di chuyển chỉ bằng bảng hướng dẫn bên phải.

## Cấu trúc

| trang | Bước ①②③ | Đối đầu (kết quả) |
|---|---|---|
| [CH0](00_economic_models.vi.html) Mô hình kinh tế và tư duy toán học | Cố định và giải thích · hiệu quả và công bằng · ràng buộc và tối ưu hóa | Muốn gỡ vốn thì phải chơi đến cùng? (Ruồi giấm) |
| [CH01](01_consumer_choice.vi.html) Lý thuyết người tiêu dùng | Ngân sách và sở thích · lựa chọn tối ưu và cầu · thay đổi giá và phúc lợi | Giỏ hàng chia đôi vs giỏ hàng theo sở thích (Ruồi giấm) |
| [CH02](02_producer_choice.vi.html) Lý thuyết người sản xuất | Hàm sản xuất · tối thiểu hóa chi phí · cung và ngừng hoạt động | Chia đôi vs phối trộn chi phí tối thiểu (Ruồi giấm) |
| [CH03](03_market_power.vi.html) Lý thuyết thị trường | Doanh thu biên và lợi nhuận · tổn thất vô ích và điều tiết · phân biệt giá | Đỉnh doanh thu vs đỉnh lợi nhuận (Ruồi giấm) |
| [Tổng kết giữa kỳ](03m_midterm_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [CH04](04_game_theory.vi.html) Trò chơi và độc quyền nhóm | Cân bằng Nash · độc quyền Cournot · lặp lại và hợp tác | Hợp tác vs đi lệch với δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.vi.html) Cân bằng tổng quát và thị trường tài sản | Trao đổi và cân bằng · thời gian và lãi suất · chia sẻ rủi ro | Trộn chia đôi vs tập trung (AbaBot) |
| [CH06](06_welfare_policy.vi.html) Phúc lợi và kinh tế công | Tổng thặng dư · đổ gánh thuế · ngoại部性 và thuế Pigou | Dự đoán gánh nặng thuế (Ruồi giấm) |
| [CH07](07_information.vi.html) Kinh tế học thông tin | Giá trị của thông tin · lựa chọn đối nghịch và tín hiệu · tiền thưởng theo kết quả | Có mua dự báo không (có điều kiện) |
| [Tổng kết cuối kỳ](07f_final_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [Sân thực hành](practice/index.vi.html) | Nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch | — |

Mỗi trang chương: tòa nhà 3D → bìa → phần mở đầu → tóm tắt 3 dòng → các thành viên phòng thí nghiệm → vì sao chủ đề này → bước ①②③ (điều cần mang về · vì sao dùng phương pháp này · công thức trợ lý hỏi · ví dụ đời thường/kinh tế · hội thoại · thí nghiệm · lời giải và giới hạn · mẹo nghiệp vụ · 2 câu trắc nghiệm) → bảng điều khiển tổng quan → đối đầu → tổng kết → kết thúc → chỉ mục tri thức → gói bản thể học·thư mục → chân trang.

## Độ chính xác và kiểm toán

- Đã sửa 20 thuật ngữ dữ liệu gốc mơ hồ hoặc sai. Danh sách và căn cứ nằm trong [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (báo cáo kiểm toán) và mục "Chỗ viết khác với dữ liệu gốc" ở chân trang từng trang.
- Tất cả giá trị ví dụ đã được tính lại; dữ liệu thí nghiệm là mô hình minh họa cho đơn vị hư cấu. CH05 mang tính giáo dục và không phải tư vấn đầu tư.
- 20 chỉ dẫn hình ảnh (12 bìa · 8 cảnh đối đầu) theo phong cách pixel art RPG 16-bit · phòng thí nghiệm ban ngày, đã vượt qua kiểm toán prompt (P1~P14).

## Tệp

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Tập 2 — Giáo trình Varian 『Microeconomic Analysis』 (27 chương)

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/v2/
- Đây là giáo trình của bài giảng do tác giả thực hiện theo 『Microeconomic Analysis』 của Hal R. Varian. Giáo trình được cập nhật ba lần vào 2005, 2008, 2011, và được dùng trong lớp học thực tế vào 2014, 2015.
- Mỗi chương: giải thích 3 bước → **kiểm chứng lời giải toán bằng đồ thị** (mỗi bước 1 hình, tổng 81 hình) → đối đầu → **bảng điều khiển động để ôn tập** (cuối chương) → **3 prompt AI sinh mã Python**.
- Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh 1 Sia, thực tập sinh 2 Moa và X1, X2, X3 ở khán đài xuất hiện trong mọi chương.
- Mã phân loại kinh tế: mỗi chương có mã phân loại JEL (Hiệp hội Kinh tế học Hoa Kỳ), mỗi 220 khái niệm·thuật ngữ được gắn một mã JEL tiêu biểu và đưa vào gói bản thể học dưới dạng `dct:subject`. Liên kết Wikidata chỉ đưa vào những liên kết đã được kiểm tra bằng `src/build/link_external.py`.
- Ý tưởng tòa nhà: **The Market (Chợ)** — khu sản xuất (01~06), tiêu dùng (07~12), thị trường (13~16), cân bằng tổng quát (17~21), phúc lợi·thông tin (22~25), các khu điểm kiểm tra r1~r5, phụ lục toán (26·27), và sân thực hành trên sân thượng.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Cách dựng lại

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Đặt ảnh bìa nhận được vào `src/build/covers/cover_{khóa}.webp` (1600×900) rồi dựng lại, bìa và ảnh thu nhỏ trong mục lục sẽ thay đổi.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và tranh © Ahn Sangsun (M-Robo). Bảo lưu mọi quyền. Cấm sao chép, sửa đổi, phân phối hoặc sử dụng thương mại khi chưa được phép.
Tham khảo cấu trúc giáo dục: ahnboat_lab_explainer, Ahn Sangsun (M-Robo), Ghi công–Phi thương mại 4.0 Quốc tế. Thông báo này không cấp quyền sử dụng riêng cho nhân vật.
Trình tự chương của tập 2 (phiên bản 2) theo ấn bản thứ 3 của Hal R. Varian 『Microeconomic Analysis』, nhưng không sao chép hay thay thế nội dung, bài tập hay chứng minh của cuốn sách đó.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Micro Economics Lab — Microeconomics you question, experiment, and verify with calculation

> Given what you have (constraints), which choice best achieves what you want (objectives), and where do those choices meet to stop the price?

This series rebuilds the author's lecture notes "Microeconomics Lab Version 1 (Enhanced)" CH0–CH07 as **lab commentary pages for non-specialist readers**. The format follows [Bayesian Statistics for Data Scientists](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead the way, while interns Sia and Moa handle the showdown start and verdicts plus lab wrap-ups, and the not-yet-revealed family members X1, X2, and X3 take questions from the gallery.

- **Go to the page:** https://adminmrobo.github.io/micro_economics/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you arrive through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the address to open that language directly.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## View the building — C&C Market Tower (3D)

The first screen on each chapter page is the market tower of the fictional economics institute **C&C (Choice & Constraint)**. One chapter is one lab, and one lab is one floor. The rooms on each floor's plan are the stages of that page: the lobby desk (three-line summary), stages ①②③, the control room (dashboard), the showdown hall, the wrap-up desk, and the archive.

| Floor | Lab | Page |
|---|---|---|
| R | Rooftop live-action practice range | Factory, shop, insurer, and exchange simulators |
| 9F | Final Review Lounge | Final summary and quiz (CH04–CH07) |
| 8F | Information & Contracts Center | CH07 Information Economics |
| 7F | Public policy & taxation lab | CH06 Welfare and Public Economics |
| 6F | Market Clearing & Assets Office | CH05 General Equilibrium and Asset Markets |
| 5F | Strategy & negotiation center | CH04 Games and oligopoly |
| 4M | Midterm Review Lounge | Midterm summary and quiz (CH0–CH03) |
| 4F | Pricing Strategy Lab | CH03 Market Theory |
| 3F | Production & cost headquarters | CH02 Producer theory |
| 2F | Consumer Behavior Lab | CH01 Consumer Theory |
| 1F | Model design studio | CH0 Economic models and mathematical thinking |
| L | Lobby · information desk | Table of contents · view the building (tower.html) |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still get around using the signboards on the right.

## Structure

| Page | Stages ①②③ | Showdown (result) |
|---|---|---|
| [CH0](00_economic_models.en.html) Economic Models and Mathematical Thinking | Fixing and explaining · efficiency and equity · constraints and optimization | Stay to the end to get your money's worth? (Fruit Fly) |
| [CH01](01_consumer_choice.en.html) Consumer Theory | Budget and preferences · optimal choice and demand · price changes and welfare | Fifty-fifty vs. a preference-tailored basket (Fruit Fly) |
| [CH02](02_producer_choice.en.html) Producer Theory | Production function · cost minimization · supply and shutdown | Fifty-fifty vs. least-cost mix (Fruit Fly) |
| [CH03](03_market_power.en.html) Market Theory | Marginal revenue and profit · deadweight loss and regulation · price discrimination | Revenue peak vs. profit peak (Fruit Fly) |
| [Midterm review](03m_midterm_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [CH04](04_game_theory.en.html) Games and Oligopoly | Nash equilibrium · Cournot oligopoly · repetition and cooperation | Cooperation vs. defection at δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.en.html) General Equilibrium and Asset Markets | Exchange and equilibrium · time and interest rates · splitting risk | Half-and-half mixing vs. concentration (AbaBot) |
| [CH06](06_welfare_policy.en.html) Welfare and Public Economics | Total surplus · tax incidence · externalities and Pigouvian tax | Forecasting the tax burden (Fruit Fly) |
| [CH07](07_information.en.html) Information Economics | Value of information · adverse selection and signaling · performance pay | Buy the forecast? (conditional) |
| [Final review](07f_final_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [Practice range](practice/index.en.html) | Factory · shop · insurer · exchange | — |

Each chapter page runs: 3D building → cover → hero → three-line summary → lab family → why this topic → stages ①②③ (one thing to take away · why this method · the formulas the Assistant asks about · everyday and economics analogies · dialogue · experiment · worked solution and limits · work tips · 2 quiz questions) → at-a-glance dashboard → showdown → wrap-up → outro → knowledge index → ontology and bibliography package → footer.

## Accuracy and audit

- We corrected 20 source terms whose meaning was unclear or wrong. The list and the basis are in [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit report) and under "Where we wrote differently from the source" in each page's footer.
- All example values were recalculated. The experimental data are explanatory models of fictional units. CH05 is for education and is not investment advice.
- The 20 image-generation briefs (12 cover, 8 showdown scenes) are based on 16-bit RPG pixel art in a daytime lab and passed prompt audit (P1–P14).

## Files

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Volume 2 — Lecture notes for Varian's Microeconomic Analysis (27 chapters)

- **Go to the page:** https://adminmrobo.github.io/micro_economics/v2/
- These are the lecture notes for the course the author taught using Hal R. Varian's Microeconomic Analysis. The notes were updated three times, in 2005, 2008, and 2011, and the course itself was taught in 2014 and 2015.
- Each chapter: three-stage explanation → **the formula solution re-verified with a graph** (one per stage, 81 in total) → showdown → **a dynamic review dashboard** (at the end of the chapter) → **three Python code-generation AI prompts**.
- Doctor, Assistant (Haru), Fruit Fly Researcher, AbaBot, interns Sia and Moa, and gallery members X1, X2, and X3 appear in every chapter.
- Economics index terms: each chapter carries JEL classification codes (American Economic Association), and every 220 concepts and terms carry a representative JEL code, which is included in the ontology package as `dct:subject`. Wikidata links include only those confirmed with `src/build/link_external.py`.
- Building concept: **The Market** — producer (01–06), consumer (07–12), market (13–16), general equilibrium (17–21), and welfare and information (22–25) zones, zone review r1–r5, the math appendix (26, 27), and the rooftop live-action practice range.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Rebuild

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Put the received covers at `src/build/covers/cover_{key}.webp` (1600×900) and rebuild, and the covers and table-of-contents thumbnails will update.

## Rights

Copyright in the character names, settings, and artwork © Ahn Sangsun (M-Robo Inc.). All rights reserved. Unauthorized copying, modification, distribution, or commercial use is prohibited.
Educational structure reference: ahnboat_lab_explainer, Ahn Sangsun (M-Robo Inc.), CC BY-NC 4.0 International. This notice does not grant any separate license to use the characters.
The chapter order of Volume 2 (version 2) follows the 3rd edition of Hal R. Varian's Microeconomic Analysis, but it does not reproduce or substitute for that book's text, problems, or proofs.

---

<a id="en"></a>

# Micro Economics Lab — Microeconomics you question, experiment, and verify with calculation

> Given what you have (constraints), which choice best achieves what you want (objectives), and where do those choices meet to stop the price?

This series rebuilds the author's lecture notes "Microeconomics Lab Version 1 (Enhanced)" CH0–CH07 as **lab commentary pages for non-specialist readers**. The format follows [Bayesian Statistics for Data Scientists](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead the way, while interns Sia and Moa handle the showdown start and verdicts plus lab wrap-ups, and the not-yet-revealed family members X1, X2, and X3 take questions from the gallery.

- **Go to the page:** https://adminmrobo.github.io/micro_economics/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you arrive through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the address to open that language directly.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## View the building — C&C Market Tower (3D)

The first screen on each chapter page is the market tower of the fictional economics institute **C&C (Choice & Constraint)**. One chapter is one lab, and one lab is one floor. The rooms on each floor's plan are the stages of that page: the lobby desk (three-line summary), stages ①②③, the control room (dashboard), the showdown hall, the wrap-up desk, and the archive.

| Floor | Lab | Page |
|---|---|---|
| R | Rooftop live-action practice range | Factory, shop, insurer, and exchange simulators |
| 9F | Final Review Lounge | Final summary and quiz (CH04–CH07) |
| 8F | Information & Contracts Center | CH07 Information Economics |
| 7F | Public policy & taxation lab | CH06 Welfare and Public Economics |
| 6F | Market Clearing & Assets Office | CH05 General Equilibrium and Asset Markets |
| 5F | Strategy & negotiation center | CH04 Games and oligopoly |
| 4M | Midterm Review Lounge | Midterm summary and quiz (CH0–CH03) |
| 4F | Pricing Strategy Lab | CH03 Market Theory |
| 3F | Production & cost headquarters | CH02 Producer theory |
| 2F | Consumer Behavior Lab | CH01 Consumer Theory |
| 1F | Model design studio | CH0 Economic models and mathematical thinking |
| L | Lobby · information desk | Table of contents · view the building (tower.html) |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still get around using the signboards on the right.

## Structure

| Page | Stages ①②③ | Showdown (result) |
|---|---|---|
| [CH0](00_economic_models.en.html) Economic Models and Mathematical Thinking | Fixing and explaining · efficiency and equity · constraints and optimization | Stay to the end to get your money's worth? (Fruit Fly) |
| [CH01](01_consumer_choice.en.html) Consumer Theory | Budget and preferences · optimal choice and demand · price changes and welfare | Fifty-fifty vs. a preference-tailored basket (Fruit Fly) |
| [CH02](02_producer_choice.en.html) Producer Theory | Production function · cost minimization · supply and shutdown | Fifty-fifty vs. least-cost mix (Fruit Fly) |
| [CH03](03_market_power.en.html) Market Theory | Marginal revenue and profit · deadweight loss and regulation · price discrimination | Revenue peak vs. profit peak (Fruit Fly) |
| [Midterm review](03m_midterm_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [CH04](04_game_theory.en.html) Games and Oligopoly | Nash equilibrium · Cournot oligopoly · repetition and cooperation | Cooperation vs. defection at δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.en.html) General Equilibrium and Asset Markets | Exchange and equilibrium · time and interest rates · splitting risk | Half-and-half mixing vs. concentration (AbaBot) |
| [CH06](06_welfare_policy.en.html) Welfare and Public Economics | Total surplus · tax incidence · externalities and Pigouvian tax | Forecasting the tax burden (Fruit Fly) |
| [CH07](07_information.en.html) Information Economics | Value of information · adverse selection and signaling · performance pay | Buy the forecast? (conditional) |
| [Final review](07f_final_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [Practice range](practice/index.en.html) | Factory · shop · insurer · exchange | — |

Each chapter page runs: 3D building → cover → hero → three-line summary → lab family → why this topic → stages ①②③ (one thing to take away · why this method · the formulas the Assistant asks about · everyday and economics analogies · dialogue · experiment · worked solution and limits · work tips · 2 quiz questions) → at-a-glance dashboard → showdown → wrap-up → outro → knowledge index → ontology and bibliography package → footer.

## Accuracy and audit

- We corrected 20 source terms whose meaning was unclear or wrong. The list and the basis are in [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit report) and under "Where we wrote differently from the source" in each page's footer.
- All example values were recalculated. The experimental data are explanatory models of fictional units. CH05 is for education and is not investment advice.
- The 20 image-generation briefs (12 cover, 8 showdown scenes) are based on 16-bit RPG pixel art in a daytime lab and passed prompt audit (P1–P14).

## Files

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Volume 2 — Lecture notes for Varian's Microeconomic Analysis (27 chapters)

- **Go to the page:** https://adminmrobo.github.io/micro_economics/v2/
- These are the lecture notes for the course the author taught using Hal R. Varian's Microeconomic Analysis. The notes were updated three times, in 2005, 2008, and 2011, and the course itself was taught in 2014 and 2015.
- Each chapter: three-stage explanation → **the formula solution re-verified with a graph** (one per stage, 81 in total) → showdown → **a dynamic review dashboard** (at the end of the chapter) → **three Python code-generation AI prompts**.
- Doctor, Assistant (Haru), Fruit Fly Researcher, AbaBot, interns Sia and Moa, and gallery members X1, X2, and X3 appear in every chapter.
- Economics index terms: each chapter carries JEL classification codes (American Economic Association), and every 220 concepts and terms carry a representative JEL code, which is included in the ontology package as `dct:subject`. Wikidata links include only those confirmed with `src/build/link_external.py`.
- Building concept: **The Market** — producer (01–06), consumer (07–12), market (13–16), general equilibrium (17–21), and welfare and information (22–25) zones, zone review r1–r5, the math appendix (26, 27), and the rooftop live-action practice range.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Rebuild

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Put the received covers at `src/build/covers/cover_{key}.webp` (1600×900) and rebuild, and the covers and table-of-contents thumbnails will update.

## Rights

Copyright in the character names, settings, and artwork © Ahn Sangsun (M-Robo Inc.). All rights reserved. Unauthorized copying, modification, distribution, or commercial use is prohibited.
Educational structure reference: ahnboat_lab_explainer, Ahn Sangsun (M-Robo Inc.), CC BY-NC 4.0 International. This notice does not grant any separate license to use the characters.
The chapter order of Volume 2 (version 2) follows the 3rd edition of Hal R. Varian's Microeconomic Analysis, but it does not reproduce or substitute for that book's text, problems, or proofs.

---

<a id="zh"></a>

# 微观经济学研究室——通过提问、实验与计算来确认的微观经济学

> 在拥有的条件（约束）内，怎样的选择最能实现想要的目标（目的）？这些选择相遇时，价格会停在哪里？

本系列将作者的讲义笔记《微观经济学研究室 版本1_强化版》CH0~CH07重新制作为面向非专业读者的**研究室解说页面**。形式与[数据科学家的贝叶斯统计学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)相同。由博士、助手（Haru）、果蝇研究员、算盘宝主持，实习生1西娅、实习生2茉雅负责对决开始与判定及实验整理，尚未公开的家人X1、X2、X3在旁听席提问。

- **直接查看：** https://adminmrobo.github.io/micro_economics/index.zh.html
- 撰文 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。通过译文版地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 查看建筑 — C&C 市场塔（3D）

研究室方面的首屏是虚构经济研究院 **C&C（Choice & Constraint）** 的市场塔。一个区域即一间研究室，一间研究室即一层。楼层平面图中的房间即该处的各个环节（服务台 = 三行摘要、环节 ①②③、指挥室 = 仪表盘、对决厅、整理台、资料室）。

| 层 | 研究室 | 页 |
|---|---|---|
| R | 屋顶实战练习场 | 工厂、商店、保险公司、交易所模拟器 |
| 9F | 期末检查休息室 | 期末总结与测验（CH04~CH07） |
| 8F | 信息·合同中心 | CH07 信息经济学 |
| 7F | 公共政策·税收研究室 | CH06 福利与公共经济 |
| 6F | 市场清算所 · 资产运用室 | CH05 一般均衡与资产市场 |
| 5F | 战略·谈判中心 | CH04 博弈与寡头 |
| 4M | 期中复习休息室 | 期中总结与测验（CH0~CH03） |
| 4F | 定价策略室 | CH03 市场理论 |
| 3F | 生产·成本本部 | CH02 生产者理论 |
| 2F | 消费者行为研究室 | CH01 消费者理论 |
| 1F | 模型设计室 | CH0 经济模型与数学思维 |
| L | 大厅 · 服务台 | 目录 · 查看建筑（tower.html） |

3D 用 three.js（jsdelivr CDN）绘制。加载失败时，仅靠右侧指示牌也能直接移动。

## 构成

| 页 | 环节 ①②③ | 对决（结果） |
|---|---|---|
| [CH0](00_economic_models.zh.html) 经济模型与数学思维 | 固定与解释 · 效率与公平 · 约束与最优化 | 要回本就坚持到底？（果蝇） |
| [CH01](01_consumer_choice.zh.html) 消费者理论 | 预算与偏好 · 最优选择与需求 · 价格变化与福利 | 五五分 vs 偏好定制购物篮（果蝇） |
| [CH02](02_producer_choice.zh.html) 生产者理论 | 生产函数 · 成本最小化 · 供给与停工 | 五五分 vs 最低成本配比（果蝇） |
| [CH03](03_market_power.zh.html) 市场理论 | 边际收益与利润 · 无谓损失与管制 · 价格歧视 | 销售额顶峰 vs 利润顶峰（果蝇） |
| [期中整理](03m_midterm_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [CH04](04_game_theory.zh.html) 博弈与寡头 | 纳什均衡 · 古诺寡头 · 重复与合作 | δ = 0.4 的合作 vs 背离（算盘宝） |
| [CH05](05_general_equilibrium.zh.html) 一般均衡与资产市场 | 交换与均衡 · 时间与利率 · 分散风险 | 五五混合 vs 集中（算盘宝） |
| [CH06](06_welfare_policy.zh.html) 福利与公共经济 | 总剩余 · 税负归宿 · 外部性与庇古税 | 预测税负（果蝇） |
| [CH07](07_information.zh.html) 信息经济学 | 信息的价值 · 逆向选择与信号 · 绩效工资 | 要买预报吗（条件） |
| [期末整理](07f_final_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [实战练习场](practice/index.zh.html) | 工厂 · 商店 · 保险公司 · 交易所 | — |

各章页面：3D 建筑 → 封面 → 主视觉 → 三行摘要 → 研究室成员 → 为什么是这个主题 → 环节 ①②③（带走的一件事 · 为什么用这个方法 · 助手会问的公式 · 日常/经济学比喻 · 对话 · 实验 · 解答与局限 · 工作技巧 · 测验 2）→ 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

## 准确性与审计

- 已修正 20 处含义不清或有误的原始资料术语。清单与依据见 [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（审计报告）以及各页页脚的“与原始资料不同之处”。
- 所有示例值均已重新计算，实验数据是虚构单位的说明用模型。CH05 仅供教育用途，不构成投资建议。
- 图像说明 20 张（封面 12 · 对决场景 8）以 16 位 RPG 像素艺术、白天研究室为基准，并已通过提示词审计（P1~P14）。

## 文件

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 第2卷 —— Varian《Microeconomic Analysis》讲义笔记（27章）

- **直接查看：** https://adminmrobo.github.io/micro_economics/v2/
- 这是作者以 Hal R. Varian《Microeconomic Analysis》进行授课的讲义笔记。笔记于2005、2008、2011年三次更新，实际授课使用于2014、2015年。
- 每章：3步说明 → **用图形重新验证公式推导**（每步1个，共81个）→ 对决 → **复习用动态仪表盘**（章末）→ **Python 代码生成 AI 提示词 3个**。
- 博士、助手（Haru）、果蝇研究员、算盘宝，以及实习生1西娅、实习生2茉雅，旁听席的 X1、X2、X3 在每一章出场。
- 经济学索引词：每章标注 JEL 分类代码（美国经济学会），每 220 个概念·术语标注一个代表性 JEL 代码，并以 `dct:subject` 收入本体包。维基数据链接仅收录经 `src/build/link_external.py` 确认的项目。
- 建筑概念：**The Market（更马克特）**——生产者（01~06）、消费者（07~12）、市场（13~16）、一般均衡（17~21）、福利·信息（22~25）区域与区域检查 r1~r5、数学附录（26·27）、屋顶实战练习场。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## 重新构建

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

收到的封面放入 `src/build/covers/cover_{键}.webp`（1600×900）后重新构建，封面与目录缩略图即会更新。

## 版权

角色名称、设定与图像 © 安相善（M-Robo 公司）。保留所有权利。禁止未经许可的复制、修改、传播与商业使用。
教育结构参考：ahnboat_lab_explainer，安相善（M-Robo 公司），署名-非商业 4.0 国际。本声明不向角色授予额外使用权。
第2卷（版本2）的章节编排遵循 Hal R. Varian《Microeconomic Analysis》第3版，但不搬运或替代该书的正文、习题与证明。

---

<a id="ja"></a>

# Bibōgaku kenkyūshitsu — shitsumon shi, jikken shi, keisan de kakunin suru bibōgaku

> Motteiru mono (seiyaku) no naka de, hoshii mono (mokuteki) o mottomo yoku kanaeru sentaku wa nani de, sono sentaku ga atsumaru to kakaku wa doko de tomaru no ka?

著者の講義ノート「ミクロ経済学研究室 バージョン1_強化版」CH0〜CH07を**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。形式は[データサイエンティストのためのベイズ統計学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)と同じです。博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットが進行し、インターン1のシア・インターン2のモアが対決の開始・判定と実験の整理を、まだ公開されていない家族X1・X2・X3が傍聴席で質問を担当します。

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/index.ja.html
- 文 · 安相宣（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — C&Cマーケットタワー（3D）

章の最初の画面は架空の経済研究院 **C&C（Choice & Constraint）** のマーケットタワーです。章一つが研究室一つ、研究室一つが一つの階です。階の平面図の部屋がそのページの段階（案内デスク＝3行要約、段階①②③、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）になります。

| 階 | 研究室 | ページ |
|---|---|---|
| R | 屋上の実戦練習場 | 工場・店・保険会社・取引所のシミュレーター |
| 9F | 期末点検ラウンジ | 期末の要約整理とクイズ（CH04〜CH07） |
| 8F | 情報・契約センター | CH07 情報経済学 |
| 7F | 公共政策・税制研究室 | CH06 厚生と公共経済 |
| 6F | 市場清算所・資産運用室 | CH05 一般均衡と資産市場 |
| 5F | 戦略・交渉センター | CH04 ゲームと寡占 |
| 4M | 中間点検ラウンジ | 中間の要約整理とクイズ（CH0〜CH03） |
| 4F | 価格戦略室 | CH03 市場理論 |
| 3F | 生産・原価本部 | CH02 生産者理論 |
| 2F | 消費者行動研究室 | CH01 消費者理論 |
| 1F | モデル設計室 | CH0 経済モデルと数学的思考 |
| L | ロビー · 案内デスク | 目次 · 建物を見る（tower.html） |

3DはThree.js（jsdelivr CDN）で描きます。読み込めない場合も右の案内板だけでそのまま移動できます。

## 構成

| ページ | 段階 ①②③ | 対決（結果） |
|---|---|---|
| [CH0](00_economic_models.ja.html) 経済モデルと数学的思考 | 固定と説明 · 効率と公平 · 制約と最適化 | 元を取るなら最後まで？（ショウジョウバエ） |
| [CH01](01_consumer_choice.ja.html) 消費者理論 | 予算と選好 · 最適選択と需要 · 価格変化と厚生 | 半々 vs 好み合わせの買い物かご（ショウジョウバエ） |
| [CH02](02_producer_choice.ja.html) 生産者理論 | 生産関数 · 費用最小化 · 供給と操業停止 | 半々 vs 最小費用の配合（ショウジョウバエ） |
| [CH03](03_market_power.ja.html) 市場理論 | 限界収入と利潤 · 死重損失と規制 · 価格差別 | 売上の頂点 vs 利潤の頂点（ショウジョウバエ） |
| [中間整理](03m_midterm_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [CH04](04_game_theory.ja.html) ゲームと寡占 | ナッシュ均衡 · クールノー寡占 · 反復と協調 | δ = 0.4の協調 vs 逸脱（アバボット） |
| [CH05](05_general_equilibrium.ja.html) 一般均衡と資産市場 | 交換と均衡 · 時間と利子率 · リスクの分散 | 半々に混ぜる vs 集中（アバボット） |
| [CH06](06_welfare_policy.ja.html) 厚生と公共経済 | 総余剰 · 税の帰着 · 外部性とピグー税 | 税負担の予測（ショウジョウバエ） |
| [CH07](07_information.ja.html) 情報経済学 | 情報の価値 · 逆選択とシグナリング · 成果報酬 | 予報を買うか（条件付き） |
| [期末整理](07f_final_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [実戦練習場](practice/index.ja.html) | 工場 · 店 · 保険会社 · 取引所 | — |

各章のページ：3D建物 → 表紙 → ヒーロー → 3行要約 → 研究室の家族 → なぜこのテーマか → 段階①②③（持ち帰る一つ · なぜこの方法 · 助手が聞く数式 · 日常・経済学のたとえ · 会話 · 実験 · 解き方と限界 · 業務のコツ · クイズ2） → 一目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

## 正確性と監査

- 意味が不明確または誤っていた原資料の用語20件を正しました。一覧と根拠は [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（監査報告書）と各ページのフッター「原資料と違えて書いた箇所」にあります。
- すべての例示値は再計算しており、実験データは架空単位の説明用モデルです。CH05は教育用であり、投資助言ではありません。
- 絵の指示文20枚（表紙12 · 対決場面8）は16ビットRPGのドット絵・昼の研究室を基準にしており、プロンプト監査（P1〜P14）を通過しています。

## ファイル

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2巻 — Varian『Microeconomic Analysis』講義ノート（27章）

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/v2/
- 著者がHal R. Varian『Microeconomic Analysis』で行った講義の講義ノートです。ノートは2005・2008・2011年に三度更新し、実際の講義では2014・2015年に使用しました。
- 章ごと：3段階の説明 → **数式の解きを図で再検証**（段階ごとに1つ、計81個） → 対決 → **復習用の動的ダッシュボード**（章末） → **Pythonコードを生成するAIプロンプト3つ**。
- 博士・助手（ハル）・ショウジョウバエ研究員・アバボットと、インターン1のシア・インターン2のモア、傍聴席のX1・X2・X3がすべての章に登場します。
- 経済学の索引語：章ごとにJEL分類コード（米国経済学会）を付け、概念・用語220ごとに代表のJELコードを付けました。オントロジー・パッケージには `dct:subject` として入ります。ウィキデータとの連携は `src/build/link_external.py` で確認したものだけを載せています。
- 建物のコンセプト：**The Market（ザ・マーケット）** — 生産者（01〜06）・消費者（07〜12）・市場（13〜16）・一般均衡（17〜21）・厚生と情報（22〜25）のエリアと、エリア点検 r1〜r5、数学付録（26・27）、屋上の実戦練習場。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## もう一度ビルドする

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

受け取った表紙は `src/build/covers/cover_{キー}.webp`（1600×900）として入れ、もう一度ビルドすると表紙と目次のサムネイルが変わります。

## 権利

キャラクターの名前・設定・絵 © 安相宣（(株)M-Robo）。すべての権利を保有。無断での複製・改変・配布・商業利用は禁止です。
教育構成の参考：ahnboat_lab_explainer、安相宣（(株)M-Robo）、CC BY-NC 4.0 国際。この表示はキャラクターに別途の利用権を与えるものではありません。
2巻（バージョン2）の章の並びは Hal R. Varian『Microeconomic Analysis』第3版に従いますが、その本の本文・問題・証明を写したり代わりにしたりするものではありません。

---

<a id="uz"></a>

# Mikroiqtisodiyot tadqiqot xonasi — savol bering, tajriba qiling, hisob-kitob bilan tekshiring

> Bizda bor narsa (cheklov) doirasida xohlaganimizga (maqsad) eng yaxshi erishadigan tanlov qanday va bu tanlovlar uchrashganda narx qayerda to'xtaydi?

Muallifning «Mikroiqtisodiyot tadqiqot xonasi versiya1_kuchaytirilgan» ma’ruza konspekti CH0–CH07 **iqtisodiy bo‘lmagan o‘quvchilar uchun tadqiqot xonasi sharhi** sifatida qayta yaratilgan seriya. Shakli [Data scientistlar uchun Bayes statistikasi](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/) bilan bir xil. Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot boshqaradi; stajyor 1 Sia va stajyor 2 Moa bellashuvni boshlash va hukm, tajriba xulosasini olib boradi, hali ochilmagan oila a’zolari X1·X2·X3 tomoshabin o‘rindig‘idan savol beradi.

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/index.uz.html
- Muallif — Ahn Sangsun ((Ltd.) M-Robo rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko‘riladi.

- Tanlash: ekranning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avto-o‘tish: koreyscha sahifaga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi versiyaga o‘tiladi. Tarjima manzili bilan kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni ko‘rish — C&C Market Tower (3D)

Bobdagi birinchi ekran tasavvuriy iqtisodiy tadqiqot instituti **C&C (Choice & Constraint)**ning bozor minorasi. Bir bob — bir tadqiqot xonasi, bir tadqiqot xonasi — bir qavat. Qavat rejasidagi xona o‘sha bosqich (qabulxona = 3 qatorli xulosa, bosqichlar ①②③, boshqaruv xonasi = boshqaruv paneli, bellashuv zali, xulosa stoli, ma’lumotlar xonasi).

| qavat | tadqiqot xonasi | bet |
|---|---|---|
| R | Tomdagi amaliy mashg‘ulot maydoni | Zavod · do‘kon · sug‘urta kompaniyasi · birja simulyatori |
| 9F | Yakuniy nazorat lounji | Yakuniy xulosa va test (CH04–CH07) |
| 8F | Axborot va shartnoma markazi | CH07 Axborot iqtisodiyoti |
| 7F | Davlat siyosati va soliq tadqiqoti xonasi | CH06 Farovonlik va jamoat iqtisodiyoti |
| 6F | Bozor kliring markazi · aktivlar boshqarmasi | CH05 Umumiy muvozanat va aktivlar bozori |
| 5F | Strategiya va muzokara markazi | CH04 O‘yinlar va oligopoliya |
| 4M | Oraliq nazorat lounji | Oraliq xulosa va test (CH0–CH03) |
| 4F | Narx strategiyasi xonasi | CH03 Bozor nazariyasi |
| 3F | Ishlab chiqarish va xarajat boshqarmasi | CH02 Ishlab chiqaruvchi nazariyasi |
| 2F | Iste’molchi xatti-harakati tadqiqot xonasi | CH01 Iste’molchi nazariyasi |
| 1F | Model loyihalash xonasi | CH0 Iqtisodiy modellar va matematik fikrlash |
| L | Lobbi · qabulxona | Mundarija · binoni ko‘rish (tower.html) |

3D three.js (jsdelivr CDN) orqali chiziladi. Yuklanmasa, o‘ngdagi yo‘nalish taxtasi bilan shu tarzda harakatlanish mumkin.

## Tuzilma

| bet | Bosqichlar ①②③ | Bellashuv (natija) |
|---|---|---|
| [CH0](00_economic_models.uz.html) Iqtisodiy modellar va matematik fikrlash | Qotirish va tushuntirish · samaradorlik va adolat · cheklov va optimallashtirish | Sarmoyani qaytarib olish uchun oxirigacha? (meva pashshasi) |
| [CH01](01_consumer_choice.uz.html) Iste’molchi nazariyasi | Byudjet va afzallik · optimal tanlov va talab · narx o‘zgarishi va farovonlik | Yarim-yarim va afzallikka mos savat (meva pashshasi) |
| [CH02](02_producer_choice.uz.html) Ishlab chiqaruvchi nazariyasi | Ishlab chiqarish funksiyasi · xarajatni minimallashtirish · taklif va faoliyatni to‘xtatish | Yarim-yarim va eng kam xarajatli aralashma (meva pashshasi) |
| [CH03](03_market_power.uz.html) Bozor nazariyasi | Chegaraviy tushum va foyda · sof yo‘qotish va tartibga solish · narx diskriminatsiyasi | Savdo cho‘qqisi va foyda cho‘qqisi (meva pashshasi) |
| [Oraliq xulosa](03m_midterm_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [CH04](04_game_theory.uz.html) O‘yinlar va oligopoliya | Nash muvozanati · Kurno oligopoliyasi · takrorlanish va hamkorlik | δ = 0,4 da hamkorlik va og‘ish (AbaBot) |
| [CH05](05_general_equilibrium.uz.html) Umumiy muvozanat va aktivlar bozori | Ayirboshlash va muvozanat · vaqt va foiz stavkasi · xavfni taqsimlash | Yarim-yarim aralashtirish yoki bir joyga to‘plash (AbaBot) |
| [CH06](06_welfare_policy.uz.html) Farovonlik va davlat iqtisodiyoti | Jami ortiqcha · soliq yuki · tashqi ta’sir va Pigu solig‘i | Soliq yukini oldindan hisoblash (meva pashshasi) |
| [CH07](07_information.uz.html) Axborot iqtisodiyoti | Axborotning qiymati · salbiy tanlov va signal · mukofot tizimi | Prognozni sotib olaymi (shartli) |
| [Yakuniy xulosa](07f_final_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [Amaliy mashg‘ulot maydoni](practice/index.uz.html) | Zavod · do‘kon · sug‘urta kompaniyasi · birja | — |

Har bir bob sahifasi: 3D bino → muqova → kirish → 3 qatorli xulosa → tadqiqot xonasi a’zolari → nega bu mavzu → bosqichlar ①②③ (bir asosiy narsa · nega bu usul · yordamchi so‘raydigan formula · kundalik/iqtisodiy o‘xshatish · suhbat · tajriba · yechim va cheklov · ish uchun maslahat · 2 ta test) → bir qarashda boshqaruv paneli → bellashuv → xulosa → yakun → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

## Aniqlik va audit

- Manba atamalaridan noaniq yoki noto‘g‘ri bo‘lgan 20 ta atama tuzatildi. Ro‘yxat va asoslari [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit hisoboti) va har bir sahifa pastidagi «manbadan farqli yozilgan joylar» bo‘limida.
- Barcha misol qiymatlar qayta hisoblandi; tajriba ma’lumotlari — tasavvuriy birlik uchun tushuntirish modeli. CH05 o‘quv maqsadida, investitsiya bo‘yicha maslahat emas.
- Rasm ko‘rsatmalari 20 ta (muqova 12 · bellashuv sahnasi 8) 16-bit RPG piksel-art va kunduzgi tadqiqot xonasi uslubida, prompt audit (P1–P14) dan o‘tgan.

## Fayllar

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2-kitob — Varian «Microeconomic Analysis» ma’ruza konspekti (27 bob)

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/v2/
- Muallif Hal R. Varian «Microeconomic Analysis» bo‘yicha olib borgan dars konspekti. Konspekt 2005, 2008 va 2011 yillarda uch marta yangilangan, haqiqiy darslarda 2014 va 2015 yillarda foydalanilgan.
- Har bobda: 3 bosqichli tushuntirish → **formula yechimini grafikda qayta tekshirish** (har bosqichda 1 ta, jami 81 ta) → bellashuv → **takrorlash uchun dinamik boshqaruv paneli** (bob oxirida) → **Python kod yaratuvchi AI uchun 3 ta prompt**.
- Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi, AbaBot, stajyor 1 Sia va stajyor 2 Moa, tomoshabin o‘rindig‘idagi X1·X2·X3 har bobda ishtirok etadi.
- Iqtisodiy atamalar indeksi: har bobda JEL tasnif kodi (AQSh iqtisodiyot assotsiatsiyasi), har 220 ta tushuncha/atamaga bitta vakillik JEL kodi berilgan va ontologiya to‘plamida `dct:subject` sifatida kiradi. Wikidata bog‘lanishlari faqat `src/build/link_external.py` bilan tekshirilganlari kiritilgan.
- Bino konsepsiyasi: **The Market (Bozor)** — ishlab chiqaruvchi (01–06), iste’molchi (07–12), bozor (13–16), umumiy muvozanat (17–21), farovonlik va axborot (22–25) hududlari, hudud nazorati r1–r5, matematik ilova (26·27) va tomdagi amaliy mashg‘ulot maydoni.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Qayta yig‘ish

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Olingan muqova `src/build/covers/cover_{kalit}.webp` (1600×900) ko‘rinishida joylansa va qayta yig‘ilsa, muqova va mundarija miniatyuralari almashadi.

## Huquqlar

Personajlar nomi, sozlamalari va rasmlar © Ahn Sangsun ((Ltd.) M-Robo). Barcha huquqlar himoyalangan. Ruxsatsiz nusxalash, o‘zgartirish, tarqatish va tijorat maqsadida foydalanish taqiqlanadi.
Ta’lim tuzilmasi uchun manba: ahnboat_lab_explainer, Ahn Sangsun ((Ltd.) M-Robo), Attribution-NonCommercial 4.0 International. Bu eslatma personajlarga alohida foydalanish huquqi bermaydi.
2-kitob (versiya 2) boblar tartibi Hal R. Varian «Microeconomic Analysis» 3-nashrini kuzatadi, lekin o‘sha kitobning matnini, mashqlarini yoki isbotlarini ko‘chirmaydi va almashtirmaydi.

---

<a id="ru"></a>

# Лаборатория микроэкономики — микроэкономика, которую проверяют вопросами, экспериментами и расчётами

> Какой выбор лучше всего достигает цели (желаемого) в рамках имеющегося (ограничений), и где останавливается цена, когда такие выборы встречаются?

Это серия **страниц-разборов для читателей без экономического образования**, переработанных из лекционных конспектов автора «Лаборатория микроэкономики, версия 1 (расширенная)», главы CH0–CH07. Формат совпадает с [Байесовской статистикой для data scientist](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; стажёры 1 Сия и 2 Моа объявляют начало поединка и вердикт, а члены семьи X1, X2, X3, которые ещё не раскрыты, задают вопросы из зала.

- **Открыть:** https://adminmrobo.github.io/micro_economics/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню вверху страницы — окно выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` — и страница откроется сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Смотреть здание — Торговая башня C&C (3D)

Первый экран раздела — Торговая башня вымышленного экономического института **C&C (Choice & Constraint)**. Одна глава — одна лаборатория, одна лаборатория — один этаж. Комнаты на плане этажа — это этапы страницы (стойка справки = сводка в 3 строки, этапы ①②③, пункт управления = дашборд, зал поединка, стол итогов, читальный зал).

| Этаж | Лаборатория | Страница |
|---|---|---|
| R | Крыша: тренировочный полигон | Симулятор фабрики, магазина, страховой компании и биржи |
| 9F | Комната итогового повторения | Итоговое резюме и квиз (CH04–CH07) |
| 8F | Центр информации и контрактов | CH07 Экономика информации |
| 7F | Лаборатория государственной политики и налогов | CH06 Благосостояние и государственные экономики |
| 6F | Рыночный клиринговый центр · управление активами | CH05 Общее равновесие и рынки активов |
| 5F | Центр стратегии и переговоров | CH04 Игры и олигополия |
| 4M | Лаунж для промежуточного контроля | Промежуточное резюме и квиз (CH0–CH03) |
| 4F | Ценовая стратегия | CH03 Теория рынка |
| 3F | Блок производства и издержек | CH02 Теория производителя |
| 2F | Лаборатория поведения потребителей | CH01 Теория потребителя |
| 1F | Лаборатория моделирования | CH0 Экономические модели и математическое мышление |
| L | Холл · стойка справки | Оглавление · смотреть здание (tower.html) |

3D рисуется с помощью three.js (CDN jsdelivr). Если не загрузилось, можно перемещаться только по указателям справа.

## Состав

| Страница | Этапы ①②③ | Поединок (результат) |
|---|---|---|
| [CH0](00_economic_models.ru.html) Экономические модели и математическое мышление | Фиксация и объяснение · эффективность и справедливость · ограничения и оптимизация | Надо ли ждать до конца, чтобы окупить? (дрозофила) |
| [CH01](01_consumer_choice.ru.html) Теория потребителя | Бюджет и предпочтения · оптимальный выбор и спрос · изменение цены и благосостояние | Пополам против корзины по предпочтениям (дрозофила) |
| [CH02](02_producer_choice.ru.html) Теория производителя | Производственная функция · минимизация издержек · предложение и остановка производства | Пополам против смеси с минимальными издержками (дрозофила) |
| [CH03](03_market_power.ru.html) Теория рынка | Предельный доход и прибыль · чистые потери и регулирование · ценовая дискриминация | Вершина выручки против вершины прибыли (дрозофила) |
| [Промежуточный обзор](03m_midterm_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [CH04](04_game_theory.ru.html) Игры и олигополия | Равновесие Нэша · олигополия Курно · повторение и сотрудничество | Сотрудничество против отклонения при δ = 0.4 (АбаБот) |
| [CH05](05_general_equilibrium.ru.html) Общее равновесие и рынки активов | Обмен и равновесие · время и процентная ставка · разделение риска | Смешать пополам против концентрации (АбаБот) |
| [CH06](06_welfare_policy.ru.html) Благосостояние и государственный сектор | Совокупный излишек · налоговое бремя · экстерналии и пигувианский налог | Прогноз налогового бремени (дрозофила) |
| [CH07](07_information.ru.html) Экономика информации | Ценность информации · неблагоприятный отбор и сигналы · вознаграждение за результат | Покупать ли прогноз (условно) |
| [Итоговый обзор](07f_final_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [Тренировочный полигон](practice/index.ru.html) | Фабрика · магазин · страховая · биржа | — |

Страница каждой главы: 3D-здание → обложка → герой → сводка в 3 строки → члены лаборатории → почему эта тема → этапы ①②③ (одно, что стоит унести · почему этот метод · формулы, о которых спрашивает ассистент · бытовые и экономические аналогии · диалог · эксперимент · разбор и ограничения · рабочие советы · 2 вопроса викторины) → дашборд «на одном экране» → поединок → итоги → outro → индекс знаний → пакет онтологии и библиографии → подвал.

## Точность и аудит

- Исправлено 20 терминов первоисточника, которые были непонятны или неверны. Список и обоснования — в [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (отчёт аудита) и в разделе «Где мы писали иначе, чем в первоисточнике» в подвале каждой страницы.
- Все примерные значения пересчитаны заново; экспериментальные данные — это объяснительные модели вымышленных единиц. CH05 — учебный материал, не инвестиционная консультация.
- 20 изображений-инструкций (обложки 12 · сцены поединка 8) выполнены в стиле 16-битного RPG-пиксель-арта и дневной лаборатории; пройден аудит промптов (P1–P14).

## Файлы

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Том 2 — Конспект лекций по «Microeconomic Analysis» Хэла Р. Вэриана (27 глав)

- **Открыть:** https://adminmrobo.github.io/micro_economics/v2/
- Конспекты курса, который автор вёл по «Microeconomic Analysis» Хэла Р. Вэриана. Конспект обновлялся три раза — в 2005, 2008 и 2011 годах; на реальных занятиях использовался в 2014 и 2015 годах.
- В каждой главе: объяснение в 3 шага → **проверка решения формулы графиком** (по одному на шаг, всего 81) → поединок → **динамический дашборд для повторения** (в конце главы) → **3 промпта для генеративного ИИ, пишущего код на Python**.
- Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот, стажёры 1 Сия и 2 Моа, а также X1, X2, X3 в зале присутствуют в каждой главе.
- Ключевые слова экономики: в каждой главе есть код классификации JEL (Американская экономическая ассоциация); к каждым 220 понятиям и терминам прикреплён основной код JEL, который попадает в пакет онтологии как `dct:subject`. Связи с Викиданными включаем только после проверки через `src/build/link_external.py`.
- Концепция здания: **The Market** — зоны производителей (01–06), потребителей (07–12), рынка (13–16), общего равновесия (17–21), благосостояния и информации (22–25), зоны проверки r1–r5, математическое приложение (26, 27) и тренировочный полигон на крыше.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Пересборка

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Полученные обложки кладутся в `src/build/covers/cover_{ключ}.webp` (1600×900); после пересборки обновятся обложки и миниатюры оглавления.

## Права

Имена персонажей, сюжет и иллюстрации © Ан Сансон (M-Robo). Все права защищены. Запрещены несанкционированное копирование, изменение, распространение и коммерческое использование.
Ссылка на учебный материал: ahnboat_lab_explainer, Ан Сансон (M-Robo), лицензия CC BY-NC 4.0. Эта заметка не предоставляет отдельного права на использование персонажей.
Порядок глав во втором томе (версия 2) следует третьему изданию «Microeconomic Analysis» Хэла Р. Вэриана, но не переносит и не заменяет текст, задачи или доказательства этой книги.

---

<a id="vi"></a>

# Phòng thí nghiệm Kinh tế vi mô — Kinh tế vi mô qua đặt câu hỏi, làm thí nghiệm và kiểm chứng bằng tính toán

> Trong những gì có (ràng buộc), lựa chọn nào đạt được điều mong muốn (mục tiêu) tốt nhất, và khi các lựa chọn đó gặp nhau, giá dừng lại ở đâu?

Đây là loạt bài giải thích phòng thí nghiệm **cho độc giả không chuyên**, làm lại từ giáo trình của tác giả 「Phòng thí nghiệm kinh tế vi mô, bản 1_bản nâng cao」 CH0~CH07. Hình thức giống [Thống kê Bayes cho nhà khoa học dữ liệu](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; thực tập sinh 1 Sia và thực tập sinh 2 Moa lo phần mở đầu đối đầu, tuyên bố kết quả và tổng kết thí nghiệm; những thành viên X1, X2, X3 chưa công bố đảm nhận câu hỏi từ khán đài.

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu tượng 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn vào bằng địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Tháp chợ C&C (3D)

Màn hình đầu tiên của phần chợ là Tháp chợ của viện nghiên cứu kinh tế hư cấu **C&C (Choice & Constraint)**. Mỗi chợ là một phòng thí nghiệm, mỗi phòng thí nghiệm là một tầng. Các phòng trong mặt bằng tầng chính là các bước của trang đó (bàn hướng dẫn = tóm tắt 3 dòng, bước ①②③, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, thư viện).

| tầng | phòng thí nghiệm | trang |
|---|---|---|
| R | Sân thực hành trên sân thượng | Trình mô phỏng nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch |
| 9F | Sảnh kiểm tra cuối kỳ | Tổng kết và câu hỏi trắc nghiệm cuối kỳ (CH04~CH07) |
| 8F | Trung tâm thông tin·hợp đồng | CH07 Kinh tế học thông tin |
| 7F | Phòng nghiên cứu chính sách công·thuế | CH06 Phúc lợi và kinh tế công cộng |
| 6F | Trung tâm thanh toán thị trường · Phòng quản lý tài sản | CH05 Cân bằng tổng quát và thị trường tài sản |
| 5F | Trung tâm chiến lược·đàm phán | CH04 Trò chơi và độc quyền nhóm |
| 4M | Phòng nghỉ kiểm tra giữa kỳ | Tổng kết và câu hỏi trắc nghiệm giữa kỳ (CH0~CH03) |
| 4F | Pricing Strategy Office | CH03 Lý thuyết thị trường |
| 3F | Trụ sở sản xuất·chi phí | CH02 Lý thuyết sản xuất |
| 2F | Phòng nghiên cứu hành vi tiêu dùng | CH01 Lý thuyết người tiêu dùng |
| 1F | Phòng thiết kế mô hình | CH0 Mô hình kinh tế và tư duy toán học |
| L | Sảnh · bàn hướng dẫn | Mục lục · xem tòa nhà (tower.html) |

3D được vẽ bằng three.js (jsdelivr CDN). Nếu không tải được, bạn vẫn có thể di chuyển chỉ bằng bảng hướng dẫn bên phải.

## Cấu trúc

| trang | Bước ①②③ | Đối đầu (kết quả) |
|---|---|---|
| [CH0](00_economic_models.vi.html) Mô hình kinh tế và tư duy toán học | Cố định và giải thích · hiệu quả và công bằng · ràng buộc và tối ưu hóa | Muốn gỡ vốn thì phải chơi đến cùng? (Ruồi giấm) |
| [CH01](01_consumer_choice.vi.html) Lý thuyết người tiêu dùng | Ngân sách và sở thích · lựa chọn tối ưu và cầu · thay đổi giá và phúc lợi | Giỏ hàng chia đôi vs giỏ hàng theo sở thích (Ruồi giấm) |
| [CH02](02_producer_choice.vi.html) Lý thuyết người sản xuất | Hàm sản xuất · tối thiểu hóa chi phí · cung và ngừng hoạt động | Chia đôi vs phối trộn chi phí tối thiểu (Ruồi giấm) |
| [CH03](03_market_power.vi.html) Lý thuyết thị trường | Doanh thu biên và lợi nhuận · tổn thất vô ích và điều tiết · phân biệt giá | Đỉnh doanh thu vs đỉnh lợi nhuận (Ruồi giấm) |
| [Tổng kết giữa kỳ](03m_midterm_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [CH04](04_game_theory.vi.html) Trò chơi và độc quyền nhóm | Cân bằng Nash · độc quyền Cournot · lặp lại và hợp tác | Hợp tác vs đi lệch với δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.vi.html) Cân bằng tổng quát và thị trường tài sản | Trao đổi và cân bằng · thời gian và lãi suất · chia sẻ rủi ro | Trộn chia đôi vs tập trung (AbaBot) |
| [CH06](06_welfare_policy.vi.html) Phúc lợi và kinh tế công | Tổng thặng dư · đổ gánh thuế · ngoại部性 và thuế Pigou | Dự đoán gánh nặng thuế (Ruồi giấm) |
| [CH07](07_information.vi.html) Kinh tế học thông tin | Giá trị của thông tin · lựa chọn đối nghịch và tín hiệu · tiền thưởng theo kết quả | Có mua dự báo không (có điều kiện) |
| [Tổng kết cuối kỳ](07f_final_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [Sân thực hành](practice/index.vi.html) | Nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch | — |

Mỗi trang chương: tòa nhà 3D → bìa → phần mở đầu → tóm tắt 3 dòng → các thành viên phòng thí nghiệm → vì sao chủ đề này → bước ①②③ (điều cần mang về · vì sao dùng phương pháp này · công thức trợ lý hỏi · ví dụ đời thường/kinh tế · hội thoại · thí nghiệm · lời giải và giới hạn · mẹo nghiệp vụ · 2 câu trắc nghiệm) → bảng điều khiển tổng quan → đối đầu → tổng kết → kết thúc → chỉ mục tri thức → gói bản thể học·thư mục → chân trang.

## Độ chính xác và kiểm toán

- Đã sửa 20 thuật ngữ dữ liệu gốc mơ hồ hoặc sai. Danh sách và căn cứ nằm trong [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (báo cáo kiểm toán) và mục "Chỗ viết khác với dữ liệu gốc" ở chân trang từng trang.
- Tất cả giá trị ví dụ đã được tính lại; dữ liệu thí nghiệm là mô hình minh họa cho đơn vị hư cấu. CH05 mang tính giáo dục và không phải tư vấn đầu tư.
- 20 chỉ dẫn hình ảnh (12 bìa · 8 cảnh đối đầu) theo phong cách pixel art RPG 16-bit · phòng thí nghiệm ban ngày, đã vượt qua kiểm toán prompt (P1~P14).

## Tệp

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Tập 2 — Giáo trình Varian 『Microeconomic Analysis』 (27 chương)

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/v2/
- Đây là giáo trình của bài giảng do tác giả thực hiện theo 『Microeconomic Analysis』 của Hal R. Varian. Giáo trình được cập nhật ba lần vào 2005, 2008, 2011, và được dùng trong lớp học thực tế vào 2014, 2015.
- Mỗi chương: giải thích 3 bước → **kiểm chứng lời giải toán bằng đồ thị** (mỗi bước 1 hình, tổng 81 hình) → đối đầu → **bảng điều khiển động để ôn tập** (cuối chương) → **3 prompt AI sinh mã Python**.
- Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh 1 Sia, thực tập sinh 2 Moa và X1, X2, X3 ở khán đài xuất hiện trong mọi chương.
- Mã phân loại kinh tế: mỗi chương có mã phân loại JEL (Hiệp hội Kinh tế học Hoa Kỳ), mỗi 220 khái niệm·thuật ngữ được gắn một mã JEL tiêu biểu và đưa vào gói bản thể học dưới dạng `dct:subject`. Liên kết Wikidata chỉ đưa vào những liên kết đã được kiểm tra bằng `src/build/link_external.py`.
- Ý tưởng tòa nhà: **The Market (Chợ)** — khu sản xuất (01~06), tiêu dùng (07~12), thị trường (13~16), cân bằng tổng quát (17~21), phúc lợi·thông tin (22~25), các khu điểm kiểm tra r1~r5, phụ lục toán (26·27), và sân thực hành trên sân thượng.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Cách dựng lại

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Đặt ảnh bìa nhận được vào `src/build/covers/cover_{khóa}.webp` (1600×900) rồi dựng lại, bìa và ảnh thu nhỏ trong mục lục sẽ thay đổi.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và tranh © Ahn Sangsun (M-Robo). Bảo lưu mọi quyền. Cấm sao chép, sửa đổi, phân phối hoặc sử dụng thương mại khi chưa được phép.
Tham khảo cấu trúc giáo dục: ahnboat_lab_explainer, Ahn Sangsun (M-Robo), Ghi công–Phi thương mại 4.0 Quốc tế. Thông báo này không cấp quyền sử dụng riêng cho nhân vật.
Trình tự chương của tập 2 (phiên bản 2) theo ấn bản thứ 3 của Hal R. Varian 『Microeconomic Analysis』, nhưng không sao chép hay thay thế nội dung, bài tập hay chứng minh của cuốn sách đó.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 微观经济学研究室——通过提问、实验与计算来确认的微观经济学

> 在拥有的条件（约束）内，怎样的选择最能实现想要的目标（目的）？这些选择相遇时，价格会停在哪里？

本系列将作者的讲义笔记《微观经济学研究室 版本1_强化版》CH0~CH07重新制作为面向非专业读者的**研究室解说页面**。形式与[数据科学家的贝叶斯统计学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)相同。由博士、助手（Haru）、果蝇研究员、算盘宝主持，实习生1西娅、实习生2茉雅负责对决开始与判定及实验整理，尚未公开的家人X1、X2、X3在旁听席提问。

- **直接查看：** https://adminmrobo.github.io/micro_economics/index.zh.html
- 撰文 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。通过译文版地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 查看建筑 — C&C 市场塔（3D）

研究室方面的首屏是虚构经济研究院 **C&C（Choice & Constraint）** 的市场塔。一个区域即一间研究室，一间研究室即一层。楼层平面图中的房间即该处的各个环节（服务台 = 三行摘要、环节 ①②③、指挥室 = 仪表盘、对决厅、整理台、资料室）。

| 层 | 研究室 | 页 |
|---|---|---|
| R | 屋顶实战练习场 | 工厂、商店、保险公司、交易所模拟器 |
| 9F | 期末检查休息室 | 期末总结与测验（CH04~CH07） |
| 8F | 信息·合同中心 | CH07 信息经济学 |
| 7F | 公共政策·税收研究室 | CH06 福利与公共经济 |
| 6F | 市场清算所 · 资产运用室 | CH05 一般均衡与资产市场 |
| 5F | 战略·谈判中心 | CH04 博弈与寡头 |
| 4M | 期中复习休息室 | 期中总结与测验（CH0~CH03） |
| 4F | 定价策略室 | CH03 市场理论 |
| 3F | 生产·成本本部 | CH02 生产者理论 |
| 2F | 消费者行为研究室 | CH01 消费者理论 |
| 1F | 模型设计室 | CH0 经济模型与数学思维 |
| L | 大厅 · 服务台 | 目录 · 查看建筑（tower.html） |

3D 用 three.js（jsdelivr CDN）绘制。加载失败时，仅靠右侧指示牌也能直接移动。

## 构成

| 页 | 环节 ①②③ | 对决（结果） |
|---|---|---|
| [CH0](00_economic_models.zh.html) 经济模型与数学思维 | 固定与解释 · 效率与公平 · 约束与最优化 | 要回本就坚持到底？（果蝇） |
| [CH01](01_consumer_choice.zh.html) 消费者理论 | 预算与偏好 · 最优选择与需求 · 价格变化与福利 | 五五分 vs 偏好定制购物篮（果蝇） |
| [CH02](02_producer_choice.zh.html) 生产者理论 | 生产函数 · 成本最小化 · 供给与停工 | 五五分 vs 最低成本配比（果蝇） |
| [CH03](03_market_power.zh.html) 市场理论 | 边际收益与利润 · 无谓损失与管制 · 价格歧视 | 销售额顶峰 vs 利润顶峰（果蝇） |
| [期中整理](03m_midterm_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [CH04](04_game_theory.zh.html) 博弈与寡头 | 纳什均衡 · 古诺寡头 · 重复与合作 | δ = 0.4 的合作 vs 背离（算盘宝） |
| [CH05](05_general_equilibrium.zh.html) 一般均衡与资产市场 | 交换与均衡 · 时间与利率 · 分散风险 | 五五混合 vs 集中（算盘宝） |
| [CH06](06_welfare_policy.zh.html) 福利与公共经济 | 总剩余 · 税负归宿 · 外部性与庇古税 | 预测税负（果蝇） |
| [CH07](07_information.zh.html) 信息经济学 | 信息的价值 · 逆向选择与信号 · 绩效工资 | 要买预报吗（条件） |
| [期末整理](07f_final_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [实战练习场](practice/index.zh.html) | 工厂 · 商店 · 保险公司 · 交易所 | — |

各章页面：3D 建筑 → 封面 → 主视觉 → 三行摘要 → 研究室成员 → 为什么是这个主题 → 环节 ①②③（带走的一件事 · 为什么用这个方法 · 助手会问的公式 · 日常/经济学比喻 · 对话 · 实验 · 解答与局限 · 工作技巧 · 测验 2）→ 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

## 准确性与审计

- 已修正 20 处含义不清或有误的原始资料术语。清单与依据见 [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（审计报告）以及各页页脚的“与原始资料不同之处”。
- 所有示例值均已重新计算，实验数据是虚构单位的说明用模型。CH05 仅供教育用途，不构成投资建议。
- 图像说明 20 张（封面 12 · 对决场景 8）以 16 位 RPG 像素艺术、白天研究室为基准，并已通过提示词审计（P1~P14）。

## 文件

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 第2卷 —— Varian《Microeconomic Analysis》讲义笔记（27章）

- **直接查看：** https://adminmrobo.github.io/micro_economics/v2/
- 这是作者以 Hal R. Varian《Microeconomic Analysis》进行授课的讲义笔记。笔记于2005、2008、2011年三次更新，实际授课使用于2014、2015年。
- 每章：3步说明 → **用图形重新验证公式推导**（每步1个，共81个）→ 对决 → **复习用动态仪表盘**（章末）→ **Python 代码生成 AI 提示词 3个**。
- 博士、助手（Haru）、果蝇研究员、算盘宝，以及实习生1西娅、实习生2茉雅，旁听席的 X1、X2、X3 在每一章出场。
- 经济学索引词：每章标注 JEL 分类代码（美国经济学会），每 220 个概念·术语标注一个代表性 JEL 代码，并以 `dct:subject` 收入本体包。维基数据链接仅收录经 `src/build/link_external.py` 确认的项目。
- 建筑概念：**The Market（更马克特）**——生产者（01~06）、消费者（07~12）、市场（13~16）、一般均衡（17~21）、福利·信息（22~25）区域与区域检查 r1~r5、数学附录（26·27）、屋顶实战练习场。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## 重新构建

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

收到的封面放入 `src/build/covers/cover_{键}.webp`（1600×900）后重新构建，封面与目录缩略图即会更新。

## 版权

角色名称、设定与图像 © 安相善（M-Robo 公司）。保留所有权利。禁止未经许可的复制、修改、传播与商业使用。
教育结构参考：ahnboat_lab_explainer，安相善（M-Robo 公司），署名-非商业 4.0 国际。本声明不向角色授予额外使用权。
第2卷（版本2）的章节编排遵循 Hal R. Varian《Microeconomic Analysis》第3版，但不搬运或替代该书的正文、习题与证明。

---

<a id="en"></a>

# Micro Economics Lab — Microeconomics you question, experiment, and verify with calculation

> Given what you have (constraints), which choice best achieves what you want (objectives), and where do those choices meet to stop the price?

This series rebuilds the author's lecture notes "Microeconomics Lab Version 1 (Enhanced)" CH0–CH07 as **lab commentary pages for non-specialist readers**. The format follows [Bayesian Statistics for Data Scientists](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead the way, while interns Sia and Moa handle the showdown start and verdicts plus lab wrap-ups, and the not-yet-revealed family members X1, X2, and X3 take questions from the gallery.

- **Go to the page:** https://adminmrobo.github.io/micro_economics/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you arrive through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the address to open that language directly.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## View the building — C&C Market Tower (3D)

The first screen on each chapter page is the market tower of the fictional economics institute **C&C (Choice & Constraint)**. One chapter is one lab, and one lab is one floor. The rooms on each floor's plan are the stages of that page: the lobby desk (three-line summary), stages ①②③, the control room (dashboard), the showdown hall, the wrap-up desk, and the archive.

| Floor | Lab | Page |
|---|---|---|
| R | Rooftop live-action practice range | Factory, shop, insurer, and exchange simulators |
| 9F | Final Review Lounge | Final summary and quiz (CH04–CH07) |
| 8F | Information & Contracts Center | CH07 Information Economics |
| 7F | Public policy & taxation lab | CH06 Welfare and Public Economics |
| 6F | Market Clearing & Assets Office | CH05 General Equilibrium and Asset Markets |
| 5F | Strategy & negotiation center | CH04 Games and oligopoly |
| 4M | Midterm Review Lounge | Midterm summary and quiz (CH0–CH03) |
| 4F | Pricing Strategy Lab | CH03 Market Theory |
| 3F | Production & cost headquarters | CH02 Producer theory |
| 2F | Consumer Behavior Lab | CH01 Consumer Theory |
| 1F | Model design studio | CH0 Economic models and mathematical thinking |
| L | Lobby · information desk | Table of contents · view the building (tower.html) |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still get around using the signboards on the right.

## Structure

| Page | Stages ①②③ | Showdown (result) |
|---|---|---|
| [CH0](00_economic_models.en.html) Economic Models and Mathematical Thinking | Fixing and explaining · efficiency and equity · constraints and optimization | Stay to the end to get your money's worth? (Fruit Fly) |
| [CH01](01_consumer_choice.en.html) Consumer Theory | Budget and preferences · optimal choice and demand · price changes and welfare | Fifty-fifty vs. a preference-tailored basket (Fruit Fly) |
| [CH02](02_producer_choice.en.html) Producer Theory | Production function · cost minimization · supply and shutdown | Fifty-fifty vs. least-cost mix (Fruit Fly) |
| [CH03](03_market_power.en.html) Market Theory | Marginal revenue and profit · deadweight loss and regulation · price discrimination | Revenue peak vs. profit peak (Fruit Fly) |
| [Midterm review](03m_midterm_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [CH04](04_game_theory.en.html) Games and Oligopoly | Nash equilibrium · Cournot oligopoly · repetition and cooperation | Cooperation vs. defection at δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.en.html) General Equilibrium and Asset Markets | Exchange and equilibrium · time and interest rates · splitting risk | Half-and-half mixing vs. concentration (AbaBot) |
| [CH06](06_welfare_policy.en.html) Welfare and Public Economics | Total surplus · tax incidence · externalities and Pigouvian tax | Forecasting the tax burden (Fruit Fly) |
| [CH07](07_information.en.html) Information Economics | Value of information · adverse selection and signaling · performance pay | Buy the forecast? (conditional) |
| [Final review](07f_final_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [Practice range](practice/index.en.html) | Factory · shop · insurer · exchange | — |

Each chapter page runs: 3D building → cover → hero → three-line summary → lab family → why this topic → stages ①②③ (one thing to take away · why this method · the formulas the Assistant asks about · everyday and economics analogies · dialogue · experiment · worked solution and limits · work tips · 2 quiz questions) → at-a-glance dashboard → showdown → wrap-up → outro → knowledge index → ontology and bibliography package → footer.

## Accuracy and audit

- We corrected 20 source terms whose meaning was unclear or wrong. The list and the basis are in [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit report) and under "Where we wrote differently from the source" in each page's footer.
- All example values were recalculated. The experimental data are explanatory models of fictional units. CH05 is for education and is not investment advice.
- The 20 image-generation briefs (12 cover, 8 showdown scenes) are based on 16-bit RPG pixel art in a daytime lab and passed prompt audit (P1–P14).

## Files

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Volume 2 — Lecture notes for Varian's Microeconomic Analysis (27 chapters)

- **Go to the page:** https://adminmrobo.github.io/micro_economics/v2/
- These are the lecture notes for the course the author taught using Hal R. Varian's Microeconomic Analysis. The notes were updated three times, in 2005, 2008, and 2011, and the course itself was taught in 2014 and 2015.
- Each chapter: three-stage explanation → **the formula solution re-verified with a graph** (one per stage, 81 in total) → showdown → **a dynamic review dashboard** (at the end of the chapter) → **three Python code-generation AI prompts**.
- Doctor, Assistant (Haru), Fruit Fly Researcher, AbaBot, interns Sia and Moa, and gallery members X1, X2, and X3 appear in every chapter.
- Economics index terms: each chapter carries JEL classification codes (American Economic Association), and every 220 concepts and terms carry a representative JEL code, which is included in the ontology package as `dct:subject`. Wikidata links include only those confirmed with `src/build/link_external.py`.
- Building concept: **The Market** — producer (01–06), consumer (07–12), market (13–16), general equilibrium (17–21), and welfare and information (22–25) zones, zone review r1–r5, the math appendix (26, 27), and the rooftop live-action practice range.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Rebuild

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Put the received covers at `src/build/covers/cover_{key}.webp` (1600×900) and rebuild, and the covers and table-of-contents thumbnails will update.

## Rights

Copyright in the character names, settings, and artwork © Ahn Sangsun (M-Robo Inc.). All rights reserved. Unauthorized copying, modification, distribution, or commercial use is prohibited.
Educational structure reference: ahnboat_lab_explainer, Ahn Sangsun (M-Robo Inc.), CC BY-NC 4.0 International. This notice does not grant any separate license to use the characters.
The chapter order of Volume 2 (version 2) follows the 3rd edition of Hal R. Varian's Microeconomic Analysis, but it does not reproduce or substitute for that book's text, problems, or proofs.

---

<a id="zh"></a>

# 微观经济学研究室——通过提问、实验与计算来确认的微观经济学

> 在拥有的条件（约束）内，怎样的选择最能实现想要的目标（目的）？这些选择相遇时，价格会停在哪里？

本系列将作者的讲义笔记《微观经济学研究室 版本1_强化版》CH0~CH07重新制作为面向非专业读者的**研究室解说页面**。形式与[数据科学家的贝叶斯统计学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)相同。由博士、助手（Haru）、果蝇研究员、算盘宝主持，实习生1西娅、实习生2茉雅负责对决开始与判定及实验整理，尚未公开的家人X1、X2、X3在旁听席提问。

- **直接查看：** https://adminmrobo.github.io/micro_economics/index.zh.html
- 撰文 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。通过译文版地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 查看建筑 — C&C 市场塔（3D）

研究室方面的首屏是虚构经济研究院 **C&C（Choice & Constraint）** 的市场塔。一个区域即一间研究室，一间研究室即一层。楼层平面图中的房间即该处的各个环节（服务台 = 三行摘要、环节 ①②③、指挥室 = 仪表盘、对决厅、整理台、资料室）。

| 层 | 研究室 | 页 |
|---|---|---|
| R | 屋顶实战练习场 | 工厂、商店、保险公司、交易所模拟器 |
| 9F | 期末检查休息室 | 期末总结与测验（CH04~CH07） |
| 8F | 信息·合同中心 | CH07 信息经济学 |
| 7F | 公共政策·税收研究室 | CH06 福利与公共经济 |
| 6F | 市场清算所 · 资产运用室 | CH05 一般均衡与资产市场 |
| 5F | 战略·谈判中心 | CH04 博弈与寡头 |
| 4M | 期中复习休息室 | 期中总结与测验（CH0~CH03） |
| 4F | 定价策略室 | CH03 市场理论 |
| 3F | 生产·成本本部 | CH02 生产者理论 |
| 2F | 消费者行为研究室 | CH01 消费者理论 |
| 1F | 模型设计室 | CH0 经济模型与数学思维 |
| L | 大厅 · 服务台 | 目录 · 查看建筑（tower.html） |

3D 用 three.js（jsdelivr CDN）绘制。加载失败时，仅靠右侧指示牌也能直接移动。

## 构成

| 页 | 环节 ①②③ | 对决（结果） |
|---|---|---|
| [CH0](00_economic_models.zh.html) 经济模型与数学思维 | 固定与解释 · 效率与公平 · 约束与最优化 | 要回本就坚持到底？（果蝇） |
| [CH01](01_consumer_choice.zh.html) 消费者理论 | 预算与偏好 · 最优选择与需求 · 价格变化与福利 | 五五分 vs 偏好定制购物篮（果蝇） |
| [CH02](02_producer_choice.zh.html) 生产者理论 | 生产函数 · 成本最小化 · 供给与停工 | 五五分 vs 最低成本配比（果蝇） |
| [CH03](03_market_power.zh.html) 市场理论 | 边际收益与利润 · 无谓损失与管制 · 价格歧视 | 销售额顶峰 vs 利润顶峰（果蝇） |
| [期中整理](03m_midterm_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [CH04](04_game_theory.zh.html) 博弈与寡头 | 纳什均衡 · 古诺寡头 · 重复与合作 | δ = 0.4 的合作 vs 背离（算盘宝） |
| [CH05](05_general_equilibrium.zh.html) 一般均衡与资产市场 | 交换与均衡 · 时间与利率 · 分散风险 | 五五混合 vs 集中（算盘宝） |
| [CH06](06_welfare_policy.zh.html) 福利与公共经济 | 总剩余 · 税负归宿 · 外部性与庇古税 | 预测税负（果蝇） |
| [CH07](07_information.zh.html) 信息经济学 | 信息的价值 · 逆向选择与信号 · 绩效工资 | 要买预报吗（条件） |
| [期末整理](07f_final_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [实战练习场](practice/index.zh.html) | 工厂 · 商店 · 保险公司 · 交易所 | — |

各章页面：3D 建筑 → 封面 → 主视觉 → 三行摘要 → 研究室成员 → 为什么是这个主题 → 环节 ①②③（带走的一件事 · 为什么用这个方法 · 助手会问的公式 · 日常/经济学比喻 · 对话 · 实验 · 解答与局限 · 工作技巧 · 测验 2）→ 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

## 准确性与审计

- 已修正 20 处含义不清或有误的原始资料术语。清单与依据见 [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（审计报告）以及各页页脚的“与原始资料不同之处”。
- 所有示例值均已重新计算，实验数据是虚构单位的说明用模型。CH05 仅供教育用途，不构成投资建议。
- 图像说明 20 张（封面 12 · 对决场景 8）以 16 位 RPG 像素艺术、白天研究室为基准，并已通过提示词审计（P1~P14）。

## 文件

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 第2卷 —— Varian《Microeconomic Analysis》讲义笔记（27章）

- **直接查看：** https://adminmrobo.github.io/micro_economics/v2/
- 这是作者以 Hal R. Varian《Microeconomic Analysis》进行授课的讲义笔记。笔记于2005、2008、2011年三次更新，实际授课使用于2014、2015年。
- 每章：3步说明 → **用图形重新验证公式推导**（每步1个，共81个）→ 对决 → **复习用动态仪表盘**（章末）→ **Python 代码生成 AI 提示词 3个**。
- 博士、助手（Haru）、果蝇研究员、算盘宝，以及实习生1西娅、实习生2茉雅，旁听席的 X1、X2、X3 在每一章出场。
- 经济学索引词：每章标注 JEL 分类代码（美国经济学会），每 220 个概念·术语标注一个代表性 JEL 代码，并以 `dct:subject` 收入本体包。维基数据链接仅收录经 `src/build/link_external.py` 确认的项目。
- 建筑概念：**The Market（更马克特）**——生产者（01~06）、消费者（07~12）、市场（13~16）、一般均衡（17~21）、福利·信息（22~25）区域与区域检查 r1~r5、数学附录（26·27）、屋顶实战练习场。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## 重新构建

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

收到的封面放入 `src/build/covers/cover_{键}.webp`（1600×900）后重新构建，封面与目录缩略图即会更新。

## 版权

角色名称、设定与图像 © 安相善（M-Robo 公司）。保留所有权利。禁止未经许可的复制、修改、传播与商业使用。
教育结构参考：ahnboat_lab_explainer，安相善（M-Robo 公司），署名-非商业 4.0 国际。本声明不向角色授予额外使用权。
第2卷（版本2）的章节编排遵循 Hal R. Varian《Microeconomic Analysis》第3版，但不搬运或替代该书的正文、习题与证明。

---

<a id="ja"></a>

# Bibōgaku kenkyūshitsu — shitsumon shi, jikken shi, keisan de kakunin suru bibōgaku

> Motteiru mono (seiyaku) no naka de, hoshii mono (mokuteki) o mottomo yoku kanaeru sentaku wa nani de, sono sentaku ga atsumaru to kakaku wa doko de tomaru no ka?

著者の講義ノート「ミクロ経済学研究室 バージョン1_強化版」CH0〜CH07を**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。形式は[データサイエンティストのためのベイズ統計学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)と同じです。博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットが進行し、インターン1のシア・インターン2のモアが対決の開始・判定と実験の整理を、まだ公開されていない家族X1・X2・X3が傍聴席で質問を担当します。

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/index.ja.html
- 文 · 安相宣（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — C&Cマーケットタワー（3D）

章の最初の画面は架空の経済研究院 **C&C（Choice & Constraint）** のマーケットタワーです。章一つが研究室一つ、研究室一つが一つの階です。階の平面図の部屋がそのページの段階（案内デスク＝3行要約、段階①②③、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）になります。

| 階 | 研究室 | ページ |
|---|---|---|
| R | 屋上の実戦練習場 | 工場・店・保険会社・取引所のシミュレーター |
| 9F | 期末点検ラウンジ | 期末の要約整理とクイズ（CH04〜CH07） |
| 8F | 情報・契約センター | CH07 情報経済学 |
| 7F | 公共政策・税制研究室 | CH06 厚生と公共経済 |
| 6F | 市場清算所・資産運用室 | CH05 一般均衡と資産市場 |
| 5F | 戦略・交渉センター | CH04 ゲームと寡占 |
| 4M | 中間点検ラウンジ | 中間の要約整理とクイズ（CH0〜CH03） |
| 4F | 価格戦略室 | CH03 市場理論 |
| 3F | 生産・原価本部 | CH02 生産者理論 |
| 2F | 消費者行動研究室 | CH01 消費者理論 |
| 1F | モデル設計室 | CH0 経済モデルと数学的思考 |
| L | ロビー · 案内デスク | 目次 · 建物を見る（tower.html） |

3DはThree.js（jsdelivr CDN）で描きます。読み込めない場合も右の案内板だけでそのまま移動できます。

## 構成

| ページ | 段階 ①②③ | 対決（結果） |
|---|---|---|
| [CH0](00_economic_models.ja.html) 経済モデルと数学的思考 | 固定と説明 · 効率と公平 · 制約と最適化 | 元を取るなら最後まで？（ショウジョウバエ） |
| [CH01](01_consumer_choice.ja.html) 消費者理論 | 予算と選好 · 最適選択と需要 · 価格変化と厚生 | 半々 vs 好み合わせの買い物かご（ショウジョウバエ） |
| [CH02](02_producer_choice.ja.html) 生産者理論 | 生産関数 · 費用最小化 · 供給と操業停止 | 半々 vs 最小費用の配合（ショウジョウバエ） |
| [CH03](03_market_power.ja.html) 市場理論 | 限界収入と利潤 · 死重損失と規制 · 価格差別 | 売上の頂点 vs 利潤の頂点（ショウジョウバエ） |
| [中間整理](03m_midterm_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [CH04](04_game_theory.ja.html) ゲームと寡占 | ナッシュ均衡 · クールノー寡占 · 反復と協調 | δ = 0.4の協調 vs 逸脱（アバボット） |
| [CH05](05_general_equilibrium.ja.html) 一般均衡と資産市場 | 交換と均衡 · 時間と利子率 · リスクの分散 | 半々に混ぜる vs 集中（アバボット） |
| [CH06](06_welfare_policy.ja.html) 厚生と公共経済 | 総余剰 · 税の帰着 · 外部性とピグー税 | 税負担の予測（ショウジョウバエ） |
| [CH07](07_information.ja.html) 情報経済学 | 情報の価値 · 逆選択とシグナリング · 成果報酬 | 予報を買うか（条件付き） |
| [期末整理](07f_final_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [実戦練習場](practice/index.ja.html) | 工場 · 店 · 保険会社 · 取引所 | — |

各章のページ：3D建物 → 表紙 → ヒーロー → 3行要約 → 研究室の家族 → なぜこのテーマか → 段階①②③（持ち帰る一つ · なぜこの方法 · 助手が聞く数式 · 日常・経済学のたとえ · 会話 · 実験 · 解き方と限界 · 業務のコツ · クイズ2） → 一目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

## 正確性と監査

- 意味が不明確または誤っていた原資料の用語20件を正しました。一覧と根拠は [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（監査報告書）と各ページのフッター「原資料と違えて書いた箇所」にあります。
- すべての例示値は再計算しており、実験データは架空単位の説明用モデルです。CH05は教育用であり、投資助言ではありません。
- 絵の指示文20枚（表紙12 · 対決場面8）は16ビットRPGのドット絵・昼の研究室を基準にしており、プロンプト監査（P1〜P14）を通過しています。

## ファイル

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2巻 — Varian『Microeconomic Analysis』講義ノート（27章）

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/v2/
- 著者がHal R. Varian『Microeconomic Analysis』で行った講義の講義ノートです。ノートは2005・2008・2011年に三度更新し、実際の講義では2014・2015年に使用しました。
- 章ごと：3段階の説明 → **数式の解きを図で再検証**（段階ごとに1つ、計81個） → 対決 → **復習用の動的ダッシュボード**（章末） → **Pythonコードを生成するAIプロンプト3つ**。
- 博士・助手（ハル）・ショウジョウバエ研究員・アバボットと、インターン1のシア・インターン2のモア、傍聴席のX1・X2・X3がすべての章に登場します。
- 経済学の索引語：章ごとにJEL分類コード（米国経済学会）を付け、概念・用語220ごとに代表のJELコードを付けました。オントロジー・パッケージには `dct:subject` として入ります。ウィキデータとの連携は `src/build/link_external.py` で確認したものだけを載せています。
- 建物のコンセプト：**The Market（ザ・マーケット）** — 生産者（01〜06）・消費者（07〜12）・市場（13〜16）・一般均衡（17〜21）・厚生と情報（22〜25）のエリアと、エリア点検 r1〜r5、数学付録（26・27）、屋上の実戦練習場。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## もう一度ビルドする

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

受け取った表紙は `src/build/covers/cover_{キー}.webp`（1600×900）として入れ、もう一度ビルドすると表紙と目次のサムネイルが変わります。

## 権利

キャラクターの名前・設定・絵 © 安相宣（(株)M-Robo）。すべての権利を保有。無断での複製・改変・配布・商業利用は禁止です。
教育構成の参考：ahnboat_lab_explainer、安相宣（(株)M-Robo）、CC BY-NC 4.0 国際。この表示はキャラクターに別途の利用権を与えるものではありません。
2巻（バージョン2）の章の並びは Hal R. Varian『Microeconomic Analysis』第3版に従いますが、その本の本文・問題・証明を写したり代わりにしたりするものではありません。

---

<a id="uz"></a>

# Mikroiqtisodiyot tadqiqot xonasi — savol bering, tajriba qiling, hisob-kitob bilan tekshiring

> Bizda bor narsa (cheklov) doirasida xohlaganimizga (maqsad) eng yaxshi erishadigan tanlov qanday va bu tanlovlar uchrashganda narx qayerda to'xtaydi?

Muallifning «Mikroiqtisodiyot tadqiqot xonasi versiya1_kuchaytirilgan» ma’ruza konspekti CH0–CH07 **iqtisodiy bo‘lmagan o‘quvchilar uchun tadqiqot xonasi sharhi** sifatida qayta yaratilgan seriya. Shakli [Data scientistlar uchun Bayes statistikasi](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/) bilan bir xil. Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot boshqaradi; stajyor 1 Sia va stajyor 2 Moa bellashuvni boshlash va hukm, tajriba xulosasini olib boradi, hali ochilmagan oila a’zolari X1·X2·X3 tomoshabin o‘rindig‘idan savol beradi.

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/index.uz.html
- Muallif — Ahn Sangsun ((Ltd.) M-Robo rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko‘riladi.

- Tanlash: ekranning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avto-o‘tish: koreyscha sahifaga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi versiyaga o‘tiladi. Tarjima manzili bilan kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni ko‘rish — C&C Market Tower (3D)

Bobdagi birinchi ekran tasavvuriy iqtisodiy tadqiqot instituti **C&C (Choice & Constraint)**ning bozor minorasi. Bir bob — bir tadqiqot xonasi, bir tadqiqot xonasi — bir qavat. Qavat rejasidagi xona o‘sha bosqich (qabulxona = 3 qatorli xulosa, bosqichlar ①②③, boshqaruv xonasi = boshqaruv paneli, bellashuv zali, xulosa stoli, ma’lumotlar xonasi).

| qavat | tadqiqot xonasi | bet |
|---|---|---|
| R | Tomdagi amaliy mashg‘ulot maydoni | Zavod · do‘kon · sug‘urta kompaniyasi · birja simulyatori |
| 9F | Yakuniy nazorat lounji | Yakuniy xulosa va test (CH04–CH07) |
| 8F | Axborot va shartnoma markazi | CH07 Axborot iqtisodiyoti |
| 7F | Davlat siyosati va soliq tadqiqoti xonasi | CH06 Farovonlik va jamoat iqtisodiyoti |
| 6F | Bozor kliring markazi · aktivlar boshqarmasi | CH05 Umumiy muvozanat va aktivlar bozori |
| 5F | Strategiya va muzokara markazi | CH04 O‘yinlar va oligopoliya |
| 4M | Oraliq nazorat lounji | Oraliq xulosa va test (CH0–CH03) |
| 4F | Narx strategiyasi xonasi | CH03 Bozor nazariyasi |
| 3F | Ishlab chiqarish va xarajat boshqarmasi | CH02 Ishlab chiqaruvchi nazariyasi |
| 2F | Iste’molchi xatti-harakati tadqiqot xonasi | CH01 Iste’molchi nazariyasi |
| 1F | Model loyihalash xonasi | CH0 Iqtisodiy modellar va matematik fikrlash |
| L | Lobbi · qabulxona | Mundarija · binoni ko‘rish (tower.html) |

3D three.js (jsdelivr CDN) orqali chiziladi. Yuklanmasa, o‘ngdagi yo‘nalish taxtasi bilan shu tarzda harakatlanish mumkin.

## Tuzilma

| bet | Bosqichlar ①②③ | Bellashuv (natija) |
|---|---|---|
| [CH0](00_economic_models.uz.html) Iqtisodiy modellar va matematik fikrlash | Qotirish va tushuntirish · samaradorlik va adolat · cheklov va optimallashtirish | Sarmoyani qaytarib olish uchun oxirigacha? (meva pashshasi) |
| [CH01](01_consumer_choice.uz.html) Iste’molchi nazariyasi | Byudjet va afzallik · optimal tanlov va talab · narx o‘zgarishi va farovonlik | Yarim-yarim va afzallikka mos savat (meva pashshasi) |
| [CH02](02_producer_choice.uz.html) Ishlab chiqaruvchi nazariyasi | Ishlab chiqarish funksiyasi · xarajatni minimallashtirish · taklif va faoliyatni to‘xtatish | Yarim-yarim va eng kam xarajatli aralashma (meva pashshasi) |
| [CH03](03_market_power.uz.html) Bozor nazariyasi | Chegaraviy tushum va foyda · sof yo‘qotish va tartibga solish · narx diskriminatsiyasi | Savdo cho‘qqisi va foyda cho‘qqisi (meva pashshasi) |
| [Oraliq xulosa](03m_midterm_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [CH04](04_game_theory.uz.html) O‘yinlar va oligopoliya | Nash muvozanati · Kurno oligopoliyasi · takrorlanish va hamkorlik | δ = 0,4 da hamkorlik va og‘ish (AbaBot) |
| [CH05](05_general_equilibrium.uz.html) Umumiy muvozanat va aktivlar bozori | Ayirboshlash va muvozanat · vaqt va foiz stavkasi · xavfni taqsimlash | Yarim-yarim aralashtirish yoki bir joyga to‘plash (AbaBot) |
| [CH06](06_welfare_policy.uz.html) Farovonlik va davlat iqtisodiyoti | Jami ortiqcha · soliq yuki · tashqi ta’sir va Pigu solig‘i | Soliq yukini oldindan hisoblash (meva pashshasi) |
| [CH07](07_information.uz.html) Axborot iqtisodiyoti | Axborotning qiymati · salbiy tanlov va signal · mukofot tizimi | Prognozni sotib olaymi (shartli) |
| [Yakuniy xulosa](07f_final_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [Amaliy mashg‘ulot maydoni](practice/index.uz.html) | Zavod · do‘kon · sug‘urta kompaniyasi · birja | — |

Har bir bob sahifasi: 3D bino → muqova → kirish → 3 qatorli xulosa → tadqiqot xonasi a’zolari → nega bu mavzu → bosqichlar ①②③ (bir asosiy narsa · nega bu usul · yordamchi so‘raydigan formula · kundalik/iqtisodiy o‘xshatish · suhbat · tajriba · yechim va cheklov · ish uchun maslahat · 2 ta test) → bir qarashda boshqaruv paneli → bellashuv → xulosa → yakun → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

## Aniqlik va audit

- Manba atamalaridan noaniq yoki noto‘g‘ri bo‘lgan 20 ta atama tuzatildi. Ro‘yxat va asoslari [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit hisoboti) va har bir sahifa pastidagi «manbadan farqli yozilgan joylar» bo‘limida.
- Barcha misol qiymatlar qayta hisoblandi; tajriba ma’lumotlari — tasavvuriy birlik uchun tushuntirish modeli. CH05 o‘quv maqsadida, investitsiya bo‘yicha maslahat emas.
- Rasm ko‘rsatmalari 20 ta (muqova 12 · bellashuv sahnasi 8) 16-bit RPG piksel-art va kunduzgi tadqiqot xonasi uslubida, prompt audit (P1–P14) dan o‘tgan.

## Fayllar

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2-kitob — Varian «Microeconomic Analysis» ma’ruza konspekti (27 bob)

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/v2/
- Muallif Hal R. Varian «Microeconomic Analysis» bo‘yicha olib borgan dars konspekti. Konspekt 2005, 2008 va 2011 yillarda uch marta yangilangan, haqiqiy darslarda 2014 va 2015 yillarda foydalanilgan.
- Har bobda: 3 bosqichli tushuntirish → **formula yechimini grafikda qayta tekshirish** (har bosqichda 1 ta, jami 81 ta) → bellashuv → **takrorlash uchun dinamik boshqaruv paneli** (bob oxirida) → **Python kod yaratuvchi AI uchun 3 ta prompt**.
- Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi, AbaBot, stajyor 1 Sia va stajyor 2 Moa, tomoshabin o‘rindig‘idagi X1·X2·X3 har bobda ishtirok etadi.
- Iqtisodiy atamalar indeksi: har bobda JEL tasnif kodi (AQSh iqtisodiyot assotsiatsiyasi), har 220 ta tushuncha/atamaga bitta vakillik JEL kodi berilgan va ontologiya to‘plamida `dct:subject` sifatida kiradi. Wikidata bog‘lanishlari faqat `src/build/link_external.py` bilan tekshirilganlari kiritilgan.
- Bino konsepsiyasi: **The Market (Bozor)** — ishlab chiqaruvchi (01–06), iste’molchi (07–12), bozor (13–16), umumiy muvozanat (17–21), farovonlik va axborot (22–25) hududlari, hudud nazorati r1–r5, matematik ilova (26·27) va tomdagi amaliy mashg‘ulot maydoni.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Qayta yig‘ish

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Olingan muqova `src/build/covers/cover_{kalit}.webp` (1600×900) ko‘rinishida joylansa va qayta yig‘ilsa, muqova va mundarija miniatyuralari almashadi.

## Huquqlar

Personajlar nomi, sozlamalari va rasmlar © Ahn Sangsun ((Ltd.) M-Robo). Barcha huquqlar himoyalangan. Ruxsatsiz nusxalash, o‘zgartirish, tarqatish va tijorat maqsadida foydalanish taqiqlanadi.
Ta’lim tuzilmasi uchun manba: ahnboat_lab_explainer, Ahn Sangsun ((Ltd.) M-Robo), Attribution-NonCommercial 4.0 International. Bu eslatma personajlarga alohida foydalanish huquqi bermaydi.
2-kitob (versiya 2) boblar tartibi Hal R. Varian «Microeconomic Analysis» 3-nashrini kuzatadi, lekin o‘sha kitobning matnini, mashqlarini yoki isbotlarini ko‘chirmaydi va almashtirmaydi.

---

<a id="ru"></a>

# Лаборатория микроэкономики — микроэкономика, которую проверяют вопросами, экспериментами и расчётами

> Какой выбор лучше всего достигает цели (желаемого) в рамках имеющегося (ограничений), и где останавливается цена, когда такие выборы встречаются?

Это серия **страниц-разборов для читателей без экономического образования**, переработанных из лекционных конспектов автора «Лаборатория микроэкономики, версия 1 (расширенная)», главы CH0–CH07. Формат совпадает с [Байесовской статистикой для data scientist](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; стажёры 1 Сия и 2 Моа объявляют начало поединка и вердикт, а члены семьи X1, X2, X3, которые ещё не раскрыты, задают вопросы из зала.

- **Открыть:** https://adminmrobo.github.io/micro_economics/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню вверху страницы — окно выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` — и страница откроется сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Смотреть здание — Торговая башня C&C (3D)

Первый экран раздела — Торговая башня вымышленного экономического института **C&C (Choice & Constraint)**. Одна глава — одна лаборатория, одна лаборатория — один этаж. Комнаты на плане этажа — это этапы страницы (стойка справки = сводка в 3 строки, этапы ①②③, пункт управления = дашборд, зал поединка, стол итогов, читальный зал).

| Этаж | Лаборатория | Страница |
|---|---|---|
| R | Крыша: тренировочный полигон | Симулятор фабрики, магазина, страховой компании и биржи |
| 9F | Комната итогового повторения | Итоговое резюме и квиз (CH04–CH07) |
| 8F | Центр информации и контрактов | CH07 Экономика информации |
| 7F | Лаборатория государственной политики и налогов | CH06 Благосостояние и государственные экономики |
| 6F | Рыночный клиринговый центр · управление активами | CH05 Общее равновесие и рынки активов |
| 5F | Центр стратегии и переговоров | CH04 Игры и олигополия |
| 4M | Лаунж для промежуточного контроля | Промежуточное резюме и квиз (CH0–CH03) |
| 4F | Ценовая стратегия | CH03 Теория рынка |
| 3F | Блок производства и издержек | CH02 Теория производителя |
| 2F | Лаборатория поведения потребителей | CH01 Теория потребителя |
| 1F | Лаборатория моделирования | CH0 Экономические модели и математическое мышление |
| L | Холл · стойка справки | Оглавление · смотреть здание (tower.html) |

3D рисуется с помощью three.js (CDN jsdelivr). Если не загрузилось, можно перемещаться только по указателям справа.

## Состав

| Страница | Этапы ①②③ | Поединок (результат) |
|---|---|---|
| [CH0](00_economic_models.ru.html) Экономические модели и математическое мышление | Фиксация и объяснение · эффективность и справедливость · ограничения и оптимизация | Надо ли ждать до конца, чтобы окупить? (дрозофила) |
| [CH01](01_consumer_choice.ru.html) Теория потребителя | Бюджет и предпочтения · оптимальный выбор и спрос · изменение цены и благосостояние | Пополам против корзины по предпочтениям (дрозофила) |
| [CH02](02_producer_choice.ru.html) Теория производителя | Производственная функция · минимизация издержек · предложение и остановка производства | Пополам против смеси с минимальными издержками (дрозофила) |
| [CH03](03_market_power.ru.html) Теория рынка | Предельный доход и прибыль · чистые потери и регулирование · ценовая дискриминация | Вершина выручки против вершины прибыли (дрозофила) |
| [Промежуточный обзор](03m_midterm_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [CH04](04_game_theory.ru.html) Игры и олигополия | Равновесие Нэша · олигополия Курно · повторение и сотрудничество | Сотрудничество против отклонения при δ = 0.4 (АбаБот) |
| [CH05](05_general_equilibrium.ru.html) Общее равновесие и рынки активов | Обмен и равновесие · время и процентная ставка · разделение риска | Смешать пополам против концентрации (АбаБот) |
| [CH06](06_welfare_policy.ru.html) Благосостояние и государственный сектор | Совокупный излишек · налоговое бремя · экстерналии и пигувианский налог | Прогноз налогового бремени (дрозофила) |
| [CH07](07_information.ru.html) Экономика информации | Ценность информации · неблагоприятный отбор и сигналы · вознаграждение за результат | Покупать ли прогноз (условно) |
| [Итоговый обзор](07f_final_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [Тренировочный полигон](practice/index.ru.html) | Фабрика · магазин · страховая · биржа | — |

Страница каждой главы: 3D-здание → обложка → герой → сводка в 3 строки → члены лаборатории → почему эта тема → этапы ①②③ (одно, что стоит унести · почему этот метод · формулы, о которых спрашивает ассистент · бытовые и экономические аналогии · диалог · эксперимент · разбор и ограничения · рабочие советы · 2 вопроса викторины) → дашборд «на одном экране» → поединок → итоги → outro → индекс знаний → пакет онтологии и библиографии → подвал.

## Точность и аудит

- Исправлено 20 терминов первоисточника, которые были непонятны или неверны. Список и обоснования — в [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (отчёт аудита) и в разделе «Где мы писали иначе, чем в первоисточнике» в подвале каждой страницы.
- Все примерные значения пересчитаны заново; экспериментальные данные — это объяснительные модели вымышленных единиц. CH05 — учебный материал, не инвестиционная консультация.
- 20 изображений-инструкций (обложки 12 · сцены поединка 8) выполнены в стиле 16-битного RPG-пиксель-арта и дневной лаборатории; пройден аудит промптов (P1–P14).

## Файлы

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Том 2 — Конспект лекций по «Microeconomic Analysis» Хэла Р. Вэриана (27 глав)

- **Открыть:** https://adminmrobo.github.io/micro_economics/v2/
- Конспекты курса, который автор вёл по «Microeconomic Analysis» Хэла Р. Вэриана. Конспект обновлялся три раза — в 2005, 2008 и 2011 годах; на реальных занятиях использовался в 2014 и 2015 годах.
- В каждой главе: объяснение в 3 шага → **проверка решения формулы графиком** (по одному на шаг, всего 81) → поединок → **динамический дашборд для повторения** (в конце главы) → **3 промпта для генеративного ИИ, пишущего код на Python**.
- Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот, стажёры 1 Сия и 2 Моа, а также X1, X2, X3 в зале присутствуют в каждой главе.
- Ключевые слова экономики: в каждой главе есть код классификации JEL (Американская экономическая ассоциация); к каждым 220 понятиям и терминам прикреплён основной код JEL, который попадает в пакет онтологии как `dct:subject`. Связи с Викиданными включаем только после проверки через `src/build/link_external.py`.
- Концепция здания: **The Market** — зоны производителей (01–06), потребителей (07–12), рынка (13–16), общего равновесия (17–21), благосостояния и информации (22–25), зоны проверки r1–r5, математическое приложение (26, 27) и тренировочный полигон на крыше.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Пересборка

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Полученные обложки кладутся в `src/build/covers/cover_{ключ}.webp` (1600×900); после пересборки обновятся обложки и миниатюры оглавления.

## Права

Имена персонажей, сюжет и иллюстрации © Ан Сансон (M-Robo). Все права защищены. Запрещены несанкционированное копирование, изменение, распространение и коммерческое использование.
Ссылка на учебный материал: ahnboat_lab_explainer, Ан Сансон (M-Robo), лицензия CC BY-NC 4.0. Эта заметка не предоставляет отдельного права на использование персонажей.
Порядок глав во втором томе (версия 2) следует третьему изданию «Microeconomic Analysis» Хэла Р. Вэриана, но не переносит и не заменяет текст, задачи или доказательства этой книги.

---

<a id="vi"></a>

# Phòng thí nghiệm Kinh tế vi mô — Kinh tế vi mô qua đặt câu hỏi, làm thí nghiệm và kiểm chứng bằng tính toán

> Trong những gì có (ràng buộc), lựa chọn nào đạt được điều mong muốn (mục tiêu) tốt nhất, và khi các lựa chọn đó gặp nhau, giá dừng lại ở đâu?

Đây là loạt bài giải thích phòng thí nghiệm **cho độc giả không chuyên**, làm lại từ giáo trình của tác giả 「Phòng thí nghiệm kinh tế vi mô, bản 1_bản nâng cao」 CH0~CH07. Hình thức giống [Thống kê Bayes cho nhà khoa học dữ liệu](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; thực tập sinh 1 Sia và thực tập sinh 2 Moa lo phần mở đầu đối đầu, tuyên bố kết quả và tổng kết thí nghiệm; những thành viên X1, X2, X3 chưa công bố đảm nhận câu hỏi từ khán đài.

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu tượng 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn vào bằng địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Tháp chợ C&C (3D)

Màn hình đầu tiên của phần chợ là Tháp chợ của viện nghiên cứu kinh tế hư cấu **C&C (Choice & Constraint)**. Mỗi chợ là một phòng thí nghiệm, mỗi phòng thí nghiệm là một tầng. Các phòng trong mặt bằng tầng chính là các bước của trang đó (bàn hướng dẫn = tóm tắt 3 dòng, bước ①②③, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, thư viện).

| tầng | phòng thí nghiệm | trang |
|---|---|---|
| R | Sân thực hành trên sân thượng | Trình mô phỏng nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch |
| 9F | Sảnh kiểm tra cuối kỳ | Tổng kết và câu hỏi trắc nghiệm cuối kỳ (CH04~CH07) |
| 8F | Trung tâm thông tin·hợp đồng | CH07 Kinh tế học thông tin |
| 7F | Phòng nghiên cứu chính sách công·thuế | CH06 Phúc lợi và kinh tế công cộng |
| 6F | Trung tâm thanh toán thị trường · Phòng quản lý tài sản | CH05 Cân bằng tổng quát và thị trường tài sản |
| 5F | Trung tâm chiến lược·đàm phán | CH04 Trò chơi và độc quyền nhóm |
| 4M | Phòng nghỉ kiểm tra giữa kỳ | Tổng kết và câu hỏi trắc nghiệm giữa kỳ (CH0~CH03) |
| 4F | Pricing Strategy Office | CH03 Lý thuyết thị trường |
| 3F | Trụ sở sản xuất·chi phí | CH02 Lý thuyết sản xuất |
| 2F | Phòng nghiên cứu hành vi tiêu dùng | CH01 Lý thuyết người tiêu dùng |
| 1F | Phòng thiết kế mô hình | CH0 Mô hình kinh tế và tư duy toán học |
| L | Sảnh · bàn hướng dẫn | Mục lục · xem tòa nhà (tower.html) |

3D được vẽ bằng three.js (jsdelivr CDN). Nếu không tải được, bạn vẫn có thể di chuyển chỉ bằng bảng hướng dẫn bên phải.

## Cấu trúc

| trang | Bước ①②③ | Đối đầu (kết quả) |
|---|---|---|
| [CH0](00_economic_models.vi.html) Mô hình kinh tế và tư duy toán học | Cố định và giải thích · hiệu quả và công bằng · ràng buộc và tối ưu hóa | Muốn gỡ vốn thì phải chơi đến cùng? (Ruồi giấm) |
| [CH01](01_consumer_choice.vi.html) Lý thuyết người tiêu dùng | Ngân sách và sở thích · lựa chọn tối ưu và cầu · thay đổi giá và phúc lợi | Giỏ hàng chia đôi vs giỏ hàng theo sở thích (Ruồi giấm) |
| [CH02](02_producer_choice.vi.html) Lý thuyết người sản xuất | Hàm sản xuất · tối thiểu hóa chi phí · cung và ngừng hoạt động | Chia đôi vs phối trộn chi phí tối thiểu (Ruồi giấm) |
| [CH03](03_market_power.vi.html) Lý thuyết thị trường | Doanh thu biên và lợi nhuận · tổn thất vô ích và điều tiết · phân biệt giá | Đỉnh doanh thu vs đỉnh lợi nhuận (Ruồi giấm) |
| [Tổng kết giữa kỳ](03m_midterm_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [CH04](04_game_theory.vi.html) Trò chơi và độc quyền nhóm | Cân bằng Nash · độc quyền Cournot · lặp lại và hợp tác | Hợp tác vs đi lệch với δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.vi.html) Cân bằng tổng quát và thị trường tài sản | Trao đổi và cân bằng · thời gian và lãi suất · chia sẻ rủi ro | Trộn chia đôi vs tập trung (AbaBot) |
| [CH06](06_welfare_policy.vi.html) Phúc lợi và kinh tế công | Tổng thặng dư · đổ gánh thuế · ngoại部性 và thuế Pigou | Dự đoán gánh nặng thuế (Ruồi giấm) |
| [CH07](07_information.vi.html) Kinh tế học thông tin | Giá trị của thông tin · lựa chọn đối nghịch và tín hiệu · tiền thưởng theo kết quả | Có mua dự báo không (có điều kiện) |
| [Tổng kết cuối kỳ](07f_final_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [Sân thực hành](practice/index.vi.html) | Nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch | — |

Mỗi trang chương: tòa nhà 3D → bìa → phần mở đầu → tóm tắt 3 dòng → các thành viên phòng thí nghiệm → vì sao chủ đề này → bước ①②③ (điều cần mang về · vì sao dùng phương pháp này · công thức trợ lý hỏi · ví dụ đời thường/kinh tế · hội thoại · thí nghiệm · lời giải và giới hạn · mẹo nghiệp vụ · 2 câu trắc nghiệm) → bảng điều khiển tổng quan → đối đầu → tổng kết → kết thúc → chỉ mục tri thức → gói bản thể học·thư mục → chân trang.

## Độ chính xác và kiểm toán

- Đã sửa 20 thuật ngữ dữ liệu gốc mơ hồ hoặc sai. Danh sách và căn cứ nằm trong [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (báo cáo kiểm toán) và mục "Chỗ viết khác với dữ liệu gốc" ở chân trang từng trang.
- Tất cả giá trị ví dụ đã được tính lại; dữ liệu thí nghiệm là mô hình minh họa cho đơn vị hư cấu. CH05 mang tính giáo dục và không phải tư vấn đầu tư.
- 20 chỉ dẫn hình ảnh (12 bìa · 8 cảnh đối đầu) theo phong cách pixel art RPG 16-bit · phòng thí nghiệm ban ngày, đã vượt qua kiểm toán prompt (P1~P14).

## Tệp

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Tập 2 — Giáo trình Varian 『Microeconomic Analysis』 (27 chương)

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/v2/
- Đây là giáo trình của bài giảng do tác giả thực hiện theo 『Microeconomic Analysis』 của Hal R. Varian. Giáo trình được cập nhật ba lần vào 2005, 2008, 2011, và được dùng trong lớp học thực tế vào 2014, 2015.
- Mỗi chương: giải thích 3 bước → **kiểm chứng lời giải toán bằng đồ thị** (mỗi bước 1 hình, tổng 81 hình) → đối đầu → **bảng điều khiển động để ôn tập** (cuối chương) → **3 prompt AI sinh mã Python**.
- Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh 1 Sia, thực tập sinh 2 Moa và X1, X2, X3 ở khán đài xuất hiện trong mọi chương.
- Mã phân loại kinh tế: mỗi chương có mã phân loại JEL (Hiệp hội Kinh tế học Hoa Kỳ), mỗi 220 khái niệm·thuật ngữ được gắn một mã JEL tiêu biểu và đưa vào gói bản thể học dưới dạng `dct:subject`. Liên kết Wikidata chỉ đưa vào những liên kết đã được kiểm tra bằng `src/build/link_external.py`.
- Ý tưởng tòa nhà: **The Market (Chợ)** — khu sản xuất (01~06), tiêu dùng (07~12), thị trường (13~16), cân bằng tổng quát (17~21), phúc lợi·thông tin (22~25), các khu điểm kiểm tra r1~r5, phụ lục toán (26·27), và sân thực hành trên sân thượng.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Cách dựng lại

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Đặt ảnh bìa nhận được vào `src/build/covers/cover_{khóa}.webp` (1600×900) rồi dựng lại, bìa và ảnh thu nhỏ trong mục lục sẽ thay đổi.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và tranh © Ahn Sangsun (M-Robo). Bảo lưu mọi quyền. Cấm sao chép, sửa đổi, phân phối hoặc sử dụng thương mại khi chưa được phép.
Tham khảo cấu trúc giáo dục: ahnboat_lab_explainer, Ahn Sangsun (M-Robo), Ghi công–Phi thương mại 4.0 Quốc tế. Thông báo này không cấp quyền sử dụng riêng cho nhân vật.
Trình tự chương của tập 2 (phiên bản 2) theo ấn bản thứ 3 của Hal R. Varian 『Microeconomic Analysis』, nhưng không sao chép hay thay thế nội dung, bài tập hay chứng minh của cuốn sách đó.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bibōgaku kenkyūshitsu — shitsumon shi, jikken shi, keisan de kakunin suru bibōgaku

> Motteiru mono (seiyaku) no naka de, hoshii mono (mokuteki) o mottomo yoku kanaeru sentaku wa nani de, sono sentaku ga atsumaru to kakaku wa doko de tomaru no ka?

著者の講義ノート「ミクロ経済学研究室 バージョン1_強化版」CH0〜CH07を**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。形式は[データサイエンティストのためのベイズ統計学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)と同じです。博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットが進行し、インターン1のシア・インターン2のモアが対決の開始・判定と実験の整理を、まだ公開されていない家族X1・X2・X3が傍聴席で質問を担当します。

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/index.ja.html
- 文 · 安相宣（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — C&Cマーケットタワー（3D）

章の最初の画面は架空の経済研究院 **C&C（Choice & Constraint）** のマーケットタワーです。章一つが研究室一つ、研究室一つが一つの階です。階の平面図の部屋がそのページの段階（案内デスク＝3行要約、段階①②③、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）になります。

| 階 | 研究室 | ページ |
|---|---|---|
| R | 屋上の実戦練習場 | 工場・店・保険会社・取引所のシミュレーター |
| 9F | 期末点検ラウンジ | 期末の要約整理とクイズ（CH04〜CH07） |
| 8F | 情報・契約センター | CH07 情報経済学 |
| 7F | 公共政策・税制研究室 | CH06 厚生と公共経済 |
| 6F | 市場清算所・資産運用室 | CH05 一般均衡と資産市場 |
| 5F | 戦略・交渉センター | CH04 ゲームと寡占 |
| 4M | 中間点検ラウンジ | 中間の要約整理とクイズ（CH0〜CH03） |
| 4F | 価格戦略室 | CH03 市場理論 |
| 3F | 生産・原価本部 | CH02 生産者理論 |
| 2F | 消費者行動研究室 | CH01 消費者理論 |
| 1F | モデル設計室 | CH0 経済モデルと数学的思考 |
| L | ロビー · 案内デスク | 目次 · 建物を見る（tower.html） |

3DはThree.js（jsdelivr CDN）で描きます。読み込めない場合も右の案内板だけでそのまま移動できます。

## 構成

| ページ | 段階 ①②③ | 対決（結果） |
|---|---|---|
| [CH0](00_economic_models.ja.html) 経済モデルと数学的思考 | 固定と説明 · 効率と公平 · 制約と最適化 | 元を取るなら最後まで？（ショウジョウバエ） |
| [CH01](01_consumer_choice.ja.html) 消費者理論 | 予算と選好 · 最適選択と需要 · 価格変化と厚生 | 半々 vs 好み合わせの買い物かご（ショウジョウバエ） |
| [CH02](02_producer_choice.ja.html) 生産者理論 | 生産関数 · 費用最小化 · 供給と操業停止 | 半々 vs 最小費用の配合（ショウジョウバエ） |
| [CH03](03_market_power.ja.html) 市場理論 | 限界収入と利潤 · 死重損失と規制 · 価格差別 | 売上の頂点 vs 利潤の頂点（ショウジョウバエ） |
| [中間整理](03m_midterm_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [CH04](04_game_theory.ja.html) ゲームと寡占 | ナッシュ均衡 · クールノー寡占 · 反復と協調 | δ = 0.4の協調 vs 逸脱（アバボット） |
| [CH05](05_general_equilibrium.ja.html) 一般均衡と資産市場 | 交換と均衡 · 時間と利子率 · リスクの分散 | 半々に混ぜる vs 集中（アバボット） |
| [CH06](06_welfare_policy.ja.html) 厚生と公共経済 | 総余剰 · 税の帰着 · 外部性とピグー税 | 税負担の予測（ショウジョウバエ） |
| [CH07](07_information.ja.html) 情報経済学 | 情報の価値 · 逆選択とシグナリング · 成果報酬 | 予報を買うか（条件付き） |
| [期末整理](07f_final_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [実戦練習場](practice/index.ja.html) | 工場 · 店 · 保険会社 · 取引所 | — |

各章のページ：3D建物 → 表紙 → ヒーロー → 3行要約 → 研究室の家族 → なぜこのテーマか → 段階①②③（持ち帰る一つ · なぜこの方法 · 助手が聞く数式 · 日常・経済学のたとえ · 会話 · 実験 · 解き方と限界 · 業務のコツ · クイズ2） → 一目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

## 正確性と監査

- 意味が不明確または誤っていた原資料の用語20件を正しました。一覧と根拠は [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（監査報告書）と各ページのフッター「原資料と違えて書いた箇所」にあります。
- すべての例示値は再計算しており、実験データは架空単位の説明用モデルです。CH05は教育用であり、投資助言ではありません。
- 絵の指示文20枚（表紙12 · 対決場面8）は16ビットRPGのドット絵・昼の研究室を基準にしており、プロンプト監査（P1〜P14）を通過しています。

## ファイル

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2巻 — Varian『Microeconomic Analysis』講義ノート（27章）

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/v2/
- 著者がHal R. Varian『Microeconomic Analysis』で行った講義の講義ノートです。ノートは2005・2008・2011年に三度更新し、実際の講義では2014・2015年に使用しました。
- 章ごと：3段階の説明 → **数式の解きを図で再検証**（段階ごとに1つ、計81個） → 対決 → **復習用の動的ダッシュボード**（章末） → **Pythonコードを生成するAIプロンプト3つ**。
- 博士・助手（ハル）・ショウジョウバエ研究員・アバボットと、インターン1のシア・インターン2のモア、傍聴席のX1・X2・X3がすべての章に登場します。
- 経済学の索引語：章ごとにJEL分類コード（米国経済学会）を付け、概念・用語220ごとに代表のJELコードを付けました。オントロジー・パッケージには `dct:subject` として入ります。ウィキデータとの連携は `src/build/link_external.py` で確認したものだけを載せています。
- 建物のコンセプト：**The Market（ザ・マーケット）** — 生産者（01〜06）・消費者（07〜12）・市場（13〜16）・一般均衡（17〜21）・厚生と情報（22〜25）のエリアと、エリア点検 r1〜r5、数学付録（26・27）、屋上の実戦練習場。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## もう一度ビルドする

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

受け取った表紙は `src/build/covers/cover_{キー}.webp`（1600×900）として入れ、もう一度ビルドすると表紙と目次のサムネイルが変わります。

## 権利

キャラクターの名前・設定・絵 © 安相宣（(株)M-Robo）。すべての権利を保有。無断での複製・改変・配布・商業利用は禁止です。
教育構成の参考：ahnboat_lab_explainer、安相宣（(株)M-Robo）、CC BY-NC 4.0 国際。この表示はキャラクターに別途の利用権を与えるものではありません。
2巻（バージョン2）の章の並びは Hal R. Varian『Microeconomic Analysis』第3版に従いますが、その本の本文・問題・証明を写したり代わりにしたりするものではありません。

---

<a id="en"></a>

# Micro Economics Lab — Microeconomics you question, experiment, and verify with calculation

> Given what you have (constraints), which choice best achieves what you want (objectives), and where do those choices meet to stop the price?

This series rebuilds the author's lecture notes "Microeconomics Lab Version 1 (Enhanced)" CH0–CH07 as **lab commentary pages for non-specialist readers**. The format follows [Bayesian Statistics for Data Scientists](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead the way, while interns Sia and Moa handle the showdown start and verdicts plus lab wrap-ups, and the not-yet-revealed family members X1, X2, and X3 take questions from the gallery.

- **Go to the page:** https://adminmrobo.github.io/micro_economics/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you arrive through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the address to open that language directly.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## View the building — C&C Market Tower (3D)

The first screen on each chapter page is the market tower of the fictional economics institute **C&C (Choice & Constraint)**. One chapter is one lab, and one lab is one floor. The rooms on each floor's plan are the stages of that page: the lobby desk (three-line summary), stages ①②③, the control room (dashboard), the showdown hall, the wrap-up desk, and the archive.

| Floor | Lab | Page |
|---|---|---|
| R | Rooftop live-action practice range | Factory, shop, insurer, and exchange simulators |
| 9F | Final Review Lounge | Final summary and quiz (CH04–CH07) |
| 8F | Information & Contracts Center | CH07 Information Economics |
| 7F | Public policy & taxation lab | CH06 Welfare and Public Economics |
| 6F | Market Clearing & Assets Office | CH05 General Equilibrium and Asset Markets |
| 5F | Strategy & negotiation center | CH04 Games and oligopoly |
| 4M | Midterm Review Lounge | Midterm summary and quiz (CH0–CH03) |
| 4F | Pricing Strategy Lab | CH03 Market Theory |
| 3F | Production & cost headquarters | CH02 Producer theory |
| 2F | Consumer Behavior Lab | CH01 Consumer Theory |
| 1F | Model design studio | CH0 Economic models and mathematical thinking |
| L | Lobby · information desk | Table of contents · view the building (tower.html) |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still get around using the signboards on the right.

## Structure

| Page | Stages ①②③ | Showdown (result) |
|---|---|---|
| [CH0](00_economic_models.en.html) Economic Models and Mathematical Thinking | Fixing and explaining · efficiency and equity · constraints and optimization | Stay to the end to get your money's worth? (Fruit Fly) |
| [CH01](01_consumer_choice.en.html) Consumer Theory | Budget and preferences · optimal choice and demand · price changes and welfare | Fifty-fifty vs. a preference-tailored basket (Fruit Fly) |
| [CH02](02_producer_choice.en.html) Producer Theory | Production function · cost minimization · supply and shutdown | Fifty-fifty vs. least-cost mix (Fruit Fly) |
| [CH03](03_market_power.en.html) Market Theory | Marginal revenue and profit · deadweight loss and regulation · price discrimination | Revenue peak vs. profit peak (Fruit Fly) |
| [Midterm review](03m_midterm_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [CH04](04_game_theory.en.html) Games and Oligopoly | Nash equilibrium · Cournot oligopoly · repetition and cooperation | Cooperation vs. defection at δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.en.html) General Equilibrium and Asset Markets | Exchange and equilibrium · time and interest rates · splitting risk | Half-and-half mixing vs. concentration (AbaBot) |
| [CH06](06_welfare_policy.en.html) Welfare and Public Economics | Total surplus · tax incidence · externalities and Pigouvian tax | Forecasting the tax burden (Fruit Fly) |
| [CH07](07_information.en.html) Information Economics | Value of information · adverse selection and signaling · performance pay | Buy the forecast? (conditional) |
| [Final review](07f_final_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [Practice range](practice/index.en.html) | Factory · shop · insurer · exchange | — |

Each chapter page runs: 3D building → cover → hero → three-line summary → lab family → why this topic → stages ①②③ (one thing to take away · why this method · the formulas the Assistant asks about · everyday and economics analogies · dialogue · experiment · worked solution and limits · work tips · 2 quiz questions) → at-a-glance dashboard → showdown → wrap-up → outro → knowledge index → ontology and bibliography package → footer.

## Accuracy and audit

- We corrected 20 source terms whose meaning was unclear or wrong. The list and the basis are in [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit report) and under "Where we wrote differently from the source" in each page's footer.
- All example values were recalculated. The experimental data are explanatory models of fictional units. CH05 is for education and is not investment advice.
- The 20 image-generation briefs (12 cover, 8 showdown scenes) are based on 16-bit RPG pixel art in a daytime lab and passed prompt audit (P1–P14).

## Files

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Volume 2 — Lecture notes for Varian's Microeconomic Analysis (27 chapters)

- **Go to the page:** https://adminmrobo.github.io/micro_economics/v2/
- These are the lecture notes for the course the author taught using Hal R. Varian's Microeconomic Analysis. The notes were updated three times, in 2005, 2008, and 2011, and the course itself was taught in 2014 and 2015.
- Each chapter: three-stage explanation → **the formula solution re-verified with a graph** (one per stage, 81 in total) → showdown → **a dynamic review dashboard** (at the end of the chapter) → **three Python code-generation AI prompts**.
- Doctor, Assistant (Haru), Fruit Fly Researcher, AbaBot, interns Sia and Moa, and gallery members X1, X2, and X3 appear in every chapter.
- Economics index terms: each chapter carries JEL classification codes (American Economic Association), and every 220 concepts and terms carry a representative JEL code, which is included in the ontology package as `dct:subject`. Wikidata links include only those confirmed with `src/build/link_external.py`.
- Building concept: **The Market** — producer (01–06), consumer (07–12), market (13–16), general equilibrium (17–21), and welfare and information (22–25) zones, zone review r1–r5, the math appendix (26, 27), and the rooftop live-action practice range.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Rebuild

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Put the received covers at `src/build/covers/cover_{key}.webp` (1600×900) and rebuild, and the covers and table-of-contents thumbnails will update.

## Rights

Copyright in the character names, settings, and artwork © Ahn Sangsun (M-Robo Inc.). All rights reserved. Unauthorized copying, modification, distribution, or commercial use is prohibited.
Educational structure reference: ahnboat_lab_explainer, Ahn Sangsun (M-Robo Inc.), CC BY-NC 4.0 International. This notice does not grant any separate license to use the characters.
The chapter order of Volume 2 (version 2) follows the 3rd edition of Hal R. Varian's Microeconomic Analysis, but it does not reproduce or substitute for that book's text, problems, or proofs.

---

<a id="zh"></a>

# 微观经济学研究室——通过提问、实验与计算来确认的微观经济学

> 在拥有的条件（约束）内，怎样的选择最能实现想要的目标（目的）？这些选择相遇时，价格会停在哪里？

本系列将作者的讲义笔记《微观经济学研究室 版本1_强化版》CH0~CH07重新制作为面向非专业读者的**研究室解说页面**。形式与[数据科学家的贝叶斯统计学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)相同。由博士、助手（Haru）、果蝇研究员、算盘宝主持，实习生1西娅、实习生2茉雅负责对决开始与判定及实验整理，尚未公开的家人X1、X2、X3在旁听席提问。

- **直接查看：** https://adminmrobo.github.io/micro_economics/index.zh.html
- 撰文 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。通过译文版地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 查看建筑 — C&C 市场塔（3D）

研究室方面的首屏是虚构经济研究院 **C&C（Choice & Constraint）** 的市场塔。一个区域即一间研究室，一间研究室即一层。楼层平面图中的房间即该处的各个环节（服务台 = 三行摘要、环节 ①②③、指挥室 = 仪表盘、对决厅、整理台、资料室）。

| 层 | 研究室 | 页 |
|---|---|---|
| R | 屋顶实战练习场 | 工厂、商店、保险公司、交易所模拟器 |
| 9F | 期末检查休息室 | 期末总结与测验（CH04~CH07） |
| 8F | 信息·合同中心 | CH07 信息经济学 |
| 7F | 公共政策·税收研究室 | CH06 福利与公共经济 |
| 6F | 市场清算所 · 资产运用室 | CH05 一般均衡与资产市场 |
| 5F | 战略·谈判中心 | CH04 博弈与寡头 |
| 4M | 期中复习休息室 | 期中总结与测验（CH0~CH03） |
| 4F | 定价策略室 | CH03 市场理论 |
| 3F | 生产·成本本部 | CH02 生产者理论 |
| 2F | 消费者行为研究室 | CH01 消费者理论 |
| 1F | 模型设计室 | CH0 经济模型与数学思维 |
| L | 大厅 · 服务台 | 目录 · 查看建筑（tower.html） |

3D 用 three.js（jsdelivr CDN）绘制。加载失败时，仅靠右侧指示牌也能直接移动。

## 构成

| 页 | 环节 ①②③ | 对决（结果） |
|---|---|---|
| [CH0](00_economic_models.zh.html) 经济模型与数学思维 | 固定与解释 · 效率与公平 · 约束与最优化 | 要回本就坚持到底？（果蝇） |
| [CH01](01_consumer_choice.zh.html) 消费者理论 | 预算与偏好 · 最优选择与需求 · 价格变化与福利 | 五五分 vs 偏好定制购物篮（果蝇） |
| [CH02](02_producer_choice.zh.html) 生产者理论 | 生产函数 · 成本最小化 · 供给与停工 | 五五分 vs 最低成本配比（果蝇） |
| [CH03](03_market_power.zh.html) 市场理论 | 边际收益与利润 · 无谓损失与管制 · 价格歧视 | 销售额顶峰 vs 利润顶峰（果蝇） |
| [期中整理](03m_midterm_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [CH04](04_game_theory.zh.html) 博弈与寡头 | 纳什均衡 · 古诺寡头 · 重复与合作 | δ = 0.4 的合作 vs 背离（算盘宝） |
| [CH05](05_general_equilibrium.zh.html) 一般均衡与资产市场 | 交换与均衡 · 时间与利率 · 分散风险 | 五五混合 vs 集中（算盘宝） |
| [CH06](06_welfare_policy.zh.html) 福利与公共经济 | 总剩余 · 税负归宿 · 外部性与庇古税 | 预测税负（果蝇） |
| [CH07](07_information.zh.html) 信息经济学 | 信息的价值 · 逆向选择与信号 · 绩效工资 | 要买预报吗（条件） |
| [期末整理](07f_final_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [实战练习场](practice/index.zh.html) | 工厂 · 商店 · 保险公司 · 交易所 | — |

各章页面：3D 建筑 → 封面 → 主视觉 → 三行摘要 → 研究室成员 → 为什么是这个主题 → 环节 ①②③（带走的一件事 · 为什么用这个方法 · 助手会问的公式 · 日常/经济学比喻 · 对话 · 实验 · 解答与局限 · 工作技巧 · 测验 2）→ 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

## 准确性与审计

- 已修正 20 处含义不清或有误的原始资料术语。清单与依据见 [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（审计报告）以及各页页脚的“与原始资料不同之处”。
- 所有示例值均已重新计算，实验数据是虚构单位的说明用模型。CH05 仅供教育用途，不构成投资建议。
- 图像说明 20 张（封面 12 · 对决场景 8）以 16 位 RPG 像素艺术、白天研究室为基准，并已通过提示词审计（P1~P14）。

## 文件

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 第2卷 —— Varian《Microeconomic Analysis》讲义笔记（27章）

- **直接查看：** https://adminmrobo.github.io/micro_economics/v2/
- 这是作者以 Hal R. Varian《Microeconomic Analysis》进行授课的讲义笔记。笔记于2005、2008、2011年三次更新，实际授课使用于2014、2015年。
- 每章：3步说明 → **用图形重新验证公式推导**（每步1个，共81个）→ 对决 → **复习用动态仪表盘**（章末）→ **Python 代码生成 AI 提示词 3个**。
- 博士、助手（Haru）、果蝇研究员、算盘宝，以及实习生1西娅、实习生2茉雅，旁听席的 X1、X2、X3 在每一章出场。
- 经济学索引词：每章标注 JEL 分类代码（美国经济学会），每 220 个概念·术语标注一个代表性 JEL 代码，并以 `dct:subject` 收入本体包。维基数据链接仅收录经 `src/build/link_external.py` 确认的项目。
- 建筑概念：**The Market（更马克特）**——生产者（01~06）、消费者（07~12）、市场（13~16）、一般均衡（17~21）、福利·信息（22~25）区域与区域检查 r1~r5、数学附录（26·27）、屋顶实战练习场。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## 重新构建

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

收到的封面放入 `src/build/covers/cover_{键}.webp`（1600×900）后重新构建，封面与目录缩略图即会更新。

## 版权

角色名称、设定与图像 © 安相善（M-Robo 公司）。保留所有权利。禁止未经许可的复制、修改、传播与商业使用。
教育结构参考：ahnboat_lab_explainer，安相善（M-Robo 公司），署名-非商业 4.0 国际。本声明不向角色授予额外使用权。
第2卷（版本2）的章节编排遵循 Hal R. Varian《Microeconomic Analysis》第3版，但不搬运或替代该书的正文、习题与证明。

---

<a id="ja"></a>

# Bibōgaku kenkyūshitsu — shitsumon shi, jikken shi, keisan de kakunin suru bibōgaku

> Motteiru mono (seiyaku) no naka de, hoshii mono (mokuteki) o mottomo yoku kanaeru sentaku wa nani de, sono sentaku ga atsumaru to kakaku wa doko de tomaru no ka?

著者の講義ノート「ミクロ経済学研究室 バージョン1_強化版」CH0〜CH07を**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。形式は[データサイエンティストのためのベイズ統計学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)と同じです。博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットが進行し、インターン1のシア・インターン2のモアが対決の開始・判定と実験の整理を、まだ公開されていない家族X1・X2・X3が傍聴席で質問を担当します。

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/index.ja.html
- 文 · 安相宣（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — C&Cマーケットタワー（3D）

章の最初の画面は架空の経済研究院 **C&C（Choice & Constraint）** のマーケットタワーです。章一つが研究室一つ、研究室一つが一つの階です。階の平面図の部屋がそのページの段階（案内デスク＝3行要約、段階①②③、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）になります。

| 階 | 研究室 | ページ |
|---|---|---|
| R | 屋上の実戦練習場 | 工場・店・保険会社・取引所のシミュレーター |
| 9F | 期末点検ラウンジ | 期末の要約整理とクイズ（CH04〜CH07） |
| 8F | 情報・契約センター | CH07 情報経済学 |
| 7F | 公共政策・税制研究室 | CH06 厚生と公共経済 |
| 6F | 市場清算所・資産運用室 | CH05 一般均衡と資産市場 |
| 5F | 戦略・交渉センター | CH04 ゲームと寡占 |
| 4M | 中間点検ラウンジ | 中間の要約整理とクイズ（CH0〜CH03） |
| 4F | 価格戦略室 | CH03 市場理論 |
| 3F | 生産・原価本部 | CH02 生産者理論 |
| 2F | 消費者行動研究室 | CH01 消費者理論 |
| 1F | モデル設計室 | CH0 経済モデルと数学的思考 |
| L | ロビー · 案内デスク | 目次 · 建物を見る（tower.html） |

3DはThree.js（jsdelivr CDN）で描きます。読み込めない場合も右の案内板だけでそのまま移動できます。

## 構成

| ページ | 段階 ①②③ | 対決（結果） |
|---|---|---|
| [CH0](00_economic_models.ja.html) 経済モデルと数学的思考 | 固定と説明 · 効率と公平 · 制約と最適化 | 元を取るなら最後まで？（ショウジョウバエ） |
| [CH01](01_consumer_choice.ja.html) 消費者理論 | 予算と選好 · 最適選択と需要 · 価格変化と厚生 | 半々 vs 好み合わせの買い物かご（ショウジョウバエ） |
| [CH02](02_producer_choice.ja.html) 生産者理論 | 生産関数 · 費用最小化 · 供給と操業停止 | 半々 vs 最小費用の配合（ショウジョウバエ） |
| [CH03](03_market_power.ja.html) 市場理論 | 限界収入と利潤 · 死重損失と規制 · 価格差別 | 売上の頂点 vs 利潤の頂点（ショウジョウバエ） |
| [中間整理](03m_midterm_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [CH04](04_game_theory.ja.html) ゲームと寡占 | ナッシュ均衡 · クールノー寡占 · 反復と協調 | δ = 0.4の協調 vs 逸脱（アバボット） |
| [CH05](05_general_equilibrium.ja.html) 一般均衡と資産市場 | 交換と均衡 · 時間と利子率 · リスクの分散 | 半々に混ぜる vs 集中（アバボット） |
| [CH06](06_welfare_policy.ja.html) 厚生と公共経済 | 総余剰 · 税の帰着 · 外部性とピグー税 | 税負担の予測（ショウジョウバエ） |
| [CH07](07_information.ja.html) 情報経済学 | 情報の価値 · 逆選択とシグナリング · 成果報酬 | 予報を買うか（条件付き） |
| [期末整理](07f_final_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [実戦練習場](practice/index.ja.html) | 工場 · 店 · 保険会社 · 取引所 | — |

各章のページ：3D建物 → 表紙 → ヒーロー → 3行要約 → 研究室の家族 → なぜこのテーマか → 段階①②③（持ち帰る一つ · なぜこの方法 · 助手が聞く数式 · 日常・経済学のたとえ · 会話 · 実験 · 解き方と限界 · 業務のコツ · クイズ2） → 一目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

## 正確性と監査

- 意味が不明確または誤っていた原資料の用語20件を正しました。一覧と根拠は [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（監査報告書）と各ページのフッター「原資料と違えて書いた箇所」にあります。
- すべての例示値は再計算しており、実験データは架空単位の説明用モデルです。CH05は教育用であり、投資助言ではありません。
- 絵の指示文20枚（表紙12 · 対決場面8）は16ビットRPGのドット絵・昼の研究室を基準にしており、プロンプト監査（P1〜P14）を通過しています。

## ファイル

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2巻 — Varian『Microeconomic Analysis』講義ノート（27章）

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/v2/
- 著者がHal R. Varian『Microeconomic Analysis』で行った講義の講義ノートです。ノートは2005・2008・2011年に三度更新し、実際の講義では2014・2015年に使用しました。
- 章ごと：3段階の説明 → **数式の解きを図で再検証**（段階ごとに1つ、計81個） → 対決 → **復習用の動的ダッシュボード**（章末） → **Pythonコードを生成するAIプロンプト3つ**。
- 博士・助手（ハル）・ショウジョウバエ研究員・アバボットと、インターン1のシア・インターン2のモア、傍聴席のX1・X2・X3がすべての章に登場します。
- 経済学の索引語：章ごとにJEL分類コード（米国経済学会）を付け、概念・用語220ごとに代表のJELコードを付けました。オントロジー・パッケージには `dct:subject` として入ります。ウィキデータとの連携は `src/build/link_external.py` で確認したものだけを載せています。
- 建物のコンセプト：**The Market（ザ・マーケット）** — 生産者（01〜06）・消費者（07〜12）・市場（13〜16）・一般均衡（17〜21）・厚生と情報（22〜25）のエリアと、エリア点検 r1〜r5、数学付録（26・27）、屋上の実戦練習場。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## もう一度ビルドする

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

受け取った表紙は `src/build/covers/cover_{キー}.webp`（1600×900）として入れ、もう一度ビルドすると表紙と目次のサムネイルが変わります。

## 権利

キャラクターの名前・設定・絵 © 安相宣（(株)M-Robo）。すべての権利を保有。無断での複製・改変・配布・商業利用は禁止です。
教育構成の参考：ahnboat_lab_explainer、安相宣（(株)M-Robo）、CC BY-NC 4.0 国際。この表示はキャラクターに別途の利用権を与えるものではありません。
2巻（バージョン2）の章の並びは Hal R. Varian『Microeconomic Analysis』第3版に従いますが、その本の本文・問題・証明を写したり代わりにしたりするものではありません。

---

<a id="uz"></a>

# Mikroiqtisodiyot tadqiqot xonasi — savol bering, tajriba qiling, hisob-kitob bilan tekshiring

> Bizda bor narsa (cheklov) doirasida xohlaganimizga (maqsad) eng yaxshi erishadigan tanlov qanday va bu tanlovlar uchrashganda narx qayerda to'xtaydi?

Muallifning «Mikroiqtisodiyot tadqiqot xonasi versiya1_kuchaytirilgan» ma’ruza konspekti CH0–CH07 **iqtisodiy bo‘lmagan o‘quvchilar uchun tadqiqot xonasi sharhi** sifatida qayta yaratilgan seriya. Shakli [Data scientistlar uchun Bayes statistikasi](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/) bilan bir xil. Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot boshqaradi; stajyor 1 Sia va stajyor 2 Moa bellashuvni boshlash va hukm, tajriba xulosasini olib boradi, hali ochilmagan oila a’zolari X1·X2·X3 tomoshabin o‘rindig‘idan savol beradi.

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/index.uz.html
- Muallif — Ahn Sangsun ((Ltd.) M-Robo rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko‘riladi.

- Tanlash: ekranning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avto-o‘tish: koreyscha sahifaga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi versiyaga o‘tiladi. Tarjima manzili bilan kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni ko‘rish — C&C Market Tower (3D)

Bobdagi birinchi ekran tasavvuriy iqtisodiy tadqiqot instituti **C&C (Choice & Constraint)**ning bozor minorasi. Bir bob — bir tadqiqot xonasi, bir tadqiqot xonasi — bir qavat. Qavat rejasidagi xona o‘sha bosqich (qabulxona = 3 qatorli xulosa, bosqichlar ①②③, boshqaruv xonasi = boshqaruv paneli, bellashuv zali, xulosa stoli, ma’lumotlar xonasi).

| qavat | tadqiqot xonasi | bet |
|---|---|---|
| R | Tomdagi amaliy mashg‘ulot maydoni | Zavod · do‘kon · sug‘urta kompaniyasi · birja simulyatori |
| 9F | Yakuniy nazorat lounji | Yakuniy xulosa va test (CH04–CH07) |
| 8F | Axborot va shartnoma markazi | CH07 Axborot iqtisodiyoti |
| 7F | Davlat siyosati va soliq tadqiqoti xonasi | CH06 Farovonlik va jamoat iqtisodiyoti |
| 6F | Bozor kliring markazi · aktivlar boshqarmasi | CH05 Umumiy muvozanat va aktivlar bozori |
| 5F | Strategiya va muzokara markazi | CH04 O‘yinlar va oligopoliya |
| 4M | Oraliq nazorat lounji | Oraliq xulosa va test (CH0–CH03) |
| 4F | Narx strategiyasi xonasi | CH03 Bozor nazariyasi |
| 3F | Ishlab chiqarish va xarajat boshqarmasi | CH02 Ishlab chiqaruvchi nazariyasi |
| 2F | Iste’molchi xatti-harakati tadqiqot xonasi | CH01 Iste’molchi nazariyasi |
| 1F | Model loyihalash xonasi | CH0 Iqtisodiy modellar va matematik fikrlash |
| L | Lobbi · qabulxona | Mundarija · binoni ko‘rish (tower.html) |

3D three.js (jsdelivr CDN) orqali chiziladi. Yuklanmasa, o‘ngdagi yo‘nalish taxtasi bilan shu tarzda harakatlanish mumkin.

## Tuzilma

| bet | Bosqichlar ①②③ | Bellashuv (natija) |
|---|---|---|
| [CH0](00_economic_models.uz.html) Iqtisodiy modellar va matematik fikrlash | Qotirish va tushuntirish · samaradorlik va adolat · cheklov va optimallashtirish | Sarmoyani qaytarib olish uchun oxirigacha? (meva pashshasi) |
| [CH01](01_consumer_choice.uz.html) Iste’molchi nazariyasi | Byudjet va afzallik · optimal tanlov va talab · narx o‘zgarishi va farovonlik | Yarim-yarim va afzallikka mos savat (meva pashshasi) |
| [CH02](02_producer_choice.uz.html) Ishlab chiqaruvchi nazariyasi | Ishlab chiqarish funksiyasi · xarajatni minimallashtirish · taklif va faoliyatni to‘xtatish | Yarim-yarim va eng kam xarajatli aralashma (meva pashshasi) |
| [CH03](03_market_power.uz.html) Bozor nazariyasi | Chegaraviy tushum va foyda · sof yo‘qotish va tartibga solish · narx diskriminatsiyasi | Savdo cho‘qqisi va foyda cho‘qqisi (meva pashshasi) |
| [Oraliq xulosa](03m_midterm_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [CH04](04_game_theory.uz.html) O‘yinlar va oligopoliya | Nash muvozanati · Kurno oligopoliyasi · takrorlanish va hamkorlik | δ = 0,4 da hamkorlik va og‘ish (AbaBot) |
| [CH05](05_general_equilibrium.uz.html) Umumiy muvozanat va aktivlar bozori | Ayirboshlash va muvozanat · vaqt va foiz stavkasi · xavfni taqsimlash | Yarim-yarim aralashtirish yoki bir joyga to‘plash (AbaBot) |
| [CH06](06_welfare_policy.uz.html) Farovonlik va davlat iqtisodiyoti | Jami ortiqcha · soliq yuki · tashqi ta’sir va Pigu solig‘i | Soliq yukini oldindan hisoblash (meva pashshasi) |
| [CH07](07_information.uz.html) Axborot iqtisodiyoti | Axborotning qiymati · salbiy tanlov va signal · mukofot tizimi | Prognozni sotib olaymi (shartli) |
| [Yakuniy xulosa](07f_final_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [Amaliy mashg‘ulot maydoni](practice/index.uz.html) | Zavod · do‘kon · sug‘urta kompaniyasi · birja | — |

Har bir bob sahifasi: 3D bino → muqova → kirish → 3 qatorli xulosa → tadqiqot xonasi a’zolari → nega bu mavzu → bosqichlar ①②③ (bir asosiy narsa · nega bu usul · yordamchi so‘raydigan formula · kundalik/iqtisodiy o‘xshatish · suhbat · tajriba · yechim va cheklov · ish uchun maslahat · 2 ta test) → bir qarashda boshqaruv paneli → bellashuv → xulosa → yakun → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

## Aniqlik va audit

- Manba atamalaridan noaniq yoki noto‘g‘ri bo‘lgan 20 ta atama tuzatildi. Ro‘yxat va asoslari [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit hisoboti) va har bir sahifa pastidagi «manbadan farqli yozilgan joylar» bo‘limida.
- Barcha misol qiymatlar qayta hisoblandi; tajriba ma’lumotlari — tasavvuriy birlik uchun tushuntirish modeli. CH05 o‘quv maqsadida, investitsiya bo‘yicha maslahat emas.
- Rasm ko‘rsatmalari 20 ta (muqova 12 · bellashuv sahnasi 8) 16-bit RPG piksel-art va kunduzgi tadqiqot xonasi uslubida, prompt audit (P1–P14) dan o‘tgan.

## Fayllar

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2-kitob — Varian «Microeconomic Analysis» ma’ruza konspekti (27 bob)

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/v2/
- Muallif Hal R. Varian «Microeconomic Analysis» bo‘yicha olib borgan dars konspekti. Konspekt 2005, 2008 va 2011 yillarda uch marta yangilangan, haqiqiy darslarda 2014 va 2015 yillarda foydalanilgan.
- Har bobda: 3 bosqichli tushuntirish → **formula yechimini grafikda qayta tekshirish** (har bosqichda 1 ta, jami 81 ta) → bellashuv → **takrorlash uchun dinamik boshqaruv paneli** (bob oxirida) → **Python kod yaratuvchi AI uchun 3 ta prompt**.
- Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi, AbaBot, stajyor 1 Sia va stajyor 2 Moa, tomoshabin o‘rindig‘idagi X1·X2·X3 har bobda ishtirok etadi.
- Iqtisodiy atamalar indeksi: har bobda JEL tasnif kodi (AQSh iqtisodiyot assotsiatsiyasi), har 220 ta tushuncha/atamaga bitta vakillik JEL kodi berilgan va ontologiya to‘plamida `dct:subject` sifatida kiradi. Wikidata bog‘lanishlari faqat `src/build/link_external.py` bilan tekshirilganlari kiritilgan.
- Bino konsepsiyasi: **The Market (Bozor)** — ishlab chiqaruvchi (01–06), iste’molchi (07–12), bozor (13–16), umumiy muvozanat (17–21), farovonlik va axborot (22–25) hududlari, hudud nazorati r1–r5, matematik ilova (26·27) va tomdagi amaliy mashg‘ulot maydoni.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Qayta yig‘ish

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Olingan muqova `src/build/covers/cover_{kalit}.webp` (1600×900) ko‘rinishida joylansa va qayta yig‘ilsa, muqova va mundarija miniatyuralari almashadi.

## Huquqlar

Personajlar nomi, sozlamalari va rasmlar © Ahn Sangsun ((Ltd.) M-Robo). Barcha huquqlar himoyalangan. Ruxsatsiz nusxalash, o‘zgartirish, tarqatish va tijorat maqsadida foydalanish taqiqlanadi.
Ta’lim tuzilmasi uchun manba: ahnboat_lab_explainer, Ahn Sangsun ((Ltd.) M-Robo), Attribution-NonCommercial 4.0 International. Bu eslatma personajlarga alohida foydalanish huquqi bermaydi.
2-kitob (versiya 2) boblar tartibi Hal R. Varian «Microeconomic Analysis» 3-nashrini kuzatadi, lekin o‘sha kitobning matnini, mashqlarini yoki isbotlarini ko‘chirmaydi va almashtirmaydi.

---

<a id="ru"></a>

# Лаборатория микроэкономики — микроэкономика, которую проверяют вопросами, экспериментами и расчётами

> Какой выбор лучше всего достигает цели (желаемого) в рамках имеющегося (ограничений), и где останавливается цена, когда такие выборы встречаются?

Это серия **страниц-разборов для читателей без экономического образования**, переработанных из лекционных конспектов автора «Лаборатория микроэкономики, версия 1 (расширенная)», главы CH0–CH07. Формат совпадает с [Байесовской статистикой для data scientist](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; стажёры 1 Сия и 2 Моа объявляют начало поединка и вердикт, а члены семьи X1, X2, X3, которые ещё не раскрыты, задают вопросы из зала.

- **Открыть:** https://adminmrobo.github.io/micro_economics/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню вверху страницы — окно выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` — и страница откроется сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Смотреть здание — Торговая башня C&C (3D)

Первый экран раздела — Торговая башня вымышленного экономического института **C&C (Choice & Constraint)**. Одна глава — одна лаборатория, одна лаборатория — один этаж. Комнаты на плане этажа — это этапы страницы (стойка справки = сводка в 3 строки, этапы ①②③, пункт управления = дашборд, зал поединка, стол итогов, читальный зал).

| Этаж | Лаборатория | Страница |
|---|---|---|
| R | Крыша: тренировочный полигон | Симулятор фабрики, магазина, страховой компании и биржи |
| 9F | Комната итогового повторения | Итоговое резюме и квиз (CH04–CH07) |
| 8F | Центр информации и контрактов | CH07 Экономика информации |
| 7F | Лаборатория государственной политики и налогов | CH06 Благосостояние и государственные экономики |
| 6F | Рыночный клиринговый центр · управление активами | CH05 Общее равновесие и рынки активов |
| 5F | Центр стратегии и переговоров | CH04 Игры и олигополия |
| 4M | Лаунж для промежуточного контроля | Промежуточное резюме и квиз (CH0–CH03) |
| 4F | Ценовая стратегия | CH03 Теория рынка |
| 3F | Блок производства и издержек | CH02 Теория производителя |
| 2F | Лаборатория поведения потребителей | CH01 Теория потребителя |
| 1F | Лаборатория моделирования | CH0 Экономические модели и математическое мышление |
| L | Холл · стойка справки | Оглавление · смотреть здание (tower.html) |

3D рисуется с помощью three.js (CDN jsdelivr). Если не загрузилось, можно перемещаться только по указателям справа.

## Состав

| Страница | Этапы ①②③ | Поединок (результат) |
|---|---|---|
| [CH0](00_economic_models.ru.html) Экономические модели и математическое мышление | Фиксация и объяснение · эффективность и справедливость · ограничения и оптимизация | Надо ли ждать до конца, чтобы окупить? (дрозофила) |
| [CH01](01_consumer_choice.ru.html) Теория потребителя | Бюджет и предпочтения · оптимальный выбор и спрос · изменение цены и благосостояние | Пополам против корзины по предпочтениям (дрозофила) |
| [CH02](02_producer_choice.ru.html) Теория производителя | Производственная функция · минимизация издержек · предложение и остановка производства | Пополам против смеси с минимальными издержками (дрозофила) |
| [CH03](03_market_power.ru.html) Теория рынка | Предельный доход и прибыль · чистые потери и регулирование · ценовая дискриминация | Вершина выручки против вершины прибыли (дрозофила) |
| [Промежуточный обзор](03m_midterm_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [CH04](04_game_theory.ru.html) Игры и олигополия | Равновесие Нэша · олигополия Курно · повторение и сотрудничество | Сотрудничество против отклонения при δ = 0.4 (АбаБот) |
| [CH05](05_general_equilibrium.ru.html) Общее равновесие и рынки активов | Обмен и равновесие · время и процентная ставка · разделение риска | Смешать пополам против концентрации (АбаБот) |
| [CH06](06_welfare_policy.ru.html) Благосостояние и государственный сектор | Совокупный излишек · налоговое бремя · экстерналии и пигувианский налог | Прогноз налогового бремени (дрозофила) |
| [CH07](07_information.ru.html) Экономика информации | Ценность информации · неблагоприятный отбор и сигналы · вознаграждение за результат | Покупать ли прогноз (условно) |
| [Итоговый обзор](07f_final_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [Тренировочный полигон](practice/index.ru.html) | Фабрика · магазин · страховая · биржа | — |

Страница каждой главы: 3D-здание → обложка → герой → сводка в 3 строки → члены лаборатории → почему эта тема → этапы ①②③ (одно, что стоит унести · почему этот метод · формулы, о которых спрашивает ассистент · бытовые и экономические аналогии · диалог · эксперимент · разбор и ограничения · рабочие советы · 2 вопроса викторины) → дашборд «на одном экране» → поединок → итоги → outro → индекс знаний → пакет онтологии и библиографии → подвал.

## Точность и аудит

- Исправлено 20 терминов первоисточника, которые были непонятны или неверны. Список и обоснования — в [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (отчёт аудита) и в разделе «Где мы писали иначе, чем в первоисточнике» в подвале каждой страницы.
- Все примерные значения пересчитаны заново; экспериментальные данные — это объяснительные модели вымышленных единиц. CH05 — учебный материал, не инвестиционная консультация.
- 20 изображений-инструкций (обложки 12 · сцены поединка 8) выполнены в стиле 16-битного RPG-пиксель-арта и дневной лаборатории; пройден аудит промптов (P1–P14).

## Файлы

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Том 2 — Конспект лекций по «Microeconomic Analysis» Хэла Р. Вэриана (27 глав)

- **Открыть:** https://adminmrobo.github.io/micro_economics/v2/
- Конспекты курса, который автор вёл по «Microeconomic Analysis» Хэла Р. Вэриана. Конспект обновлялся три раза — в 2005, 2008 и 2011 годах; на реальных занятиях использовался в 2014 и 2015 годах.
- В каждой главе: объяснение в 3 шага → **проверка решения формулы графиком** (по одному на шаг, всего 81) → поединок → **динамический дашборд для повторения** (в конце главы) → **3 промпта для генеративного ИИ, пишущего код на Python**.
- Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот, стажёры 1 Сия и 2 Моа, а также X1, X2, X3 в зале присутствуют в каждой главе.
- Ключевые слова экономики: в каждой главе есть код классификации JEL (Американская экономическая ассоциация); к каждым 220 понятиям и терминам прикреплён основной код JEL, который попадает в пакет онтологии как `dct:subject`. Связи с Викиданными включаем только после проверки через `src/build/link_external.py`.
- Концепция здания: **The Market** — зоны производителей (01–06), потребителей (07–12), рынка (13–16), общего равновесия (17–21), благосостояния и информации (22–25), зоны проверки r1–r5, математическое приложение (26, 27) и тренировочный полигон на крыше.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Пересборка

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Полученные обложки кладутся в `src/build/covers/cover_{ключ}.webp` (1600×900); после пересборки обновятся обложки и миниатюры оглавления.

## Права

Имена персонажей, сюжет и иллюстрации © Ан Сансон (M-Robo). Все права защищены. Запрещены несанкционированное копирование, изменение, распространение и коммерческое использование.
Ссылка на учебный материал: ahnboat_lab_explainer, Ан Сансон (M-Robo), лицензия CC BY-NC 4.0. Эта заметка не предоставляет отдельного права на использование персонажей.
Порядок глав во втором томе (версия 2) следует третьему изданию «Microeconomic Analysis» Хэла Р. Вэриана, но не переносит и не заменяет текст, задачи или доказательства этой книги.

---

<a id="vi"></a>

# Phòng thí nghiệm Kinh tế vi mô — Kinh tế vi mô qua đặt câu hỏi, làm thí nghiệm và kiểm chứng bằng tính toán

> Trong những gì có (ràng buộc), lựa chọn nào đạt được điều mong muốn (mục tiêu) tốt nhất, và khi các lựa chọn đó gặp nhau, giá dừng lại ở đâu?

Đây là loạt bài giải thích phòng thí nghiệm **cho độc giả không chuyên**, làm lại từ giáo trình của tác giả 「Phòng thí nghiệm kinh tế vi mô, bản 1_bản nâng cao」 CH0~CH07. Hình thức giống [Thống kê Bayes cho nhà khoa học dữ liệu](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; thực tập sinh 1 Sia và thực tập sinh 2 Moa lo phần mở đầu đối đầu, tuyên bố kết quả và tổng kết thí nghiệm; những thành viên X1, X2, X3 chưa công bố đảm nhận câu hỏi từ khán đài.

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu tượng 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn vào bằng địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Tháp chợ C&C (3D)

Màn hình đầu tiên của phần chợ là Tháp chợ của viện nghiên cứu kinh tế hư cấu **C&C (Choice & Constraint)**. Mỗi chợ là một phòng thí nghiệm, mỗi phòng thí nghiệm là một tầng. Các phòng trong mặt bằng tầng chính là các bước của trang đó (bàn hướng dẫn = tóm tắt 3 dòng, bước ①②③, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, thư viện).

| tầng | phòng thí nghiệm | trang |
|---|---|---|
| R | Sân thực hành trên sân thượng | Trình mô phỏng nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch |
| 9F | Sảnh kiểm tra cuối kỳ | Tổng kết và câu hỏi trắc nghiệm cuối kỳ (CH04~CH07) |
| 8F | Trung tâm thông tin·hợp đồng | CH07 Kinh tế học thông tin |
| 7F | Phòng nghiên cứu chính sách công·thuế | CH06 Phúc lợi và kinh tế công cộng |
| 6F | Trung tâm thanh toán thị trường · Phòng quản lý tài sản | CH05 Cân bằng tổng quát và thị trường tài sản |
| 5F | Trung tâm chiến lược·đàm phán | CH04 Trò chơi và độc quyền nhóm |
| 4M | Phòng nghỉ kiểm tra giữa kỳ | Tổng kết và câu hỏi trắc nghiệm giữa kỳ (CH0~CH03) |
| 4F | Pricing Strategy Office | CH03 Lý thuyết thị trường |
| 3F | Trụ sở sản xuất·chi phí | CH02 Lý thuyết sản xuất |
| 2F | Phòng nghiên cứu hành vi tiêu dùng | CH01 Lý thuyết người tiêu dùng |
| 1F | Phòng thiết kế mô hình | CH0 Mô hình kinh tế và tư duy toán học |
| L | Sảnh · bàn hướng dẫn | Mục lục · xem tòa nhà (tower.html) |

3D được vẽ bằng three.js (jsdelivr CDN). Nếu không tải được, bạn vẫn có thể di chuyển chỉ bằng bảng hướng dẫn bên phải.

## Cấu trúc

| trang | Bước ①②③ | Đối đầu (kết quả) |
|---|---|---|
| [CH0](00_economic_models.vi.html) Mô hình kinh tế và tư duy toán học | Cố định và giải thích · hiệu quả và công bằng · ràng buộc và tối ưu hóa | Muốn gỡ vốn thì phải chơi đến cùng? (Ruồi giấm) |
| [CH01](01_consumer_choice.vi.html) Lý thuyết người tiêu dùng | Ngân sách và sở thích · lựa chọn tối ưu và cầu · thay đổi giá và phúc lợi | Giỏ hàng chia đôi vs giỏ hàng theo sở thích (Ruồi giấm) |
| [CH02](02_producer_choice.vi.html) Lý thuyết người sản xuất | Hàm sản xuất · tối thiểu hóa chi phí · cung và ngừng hoạt động | Chia đôi vs phối trộn chi phí tối thiểu (Ruồi giấm) |
| [CH03](03_market_power.vi.html) Lý thuyết thị trường | Doanh thu biên và lợi nhuận · tổn thất vô ích và điều tiết · phân biệt giá | Đỉnh doanh thu vs đỉnh lợi nhuận (Ruồi giấm) |
| [Tổng kết giữa kỳ](03m_midterm_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [CH04](04_game_theory.vi.html) Trò chơi và độc quyền nhóm | Cân bằng Nash · độc quyền Cournot · lặp lại và hợp tác | Hợp tác vs đi lệch với δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.vi.html) Cân bằng tổng quát và thị trường tài sản | Trao đổi và cân bằng · thời gian và lãi suất · chia sẻ rủi ro | Trộn chia đôi vs tập trung (AbaBot) |
| [CH06](06_welfare_policy.vi.html) Phúc lợi và kinh tế công | Tổng thặng dư · đổ gánh thuế · ngoại部性 và thuế Pigou | Dự đoán gánh nặng thuế (Ruồi giấm) |
| [CH07](07_information.vi.html) Kinh tế học thông tin | Giá trị của thông tin · lựa chọn đối nghịch và tín hiệu · tiền thưởng theo kết quả | Có mua dự báo không (có điều kiện) |
| [Tổng kết cuối kỳ](07f_final_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [Sân thực hành](practice/index.vi.html) | Nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch | — |

Mỗi trang chương: tòa nhà 3D → bìa → phần mở đầu → tóm tắt 3 dòng → các thành viên phòng thí nghiệm → vì sao chủ đề này → bước ①②③ (điều cần mang về · vì sao dùng phương pháp này · công thức trợ lý hỏi · ví dụ đời thường/kinh tế · hội thoại · thí nghiệm · lời giải và giới hạn · mẹo nghiệp vụ · 2 câu trắc nghiệm) → bảng điều khiển tổng quan → đối đầu → tổng kết → kết thúc → chỉ mục tri thức → gói bản thể học·thư mục → chân trang.

## Độ chính xác và kiểm toán

- Đã sửa 20 thuật ngữ dữ liệu gốc mơ hồ hoặc sai. Danh sách và căn cứ nằm trong [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (báo cáo kiểm toán) và mục "Chỗ viết khác với dữ liệu gốc" ở chân trang từng trang.
- Tất cả giá trị ví dụ đã được tính lại; dữ liệu thí nghiệm là mô hình minh họa cho đơn vị hư cấu. CH05 mang tính giáo dục và không phải tư vấn đầu tư.
- 20 chỉ dẫn hình ảnh (12 bìa · 8 cảnh đối đầu) theo phong cách pixel art RPG 16-bit · phòng thí nghiệm ban ngày, đã vượt qua kiểm toán prompt (P1~P14).

## Tệp

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Tập 2 — Giáo trình Varian 『Microeconomic Analysis』 (27 chương)

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/v2/
- Đây là giáo trình của bài giảng do tác giả thực hiện theo 『Microeconomic Analysis』 của Hal R. Varian. Giáo trình được cập nhật ba lần vào 2005, 2008, 2011, và được dùng trong lớp học thực tế vào 2014, 2015.
- Mỗi chương: giải thích 3 bước → **kiểm chứng lời giải toán bằng đồ thị** (mỗi bước 1 hình, tổng 81 hình) → đối đầu → **bảng điều khiển động để ôn tập** (cuối chương) → **3 prompt AI sinh mã Python**.
- Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh 1 Sia, thực tập sinh 2 Moa và X1, X2, X3 ở khán đài xuất hiện trong mọi chương.
- Mã phân loại kinh tế: mỗi chương có mã phân loại JEL (Hiệp hội Kinh tế học Hoa Kỳ), mỗi 220 khái niệm·thuật ngữ được gắn một mã JEL tiêu biểu và đưa vào gói bản thể học dưới dạng `dct:subject`. Liên kết Wikidata chỉ đưa vào những liên kết đã được kiểm tra bằng `src/build/link_external.py`.
- Ý tưởng tòa nhà: **The Market (Chợ)** — khu sản xuất (01~06), tiêu dùng (07~12), thị trường (13~16), cân bằng tổng quát (17~21), phúc lợi·thông tin (22~25), các khu điểm kiểm tra r1~r5, phụ lục toán (26·27), và sân thực hành trên sân thượng.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Cách dựng lại

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Đặt ảnh bìa nhận được vào `src/build/covers/cover_{khóa}.webp` (1600×900) rồi dựng lại, bìa và ảnh thu nhỏ trong mục lục sẽ thay đổi.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và tranh © Ahn Sangsun (M-Robo). Bảo lưu mọi quyền. Cấm sao chép, sửa đổi, phân phối hoặc sử dụng thương mại khi chưa được phép.
Tham khảo cấu trúc giáo dục: ahnboat_lab_explainer, Ahn Sangsun (M-Robo), Ghi công–Phi thương mại 4.0 Quốc tế. Thông báo này không cấp quyền sử dụng riêng cho nhân vật.
Trình tự chương của tập 2 (phiên bản 2) theo ấn bản thứ 3 của Hal R. Varian 『Microeconomic Analysis』, nhưng không sao chép hay thay thế nội dung, bài tập hay chứng minh của cuốn sách đó.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Mikroiqtisodiyot tadqiqot xonasi — savol bering, tajriba qiling, hisob-kitob bilan tekshiring

> Bizda bor narsa (cheklov) doirasida xohlaganimizga (maqsad) eng yaxshi erishadigan tanlov qanday va bu tanlovlar uchrashganda narx qayerda to'xtaydi?

Muallifning «Mikroiqtisodiyot tadqiqot xonasi versiya1_kuchaytirilgan» ma’ruza konspekti CH0–CH07 **iqtisodiy bo‘lmagan o‘quvchilar uchun tadqiqot xonasi sharhi** sifatida qayta yaratilgan seriya. Shakli [Data scientistlar uchun Bayes statistikasi](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/) bilan bir xil. Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot boshqaradi; stajyor 1 Sia va stajyor 2 Moa bellashuvni boshlash va hukm, tajriba xulosasini olib boradi, hali ochilmagan oila a’zolari X1·X2·X3 tomoshabin o‘rindig‘idan savol beradi.

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/index.uz.html
- Muallif — Ahn Sangsun ((Ltd.) M-Robo rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko‘riladi.

- Tanlash: ekranning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avto-o‘tish: koreyscha sahifaga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi versiyaga o‘tiladi. Tarjima manzili bilan kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni ko‘rish — C&C Market Tower (3D)

Bobdagi birinchi ekran tasavvuriy iqtisodiy tadqiqot instituti **C&C (Choice & Constraint)**ning bozor minorasi. Bir bob — bir tadqiqot xonasi, bir tadqiqot xonasi — bir qavat. Qavat rejasidagi xona o‘sha bosqich (qabulxona = 3 qatorli xulosa, bosqichlar ①②③, boshqaruv xonasi = boshqaruv paneli, bellashuv zali, xulosa stoli, ma’lumotlar xonasi).

| qavat | tadqiqot xonasi | bet |
|---|---|---|
| R | Tomdagi amaliy mashg‘ulot maydoni | Zavod · do‘kon · sug‘urta kompaniyasi · birja simulyatori |
| 9F | Yakuniy nazorat lounji | Yakuniy xulosa va test (CH04–CH07) |
| 8F | Axborot va shartnoma markazi | CH07 Axborot iqtisodiyoti |
| 7F | Davlat siyosati va soliq tadqiqoti xonasi | CH06 Farovonlik va jamoat iqtisodiyoti |
| 6F | Bozor kliring markazi · aktivlar boshqarmasi | CH05 Umumiy muvozanat va aktivlar bozori |
| 5F | Strategiya va muzokara markazi | CH04 O‘yinlar va oligopoliya |
| 4M | Oraliq nazorat lounji | Oraliq xulosa va test (CH0–CH03) |
| 4F | Narx strategiyasi xonasi | CH03 Bozor nazariyasi |
| 3F | Ishlab chiqarish va xarajat boshqarmasi | CH02 Ishlab chiqaruvchi nazariyasi |
| 2F | Iste’molchi xatti-harakati tadqiqot xonasi | CH01 Iste’molchi nazariyasi |
| 1F | Model loyihalash xonasi | CH0 Iqtisodiy modellar va matematik fikrlash |
| L | Lobbi · qabulxona | Mundarija · binoni ko‘rish (tower.html) |

3D three.js (jsdelivr CDN) orqali chiziladi. Yuklanmasa, o‘ngdagi yo‘nalish taxtasi bilan shu tarzda harakatlanish mumkin.

## Tuzilma

| bet | Bosqichlar ①②③ | Bellashuv (natija) |
|---|---|---|
| [CH0](00_economic_models.uz.html) Iqtisodiy modellar va matematik fikrlash | Qotirish va tushuntirish · samaradorlik va adolat · cheklov va optimallashtirish | Sarmoyani qaytarib olish uchun oxirigacha? (meva pashshasi) |
| [CH01](01_consumer_choice.uz.html) Iste’molchi nazariyasi | Byudjet va afzallik · optimal tanlov va talab · narx o‘zgarishi va farovonlik | Yarim-yarim va afzallikka mos savat (meva pashshasi) |
| [CH02](02_producer_choice.uz.html) Ishlab chiqaruvchi nazariyasi | Ishlab chiqarish funksiyasi · xarajatni minimallashtirish · taklif va faoliyatni to‘xtatish | Yarim-yarim va eng kam xarajatli aralashma (meva pashshasi) |
| [CH03](03_market_power.uz.html) Bozor nazariyasi | Chegaraviy tushum va foyda · sof yo‘qotish va tartibga solish · narx diskriminatsiyasi | Savdo cho‘qqisi va foyda cho‘qqisi (meva pashshasi) |
| [Oraliq xulosa](03m_midterm_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [CH04](04_game_theory.uz.html) O‘yinlar va oligopoliya | Nash muvozanati · Kurno oligopoliyasi · takrorlanish va hamkorlik | δ = 0,4 da hamkorlik va og‘ish (AbaBot) |
| [CH05](05_general_equilibrium.uz.html) Umumiy muvozanat va aktivlar bozori | Ayirboshlash va muvozanat · vaqt va foiz stavkasi · xavfni taqsimlash | Yarim-yarim aralashtirish yoki bir joyga to‘plash (AbaBot) |
| [CH06](06_welfare_policy.uz.html) Farovonlik va davlat iqtisodiyoti | Jami ortiqcha · soliq yuki · tashqi ta’sir va Pigu solig‘i | Soliq yukini oldindan hisoblash (meva pashshasi) |
| [CH07](07_information.uz.html) Axborot iqtisodiyoti | Axborotning qiymati · salbiy tanlov va signal · mukofot tizimi | Prognozni sotib olaymi (shartli) |
| [Yakuniy xulosa](07f_final_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [Amaliy mashg‘ulot maydoni](practice/index.uz.html) | Zavod · do‘kon · sug‘urta kompaniyasi · birja | — |

Har bir bob sahifasi: 3D bino → muqova → kirish → 3 qatorli xulosa → tadqiqot xonasi a’zolari → nega bu mavzu → bosqichlar ①②③ (bir asosiy narsa · nega bu usul · yordamchi so‘raydigan formula · kundalik/iqtisodiy o‘xshatish · suhbat · tajriba · yechim va cheklov · ish uchun maslahat · 2 ta test) → bir qarashda boshqaruv paneli → bellashuv → xulosa → yakun → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

## Aniqlik va audit

- Manba atamalaridan noaniq yoki noto‘g‘ri bo‘lgan 20 ta atama tuzatildi. Ro‘yxat va asoslari [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit hisoboti) va har bir sahifa pastidagi «manbadan farqli yozilgan joylar» bo‘limida.
- Barcha misol qiymatlar qayta hisoblandi; tajriba ma’lumotlari — tasavvuriy birlik uchun tushuntirish modeli. CH05 o‘quv maqsadida, investitsiya bo‘yicha maslahat emas.
- Rasm ko‘rsatmalari 20 ta (muqova 12 · bellashuv sahnasi 8) 16-bit RPG piksel-art va kunduzgi tadqiqot xonasi uslubida, prompt audit (P1–P14) dan o‘tgan.

## Fayllar

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2-kitob — Varian «Microeconomic Analysis» ma’ruza konspekti (27 bob)

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/v2/
- Muallif Hal R. Varian «Microeconomic Analysis» bo‘yicha olib borgan dars konspekti. Konspekt 2005, 2008 va 2011 yillarda uch marta yangilangan, haqiqiy darslarda 2014 va 2015 yillarda foydalanilgan.
- Har bobda: 3 bosqichli tushuntirish → **formula yechimini grafikda qayta tekshirish** (har bosqichda 1 ta, jami 81 ta) → bellashuv → **takrorlash uchun dinamik boshqaruv paneli** (bob oxirida) → **Python kod yaratuvchi AI uchun 3 ta prompt**.
- Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi, AbaBot, stajyor 1 Sia va stajyor 2 Moa, tomoshabin o‘rindig‘idagi X1·X2·X3 har bobda ishtirok etadi.
- Iqtisodiy atamalar indeksi: har bobda JEL tasnif kodi (AQSh iqtisodiyot assotsiatsiyasi), har 220 ta tushuncha/atamaga bitta vakillik JEL kodi berilgan va ontologiya to‘plamida `dct:subject` sifatida kiradi. Wikidata bog‘lanishlari faqat `src/build/link_external.py` bilan tekshirilganlari kiritilgan.
- Bino konsepsiyasi: **The Market (Bozor)** — ishlab chiqaruvchi (01–06), iste’molchi (07–12), bozor (13–16), umumiy muvozanat (17–21), farovonlik va axborot (22–25) hududlari, hudud nazorati r1–r5, matematik ilova (26·27) va tomdagi amaliy mashg‘ulot maydoni.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Qayta yig‘ish

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Olingan muqova `src/build/covers/cover_{kalit}.webp` (1600×900) ko‘rinishida joylansa va qayta yig‘ilsa, muqova va mundarija miniatyuralari almashadi.

## Huquqlar

Personajlar nomi, sozlamalari va rasmlar © Ahn Sangsun ((Ltd.) M-Robo). Barcha huquqlar himoyalangan. Ruxsatsiz nusxalash, o‘zgartirish, tarqatish va tijorat maqsadida foydalanish taqiqlanadi.
Ta’lim tuzilmasi uchun manba: ahnboat_lab_explainer, Ahn Sangsun ((Ltd.) M-Robo), Attribution-NonCommercial 4.0 International. Bu eslatma personajlarga alohida foydalanish huquqi bermaydi.
2-kitob (versiya 2) boblar tartibi Hal R. Varian «Microeconomic Analysis» 3-nashrini kuzatadi, lekin o‘sha kitobning matnini, mashqlarini yoki isbotlarini ko‘chirmaydi va almashtirmaydi.

---

<a id="en"></a>

# Micro Economics Lab — Microeconomics you question, experiment, and verify with calculation

> Given what you have (constraints), which choice best achieves what you want (objectives), and where do those choices meet to stop the price?

This series rebuilds the author's lecture notes "Microeconomics Lab Version 1 (Enhanced)" CH0–CH07 as **lab commentary pages for non-specialist readers**. The format follows [Bayesian Statistics for Data Scientists](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead the way, while interns Sia and Moa handle the showdown start and verdicts plus lab wrap-ups, and the not-yet-revealed family members X1, X2, and X3 take questions from the gallery.

- **Go to the page:** https://adminmrobo.github.io/micro_economics/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you arrive through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the address to open that language directly.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## View the building — C&C Market Tower (3D)

The first screen on each chapter page is the market tower of the fictional economics institute **C&C (Choice & Constraint)**. One chapter is one lab, and one lab is one floor. The rooms on each floor's plan are the stages of that page: the lobby desk (three-line summary), stages ①②③, the control room (dashboard), the showdown hall, the wrap-up desk, and the archive.

| Floor | Lab | Page |
|---|---|---|
| R | Rooftop live-action practice range | Factory, shop, insurer, and exchange simulators |
| 9F | Final Review Lounge | Final summary and quiz (CH04–CH07) |
| 8F | Information & Contracts Center | CH07 Information Economics |
| 7F | Public policy & taxation lab | CH06 Welfare and Public Economics |
| 6F | Market Clearing & Assets Office | CH05 General Equilibrium and Asset Markets |
| 5F | Strategy & negotiation center | CH04 Games and oligopoly |
| 4M | Midterm Review Lounge | Midterm summary and quiz (CH0–CH03) |
| 4F | Pricing Strategy Lab | CH03 Market Theory |
| 3F | Production & cost headquarters | CH02 Producer theory |
| 2F | Consumer Behavior Lab | CH01 Consumer Theory |
| 1F | Model design studio | CH0 Economic models and mathematical thinking |
| L | Lobby · information desk | Table of contents · view the building (tower.html) |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still get around using the signboards on the right.

## Structure

| Page | Stages ①②③ | Showdown (result) |
|---|---|---|
| [CH0](00_economic_models.en.html) Economic Models and Mathematical Thinking | Fixing and explaining · efficiency and equity · constraints and optimization | Stay to the end to get your money's worth? (Fruit Fly) |
| [CH01](01_consumer_choice.en.html) Consumer Theory | Budget and preferences · optimal choice and demand · price changes and welfare | Fifty-fifty vs. a preference-tailored basket (Fruit Fly) |
| [CH02](02_producer_choice.en.html) Producer Theory | Production function · cost minimization · supply and shutdown | Fifty-fifty vs. least-cost mix (Fruit Fly) |
| [CH03](03_market_power.en.html) Market Theory | Marginal revenue and profit · deadweight loss and regulation · price discrimination | Revenue peak vs. profit peak (Fruit Fly) |
| [Midterm review](03m_midterm_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [CH04](04_game_theory.en.html) Games and Oligopoly | Nash equilibrium · Cournot oligopoly · repetition and cooperation | Cooperation vs. defection at δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.en.html) General Equilibrium and Asset Markets | Exchange and equilibrium · time and interest rates · splitting risk | Half-and-half mixing vs. concentration (AbaBot) |
| [CH06](06_welfare_policy.en.html) Welfare and Public Economics | Total surplus · tax incidence · externalities and Pigouvian tax | Forecasting the tax burden (Fruit Fly) |
| [CH07](07_information.en.html) Information Economics | Value of information · adverse selection and signaling · performance pay | Buy the forecast? (conditional) |
| [Final review](07f_final_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [Practice range](practice/index.en.html) | Factory · shop · insurer · exchange | — |

Each chapter page runs: 3D building → cover → hero → three-line summary → lab family → why this topic → stages ①②③ (one thing to take away · why this method · the formulas the Assistant asks about · everyday and economics analogies · dialogue · experiment · worked solution and limits · work tips · 2 quiz questions) → at-a-glance dashboard → showdown → wrap-up → outro → knowledge index → ontology and bibliography package → footer.

## Accuracy and audit

- We corrected 20 source terms whose meaning was unclear or wrong. The list and the basis are in [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit report) and under "Where we wrote differently from the source" in each page's footer.
- All example values were recalculated. The experimental data are explanatory models of fictional units. CH05 is for education and is not investment advice.
- The 20 image-generation briefs (12 cover, 8 showdown scenes) are based on 16-bit RPG pixel art in a daytime lab and passed prompt audit (P1–P14).

## Files

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Volume 2 — Lecture notes for Varian's Microeconomic Analysis (27 chapters)

- **Go to the page:** https://adminmrobo.github.io/micro_economics/v2/
- These are the lecture notes for the course the author taught using Hal R. Varian's Microeconomic Analysis. The notes were updated three times, in 2005, 2008, and 2011, and the course itself was taught in 2014 and 2015.
- Each chapter: three-stage explanation → **the formula solution re-verified with a graph** (one per stage, 81 in total) → showdown → **a dynamic review dashboard** (at the end of the chapter) → **three Python code-generation AI prompts**.
- Doctor, Assistant (Haru), Fruit Fly Researcher, AbaBot, interns Sia and Moa, and gallery members X1, X2, and X3 appear in every chapter.
- Economics index terms: each chapter carries JEL classification codes (American Economic Association), and every 220 concepts and terms carry a representative JEL code, which is included in the ontology package as `dct:subject`. Wikidata links include only those confirmed with `src/build/link_external.py`.
- Building concept: **The Market** — producer (01–06), consumer (07–12), market (13–16), general equilibrium (17–21), and welfare and information (22–25) zones, zone review r1–r5, the math appendix (26, 27), and the rooftop live-action practice range.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Rebuild

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Put the received covers at `src/build/covers/cover_{key}.webp` (1600×900) and rebuild, and the covers and table-of-contents thumbnails will update.

## Rights

Copyright in the character names, settings, and artwork © Ahn Sangsun (M-Robo Inc.). All rights reserved. Unauthorized copying, modification, distribution, or commercial use is prohibited.
Educational structure reference: ahnboat_lab_explainer, Ahn Sangsun (M-Robo Inc.), CC BY-NC 4.0 International. This notice does not grant any separate license to use the characters.
The chapter order of Volume 2 (version 2) follows the 3rd edition of Hal R. Varian's Microeconomic Analysis, but it does not reproduce or substitute for that book's text, problems, or proofs.

---

<a id="zh"></a>

# 微观经济学研究室——通过提问、实验与计算来确认的微观经济学

> 在拥有的条件（约束）内，怎样的选择最能实现想要的目标（目的）？这些选择相遇时，价格会停在哪里？

本系列将作者的讲义笔记《微观经济学研究室 版本1_强化版》CH0~CH07重新制作为面向非专业读者的**研究室解说页面**。形式与[数据科学家的贝叶斯统计学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)相同。由博士、助手（Haru）、果蝇研究员、算盘宝主持，实习生1西娅、实习生2茉雅负责对决开始与判定及实验整理，尚未公开的家人X1、X2、X3在旁听席提问。

- **直接查看：** https://adminmrobo.github.io/micro_economics/index.zh.html
- 撰文 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。通过译文版地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 查看建筑 — C&C 市场塔（3D）

研究室方面的首屏是虚构经济研究院 **C&C（Choice & Constraint）** 的市场塔。一个区域即一间研究室，一间研究室即一层。楼层平面图中的房间即该处的各个环节（服务台 = 三行摘要、环节 ①②③、指挥室 = 仪表盘、对决厅、整理台、资料室）。

| 层 | 研究室 | 页 |
|---|---|---|
| R | 屋顶实战练习场 | 工厂、商店、保险公司、交易所模拟器 |
| 9F | 期末检查休息室 | 期末总结与测验（CH04~CH07） |
| 8F | 信息·合同中心 | CH07 信息经济学 |
| 7F | 公共政策·税收研究室 | CH06 福利与公共经济 |
| 6F | 市场清算所 · 资产运用室 | CH05 一般均衡与资产市场 |
| 5F | 战略·谈判中心 | CH04 博弈与寡头 |
| 4M | 期中复习休息室 | 期中总结与测验（CH0~CH03） |
| 4F | 定价策略室 | CH03 市场理论 |
| 3F | 生产·成本本部 | CH02 生产者理论 |
| 2F | 消费者行为研究室 | CH01 消费者理论 |
| 1F | 模型设计室 | CH0 经济模型与数学思维 |
| L | 大厅 · 服务台 | 目录 · 查看建筑（tower.html） |

3D 用 three.js（jsdelivr CDN）绘制。加载失败时，仅靠右侧指示牌也能直接移动。

## 构成

| 页 | 环节 ①②③ | 对决（结果） |
|---|---|---|
| [CH0](00_economic_models.zh.html) 经济模型与数学思维 | 固定与解释 · 效率与公平 · 约束与最优化 | 要回本就坚持到底？（果蝇） |
| [CH01](01_consumer_choice.zh.html) 消费者理论 | 预算与偏好 · 最优选择与需求 · 价格变化与福利 | 五五分 vs 偏好定制购物篮（果蝇） |
| [CH02](02_producer_choice.zh.html) 生产者理论 | 生产函数 · 成本最小化 · 供给与停工 | 五五分 vs 最低成本配比（果蝇） |
| [CH03](03_market_power.zh.html) 市场理论 | 边际收益与利润 · 无谓损失与管制 · 价格歧视 | 销售额顶峰 vs 利润顶峰（果蝇） |
| [期中整理](03m_midterm_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [CH04](04_game_theory.zh.html) 博弈与寡头 | 纳什均衡 · 古诺寡头 · 重复与合作 | δ = 0.4 的合作 vs 背离（算盘宝） |
| [CH05](05_general_equilibrium.zh.html) 一般均衡与资产市场 | 交换与均衡 · 时间与利率 · 分散风险 | 五五混合 vs 集中（算盘宝） |
| [CH06](06_welfare_policy.zh.html) 福利与公共经济 | 总剩余 · 税负归宿 · 外部性与庇古税 | 预测税负（果蝇） |
| [CH07](07_information.zh.html) 信息经济学 | 信息的价值 · 逆向选择与信号 · 绩效工资 | 要买预报吗（条件） |
| [期末整理](07f_final_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [实战练习场](practice/index.zh.html) | 工厂 · 商店 · 保险公司 · 交易所 | — |

各章页面：3D 建筑 → 封面 → 主视觉 → 三行摘要 → 研究室成员 → 为什么是这个主题 → 环节 ①②③（带走的一件事 · 为什么用这个方法 · 助手会问的公式 · 日常/经济学比喻 · 对话 · 实验 · 解答与局限 · 工作技巧 · 测验 2）→ 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

## 准确性与审计

- 已修正 20 处含义不清或有误的原始资料术语。清单与依据见 [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（审计报告）以及各页页脚的“与原始资料不同之处”。
- 所有示例值均已重新计算，实验数据是虚构单位的说明用模型。CH05 仅供教育用途，不构成投资建议。
- 图像说明 20 张（封面 12 · 对决场景 8）以 16 位 RPG 像素艺术、白天研究室为基准，并已通过提示词审计（P1~P14）。

## 文件

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 第2卷 —— Varian《Microeconomic Analysis》讲义笔记（27章）

- **直接查看：** https://adminmrobo.github.io/micro_economics/v2/
- 这是作者以 Hal R. Varian《Microeconomic Analysis》进行授课的讲义笔记。笔记于2005、2008、2011年三次更新，实际授课使用于2014、2015年。
- 每章：3步说明 → **用图形重新验证公式推导**（每步1个，共81个）→ 对决 → **复习用动态仪表盘**（章末）→ **Python 代码生成 AI 提示词 3个**。
- 博士、助手（Haru）、果蝇研究员、算盘宝，以及实习生1西娅、实习生2茉雅，旁听席的 X1、X2、X3 在每一章出场。
- 经济学索引词：每章标注 JEL 分类代码（美国经济学会），每 220 个概念·术语标注一个代表性 JEL 代码，并以 `dct:subject` 收入本体包。维基数据链接仅收录经 `src/build/link_external.py` 确认的项目。
- 建筑概念：**The Market（更马克特）**——生产者（01~06）、消费者（07~12）、市场（13~16）、一般均衡（17~21）、福利·信息（22~25）区域与区域检查 r1~r5、数学附录（26·27）、屋顶实战练习场。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## 重新构建

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

收到的封面放入 `src/build/covers/cover_{键}.webp`（1600×900）后重新构建，封面与目录缩略图即会更新。

## 版权

角色名称、设定与图像 © 安相善（M-Robo 公司）。保留所有权利。禁止未经许可的复制、修改、传播与商业使用。
教育结构参考：ahnboat_lab_explainer，安相善（M-Robo 公司），署名-非商业 4.0 国际。本声明不向角色授予额外使用权。
第2卷（版本2）的章节编排遵循 Hal R. Varian《Microeconomic Analysis》第3版，但不搬运或替代该书的正文、习题与证明。

---

<a id="ja"></a>

# Bibōgaku kenkyūshitsu — shitsumon shi, jikken shi, keisan de kakunin suru bibōgaku

> Motteiru mono (seiyaku) no naka de, hoshii mono (mokuteki) o mottomo yoku kanaeru sentaku wa nani de, sono sentaku ga atsumaru to kakaku wa doko de tomaru no ka?

著者の講義ノート「ミクロ経済学研究室 バージョン1_強化版」CH0〜CH07を**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。形式は[データサイエンティストのためのベイズ統計学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)と同じです。博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットが進行し、インターン1のシア・インターン2のモアが対決の開始・判定と実験の整理を、まだ公開されていない家族X1・X2・X3が傍聴席で質問を担当します。

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/index.ja.html
- 文 · 安相宣（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — C&Cマーケットタワー（3D）

章の最初の画面は架空の経済研究院 **C&C（Choice & Constraint）** のマーケットタワーです。章一つが研究室一つ、研究室一つが一つの階です。階の平面図の部屋がそのページの段階（案内デスク＝3行要約、段階①②③、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）になります。

| 階 | 研究室 | ページ |
|---|---|---|
| R | 屋上の実戦練習場 | 工場・店・保険会社・取引所のシミュレーター |
| 9F | 期末点検ラウンジ | 期末の要約整理とクイズ（CH04〜CH07） |
| 8F | 情報・契約センター | CH07 情報経済学 |
| 7F | 公共政策・税制研究室 | CH06 厚生と公共経済 |
| 6F | 市場清算所・資産運用室 | CH05 一般均衡と資産市場 |
| 5F | 戦略・交渉センター | CH04 ゲームと寡占 |
| 4M | 中間点検ラウンジ | 中間の要約整理とクイズ（CH0〜CH03） |
| 4F | 価格戦略室 | CH03 市場理論 |
| 3F | 生産・原価本部 | CH02 生産者理論 |
| 2F | 消費者行動研究室 | CH01 消費者理論 |
| 1F | モデル設計室 | CH0 経済モデルと数学的思考 |
| L | ロビー · 案内デスク | 目次 · 建物を見る（tower.html） |

3DはThree.js（jsdelivr CDN）で描きます。読み込めない場合も右の案内板だけでそのまま移動できます。

## 構成

| ページ | 段階 ①②③ | 対決（結果） |
|---|---|---|
| [CH0](00_economic_models.ja.html) 経済モデルと数学的思考 | 固定と説明 · 効率と公平 · 制約と最適化 | 元を取るなら最後まで？（ショウジョウバエ） |
| [CH01](01_consumer_choice.ja.html) 消費者理論 | 予算と選好 · 最適選択と需要 · 価格変化と厚生 | 半々 vs 好み合わせの買い物かご（ショウジョウバエ） |
| [CH02](02_producer_choice.ja.html) 生産者理論 | 生産関数 · 費用最小化 · 供給と操業停止 | 半々 vs 最小費用の配合（ショウジョウバエ） |
| [CH03](03_market_power.ja.html) 市場理論 | 限界収入と利潤 · 死重損失と規制 · 価格差別 | 売上の頂点 vs 利潤の頂点（ショウジョウバエ） |
| [中間整理](03m_midterm_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [CH04](04_game_theory.ja.html) ゲームと寡占 | ナッシュ均衡 · クールノー寡占 · 反復と協調 | δ = 0.4の協調 vs 逸脱（アバボット） |
| [CH05](05_general_equilibrium.ja.html) 一般均衡と資産市場 | 交換と均衡 · 時間と利子率 · リスクの分散 | 半々に混ぜる vs 集中（アバボット） |
| [CH06](06_welfare_policy.ja.html) 厚生と公共経済 | 総余剰 · 税の帰着 · 外部性とピグー税 | 税負担の予測（ショウジョウバエ） |
| [CH07](07_information.ja.html) 情報経済学 | 情報の価値 · 逆選択とシグナリング · 成果報酬 | 予報を買うか（条件付き） |
| [期末整理](07f_final_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [実戦練習場](practice/index.ja.html) | 工場 · 店 · 保険会社 · 取引所 | — |

各章のページ：3D建物 → 表紙 → ヒーロー → 3行要約 → 研究室の家族 → なぜこのテーマか → 段階①②③（持ち帰る一つ · なぜこの方法 · 助手が聞く数式 · 日常・経済学のたとえ · 会話 · 実験 · 解き方と限界 · 業務のコツ · クイズ2） → 一目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

## 正確性と監査

- 意味が不明確または誤っていた原資料の用語20件を正しました。一覧と根拠は [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（監査報告書）と各ページのフッター「原資料と違えて書いた箇所」にあります。
- すべての例示値は再計算しており、実験データは架空単位の説明用モデルです。CH05は教育用であり、投資助言ではありません。
- 絵の指示文20枚（表紙12 · 対決場面8）は16ビットRPGのドット絵・昼の研究室を基準にしており、プロンプト監査（P1〜P14）を通過しています。

## ファイル

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2巻 — Varian『Microeconomic Analysis』講義ノート（27章）

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/v2/
- 著者がHal R. Varian『Microeconomic Analysis』で行った講義の講義ノートです。ノートは2005・2008・2011年に三度更新し、実際の講義では2014・2015年に使用しました。
- 章ごと：3段階の説明 → **数式の解きを図で再検証**（段階ごとに1つ、計81個） → 対決 → **復習用の動的ダッシュボード**（章末） → **Pythonコードを生成するAIプロンプト3つ**。
- 博士・助手（ハル）・ショウジョウバエ研究員・アバボットと、インターン1のシア・インターン2のモア、傍聴席のX1・X2・X3がすべての章に登場します。
- 経済学の索引語：章ごとにJEL分類コード（米国経済学会）を付け、概念・用語220ごとに代表のJELコードを付けました。オントロジー・パッケージには `dct:subject` として入ります。ウィキデータとの連携は `src/build/link_external.py` で確認したものだけを載せています。
- 建物のコンセプト：**The Market（ザ・マーケット）** — 生産者（01〜06）・消費者（07〜12）・市場（13〜16）・一般均衡（17〜21）・厚生と情報（22〜25）のエリアと、エリア点検 r1〜r5、数学付録（26・27）、屋上の実戦練習場。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## もう一度ビルドする

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

受け取った表紙は `src/build/covers/cover_{キー}.webp`（1600×900）として入れ、もう一度ビルドすると表紙と目次のサムネイルが変わります。

## 権利

キャラクターの名前・設定・絵 © 安相宣（(株)M-Robo）。すべての権利を保有。無断での複製・改変・配布・商業利用は禁止です。
教育構成の参考：ahnboat_lab_explainer、安相宣（(株)M-Robo）、CC BY-NC 4.0 国際。この表示はキャラクターに別途の利用権を与えるものではありません。
2巻（バージョン2）の章の並びは Hal R. Varian『Microeconomic Analysis』第3版に従いますが、その本の本文・問題・証明を写したり代わりにしたりするものではありません。

---

<a id="uz"></a>

# Mikroiqtisodiyot tadqiqot xonasi — savol bering, tajriba qiling, hisob-kitob bilan tekshiring

> Bizda bor narsa (cheklov) doirasida xohlaganimizga (maqsad) eng yaxshi erishadigan tanlov qanday va bu tanlovlar uchrashganda narx qayerda to'xtaydi?

Muallifning «Mikroiqtisodiyot tadqiqot xonasi versiya1_kuchaytirilgan» ma’ruza konspekti CH0–CH07 **iqtisodiy bo‘lmagan o‘quvchilar uchun tadqiqot xonasi sharhi** sifatida qayta yaratilgan seriya. Shakli [Data scientistlar uchun Bayes statistikasi](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/) bilan bir xil. Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot boshqaradi; stajyor 1 Sia va stajyor 2 Moa bellashuvni boshlash va hukm, tajriba xulosasini olib boradi, hali ochilmagan oila a’zolari X1·X2·X3 tomoshabin o‘rindig‘idan savol beradi.

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/index.uz.html
- Muallif — Ahn Sangsun ((Ltd.) M-Robo rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko‘riladi.

- Tanlash: ekranning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avto-o‘tish: koreyscha sahifaga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi versiyaga o‘tiladi. Tarjima manzili bilan kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni ko‘rish — C&C Market Tower (3D)

Bobdagi birinchi ekran tasavvuriy iqtisodiy tadqiqot instituti **C&C (Choice & Constraint)**ning bozor minorasi. Bir bob — bir tadqiqot xonasi, bir tadqiqot xonasi — bir qavat. Qavat rejasidagi xona o‘sha bosqich (qabulxona = 3 qatorli xulosa, bosqichlar ①②③, boshqaruv xonasi = boshqaruv paneli, bellashuv zali, xulosa stoli, ma’lumotlar xonasi).

| qavat | tadqiqot xonasi | bet |
|---|---|---|
| R | Tomdagi amaliy mashg‘ulot maydoni | Zavod · do‘kon · sug‘urta kompaniyasi · birja simulyatori |
| 9F | Yakuniy nazorat lounji | Yakuniy xulosa va test (CH04–CH07) |
| 8F | Axborot va shartnoma markazi | CH07 Axborot iqtisodiyoti |
| 7F | Davlat siyosati va soliq tadqiqoti xonasi | CH06 Farovonlik va jamoat iqtisodiyoti |
| 6F | Bozor kliring markazi · aktivlar boshqarmasi | CH05 Umumiy muvozanat va aktivlar bozori |
| 5F | Strategiya va muzokara markazi | CH04 O‘yinlar va oligopoliya |
| 4M | Oraliq nazorat lounji | Oraliq xulosa va test (CH0–CH03) |
| 4F | Narx strategiyasi xonasi | CH03 Bozor nazariyasi |
| 3F | Ishlab chiqarish va xarajat boshqarmasi | CH02 Ishlab chiqaruvchi nazariyasi |
| 2F | Iste’molchi xatti-harakati tadqiqot xonasi | CH01 Iste’molchi nazariyasi |
| 1F | Model loyihalash xonasi | CH0 Iqtisodiy modellar va matematik fikrlash |
| L | Lobbi · qabulxona | Mundarija · binoni ko‘rish (tower.html) |

3D three.js (jsdelivr CDN) orqali chiziladi. Yuklanmasa, o‘ngdagi yo‘nalish taxtasi bilan shu tarzda harakatlanish mumkin.

## Tuzilma

| bet | Bosqichlar ①②③ | Bellashuv (natija) |
|---|---|---|
| [CH0](00_economic_models.uz.html) Iqtisodiy modellar va matematik fikrlash | Qotirish va tushuntirish · samaradorlik va adolat · cheklov va optimallashtirish | Sarmoyani qaytarib olish uchun oxirigacha? (meva pashshasi) |
| [CH01](01_consumer_choice.uz.html) Iste’molchi nazariyasi | Byudjet va afzallik · optimal tanlov va talab · narx o‘zgarishi va farovonlik | Yarim-yarim va afzallikka mos savat (meva pashshasi) |
| [CH02](02_producer_choice.uz.html) Ishlab chiqaruvchi nazariyasi | Ishlab chiqarish funksiyasi · xarajatni minimallashtirish · taklif va faoliyatni to‘xtatish | Yarim-yarim va eng kam xarajatli aralashma (meva pashshasi) |
| [CH03](03_market_power.uz.html) Bozor nazariyasi | Chegaraviy tushum va foyda · sof yo‘qotish va tartibga solish · narx diskriminatsiyasi | Savdo cho‘qqisi va foyda cho‘qqisi (meva pashshasi) |
| [Oraliq xulosa](03m_midterm_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [CH04](04_game_theory.uz.html) O‘yinlar va oligopoliya | Nash muvozanati · Kurno oligopoliyasi · takrorlanish va hamkorlik | δ = 0,4 da hamkorlik va og‘ish (AbaBot) |
| [CH05](05_general_equilibrium.uz.html) Umumiy muvozanat va aktivlar bozori | Ayirboshlash va muvozanat · vaqt va foiz stavkasi · xavfni taqsimlash | Yarim-yarim aralashtirish yoki bir joyga to‘plash (AbaBot) |
| [CH06](06_welfare_policy.uz.html) Farovonlik va davlat iqtisodiyoti | Jami ortiqcha · soliq yuki · tashqi ta’sir va Pigu solig‘i | Soliq yukini oldindan hisoblash (meva pashshasi) |
| [CH07](07_information.uz.html) Axborot iqtisodiyoti | Axborotning qiymati · salbiy tanlov va signal · mukofot tizimi | Prognozni sotib olaymi (shartli) |
| [Yakuniy xulosa](07f_final_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [Amaliy mashg‘ulot maydoni](practice/index.uz.html) | Zavod · do‘kon · sug‘urta kompaniyasi · birja | — |

Har bir bob sahifasi: 3D bino → muqova → kirish → 3 qatorli xulosa → tadqiqot xonasi a’zolari → nega bu mavzu → bosqichlar ①②③ (bir asosiy narsa · nega bu usul · yordamchi so‘raydigan formula · kundalik/iqtisodiy o‘xshatish · suhbat · tajriba · yechim va cheklov · ish uchun maslahat · 2 ta test) → bir qarashda boshqaruv paneli → bellashuv → xulosa → yakun → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

## Aniqlik va audit

- Manba atamalaridan noaniq yoki noto‘g‘ri bo‘lgan 20 ta atama tuzatildi. Ro‘yxat va asoslari [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit hisoboti) va har bir sahifa pastidagi «manbadan farqli yozilgan joylar» bo‘limida.
- Barcha misol qiymatlar qayta hisoblandi; tajriba ma’lumotlari — tasavvuriy birlik uchun tushuntirish modeli. CH05 o‘quv maqsadida, investitsiya bo‘yicha maslahat emas.
- Rasm ko‘rsatmalari 20 ta (muqova 12 · bellashuv sahnasi 8) 16-bit RPG piksel-art va kunduzgi tadqiqot xonasi uslubida, prompt audit (P1–P14) dan o‘tgan.

## Fayllar

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2-kitob — Varian «Microeconomic Analysis» ma’ruza konspekti (27 bob)

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/v2/
- Muallif Hal R. Varian «Microeconomic Analysis» bo‘yicha olib borgan dars konspekti. Konspekt 2005, 2008 va 2011 yillarda uch marta yangilangan, haqiqiy darslarda 2014 va 2015 yillarda foydalanilgan.
- Har bobda: 3 bosqichli tushuntirish → **formula yechimini grafikda qayta tekshirish** (har bosqichda 1 ta, jami 81 ta) → bellashuv → **takrorlash uchun dinamik boshqaruv paneli** (bob oxirida) → **Python kod yaratuvchi AI uchun 3 ta prompt**.
- Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi, AbaBot, stajyor 1 Sia va stajyor 2 Moa, tomoshabin o‘rindig‘idagi X1·X2·X3 har bobda ishtirok etadi.
- Iqtisodiy atamalar indeksi: har bobda JEL tasnif kodi (AQSh iqtisodiyot assotsiatsiyasi), har 220 ta tushuncha/atamaga bitta vakillik JEL kodi berilgan va ontologiya to‘plamida `dct:subject` sifatida kiradi. Wikidata bog‘lanishlari faqat `src/build/link_external.py` bilan tekshirilganlari kiritilgan.
- Bino konsepsiyasi: **The Market (Bozor)** — ishlab chiqaruvchi (01–06), iste’molchi (07–12), bozor (13–16), umumiy muvozanat (17–21), farovonlik va axborot (22–25) hududlari, hudud nazorati r1–r5, matematik ilova (26·27) va tomdagi amaliy mashg‘ulot maydoni.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Qayta yig‘ish

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Olingan muqova `src/build/covers/cover_{kalit}.webp` (1600×900) ko‘rinishida joylansa va qayta yig‘ilsa, muqova va mundarija miniatyuralari almashadi.

## Huquqlar

Personajlar nomi, sozlamalari va rasmlar © Ahn Sangsun ((Ltd.) M-Robo). Barcha huquqlar himoyalangan. Ruxsatsiz nusxalash, o‘zgartirish, tarqatish va tijorat maqsadida foydalanish taqiqlanadi.
Ta’lim tuzilmasi uchun manba: ahnboat_lab_explainer, Ahn Sangsun ((Ltd.) M-Robo), Attribution-NonCommercial 4.0 International. Bu eslatma personajlarga alohida foydalanish huquqi bermaydi.
2-kitob (versiya 2) boblar tartibi Hal R. Varian «Microeconomic Analysis» 3-nashrini kuzatadi, lekin o‘sha kitobning matnini, mashqlarini yoki isbotlarini ko‘chirmaydi va almashtirmaydi.

---

<a id="ru"></a>

# Лаборатория микроэкономики — микроэкономика, которую проверяют вопросами, экспериментами и расчётами

> Какой выбор лучше всего достигает цели (желаемого) в рамках имеющегося (ограничений), и где останавливается цена, когда такие выборы встречаются?

Это серия **страниц-разборов для читателей без экономического образования**, переработанных из лекционных конспектов автора «Лаборатория микроэкономики, версия 1 (расширенная)», главы CH0–CH07. Формат совпадает с [Байесовской статистикой для data scientist](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; стажёры 1 Сия и 2 Моа объявляют начало поединка и вердикт, а члены семьи X1, X2, X3, которые ещё не раскрыты, задают вопросы из зала.

- **Открыть:** https://adminmrobo.github.io/micro_economics/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню вверху страницы — окно выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` — и страница откроется сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Смотреть здание — Торговая башня C&C (3D)

Первый экран раздела — Торговая башня вымышленного экономического института **C&C (Choice & Constraint)**. Одна глава — одна лаборатория, одна лаборатория — один этаж. Комнаты на плане этажа — это этапы страницы (стойка справки = сводка в 3 строки, этапы ①②③, пункт управления = дашборд, зал поединка, стол итогов, читальный зал).

| Этаж | Лаборатория | Страница |
|---|---|---|
| R | Крыша: тренировочный полигон | Симулятор фабрики, магазина, страховой компании и биржи |
| 9F | Комната итогового повторения | Итоговое резюме и квиз (CH04–CH07) |
| 8F | Центр информации и контрактов | CH07 Экономика информации |
| 7F | Лаборатория государственной политики и налогов | CH06 Благосостояние и государственные экономики |
| 6F | Рыночный клиринговый центр · управление активами | CH05 Общее равновесие и рынки активов |
| 5F | Центр стратегии и переговоров | CH04 Игры и олигополия |
| 4M | Лаунж для промежуточного контроля | Промежуточное резюме и квиз (CH0–CH03) |
| 4F | Ценовая стратегия | CH03 Теория рынка |
| 3F | Блок производства и издержек | CH02 Теория производителя |
| 2F | Лаборатория поведения потребителей | CH01 Теория потребителя |
| 1F | Лаборатория моделирования | CH0 Экономические модели и математическое мышление |
| L | Холл · стойка справки | Оглавление · смотреть здание (tower.html) |

3D рисуется с помощью three.js (CDN jsdelivr). Если не загрузилось, можно перемещаться только по указателям справа.

## Состав

| Страница | Этапы ①②③ | Поединок (результат) |
|---|---|---|
| [CH0](00_economic_models.ru.html) Экономические модели и математическое мышление | Фиксация и объяснение · эффективность и справедливость · ограничения и оптимизация | Надо ли ждать до конца, чтобы окупить? (дрозофила) |
| [CH01](01_consumer_choice.ru.html) Теория потребителя | Бюджет и предпочтения · оптимальный выбор и спрос · изменение цены и благосостояние | Пополам против корзины по предпочтениям (дрозофила) |
| [CH02](02_producer_choice.ru.html) Теория производителя | Производственная функция · минимизация издержек · предложение и остановка производства | Пополам против смеси с минимальными издержками (дрозофила) |
| [CH03](03_market_power.ru.html) Теория рынка | Предельный доход и прибыль · чистые потери и регулирование · ценовая дискриминация | Вершина выручки против вершины прибыли (дрозофила) |
| [Промежуточный обзор](03m_midterm_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [CH04](04_game_theory.ru.html) Игры и олигополия | Равновесие Нэша · олигополия Курно · повторение и сотрудничество | Сотрудничество против отклонения при δ = 0.4 (АбаБот) |
| [CH05](05_general_equilibrium.ru.html) Общее равновесие и рынки активов | Обмен и равновесие · время и процентная ставка · разделение риска | Смешать пополам против концентрации (АбаБот) |
| [CH06](06_welfare_policy.ru.html) Благосостояние и государственный сектор | Совокупный излишек · налоговое бремя · экстерналии и пигувианский налог | Прогноз налогового бремени (дрозофила) |
| [CH07](07_information.ru.html) Экономика информации | Ценность информации · неблагоприятный отбор и сигналы · вознаграждение за результат | Покупать ли прогноз (условно) |
| [Итоговый обзор](07f_final_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [Тренировочный полигон](practice/index.ru.html) | Фабрика · магазин · страховая · биржа | — |

Страница каждой главы: 3D-здание → обложка → герой → сводка в 3 строки → члены лаборатории → почему эта тема → этапы ①②③ (одно, что стоит унести · почему этот метод · формулы, о которых спрашивает ассистент · бытовые и экономические аналогии · диалог · эксперимент · разбор и ограничения · рабочие советы · 2 вопроса викторины) → дашборд «на одном экране» → поединок → итоги → outro → индекс знаний → пакет онтологии и библиографии → подвал.

## Точность и аудит

- Исправлено 20 терминов первоисточника, которые были непонятны или неверны. Список и обоснования — в [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (отчёт аудита) и в разделе «Где мы писали иначе, чем в первоисточнике» в подвале каждой страницы.
- Все примерные значения пересчитаны заново; экспериментальные данные — это объяснительные модели вымышленных единиц. CH05 — учебный материал, не инвестиционная консультация.
- 20 изображений-инструкций (обложки 12 · сцены поединка 8) выполнены в стиле 16-битного RPG-пиксель-арта и дневной лаборатории; пройден аудит промптов (P1–P14).

## Файлы

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Том 2 — Конспект лекций по «Microeconomic Analysis» Хэла Р. Вэриана (27 глав)

- **Открыть:** https://adminmrobo.github.io/micro_economics/v2/
- Конспекты курса, который автор вёл по «Microeconomic Analysis» Хэла Р. Вэриана. Конспект обновлялся три раза — в 2005, 2008 и 2011 годах; на реальных занятиях использовался в 2014 и 2015 годах.
- В каждой главе: объяснение в 3 шага → **проверка решения формулы графиком** (по одному на шаг, всего 81) → поединок → **динамический дашборд для повторения** (в конце главы) → **3 промпта для генеративного ИИ, пишущего код на Python**.
- Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот, стажёры 1 Сия и 2 Моа, а также X1, X2, X3 в зале присутствуют в каждой главе.
- Ключевые слова экономики: в каждой главе есть код классификации JEL (Американская экономическая ассоциация); к каждым 220 понятиям и терминам прикреплён основной код JEL, который попадает в пакет онтологии как `dct:subject`. Связи с Викиданными включаем только после проверки через `src/build/link_external.py`.
- Концепция здания: **The Market** — зоны производителей (01–06), потребителей (07–12), рынка (13–16), общего равновесия (17–21), благосостояния и информации (22–25), зоны проверки r1–r5, математическое приложение (26, 27) и тренировочный полигон на крыше.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Пересборка

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Полученные обложки кладутся в `src/build/covers/cover_{ключ}.webp` (1600×900); после пересборки обновятся обложки и миниатюры оглавления.

## Права

Имена персонажей, сюжет и иллюстрации © Ан Сансон (M-Robo). Все права защищены. Запрещены несанкционированное копирование, изменение, распространение и коммерческое использование.
Ссылка на учебный материал: ahnboat_lab_explainer, Ан Сансон (M-Robo), лицензия CC BY-NC 4.0. Эта заметка не предоставляет отдельного права на использование персонажей.
Порядок глав во втором томе (версия 2) следует третьему изданию «Microeconomic Analysis» Хэла Р. Вэриана, но не переносит и не заменяет текст, задачи или доказательства этой книги.

---

<a id="vi"></a>

# Phòng thí nghiệm Kinh tế vi mô — Kinh tế vi mô qua đặt câu hỏi, làm thí nghiệm và kiểm chứng bằng tính toán

> Trong những gì có (ràng buộc), lựa chọn nào đạt được điều mong muốn (mục tiêu) tốt nhất, và khi các lựa chọn đó gặp nhau, giá dừng lại ở đâu?

Đây là loạt bài giải thích phòng thí nghiệm **cho độc giả không chuyên**, làm lại từ giáo trình của tác giả 「Phòng thí nghiệm kinh tế vi mô, bản 1_bản nâng cao」 CH0~CH07. Hình thức giống [Thống kê Bayes cho nhà khoa học dữ liệu](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; thực tập sinh 1 Sia và thực tập sinh 2 Moa lo phần mở đầu đối đầu, tuyên bố kết quả và tổng kết thí nghiệm; những thành viên X1, X2, X3 chưa công bố đảm nhận câu hỏi từ khán đài.

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu tượng 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn vào bằng địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Tháp chợ C&C (3D)

Màn hình đầu tiên của phần chợ là Tháp chợ của viện nghiên cứu kinh tế hư cấu **C&C (Choice & Constraint)**. Mỗi chợ là một phòng thí nghiệm, mỗi phòng thí nghiệm là một tầng. Các phòng trong mặt bằng tầng chính là các bước của trang đó (bàn hướng dẫn = tóm tắt 3 dòng, bước ①②③, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, thư viện).

| tầng | phòng thí nghiệm | trang |
|---|---|---|
| R | Sân thực hành trên sân thượng | Trình mô phỏng nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch |
| 9F | Sảnh kiểm tra cuối kỳ | Tổng kết và câu hỏi trắc nghiệm cuối kỳ (CH04~CH07) |
| 8F | Trung tâm thông tin·hợp đồng | CH07 Kinh tế học thông tin |
| 7F | Phòng nghiên cứu chính sách công·thuế | CH06 Phúc lợi và kinh tế công cộng |
| 6F | Trung tâm thanh toán thị trường · Phòng quản lý tài sản | CH05 Cân bằng tổng quát và thị trường tài sản |
| 5F | Trung tâm chiến lược·đàm phán | CH04 Trò chơi và độc quyền nhóm |
| 4M | Phòng nghỉ kiểm tra giữa kỳ | Tổng kết và câu hỏi trắc nghiệm giữa kỳ (CH0~CH03) |
| 4F | Pricing Strategy Office | CH03 Lý thuyết thị trường |
| 3F | Trụ sở sản xuất·chi phí | CH02 Lý thuyết sản xuất |
| 2F | Phòng nghiên cứu hành vi tiêu dùng | CH01 Lý thuyết người tiêu dùng |
| 1F | Phòng thiết kế mô hình | CH0 Mô hình kinh tế và tư duy toán học |
| L | Sảnh · bàn hướng dẫn | Mục lục · xem tòa nhà (tower.html) |

3D được vẽ bằng three.js (jsdelivr CDN). Nếu không tải được, bạn vẫn có thể di chuyển chỉ bằng bảng hướng dẫn bên phải.

## Cấu trúc

| trang | Bước ①②③ | Đối đầu (kết quả) |
|---|---|---|
| [CH0](00_economic_models.vi.html) Mô hình kinh tế và tư duy toán học | Cố định và giải thích · hiệu quả và công bằng · ràng buộc và tối ưu hóa | Muốn gỡ vốn thì phải chơi đến cùng? (Ruồi giấm) |
| [CH01](01_consumer_choice.vi.html) Lý thuyết người tiêu dùng | Ngân sách và sở thích · lựa chọn tối ưu và cầu · thay đổi giá và phúc lợi | Giỏ hàng chia đôi vs giỏ hàng theo sở thích (Ruồi giấm) |
| [CH02](02_producer_choice.vi.html) Lý thuyết người sản xuất | Hàm sản xuất · tối thiểu hóa chi phí · cung và ngừng hoạt động | Chia đôi vs phối trộn chi phí tối thiểu (Ruồi giấm) |
| [CH03](03_market_power.vi.html) Lý thuyết thị trường | Doanh thu biên và lợi nhuận · tổn thất vô ích và điều tiết · phân biệt giá | Đỉnh doanh thu vs đỉnh lợi nhuận (Ruồi giấm) |
| [Tổng kết giữa kỳ](03m_midterm_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [CH04](04_game_theory.vi.html) Trò chơi và độc quyền nhóm | Cân bằng Nash · độc quyền Cournot · lặp lại và hợp tác | Hợp tác vs đi lệch với δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.vi.html) Cân bằng tổng quát và thị trường tài sản | Trao đổi và cân bằng · thời gian và lãi suất · chia sẻ rủi ro | Trộn chia đôi vs tập trung (AbaBot) |
| [CH06](06_welfare_policy.vi.html) Phúc lợi và kinh tế công | Tổng thặng dư · đổ gánh thuế · ngoại部性 và thuế Pigou | Dự đoán gánh nặng thuế (Ruồi giấm) |
| [CH07](07_information.vi.html) Kinh tế học thông tin | Giá trị của thông tin · lựa chọn đối nghịch và tín hiệu · tiền thưởng theo kết quả | Có mua dự báo không (có điều kiện) |
| [Tổng kết cuối kỳ](07f_final_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [Sân thực hành](practice/index.vi.html) | Nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch | — |

Mỗi trang chương: tòa nhà 3D → bìa → phần mở đầu → tóm tắt 3 dòng → các thành viên phòng thí nghiệm → vì sao chủ đề này → bước ①②③ (điều cần mang về · vì sao dùng phương pháp này · công thức trợ lý hỏi · ví dụ đời thường/kinh tế · hội thoại · thí nghiệm · lời giải và giới hạn · mẹo nghiệp vụ · 2 câu trắc nghiệm) → bảng điều khiển tổng quan → đối đầu → tổng kết → kết thúc → chỉ mục tri thức → gói bản thể học·thư mục → chân trang.

## Độ chính xác và kiểm toán

- Đã sửa 20 thuật ngữ dữ liệu gốc mơ hồ hoặc sai. Danh sách và căn cứ nằm trong [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (báo cáo kiểm toán) và mục "Chỗ viết khác với dữ liệu gốc" ở chân trang từng trang.
- Tất cả giá trị ví dụ đã được tính lại; dữ liệu thí nghiệm là mô hình minh họa cho đơn vị hư cấu. CH05 mang tính giáo dục và không phải tư vấn đầu tư.
- 20 chỉ dẫn hình ảnh (12 bìa · 8 cảnh đối đầu) theo phong cách pixel art RPG 16-bit · phòng thí nghiệm ban ngày, đã vượt qua kiểm toán prompt (P1~P14).

## Tệp

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Tập 2 — Giáo trình Varian 『Microeconomic Analysis』 (27 chương)

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/v2/
- Đây là giáo trình của bài giảng do tác giả thực hiện theo 『Microeconomic Analysis』 của Hal R. Varian. Giáo trình được cập nhật ba lần vào 2005, 2008, 2011, và được dùng trong lớp học thực tế vào 2014, 2015.
- Mỗi chương: giải thích 3 bước → **kiểm chứng lời giải toán bằng đồ thị** (mỗi bước 1 hình, tổng 81 hình) → đối đầu → **bảng điều khiển động để ôn tập** (cuối chương) → **3 prompt AI sinh mã Python**.
- Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh 1 Sia, thực tập sinh 2 Moa và X1, X2, X3 ở khán đài xuất hiện trong mọi chương.
- Mã phân loại kinh tế: mỗi chương có mã phân loại JEL (Hiệp hội Kinh tế học Hoa Kỳ), mỗi 220 khái niệm·thuật ngữ được gắn một mã JEL tiêu biểu và đưa vào gói bản thể học dưới dạng `dct:subject`. Liên kết Wikidata chỉ đưa vào những liên kết đã được kiểm tra bằng `src/build/link_external.py`.
- Ý tưởng tòa nhà: **The Market (Chợ)** — khu sản xuất (01~06), tiêu dùng (07~12), thị trường (13~16), cân bằng tổng quát (17~21), phúc lợi·thông tin (22~25), các khu điểm kiểm tra r1~r5, phụ lục toán (26·27), và sân thực hành trên sân thượng.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Cách dựng lại

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Đặt ảnh bìa nhận được vào `src/build/covers/cover_{khóa}.webp` (1600×900) rồi dựng lại, bìa và ảnh thu nhỏ trong mục lục sẽ thay đổi.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và tranh © Ahn Sangsun (M-Robo). Bảo lưu mọi quyền. Cấm sao chép, sửa đổi, phân phối hoặc sử dụng thương mại khi chưa được phép.
Tham khảo cấu trúc giáo dục: ahnboat_lab_explainer, Ahn Sangsun (M-Robo), Ghi công–Phi thương mại 4.0 Quốc tế. Thông báo này không cấp quyền sử dụng riêng cho nhân vật.
Trình tự chương của tập 2 (phiên bản 2) theo ấn bản thứ 3 của Hal R. Varian 『Microeconomic Analysis』, nhưng không sao chép hay thay thế nội dung, bài tập hay chứng minh của cuốn sách đó.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория микроэкономики — микроэкономика, которую проверяют вопросами, экспериментами и расчётами

> Какой выбор лучше всего достигает цели (желаемого) в рамках имеющегося (ограничений), и где останавливается цена, когда такие выборы встречаются?

Это серия **страниц-разборов для читателей без экономического образования**, переработанных из лекционных конспектов автора «Лаборатория микроэкономики, версия 1 (расширенная)», главы CH0–CH07. Формат совпадает с [Байесовской статистикой для data scientist](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; стажёры 1 Сия и 2 Моа объявляют начало поединка и вердикт, а члены семьи X1, X2, X3, которые ещё не раскрыты, задают вопросы из зала.

- **Открыть:** https://adminmrobo.github.io/micro_economics/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню вверху страницы — окно выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` — и страница откроется сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Смотреть здание — Торговая башня C&C (3D)

Первый экран раздела — Торговая башня вымышленного экономического института **C&C (Choice & Constraint)**. Одна глава — одна лаборатория, одна лаборатория — один этаж. Комнаты на плане этажа — это этапы страницы (стойка справки = сводка в 3 строки, этапы ①②③, пункт управления = дашборд, зал поединка, стол итогов, читальный зал).

| Этаж | Лаборатория | Страница |
|---|---|---|
| R | Крыша: тренировочный полигон | Симулятор фабрики, магазина, страховой компании и биржи |
| 9F | Комната итогового повторения | Итоговое резюме и квиз (CH04–CH07) |
| 8F | Центр информации и контрактов | CH07 Экономика информации |
| 7F | Лаборатория государственной политики и налогов | CH06 Благосостояние и государственные экономики |
| 6F | Рыночный клиринговый центр · управление активами | CH05 Общее равновесие и рынки активов |
| 5F | Центр стратегии и переговоров | CH04 Игры и олигополия |
| 4M | Лаунж для промежуточного контроля | Промежуточное резюме и квиз (CH0–CH03) |
| 4F | Ценовая стратегия | CH03 Теория рынка |
| 3F | Блок производства и издержек | CH02 Теория производителя |
| 2F | Лаборатория поведения потребителей | CH01 Теория потребителя |
| 1F | Лаборатория моделирования | CH0 Экономические модели и математическое мышление |
| L | Холл · стойка справки | Оглавление · смотреть здание (tower.html) |

3D рисуется с помощью three.js (CDN jsdelivr). Если не загрузилось, можно перемещаться только по указателям справа.

## Состав

| Страница | Этапы ①②③ | Поединок (результат) |
|---|---|---|
| [CH0](00_economic_models.ru.html) Экономические модели и математическое мышление | Фиксация и объяснение · эффективность и справедливость · ограничения и оптимизация | Надо ли ждать до конца, чтобы окупить? (дрозофила) |
| [CH01](01_consumer_choice.ru.html) Теория потребителя | Бюджет и предпочтения · оптимальный выбор и спрос · изменение цены и благосостояние | Пополам против корзины по предпочтениям (дрозофила) |
| [CH02](02_producer_choice.ru.html) Теория производителя | Производственная функция · минимизация издержек · предложение и остановка производства | Пополам против смеси с минимальными издержками (дрозофила) |
| [CH03](03_market_power.ru.html) Теория рынка | Предельный доход и прибыль · чистые потери и регулирование · ценовая дискриминация | Вершина выручки против вершины прибыли (дрозофила) |
| [Промежуточный обзор](03m_midterm_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [CH04](04_game_theory.ru.html) Игры и олигополия | Равновесие Нэша · олигополия Курно · повторение и сотрудничество | Сотрудничество против отклонения при δ = 0.4 (АбаБот) |
| [CH05](05_general_equilibrium.ru.html) Общее равновесие и рынки активов | Обмен и равновесие · время и процентная ставка · разделение риска | Смешать пополам против концентрации (АбаБот) |
| [CH06](06_welfare_policy.ru.html) Благосостояние и государственный сектор | Совокупный излишек · налоговое бремя · экстерналии и пигувианский налог | Прогноз налогового бремени (дрозофила) |
| [CH07](07_information.ru.html) Экономика информации | Ценность информации · неблагоприятный отбор и сигналы · вознаграждение за результат | Покупать ли прогноз (условно) |
| [Итоговый обзор](07f_final_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [Тренировочный полигон](practice/index.ru.html) | Фабрика · магазин · страховая · биржа | — |

Страница каждой главы: 3D-здание → обложка → герой → сводка в 3 строки → члены лаборатории → почему эта тема → этапы ①②③ (одно, что стоит унести · почему этот метод · формулы, о которых спрашивает ассистент · бытовые и экономические аналогии · диалог · эксперимент · разбор и ограничения · рабочие советы · 2 вопроса викторины) → дашборд «на одном экране» → поединок → итоги → outro → индекс знаний → пакет онтологии и библиографии → подвал.

## Точность и аудит

- Исправлено 20 терминов первоисточника, которые были непонятны или неверны. Список и обоснования — в [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (отчёт аудита) и в разделе «Где мы писали иначе, чем в первоисточнике» в подвале каждой страницы.
- Все примерные значения пересчитаны заново; экспериментальные данные — это объяснительные модели вымышленных единиц. CH05 — учебный материал, не инвестиционная консультация.
- 20 изображений-инструкций (обложки 12 · сцены поединка 8) выполнены в стиле 16-битного RPG-пиксель-арта и дневной лаборатории; пройден аудит промптов (P1–P14).

## Файлы

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Том 2 — Конспект лекций по «Microeconomic Analysis» Хэла Р. Вэриана (27 глав)

- **Открыть:** https://adminmrobo.github.io/micro_economics/v2/
- Конспекты курса, который автор вёл по «Microeconomic Analysis» Хэла Р. Вэриана. Конспект обновлялся три раза — в 2005, 2008 и 2011 годах; на реальных занятиях использовался в 2014 и 2015 годах.
- В каждой главе: объяснение в 3 шага → **проверка решения формулы графиком** (по одному на шаг, всего 81) → поединок → **динамический дашборд для повторения** (в конце главы) → **3 промпта для генеративного ИИ, пишущего код на Python**.
- Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот, стажёры 1 Сия и 2 Моа, а также X1, X2, X3 в зале присутствуют в каждой главе.
- Ключевые слова экономики: в каждой главе есть код классификации JEL (Американская экономическая ассоциация); к каждым 220 понятиям и терминам прикреплён основной код JEL, который попадает в пакет онтологии как `dct:subject`. Связи с Викиданными включаем только после проверки через `src/build/link_external.py`.
- Концепция здания: **The Market** — зоны производителей (01–06), потребителей (07–12), рынка (13–16), общего равновесия (17–21), благосостояния и информации (22–25), зоны проверки r1–r5, математическое приложение (26, 27) и тренировочный полигон на крыше.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Пересборка

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Полученные обложки кладутся в `src/build/covers/cover_{ключ}.webp` (1600×900); после пересборки обновятся обложки и миниатюры оглавления.

## Права

Имена персонажей, сюжет и иллюстрации © Ан Сансон (M-Robo). Все права защищены. Запрещены несанкционированное копирование, изменение, распространение и коммерческое использование.
Ссылка на учебный материал: ahnboat_lab_explainer, Ан Сансон (M-Robo), лицензия CC BY-NC 4.0. Эта заметка не предоставляет отдельного права на использование персонажей.
Порядок глав во втором томе (версия 2) следует третьему изданию «Microeconomic Analysis» Хэла Р. Вэриана, но не переносит и не заменяет текст, задачи или доказательства этой книги.

---

<a id="en"></a>

# Micro Economics Lab — Microeconomics you question, experiment, and verify with calculation

> Given what you have (constraints), which choice best achieves what you want (objectives), and where do those choices meet to stop the price?

This series rebuilds the author's lecture notes "Microeconomics Lab Version 1 (Enhanced)" CH0–CH07 as **lab commentary pages for non-specialist readers**. The format follows [Bayesian Statistics for Data Scientists](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead the way, while interns Sia and Moa handle the showdown start and verdicts plus lab wrap-ups, and the not-yet-revealed family members X1, X2, and X3 take questions from the gallery.

- **Go to the page:** https://adminmrobo.github.io/micro_economics/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you arrive through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the address to open that language directly.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## View the building — C&C Market Tower (3D)

The first screen on each chapter page is the market tower of the fictional economics institute **C&C (Choice & Constraint)**. One chapter is one lab, and one lab is one floor. The rooms on each floor's plan are the stages of that page: the lobby desk (three-line summary), stages ①②③, the control room (dashboard), the showdown hall, the wrap-up desk, and the archive.

| Floor | Lab | Page |
|---|---|---|
| R | Rooftop live-action practice range | Factory, shop, insurer, and exchange simulators |
| 9F | Final Review Lounge | Final summary and quiz (CH04–CH07) |
| 8F | Information & Contracts Center | CH07 Information Economics |
| 7F | Public policy & taxation lab | CH06 Welfare and Public Economics |
| 6F | Market Clearing & Assets Office | CH05 General Equilibrium and Asset Markets |
| 5F | Strategy & negotiation center | CH04 Games and oligopoly |
| 4M | Midterm Review Lounge | Midterm summary and quiz (CH0–CH03) |
| 4F | Pricing Strategy Lab | CH03 Market Theory |
| 3F | Production & cost headquarters | CH02 Producer theory |
| 2F | Consumer Behavior Lab | CH01 Consumer Theory |
| 1F | Model design studio | CH0 Economic models and mathematical thinking |
| L | Lobby · information desk | Table of contents · view the building (tower.html) |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still get around using the signboards on the right.

## Structure

| Page | Stages ①②③ | Showdown (result) |
|---|---|---|
| [CH0](00_economic_models.en.html) Economic Models and Mathematical Thinking | Fixing and explaining · efficiency and equity · constraints and optimization | Stay to the end to get your money's worth? (Fruit Fly) |
| [CH01](01_consumer_choice.en.html) Consumer Theory | Budget and preferences · optimal choice and demand · price changes and welfare | Fifty-fifty vs. a preference-tailored basket (Fruit Fly) |
| [CH02](02_producer_choice.en.html) Producer Theory | Production function · cost minimization · supply and shutdown | Fifty-fifty vs. least-cost mix (Fruit Fly) |
| [CH03](03_market_power.en.html) Market Theory | Marginal revenue and profit · deadweight loss and regulation · price discrimination | Revenue peak vs. profit peak (Fruit Fly) |
| [Midterm review](03m_midterm_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [CH04](04_game_theory.en.html) Games and Oligopoly | Nash equilibrium · Cournot oligopoly · repetition and cooperation | Cooperation vs. defection at δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.en.html) General Equilibrium and Asset Markets | Exchange and equilibrium · time and interest rates · splitting risk | Half-and-half mixing vs. concentration (AbaBot) |
| [CH06](06_welfare_policy.en.html) Welfare and Public Economics | Total surplus · tax incidence · externalities and Pigouvian tax | Forecasting the tax burden (Fruit Fly) |
| [CH07](07_information.en.html) Information Economics | Value of information · adverse selection and signaling · performance pay | Buy the forecast? (conditional) |
| [Final review](07f_final_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [Practice range](practice/index.en.html) | Factory · shop · insurer · exchange | — |

Each chapter page runs: 3D building → cover → hero → three-line summary → lab family → why this topic → stages ①②③ (one thing to take away · why this method · the formulas the Assistant asks about · everyday and economics analogies · dialogue · experiment · worked solution and limits · work tips · 2 quiz questions) → at-a-glance dashboard → showdown → wrap-up → outro → knowledge index → ontology and bibliography package → footer.

## Accuracy and audit

- We corrected 20 source terms whose meaning was unclear or wrong. The list and the basis are in [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit report) and under "Where we wrote differently from the source" in each page's footer.
- All example values were recalculated. The experimental data are explanatory models of fictional units. CH05 is for education and is not investment advice.
- The 20 image-generation briefs (12 cover, 8 showdown scenes) are based on 16-bit RPG pixel art in a daytime lab and passed prompt audit (P1–P14).

## Files

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Volume 2 — Lecture notes for Varian's Microeconomic Analysis (27 chapters)

- **Go to the page:** https://adminmrobo.github.io/micro_economics/v2/
- These are the lecture notes for the course the author taught using Hal R. Varian's Microeconomic Analysis. The notes were updated three times, in 2005, 2008, and 2011, and the course itself was taught in 2014 and 2015.
- Each chapter: three-stage explanation → **the formula solution re-verified with a graph** (one per stage, 81 in total) → showdown → **a dynamic review dashboard** (at the end of the chapter) → **three Python code-generation AI prompts**.
- Doctor, Assistant (Haru), Fruit Fly Researcher, AbaBot, interns Sia and Moa, and gallery members X1, X2, and X3 appear in every chapter.
- Economics index terms: each chapter carries JEL classification codes (American Economic Association), and every 220 concepts and terms carry a representative JEL code, which is included in the ontology package as `dct:subject`. Wikidata links include only those confirmed with `src/build/link_external.py`.
- Building concept: **The Market** — producer (01–06), consumer (07–12), market (13–16), general equilibrium (17–21), and welfare and information (22–25) zones, zone review r1–r5, the math appendix (26, 27), and the rooftop live-action practice range.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Rebuild

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Put the received covers at `src/build/covers/cover_{key}.webp` (1600×900) and rebuild, and the covers and table-of-contents thumbnails will update.

## Rights

Copyright in the character names, settings, and artwork © Ahn Sangsun (M-Robo Inc.). All rights reserved. Unauthorized copying, modification, distribution, or commercial use is prohibited.
Educational structure reference: ahnboat_lab_explainer, Ahn Sangsun (M-Robo Inc.), CC BY-NC 4.0 International. This notice does not grant any separate license to use the characters.
The chapter order of Volume 2 (version 2) follows the 3rd edition of Hal R. Varian's Microeconomic Analysis, but it does not reproduce or substitute for that book's text, problems, or proofs.

---

<a id="zh"></a>

# 微观经济学研究室——通过提问、实验与计算来确认的微观经济学

> 在拥有的条件（约束）内，怎样的选择最能实现想要的目标（目的）？这些选择相遇时，价格会停在哪里？

本系列将作者的讲义笔记《微观经济学研究室 版本1_强化版》CH0~CH07重新制作为面向非专业读者的**研究室解说页面**。形式与[数据科学家的贝叶斯统计学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)相同。由博士、助手（Haru）、果蝇研究员、算盘宝主持，实习生1西娅、实习生2茉雅负责对决开始与判定及实验整理，尚未公开的家人X1、X2、X3在旁听席提问。

- **直接查看：** https://adminmrobo.github.io/micro_economics/index.zh.html
- 撰文 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。通过译文版地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 查看建筑 — C&C 市场塔（3D）

研究室方面的首屏是虚构经济研究院 **C&C（Choice & Constraint）** 的市场塔。一个区域即一间研究室，一间研究室即一层。楼层平面图中的房间即该处的各个环节（服务台 = 三行摘要、环节 ①②③、指挥室 = 仪表盘、对决厅、整理台、资料室）。

| 层 | 研究室 | 页 |
|---|---|---|
| R | 屋顶实战练习场 | 工厂、商店、保险公司、交易所模拟器 |
| 9F | 期末检查休息室 | 期末总结与测验（CH04~CH07） |
| 8F | 信息·合同中心 | CH07 信息经济学 |
| 7F | 公共政策·税收研究室 | CH06 福利与公共经济 |
| 6F | 市场清算所 · 资产运用室 | CH05 一般均衡与资产市场 |
| 5F | 战略·谈判中心 | CH04 博弈与寡头 |
| 4M | 期中复习休息室 | 期中总结与测验（CH0~CH03） |
| 4F | 定价策略室 | CH03 市场理论 |
| 3F | 生产·成本本部 | CH02 生产者理论 |
| 2F | 消费者行为研究室 | CH01 消费者理论 |
| 1F | 模型设计室 | CH0 经济模型与数学思维 |
| L | 大厅 · 服务台 | 目录 · 查看建筑（tower.html） |

3D 用 three.js（jsdelivr CDN）绘制。加载失败时，仅靠右侧指示牌也能直接移动。

## 构成

| 页 | 环节 ①②③ | 对决（结果） |
|---|---|---|
| [CH0](00_economic_models.zh.html) 经济模型与数学思维 | 固定与解释 · 效率与公平 · 约束与最优化 | 要回本就坚持到底？（果蝇） |
| [CH01](01_consumer_choice.zh.html) 消费者理论 | 预算与偏好 · 最优选择与需求 · 价格变化与福利 | 五五分 vs 偏好定制购物篮（果蝇） |
| [CH02](02_producer_choice.zh.html) 生产者理论 | 生产函数 · 成本最小化 · 供给与停工 | 五五分 vs 最低成本配比（果蝇） |
| [CH03](03_market_power.zh.html) 市场理论 | 边际收益与利润 · 无谓损失与管制 · 价格歧视 | 销售额顶峰 vs 利润顶峰（果蝇） |
| [期中整理](03m_midterm_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [CH04](04_game_theory.zh.html) 博弈与寡头 | 纳什均衡 · 古诺寡头 · 重复与合作 | δ = 0.4 的合作 vs 背离（算盘宝） |
| [CH05](05_general_equilibrium.zh.html) 一般均衡与资产市场 | 交换与均衡 · 时间与利率 · 分散风险 | 五五混合 vs 集中（算盘宝） |
| [CH06](06_welfare_policy.zh.html) 福利与公共经济 | 总剩余 · 税负归宿 · 外部性与庇古税 | 预测税负（果蝇） |
| [CH07](07_information.zh.html) 信息经济学 | 信息的价值 · 逆向选择与信号 · 绩效工资 | 要买预报吗（条件） |
| [期末整理](07f_final_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [实战练习场](practice/index.zh.html) | 工厂 · 商店 · 保险公司 · 交易所 | — |

各章页面：3D 建筑 → 封面 → 主视觉 → 三行摘要 → 研究室成员 → 为什么是这个主题 → 环节 ①②③（带走的一件事 · 为什么用这个方法 · 助手会问的公式 · 日常/经济学比喻 · 对话 · 实验 · 解答与局限 · 工作技巧 · 测验 2）→ 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

## 准确性与审计

- 已修正 20 处含义不清或有误的原始资料术语。清单与依据见 [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（审计报告）以及各页页脚的“与原始资料不同之处”。
- 所有示例值均已重新计算，实验数据是虚构单位的说明用模型。CH05 仅供教育用途，不构成投资建议。
- 图像说明 20 张（封面 12 · 对决场景 8）以 16 位 RPG 像素艺术、白天研究室为基准，并已通过提示词审计（P1~P14）。

## 文件

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 第2卷 —— Varian《Microeconomic Analysis》讲义笔记（27章）

- **直接查看：** https://adminmrobo.github.io/micro_economics/v2/
- 这是作者以 Hal R. Varian《Microeconomic Analysis》进行授课的讲义笔记。笔记于2005、2008、2011年三次更新，实际授课使用于2014、2015年。
- 每章：3步说明 → **用图形重新验证公式推导**（每步1个，共81个）→ 对决 → **复习用动态仪表盘**（章末）→ **Python 代码生成 AI 提示词 3个**。
- 博士、助手（Haru）、果蝇研究员、算盘宝，以及实习生1西娅、实习生2茉雅，旁听席的 X1、X2、X3 在每一章出场。
- 经济学索引词：每章标注 JEL 分类代码（美国经济学会），每 220 个概念·术语标注一个代表性 JEL 代码，并以 `dct:subject` 收入本体包。维基数据链接仅收录经 `src/build/link_external.py` 确认的项目。
- 建筑概念：**The Market（更马克特）**——生产者（01~06）、消费者（07~12）、市场（13~16）、一般均衡（17~21）、福利·信息（22~25）区域与区域检查 r1~r5、数学附录（26·27）、屋顶实战练习场。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## 重新构建

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

收到的封面放入 `src/build/covers/cover_{键}.webp`（1600×900）后重新构建，封面与目录缩略图即会更新。

## 版权

角色名称、设定与图像 © 安相善（M-Robo 公司）。保留所有权利。禁止未经许可的复制、修改、传播与商业使用。
教育结构参考：ahnboat_lab_explainer，安相善（M-Robo 公司），署名-非商业 4.0 国际。本声明不向角色授予额外使用权。
第2卷（版本2）的章节编排遵循 Hal R. Varian《Microeconomic Analysis》第3版，但不搬运或替代该书的正文、习题与证明。

---

<a id="ja"></a>

# Bibōgaku kenkyūshitsu — shitsumon shi, jikken shi, keisan de kakunin suru bibōgaku

> Motteiru mono (seiyaku) no naka de, hoshii mono (mokuteki) o mottomo yoku kanaeru sentaku wa nani de, sono sentaku ga atsumaru to kakaku wa doko de tomaru no ka?

著者の講義ノート「ミクロ経済学研究室 バージョン1_強化版」CH0〜CH07を**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。形式は[データサイエンティストのためのベイズ統計学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)と同じです。博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットが進行し、インターン1のシア・インターン2のモアが対決の開始・判定と実験の整理を、まだ公開されていない家族X1・X2・X3が傍聴席で質問を担当します。

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/index.ja.html
- 文 · 安相宣（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — C&Cマーケットタワー（3D）

章の最初の画面は架空の経済研究院 **C&C（Choice & Constraint）** のマーケットタワーです。章一つが研究室一つ、研究室一つが一つの階です。階の平面図の部屋がそのページの段階（案内デスク＝3行要約、段階①②③、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）になります。

| 階 | 研究室 | ページ |
|---|---|---|
| R | 屋上の実戦練習場 | 工場・店・保険会社・取引所のシミュレーター |
| 9F | 期末点検ラウンジ | 期末の要約整理とクイズ（CH04〜CH07） |
| 8F | 情報・契約センター | CH07 情報経済学 |
| 7F | 公共政策・税制研究室 | CH06 厚生と公共経済 |
| 6F | 市場清算所・資産運用室 | CH05 一般均衡と資産市場 |
| 5F | 戦略・交渉センター | CH04 ゲームと寡占 |
| 4M | 中間点検ラウンジ | 中間の要約整理とクイズ（CH0〜CH03） |
| 4F | 価格戦略室 | CH03 市場理論 |
| 3F | 生産・原価本部 | CH02 生産者理論 |
| 2F | 消費者行動研究室 | CH01 消費者理論 |
| 1F | モデル設計室 | CH0 経済モデルと数学的思考 |
| L | ロビー · 案内デスク | 目次 · 建物を見る（tower.html） |

3DはThree.js（jsdelivr CDN）で描きます。読み込めない場合も右の案内板だけでそのまま移動できます。

## 構成

| ページ | 段階 ①②③ | 対決（結果） |
|---|---|---|
| [CH0](00_economic_models.ja.html) 経済モデルと数学的思考 | 固定と説明 · 効率と公平 · 制約と最適化 | 元を取るなら最後まで？（ショウジョウバエ） |
| [CH01](01_consumer_choice.ja.html) 消費者理論 | 予算と選好 · 最適選択と需要 · 価格変化と厚生 | 半々 vs 好み合わせの買い物かご（ショウジョウバエ） |
| [CH02](02_producer_choice.ja.html) 生産者理論 | 生産関数 · 費用最小化 · 供給と操業停止 | 半々 vs 最小費用の配合（ショウジョウバエ） |
| [CH03](03_market_power.ja.html) 市場理論 | 限界収入と利潤 · 死重損失と規制 · 価格差別 | 売上の頂点 vs 利潤の頂点（ショウジョウバエ） |
| [中間整理](03m_midterm_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [CH04](04_game_theory.ja.html) ゲームと寡占 | ナッシュ均衡 · クールノー寡占 · 反復と協調 | δ = 0.4の協調 vs 逸脱（アバボット） |
| [CH05](05_general_equilibrium.ja.html) 一般均衡と資産市場 | 交換と均衡 · 時間と利子率 · リスクの分散 | 半々に混ぜる vs 集中（アバボット） |
| [CH06](06_welfare_policy.ja.html) 厚生と公共経済 | 総余剰 · 税の帰着 · 外部性とピグー税 | 税負担の予測（ショウジョウバエ） |
| [CH07](07_information.ja.html) 情報経済学 | 情報の価値 · 逆選択とシグナリング · 成果報酬 | 予報を買うか（条件付き） |
| [期末整理](07f_final_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [実戦練習場](practice/index.ja.html) | 工場 · 店 · 保険会社 · 取引所 | — |

各章のページ：3D建物 → 表紙 → ヒーロー → 3行要約 → 研究室の家族 → なぜこのテーマか → 段階①②③（持ち帰る一つ · なぜこの方法 · 助手が聞く数式 · 日常・経済学のたとえ · 会話 · 実験 · 解き方と限界 · 業務のコツ · クイズ2） → 一目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

## 正確性と監査

- 意味が不明確または誤っていた原資料の用語20件を正しました。一覧と根拠は [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（監査報告書）と各ページのフッター「原資料と違えて書いた箇所」にあります。
- すべての例示値は再計算しており、実験データは架空単位の説明用モデルです。CH05は教育用であり、投資助言ではありません。
- 絵の指示文20枚（表紙12 · 対決場面8）は16ビットRPGのドット絵・昼の研究室を基準にしており、プロンプト監査（P1〜P14）を通過しています。

## ファイル

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2巻 — Varian『Microeconomic Analysis』講義ノート（27章）

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/v2/
- 著者がHal R. Varian『Microeconomic Analysis』で行った講義の講義ノートです。ノートは2005・2008・2011年に三度更新し、実際の講義では2014・2015年に使用しました。
- 章ごと：3段階の説明 → **数式の解きを図で再検証**（段階ごとに1つ、計81個） → 対決 → **復習用の動的ダッシュボード**（章末） → **Pythonコードを生成するAIプロンプト3つ**。
- 博士・助手（ハル）・ショウジョウバエ研究員・アバボットと、インターン1のシア・インターン2のモア、傍聴席のX1・X2・X3がすべての章に登場します。
- 経済学の索引語：章ごとにJEL分類コード（米国経済学会）を付け、概念・用語220ごとに代表のJELコードを付けました。オントロジー・パッケージには `dct:subject` として入ります。ウィキデータとの連携は `src/build/link_external.py` で確認したものだけを載せています。
- 建物のコンセプト：**The Market（ザ・マーケット）** — 生産者（01〜06）・消費者（07〜12）・市場（13〜16）・一般均衡（17〜21）・厚生と情報（22〜25）のエリアと、エリア点検 r1〜r5、数学付録（26・27）、屋上の実戦練習場。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## もう一度ビルドする

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

受け取った表紙は `src/build/covers/cover_{キー}.webp`（1600×900）として入れ、もう一度ビルドすると表紙と目次のサムネイルが変わります。

## 権利

キャラクターの名前・設定・絵 © 安相宣（(株)M-Robo）。すべての権利を保有。無断での複製・改変・配布・商業利用は禁止です。
教育構成の参考：ahnboat_lab_explainer、安相宣（(株)M-Robo）、CC BY-NC 4.0 国際。この表示はキャラクターに別途の利用権を与えるものではありません。
2巻（バージョン2）の章の並びは Hal R. Varian『Microeconomic Analysis』第3版に従いますが、その本の本文・問題・証明を写したり代わりにしたりするものではありません。

---

<a id="uz"></a>

# Mikroiqtisodiyot tadqiqot xonasi — savol bering, tajriba qiling, hisob-kitob bilan tekshiring

> Bizda bor narsa (cheklov) doirasida xohlaganimizga (maqsad) eng yaxshi erishadigan tanlov qanday va bu tanlovlar uchrashganda narx qayerda to'xtaydi?

Muallifning «Mikroiqtisodiyot tadqiqot xonasi versiya1_kuchaytirilgan» ma’ruza konspekti CH0–CH07 **iqtisodiy bo‘lmagan o‘quvchilar uchun tadqiqot xonasi sharhi** sifatida qayta yaratilgan seriya. Shakli [Data scientistlar uchun Bayes statistikasi](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/) bilan bir xil. Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot boshqaradi; stajyor 1 Sia va stajyor 2 Moa bellashuvni boshlash va hukm, tajriba xulosasini olib boradi, hali ochilmagan oila a’zolari X1·X2·X3 tomoshabin o‘rindig‘idan savol beradi.

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/index.uz.html
- Muallif — Ahn Sangsun ((Ltd.) M-Robo rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko‘riladi.

- Tanlash: ekranning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avto-o‘tish: koreyscha sahifaga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi versiyaga o‘tiladi. Tarjima manzili bilan kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni ko‘rish — C&C Market Tower (3D)

Bobdagi birinchi ekran tasavvuriy iqtisodiy tadqiqot instituti **C&C (Choice & Constraint)**ning bozor minorasi. Bir bob — bir tadqiqot xonasi, bir tadqiqot xonasi — bir qavat. Qavat rejasidagi xona o‘sha bosqich (qabulxona = 3 qatorli xulosa, bosqichlar ①②③, boshqaruv xonasi = boshqaruv paneli, bellashuv zali, xulosa stoli, ma’lumotlar xonasi).

| qavat | tadqiqot xonasi | bet |
|---|---|---|
| R | Tomdagi amaliy mashg‘ulot maydoni | Zavod · do‘kon · sug‘urta kompaniyasi · birja simulyatori |
| 9F | Yakuniy nazorat lounji | Yakuniy xulosa va test (CH04–CH07) |
| 8F | Axborot va shartnoma markazi | CH07 Axborot iqtisodiyoti |
| 7F | Davlat siyosati va soliq tadqiqoti xonasi | CH06 Farovonlik va jamoat iqtisodiyoti |
| 6F | Bozor kliring markazi · aktivlar boshqarmasi | CH05 Umumiy muvozanat va aktivlar bozori |
| 5F | Strategiya va muzokara markazi | CH04 O‘yinlar va oligopoliya |
| 4M | Oraliq nazorat lounji | Oraliq xulosa va test (CH0–CH03) |
| 4F | Narx strategiyasi xonasi | CH03 Bozor nazariyasi |
| 3F | Ishlab chiqarish va xarajat boshqarmasi | CH02 Ishlab chiqaruvchi nazariyasi |
| 2F | Iste’molchi xatti-harakati tadqiqot xonasi | CH01 Iste’molchi nazariyasi |
| 1F | Model loyihalash xonasi | CH0 Iqtisodiy modellar va matematik fikrlash |
| L | Lobbi · qabulxona | Mundarija · binoni ko‘rish (tower.html) |

3D three.js (jsdelivr CDN) orqali chiziladi. Yuklanmasa, o‘ngdagi yo‘nalish taxtasi bilan shu tarzda harakatlanish mumkin.

## Tuzilma

| bet | Bosqichlar ①②③ | Bellashuv (natija) |
|---|---|---|
| [CH0](00_economic_models.uz.html) Iqtisodiy modellar va matematik fikrlash | Qotirish va tushuntirish · samaradorlik va adolat · cheklov va optimallashtirish | Sarmoyani qaytarib olish uchun oxirigacha? (meva pashshasi) |
| [CH01](01_consumer_choice.uz.html) Iste’molchi nazariyasi | Byudjet va afzallik · optimal tanlov va talab · narx o‘zgarishi va farovonlik | Yarim-yarim va afzallikka mos savat (meva pashshasi) |
| [CH02](02_producer_choice.uz.html) Ishlab chiqaruvchi nazariyasi | Ishlab chiqarish funksiyasi · xarajatni minimallashtirish · taklif va faoliyatni to‘xtatish | Yarim-yarim va eng kam xarajatli aralashma (meva pashshasi) |
| [CH03](03_market_power.uz.html) Bozor nazariyasi | Chegaraviy tushum va foyda · sof yo‘qotish va tartibga solish · narx diskriminatsiyasi | Savdo cho‘qqisi va foyda cho‘qqisi (meva pashshasi) |
| [Oraliq xulosa](03m_midterm_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [CH04](04_game_theory.uz.html) O‘yinlar va oligopoliya | Nash muvozanati · Kurno oligopoliyasi · takrorlanish va hamkorlik | δ = 0,4 da hamkorlik va og‘ish (AbaBot) |
| [CH05](05_general_equilibrium.uz.html) Umumiy muvozanat va aktivlar bozori | Ayirboshlash va muvozanat · vaqt va foiz stavkasi · xavfni taqsimlash | Yarim-yarim aralashtirish yoki bir joyga to‘plash (AbaBot) |
| [CH06](06_welfare_policy.uz.html) Farovonlik va davlat iqtisodiyoti | Jami ortiqcha · soliq yuki · tashqi ta’sir va Pigu solig‘i | Soliq yukini oldindan hisoblash (meva pashshasi) |
| [CH07](07_information.uz.html) Axborot iqtisodiyoti | Axborotning qiymati · salbiy tanlov va signal · mukofot tizimi | Prognozni sotib olaymi (shartli) |
| [Yakuniy xulosa](07f_final_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [Amaliy mashg‘ulot maydoni](practice/index.uz.html) | Zavod · do‘kon · sug‘urta kompaniyasi · birja | — |

Har bir bob sahifasi: 3D bino → muqova → kirish → 3 qatorli xulosa → tadqiqot xonasi a’zolari → nega bu mavzu → bosqichlar ①②③ (bir asosiy narsa · nega bu usul · yordamchi so‘raydigan formula · kundalik/iqtisodiy o‘xshatish · suhbat · tajriba · yechim va cheklov · ish uchun maslahat · 2 ta test) → bir qarashda boshqaruv paneli → bellashuv → xulosa → yakun → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

## Aniqlik va audit

- Manba atamalaridan noaniq yoki noto‘g‘ri bo‘lgan 20 ta atama tuzatildi. Ro‘yxat va asoslari [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit hisoboti) va har bir sahifa pastidagi «manbadan farqli yozilgan joylar» bo‘limida.
- Barcha misol qiymatlar qayta hisoblandi; tajriba ma’lumotlari — tasavvuriy birlik uchun tushuntirish modeli. CH05 o‘quv maqsadida, investitsiya bo‘yicha maslahat emas.
- Rasm ko‘rsatmalari 20 ta (muqova 12 · bellashuv sahnasi 8) 16-bit RPG piksel-art va kunduzgi tadqiqot xonasi uslubida, prompt audit (P1–P14) dan o‘tgan.

## Fayllar

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2-kitob — Varian «Microeconomic Analysis» ma’ruza konspekti (27 bob)

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/v2/
- Muallif Hal R. Varian «Microeconomic Analysis» bo‘yicha olib borgan dars konspekti. Konspekt 2005, 2008 va 2011 yillarda uch marta yangilangan, haqiqiy darslarda 2014 va 2015 yillarda foydalanilgan.
- Har bobda: 3 bosqichli tushuntirish → **formula yechimini grafikda qayta tekshirish** (har bosqichda 1 ta, jami 81 ta) → bellashuv → **takrorlash uchun dinamik boshqaruv paneli** (bob oxirida) → **Python kod yaratuvchi AI uchun 3 ta prompt**.
- Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi, AbaBot, stajyor 1 Sia va stajyor 2 Moa, tomoshabin o‘rindig‘idagi X1·X2·X3 har bobda ishtirok etadi.
- Iqtisodiy atamalar indeksi: har bobda JEL tasnif kodi (AQSh iqtisodiyot assotsiatsiyasi), har 220 ta tushuncha/atamaga bitta vakillik JEL kodi berilgan va ontologiya to‘plamida `dct:subject` sifatida kiradi. Wikidata bog‘lanishlari faqat `src/build/link_external.py` bilan tekshirilganlari kiritilgan.
- Bino konsepsiyasi: **The Market (Bozor)** — ishlab chiqaruvchi (01–06), iste’molchi (07–12), bozor (13–16), umumiy muvozanat (17–21), farovonlik va axborot (22–25) hududlari, hudud nazorati r1–r5, matematik ilova (26·27) va tomdagi amaliy mashg‘ulot maydoni.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Qayta yig‘ish

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Olingan muqova `src/build/covers/cover_{kalit}.webp` (1600×900) ko‘rinishida joylansa va qayta yig‘ilsa, muqova va mundarija miniatyuralari almashadi.

## Huquqlar

Personajlar nomi, sozlamalari va rasmlar © Ahn Sangsun ((Ltd.) M-Robo). Barcha huquqlar himoyalangan. Ruxsatsiz nusxalash, o‘zgartirish, tarqatish va tijorat maqsadida foydalanish taqiqlanadi.
Ta’lim tuzilmasi uchun manba: ahnboat_lab_explainer, Ahn Sangsun ((Ltd.) M-Robo), Attribution-NonCommercial 4.0 International. Bu eslatma personajlarga alohida foydalanish huquqi bermaydi.
2-kitob (versiya 2) boblar tartibi Hal R. Varian «Microeconomic Analysis» 3-nashrini kuzatadi, lekin o‘sha kitobning matnini, mashqlarini yoki isbotlarini ko‘chirmaydi va almashtirmaydi.

---

<a id="ru"></a>

# Лаборатория микроэкономики — микроэкономика, которую проверяют вопросами, экспериментами и расчётами

> Какой выбор лучше всего достигает цели (желаемого) в рамках имеющегося (ограничений), и где останавливается цена, когда такие выборы встречаются?

Это серия **страниц-разборов для читателей без экономического образования**, переработанных из лекционных конспектов автора «Лаборатория микроэкономики, версия 1 (расширенная)», главы CH0–CH07. Формат совпадает с [Байесовской статистикой для data scientist](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; стажёры 1 Сия и 2 Моа объявляют начало поединка и вердикт, а члены семьи X1, X2, X3, которые ещё не раскрыты, задают вопросы из зала.

- **Открыть:** https://adminmrobo.github.io/micro_economics/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню вверху страницы — окно выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` — и страница откроется сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Смотреть здание — Торговая башня C&C (3D)

Первый экран раздела — Торговая башня вымышленного экономического института **C&C (Choice & Constraint)**. Одна глава — одна лаборатория, одна лаборатория — один этаж. Комнаты на плане этажа — это этапы страницы (стойка справки = сводка в 3 строки, этапы ①②③, пункт управления = дашборд, зал поединка, стол итогов, читальный зал).

| Этаж | Лаборатория | Страница |
|---|---|---|
| R | Крыша: тренировочный полигон | Симулятор фабрики, магазина, страховой компании и биржи |
| 9F | Комната итогового повторения | Итоговое резюме и квиз (CH04–CH07) |
| 8F | Центр информации и контрактов | CH07 Экономика информации |
| 7F | Лаборатория государственной политики и налогов | CH06 Благосостояние и государственные экономики |
| 6F | Рыночный клиринговый центр · управление активами | CH05 Общее равновесие и рынки активов |
| 5F | Центр стратегии и переговоров | CH04 Игры и олигополия |
| 4M | Лаунж для промежуточного контроля | Промежуточное резюме и квиз (CH0–CH03) |
| 4F | Ценовая стратегия | CH03 Теория рынка |
| 3F | Блок производства и издержек | CH02 Теория производителя |
| 2F | Лаборатория поведения потребителей | CH01 Теория потребителя |
| 1F | Лаборатория моделирования | CH0 Экономические модели и математическое мышление |
| L | Холл · стойка справки | Оглавление · смотреть здание (tower.html) |

3D рисуется с помощью three.js (CDN jsdelivr). Если не загрузилось, можно перемещаться только по указателям справа.

## Состав

| Страница | Этапы ①②③ | Поединок (результат) |
|---|---|---|
| [CH0](00_economic_models.ru.html) Экономические модели и математическое мышление | Фиксация и объяснение · эффективность и справедливость · ограничения и оптимизация | Надо ли ждать до конца, чтобы окупить? (дрозофила) |
| [CH01](01_consumer_choice.ru.html) Теория потребителя | Бюджет и предпочтения · оптимальный выбор и спрос · изменение цены и благосостояние | Пополам против корзины по предпочтениям (дрозофила) |
| [CH02](02_producer_choice.ru.html) Теория производителя | Производственная функция · минимизация издержек · предложение и остановка производства | Пополам против смеси с минимальными издержками (дрозофила) |
| [CH03](03_market_power.ru.html) Теория рынка | Предельный доход и прибыль · чистые потери и регулирование · ценовая дискриминация | Вершина выручки против вершины прибыли (дрозофила) |
| [Промежуточный обзор](03m_midterm_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [CH04](04_game_theory.ru.html) Игры и олигополия | Равновесие Нэша · олигополия Курно · повторение и сотрудничество | Сотрудничество против отклонения при δ = 0.4 (АбаБот) |
| [CH05](05_general_equilibrium.ru.html) Общее равновесие и рынки активов | Обмен и равновесие · время и процентная ставка · разделение риска | Смешать пополам против концентрации (АбаБот) |
| [CH06](06_welfare_policy.ru.html) Благосостояние и государственный сектор | Совокупный излишек · налоговое бремя · экстерналии и пигувианский налог | Прогноз налогового бремени (дрозофила) |
| [CH07](07_information.ru.html) Экономика информации | Ценность информации · неблагоприятный отбор и сигналы · вознаграждение за результат | Покупать ли прогноз (условно) |
| [Итоговый обзор](07f_final_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [Тренировочный полигон](practice/index.ru.html) | Фабрика · магазин · страховая · биржа | — |

Страница каждой главы: 3D-здание → обложка → герой → сводка в 3 строки → члены лаборатории → почему эта тема → этапы ①②③ (одно, что стоит унести · почему этот метод · формулы, о которых спрашивает ассистент · бытовые и экономические аналогии · диалог · эксперимент · разбор и ограничения · рабочие советы · 2 вопроса викторины) → дашборд «на одном экране» → поединок → итоги → outro → индекс знаний → пакет онтологии и библиографии → подвал.

## Точность и аудит

- Исправлено 20 терминов первоисточника, которые были непонятны или неверны. Список и обоснования — в [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (отчёт аудита) и в разделе «Где мы писали иначе, чем в первоисточнике» в подвале каждой страницы.
- Все примерные значения пересчитаны заново; экспериментальные данные — это объяснительные модели вымышленных единиц. CH05 — учебный материал, не инвестиционная консультация.
- 20 изображений-инструкций (обложки 12 · сцены поединка 8) выполнены в стиле 16-битного RPG-пиксель-арта и дневной лаборатории; пройден аудит промптов (P1–P14).

## Файлы

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Том 2 — Конспект лекций по «Microeconomic Analysis» Хэла Р. Вэриана (27 глав)

- **Открыть:** https://adminmrobo.github.io/micro_economics/v2/
- Конспекты курса, который автор вёл по «Microeconomic Analysis» Хэла Р. Вэриана. Конспект обновлялся три раза — в 2005, 2008 и 2011 годах; на реальных занятиях использовался в 2014 и 2015 годах.
- В каждой главе: объяснение в 3 шага → **проверка решения формулы графиком** (по одному на шаг, всего 81) → поединок → **динамический дашборд для повторения** (в конце главы) → **3 промпта для генеративного ИИ, пишущего код на Python**.
- Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот, стажёры 1 Сия и 2 Моа, а также X1, X2, X3 в зале присутствуют в каждой главе.
- Ключевые слова экономики: в каждой главе есть код классификации JEL (Американская экономическая ассоциация); к каждым 220 понятиям и терминам прикреплён основной код JEL, который попадает в пакет онтологии как `dct:subject`. Связи с Викиданными включаем только после проверки через `src/build/link_external.py`.
- Концепция здания: **The Market** — зоны производителей (01–06), потребителей (07–12), рынка (13–16), общего равновесия (17–21), благосостояния и информации (22–25), зоны проверки r1–r5, математическое приложение (26, 27) и тренировочный полигон на крыше.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Пересборка

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Полученные обложки кладутся в `src/build/covers/cover_{ключ}.webp` (1600×900); после пересборки обновятся обложки и миниатюры оглавления.

## Права

Имена персонажей, сюжет и иллюстрации © Ан Сансон (M-Robo). Все права защищены. Запрещены несанкционированное копирование, изменение, распространение и коммерческое использование.
Ссылка на учебный материал: ahnboat_lab_explainer, Ан Сансон (M-Robo), лицензия CC BY-NC 4.0. Эта заметка не предоставляет отдельного права на использование персонажей.
Порядок глав во втором томе (версия 2) следует третьему изданию «Microeconomic Analysis» Хэла Р. Вэриана, но не переносит и не заменяет текст, задачи или доказательства этой книги.

---

<a id="vi"></a>

# Phòng thí nghiệm Kinh tế vi mô — Kinh tế vi mô qua đặt câu hỏi, làm thí nghiệm và kiểm chứng bằng tính toán

> Trong những gì có (ràng buộc), lựa chọn nào đạt được điều mong muốn (mục tiêu) tốt nhất, và khi các lựa chọn đó gặp nhau, giá dừng lại ở đâu?

Đây là loạt bài giải thích phòng thí nghiệm **cho độc giả không chuyên**, làm lại từ giáo trình của tác giả 「Phòng thí nghiệm kinh tế vi mô, bản 1_bản nâng cao」 CH0~CH07. Hình thức giống [Thống kê Bayes cho nhà khoa học dữ liệu](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; thực tập sinh 1 Sia và thực tập sinh 2 Moa lo phần mở đầu đối đầu, tuyên bố kết quả và tổng kết thí nghiệm; những thành viên X1, X2, X3 chưa công bố đảm nhận câu hỏi từ khán đài.

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu tượng 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn vào bằng địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Tháp chợ C&C (3D)

Màn hình đầu tiên của phần chợ là Tháp chợ của viện nghiên cứu kinh tế hư cấu **C&C (Choice & Constraint)**. Mỗi chợ là một phòng thí nghiệm, mỗi phòng thí nghiệm là một tầng. Các phòng trong mặt bằng tầng chính là các bước của trang đó (bàn hướng dẫn = tóm tắt 3 dòng, bước ①②③, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, thư viện).

| tầng | phòng thí nghiệm | trang |
|---|---|---|
| R | Sân thực hành trên sân thượng | Trình mô phỏng nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch |
| 9F | Sảnh kiểm tra cuối kỳ | Tổng kết và câu hỏi trắc nghiệm cuối kỳ (CH04~CH07) |
| 8F | Trung tâm thông tin·hợp đồng | CH07 Kinh tế học thông tin |
| 7F | Phòng nghiên cứu chính sách công·thuế | CH06 Phúc lợi và kinh tế công cộng |
| 6F | Trung tâm thanh toán thị trường · Phòng quản lý tài sản | CH05 Cân bằng tổng quát và thị trường tài sản |
| 5F | Trung tâm chiến lược·đàm phán | CH04 Trò chơi và độc quyền nhóm |
| 4M | Phòng nghỉ kiểm tra giữa kỳ | Tổng kết và câu hỏi trắc nghiệm giữa kỳ (CH0~CH03) |
| 4F | Pricing Strategy Office | CH03 Lý thuyết thị trường |
| 3F | Trụ sở sản xuất·chi phí | CH02 Lý thuyết sản xuất |
| 2F | Phòng nghiên cứu hành vi tiêu dùng | CH01 Lý thuyết người tiêu dùng |
| 1F | Phòng thiết kế mô hình | CH0 Mô hình kinh tế và tư duy toán học |
| L | Sảnh · bàn hướng dẫn | Mục lục · xem tòa nhà (tower.html) |

3D được vẽ bằng three.js (jsdelivr CDN). Nếu không tải được, bạn vẫn có thể di chuyển chỉ bằng bảng hướng dẫn bên phải.

## Cấu trúc

| trang | Bước ①②③ | Đối đầu (kết quả) |
|---|---|---|
| [CH0](00_economic_models.vi.html) Mô hình kinh tế và tư duy toán học | Cố định và giải thích · hiệu quả và công bằng · ràng buộc và tối ưu hóa | Muốn gỡ vốn thì phải chơi đến cùng? (Ruồi giấm) |
| [CH01](01_consumer_choice.vi.html) Lý thuyết người tiêu dùng | Ngân sách và sở thích · lựa chọn tối ưu và cầu · thay đổi giá và phúc lợi | Giỏ hàng chia đôi vs giỏ hàng theo sở thích (Ruồi giấm) |
| [CH02](02_producer_choice.vi.html) Lý thuyết người sản xuất | Hàm sản xuất · tối thiểu hóa chi phí · cung và ngừng hoạt động | Chia đôi vs phối trộn chi phí tối thiểu (Ruồi giấm) |
| [CH03](03_market_power.vi.html) Lý thuyết thị trường | Doanh thu biên và lợi nhuận · tổn thất vô ích và điều tiết · phân biệt giá | Đỉnh doanh thu vs đỉnh lợi nhuận (Ruồi giấm) |
| [Tổng kết giữa kỳ](03m_midterm_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [CH04](04_game_theory.vi.html) Trò chơi và độc quyền nhóm | Cân bằng Nash · độc quyền Cournot · lặp lại và hợp tác | Hợp tác vs đi lệch với δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.vi.html) Cân bằng tổng quát và thị trường tài sản | Trao đổi và cân bằng · thời gian và lãi suất · chia sẻ rủi ro | Trộn chia đôi vs tập trung (AbaBot) |
| [CH06](06_welfare_policy.vi.html) Phúc lợi và kinh tế công | Tổng thặng dư · đổ gánh thuế · ngoại部性 và thuế Pigou | Dự đoán gánh nặng thuế (Ruồi giấm) |
| [CH07](07_information.vi.html) Kinh tế học thông tin | Giá trị của thông tin · lựa chọn đối nghịch và tín hiệu · tiền thưởng theo kết quả | Có mua dự báo không (có điều kiện) |
| [Tổng kết cuối kỳ](07f_final_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [Sân thực hành](practice/index.vi.html) | Nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch | — |

Mỗi trang chương: tòa nhà 3D → bìa → phần mở đầu → tóm tắt 3 dòng → các thành viên phòng thí nghiệm → vì sao chủ đề này → bước ①②③ (điều cần mang về · vì sao dùng phương pháp này · công thức trợ lý hỏi · ví dụ đời thường/kinh tế · hội thoại · thí nghiệm · lời giải và giới hạn · mẹo nghiệp vụ · 2 câu trắc nghiệm) → bảng điều khiển tổng quan → đối đầu → tổng kết → kết thúc → chỉ mục tri thức → gói bản thể học·thư mục → chân trang.

## Độ chính xác và kiểm toán

- Đã sửa 20 thuật ngữ dữ liệu gốc mơ hồ hoặc sai. Danh sách và căn cứ nằm trong [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (báo cáo kiểm toán) và mục "Chỗ viết khác với dữ liệu gốc" ở chân trang từng trang.
- Tất cả giá trị ví dụ đã được tính lại; dữ liệu thí nghiệm là mô hình minh họa cho đơn vị hư cấu. CH05 mang tính giáo dục và không phải tư vấn đầu tư.
- 20 chỉ dẫn hình ảnh (12 bìa · 8 cảnh đối đầu) theo phong cách pixel art RPG 16-bit · phòng thí nghiệm ban ngày, đã vượt qua kiểm toán prompt (P1~P14).

## Tệp

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Tập 2 — Giáo trình Varian 『Microeconomic Analysis』 (27 chương)

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/v2/
- Đây là giáo trình của bài giảng do tác giả thực hiện theo 『Microeconomic Analysis』 của Hal R. Varian. Giáo trình được cập nhật ba lần vào 2005, 2008, 2011, và được dùng trong lớp học thực tế vào 2014, 2015.
- Mỗi chương: giải thích 3 bước → **kiểm chứng lời giải toán bằng đồ thị** (mỗi bước 1 hình, tổng 81 hình) → đối đầu → **bảng điều khiển động để ôn tập** (cuối chương) → **3 prompt AI sinh mã Python**.
- Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh 1 Sia, thực tập sinh 2 Moa và X1, X2, X3 ở khán đài xuất hiện trong mọi chương.
- Mã phân loại kinh tế: mỗi chương có mã phân loại JEL (Hiệp hội Kinh tế học Hoa Kỳ), mỗi 220 khái niệm·thuật ngữ được gắn một mã JEL tiêu biểu và đưa vào gói bản thể học dưới dạng `dct:subject`. Liên kết Wikidata chỉ đưa vào những liên kết đã được kiểm tra bằng `src/build/link_external.py`.
- Ý tưởng tòa nhà: **The Market (Chợ)** — khu sản xuất (01~06), tiêu dùng (07~12), thị trường (13~16), cân bằng tổng quát (17~21), phúc lợi·thông tin (22~25), các khu điểm kiểm tra r1~r5, phụ lục toán (26·27), và sân thực hành trên sân thượng.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Cách dựng lại

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Đặt ảnh bìa nhận được vào `src/build/covers/cover_{khóa}.webp` (1600×900) rồi dựng lại, bìa và ảnh thu nhỏ trong mục lục sẽ thay đổi.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và tranh © Ahn Sangsun (M-Robo). Bảo lưu mọi quyền. Cấm sao chép, sửa đổi, phân phối hoặc sử dụng thương mại khi chưa được phép.
Tham khảo cấu trúc giáo dục: ahnboat_lab_explainer, Ahn Sangsun (M-Robo), Ghi công–Phi thương mại 4.0 Quốc tế. Thông báo này không cấp quyền sử dụng riêng cho nhân vật.
Trình tự chương của tập 2 (phiên bản 2) theo ấn bản thứ 3 của Hal R. Varian 『Microeconomic Analysis』, nhưng không sao chép hay thay thế nội dung, bài tập hay chứng minh của cuốn sách đó.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng thí nghiệm Kinh tế vi mô — Kinh tế vi mô qua đặt câu hỏi, làm thí nghiệm và kiểm chứng bằng tính toán

> Trong những gì có (ràng buộc), lựa chọn nào đạt được điều mong muốn (mục tiêu) tốt nhất, và khi các lựa chọn đó gặp nhau, giá dừng lại ở đâu?

Đây là loạt bài giải thích phòng thí nghiệm **cho độc giả không chuyên**, làm lại từ giáo trình của tác giả 「Phòng thí nghiệm kinh tế vi mô, bản 1_bản nâng cao」 CH0~CH07. Hình thức giống [Thống kê Bayes cho nhà khoa học dữ liệu](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; thực tập sinh 1 Sia và thực tập sinh 2 Moa lo phần mở đầu đối đầu, tuyên bố kết quả và tổng kết thí nghiệm; những thành viên X1, X2, X3 chưa công bố đảm nhận câu hỏi từ khán đài.

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu tượng 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn vào bằng địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Tháp chợ C&C (3D)

Màn hình đầu tiên của phần chợ là Tháp chợ của viện nghiên cứu kinh tế hư cấu **C&C (Choice & Constraint)**. Mỗi chợ là một phòng thí nghiệm, mỗi phòng thí nghiệm là một tầng. Các phòng trong mặt bằng tầng chính là các bước của trang đó (bàn hướng dẫn = tóm tắt 3 dòng, bước ①②③, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, thư viện).

| tầng | phòng thí nghiệm | trang |
|---|---|---|
| R | Sân thực hành trên sân thượng | Trình mô phỏng nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch |
| 9F | Sảnh kiểm tra cuối kỳ | Tổng kết và câu hỏi trắc nghiệm cuối kỳ (CH04~CH07) |
| 8F | Trung tâm thông tin·hợp đồng | CH07 Kinh tế học thông tin |
| 7F | Phòng nghiên cứu chính sách công·thuế | CH06 Phúc lợi và kinh tế công cộng |
| 6F | Trung tâm thanh toán thị trường · Phòng quản lý tài sản | CH05 Cân bằng tổng quát và thị trường tài sản |
| 5F | Trung tâm chiến lược·đàm phán | CH04 Trò chơi và độc quyền nhóm |
| 4M | Phòng nghỉ kiểm tra giữa kỳ | Tổng kết và câu hỏi trắc nghiệm giữa kỳ (CH0~CH03) |
| 4F | Pricing Strategy Office | CH03 Lý thuyết thị trường |
| 3F | Trụ sở sản xuất·chi phí | CH02 Lý thuyết sản xuất |
| 2F | Phòng nghiên cứu hành vi tiêu dùng | CH01 Lý thuyết người tiêu dùng |
| 1F | Phòng thiết kế mô hình | CH0 Mô hình kinh tế và tư duy toán học |
| L | Sảnh · bàn hướng dẫn | Mục lục · xem tòa nhà (tower.html) |

3D được vẽ bằng three.js (jsdelivr CDN). Nếu không tải được, bạn vẫn có thể di chuyển chỉ bằng bảng hướng dẫn bên phải.

## Cấu trúc

| trang | Bước ①②③ | Đối đầu (kết quả) |
|---|---|---|
| [CH0](00_economic_models.vi.html) Mô hình kinh tế và tư duy toán học | Cố định và giải thích · hiệu quả và công bằng · ràng buộc và tối ưu hóa | Muốn gỡ vốn thì phải chơi đến cùng? (Ruồi giấm) |
| [CH01](01_consumer_choice.vi.html) Lý thuyết người tiêu dùng | Ngân sách và sở thích · lựa chọn tối ưu và cầu · thay đổi giá và phúc lợi | Giỏ hàng chia đôi vs giỏ hàng theo sở thích (Ruồi giấm) |
| [CH02](02_producer_choice.vi.html) Lý thuyết người sản xuất | Hàm sản xuất · tối thiểu hóa chi phí · cung và ngừng hoạt động | Chia đôi vs phối trộn chi phí tối thiểu (Ruồi giấm) |
| [CH03](03_market_power.vi.html) Lý thuyết thị trường | Doanh thu biên và lợi nhuận · tổn thất vô ích và điều tiết · phân biệt giá | Đỉnh doanh thu vs đỉnh lợi nhuận (Ruồi giấm) |
| [Tổng kết giữa kỳ](03m_midterm_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [CH04](04_game_theory.vi.html) Trò chơi và độc quyền nhóm | Cân bằng Nash · độc quyền Cournot · lặp lại và hợp tác | Hợp tác vs đi lệch với δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.vi.html) Cân bằng tổng quát và thị trường tài sản | Trao đổi và cân bằng · thời gian và lãi suất · chia sẻ rủi ro | Trộn chia đôi vs tập trung (AbaBot) |
| [CH06](06_welfare_policy.vi.html) Phúc lợi và kinh tế công | Tổng thặng dư · đổ gánh thuế · ngoại部性 và thuế Pigou | Dự đoán gánh nặng thuế (Ruồi giấm) |
| [CH07](07_information.vi.html) Kinh tế học thông tin | Giá trị của thông tin · lựa chọn đối nghịch và tín hiệu · tiền thưởng theo kết quả | Có mua dự báo không (có điều kiện) |
| [Tổng kết cuối kỳ](07f_final_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [Sân thực hành](practice/index.vi.html) | Nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch | — |

Mỗi trang chương: tòa nhà 3D → bìa → phần mở đầu → tóm tắt 3 dòng → các thành viên phòng thí nghiệm → vì sao chủ đề này → bước ①②③ (điều cần mang về · vì sao dùng phương pháp này · công thức trợ lý hỏi · ví dụ đời thường/kinh tế · hội thoại · thí nghiệm · lời giải và giới hạn · mẹo nghiệp vụ · 2 câu trắc nghiệm) → bảng điều khiển tổng quan → đối đầu → tổng kết → kết thúc → chỉ mục tri thức → gói bản thể học·thư mục → chân trang.

## Độ chính xác và kiểm toán

- Đã sửa 20 thuật ngữ dữ liệu gốc mơ hồ hoặc sai. Danh sách và căn cứ nằm trong [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (báo cáo kiểm toán) và mục "Chỗ viết khác với dữ liệu gốc" ở chân trang từng trang.
- Tất cả giá trị ví dụ đã được tính lại; dữ liệu thí nghiệm là mô hình minh họa cho đơn vị hư cấu. CH05 mang tính giáo dục và không phải tư vấn đầu tư.
- 20 chỉ dẫn hình ảnh (12 bìa · 8 cảnh đối đầu) theo phong cách pixel art RPG 16-bit · phòng thí nghiệm ban ngày, đã vượt qua kiểm toán prompt (P1~P14).

## Tệp

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Tập 2 — Giáo trình Varian 『Microeconomic Analysis』 (27 chương)

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/v2/
- Đây là giáo trình của bài giảng do tác giả thực hiện theo 『Microeconomic Analysis』 của Hal R. Varian. Giáo trình được cập nhật ba lần vào 2005, 2008, 2011, và được dùng trong lớp học thực tế vào 2014, 2015.
- Mỗi chương: giải thích 3 bước → **kiểm chứng lời giải toán bằng đồ thị** (mỗi bước 1 hình, tổng 81 hình) → đối đầu → **bảng điều khiển động để ôn tập** (cuối chương) → **3 prompt AI sinh mã Python**.
- Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh 1 Sia, thực tập sinh 2 Moa và X1, X2, X3 ở khán đài xuất hiện trong mọi chương.
- Mã phân loại kinh tế: mỗi chương có mã phân loại JEL (Hiệp hội Kinh tế học Hoa Kỳ), mỗi 220 khái niệm·thuật ngữ được gắn một mã JEL tiêu biểu và đưa vào gói bản thể học dưới dạng `dct:subject`. Liên kết Wikidata chỉ đưa vào những liên kết đã được kiểm tra bằng `src/build/link_external.py`.
- Ý tưởng tòa nhà: **The Market (Chợ)** — khu sản xuất (01~06), tiêu dùng (07~12), thị trường (13~16), cân bằng tổng quát (17~21), phúc lợi·thông tin (22~25), các khu điểm kiểm tra r1~r5, phụ lục toán (26·27), và sân thực hành trên sân thượng.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Cách dựng lại

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Đặt ảnh bìa nhận được vào `src/build/covers/cover_{khóa}.webp` (1600×900) rồi dựng lại, bìa và ảnh thu nhỏ trong mục lục sẽ thay đổi.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và tranh © Ahn Sangsun (M-Robo). Bảo lưu mọi quyền. Cấm sao chép, sửa đổi, phân phối hoặc sử dụng thương mại khi chưa được phép.
Tham khảo cấu trúc giáo dục: ahnboat_lab_explainer, Ahn Sangsun (M-Robo), Ghi công–Phi thương mại 4.0 Quốc tế. Thông báo này không cấp quyền sử dụng riêng cho nhân vật.
Trình tự chương của tập 2 (phiên bản 2) theo ấn bản thứ 3 của Hal R. Varian 『Microeconomic Analysis』, nhưng không sao chép hay thay thế nội dung, bài tập hay chứng minh của cuốn sách đó.

---

<a id="en"></a>

# Micro Economics Lab — Microeconomics you question, experiment, and verify with calculation

> Given what you have (constraints), which choice best achieves what you want (objectives), and where do those choices meet to stop the price?

This series rebuilds the author's lecture notes "Microeconomics Lab Version 1 (Enhanced)" CH0–CH07 as **lab commentary pages for non-specialist readers**. The format follows [Bayesian Statistics for Data Scientists](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot lead the way, while interns Sia and Moa handle the showdown start and verdicts plus lab wrap-ups, and the not-yet-revealed family members X1, X2, and X3 take questions from the gallery.

- **Go to the page:** https://adminmrobo.github.io/micro_economics/index.en.html
- Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Language

This series is available in the original Korean and six foreign-language editions.

- To choose: pick from the 🌐 language selector in the top menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto switch: when you first open a Korean page, if your browser language is supported, you are moved to that language edition. If you arrive through a translated address, it opens as is.
- Append `?lang=en` (or a similar code) to the address to open that language directly.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Go to the page |
|---|---|---|
| 한국어 | `index.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Go to the page](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## View the building — C&C Market Tower (3D)

The first screen on each chapter page is the market tower of the fictional economics institute **C&C (Choice & Constraint)**. One chapter is one lab, and one lab is one floor. The rooms on each floor's plan are the stages of that page: the lobby desk (three-line summary), stages ①②③, the control room (dashboard), the showdown hall, the wrap-up desk, and the archive.

| Floor | Lab | Page |
|---|---|---|
| R | Rooftop live-action practice range | Factory, shop, insurer, and exchange simulators |
| 9F | Final Review Lounge | Final summary and quiz (CH04–CH07) |
| 8F | Information & Contracts Center | CH07 Information Economics |
| 7F | Public policy & taxation lab | CH06 Welfare and Public Economics |
| 6F | Market Clearing & Assets Office | CH05 General Equilibrium and Asset Markets |
| 5F | Strategy & negotiation center | CH04 Games and oligopoly |
| 4M | Midterm Review Lounge | Midterm summary and quiz (CH0–CH03) |
| 4F | Pricing Strategy Lab | CH03 Market Theory |
| 3F | Production & cost headquarters | CH02 Producer theory |
| 2F | Consumer Behavior Lab | CH01 Consumer Theory |
| 1F | Model design studio | CH0 Economic models and mathematical thinking |
| L | Lobby · information desk | Table of contents · view the building (tower.html) |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still get around using the signboards on the right.

## Structure

| Page | Stages ①②③ | Showdown (result) |
|---|---|---|
| [CH0](00_economic_models.en.html) Economic Models and Mathematical Thinking | Fixing and explaining · efficiency and equity · constraints and optimization | Stay to the end to get your money's worth? (Fruit Fly) |
| [CH01](01_consumer_choice.en.html) Consumer Theory | Budget and preferences · optimal choice and demand · price changes and welfare | Fifty-fifty vs. a preference-tailored basket (Fruit Fly) |
| [CH02](02_producer_choice.en.html) Producer Theory | Production function · cost minimization · supply and shutdown | Fifty-fifty vs. least-cost mix (Fruit Fly) |
| [CH03](03_market_power.en.html) Market Theory | Marginal revenue and profit · deadweight loss and regulation · price discrimination | Revenue peak vs. profit peak (Fruit Fly) |
| [Midterm review](03m_midterm_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [CH04](04_game_theory.en.html) Games and Oligopoly | Nash equilibrium · Cournot oligopoly · repetition and cooperation | Cooperation vs. defection at δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.en.html) General Equilibrium and Asset Markets | Exchange and equilibrium · time and interest rates · splitting risk | Half-and-half mixing vs. concentration (AbaBot) |
| [CH06](06_welfare_policy.en.html) Welfare and Public Economics | Total surplus · tax incidence · externalities and Pigouvian tax | Forecasting the tax burden (Fruit Fly) |
| [CH07](07_information.en.html) Information Economics | Value of information · adverse selection and signaling · performance pay | Buy the forecast? (conditional) |
| [Final review](07f_final_review.en.html) | Chapter summaries · 20 source-based problems · 4 practical calculations | — |
| [Practice range](practice/index.en.html) | Factory · shop · insurer · exchange | — |

Each chapter page runs: 3D building → cover → hero → three-line summary → lab family → why this topic → stages ①②③ (one thing to take away · why this method · the formulas the Assistant asks about · everyday and economics analogies · dialogue · experiment · worked solution and limits · work tips · 2 quiz questions) → at-a-glance dashboard → showdown → wrap-up → outro → knowledge index → ontology and bibliography package → footer.

## Accuracy and audit

- We corrected 20 source terms whose meaning was unclear or wrong. The list and the basis are in [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit report) and under "Where we wrote differently from the source" in each page's footer.
- All example values were recalculated. The experimental data are explanatory models of fictional units. CH05 is for education and is not investment advice.
- The 20 image-generation briefs (12 cover, 8 showdown scenes) are based on 16-bit RPG pixel art in a daytime lab and passed prompt audit (P1–P14).

## Files

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Volume 2 — Lecture notes for Varian's Microeconomic Analysis (27 chapters)

- **Go to the page:** https://adminmrobo.github.io/micro_economics/v2/
- These are the lecture notes for the course the author taught using Hal R. Varian's Microeconomic Analysis. The notes were updated three times, in 2005, 2008, and 2011, and the course itself was taught in 2014 and 2015.
- Each chapter: three-stage explanation → **the formula solution re-verified with a graph** (one per stage, 81 in total) → showdown → **a dynamic review dashboard** (at the end of the chapter) → **three Python code-generation AI prompts**.
- Doctor, Assistant (Haru), Fruit Fly Researcher, AbaBot, interns Sia and Moa, and gallery members X1, X2, and X3 appear in every chapter.
- Economics index terms: each chapter carries JEL classification codes (American Economic Association), and every 220 concepts and terms carry a representative JEL code, which is included in the ontology package as `dct:subject`. Wikidata links include only those confirmed with `src/build/link_external.py`.
- Building concept: **The Market** — producer (01–06), consumer (07–12), market (13–16), general equilibrium (17–21), and welfare and information (22–25) zones, zone review r1–r5, the math appendix (26, 27), and the rooftop live-action practice range.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Rebuild

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Put the received covers at `src/build/covers/cover_{key}.webp` (1600×900) and rebuild, and the covers and table-of-contents thumbnails will update.

## Rights

Copyright in the character names, settings, and artwork © Ahn Sangsun (M-Robo Inc.). All rights reserved. Unauthorized copying, modification, distribution, or commercial use is prohibited.
Educational structure reference: ahnboat_lab_explainer, Ahn Sangsun (M-Robo Inc.), CC BY-NC 4.0 International. This notice does not grant any separate license to use the characters.
The chapter order of Volume 2 (version 2) follows the 3rd edition of Hal R. Varian's Microeconomic Analysis, but it does not reproduce or substitute for that book's text, problems, or proofs.

---

<a id="zh"></a>

# 微观经济学研究室——通过提问、实验与计算来确认的微观经济学

> 在拥有的条件（约束）内，怎样的选择最能实现想要的目标（目的）？这些选择相遇时，价格会停在哪里？

本系列将作者的讲义笔记《微观经济学研究室 版本1_强化版》CH0~CH07重新制作为面向非专业读者的**研究室解说页面**。形式与[数据科学家的贝叶斯统计学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)相同。由博士、助手（Haru）、果蝇研究员、算盘宝主持，实习生1西娅、实习生2茉雅负责对决开始与判定及实验整理，尚未公开的家人X1、X2、X3在旁听席提问。

- **直接查看：** https://adminmrobo.github.io/micro_economics/index.zh.html
- 撰文 · 安相善（M-Robo 公司 CEO） · [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 语言

本系列有韩语原版和6种外语版本。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持的语言，则会切换到该语言版本。通过译文版地址进入时则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件为 `名称.语言代码.html` 格式。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 查看建筑 — C&C 市场塔（3D）

研究室方面的首屏是虚构经济研究院 **C&C（Choice & Constraint）** 的市场塔。一个区域即一间研究室，一间研究室即一层。楼层平面图中的房间即该处的各个环节（服务台 = 三行摘要、环节 ①②③、指挥室 = 仪表盘、对决厅、整理台、资料室）。

| 层 | 研究室 | 页 |
|---|---|---|
| R | 屋顶实战练习场 | 工厂、商店、保险公司、交易所模拟器 |
| 9F | 期末检查休息室 | 期末总结与测验（CH04~CH07） |
| 8F | 信息·合同中心 | CH07 信息经济学 |
| 7F | 公共政策·税收研究室 | CH06 福利与公共经济 |
| 6F | 市场清算所 · 资产运用室 | CH05 一般均衡与资产市场 |
| 5F | 战略·谈判中心 | CH04 博弈与寡头 |
| 4M | 期中复习休息室 | 期中总结与测验（CH0~CH03） |
| 4F | 定价策略室 | CH03 市场理论 |
| 3F | 生产·成本本部 | CH02 生产者理论 |
| 2F | 消费者行为研究室 | CH01 消费者理论 |
| 1F | 模型设计室 | CH0 经济模型与数学思维 |
| L | 大厅 · 服务台 | 目录 · 查看建筑（tower.html） |

3D 用 three.js（jsdelivr CDN）绘制。加载失败时，仅靠右侧指示牌也能直接移动。

## 构成

| 页 | 环节 ①②③ | 对决（结果） |
|---|---|---|
| [CH0](00_economic_models.zh.html) 经济模型与数学思维 | 固定与解释 · 效率与公平 · 约束与最优化 | 要回本就坚持到底？（果蝇） |
| [CH01](01_consumer_choice.zh.html) 消费者理论 | 预算与偏好 · 最优选择与需求 · 价格变化与福利 | 五五分 vs 偏好定制购物篮（果蝇） |
| [CH02](02_producer_choice.zh.html) 生产者理论 | 生产函数 · 成本最小化 · 供给与停工 | 五五分 vs 最低成本配比（果蝇） |
| [CH03](03_market_power.zh.html) 市场理论 | 边际收益与利润 · 无谓损失与管制 · 价格歧视 | 销售额顶峰 vs 利润顶峰（果蝇） |
| [期中整理](03m_midterm_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [CH04](04_game_theory.zh.html) 博弈与寡头 | 纳什均衡 · 古诺寡头 · 重复与合作 | δ = 0.4 的合作 vs 背离（算盘宝） |
| [CH05](05_general_equilibrium.zh.html) 一般均衡与资产市场 | 交换与均衡 · 时间与利率 · 分散风险 | 五五混合 vs 集中（算盘宝） |
| [CH06](06_welfare_policy.zh.html) 福利与公共经济 | 总剩余 · 税负归宿 · 外部性与庇古税 | 预测税负（果蝇） |
| [CH07](07_information.zh.html) 信息经济学 | 信息的价值 · 逆向选择与信号 · 绩效工资 | 要买预报吗（条件） |
| [期末整理](07f_final_review.zh.html) | 分章摘要 · 原始资料题 20 · 业务计算 4 | — |
| [实战练习场](practice/index.zh.html) | 工厂 · 商店 · 保险公司 · 交易所 | — |

各章页面：3D 建筑 → 封面 → 主视觉 → 三行摘要 → 研究室成员 → 为什么是这个主题 → 环节 ①②③（带走的一件事 · 为什么用这个方法 · 助手会问的公式 · 日常/经济学比喻 · 对话 · 实验 · 解答与局限 · 工作技巧 · 测验 2）→ 一览仪表盘 → 对决 → 整理 → 结语 → 知识索引 → 本体·文献包 → 页脚。

## 准确性与审计

- 已修正 20 处含义不清或有误的原始资料术语。清单与依据见 [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（审计报告）以及各页页脚的“与原始资料不同之处”。
- 所有示例值均已重新计算，实验数据是虚构单位的说明用模型。CH05 仅供教育用途，不构成投资建议。
- 图像说明 20 张（封面 12 · 对决场景 8）以 16 位 RPG 像素艺术、白天研究室为基准，并已通过提示词审计（P1~P14）。

## 文件

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 第2卷 —— Varian《Microeconomic Analysis》讲义笔记（27章）

- **直接查看：** https://adminmrobo.github.io/micro_economics/v2/
- 这是作者以 Hal R. Varian《Microeconomic Analysis》进行授课的讲义笔记。笔记于2005、2008、2011年三次更新，实际授课使用于2014、2015年。
- 每章：3步说明 → **用图形重新验证公式推导**（每步1个，共81个）→ 对决 → **复习用动态仪表盘**（章末）→ **Python 代码生成 AI 提示词 3个**。
- 博士、助手（Haru）、果蝇研究员、算盘宝，以及实习生1西娅、实习生2茉雅，旁听席的 X1、X2、X3 在每一章出场。
- 经济学索引词：每章标注 JEL 分类代码（美国经济学会），每 220 个概念·术语标注一个代表性 JEL 代码，并以 `dct:subject` 收入本体包。维基数据链接仅收录经 `src/build/link_external.py` 确认的项目。
- 建筑概念：**The Market（更马克特）**——生产者（01~06）、消费者（07~12）、市场（13~16）、一般均衡（17~21）、福利·信息（22~25）区域与区域检查 r1~r5、数学附录（26·27）、屋顶实战练习场。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## 重新构建

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

收到的封面放入 `src/build/covers/cover_{键}.webp`（1600×900）后重新构建，封面与目录缩略图即会更新。

## 版权

角色名称、设定与图像 © 安相善（M-Robo 公司）。保留所有权利。禁止未经许可的复制、修改、传播与商业使用。
教育结构参考：ahnboat_lab_explainer，安相善（M-Robo 公司），署名-非商业 4.0 国际。本声明不向角色授予额外使用权。
第2卷（版本2）的章节编排遵循 Hal R. Varian《Microeconomic Analysis》第3版，但不搬运或替代该书的正文、习题与证明。

---

<a id="ja"></a>

# Bibōgaku kenkyūshitsu — shitsumon shi, jikken shi, keisan de kakunin suru bibōgaku

> Motteiru mono (seiyaku) no naka de, hoshii mono (mokuteki) o mottomo yoku kanaeru sentaku wa nani de, sono sentaku ga atsumaru to kakaku wa doko de tomaru no ka?

著者の講義ノート「ミクロ経済学研究室 バージョン1_強化版」CH0〜CH07を**非専攻の読者向けの研究室解説ページ**として作り直したシリーズです。形式は[データサイエンティストのためのベイズ統計学](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/)と同じです。博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットが進行し、インターン1のシア・インターン2のモアが対決の開始・判定と実験の整理を、まだ公開されていない家族X1・X2・X3が傍聴席で質問を担当します。

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/index.ja.html
- 文 · 安相宣（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## 言語

このシリーズは韓国語の原本と外国語版6種で見られます。

- 選び方：画面最上部のメニューの🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語ページに初めて入ると、ブラウザの言語が対応言語の場合、その言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — C&Cマーケットタワー（3D）

章の最初の画面は架空の経済研究院 **C&C（Choice & Constraint）** のマーケットタワーです。章一つが研究室一つ、研究室一つが一つの階です。階の平面図の部屋がそのページの段階（案内デスク＝3行要約、段階①②③、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）になります。

| 階 | 研究室 | ページ |
|---|---|---|
| R | 屋上の実戦練習場 | 工場・店・保険会社・取引所のシミュレーター |
| 9F | 期末点検ラウンジ | 期末の要約整理とクイズ（CH04〜CH07） |
| 8F | 情報・契約センター | CH07 情報経済学 |
| 7F | 公共政策・税制研究室 | CH06 厚生と公共経済 |
| 6F | 市場清算所・資産運用室 | CH05 一般均衡と資産市場 |
| 5F | 戦略・交渉センター | CH04 ゲームと寡占 |
| 4M | 中間点検ラウンジ | 中間の要約整理とクイズ（CH0〜CH03） |
| 4F | 価格戦略室 | CH03 市場理論 |
| 3F | 生産・原価本部 | CH02 生産者理論 |
| 2F | 消費者行動研究室 | CH01 消費者理論 |
| 1F | モデル設計室 | CH0 経済モデルと数学的思考 |
| L | ロビー · 案内デスク | 目次 · 建物を見る（tower.html） |

3DはThree.js（jsdelivr CDN）で描きます。読み込めない場合も右の案内板だけでそのまま移動できます。

## 構成

| ページ | 段階 ①②③ | 対決（結果） |
|---|---|---|
| [CH0](00_economic_models.ja.html) 経済モデルと数学的思考 | 固定と説明 · 効率と公平 · 制約と最適化 | 元を取るなら最後まで？（ショウジョウバエ） |
| [CH01](01_consumer_choice.ja.html) 消費者理論 | 予算と選好 · 最適選択と需要 · 価格変化と厚生 | 半々 vs 好み合わせの買い物かご（ショウジョウバエ） |
| [CH02](02_producer_choice.ja.html) 生産者理論 | 生産関数 · 費用最小化 · 供給と操業停止 | 半々 vs 最小費用の配合（ショウジョウバエ） |
| [CH03](03_market_power.ja.html) 市場理論 | 限界収入と利潤 · 死重損失と規制 · 価格差別 | 売上の頂点 vs 利潤の頂点（ショウジョウバエ） |
| [中間整理](03m_midterm_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [CH04](04_game_theory.ja.html) ゲームと寡占 | ナッシュ均衡 · クールノー寡占 · 反復と協調 | δ = 0.4の協調 vs 逸脱（アバボット） |
| [CH05](05_general_equilibrium.ja.html) 一般均衡と資産市場 | 交換と均衡 · 時間と利子率 · リスクの分散 | 半々に混ぜる vs 集中（アバボット） |
| [CH06](06_welfare_policy.ja.html) 厚生と公共経済 | 総余剰 · 税の帰着 · 外部性とピグー税 | 税負担の予測（ショウジョウバエ） |
| [CH07](07_information.ja.html) 情報経済学 | 情報の価値 · 逆選択とシグナリング · 成果報酬 | 予報を買うか（条件付き） |
| [期末整理](07f_final_review.ja.html) | 章別の要約 · 原資料の問題20 · 業務計算4 | — |
| [実戦練習場](practice/index.ja.html) | 工場 · 店 · 保険会社 · 取引所 | — |

各章のページ：3D建物 → 表紙 → ヒーロー → 3行要約 → 研究室の家族 → なぜこのテーマか → 段階①②③（持ち帰る一つ · なぜこの方法 · 助手が聞く数式 · 日常・経済学のたとえ · 会話 · 実験 · 解き方と限界 · 業務のコツ · クイズ2） → 一目でわかるダッシュボード → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

## 正確性と監査

- 意味が不明確または誤っていた原資料の用語20件を正しました。一覧と根拠は [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md)（監査報告書）と各ページのフッター「原資料と違えて書いた箇所」にあります。
- すべての例示値は再計算しており、実験データは架空単位の説明用モデルです。CH05は教育用であり、投資助言ではありません。
- 絵の指示文20枚（表紙12 · 対決場面8）は16ビットRPGのドット絵・昼の研究室を基準にしており、プロンプト監査（P1〜P14）を通過しています。

## ファイル

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2巻 — Varian『Microeconomic Analysis』講義ノート（27章）

- **すぐ見る：** https://adminmrobo.github.io/micro_economics/v2/
- 著者がHal R. Varian『Microeconomic Analysis』で行った講義の講義ノートです。ノートは2005・2008・2011年に三度更新し、実際の講義では2014・2015年に使用しました。
- 章ごと：3段階の説明 → **数式の解きを図で再検証**（段階ごとに1つ、計81個） → 対決 → **復習用の動的ダッシュボード**（章末） → **Pythonコードを生成するAIプロンプト3つ**。
- 博士・助手（ハル）・ショウジョウバエ研究員・アバボットと、インターン1のシア・インターン2のモア、傍聴席のX1・X2・X3がすべての章に登場します。
- 経済学の索引語：章ごとにJEL分類コード（米国経済学会）を付け、概念・用語220ごとに代表のJELコードを付けました。オントロジー・パッケージには `dct:subject` として入ります。ウィキデータとの連携は `src/build/link_external.py` で確認したものだけを載せています。
- 建物のコンセプト：**The Market（ザ・マーケット）** — 生産者（01〜06）・消費者（07〜12）・市場（13〜16）・一般均衡（17〜21）・厚生と情報（22〜25）のエリアと、エリア点検 r1〜r5、数学付録（26・27）、屋上の実戦練習場。

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## もう一度ビルドする

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

受け取った表紙は `src/build/covers/cover_{キー}.webp`（1600×900）として入れ、もう一度ビルドすると表紙と目次のサムネイルが変わります。

## 権利

キャラクターの名前・設定・絵 © 安相宣（(株)M-Robo）。すべての権利を保有。無断での複製・改変・配布・商業利用は禁止です。
教育構成の参考：ahnboat_lab_explainer、安相宣（(株)M-Robo）、CC BY-NC 4.0 国際。この表示はキャラクターに別途の利用権を与えるものではありません。
2巻（バージョン2）の章の並びは Hal R. Varian『Microeconomic Analysis』第3版に従いますが、その本の本文・問題・証明を写したり代わりにしたりするものではありません。

---

<a id="uz"></a>

# Mikroiqtisodiyot tadqiqot xonasi — savol bering, tajriba qiling, hisob-kitob bilan tekshiring

> Bizda bor narsa (cheklov) doirasida xohlaganimizga (maqsad) eng yaxshi erishadigan tanlov qanday va bu tanlovlar uchrashganda narx qayerda to'xtaydi?

Muallifning «Mikroiqtisodiyot tadqiqot xonasi versiya1_kuchaytirilgan» ma’ruza konspekti CH0–CH07 **iqtisodiy bo‘lmagan o‘quvchilar uchun tadqiqot xonasi sharhi** sifatida qayta yaratilgan seriya. Shakli [Data scientistlar uchun Bayes statistikasi](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/) bilan bir xil. Doktor · yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot boshqaradi; stajyor 1 Sia va stajyor 2 Moa bellashuvni boshlash va hukm, tajriba xulosasini olib boradi, hali ochilmagan oila a’zolari X1·X2·X3 tomoshabin o‘rindig‘idan savol beradi.

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/index.uz.html
- Muallif — Ahn Sangsun ((Ltd.) M-Robo rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Til

Bu seriya koreyscha asl nusxa va 6 ta tarjimada ko‘riladi.

- Tanlash: ekranning yuqori menyusidagi 🌐 til tanlovchidan yoki pastki o‘ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda saqlanadi.
- Avto-o‘tish: koreyscha sahifaga birinchi marta kirganda brauzer tili qo‘llab-quvvatlanadigan bo‘lsa, o‘sha tildagi versiyaga o‘tiladi. Tarjima manzili bilan kirilsa, o‘sha holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo‘shsangiz, o‘sha tilda to‘g‘ridan-to‘g‘ri ochiladi.
- Til versiyasi fayllari `nom.tilkodi.html` ko‘rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | To‘g‘ridan-to‘g‘ri ochish |
|---|---|---|
| 한국어 | `index.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [To‘g‘ridan-to‘g‘ri ochish](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni ko‘rish — C&C Market Tower (3D)

Bobdagi birinchi ekran tasavvuriy iqtisodiy tadqiqot instituti **C&C (Choice & Constraint)**ning bozor minorasi. Bir bob — bir tadqiqot xonasi, bir tadqiqot xonasi — bir qavat. Qavat rejasidagi xona o‘sha bosqich (qabulxona = 3 qatorli xulosa, bosqichlar ①②③, boshqaruv xonasi = boshqaruv paneli, bellashuv zali, xulosa stoli, ma’lumotlar xonasi).

| qavat | tadqiqot xonasi | bet |
|---|---|---|
| R | Tomdagi amaliy mashg‘ulot maydoni | Zavod · do‘kon · sug‘urta kompaniyasi · birja simulyatori |
| 9F | Yakuniy nazorat lounji | Yakuniy xulosa va test (CH04–CH07) |
| 8F | Axborot va shartnoma markazi | CH07 Axborot iqtisodiyoti |
| 7F | Davlat siyosati va soliq tadqiqoti xonasi | CH06 Farovonlik va jamoat iqtisodiyoti |
| 6F | Bozor kliring markazi · aktivlar boshqarmasi | CH05 Umumiy muvozanat va aktivlar bozori |
| 5F | Strategiya va muzokara markazi | CH04 O‘yinlar va oligopoliya |
| 4M | Oraliq nazorat lounji | Oraliq xulosa va test (CH0–CH03) |
| 4F | Narx strategiyasi xonasi | CH03 Bozor nazariyasi |
| 3F | Ishlab chiqarish va xarajat boshqarmasi | CH02 Ishlab chiqaruvchi nazariyasi |
| 2F | Iste’molchi xatti-harakati tadqiqot xonasi | CH01 Iste’molchi nazariyasi |
| 1F | Model loyihalash xonasi | CH0 Iqtisodiy modellar va matematik fikrlash |
| L | Lobbi · qabulxona | Mundarija · binoni ko‘rish (tower.html) |

3D three.js (jsdelivr CDN) orqali chiziladi. Yuklanmasa, o‘ngdagi yo‘nalish taxtasi bilan shu tarzda harakatlanish mumkin.

## Tuzilma

| bet | Bosqichlar ①②③ | Bellashuv (natija) |
|---|---|---|
| [CH0](00_economic_models.uz.html) Iqtisodiy modellar va matematik fikrlash | Qotirish va tushuntirish · samaradorlik va adolat · cheklov va optimallashtirish | Sarmoyani qaytarib olish uchun oxirigacha? (meva pashshasi) |
| [CH01](01_consumer_choice.uz.html) Iste’molchi nazariyasi | Byudjet va afzallik · optimal tanlov va talab · narx o‘zgarishi va farovonlik | Yarim-yarim va afzallikka mos savat (meva pashshasi) |
| [CH02](02_producer_choice.uz.html) Ishlab chiqaruvchi nazariyasi | Ishlab chiqarish funksiyasi · xarajatni minimallashtirish · taklif va faoliyatni to‘xtatish | Yarim-yarim va eng kam xarajatli aralashma (meva pashshasi) |
| [CH03](03_market_power.uz.html) Bozor nazariyasi | Chegaraviy tushum va foyda · sof yo‘qotish va tartibga solish · narx diskriminatsiyasi | Savdo cho‘qqisi va foyda cho‘qqisi (meva pashshasi) |
| [Oraliq xulosa](03m_midterm_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [CH04](04_game_theory.uz.html) O‘yinlar va oligopoliya | Nash muvozanati · Kurno oligopoliyasi · takrorlanish va hamkorlik | δ = 0,4 da hamkorlik va og‘ish (AbaBot) |
| [CH05](05_general_equilibrium.uz.html) Umumiy muvozanat va aktivlar bozori | Ayirboshlash va muvozanat · vaqt va foiz stavkasi · xavfni taqsimlash | Yarim-yarim aralashtirish yoki bir joyga to‘plash (AbaBot) |
| [CH06](06_welfare_policy.uz.html) Farovonlik va davlat iqtisodiyoti | Jami ortiqcha · soliq yuki · tashqi ta’sir va Pigu solig‘i | Soliq yukini oldindan hisoblash (meva pashshasi) |
| [CH07](07_information.uz.html) Axborot iqtisodiyoti | Axborotning qiymati · salbiy tanlov va signal · mukofot tizimi | Prognozni sotib olaymi (shartli) |
| [Yakuniy xulosa](07f_final_review.uz.html) | Boblar bo‘yicha xulosa · 20 ta manba masalasi · 4 ta amaliy hisob | — |
| [Amaliy mashg‘ulot maydoni](practice/index.uz.html) | Zavod · do‘kon · sug‘urta kompaniyasi · birja | — |

Har bir bob sahifasi: 3D bino → muqova → kirish → 3 qatorli xulosa → tadqiqot xonasi a’zolari → nega bu mavzu → bosqichlar ①②③ (bir asosiy narsa · nega bu usul · yordamchi so‘raydigan formula · kundalik/iqtisodiy o‘xshatish · suhbat · tajriba · yechim va cheklov · ish uchun maslahat · 2 ta test) → bir qarashda boshqaruv paneli → bellashuv → xulosa → yakun → bilimlar indeksi → ontologiya va bibliografiya to‘plami → pastki qism.

## Aniqlik va audit

- Manba atamalaridan noaniq yoki noto‘g‘ri bo‘lgan 20 ta atama tuzatildi. Ro‘yxat va asoslari [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (audit hisoboti) va har bir sahifa pastidagi «manbadan farqli yozilgan joylar» bo‘limida.
- Barcha misol qiymatlar qayta hisoblandi; tajriba ma’lumotlari — tasavvuriy birlik uchun tushuntirish modeli. CH05 o‘quv maqsadida, investitsiya bo‘yicha maslahat emas.
- Rasm ko‘rsatmalari 20 ta (muqova 12 · bellashuv sahnasi 8) 16-bit RPG piksel-art va kunduzgi tadqiqot xonasi uslubida, prompt audit (P1–P14) dan o‘tgan.

## Fayllar

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## 2-kitob — Varian «Microeconomic Analysis» ma’ruza konspekti (27 bob)

- **To‘g‘ridan-to‘g‘ri ochish:** https://adminmrobo.github.io/micro_economics/v2/
- Muallif Hal R. Varian «Microeconomic Analysis» bo‘yicha olib borgan dars konspekti. Konspekt 2005, 2008 va 2011 yillarda uch marta yangilangan, haqiqiy darslarda 2014 va 2015 yillarda foydalanilgan.
- Har bobda: 3 bosqichli tushuntirish → **formula yechimini grafikda qayta tekshirish** (har bosqichda 1 ta, jami 81 ta) → bellashuv → **takrorlash uchun dinamik boshqaruv paneli** (bob oxirida) → **Python kod yaratuvchi AI uchun 3 ta prompt**.
- Doktor, yordamchi (Haru), Meva pashshasi tadqiqotchisi, AbaBot, stajyor 1 Sia va stajyor 2 Moa, tomoshabin o‘rindig‘idagi X1·X2·X3 har bobda ishtirok etadi.
- Iqtisodiy atamalar indeksi: har bobda JEL tasnif kodi (AQSh iqtisodiyot assotsiatsiyasi), har 220 ta tushuncha/atamaga bitta vakillik JEL kodi berilgan va ontologiya to‘plamida `dct:subject` sifatida kiradi. Wikidata bog‘lanishlari faqat `src/build/link_external.py` bilan tekshirilganlari kiritilgan.
- Bino konsepsiyasi: **The Market (Bozor)** — ishlab chiqaruvchi (01–06), iste’molchi (07–12), bozor (13–16), umumiy muvozanat (17–21), farovonlik va axborot (22–25) hududlari, hudud nazorati r1–r5, matematik ilova (26·27) va tomdagi amaliy mashg‘ulot maydoni.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Qayta yig‘ish

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Olingan muqova `src/build/covers/cover_{kalit}.webp` (1600×900) ko‘rinishida joylansa va qayta yig‘ilsa, muqova va mundarija miniatyuralari almashadi.

## Huquqlar

Personajlar nomi, sozlamalari va rasmlar © Ahn Sangsun ((Ltd.) M-Robo). Barcha huquqlar himoyalangan. Ruxsatsiz nusxalash, o‘zgartirish, tarqatish va tijorat maqsadida foydalanish taqiqlanadi.
Ta’lim tuzilmasi uchun manba: ahnboat_lab_explainer, Ahn Sangsun ((Ltd.) M-Robo), Attribution-NonCommercial 4.0 International. Bu eslatma personajlarga alohida foydalanish huquqi bermaydi.
2-kitob (versiya 2) boblar tartibi Hal R. Varian «Microeconomic Analysis» 3-nashrini kuzatadi, lekin o‘sha kitobning matnini, mashqlarini yoki isbotlarini ko‘chirmaydi va almashtirmaydi.

---

<a id="ru"></a>

# Лаборатория микроэкономики — микроэкономика, которую проверяют вопросами, экспериментами и расчётами

> Какой выбор лучше всего достигает цели (желаемого) в рамках имеющегося (ограничений), и где останавливается цена, когда такие выборы встречаются?

Это серия **страниц-разборов для читателей без экономического образования**, переработанных из лекционных конспектов автора «Лаборатория микроэкономики, версия 1 (расширенная)», главы CH0–CH07. Формат совпадает с [Байесовской статистикой для data scientist](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Ведут Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот; стажёры 1 Сия и 2 Моа объявляют начало поединка и вердикт, а члены семьи X1, X2, X3, которые ещё не раскрыты, задают вопросы из зала.

- **Открыть:** https://adminmrobo.github.io/micro_economics/index.ru.html
- Текст · Ан Сансон (генеральный директор M-Robo) · [об авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Язык

Эта серия доступна на корейском оригинале и на шести иностранных языках.

- Как выбрать: в меню вверху страницы — окно выбора языка 🌐 или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается версия на этом языке. Если вы зашли по адресу переведённой версии, она открывается как есть.
- Добавьте в конец адреса `?lang=en` — и страница откроется сразу на этом языке.
- Файлы языковых версий имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Смотреть здание — Торговая башня C&C (3D)

Первый экран раздела — Торговая башня вымышленного экономического института **C&C (Choice & Constraint)**. Одна глава — одна лаборатория, одна лаборатория — один этаж. Комнаты на плане этажа — это этапы страницы (стойка справки = сводка в 3 строки, этапы ①②③, пункт управления = дашборд, зал поединка, стол итогов, читальный зал).

| Этаж | Лаборатория | Страница |
|---|---|---|
| R | Крыша: тренировочный полигон | Симулятор фабрики, магазина, страховой компании и биржи |
| 9F | Комната итогового повторения | Итоговое резюме и квиз (CH04–CH07) |
| 8F | Центр информации и контрактов | CH07 Экономика информации |
| 7F | Лаборатория государственной политики и налогов | CH06 Благосостояние и государственные экономики |
| 6F | Рыночный клиринговый центр · управление активами | CH05 Общее равновесие и рынки активов |
| 5F | Центр стратегии и переговоров | CH04 Игры и олигополия |
| 4M | Лаунж для промежуточного контроля | Промежуточное резюме и квиз (CH0–CH03) |
| 4F | Ценовая стратегия | CH03 Теория рынка |
| 3F | Блок производства и издержек | CH02 Теория производителя |
| 2F | Лаборатория поведения потребителей | CH01 Теория потребителя |
| 1F | Лаборатория моделирования | CH0 Экономические модели и математическое мышление |
| L | Холл · стойка справки | Оглавление · смотреть здание (tower.html) |

3D рисуется с помощью three.js (CDN jsdelivr). Если не загрузилось, можно перемещаться только по указателям справа.

## Состав

| Страница | Этапы ①②③ | Поединок (результат) |
|---|---|---|
| [CH0](00_economic_models.ru.html) Экономические модели и математическое мышление | Фиксация и объяснение · эффективность и справедливость · ограничения и оптимизация | Надо ли ждать до конца, чтобы окупить? (дрозофила) |
| [CH01](01_consumer_choice.ru.html) Теория потребителя | Бюджет и предпочтения · оптимальный выбор и спрос · изменение цены и благосостояние | Пополам против корзины по предпочтениям (дрозофила) |
| [CH02](02_producer_choice.ru.html) Теория производителя | Производственная функция · минимизация издержек · предложение и остановка производства | Пополам против смеси с минимальными издержками (дрозофила) |
| [CH03](03_market_power.ru.html) Теория рынка | Предельный доход и прибыль · чистые потери и регулирование · ценовая дискриминация | Вершина выручки против вершины прибыли (дрозофила) |
| [Промежуточный обзор](03m_midterm_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [CH04](04_game_theory.ru.html) Игры и олигополия | Равновесие Нэша · олигополия Курно · повторение и сотрудничество | Сотрудничество против отклонения при δ = 0.4 (АбаБот) |
| [CH05](05_general_equilibrium.ru.html) Общее равновесие и рынки активов | Обмен и равновесие · время и процентная ставка · разделение риска | Смешать пополам против концентрации (АбаБот) |
| [CH06](06_welfare_policy.ru.html) Благосостояние и государственный сектор | Совокупный излишек · налоговое бремя · экстерналии и пигувианский налог | Прогноз налогового бремени (дрозофила) |
| [CH07](07_information.ru.html) Экономика информации | Ценность информации · неблагоприятный отбор и сигналы · вознаграждение за результат | Покупать ли прогноз (условно) |
| [Итоговый обзор](07f_final_review.ru.html) | Сводка по главам · 20 задач по первоисточнику · 4 рабочих расчёта | — |
| [Тренировочный полигон](practice/index.ru.html) | Фабрика · магазин · страховая · биржа | — |

Страница каждой главы: 3D-здание → обложка → герой → сводка в 3 строки → члены лаборатории → почему эта тема → этапы ①②③ (одно, что стоит унести · почему этот метод · формулы, о которых спрашивает ассистент · бытовые и экономические аналогии · диалог · эксперимент · разбор и ограничения · рабочие советы · 2 вопроса викторины) → дашборд «на одном экране» → поединок → итоги → outro → индекс знаний → пакет онтологии и библиографии → подвал.

## Точность и аудит

- Исправлено 20 терминов первоисточника, которые были непонятны или неверны. Список и обоснования — в [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (отчёт аудита) и в разделе «Где мы писали иначе, чем в первоисточнике» в подвале каждой страницы.
- Все примерные значения пересчитаны заново; экспериментальные данные — это объяснительные модели вымышленных единиц. CH05 — учебный материал, не инвестиционная консультация.
- 20 изображений-инструкций (обложки 12 · сцены поединка 8) выполнены в стиле 16-битного RPG-пиксель-арта и дневной лаборатории; пройден аудит промптов (P1–P14).

## Файлы

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Том 2 — Конспект лекций по «Microeconomic Analysis» Хэла Р. Вэриана (27 глав)

- **Открыть:** https://adminmrobo.github.io/micro_economics/v2/
- Конспекты курса, который автор вёл по «Microeconomic Analysis» Хэла Р. Вэриана. Конспект обновлялся три раза — в 2005, 2008 и 2011 годах; на реальных занятиях использовался в 2014 и 2015 годах.
- В каждой главе: объяснение в 3 шага → **проверка решения формулы графиком** (по одному на шаг, всего 81) → поединок → **динамический дашборд для повторения** (в конце главы) → **3 промпта для генеративного ИИ, пишущего код на Python**.
- Доктор, ассистент (Хару), Исследователь-дрозофила, АбаБот, стажёры 1 Сия и 2 Моа, а также X1, X2, X3 в зале присутствуют в каждой главе.
- Ключевые слова экономики: в каждой главе есть код классификации JEL (Американская экономическая ассоциация); к каждым 220 понятиям и терминам прикреплён основной код JEL, который попадает в пакет онтологии как `dct:subject`. Связи с Викиданными включаем только после проверки через `src/build/link_external.py`.
- Концепция здания: **The Market** — зоны производителей (01–06), потребителей (07–12), рынка (13–16), общего равновесия (17–21), благосостояния и информации (22–25), зоны проверки r1–r5, математическое приложение (26, 27) и тренировочный полигон на крыше.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Пересборка

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Полученные обложки кладутся в `src/build/covers/cover_{ключ}.webp` (1600×900); после пересборки обновятся обложки и миниатюры оглавления.

## Права

Имена персонажей, сюжет и иллюстрации © Ан Сансон (M-Robo). Все права защищены. Запрещены несанкционированное копирование, изменение, распространение и коммерческое использование.
Ссылка на учебный материал: ahnboat_lab_explainer, Ан Сансон (M-Robo), лицензия CC BY-NC 4.0. Эта заметка не предоставляет отдельного права на использование персонажей.
Порядок глав во втором томе (версия 2) следует третьему изданию «Microeconomic Analysis» Хэла Р. Вэриана, но не переносит и не заменяет текст, задачи или доказательства этой книги.

---

<a id="vi"></a>

# Phòng thí nghiệm Kinh tế vi mô — Kinh tế vi mô qua đặt câu hỏi, làm thí nghiệm và kiểm chứng bằng tính toán

> Trong những gì có (ràng buộc), lựa chọn nào đạt được điều mong muốn (mục tiêu) tốt nhất, và khi các lựa chọn đó gặp nhau, giá dừng lại ở đâu?

Đây là loạt bài giải thích phòng thí nghiệm **cho độc giả không chuyên**, làm lại từ giáo trình của tác giả 「Phòng thí nghiệm kinh tế vi mô, bản 1_bản nâng cao」 CH0~CH07. Hình thức giống [Thống kê Bayes cho nhà khoa học dữ liệu](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/). Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; thực tập sinh 1 Sia và thực tập sinh 2 Moa lo phần mở đầu đối đầu, tuyên bố kết quả và tổng kết thí nghiệm; những thành viên X1, X2, X3 chưa công bố đảm nhận câu hỏi từ khán đài.

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/index.vi.html
- Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu tượng 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu bạn vào bằng địa chỉ bản dịch thì sẽ mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/micro_economics/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Tháp chợ C&C (3D)

Màn hình đầu tiên của phần chợ là Tháp chợ của viện nghiên cứu kinh tế hư cấu **C&C (Choice & Constraint)**. Mỗi chợ là một phòng thí nghiệm, mỗi phòng thí nghiệm là một tầng. Các phòng trong mặt bằng tầng chính là các bước của trang đó (bàn hướng dẫn = tóm tắt 3 dòng, bước ①②③, phòng điều khiển = bảng điều khiển, sảnh đối đầu, bàn tổng kết, thư viện).

| tầng | phòng thí nghiệm | trang |
|---|---|---|
| R | Sân thực hành trên sân thượng | Trình mô phỏng nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch |
| 9F | Sảnh kiểm tra cuối kỳ | Tổng kết và câu hỏi trắc nghiệm cuối kỳ (CH04~CH07) |
| 8F | Trung tâm thông tin·hợp đồng | CH07 Kinh tế học thông tin |
| 7F | Phòng nghiên cứu chính sách công·thuế | CH06 Phúc lợi và kinh tế công cộng |
| 6F | Trung tâm thanh toán thị trường · Phòng quản lý tài sản | CH05 Cân bằng tổng quát và thị trường tài sản |
| 5F | Trung tâm chiến lược·đàm phán | CH04 Trò chơi và độc quyền nhóm |
| 4M | Phòng nghỉ kiểm tra giữa kỳ | Tổng kết và câu hỏi trắc nghiệm giữa kỳ (CH0~CH03) |
| 4F | Pricing Strategy Office | CH03 Lý thuyết thị trường |
| 3F | Trụ sở sản xuất·chi phí | CH02 Lý thuyết sản xuất |
| 2F | Phòng nghiên cứu hành vi tiêu dùng | CH01 Lý thuyết người tiêu dùng |
| 1F | Phòng thiết kế mô hình | CH0 Mô hình kinh tế và tư duy toán học |
| L | Sảnh · bàn hướng dẫn | Mục lục · xem tòa nhà (tower.html) |

3D được vẽ bằng three.js (jsdelivr CDN). Nếu không tải được, bạn vẫn có thể di chuyển chỉ bằng bảng hướng dẫn bên phải.

## Cấu trúc

| trang | Bước ①②③ | Đối đầu (kết quả) |
|---|---|---|
| [CH0](00_economic_models.vi.html) Mô hình kinh tế và tư duy toán học | Cố định và giải thích · hiệu quả và công bằng · ràng buộc và tối ưu hóa | Muốn gỡ vốn thì phải chơi đến cùng? (Ruồi giấm) |
| [CH01](01_consumer_choice.vi.html) Lý thuyết người tiêu dùng | Ngân sách và sở thích · lựa chọn tối ưu và cầu · thay đổi giá và phúc lợi | Giỏ hàng chia đôi vs giỏ hàng theo sở thích (Ruồi giấm) |
| [CH02](02_producer_choice.vi.html) Lý thuyết người sản xuất | Hàm sản xuất · tối thiểu hóa chi phí · cung và ngừng hoạt động | Chia đôi vs phối trộn chi phí tối thiểu (Ruồi giấm) |
| [CH03](03_market_power.vi.html) Lý thuyết thị trường | Doanh thu biên và lợi nhuận · tổn thất vô ích và điều tiết · phân biệt giá | Đỉnh doanh thu vs đỉnh lợi nhuận (Ruồi giấm) |
| [Tổng kết giữa kỳ](03m_midterm_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [CH04](04_game_theory.vi.html) Trò chơi và độc quyền nhóm | Cân bằng Nash · độc quyền Cournot · lặp lại và hợp tác | Hợp tác vs đi lệch với δ = 0.4 (AbaBot) |
| [CH05](05_general_equilibrium.vi.html) Cân bằng tổng quát và thị trường tài sản | Trao đổi và cân bằng · thời gian và lãi suất · chia sẻ rủi ro | Trộn chia đôi vs tập trung (AbaBot) |
| [CH06](06_welfare_policy.vi.html) Phúc lợi và kinh tế công | Tổng thặng dư · đổ gánh thuế · ngoại部性 và thuế Pigou | Dự đoán gánh nặng thuế (Ruồi giấm) |
| [CH07](07_information.vi.html) Kinh tế học thông tin | Giá trị của thông tin · lựa chọn đối nghịch và tín hiệu · tiền thưởng theo kết quả | Có mua dự báo không (có điều kiện) |
| [Tổng kết cuối kỳ](07f_final_review.vi.html) | Tóm tắt từng chương · 20 bài tập dữ liệu gốc · 4 tính toán nghiệp vụ | — |
| [Sân thực hành](practice/index.vi.html) | Nhà máy · cửa hàng · công ty bảo hiểm · sàn giao dịch | — |

Mỗi trang chương: tòa nhà 3D → bìa → phần mở đầu → tóm tắt 3 dòng → các thành viên phòng thí nghiệm → vì sao chủ đề này → bước ①②③ (điều cần mang về · vì sao dùng phương pháp này · công thức trợ lý hỏi · ví dụ đời thường/kinh tế · hội thoại · thí nghiệm · lời giải và giới hạn · mẹo nghiệp vụ · 2 câu trắc nghiệm) → bảng điều khiển tổng quan → đối đầu → tổng kết → kết thúc → chỉ mục tri thức → gói bản thể học·thư mục → chân trang.

## Độ chính xác và kiểm toán

- Đã sửa 20 thuật ngữ dữ liệu gốc mơ hồ hoặc sai. Danh sách và căn cứ nằm trong [docs/AUDIT_REPORT.md](docs/AUDIT_REPORT.md) (báo cáo kiểm toán) và mục "Chỗ viết khác với dữ liệu gốc" ở chân trang từng trang.
- Tất cả giá trị ví dụ đã được tính lại; dữ liệu thí nghiệm là mô hình minh họa cho đơn vị hư cấu. CH05 mang tính giáo dục và không phải tư vấn đầu tư.
- 20 chỉ dẫn hình ảnh (12 bìa · 8 cảnh đối đầu) theo phong cách pixel art RPG 16-bit · phòng thí nghiệm ban ngày, đã vượt qua kiểm toán prompt (P1~P14).

## Tệp

```
index.html · tower.html            목차 · 3D 건물 보기
00_…html ~ 07_…html                장 해설 (한 파일)
03m_… · 07f_…html                  중간·기말 요약정리 및 퀴즈
practice/index.html                마지막 장 · 실전 연습장
KG_00_registry.json                시리즈 지식 그래프 등록부
assets/og/cover_*.jpg              공유 미리보기(대체 이미지)
docs/AUDIT_REPORT.md               감사보고서
docs/IMG_PROMPTS_all.md            그림 지시문 20장 (Genspark용)
docs/COVER_PROMPTS_series.md       표지 12장만 모은 지시문
docs/PROMPT_AUDIT_table.md         프롬프트 감사 자동 점검표
src/pages/*.py                     페이지 데이터
src/build/                         빌드 도구 (sims.js 실험 24개, dash.js 대시보드 8개, tower.* 3D 건물)
v2/                                2권(Varian 강의노트 27장) — 아래 "2권" 참고
archive/                           이전 판 원본 — 버전1(8장)·버전2(교과서 27장)·블로그 35편
```

## Tập 2 — Giáo trình Varian 『Microeconomic Analysis』 (27 chương)

- **Xem ngay:** https://adminmrobo.github.io/micro_economics/v2/
- Đây là giáo trình của bài giảng do tác giả thực hiện theo 『Microeconomic Analysis』 của Hal R. Varian. Giáo trình được cập nhật ba lần vào 2005, 2008, 2011, và được dùng trong lớp học thực tế vào 2014, 2015.
- Mỗi chương: giải thích 3 bước → **kiểm chứng lời giải toán bằng đồ thị** (mỗi bước 1 hình, tổng 81 hình) → đối đầu → **bảng điều khiển động để ôn tập** (cuối chương) → **3 prompt AI sinh mã Python**.
- Tiến sĩ, Trợ lý (Haru), Nhà nghiên cứu Ruồi giấm, AbaBot, thực tập sinh 1 Sia, thực tập sinh 2 Moa và X1, X2, X3 ở khán đài xuất hiện trong mọi chương.
- Mã phân loại kinh tế: mỗi chương có mã phân loại JEL (Hiệp hội Kinh tế học Hoa Kỳ), mỗi 220 khái niệm·thuật ngữ được gắn một mã JEL tiêu biểu và đưa vào gói bản thể học dưới dạng `dct:subject`. Liên kết Wikidata chỉ đưa vào những liên kết đã được kiểm tra bằng `src/build/link_external.py`.
- Ý tưởng tòa nhà: **The Market (Chợ)** — khu sản xuất (01~06), tiêu dùng (07~12), thị trường (13~16), cân bằng tổng quát (17~21), phúc lợi·thông tin (22~25), các khu điểm kiểm tra r1~r5, phụ lục toán (26·27), và sân thực hành trên sân thượng.

```
v2/index.html · v2/tower.html      2권 목차 · 3D 건물 보기
v2/01_…html ~ v2/27_…html          장 해설
v2/r1_…html ~ v2/r5_…html          구역 점검(요약·원자료 문제·업무 계산)
v2/practice/index.html             실전 연습장
v2/assets/og/cover_*.jpg           2권 공유 미리보기(대체 이미지)
v2/terms.html · v2/KG_terms_index.csv   2권 경제학 색인어(JEL 분류)
docs/AUDIT_REPORT_v2.md            2권 감사보고서
docs/COVER_PROMPTS_v2.md           2권 표지 지시문 34장(16비트 RPG 픽셀아트, 흰 배경)
src/pages_v2/*.py                  2권 페이지 데이터
```

```bash
cd src
python3 build/build.py ../v2 --v2        # 2권 34쪽 + KG 등록부
python3 build/make_placeholders_v2.py    # (선택) 2권 대체 썸네일·공유 미리보기
```

## Cách dựng lại

```bash
cd src
python3 build/build.py ..                # 저장소 루트에 12쪽 + KG 등록부 생성
python3 build/make_placeholders.py       # (선택) 대체 썸네일·공유 미리보기
python3 build/make_docs.py               # (선택) 그림 지시문과 프롬프트 감사표
```

Đặt ảnh bìa nhận được vào `src/build/covers/cover_{khóa}.webp` (1600×900) rồi dựng lại, bìa và ảnh thu nhỏ trong mục lục sẽ thay đổi.

## Bản quyền

Bản quyền tên nhân vật, thiết lập và tranh © Ahn Sangsun (M-Robo). Bảo lưu mọi quyền. Cấm sao chép, sửa đổi, phân phối hoặc sử dụng thương mại khi chưa được phép.
Tham khảo cấu trúc giáo dục: ahnboat_lab_explainer, Ahn Sangsun (M-Robo), Ghi công–Phi thương mại 4.0 Quốc tế. Thông báo này không cấp quyền sử dụng riêng cho nhân vật.
Trình tự chương của tập 2 (phiên bản 2) theo ấn bản thứ 3 của Hal R. Varian 『Microeconomic Analysis』, nhưng không sao chép hay thay thế nội dung, bài tập hay chứng minh của cuốn sách đó.
