---
title: Radar Engineering Wiki
description: Electromagnetics, RF, Microwave, PCB, Antennas, Radar and Signal Processing
tags: [home, radar, rf]
---

# Radar Engineering Wiki

> **기초 원리부터 실제 RF·Radar 시스템 설계까지.**

**Electromagnetics · RF / Microwave · PCB · Antenna · Radar · Signal Processing**

이 위키는 특정 주파수나 레이더 제품에 한정하지 않습니다. **전자기학의 일반 원리 → RF 회로·전송선로·PCB·안테나 → 주파수에 따른 설계 변화 → 레이더 시스템 응용** 순서로 공부합니다.

2.4 GHz, 10 GHz, 24 GHz, 77 GHz 등의 수치는 원리를 이해하기 위한 **비교·응용 예시**이며, 모든 문서가 77 GHz를 전제로 하는 것은 아닙니다.

## 처음 공부한다면

1. [[PCB and Microstrip Fundamentals|PCB·MMIC와 Microstrip 전송선로 입문]] — 부품과 PCB의 기본 구조, E/H-field, 에너지 전달, 특성 임피던스
2. [[Transmission Lines and PCB|전송선로 기초]] — 파장, 위상상수, 유효 유전율
3. [[S-Parameters|S-Parameter와 반사]] — 2포트 네트워크, 반사계수, Return Loss
4. [[Frequency Scaling Examples|주파수별 비교]] — 2.4·10·24·77 GHz에서 달라지는 전기적 길이
5. [[Patch Antenna Basics|안테나 기초]] — 패치 구조와 공진·급전
6. [[Radar Fundamentals|레이더 기초]] → [[FMCW Radar Basics|FMCW]] → [[MIMO AoA Fundamentals|MIMO AoA]]

## Engineering Library

| 분야 | 핵심 내용 | 시작 문서 |
| --- | --- | --- |
| Electromagnetics / RF | 전자기장, 전송선로, 반사, S-parameter | [[S-Parameters]] |
| PCB Engineering | Stack-up, Microstrip, Via, Ground, 기판 손실 | [[PCB and Microstrip Fundamentals]] |
| Microwave & Frequency Scaling | 주파수별 파장, 전기적 길이, 손실과 공차 | [[Frequency Scaling Examples]] |
| Antenna Design | Patch, Array, Radiation Pattern | [[Patch Antenna Basics]] |
| Radar Systems | Radar Fundamentals, FMCW, MIMO, SAR | [[Radar Fundamentals]] |
| mmWave Radar Applications | 24 GHz/77 GHz 등 실제 하드웨어 사례 | [[77 GHz Radar Bands]] |
| Signal Processing | Range/Doppler, Beamforming, AoA | [[MIMO AoA Fundamentals]] |
| Textbook Notes | 교재별 장·절·페이지 연결 | [[Textbook Notes/index]] |
| Paper Review | 논문 정리 | [[Paper Review/index]] |
| Research & Projects | 설계·시뮬레이션·실측 검증 | [[Research and Projects/index]] |

## 학습 원칙

- **먼저 일반 원리**: 특정 주파수에 묶이지 않는 개념과 가정을 학습
- **그다음 비교**: 같은 구조를 2.4 / 10 / 24 / 77 GHz에서 비교
- **마지막에 응용**: 레이더, RF 송수신기, 안테나·PCB 설계에 연결
- **출처 구분**: 교재의 실제 장·절·그림과 보충 설명을 명확히 구분
- **문서 구성**: 개념 → 구조 그림 → 수식·가정 → 설계에 미치는 영향 → 검증

## 자주 쓰는 식

- 자유공간 파장: $\lambda_0=c/f$
- 위상상수: $\beta=2\pi/\lambda_g$
- 이상적인 FMCW 거리 분해능: $\Delta R=c/(2B)$

**Started:** 2026-11-29
