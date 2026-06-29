# ☁️ Architecting the Future Cloud & Infrastructure | 배동수(Bae Dongsu)

<div align="center">
  
  
  <br/>
  <h3>"안정적인 엔터프라이즈 인프라 운영과 클라우드 네이티브 전환을 고민하는 엔지니어입니다."</h3>
  
  [![Gmail](https://img.shields.io/badge/bds1021002@gmail.com-D14836?style=flat-square&logo=Gmail&logoColor=white)](mailto:bds1021002@gmail.com)
  [![Phone](https://img.shields.io/badge/010--6756--0188-000000?style=flat-square&logo=Minutemailer&logoColor=white)](#)
</div>

---

## 👨‍💻 About Me
현재 **IBM System Services Representative**로 근무하며 엔터프라이즈급 시스템 및 스토리지 인프라를 다루고 있습니다.
물리적인 하드웨어 아키텍처에 대한 이해를 바탕으로, **클라우드(AWS, Kubernetes)와 인프라 자동화(Ansible, CI/CD)**를 접목하여 시스템의 안정성과 효율성을 극대화하는 아키텍트로 성장하고 있습니다.

- **문제 해결 역량**: 기술적 난관에 부딪혔을 때 폭넓은 자료 조사와 깊이 있는 탐구로 최적의 솔루션을 찾아냅니다.
- **주도적인 리더십**: 다양한 프로젝트에서 리더를 맡아 팀원들의 사기를 높이고 성공적인 런칭을 이끌어낸 경험이 있습니다.
- **지속적인 성장**: 학부 시절부터 꾸준한 프로젝트와 자격증 취득을 통해 인프라/클라우드 엔지니어링 역량을 증명해왔습니다.

---

## 🛠 Tech Stacks

### ☁️ Cloud & Container
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

### 🖥️ Infrastructure & Server
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![AIX](https://img.shields.io/badge/IBM_AIX-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![PowerVM](https://img.shields.io/badge/PowerVM_&_VIOS-052FAD?style=for-the-badge&logo=ibm&logoColor=white)
![Storage](https://img.shields.io/badge/ESS3500_&_DS8K-052FAD?style=for-the-badge&logo=ibm&logoColor=white)

### ⚙️ Automation & Backend
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

---

## 📜 Certifications
- **CKA (Certified Kubernetes Administrator)** 
- **AWS Certified Solutions Architect - Associate** (2025.05)
- **AWS Certified Cloud Practitioner** (2025.02)

---

## 💼 Experience

### 한국IBM
**System Services Representative (SSR)** | 2026.01 ~ Present
- 엔터프라이즈 시스템 및 하드웨어 인프라 운영 및 지원
- 스토리지(ESS3500, DS8K 등) 및 서버 가상화(AIX, PowerVM, VIOS) 환경 유지보수

### (주)마이데이터랩
**단기 연구 인턴** | 2025.04 ~ 2025.05

---

## 🚀 Projects

### 1. E-DOS 트래픽 방지를 위한 WAF (Web Application Firewall) 구축
> **기간**: 2025.07 ~ 2025.08 | **기술**: Docker, Jenkins, FastAPI, AWS ALB/ECR, Python
* **목적**: 클라우드 Auto Scaling을 악용한 과금 유발 E-DOS 공격 방어 시스템 개발
* **성과**:
  * **Jenkins**를 활용한 CI/CD 파이프라인 구축 및 지속적 통합/배포 자동화 구현
  * GeoIP2 및 헤더 분석 기반의 방어를 넘어, 지능형 트래픽 탐지를 위한 **머신러닝(ML) 검증 로직** 도입
  * Rule/ML 기반 탐지용 `Detection Container`와 차단/블랙리스트 관리용 `Responder Container`로 아키텍처 분리

### 2. 소상공인 대상 AI 마케팅 솔루션 플랫폼 (캡스톤디자인)
> **기간**: 2024.07 ~ 2025.06 | **기술**: AWS (EC2, S3, Lambda, SQS, RDS), FastAPI
* **목적**: ChatGPT API 연동을 통한 사진 기반 마케팅 텍스트 자동 생성 및 퍼블리싱 자동화
* **성과**:
  * 팀 리더로서 전반적인 클라우드 아키텍처 설계 및 인프라 구축 리드
  * 업로드 트래픽 병목 현상 방지를 위해 **AWS SQS**를 도입하여 안정적인 메시징 큐 처리 구현
  * 클라우드 환경의 보안 강화를 위해 인프라 전반에 **'최소 권한의 원칙(Principle of Least Privilege)'** 엄격히 적용

### 3. AI 의료 데이터 학습용 EMR(전자의무기록) 백엔드 시스템
> **기간**: 2023.09 ~ 2023.12 | **기술**: Django RESTful API, MySQL, Python
* **목적**: X-Ray 사진 및 환자 데이터를 안전하게 축적하고 AI 모델이 학습할 수 있는 RDBMS 구축
* **성과**:
  * 대규모 의료 데이터 처리를 위한 MySQL 테이블 구조화 및 **데이터 정규화(Normalization)** 수행
  * Django 기반의 RESTful API 서버 개발 및 **JWT 토큰** 기반의 사용자 인증 시스템 도입으로 보안성 강화

---

## 🏆 Awards
* **장려상** | 한양대학교 소프트웨어융합대학 SW캡스톤디자인 (2025.06)
* **최우수상** | 한양대학교 소프트웨어융합대학 SW스타트업메이커톤 (2024.06)

---
<p align="center">
  <i>Thank you for visiting my profile! Let's connect and build something great.</i>
</p>
