# 설치 가이드 (Windows 11 기준)

## 1. 기본 도구
| 도구 | 확인 명령 | 용도 |
|---|---|---|
| Node.js (LTS) | `node -v`, `npx -v` | Filesystem MCP |
| uv | `uv --version` | mcp-obsidian, Zotero MCP, NotebookLM MCP |
| Git | `git --version` | mcp-obsidian 소스 받기 |

PowerShell 실행 정책: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`

## 2. MCP 서버별 설정
1. **Filesystem MCP** — 설치 없이 npx로 실행. config의 마지막 인자에 실험 결과 폴더만 지정(그 폴더 밖은 읽지 못함). 필요하면 `--read-only` 고려.
2. **Semantic Scholar MCP** — 본인이 설치한 서버의 실행 명령을 config에 넣음. API 키가 없으면 429(요청 한도)가 자주 나므로 키 신청 권장.
3. **Obsidian MCP** — Obsidian 설정 → 커뮤니티 플러그인 → 제한 모드 끄기 → "Local REST API" 설치·활성화 → API 키 복사. `git clone` 한 mcp-obsidian 폴더를 config의 `--directory`에 지정. HOST는 `127.0.0.1`, PORT는 숫자만(전체 URL 아님).
4. **Zotero MCP** — `uv tool install zotero-mcp-server` → `zotero-mcp setup`. Zotero 7 설정에서 로컬 API 허용. 첫 쓰기 때 Zotero에 뜨는 권한 창에서 "항상 허용".
5. **NotebookLM MCP** — `uv tool install notebooklm-mcp-cli` → `nlm login`(브라우저 로그인).
6. **Hugging Face** — claude.ai 설정 → 커넥터에서 Hugging Face 연결(로컬 MCP 아님).

> 각 서버의 실제 실행 명령 이름은 설치한 버전에 따라 다를 수 있으니, 설치 후 터미널에서 실행되는 이름으로 config를 맞추세요.

## 3. config 적용
- 파일 위치: `%APPDATA%\Claude\claude_desktop_config.json`
- JSON 문법 확인: 서버 블록 사이 쉼표, 중괄호 짝. `python -c "import json;json.load(open('claude_desktop_config.json',encoding='utf-8'))"`
- Claude Desktop을 트레이에서 완전히 종료한 뒤 다시 실행

## 4. 동작 확인 순서
1. Filesystem: "허용된 폴더 목록 보여줘"
2. Semantic Scholar: 키워드 검색 1회
3. Obsidian: 볼트 파일 목록
4. Zotero: 컬렉션 목록
5. NotebookLM: 노트북 목록
6. Hugging Face: 데이터셋 검색 1회
