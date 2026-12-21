---
title: "네트워크 라우팅 & 클라우드 보안: AS·ISP·BGP 경로 추적 및 RPKI 보안 시나리오"
date: 2026-12-21
tags:
  - NetworkSecurity
  - BGP
  - ASN
  - RPKI
  - Troubleshooting
  - CloudSecurity
---

# 네트워크 라우팅 & 클라우드 보안: AS·ISP·BGP 경로 추적 및 RPKI 보안 시나리오

## 1. 핵심 개념 정리 (AS · ASN · ISP · BGP)

| 구분 | 정의 및 핵심 역할 | 실무 예시 |
| :--- | :--- | :--- |
| **AS (Autonomous System)** | 단일 기관 또는 통신사가 동일한 라우팅 정책으로 운영하는 IP 네트워크의 집합 | 통신사 백본망, 대형 클라우드 인프라 |
| **ASN (AS Number)** | 전 세계 인터넷 라우터가 각 AS를 식별하기 위해 부여한 고유 번호 | KT(`AS4766`), LG U+(`AS3786`), SKB(`AS9318`), Google(`AS15169`), Microsoft(`AS8075`), Cloudflare(`AS13335`) |
| **ISP (Internet Service Provider)** | 개인·기업에 인터넷 접속 회선과 공인 IP를 공급하는 통신 사업자 | 국내 기간통신사(KT, LG U+, SKB) 및 글로벌 Tier-1 백본(NTT `AS2914`, Lumen `AS3356`) |
| **BGP (Border Gateway Protocol)** | 서로 다른 AS 간에 최적의 경로(`AS-Path`)를 교환하는 외부 라우팅 프로토콜(eBGP) | 국제 관문국 및 IX(인터넷 연동 센터) 경계 라우터 간 경로 광고 |

### 국내 가입자 → 해외 ISP 연결 5단계 흐름
```text
[1. 가입자망 (사설 IP → 공유기/방화벽 NAT)]
   ↓
[2. 국내 ISP 백본 (IGP: OSPF/IS-IS, 예: LG U+ AS3786)]
   ↓
[3. 국제 관문국 / IX (직접 피어링 vs 상위 트랜짓 분기)]
   ↓
[4. 해저광케이블 (부산·태안 육양국 통과)]
   ↓
[5. 해외 백본 / 목적지 AS (eBGP 기반 AS-Path 경로 결정)]
```

---

## 2. IPv4 블록 운영 및 실무 BGP 광고 필수 요건

* **최소 광고 단위 (`/24`)**: 글로벌 BGP 라우팅 테이블 필터링 정책상 **최소 `/24`(IP 256개)** 이상이어야 전 세계 라우터가 경로를 수락합니다. (`/25` 이하 세분화 대역은 차단됨)
* **실무 BGP 광고 3단계 절차**:
  1. **자원 확보**: `/24` 이상 공인 IP 블록 및 KISA/APNIC 고유 ASN 할당 (멀티호밍 연동 증빙 필요)
  2. **라우팅 보안 등록**: **IRR**(`route` 객체 등록) 및 **RPKI ROA**(경로 탈취 방지 암호화 전자서명) 발급
  3. **경계 라우터 eBGP 구성**: `Null0` 정적 경로 설정, `prefix-list out`으로 의도치 않은 경로 유출(Route Leak) 차단

---

## 3. 실전 경로 추적(`tracert` / `mtr`) 실습 및 홉(Hop) 해석

### 3.1 실무 검증 명령어 치트시트
* **Linux (`mtr` - 실시간 패킷 손실률 및 ASN 동시 추적)**:
  ```bash
  mtr -n -z -r -c 10 8.8.8.8
  ```
* **CLI (`whois` - 특정 IP의 소속 ASN 및 국가 즉시 조회)**:
  ```bash
  whois -h https://cymru.com " -v 20.200.245.247"
  ```
