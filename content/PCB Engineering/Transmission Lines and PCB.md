---
title: Transmission Lines and PCB
tags: [pcb, rf, transmission-line]
---
# Transmission Lines and PCB

> 전송선로를 처음 배운다면 **[[PCB and Microstrip Fundamentals]]**부터 읽는 것을 추천합니다. PCB·MMIC·E/H-field·50Ω을 그림과 개념으로 정리했습니다.

![Microstrip 전송선로 단면](../assets/diagrams/microstrip-cross-section.svg)

## 기본 원리

배선의 전기적 길이가 파장에 비해 무시할 수 없으면 단순 도선이 아니라 **전송선로**로 해석해야 합니다.

저손실 근사에서

$$
\beta=\frac{2\pi}{\lambda_g}
$$

Microstrip의 유효 유전율 $\varepsilon_{eff}$에 대해

$$
\lambda_g\approx\frac{c}{f\sqrt{\varepsilon_{eff}}}
$$

로 근사할 수 있습니다.

## mmWave PCB 체크리스트

- Stack-up: 두께, $\varepsilon_r$, loss tangent
- Trace: 폭, 임피던스, 표면 거칠기
- GND: Return current path, reference plane
- Transition: IC–PCB–Antenna 사이 불연속
- Measurement: VNA, Calibration, De-embedding

## 함께 읽기

[[PCB and Microstrip Fundamentals]] · [[S-Parameters]] · [[77 GHz Radar Bands]] · [[Patch Antenna Basics]]
