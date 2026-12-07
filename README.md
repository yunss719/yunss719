# 👋 안녕하세요, 정윤상입니다.

> **From Edge to Cloud — 인프라와 보안 자동화, 그리고 Edge AI를 다룹니다.**  
> 안정적인 클라우드 인프라와 보안이 내재화된 자동화 파이프라인을 설계·구축합니다.  
> AI를 결합해 불편함을 해결하는 엔지니어링을 지향합니다.

---

## 🛠 Tech Stack

**Cloud · DevSecOps · Infrastructure**  
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![K8s](https://img.shields.io/badge/K8s-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat-square&logo=ansible&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aquasecurity&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)

**Languages · Backend · DB**  
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Shell Script](https://img.shields.io/badge/Shell_Script-121011?style=flat-square&logo=gnubash&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Embedded · Edge AI**  
![Jetson Orin Nano](https://img.shields.io/badge/Jetson_Orin_Nano-76B900?style=flat-square&logo=nvidia&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)

---

## 🚀 Featured Projects

### 1. AllCL — 대규모 트래픽 대응 티켓팅·이커머스 인프라 ([Team-AllCL/Backend](https://github.com/Team-AllCL/Backend)) `AWS` `DevSecOps`
- **프로젝트 소개**: 대규모 트래픽 환경을 고려한 티켓팅 및 이커머스 플랫폼
- **담당 역할**: AWS 클라우드 인프라 아키텍처 설계·구축 및 DevSecOps CI/CD 파이프라인 전담
- **핵심 구현 내용**:
  - **트래픽 급증 대응**: **ECS + Lambda** 기반 컨테이너 예열 및 **AWS SQS** 비동기 큐 아키텍처를 적용해 트래픽 급증과 콜드 스타트 지연 완화
  - **보안 파이프라인**: 빌드 과정에서 **Amazon ECR Scan** 및 **Trivy**로 취약점(Critical/High 등) 탐지 시 **Amazon SNS**(Slack/Email) 즉시 알림 및 배포 자동 차단
  - **데이터 파이프라인**: **Amazon S3** 기반 데이터 레이크 및 사용자 행동 로그 기반 상품 추천 기초 파이프라인 구축
- **사용 기술**: `AWS (EKS, ECS Fargate, Lambda, SQS, ECR, SNS, S3)` `Docker` `ArgoCD` `GitHub Actions` `Trivy` `Data Lake`

### 2. 하이봇(Hi-Bot) — 실시간 손 추적 동적 조명 로봇팔 ([Capdol-plus-i/Project](https://github.com/Capdol-plus-i/Project)) `Embedded` `Edge AI`
- **프로젝트 소개**: 사용자의 손 움직임을 실시간으로 추적해 비추는 동적 조명 로봇팔 어시스턴트 (**하이봇**)
- **담당 역할**: 팀장, 로봇팔 하드웨어 설계 및 임베디드 동작 추론 파이프라인 개발
- **핵심 구현 내용**:
  - **실시간 손 추적 동작 파이프라인**: MediaPipe로 추출한 손 랜드마크 좌표를 기반으로, 로봇팔 움직임을 추론하는 커스텀 **MLP 모델** 및 제어 파이프라인 구현
  - **엣지 디바이스 마이그레이션**: 음성인식 등 멀티태스킹 확장 기능 처리를 위해 기존 Raspberry Pi에서 **Jetson Orin Nano**로 하드웨어 및 추론 환경 마이그레이션
  - **하드웨어 구조 개선 및 지연 시간 약 58% 단축**: 4축에서 **5축**으로 기구 구조를 개선해 시야 가림 문제를 해소하고, MLP 하이퍼파라미터 튜닝 및 학습 데이터 고도화로 반응 지연을 **600ms → 350ms → 250ms**로 단축
  - **🏆 수상 실적**: **인천대 창의적종합설계 경진대회 대상(총장상)**, **성균관대 바이오헬스 컨소시엄 장려상**, **KRoC RED Show 학부생 부문 우수상**
- **사용 기술**: `Python` `PyTorch (MLP)` `MediaPipe` `Google Speech API` `Jetson Orin Nano` `Arduino Uno` `Stereo Camera`

---

## 📫 Connect with me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yunssj)
[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:yunotes@naver.com)
