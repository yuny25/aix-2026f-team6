# 프로젝트명 / Project Name

> 한 줄 소개 — 누구의 어떤 문제를 해결하는가
> One line — whose problem does this solve?

**배포 URL / Live URL:** [(13주차에 작성 / add in Week 13)](https://aix-2026f-team6-dv6eynpastcb7x8zlcurfs.streamlit.app/)

## 1. 문제 정의 / Problem Definition
- 사용자 / Users:서로의 일상을 공유하고 싶지만 각자의 바쁜 일상으로 충분한 소통 시간을 확보하기 어려운 3~5명의 10대·20대 친구 모임
- 상황 / Situation:하루 일과를 마친 저녁이나 여유 시간이 생겼을 때, 단체 채팅방이나 온라인 모임에서 가볍게 소통하는 상황
- 페인포인트 / Pain point:반복되는 일상으로 인해 대화 소재가 단조로워지고, 시간적·경제적 여유 부족으로 오프라인 만남이 어려워 모임 내 유대감을 유지하기 힘듦
- 성공 기준 / Success criteria:별도 회원가입이나 로그인 없이 6자리 방 코드만으로 모임원이 참여해 일상을 입력하고, AI 소설 변환과 익명 투표를 거쳐 최종 결과(전체 순위·득표수·1위 소설·AI 삽화)를 함께 확인하는 것

## 2. 사용자 확인 / User Validation
설문조사(10~20대 74명) 및 심층 인터뷰(대학생 2명)를 통해 '바쁜 일상 속 연락 부담'과 '반복되는 대화 소재 고갈'이 핵심 문제임을 검증했습니다.
인터뷰 3명 요지 / Summary of three interviews:
1.**20세 대학생(여):** 바쁘거나 여유가 없을 때는 답장을 미루게 되며, 따로 연락할 명분이 없을 때 SNS로 근황을 확인하며 연을 이어감.
2.**21세 대학생(여):** 주로 일상 잡담이나 최근 근황 위주로 대화하며, 혼자 쉬고 싶거나 번거로워 연락을 미루는 경우가 있음.
3.**설문·인터뷰 종합 인사이트:** 10~20대 응답자의 79.7%가 최근 한 달간 소통 어려움을 겪었으며, 대규모 커뮤니티보다 친밀한 3~5명 소규모 그룹 단위로 짧은 글을 AI 소설로 변환해 익명 투표하는 방식에 높은 흥미를 보임.

## 3. 실행 방법 / How to Run
```bash
```bash
git clone [https://github.com/yuny25/aix-2026f-team6.git](https://github.com/yuny25/aix-2026f-team6.git)
cd aix-2026f-team6

# 설치 / install
pip install -r requirements.txt

# 실행 / run
streamlit run novelstreamlit.py
```
필요한 환경변수 / Required environment variables: `.env.example` 참고
- 로컬 실행 시 프로젝트 루트의 .streamlit/secrets.toml 또는 환경변수에 소설 생성용(TEXT_API_KEY) 및 삽화 생성용(IMAGE_API_KEY) Google Gemini API 키를 설정해야 합니다.

- 다인원 동시 테스트 시 브라우저 쿠키(dayfic_d)와 URL 파라미터(u)로 기기를 구분하므로, 다른 참여자로 테스트할 때는 시크릿 창 또는 서로 다른 브라우저/기기로 접속해 주세요.

## 4. 아키텍처 / Architecture
![architecture](docs/architecture.png)

- 표현 계층 / Presentation: novelstreamlit.py 내 UI 렌더링 및 상태 갱신 담당 (view_home, view_input, view_vote, view_closed, view_room, apply_theme, apply_layout_css, @st.fragment 5초 간격 실시간 현황 갱신)
- 로직 계층 / Logic:방 단계 전이, 익명 투표 집계·순위 계산, AI 프롬프트 구성 및 지수 백오프 재시도·후처리 담당 (effective_phase, create_room, join_room, start_vote, cast_vote, tally, ranking, build_story_prompt, gemini_text, gemini_image, convert_story, submit_story)
- 데이터 계층 / Data:로그인·DB 없이 서버 메모리(Store, @st.cache_resource + threading.RLock)에 방·작품·투표 데이터를 보관하며, 쿠키(dayfic_d)와 URL 쿼리 파라미터(u)의 32자리 16진수 UUID로 기기 및 방장 권한을 식별 (init_identity, get_store)

## 5. 기술 스택과 선택 이유 / Tech Stack and Rationale
- Python + Streamlit (Codespaces 개발, Community Cloud 배포): 화면 UI와 백엔드 로직을 Python 단일 언어로 빠르게 구현하고 GitHub 연동을 통해 즉시 배포하기 위해 선택했습니다.

- 서버 메모리 Store (@st.cache_resource + RLock): 회원가입과 외부 DB 구축 없이 6자리 방 코드만으로 참여자들이 실시간 데이터를 공유하도록 설계했으며, 동시 요청 충돌을 Lock으로 안전하게 제어합니다.

- Google Gemini API (gemini-3.1-flash-lite / gemini-3.1-flash-image): 빠른 응답 속도의 한국어 장르 소설 변환과 1위 작품 기반 AI 삽화 생성을 구현했으며, 소설용·삽화용 API 키를 분리해 보안 및 비용 리스크를 줄였습니다.

- requests + 지수 백오프 재시도 & st.secrets: 일시적인 API 오류(429, 5xx)에 대응하기 위해 2·4·8초 간격 최대 4회 재시도를 적용하고, API 키가 저장소에 노출되지 않도록 secrets로 분리 관리했습니다.

## 6. 팀 구성 / Team
| 이름 Name | 담당 영역 Area | 주요 이슈 Issues |
|---|---|---|
| 장윤영 | 기능 구현(프론트, AI연동 세션 관리 | #1,#3,#4,#5,#6,#7,#8,#9 |
| 김현승 | 기획, 검토(PM), 프롬프트 개선 | #2 |
| 박정하 | PPT제작 | - |
| 이다현 | 자료 조사(인터뷰 분석) | - |

## 7. 라이선스 / License
MIT — 선택 이유 / Why:
