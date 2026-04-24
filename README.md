# 🤖 AI Agent Tool Use Practice (LLM 도구 연동 실습)

이 프로젝트는 **LangChain**과 **Google Gemini API**를 활용하여 LLM(대형 언어 모델)이 외부 도구(Tool)를 어떻게 활용할 수 있는지 실습한 코드 모음집입니다. 단순한 텍스트 답변을 넘어, 계산, 웹 검색, 실시간 금융 데이터 수집 등을 수행하는 과정을 담고 있습니다.

## 🌟 메인 프로젝트: AI 기반 주식 차트 분석기
> **실행 파일:** `stock_price_tool_use_web.py`

가장 최근에 완성한 메인 실습으로, 사용자의 자연어 질문에서 주식 종목(Ticker)을 추출하고, `yfinance`를 통해 실제 주가 데이터를 가져와 `Streamlit` 웹 대시보드에 시각화하는 웹 애플리케이션입니다.
- **기능:** 자연어 티커 추출, 야후 파이낸스 데이터 연동, 1개월 기준 주가 라인 차트 시각화
- **실행 방법:** `streamlit run stock_price_tool_use_web.py`

---

## 📁 디렉토리 및 파일 설명

캡처된 프로젝트 폴더(`agent_tool`) 내의 파일들은 각각 다음의 역할을 합니다.

### 🚀 기초 도구 연동 실습 (테스트 코드)
에이전트가 특정 도구를 사용하는 원리를 이해하기 위해 작성된 기초 스크립트들입니다.
- `calculator_tool_use.py` : 사칙연산 등 수학적 계산이 필요할 때 LLM이 계산기 도구를 호출하도록 만든 테스트 코드입니다.
- `wikipedia_tool_use.py` : 정보 검색이 필요할 때 위키피디아 검색 도구를 활용하여 답변을 생성하는 테스트 코드입니다.
- `stock_price_tool_use.py` : UI(웹) 없이 터미널에서 주가 데이터 도구를 연동해본 기초 테스트 코드입니다.

### ⚙️ 설정 및 환경 파일
- `requirements.txt` : 이 프로젝트를 실행하기 위해 필요한 파이썬 라이브러리 목록입니다. (`pip install -r requirements.txt` 로 설치 가능)
- `.env` : API 키(Google Gemini 등)를 안전하게 보관하는 환경 변수 파일입니다. (보안상 GitHub에 업로드하지 않습니다.)
- `.venv/` : 프로젝트에 사용된 독립적인 파이썬 가상 환경 폴더입니다. (용량이 크므로 GitHub 업로드 제외)

## 💻 실행 방법 (Getting Started)

1. **저장소 클론 및 폴더 이동**
2. **패키지 설치:** `pip install -r requirements.txt`
3. **환경 변수 설정:** 루트 폴더에 `.env` 파일을 만들고 `GOOGLE_API_KEY=본인의키` 입력
4. **메인 웹 앱 실행:** `streamlit run stock_price_tool_use_web.py`


## 📁 디렉토리 및 파일 설명 (각 실습별 필요 패키지)

에이전트가 특정 도구를 사용하는 원리를 이해하기 위해 작성된 스크립트들입니다. 실습하려는 파일에 맞춰 필요한 패키지를 설치해 주세요.

**공통 필수 패키지 (모든 실습에 필요)**
```bash
pip install langchain-google-genai python-dotenv langchain

**1. 🌟 메인: AI 기반 주식 차트 웹 분석기**
파일: stock_price_tool_use_web.py
사용자의 자연어 질문에서 주식 종목을 추출하고, 웹 화면에 주가 차트를 시각화합니다.

추가 설치: pip install streamlit yfinance

실행: streamlit run stock_price_tool_use_web.py

**2. 주식 가격 검색 도구 (터미널용)**
파일: stock_price_tool_use.py
웹 UI 없이 터미널 환경에서 야후 파이낸스 데이터를 가져오는 기초 연동 실습입니다.

추가 설치: pip install yfinance

실행: python stock_price_tool_use.py

**3. 위키피디아 검색 도구**
파일: wikipedia_tool_use.py
LLM이 자신이 모르는 정보를 위키피디아에서 직접 검색하여 답변을 생성하는 실습입니다.

추가 설치: pip install wikipedia

실행: python wikipedia_tool_use.py

**4. 계산기 도구**
파일: calculator_tool_use.py
LLM이 취약한 복잡한 수학 연산을 정확하게 수행하기 위해 파이썬 계산기 도구를 호출하는 실습입니다.

추가 설치: pip install numexpr (LangChain 수식 계산 도구 사용 시 필요할 수 있음)

실행: python calculator_tool_use.py
