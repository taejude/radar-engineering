---
title: FMCW Radar Basics
tags: [radar, fmcw, signal-processing]
---
# FMCW Radar Basics

## 원리

선형 주파수 변조(chirp) 신호를 송신하고, 수신 신호와 송신 기준 신호를 혼합해 얻은 **beat frequency**를 분석합니다.

Chirp 기울기 $S=B/T_c$와 왕복 지연 $\tau$를 사용하면 정지 표적에 대해 이상적으로

$$
|f_b| \approx S\tau = \frac{2SR}{c}
$$

입니다. 이동 표적에서는 도플러 성분이 결합되며 chirp 방향과 부호 규약에 따라 식이 달라집니다.

## 거리 분해능

$$
\Delta R = \frac{c}{2B}
$$

| 실제 chirp 대역폭 | 이상적인 거리 분해능 |
| --- | --- |
| 1 GHz | 약 15 cm |
| 2 GHz | 약 7.5 cm |
| 4 GHz | 약 3.75 cm |

> [!important] 중요한 구분
> **중심 주파수 $f_c$**와 **Chirp 대역폭 $B$**는 서로 다른 변수입니다. 예를 들어 77 GHz에서 4 GHz를 스윕할 수 있지만 이는 하나의 사례일 뿐입니다. 이상적인 거리 분해능의 주요 결정 변수는 $f_c$가 아니라 실제 대역폭 $B$입니다.

## 신호처리 흐름

1. ADC 데이터와 채널 정렬
2. Range FFT
3. Doppler FFT
4. Channel phase를 통한 AoA
5. Detection / clustering / tracking

## 설계 시 검토

Chirp 선형성, ADC sampling, beat frequency aliasing, 안테나 대역 응답, TDM-MIMO 위상 보정을 함께 고려합니다.

[[77 GHz Radar Bands]] · [[MIMO AoA Fundamentals]]
