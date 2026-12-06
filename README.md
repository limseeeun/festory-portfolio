# 🎪 Festory — 대학 축제 통합 플랫폼

> 대학 축제의 공지, 주점 홍보·예약, QR 주문, 현장 운영과 정산까지 하나로 연결한 반응형 웹앱입니다.
> 팀 저장소는 **비공개**라서, 이 저장소에는 코드 없이 서비스와 **제가 맡은 부분**만 정리했습니다. 상세 구현은 면접에서 설명드릴 수 있습니다.

![Festory 소개 페이지](images/01-landing.png)

| 항목 | 내용 |
| --- | --- |
| 기간 | 2026.09 ~ 2026.12 |
| 팀 구성 | 3명 |
| 나의 역할 | **풀스택** — 백엔드 API·DB 마이그레이션, 역할별 운영 화면, 소개 페이지 |
| 내 기여 | 팀 내 최다 커밋 · 파일 변경 약 320건 · 코드 약 8,000줄 추가 |

## 서비스 소개

| 사용자 | 할 수 있는 일 |
| --- | --- |
| **학생** | 학교 이메일·재학생 QR 인증, 주점 탐색과 타임별 사전 예약, 후기 작성 |
| **주점 운영자** | 홀·주방·카운터·대기 화면, 테이블 배정, QR 주문, 메뉴별 조리·서빙 상태, 정산 |
| **총학생회** | 주점 홍보 승인, 학교 공지, 캠퍼스 지도 관리 |
| **관리자** | 학교 라이선스, 전체 운영 현황 |

**운영 흐름:** 주점 탐색 → 예약 → 대기·호출 → 테이블 배정 → QR 주문 → 조리·서빙 → 정산

## 화면

> 화면의 학교·주점·이름·수치는 모두 데모용 가상 데이터입니다.

### 학생

| 축제 지도 | 주점 목록 | 타임별 예약 | 테이블 QR 주문 |
| :---: | :---: | :---: | :---: |
| <img src="images/03-student-home-map.png" width="200"> | <img src="images/04-pub-list.png" width="200"> | <img src="images/05-reservation.png" width="200"> | <img src="images/06-table-qr-order.png" width="200"> |

| 번호팅 | 재학생 QR 인증 (현장 확인) |
| :---: | :---: |
| <img src="images/10-number-matching.png" width="200"> | <img src="images/35-student-pass-check.png" width="200"> |

### 주점 운영자

| 홀 · 테이블 현황 | 주방 주문서 |
| :---: | :---: |
| ![홀](images/12-operator-hall.png) | ![주방](images/14-operator-kitchen.png) |

| 예약 · 입장 대기 관리 |
| :---: |
| ![대기 관리](images/16-operator-queue.png) |

### 총학생회 · 관리자

| 축제 운영 홈 | 주점 승인 관리 |
| :---: | :---: |
| ![총학 홈](images/23-council-home.png) | ![관리 현황](images/25-council-management.png) |

| 공지 · 배치도 설정 | 관리자 통합 상황실 |
| :---: | :---: |
| ![배치도](images/29-council-map-notice.png) | ![관리자](images/38-admin-dashboard.png) |

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Backend | Spring Boot, Java, JPA |
| Database | PostgreSQL, Flyway |
| Frontend | 반응형 웹 (JavaScript), React(Vite) 전환 작업 |
| Infra | Docker, Docker Compose |
| 검증 | 웹 빌드, Android 실기기 테스트 |

## 내가 구현한 것

### 1. 백엔드 API & DB
- 대상별 **학교 공지**, **캠퍼스 지도** 마커·영역, 부스 리뷰 이미지 API
- **테이블 이용 시간 정책**, 대표 메뉴 복수 등록, 운영 대시보드 API
- Flyway 마이그레이션(V17~V21)으로 스키마 확장, 통합 테스트·데모 시드 데이터 작성
- 총학생회 승인 버튼을 실제 서버 승인 처리와 연결, **예약 접수 알림** 전송

### 2. 역할별 운영 화면
- 사용자·주점 운영자·총학생회·관리자 **역할별 대시보드**와 화면 이동
- 주점 운영 타이머, 예약·번호팅·분실물 기능 개선
- 주점 주문 UI와 운영 화면 통합

### 3. 인증 & 디자인
- **재학생 QR 인증** 추가 (학교별로 켜고 끌 수 있게 설계)
- 앱 화면 디자인 개편, 정적 화면을 React(Vite)로 전환하는 작업

### 4. 소개(랜딩) 페이지
- 실제 서비스 화면 중심으로 소개 페이지 개편, 총학생회 섹션과 FAQ 추가
- 모바일 화면 정리, 문의처(인스타그램·이메일) 추가

## 협업
- Git 브랜치와 Pull Request 기반으로 기능 통합

---

📫 limseeun566@gmail.com · [GitHub 프로필](https://github.com/limseeeun)
