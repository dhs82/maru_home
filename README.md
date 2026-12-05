<a id="top"></a>

<p align="center">
  <img src="docs/assets/readme/project-cover.jpg" alt="마루 (MARU) 프로젝트 표지" width="100%">
</p>

<h1 align="center">지도에서 찾고, 조건을 비교하고, 중개사와 상담하는 마루</h1>

<p align="center">휠체어로 현관을 통과할 수 있는지, 병원과 교통편이 얼마나 가까운지 살펴봅니다.<br>집주인은 매물을 직접 등록하고 여러 중개사의 제안을 비교할 수 있습니다.</p>

> [!NOTE]
> 이 프로젝트는 삼성 청년 SW·AI 아카데미(SSAFY)에서 진행한 팀 프로젝트입니다. 프로젝트 소스 코드는 외부 반출이 금지되어 있어 이 저장소에 포함하지 않았습니다.
> 직접 맡은 기능과 검증 결과는 아래에 정리했으며, [실행 화면](#screenshots)에서 기능별 시연을, [기술 아키텍처](#architecture)에서 설계 구조를 확인할 수 있습니다.

### 내가 맡은 일과 검증 결과

2인 팀에서 지도 검색과 매물 추천, AI 분석과 AWS 배포를 맡았습니다. 배포 후 AI 분석 화면에서 504 오류가 발생해 AWS 로그로 응답 대기 시간 초과를 확인했습니다. 대기 시간과 서버 사양을 조정한 뒤 같은 화면에서 분석 결과가 돌아오는지 확인했습니다. [배포 후 AI 화면에 나타난 504 응답](#case-study)

<p align="center">
  <a href="#tech-stack">기술 스택</a> &nbsp;·&nbsp;
  <a href="#features">주요 기능</a> &nbsp;·&nbsp;
  <a href="#screenshots">실행 화면</a> &nbsp;·&nbsp;
  <a href="#architecture">기술 아키텍처</a>
</p>

---

<a id="tech-stack"></a>

## 01. 기술 스택

<p><strong>웹</strong><br>
  <img alt="Vue 3" src="https://img.shields.io/badge/Vue%203-348268?style=flat-square&amp;logo=vuedotjs&amp;logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6556A5?style=flat-square&amp;logo=vite&amp;logoColor=white">
  <img alt="Bootstrap" src="https://img.shields.io/badge/Bootstrap-7752AE?style=flat-square&amp;logo=bootstrap&amp;logoColor=white">
</p>

<p><strong>API · 데이터</strong><br>
  <img alt="Java 21" src="https://img.shields.io/badge/Java%2021-456078?style=flat-square">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-477936?style=flat-square&amp;logo=springboot&amp;logoColor=white">
  <img alt="MyBatis" src="https://img.shields.io/badge/MyBatis-475569?style=flat-square">
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-356987?style=flat-square&amp;logo=mysql&amp;logoColor=white">
  <img alt="Flyway" src="https://img.shields.io/badge/Flyway-A64042?style=flat-square&amp;logo=flyway&amp;logoColor=white">
</p>

<p><strong>지도 · 이미지 분석</strong><br>
  <img alt="Kakao Maps" src="https://img.shields.io/badge/Kakao%20Maps-7B6017?style=flat-square">
  <img alt="Python" src="https://img.shields.io/badge/Python-386085?style=flat-square&amp;logo=python&amp;logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-007D73?style=flat-square&amp;logo=fastapi&amp;logoColor=white">
  <img alt="YOLO" src="https://img.shields.io/badge/YOLO-514780?style=flat-square">
</p>

<details>
<summary>버전과 실행 환경</summary>

### Backend

- Java 21
- Spring Boot 3.4.0
- Maven 3.6+
- MyBatis Spring Boot 3.0.5
- MySQL 8.0.16+
- Flyway migration `V1~V21`

### Frontend

- Node.js 20+
- Vue 3.5.13
- Vite 6.0.3
- Vue Router 4.5.0
- Bootstrap 5.3.3
- Vitest 2.1.8

### AI Service

- Python 3.10+
- FastAPI, Uvicorn
- Ultralytics YOLO 모델 파일 선택 사용

</details>

<a id="features"></a>

## 02. 주요 기능

<table>
  <tr><th width="33%">매물을 찾는 사람</th><th width="33%">집주인</th><th width="33%">중개사</th></tr>
  <tr><td valign="top">지도에서 매물과 실거래가를 찾고 건물 접근성, 생활시설, 관심 매물을 비교합니다.</td><td valign="top">사진과 주소, 접근성 정보를 등록하고 중개사가 보낸 조건을 검토합니다.</td><td valign="top">매물에 중개 조건을 제안하고 채팅으로 상담을 이어갑니다.</td></tr>
</table>

| 볼거리 | 확인할 내용 |
| --- | --- |
| 건물과 동네 | 엘리베이터, 경사로, 출입문, 화장실, 이동성 정보와 병원·약국·학교·대중교통을 함께 확인합니다. |
| 접근성 비교 | 이용자가 항목별 중요도를 조정해 매물의 점수와 상세 조건을 비교합니다. |
| 등록과 운영 | 사진에서 가전·가구 옵션을 인식해 등록을 돕고, 후기와 신고는 관리자 처리 목록으로 연결합니다. |

<details>
<summary>전체 기능과 프로젝트 범위</summary>

- 회원가입, 로그인, 로그아웃, 비밀번호 찾기, 회원정보 수정, Kakao OAuth, 메뉴 검색
- USER, AGENT, ADMIN 권한 분리
- 매물 등록·조회·수정·삭제, 이미지 업로드, 옵션 자동 인식
- 엘리베이터, 경사로, 출입문, 화장실, 휠체어 이동성 기반 접근성 정보 관리
- 접근성 점수, 항목별 점수, 사용자별 가중치, 접근성 조건 검색, 개인화 분석
- 지도 기반 매물 탐색, 건축물대장 조회, 주변 병원·편의시설·학교·교통·상권 정보 조회
- 관심 매물, 최근 본 매물, 맞춤 추천, 매물 비교, 기사 기반 가격 흐름 분석
- 집주인 매물에 대한 중개사 제안 등록, 제안 비교·선택·거절
- 거래 상담 채팅, 거래 완료 처리, 거래 후기 작성
- 접근성 후기, 신고, 알림, 공지사항, 보도자료, 관리자 통계와 운영 큐

| 항목          | 내용                                                                           |
| ------------- | ------------------------------------------------------------------------------ |
| 프로젝트 성격 | SSAFY 학습 프로젝트                                                                          |
| 현재 상태     | 지도 탐색, 매물 등록·관리, 제안·채팅, 추천·분석, 관리자 운영 기능 구현 중심                 |
| 포함 범위     | 매물 탐색, 등록·수정·삭제, 지도·생활 데이터, 접근성 정보, 중개사 제안, 채팅, 후기, 신고, 관리자 |
| 제외 범위     | 실제 계약, 전자서명, 결제, 대출, 방문 예약 자동화                                            |

</details>

<a id="screenshots"></a>

## 03. 실행 화면

### 관심 매물을 기준으로 전세 추천 좁히기 · 10초

관심 매물 한 건을 저장한 예시 계정입니다. 추천 기준에서 ‘전세’를 선택하면 후보 세 건 중 ‘공원 앞 테라스’가 남습니다. ‘추천 계산 보기’를 펼쳐 가격대와 면적이 추천에 얼마나 반영됐는지 확인합니다. 로컬 DB의 예시 매물로 추천 API와 화면을 함께 실행했습니다.

![관심 매물 기반 추천에서 전세 조건을 적용하고 남은 매물의 점수 계산을 펼치는 과정](docs/assets/readme/personalized-housing.gif)

### 중개 제안 두 건을 비교하고 선택하기 · 8초

같은 매물에 들어온 두 제안을 거래가가 높은 순으로 정렬하고 수수료를 비교합니다. 한 건을 선택하면 ‘선택됨’으로 바뀝니다. 예시 매물과 제안을 사용했고, 선택 결과는 로컬 DB에 저장됩니다.

![두 중개 제안을 거래가순으로 정렬하고 한 건을 선택하는 과정](docs/assets/readme/offer-selection.gif)

---

예시 매물로 지도 탐색, 후보 비교와 중개 제안 확인 과정을 살펴볼 수 있습니다.

### 지도에서 매물 찾기

지도와 목록을 한 화면에 두고 매물 위치와 주변 정보를 확인합니다.

<a href="docs/assets/readme/page-property-map.jpg"><img src="docs/assets/readme/page-property-map.jpg" alt="왼쪽 매물 목록과 오른쪽 지도에 가격 마커가 표시된 마루 매물 탐색 화면" width="100%"></a>

<table>
  <tr>
    <td width="50%" valign="top"><strong>후보 매물 비교</strong><br><a href="docs/assets/readme/page-property-compare.jpg"><img src="docs/assets/readme/page-property-compare.jpg" alt="두 매물의 조건을 나란히 보여주는 비교 화면" width="100%"></a><br>관심 있는 집을 골라 가격과 세부 조건을 비교합니다.</td>
    <td width="50%" valign="top"><strong>받은 제안 확인</strong><br><a href="docs/assets/readme/page-offers-received.jpg"><img src="docs/assets/readme/page-offers-received.jpg" alt="등록한 매물에 도착한 중개 제안 목록" width="100%"></a><br>집주인이 제안 내용을 검토하고 다음 상담을 결정합니다.</td>
  </tr>
</table>

<a id="architecture"></a>

## 04. 기술 아키텍처

Vue 화면은 Spring Boot API에서 매물·접근성·중개 데이터를 받습니다. 사진 옵션 인식은 별도 FastAPI 서비스가 처리하며, 사용자가 직접 입력할 수도 있습니다.

<a href="docs/assets/readme/architecture.png"><img src="docs/assets/readme/architecture.png" alt="CloudFront가 Vue 웹은 S3로, Spring Boot와 FastAPI 요청은 각 Elastic Beanstalk 환경으로 전달하는 마루의 AWS 배포 아키텍처" width="100%"></a>

도식에 사용한 아이콘 · [Devicon](https://github.com/devicons/devicon/tree/v2.17.0) · [Simple Icons](https://github.com/simple-icons/simple-icons/tree/13.21.0) · [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)


<a id="case-study"></a>

### 배포 후 AI 화면에 나타난 504 응답

아키텍처에서 살펴볼 경로는 **브라우저에서 AI 분석을 요청하고 결과를 기다리는 구간**입니다. 배포 직후 이 화면에서 결과 대신 HTTP 504가 반환됐습니다.

| 확인 순서 | 당시 확인한 내용 |
| --- | --- |
| 오류 추적 | AWS 로그의 오류 메시지에서 AI 응답을 기다리는 시간이 설정된 한도를 넘긴 사실을 확인했습니다. |
| 조치 | 분석에 필요한 처리 시간을 고려해 타임아웃을 늘리고 서버 사양을 높였습니다. |
| 재확인 | 배포한 화면에서 분석을 다시 요청해 정상 응답을 확인했습니다. |

<details>
<summary>데이터 모델과 ERD</summary>

![매물과 사용자, 중개 제안의 관계를 정리한 ERD](docs/assets/erd/maru5.png)

</details>

<p align="center"><strong>마루 · MARU</strong> &nbsp;·&nbsp; <a href="#top">맨 위로 돌아가기 ↑</a></p>
