---
title: Patch Antenna Basics
tags: [antenna, patch, mmwave]
---
# Patch Antenna Basics

## 구조

마이크로스트립 패치 안테나는 일반적으로 **금속 패치–유전체 기판–접지면** 구조입니다. 패치 크기, 기판 두께 및 유전율, 급전 구조가 공진과 방사 특성을 결정합니다.

## 기본 공진 길이

경계 효과를 무시한 첫 근사에서 기본 모드 공진 길이는

$$
L\sim\frac{\lambda_g}{2}
$$

입니다. 실제 치수 계산에는 **Fringing field** 보정이 필요합니다.

## 평가 항목

| 지표 | 의미 |
| --- | --- |
| $S_{11}$ | 임피던스 정합 |
| Realized Gain | 매칭 손실 포함 방향별 이득 |
| Radiation Efficiency | 수용된 전력 대비 방사 전력 |
| Bandwidth | 요구 성능이 유지되는 대역 |
| Pattern | 빔폭, 부엽, 편파 |

## 시뮬레이션 계획

1. 77 GHz 단일 패치 초기 치수 계산
2. FEKO / HFSS / CST 모델링
3. Substrate와 feed 위치 sweep
4. S11, gain, efficiency, pattern 검증
5. 배열 확장과 mutual coupling 분석

[[S-Parameters]] · [[Transmission Lines and PCB]] · [[MIMO AoA Fundamentals]]
