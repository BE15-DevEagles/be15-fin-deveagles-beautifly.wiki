# 💈 Beautifly: 뷰티샵 CRM 프로젝트 위키

<br>

> **고객을 머물게 하는 과학, Beautifly**
>
> Beautifly는 데이터 기반 마케팅 자동화와 고객 관계 강화를 통해 뷰티샵의 성장을 돕는 올인원 CRM 솔루션입니다.
> 본 위키는 Beautifly 프로젝트의 기획, 설계, 개발, 관리에 대한 모든 산출물을 체계적으로 관리합니다.

<br>

---

## 🧭 빠른 탐색 (Quick Navigation)

| 구분        | 문서명                                                                                                                                                     | 주요 내용                                              |
| :---------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------- |
| 🚀 **기획** | [P1. CRM 시스템 기획서 초안](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/P1.-CRM-시스템-기획서-초안)                               | 프로젝트 초기 아이디어 및 목표, 시장 분석              |
|             | [P2. 뷰티샵 CRM 기능 분석 및 시장 조사](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/P2.-뷰티샵-CRM-기능-분석-및-시장-조사)         | 경쟁사 분석, SWOT, STP, 4P 전략                        |
|             | [P3. 요구사항명세서, WBS, 화면 기능 명세서](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/P3.-요구사항명세서,-WBS,-화면-기능-명세서) | 구체적인 개발 요구사항 및 일정                         |
|             | [P4. 데이터 분석 시뮬레이션](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/P4.-데이터-분석-시뮬레이션)                               | 코호트, AOV 등 데이터 분석 결과                        |
|             | [P5. 이탈 예측 모델 시뮬레이션](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/P5.-이탈-예측-모델-시뮬)                               | 고객 이탈 예측 모델 설계 및 리텐션 전략                |
|             | [P7. 법적 Compliance](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/P7.-법적-Compliance)                                             | 개인정보보호법 등 법률 준수 사항                       |
| 💻 **개발** | [B1. 개발 환경 설정](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/B1.-개발-환경-설정)                                               | Git Hooks, Docker, 환경변수 등 개발 환경 설정 가이드   |
|             | [B2. 컨벤션](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/B2.-컨벤션)                                                               | 코드, Git, API, DB 네이밍 등 프로젝트 통합 컨벤션      |
|             | [B3. Github Actions](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/B3.-Github-Actions)                                               | Discord 알림과 연동된 CI/CD 및 자동화 워크플로우       |
|             | [B4. CI/CD](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/B4.-CI-CD)                                                                 | AWS Elastic Beanstalk 배포 파이프라인 설계             |
| 🎨 **설계** | [D1. 시스템 아키텍쳐, 다이어그램](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/D1.-시스템-아키텍쳐,-다이어그램)                     | 전체 시스템 아키텍처, 유저 플로우 및 시퀀스 다이어그램 |
|             | [D2. ERD](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/D2.-ERD)                                                                     | 데이터베이스 엔티티 관계 다이어그램                    |
|             | [D3. Dummy Data 생성 스크립트](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/D3.-Dummy-Data-생성-파이썬-스크립트)                    | 테스트 및 분석용 더미 데이터 생성기                    |
|             | [D5. Beautifly 사용자 설명서](<https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/D5.-Beautifly-사용자-설명서(RAG용)>)                    | RAG 챗봇 학습용 최종 사용자 매뉴얼                     |
|             | [D6. DDL Script](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/D6.-DDL-Script)                                                       | 최신 데이터베이스 스키마(DDL)                          |
| 🗂️ **관리** | [M1. Project Management](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/M1.-Project-Management)                                       | Jira, Github, Discord를 활용한 프로젝트 관리 방식      |

---

## 🎯 프로젝트 목표 및 비전

Beautifly는 기존의 복잡하고 파편화된 관리 방식에서 벗어나, **1인샵 및 소규모 뷰티샵** 운영자가 최소한의 노력으로 최대의 효과를 낼 수 있도록 돕는 것을 목표로 합니다.

- **직관적인 통합 관리**: 예약, 고객, 매출, 재고 관리를 하나의 플랫폼에서 해결합니다.
- **데이터 기반 성장**: 고객의 방문 주기, 선호 시술, 매출 기여도를 분석하여 재방문율을 높이는 전략적 마케팅을 지원합니다.
- **자동화를 통한 효율 극대화**: 예약 알림, 감사 메시지, 생일 쿠폰 발송 등 반복적인 업무를 자동화하여 원장님과 디자이너가 고객에게 더 집중할 수 있는 환경을 제공합니다.

---

## 🏗️ 시스템 아키텍처

![image](https://github.com/user-attachments/assets/386321af-06fc-4140-bfeb-02130d5188d3)

> 상세 아키텍처 및 유저 플로우는 [D1. 시스템 아키텍쳐, 다이어그램](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/D1.-시스템-아키텍쳐,-다이어그램) 문서를 참고하세요.

---

## ✨ 시작하기

- **처음 오셨나요?**: [P1. CRM 시스템 기획서 초안](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/P1.-CRM-시스템-기획서-초안)을 통해 프로젝트의 전체적인 비전을 확인하세요.
- **개발에 참여하시나요?**: [B1. 개발 환경 설정](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/B1.-개발-환경-설정)과 [B2. 컨벤션](https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/B2.-컨벤션)을 가장 먼저 확인해주세요.
- **어떤 기능이 있나요?**: [D5. Beautifly 사용자 설명서](<https://github.com/BE15-DevEagles/be15-fin-deveagles-beautifly/wiki/D5.-Beautifly-사용자-설명서(RAG용)>)를 통해 구현된 모든 기능을 상세히 파악할 수 있습니다.