* **Windows PowerShell (입출력 로그 자동 기록)**:
  ```powershell
  Start-Transcript -Path "\$HOME\Desktop\network_lab.txt"
  # 실습 명령어 실행 후 종료 시
  Stop-Transcript
  ```

### 3.2 실제 측정 결과 비교 (`LG U+ AS3786` 회선 기준)

| 비교 항목 | `github.com` 추적 결과 | `8.8.8.8` (Google DNS) 추적 결과 | 미국 본토 단일 리전 서버 (기준치) |
| :--- | :--- | :--- | :--- |
| **초반 로컬 구간** | `10.10.36.254` → `172.16.10.9` (`<1 ms`) | `10.10.36.254` → `172.16.10.9` (`<1 ms`) | 동일 (내부 2단계 사설망) |
| **국내 ISP 백본** | `61.108.x.x` (`AS3786`, `1 ms`) | `61.108.x.x` (`AS3786`, `1~2 ms`) | 동일 (`AS3786`) |
| **통신사 내부망** | `100.97.2.9` (`CGNAT 100.64.0.0/10`) | `100.97.1.9`, `100.65.51.21` (`CGNAT`) | 동일 (`RFC 6598` 공유 주소 공간) |
| **경계 전환 및 RTT** | `AS3786` → `AS8075` (**`3 ms`**) | `2 ms` → **`40 ms`** (`AS3786` → `AS15169`) | `40 ms` → **`130 ~ 190 ms`** 급증 |
| **물리적 도착지** | **대한민국 서울** (Azure 한국 리전 로컬 피어링) | **일본 도쿄** (대한해협 해저케이블 횡단) | **미국 서부/동부** (태평양 해저케이블 횡단) |

> **트러블슈팅 핵심 판별법**: 중간 홉에서 `*` (`100% Loss`)가 발생하더라도 **이후 하위 홉의 손실률이 `0.0%`라면 실제 장애가 아닙니다.** 백본 라우터가 DDoS 방어 및 CPU 보호를 위해 `ICMP Time Exceeded` 응답만 비활성화한 정상 상태입니다.

---

## 4. 포트폴리오·면접용 시나리오 ①: BGP 경로 우회로 인한 지연 시간 급증 분석

### 4.1 장애 개요 (Symptom)
* **환경**: 국내 기업 망(`LG U+ AS3786`)에서 서울 리전(`koreacentral`) 기반 Microsoft Azure(`AS8075`) 및 GitHub API를 호출하는 서비스 구간.
* **현상**: 평상시 **`3~5 ms`** 수준이던 API 왕복 응답 시간(RTT)이 특정 시점부터 **`180~210 ms`**로 약 40배 급증하며 간헐적 타임아웃(Timeout) 발생.
* **특이사항**: Azure VM 리소스(CPU/RAM), NSG 보안 규칙, 로컬 방화벽 정책에는 변경 이력 없음.

### 4.2 원인 분석 및 검증 (Root Cause Analysis)
1. **홉별 ASN 및 지연 시간 대조**:
   * **정상 경로**: `Client` → `AS3786 (LG U+)` → 서울 IX 로컬 피어링 → `AS8075 (Azure 서울 POP)` (**`3 ms`**)
   * **이상 경로**: `Client` → `AS3786 (LG U+)` → 부산 육양국 → 일본(`AS2914` NTT) → 미국 서부 경유 → `AS8075` (**`195 ms`**)
2. **근본 원인 확정**:
   * 서울 IX 내 `AS3786`과 `AS8075` 간 직접 피어링(Direct Peering) 세션에 일시적 장애(Route Flap)가 발생하면서, 상위 트랜짓 망을 거쳐 태평양을 왕복하는 긴 `AS-Path`로 경로가 우회(Route Tromboning)됨.
   * Outbound는 미국을 우회하고 Inbound는 국내 직결 경로를 타는 **비대칭 라우팅(Asymmetric Routing)**이 발생해 왕복 지연 편차(Jitter)가 급증함.

