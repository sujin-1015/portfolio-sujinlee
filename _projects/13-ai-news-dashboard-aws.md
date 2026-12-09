---
title: "AWS 서버리스 기반 AI 뉴스 수집·분류 대시보드 구축"
period: "2026/11/25 → 2026/12/06"
order: 3
cover: "/assets/images/projects/13-ai-news-dashboard/cover.jpg"
field: ["AI", "클라우드", "뉴스", "기업"]
skills: ["AWS", "AWS CDK", "GitHub Actions", "Python", "Lambda", "DynamoDB", "Gemini API", "JavaScript", "pytest"]
---

국내 IT·AI 뉴스를 매시간 모아 업종·주제·기업별로 분류하고, 모르는 용어는 AI 학습 도우미에게 물어볼 수 있는 AWS 서버리스 대시보드

- 개인 프로젝트 — 아키텍처 설계·수집/분류 로직·인프라 코드(IaC)·CI/CD·프론트엔드까지 전 과정을 단독으로 수행
- GitHub : [GitHub](https://github.com/sujin-1015/ai-news-dashboard) (ai-news-dashboard)

※ 대시보드는 개인 학습용으로 운영하며 로그인(Basic 인증)으로 보호되어 있어 공개 링크는 제공하지 않습니다. 아래 화면은 실제 수집 데이터로 캡처했습니다.

**프로젝트 한눈에 보기**

AI 직무를 준비하며 매일 여러 매체를 돌아다니며 뉴스를 읽는 비효율을 줄이고, 동시에 "AWS 서비스를 직접 설계하고, 코드로 배포하고, CI/CD까지 구성한 경험"을 만들기 위해 시작한 프로젝트다. 국내 IT·AI 매체와 정부·공공기관 RSS 45개를 매시간 수집해 업종(금융·IT·제조·공공) / 주제 / 기업별로 분류하고, 여러 매체가 쓴 같은 사건은 한 카드로 묶고, 기사 본문에서 핵심 문장을 골라 요약한다. 분류·요약·중복 묶기는 모두 LLM 없이 규칙과 통계 기법으로 처리해 비용이 들지 않고 결과를 설명할 수 있게 했으며, LLM은 사용자가 직접 질문하는 학습 도우미 챗봇에만 사용했다.

**핵심 성과**

- 서버·VPC·NAT 없는 완전 서버리스 구성으로 **월 운영비 약 $0.1 이하**
- 인프라 전체를 **AWS CDK(Python)** 로 정의하고, **GitHub Actions + OIDC** 로 장기 액세스 키 없이 자동 배포
- 매번 약 2,400건을 받지만 **신규 기사만 DynamoDB에 써서** 쓰기 비용을 월 약 $2 → 몇 센트로 절감
- 프론트가 DB 대신 S3의 JSON 스냅샷을 읽도록 설계해 **방문자가 늘어도 DB 읽기 비용 0**
- 7일간 기사 1,110건 → 같은 사건 묶기로 **화면 카드 846개**로 정리 (최대 10개 매체 기사를 한 카드로)
- 테스트 **89개**로 날짜 형식·분류·중복 제거·요약·챗봇 가드레일을 자동 검증

<figure class="figure--wide">
  <img src="{{ '/assets/images/projects/13-ai-news-dashboard/img-01-architecture.png' | relative_url }}" alt="수집, 조회, 학습 도우미 챗봇, 배포, 운영·비용 5개 흐름으로 정리한 AWS 서버리스 아키텍처. EventBridge Scheduler가 Lambda collector를 매시간 실행해 RSS 45개를 수집하고 DynamoDB와 S3에 저장, 브라우저는 CloudFront를 통해 S3의 JSON을 읽고, 챗봇은 API Gateway, Lambda chat, SSM, DynamoDB Usage를 거쳐 Gemini API를 호출, GitHub Actions는 OIDC로 IAM 역할을 받아 CloudFormation으로 배포">
  <figcaption>AWS 서버리스 아키텍처</figcaption>
</figure>

## 1. 문제 정의

**뉴스를 읽는 과정의 문제**

- 매체가 흩어져 있음 — IT 전문지, 경제지, 정부 보도자료를 각각 찾아 들어가야 함
- 같은 사건의 중복 — 한 발표를 10개 매체가 비슷한 제목으로 써서 목록이 같은 내용으로 채워짐
- 관심 분야로 걸러 보기 어려움 — "금융권 AI", "특정 기업" 같은 관점으로 모아 보기 힘듦
- 모르는 용어 — 기사 속 기술 용어를 따로 검색해야 맥락을 이해할 수 있음

**목표**

- 여러 출처의 뉴스를 한곳에 모아 업종·주제·기업으로 필터링하고, 같은 사건은 한 번만 보이게 한다.
- 이를 **AWS 서버리스로 직접 설계·배포**하되, 개인 프로젝트에 맞게 비용을 거의 0에 가깝게 유지한다.
- 인프라를 콘솔 클릭이 아니라 **코드(IaC)로 정의하고 CI/CD로 배포**해 언제든 재현·삭제할 수 있게 한다.

## 2. 대시보드

<figure class="figure--wide">
  <img src="{{ '/assets/images/projects/13-ai-news-dashboard/img-02-dashboard.jpg' | relative_url }}" alt="금융 업종 탭을 선택한 대시보드. 왼쪽에 코스피·금리 등 금융 핵심 이슈 순위와 KB금융·신한금융 등 기업 순위, 본문에 금융 기사 카드와 핵심 문장 요약, 같은 기사 묶음(외 2건)이 표시됨">
  <figcaption>업종 탭 '금융' — 핵심 이슈와 기업 순위도 선택한 업종 기준으로 바뀜</figcaption>
</figure>

- **업종 탭**(금융·IT·제조·공공·기타)과 **주제·기업·매체·기간 필터**를 조합하고, 적용된 필터는 칩으로 보여 하나씩 해제
- **핵심 이슈 순위** — 기사 제목에서 뽑은 이슈를 묶음 단위로 세고, 어제보다 급증한 이슈는 ▲로 표시
- 제목·요약·기업명 검색, 읽음/안 읽음, 북마크·메모, 다크 모드 (읽음·북마크는 브라우저 localStorage에 저장)
- 빌드 도구 없는 **바닐라 JavaScript**, 외부 텍스트는 모두 `textContent`로 렌더링해 XSS 방지

<figure class="figure--wide">
  <img src="{{ '/assets/images/projects/13-ai-news-dashboard/img-04-dark.jpg' | relative_url }}" alt="같은 화면의 다크 모드">
  <figcaption>다크 모드</figcaption>
</figure>

## 3. 아키텍처와 서비스 선택 이유

| 서비스 | 역할 | 선택 이유 |
|---|---|---|
| **EventBridge Scheduler** | 60분마다 수집 Lambda 실행 | 서버 없는 cron, 월 1,400만 회 무료 |
| **Lambda** (collector, chat) | 수집·분류 / 챗봇 프록시 | 실행 시간만 과금 → 대기 비용 0. arm64로 x86 대비 약 20% 저렴 |
| **DynamoDB** (on-demand) | 기사 누적 저장, 챗봇 일일 사용량 | 요청량이 작고 들쭉날쭉해 프로비저닝보다 단순·저렴 |
| **S3 + CloudFront** | 정적 사이트, 최신 기사 JSON | S3 웹사이트 호스팅은 HTTPS 불가 → CloudFront + OAC로 버킷은 비공개 유지 |
| **API Gateway HTTP API** | 챗봇 엔드포인트 | 스로틀·CORS 기본 제공, 이 규모에서는 사실상 무료 |
| **SSM Parameter Store** | Gemini 키(SecureString), 모델명 | 표준 파라미터 무료·KMS 암호화. 유료인 Secrets Manager 대신 선택 |
| **CloudWatch Logs / Budgets** | 구조화 로그, 비용 알림 | 로그 보존 14일 강제, 월 $1 / $5 초과 예상 시 메일 |
| **IAM + GitHub OIDC** | 배포 권한 | 장기 키 없이 실행마다 1시간짜리 임시 자격 증명 |

## 4. 설계 결정과 트레이드오프

### 4-1. 프론트는 DB가 아니라 S3의 JSON 스냅샷을 읽는다

수집 Lambda가 매시간 최근 7일치 기사를 `articles.json`(압축 후 약 400KB)으로 만들어 S3에 올리고, CloudFront가 캐시해 전달한다.

- 조회용 API·Lambda가 필요 없어 **방문자 수와 무관하게 DB 읽기 비용이 0**
- 대신 데이터가 최대 1시간(수집 주기) + 5분(캐시) 늦을 수 있음 — 뉴스 대시보드에는 충분하다고 판단
- CloudFront 캐시 무효화는 월 1,000건 이후 유료라, 매시간 무효화하지 않고 `Cache-Control: max-age=300`으로 해결

### 4-2. DynamoDB 키 설계와 쓰기 비용

| 항목 | 설계 | 이유 |
|---|---|---|
| PK `id` | 정규화한 링크의 sha256 앞 16자리 | `www.`·`utm_*`·끝 슬래시를 제거해 같은 기사는 항상 같은 키 → `attribute_not_exists` 조건부 쓰기로 **DB 수준에서 중복 차단** |
| GSI `byDay` | PK 날짜(KST), SK 발행시각 | "최근 N일" 조회를 Scan 없이 날짜별 Query로 처리 (스냅샷 복구용) |
| TTL `expiresAt` | 180일 | 오래된 기사를 무료로 자동 삭제해 저장 비용이 쌓이지 않게 함 |

매 수집마다 약 2,400건을 받지만 대부분은 이미 저장된 기사다. 직전 스냅샷의 id 집합으로 메모리에서 먼저 걸러 **신규 기사만 쓰도록** 해, 전부 쓸 때 월 약 170만 건(약 $2)이던 쓰기를 월 수만 건(몇 센트)으로 줄였다.

### 4-3. 챗봇 엔드포인트: Lambda Function URL 대신 HTTP API

Function URL은 무료지만 자체 스로틀이 없어 Lambda 예약 동시성에 의존해야 한다. 그런데 신규 계정은 동시 실행 한도가 10이라 예약 동시성을 설정할 수 없었다. 그래서 **스테이지 스로틀과 CORS를 기본 제공하는 HTTP API**를 선택했다(100만 건당 약 $1).

### 4-4. IaC는 SAM 대신 CDK(Python), Lambda에는 외부 라이브러리 없음

- CloudFront+OAC, Budgets, OIDC 역할까지 정의해야 해서 Lambda 중심인 SAM보다 CDK가 훨씬 짧고, Lambda·테스트와 같은 Python으로 통일
- RSS 파싱은 표준 라이브러리 XML 파서로 직접 구현 → **Docker 빌드가 필요 없고 콜드 스타트가 빠름**. 매체별 날짜·인코딩 형식 차이는 테스트로 보완
- 수집·분류 로직(`collector/`)은 AWS를 모르는 순수 모듈로 분리해, **AWS 없이 로컬에서 같은 코드로 수집·분류**를 실행·검증

### 4-5. 실패에 강하게

- 피드별 타임아웃 10초, 5xx/네트워크 오류는 1회 재시도, 16개 스레드 병렬 수집
- 한 피드가 실패해도 나머지는 계속 진행하고 실패는 구조화 로그로 기록
- **피드 성공률이 50% 미만이면 스냅샷을 덮어쓰지 않음** — 일시적 장애로 화면이 비는 것을 방지

## 5. 수집·분류·요약 — LLM 없이

기사마다 LLM을 호출하면 비용이 들고 결과가 매번 달라진다. 그래서 분류·요약·묶기는 **규칙과 통계 기법**으로 처리해 비용 0, 결과가 결정적이고 근거를 설명할 수 있게 했다.

<figure class="figure--wide">
  <img src="{{ '/assets/images/projects/13-ai-news-dashboard/img-03-cluster-why.jpg' | relative_url }}" alt="크래프톤 5270억원 투자 기사 카드. 본문에서 고른 핵심 문장 요약, 파이낸셜투데이·한국경제·서울경제 등 8개 매체의 같은 기사 9건이 한 카드 아래에 묶여 있고, 분류 근거로 기업 크래프톤, 업종 IT, 주제 AI 일반·LLM·로봇·클라우드/데이터센터가 어떤 키워드로 매칭됐는지 표시">
  <figcaption>같은 사건 10건을 한 카드로 묶고, 분류 근거를 펼친 모습</figcaption>
</figure>

**키워드 규칙 분류 + 분류 근거 저장**

- 업종·주제·기업 사전(YAML)으로 다중 라벨 분류, 매칭된 키워드를 `why`로 함께 저장
- 화면의 "분류 근거"에서 오분류 원인을 바로 확인하고 사전을 고치는 방식으로 개선
- 영문 키워드는 앞뒤가 영문·숫자가 아닐 때만 매칭(`KB` ≠ `KBS`), `exclude`로 `메타버스`→메타, `애플리케이션`→애플 같은 오매칭 차단
- AI와 관련 없는 기사(음식·건강·부동산 등)는 걸러내고, 이미 저장된 기사에도 같은 기준을 다시 적용

**같은 사건 묶기**

- 제목 글자 조각(bigram) 유사도, 본문 낱말 유사도(TF-IDF), 따옴표 속 고유 이름, 발행 시각 차이를 함께 보고 같은 사건인지 판정
- 주어(쉼표 앞 기업명)가 다르면 비슷해 보여도 묶지 않는 등 **잘못 묶는 경우를 막는 규칙**을 함께 둠
- 이미 묶인 두 묶음은 기사끼리 평균 유사도가 기준 이상일 때만 합쳐, 연쇄적으로 커지는 묶음을 방지

**본문 추출 요약**

- 기사 본문 전체에서 핵심 문장 3개를 고르는 추출 요약 — 점수 = 0.5 × TextRank(TF-IDF 문장 그래프) + 0.3 × 제목 유사도 + 0.2 × 위치
- MMR로 이미 고른 문장과 겹치는 문장은 피해 요약이 같은 말을 반복하지 않게 함
- 본문은 요약에만 쓰고 저장하지 않으며, 저장하는 건 제목·링크·발행시각·매체·분류·짧은 요약뿐 (항상 원문 링크로 연결)

## 6. 학습 도우미 챗봇

기사 카드의 "AI에게 묻기"를 누르면 그 기사를 참고 기사로 연결한 채 Gemini에게 용어와 배경을 물어볼 수 있다. 공개 인터넷에 열린 LLM 엔드포인트이므로 **남용과 과금 사고를 막는 장치를 여러 겹**으로 두었다.

<div class="fig-row">
  <figure>
    <img src="{{ '/assets/images/projects/13-ai-news-dashboard/img-05-chat-term.jpg' | relative_url }}" alt="참고 기사 '한국딥러닝, 모듈형 문서 AI 통합 플랫폼 딥 허브 출시'에 대해 핵심 기술 용어를 쉽게 설명해 달라는 질문과, 모듈형 문서 AI 통합 플랫폼의 정의를 설명하는 답변. 하단에 오늘 2/200회, 토큰 1,537, 예상 비용 $0 표시">
    <figcaption>기사 속 용어 설명</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/projects/13-ai-news-dashboard/img-06-chat-interview.jpg' | relative_url }}" alt="같은 기사를 AI 직무 면접에서 이야기한다면 어떤 포인트를 짚으면 좋을지 묻는 질문과, 기술의 범용성과 비즈니스 효용성을 연결하라는 답변">
    <figcaption>면접에서 활용할 포인트</figcaption>
  </figure>
</div>

| 단계 | 장치 |
|---|---|
| API Gateway | 스테이지 스로틀(초당 1회, 버스트 5) |
| 브라우저 → API | CORS를 내 CloudFront 도메인으로 제한 + Lambda에서 Origin 재확인 |
| Lambda 입력 | 질문 1,000자, 대화 이력 6개로 제한 |
| 사용량 | **DynamoDB 원자적 카운터로 일일 200회 상한**, 화면에 사용량·토큰·예상 비용 실시간 표시 |
| 키 관리 | Gemini 키는 SSM SecureString, 모델명은 재배포 없이 파라미터로 변경 |
| 개인정보·약관 | 질문 내용은 로그에 남기지 않음. 기본적으로 기사 제목·링크만 전송 (일부 매체 RSS의 "AI 학습·활용 금지" 문구 고려) |

- Gemini 과부하(503) 시 1회 재시도 후 친절한 안내 메시지로 변환
- `LLMClient` 인터페이스로 분리해 다른 LLM(예: Bedrock)으로 교체 가능한 구조

## 7. 보안과 CI/CD

<figure class="figure--wide">
  <img src="{{ '/assets/images/projects/13-ai-news-dashboard/img-07-actions.jpg' | relative_url }}" alt="GitHub Actions 실행 결과. main 브랜치 push로 실행되어 Status Success, 총 2분 35초, test 12초 후 deploy 2분 17초 작업이 모두 성공">
  <figcaption>GitHub Actions — main 푸시 시 test 작업 후 deploy 작업(OIDC 자격 증명 → cdk diff → cdk deploy) 자동 실행</figcaption>
</figure>

**배포 파이프라인**

- main에 푸시하면 `test` 작업(pytest)이 통과한 뒤 `deploy` 작업에서 OIDC 자격 증명 → `cdk diff`(변경 미리보기) → `cdk deploy` 단계를 차례로 실행
- GitHub OIDC 토큰으로 **main 브랜치만 신뢰하는 IAM 역할**을 받아 배포 — 저장소에 AWS 장기 키가 없음
- 공개 저장소의 Actions 로그에 AWS 계정 ID·대시보드 주소가 찍히지 않도록 마스킹하고, 배포 역할 ARN도 Secret으로 전달

**보안 가드레일**

- IAM 최소 권한 — collector는 `PutItem`/`Query`와 `articles.json` 읽기·쓰기만, chat은 `UpdateItem`과 파라미터 2개 조회만 허용
- S3 퍼블릭 접근 차단 + SSL 강제 + 암호화, CloudFront 보안 헤더 정책, CloudFront Function으로 대시보드 Basic 인증
- 루트 계정 미사용, 사람은 IAM 사용자의 임시 자격 증명으로 접속
- VPC·NAT Gateway·상시 켜지는 리소스 없음, CloudWatch 로그 보존 14일, 월 예산 알림 $1 / $5

**배포하며 해결한 문제**

| 문제 | 원인 | 조치 |
|---|---|---|
| OIDC로 역할을 받지 못하고 배포 실패 | GitHub가 OIDC 토큰의 subject를 변경 불가능한 형식(`repo:owner@id/repo@id`)으로 발급하는데 신뢰 조건은 기존 형식이었음 | 신뢰 조건을 실제 토큰 형식에 맞게 수정 |
| workflow에 environment를 지정하자 역할 위임 실패 | environment를 쓰면 토큰의 sub 클레임이 브랜치가 아닌 environment 기준으로 바뀜 | environment 지정 제거, main 브랜치 조건 유지 |
| 공개 Actions 로그에 계정 ID가 노출될 수 있음 | CDK 출력과 ARN에 계정 ID가 포함됨 | 로그 마스킹 + 역할 ARN을 Secret으로 전달 |
| 일부 매체 피드가 수집 서버 요청을 차단하거나 본문을 가져올 수 없음 | 매체 측 접근 제한 | 피드 검증 스크립트로 확인 후 제외 |

## 8. 기술 스택

| 영역 | 기술 |
|---|---|
| 클라우드 | AWS Lambda(Python 3.13, arm64) · EventBridge Scheduler · DynamoDB · S3 · CloudFront · API Gateway HTTP API · SSM Parameter Store · CloudWatch · Budgets |
| IaC · CI/CD | AWS CDK(Python) · GitHub Actions · GitHub OIDC |
| 수집·분석 | Python 표준 라이브러리 XML 파서 · 키워드 규칙 분류 · TF-IDF · TextRank · MMR |
| LLM | Gemini API (무료 티어) |
| 프론트엔드 | HTML · CSS · 바닐라 JavaScript |
| 테스트 · 개발 도구 | pytest(89개) · Claude Code · Git/GitHub |

## 9. 한계와 개선 과제

- 읽음·북마크는 브라우저(localStorage)에만 저장돼 기기 간 동기화가 되지 않는다 → Cognito 로그인 + DynamoDB 동기화로 확장 가능
- 키워드 규칙 분류는 사전에 없는 새 표현을 놓칠 수 있어, 분류 근거를 보며 사전을 계속 보완해야 한다.
- 기사가 빠르게 밀리는 일부 피드(1시간에 30건 이상)는 1시간 수집에서도 일부를 놓칠 수 있다.
- CDK bootstrap의 CloudFormation 실행 역할은 기본 `AdministratorAccess`라 범위를 더 좁힐 여지가 있다.
- 피드가 연속으로 실패할 때 알림(CloudWatch 지표 → SNS)은 아직 없다.

## 10. 프로젝트를 통해 얻은 점

클라우드 서비스를 "써 보는 것"과 "설계하는 것"의 차이를 배웠다. 같은 기능도 DB를 직접 조회할지, JSON 스냅샷을 캐시할지에 따라 비용 구조가 완전히 달라졌고, Function URL과 HTTP API처럼 비슷해 보이는 선택지도 계정 한도·스로틀·비용을 따져야 결정할 수 있었다. 매 결정마다 대안과 버린 이유를 기록하면서, 아키텍처는 정답을 고르는 일이 아니라 **요구 사항에 맞는 트레이드오프를 설명할 수 있게 만드는 일**이라는 점을 체감했다.

또한 모든 곳에 LLM을 쓰기보다 **LLM이 꼭 필요한 곳을 고르는 판단**이 중요하다는 것을 확인했다. 분류·요약·묶기를 규칙과 통계 기법으로 처리하자 비용이 0이 되고 결과를 근거와 함께 설명할 수 있었으며, LLM은 사용자가 직접 질문하는 학습 도우미에만 두고 남용 방지 장치를 여러 겹 두었다. 인프라를 코드로 정의하고 OIDC로 배포하는 과정에서 겪은 신뢰 조건·로그 노출 문제를 직접 해결하며, 공개 저장소로 운영하는 서비스의 보안을 어디까지 챙겨야 하는지도 익혔다.
