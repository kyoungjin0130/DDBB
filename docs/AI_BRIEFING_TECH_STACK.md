# 🧠 AI Briefing System Tech Stack

메인 페이지의 **3개 카드 로테이션 브리핑** 및 **오늘의 베이커리 무드** 기능에 사용된 기술 스택 정리입니다.

---

## 🎨 Frontend (프론트엔드)
사용자에게 보여지는 UI/UX 구성 및 실시간 애니메이션 레이어입니다.

- **React 18**: 컴포넌트 기반 UI 아키텍처 및 상태 관리 (`useState`, `useEffect`).
- **Framer Motion**: 카드 로테이션 시 적용되는 부드러운 Slide-in & Fade-in 애니메이션 처리.
- **Lucide React**: 브리핑(🧠), 재고(📦), 전략(🎯) 각 섹션을 직관적으로 나타내는 벡터 아이콘.
- **Axios**: 백엔드 REST API와의 비동기 통신 및 실시간 데이터 페칭.
- **Responsive CSS**: 매장 내 대형 모니터나 태블릿에서도 최적화되어 보이도록 설계된 반응형 레이아웃 및 애니메이션 스타일링.
- **Main Logic**: 
  - 10초 주기 카드 자동 전환 (`setInterval`).
  - 1시간 주기 AI 인사이트 자동 갱신 및 캐싱 관리.

---

## ⚙️ Backend (백엔드)
매장 데이터를 수집하고 AI에게 전달하기 위한 인프라 레이어입니다.

- **Spring Boot 3.5.7 (Java 17)**: 전체 시스템의 코어 엔진 및 RESTful API 서버.
- **Spring Data JPA**: MySQL 데이터베이스에 저장된 매출 및 재고 테이블에 효율적으로 접근.
- **Weather Service Integration**: 외부 기상청 API(OpenWeatherMap)를 연동하여 실시간 기온 및 하늘 상태 수집.
- **OpenAI Java SDK (`theokanning`)**: 자바 환경에서 OpenAI API를 안정적으로 호출하기 위한 SDK.
- **REST API Subsystems**:
  - `/api/dashboard/insights`: AI 분석 결과 전달 엔드포인트.
  - `/api/weather/today`: 실시간 기상 데이터 전달 엔드포인트.

---

## 🤖 AI / Data Engineering (AI 및 데이터 엔지니어링)
데이터를 지능적인 비즈니스 인사이트로 변환하는 핵심 로직 레이어입니다.

- **LLM Model**: **OpenAI `gpt-4o-mini`** (고성능, 저지연 분석 모델).
- **Prompt Engineering**: 
  - '15년 경력의 베이커리 컨설턴트' 페르소나 적용.
  - 데이터 증강(Data Augmentation): 원시 매출 데이터를 주간 트렌드 및 전일 대비 증감률로 가공하여 전달.
- **Real-time Pipeline**: 
  - `Sales` + `Inventory` + `Weather` 데이터를 결합하여 Context 구축.
  - 비정형 AI 응답을 정형 데이터(Mood, Brief, Insight, Strategy)로 변환하는 가공 로직.
- **Expert System**: 날씨별 매출 영향도(폭염 시 가벼운 제품 추천 등)를 사전에 정의하여 AI의 판단 정확도 보정.

---

## 🛠 시스템 아키텍처 요약
1. **Data Collection**: DB(매출/재고) + External(날씨) 데이터 수집.
2. **Context Building**: 백엔드에서 AI를 위한 상세 상황 설명(프롬프트) 구성.
3. **AI Inference**: OpenAI를 통해 지능적인 경영 조언 생성.
4. **Visual Delivery**: React & Framer Motion을 통해 매장 관리자에게 역동적으로 전달.
