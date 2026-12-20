# 무편집 시연 녹화용 프롬프트

최종 발표의 "구현·시연" 항목 증빙용입니다. 화면 녹화를 켠 상태에서 아래 프롬프트를 Claude에게 그대로 보내면, 1회 실행(입력 → 검색 → 정리 → 산출)이 처음부터 끝까지 도구 호출과 함께 화면에 남습니다.

## 녹화 전 준비 (1분)

1. Obsidian, Zotero 앱을 켜 둔다 (최소화하지 않는다).
2. NotebookLM 로그인이 살아 있는지 확인한다. 만료됐으면 터미널에서 `nlm login`.
3. 작업 표시줄의 시계·날짜가 녹화 화면에 보이게 한다.
4. `claude_desktop_config.json`, `.env`처럼 API 키가 있는 파일은 화면에 열지 않는다.
5. 화면 녹화 시작: Windows는 `Win + Alt + R`(Xbox Game Bar) 또는 OBS. 끊지 않고 한 번에 녹화한다.

## 보낼 프롬프트

```
R31 시연 실행이야. 지금 화면을 녹화하고 있으니 단계마다 무엇을 하는지 한 줄씩 말하면서 진행해줘. 결과를 지어내지 말고, 오류가 나면 숨기지 말고 대응하는 과정을 그대로 보여줘.

0. 연결 확인: Filesystem, Semantic Scholar, Zotero, NotebookLM, Obsidian MCP가 응답하는지 확인하고, 안 되는 것이 있으면 멈추고 알려줘.
1. 입력: Filesystem MCP로 "edge ai 결과 정리/1주차 볼것/sound_dc(origin).py"를 읽고, 다음 실험 결정에 영향을 줄 핵심 값 3개를 짚어서 질문 하나를 정해줘.
2. 검색: Semantic Scholar에서 쿼리 1~3개로 찾아 DOI나 arXiv ID가 있는 논문 2편을 고르고, Hugging Face에서도 관련 데이터셋·모델·문서를 1번 검색해줘. 429가 나오면 잠깐 기다렸다 다시 시도해줘.
3. 정리: 두 논문을 Zotero 컬렉션 "AI연구지식관리_텀프로젝트/R31 <주제>"에 태그 edge-ai-milling, term-project, R31로 저장해줘. NotebookLM에 "Edge AI 밀링 R31 <주제> 원문확인 (오늘 날짜)" 노트북을 만들고, Zotero에 붙은 PDF가 있으면 원문으로, 없으면 초록을 "원문 미확인"이라고 표시해서 넣어줘. 내 파일 요약도 소스로 넣고, 끝에 "소스에 없으면 '소스에 없음'이라고 답해줘"를 붙여 질문해줘.
4. 산출: Obsidian "03 실험노트/Exp-R31 <주제>.md"를 기존 실험노트와 같은 형식(속성 type·run·date·tags, 01 입력 / 02 검색 / 03 정리 / 원문 확인 결과 / 04 산출)으로 만들고, 결정 1개와 관련 기존 노트 링크 2개 이상, 할 일 체크박스 3개를 넣어줘. NotebookLM 답이 원문과 다르면 노트에 고쳐 적어줘.
5. 마무리: 주간 일지에 넣을 1줄([입력] → [검색] → [정리] → [산출] 형식, 오늘 날짜)과 시작·종료 시각을 출력해줘.
```

## 녹화 중에 화면에서 보여줄 것

- Claude 화면: 도구 호출이 펼쳐지는 장면 (filesystem → search_papers → zotero_add_item → notebook_create / source_add / notebook_query → obsidian_put_content)
- Zotero: 새 R31 컬렉션과 논문 2편, PDF 첨부 아이콘
- NotebookLM(웹): R31 노트북과 소스 목록
- Obsidian: Exp-R31 노트를 열고, 그래프 뷰에서 기존 노트와 연결된 것을 확인
- 마지막에 작업 표시줄 시계 (녹화 날짜 증빙)

## 녹화 후

- 영상은 편집하지 않는다 (잘라내기 없이 그대로 제출).
- 그날 실행분은 그 주차의 주간 사용 일지에 1줄로 추가한다.
