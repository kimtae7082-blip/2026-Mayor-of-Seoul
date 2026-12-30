# 서울시장 모의 개표와 공약 기사

**계속 바뀌는 개표 수치, 어떻게 확인하고 보도할까?**

개표 수치가 바뀌면 지도와 화면이 갱신되고, 기사 초안이 만들어지고, 사람이 검토한 뒤 공개하는 과정을 보여 주는 교육용 프로젝트입니다.

> **개표 수치 · 순위 · 당선 결과는 모두 가상입니다.** 오세훈 후보의 주거 공약 일부는 실제 수집 자료이고, 나머지 공약은 교육용 가상 자료입니다.

[팀 원본 레포](https://github.com/BTS-Trio/2026-Mayor-of-Seoul) · [상세 문서](README_DETAIL.md)

![모의 개표 홈 화면. 개표율, 자치구 지도, 득표율, 기사 초안 알림. 모든 수치는 가상](demo/docs/screenshots/dashboard.webp)

*모의 개표 홈 · 화면의 수치는 모두 가상*

## 한눈에 보기

| 문제 | 데이터 | 분석 | 결과 |
| --- | --- | --- | --- |
| 수치가 계속 바뀌는 개표 상황에서 숫자와 출처를 다시 확인하기 어렵다 | 서울 25개 자치구 · 31단계 가상 집계, 주거 공약 자료 | 선두 변화와 개표율 구간 감지, 공약 원문 검색 | 근거가 붙은 기사 초안 → 사람이 승인한 뒤 공개 |

## 무엇을 할 수 있나요?

| 기능 | 내용 |
| --- | --- |
| 모의 개표 보기 | 전체 개표율과 자치구별 득표를 지도에서 확인 |
| 기사 초안 자동 생성 | 개표율 10% 단위, 선두 변경, 최종 집계 때 초안 생성 |
| 초안 검토 | 숫자와 출처를 대조하고 승인 또는 반려 |
| 공약 검색 | 질문으로 주거 공약을 찾고 PDF 쪽수까지 확인 |
| 기사 모아보기 | 승인된 기사만 모아 읽기 |

| 기사 초안 검토 | 기사 모아보기 |
| --- | --- |
| ![초안 본문과 집계 근거, 승인과 반려 버튼](demo/docs/screenshots/vote-review.webp) | ![승인된 기사 목록](demo/docs/screenshots/article-archive.webp) |

## 만드는 과정

가상 집계 제작 → 실시간 전송 → 지도 · 득표율 표시 → 기사 초안 생성 → 사람의 검토 → 공개

## 팀원과 역할

| 이름 | 담당 |
| --- | --- |
| 윤 | 후보 · 공약 자료, 가상 개표 데이터, 공약 검색과 기사 근거 연결 |
| 태 | DB · 서버 연결 설계, 개표 화면 연결, 기사 검토 · 승인 연결 |
| 흠 | 화면 · 메뉴 설계, 개표 화면 연결, 기사 검토 · 승인 연결, 방송 영상 준비 |

## 사용 기술

| 분야 | 도구 |
| --- | --- |
| 서버 | Python · FastAPI · WebSocket |
| 화면 | HTML · CSS · JavaScript |
| 데이터 | SQLite · CSV · JSONL · PDF |

## 실행하기

Windows PowerShell 기준입니다. 저장소 최상위 폴더에서 한 번만 준비합니다.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r demo/requirements.txt
```

**터미널 1 | 가상 개표 수치를 보내는 서버**

```powershell
cd demo
..\.venv\Scripts\python.exe -m uvicorn election_source:app --host 127.0.0.1 --port 8001
```

**터미널 2 | 화면을 보여 주는 서버**

```powershell
cd demo
$env:ELECTION_REVIEW_KEY = [System.Net.NetworkCredential]::new("", (Read-Host "방송 서버 검토 키" -AsSecureString)).Password
..\.venv\Scripts\python.exe -m uvicorn app:app --host 127.0.0.1 --port 8000
```

검토 키는 직접 정합니다. 기사를 승인할 때 같은 값을 입력하면 됩니다. 두 터미널을 켜 둔 채 `http://127.0.0.1:8000/`을 열면 약 60초 동안 개표가 재생됩니다.

## 더 자세히 보기

[기획서](README_DETAIL.md#1-기획서) · [화면 설계서](README_DETAIL.md#4-화면-설계서) · [ERD](README_DETAIL.md#5-erd) · [API 명세서](README_DETAIL.md#6-api-명세서) · [시스템 아키텍처](README_DETAIL.md#7-시스템-아키텍처) · [테스트 결과서](README_DETAIL.md#9-테스트-결과서) · [사용자 매뉴얼](README_DETAIL.md#10-사용자-매뉴얼)

## 데이터 출처·저작권

- 개표 데이터와 가상 후보의 공약서는 팀이 교육용으로 만들었습니다.
- 오세훈 후보의 공약은 중앙선거관리위원회 공약 PDF 수집본을 사용했습니다. 자료 목록은 [sources.csv](demo/data/sources.csv)에 있습니다.
- 후보자 사진은 교육용 합성 이미지이고 정당은 가상입니다. [후보자 명단 안내](docs/broadcast-roster/README.md)에서 확인할 수 있습니다.
