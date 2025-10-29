# KSYS RPI Production - 2025-10-29 Finished Version
**상태**: ✅ RPI 프로덕션 검증 완료
**날짜**: 2025-10-29
**검증**: 100% 코드 일치 확인

---

## 개요

이 폴더는 Raspberry Pi에서 실행 중인 **실제 프로덕션 코드**를 정확히 복사한 finished 버전입니다.

---

## 디렉토리 구조

```
reflex-ksys-20251029-finished/
├── README.md                      # 이 파일
├── VERIFICATION_REPORT_20251029.md # 검증 보고서
│
├── db/                            # 데이터베이스 설정
│   ├── docker-compose.yml         # TimescaleDB 컨테이너 설정
│   ├── migrations/                # SQL 마이그레이션 스크립트
│   └── backup/                    # 데이터베이스 백업
│
├── reflex/                        # Reflex 애플리케이션
│   ├── docker-compose.yml         # 메인 앱 + scheduler + data-injector
│   ├── Dockerfile                 # 메인 앱 Dockerfile
│   ├── requirements.txt           # Python 의존성
│   ├── rxconfig.py                # Reflex 설정
│   └── ksys_app/                  # 소스코드 (254 Python 파일)
│
├── schedulers/                    # 스케줄러 설정
│   ├── Dockerfile                 # Scheduler 전용 Dockerfile
│   └── requirements.txt           # Scheduler 의존성
│
└── data-injector/                 # 데이터 생성기
    ├── Dockerfile                 # Data-injector Dockerfile
    └── inject_virtual_data.py     # 가상 데이터 생성 스크립트
```

---

## RPI 실제 사용 파일들

### 1. DB (TimescaleDB)
- **위치**: `/home/tion/deployment/reflex-ksys-db/`
- **docker-compose.yml**: TimescaleDB 컨테이너 설정
- **포트**: 5432 (내부), 외부 노출 없음
- **네트워크**: ksys-network (external)

### 2. Reflex Application
- **위치**: `/home/tion/reflex-ksys-deployment/`
- **docker-compose.yml**: 3개 서비스 정의
  - reflex-app (메인 앱)
  - forecast-scheduler (예측 생성)
  - data-injector (테스트 데이터)
- **포트**: 14000 (Frontend), 14001 (Backend)
- **네트워크**: ksys-network (external)

### 3. Scheduler
- **Dockerfile**: `schedulers/Dockerfile`
- **실행**: `ksys_app/schedulers/run_schedulers.py`
- **3개 백그라운드 작업**:
  - ForecastScheduler: 5분마다 예측 생성
  - ActualValueUpdater: 10분마다 실제값 업데이트
  - PerformanceAggregator: 1시간마다 성능 집계

### 4. Data-injector
- **Dockerfile**: `Dockerfile.data-injector`
- **스크립트**: `inject_virtual_data.py`
- **주기**: 20초마다 가상 센서 데이터 생성

---

## 실행 방법

### 1. 네트워크 생성 (최초 1회)
```bash
docker network create ksys-network
```

### 2. DB 시작
```bash
cd db/
docker-compose up -d
```

### 3. Reflex 앱 시작
```bash
cd ../reflex/
docker-compose up -d
```

### 4. 상태 확인
```bash
docker ps
docker logs reflex-ksys-app -f
docker logs pgai-db --tail 50
```

### 5. 웹 접속
- **URL**: http://localhost:14000 (로컬) 또는 http://192.168.1.80:14000 (RPI)

---

## 주요 특징

### 실제 RPI 프로덕션 설정
- Python 3.11-slim 기반
- Reflex 0.8.16
- TimescaleDB + PostgreSQL
- ARM64 최적화 (Raspberry Pi 4B)

### 통합 docker-compose.yml
reflex/docker-compose.yml에 3개 서비스가 모두 정의되어 있음:
1. **reflex-app**: 메인 웹 애플리케이션
2. **forecast-scheduler**: ML 예측 스케줄러
3. **data-injector**: 가상 데이터 생성기 (주석 처리 가능)

### 환경 변수
```bash
DB_TARGET=pgai
TS_DSN=postgresql://postgres:postgres@pgai-db:5432/ecoanp
VERSION_TYPE=FULL
ENABLE_AI_FEATURES=true
TZ=Asia/Seoul
```

---

## 검증 결과

### ✅ 100% 코드 일치 확인
- **파일 수**: 254개 Python 파일
- **검증 방법**: MD5 해시 비교
- **결과**: Docker 컨테이너 코드 = 호스트 파일시스템 코드

자세한 내용은 [VERIFICATION_REPORT_20251029.md](./VERIFICATION_REPORT_20251029.md) 참고

---

## 프로덕션 환경

- **서버**: Raspberry Pi 4B (ARM64)
- **OS**: Ubuntu Server 22.04
- **IP**: 192.168.1.80
- **데이터**: 274,000+ 시계열 레코드
- **센서**: 8개 (압력, 유량, 전도도)

---

## 주의사항

1. **네트워크**: `ksys-network`는 external로 정의되어 있어 사전 생성 필요
2. **포트**: 14000/14001 사용 (RPI 프로덕션과 동일)
3. **볼륨**: logs, saved_models 폴더는 자동 생성됨
4. **DB 연결**: pgai-db 컨테이너가 먼저 실행되어야 함

---

## GitHub

- **Main Repository**: https://github.com/grandbelly/reflex-ksys-refactor
- **Deployment Repository**: https://github.com/grandbelly/reflex-ksys-deployment
- **Branch**: rpi-finished (생성 예정)

---

**생성일**: 2025-10-29
**검증자**: Claude Code (Sequential Thinking)
**상태**: ✅ Production-Ready
