# MLB 심판의 스트라이크 판정은 무엇에 흔들리는가

ABS(자동 볼·스트라이크 판정) 도입 이전 MLB 심판의 볼/스트라이크 판정이
투구 위치 외의 요인에 얼마나 좌우되었는지 분석한다. 2024-2025 시즌
Statcast 투구 데이터를 사용한다.

데이터 사이언스 튜토리얼 형식으로, 데이터 수집부터 정제, 탐색적 분석,
가설 검정, 머신러닝, 결론까지 전 과정을 다룬다.

**튜토리얼 보기: https://haeram7.github.io/strikezone-lab/**

---

## 다루는 질문

같은 위치에 온 공도 경기 상황이나 선수 특성에 따라 스트라이크 판정 확률이 달라지는가?

- **상황 요인** — 볼카운트, 아웃 수, 점수 차, 주자 상황
- **선수 요인** — 2023년 제구력 점수 상·하위 투수(H5), 선구안 점수 상·하위 타자(H6)

스트라이크 존 경계에 걸친 공만 추려, 투구 위치를 통제한 뒤 두 요인군의
판정 차이를 비교한다. 선수별 수상 이력과 심판이 인식한 평판은 측정하지 않는다.

## 데이터

| | |
|---|---|
| 출처 | [Baseball Savant (Statcast)](https://baseballsavant.mlb.com/statcast_search), [pybaseball](https://github.com/jldbc/pybaseball) |
| 시즌 | 2024-2025 정규시즌 |
| 대상 | 타자가 스윙하지 않은 판정구 |
| 선수 구분 | [2023 Baseball Savant](https://baseballsavant.mlb.com/leaderboard/custom?year=2023), [MLB 투수 기록](https://www.mlb.com/stats/pitching/innings-pitched/2023) |
| 보조 자료 | [Catcher Framing 리더보드](https://baseballsavant.mlb.com/leaderboard/catcher-framing) |

2026년은 ABS 도입으로 스트라이크 존 정의와 측정 기준이 바뀌어 제외했다.

## 구성

```
notebooks/
├── 00_data.ipynb        수집·정제
├── 01_baseline.ipynb    기준 모델, 탐색적 분석
├── 02_situation.ipynb   상황 요인 분석
├── 03_player.ipynb      선수 요인 분석
└── final.ipynb          합본 (index.html의 원본)

data/
├── clean.parquet        정제된 투구 데이터
└── player_groups.csv    선수 그룹 명단

models/
└── baseline.json        기준 모델 계수
```

작업 규칙과 변수 정의는 [GUIDELINE.md](GUIDELINE.md)에 있다.

## 재현 방법

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyter lab
```

`data/clean.parquet`이 레포에 포함되어 있으므로 `01_baseline.ipynb`부터
바로 실행할 수 있다. 데이터를 처음부터 수집하려면 `00_data.ipynb`를
실행한다 (Statcast 다운로드에 시간이 걸린다).

[선수 분석](notebooks/03_player.ipynb)만 확인하려면 기본 설정으로 처음부터 전체 실행한다.
기준 확률이 있는 공통 데이터와 [저장된 선수 명단](data/player_groups.csv)을 사용하므로
앞 단계의 재실행이나 다운로드가 필요 없다. 명단 자체를 다시 만들 때만 `REBUILD_GROUPS = True`로
설정한다. 이 경우 2023년 원자료 캐시가 없으면 공식 기록을 내려받아 명단을 갱신한다.

## 참고 문헌

- Green & Daniels, [*What Does it Take to Call a Strike? Three Biases in Umpire Decision Making*](https://www.sloansportsconference.com/research-papers/what-does-it-take-to-call-a-strike-three-biases-in-umpire-decision-making), MIT Sloan Sports Analytics Conference
- Kim & King, [*Seeing Stars: Matthew Effects and Status Bias in Major League Baseball Umpiring*](https://orgtheory.wordpress.com/wp-content/uploads/2014/03/kimking-seeing-stars-ms-forthcoming.pdf), Management Science 60(11), 2014
- [*Bayesian sensory integration explains ball-count bias in MLB umpires*](https://www.nature.com/articles/s44271-026-00534-4), Communications Psychology, 2026
- [*The psychophysics of home plate umpire calls*](https://www.nature.com/articles/s41598-024-52402-y), Scientific Reports, 2024

## 팀

- 이름 — 상황 요인
- 이름 — 선수 요인
