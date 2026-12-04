# MONGLETRIP
### AI 협업형 여행 플래너

<img width="854" height="476" alt="image" src="https://github.com/user-attachments/assets/a6feefcb-92b7-4ff6-9dac-b58427557fc1" />

여러 명이 함께 여행 계획을 세울 때 생기는 **일정 조율 · 장소 선정 · 비용 정산**의 번거로움을 AI 추천과 공동 작업 기능으로 한 번에 해결하는 여행 플래너입니다.

---

## 기능 소개

### 회원가입 및 로그인

<img width="854" height="478" alt="스크린샷 2026-12-04 165807" src="https://github.com/user-attachments/assets/1718f953-bab4-4142-8f0b-2f7c767609bf" />

- 카카오 및 네이버 로그인 API 연동
- mySQL에 사용자 정보가 없을 경우 회원가입 화면으로 이동
- 이름, 전화번호, 성별, 생년월일, 국적 입력 + 사용자 취향의 여행 스타일 선택
- 마이페이지에서 저장된 정보 확인 가능

### 여행방 생성

<img width="850" height="475" alt="image" src="https://github.com/user-attachments/assets/265f0500-9510-4b44-a9d2-893bca6e8003" />

- 메인화면 '계획 세우기' 버튼 또는 사이드바 '새로운 계획 만들기' 버튼으로 생성
- 여행방 이름, 시작일, 종료일 입력
- 계획 중인 여행방이 없으면 메인 두루미 캐릭터 이미지가 변경됨

### 사이드바

<img width="851" height="476" alt="image" src="https://github.com/user-attachments/assets/17e29a7e-ce56-4c53-8b54-35e86d0850fe" />

- 좌측 상단 버튼으로 사이드바 열기
- 현재 계획 중인 여행방 목록 확인
- 새 여행방 생성 / 기존 여행방 삭제
- 여행방 선택 시 해당 여행방 상태로 이동

### 날짜 페이지

<img width="850" height="474" alt="image" src="https://github.com/user-attachments/assets/1cec365a-a7d6-4acb-ab81-4e2ef660fd7b" />

- **내 가능 날짜 추가**: 캘린더에서 여행 가능한 날짜 선택
- **AI 추천 날짜**: 입력된 날짜들로 최적의 추천 날짜 제공
  - 참여 가능 인원에 따른 퍼센트 도출
  - 교집합 분석, 일정 충돌 최소화, 최대 인원 가능 날짜 우선
- 추천 날짜 중 투표 → 최다 득표 날짜가 최종 날짜로 확정

### 후보지 페이지

<img width="851" height="476" alt="image" src="https://github.com/user-attachments/assets/6d25b314-df8a-455b-b1b0-7d4a792197c1" />

- **AI 추천 관광지**: 여행 장소 기반 추천 장소 제안
- **친구 제안 장소**: 새로운 장소 제안하기 버튼으로 직접 추천
- 투표 버튼으로 추천 장소 투표 (❤️ = 득표수)
- 일정에 추가 버튼 → 날짜·시간 입력 후 일정표로 전환

### 일정표 페이지

<img width="851" height="478" alt="image" src="https://github.com/user-attachments/assets/ab092cae-bc06-4d6f-a542-6f46241b6ae3" />

- 후보지 페이지에서 '일정표 추가'를 누르면 이동
- 날짜와 시간을 입력해 일정표에 추가, 장소명은 선택한 장소로 자동 입력
- 잘못 입력한 경우 펜 아이콘(수정 버튼)으로 수정 가능

### 예산 페이지

<img width="851" height="476" alt="image" src="https://github.com/user-attachments/assets/c3c41001-111e-4155-838b-b934615c2f1b" />

- **전체 예산 현황**: 사용자별 가능 예산과 지출 계산/표기
- **개인별 예산 + 지출 기록**: 예산 추가, 지출 항목·금액·공용/개인·결제자·메모 입력
- **정산하기**: 공용 지출은 정산 목록에 자동 추가, 정산 계산하기로 정산 여부 표시

### 체크리스트 페이지

<img width="850" height="473" alt="image" src="https://github.com/user-attachments/assets/9bf162ec-f1c0-4967-ad51-5bbfd97b70a3" />

- **공용 체크리스트**: 내용, 담당자, 마감일 입력
- **개인 체크리스트**: 내용, 메모 입력

### 커뮤니티 페이지

<img width="851" height="478" alt="image" src="https://github.com/user-attachments/assets/97575df4-3a00-4ea0-9266-34815e09dea5" />

- 새 글 작성 버튼으로 게시글 작성, 공감·댓글 기능
- 익명성을 위해 작성자 제외 모든 사용자에게 '루미+번호' 형태 닉네임 부여
- 검색 기능으로 특정 게시글 조회 및 열람
