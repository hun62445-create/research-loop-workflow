# 실험·원고 결과를 다음 작업으로 잇는 연구 지식 관리 워크플로우

AI기반연구지식관리PBL 텀프로젝트 (2026-2학기) · 기계항공우주공학부 이승헌

실험 결과 파일이나 논문 원고 한 부분을 넣으면 관련 논문·공개 데이터셋을 찾고, 원문에서 조건을 확인한 뒤, 다음 실험(또는 원고 수정) 결정을 근거와 함께 Obsidian 노트로 남기는 워크플로우입니다. Claude Desktop에 MCP 서버 6개를 연결해 한 번의 대화로 4단계를 실행합니다.

```
01 입력          02 검색                 03 정리                     04 산출
실험 결과 폴더 → Semantic Scholar      → Zotero(서지·PDF)          → Obsidian 실험노트
(Filesystem MCP)  Hugging Face(데이터셋) NotebookLM(원문 확인 질의)   결정·근거 링크·할 일
     ↑                                                                     │
     └──────────────── 04의 할 일이 다음 실험 결과로 돌아와 01의 입력이 됨 ──┘
```

## 1회 실행의 정의
질문 1개(실험 결과 1건 또는 원고 쟁점 1건)에 대해 01→04를 끝까지 돌려 결정을 얻은 것. 각 단계 산출물(입력 파일, 검색 건수와 선정 논문, Zotero 컬렉션, NotebookLM 노트북, Obsidian 노트)과 날짜를 주간 일지에 남깁니다.

## 폴더 구성
| 경로 | 내용 |
|---|---|
| `config/claude_desktop_config.example.json` | MCP 서버 등록 예시 (키·토큰 제거) |
| `skill/SKILL.md` | 매 실행을 같은 절차·형식으로 돌리는 Claude 스킬 |
| `templates/note_template.md` | Obsidian 노트 속성·섹션 규칙 |
| `templates/weekly_log_line.md` | 일지 1줄(1회) 작성 형식 |
| `docs/INSTALL.md` | 설치 순서와 확인 방법 |
| `docs/TROUBLESHOOTING.md` | 실제로 겪은 오류, 대응, 남은 한계 |
| `docs/DEMO_PROMPT.md` | 무편집 시연 녹화용 프롬프트와 녹화 체크리스트 |

## 빠른 시작
1. Node.js, Python(uv), Git 설치 → `docs/INSTALL.md`
2. Obsidian에 Local REST API 플러그인 설치·활성화, API 키 복사
3. Zotero 7 실행(로컬 API 사용), Zotero API 키·라이브러리 ID 확인
4. `nlm login`으로 NotebookLM 로그인
5. `config/claude_desktop_config.example.json`을 복사해 `%APPDATA%\Claude\claude_desktop_config.json`에 넣고 `<...>` 값을 채움 → Claude Desktop 완전 재시작(트레이 종료)
6. `skill/SKILL.md`를 Claude 스킬로 등록하고 "R## 실행: <실험 결과 파일> 기준으로 다음 실험 결정" 처럼 요청

## 실제 운영 결과 (2026-12)
| 주차 | 기간 | 실행 | 대상 |
|---|---|---|---|
| 1주차 | 12/5 | 10회 (R01–R10) | 밀링 음향 Edge AI 실험 결과 |
| 2주차 | 12/11 | 10회 (R11–R20) | 밀링 음향 Edge AI 학습·배포 코드 |
| 3주차 | 12/20 | 10회 (R21–R30) | Edge AI 배포·수집 코드, 모델 파일 |

## 민감정보
공개본에는 API 키, 토큰, 개인 경로의 계정명을 넣지 않습니다. config의 `<...>` 자리는 본인 값으로 채우고, 채운 파일은 저장소에 올리지 마세요(`.gitignore` 참고).