### 4.3 조치 및 재발 방지 대책
* **즉각 조치**: `mtr` 홉별 ASN 증적 로그를 첨부해 통신사(ISP) 기업기술지원센터에 서울 피어링 노드 경로 복구 및 `Local Preference` 우선순위 재조정 요청 → `3 ms` 정상 복구.
* **모니터링 자동화**: 주요 엔드포인트의 `RTT` 임계치(`30 ms` 초과) 및 경유 `ASN` 변동을 주기적으로 감시해 경보를 발송하는 점검 스크립트 도입.
* **아키텍처 보완**: 보조 회선(예: `KT AS4766`) 멀티호밍 구성 및 `BFD(Bidirectional Forwarding Detection)` 적용으로 피어링 장애 감지·절체 시간을 1초 이내로 단축.

---

## 5. 포트폴리오·면접용 시나리오 ②: BGP 경로 탈취(Hijacking) 탐지 및 RPKI 무결성 검증

### 5.1 보안 위협 개요 (Threat Scenario)
* **환경**: 공인 IP 대역(`203.0.113.0/24`)과 고유 ASN(`AS65001`)을 직접 운영하거나 클라우드 **BYOIP**로 연동한 인프라.
* **위협 원리**: BGP는 경로 광고의 진위 여부를 검증하지 않고 **더 좁은 프리픽스(More Specific Prefix, 예: `/24` 대신 `/25`)** 또는 **짧은 `AS-Path`**를 우선 신뢰하는 취약점이 존재함. 공격자(`AS66699`)가 자사 대역을 허위 광고(Origin Hijacking)하면 전 세계 트래픽이 공격자 서버로 유실(Blackhole)되거나 중간자 공격(MITM)에 노출됨.

### 5.2 탐지 및 포렌식 검증 (Detection)
1. **경로 추적 이상 포착**: 자사 망(`AS65001`)으로 직결되어야 할 트래픽이 미확인 해외 ASN(`AS66699`)으로 유입되는 현상 식별.
2. **글로벌 BGP 테이블 교차 검증**: RIPEstat 및 Hurricane Electric BGP Toolkit 조회 결과, WHOIS 원소유자(`AS65001`)와 실제 BGP 광고자(`AS66699`)가 불일치함을 확인하여 **Origin Hijacking** 확정.

### 5.3 보안 아키텍처 개선 (Mitigation & Hardening)
1. **RPKI ROA (Route Origin Authorization) 발급 및 ROV 적용**:
   * KISA/APNIC 포털에서 *"IP 대역 `203.0.113.0/24`는 오직 `AS65001`에서만 광고 가능하며, 최대 프리픽스 길이(`MaxLength`)는 `/24`로 제한한다"*는 전자서명 인증서(ROA) 발급.
   * 전 세계 주요 ISP 라우터의 **ROV(Route Origin Validation)** 검증 과정에서 공격자(`AS66699`)의 허위 광고가 `RPKI Invalid`로 판정되어 라우팅 테이블 반영 전 자동 폐기(Drop)되도록 조치.
   * `MaxLength`를 `/24`로 고정하여 공격자가 `/25`로 쪼개어 경로 우선순위를 가로채는 **Sub-prefix Hijacking** 원천 차단.
2. **IRR 및 경계 라우터 필터링 강화**:
   * IRR DB(`route`, `as-set`) 최신화 및 상위 ISP에 **Strict Prefix-List** 적용 요청, 자사 라우터에 `maximum-prefix` 및 `prefix-list out`을 적용해 경로 유출(Route Leak) 방지.
3. **실시간 BGP 이상 탐지 SIEM 연동**:
   * BGPStream 등 글로벌 BGP 피드를 연동해 자사 프리픽스의 Origin ASN 변경 또는 `RPKI Invalid` 발생 시 보안관제(SOC) 대시보드에 즉시 경보 발생.
