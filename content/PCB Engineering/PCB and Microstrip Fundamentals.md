---
title: PCB and Microstrip Fundamentals
description: 주파수에 관계없이 배우는 PCB와 Microstrip 구조·전자기장·전송선로 기초
tags: [pcb, rf, microstrip, beginner, electromagnetics]
---

# PCB와 Microstrip 전송선로 기초

> **학습 범위:** PCB·MMIC의 역할 → PCB 적층 구조 → Microstrip의 전기장(E)과 자기장(H) → 전력 전달 → 특성 임피던스 → 주파수에 따른 설계 변화  
> **선수지식:** 전압, 전류, 기본적인 전자기학 개념 정도. 처음 읽는 사람을 기준으로 작성.

## 0. 전체 구조부터 보기

RF 회로와 레이더 하드웨어에서 볼 수 있는 **하나의 예시 경로**는 다음과 같다. 아래 구조는 일반 RF 시스템에도 적용되며, 특정 77 GHz 전용 구조가 아니다.

![MMIC에서 PCB 전송선로를 거쳐 안테나로 전달되는 경로](../assets/diagrams/radar-signal-chain.svg)

```text
          [RF 신호를 생성·송수신하는 MMIC]
                         |
             (칩 패키지 및 연결부)
                         |
           [PCB 위 RF 전송선로 / Trace]
                         |
                    [안테나]
                         |
                  자유공간 전자기파
```

- **PCB(Printed Circuit Board)**: 회로 부품을 장착하고 금속 패턴으로 연결하는 기판.
- **MMIC(Monolithic Microwave Integrated Circuit)**: PLL/VCO, 증폭기, Mixer 등의 고주파 회로를 하나의 반도체 칩에 집적한 것. 실제 통합 기능은 칩마다 다름.
- **Antenna**: 급전받은 RF 에너지를 공간으로 방사하거나, 공간에서 들어온 전자기파를 수신하는 부분.
- **Transmission Line**: 신호선 하나만이 아니라 주변 접지 도체와 유전체를 포함해 전자기파가 유도되도록 만든 구조.

## 1. PCB 내부는 어떻게 생겼나?

PCB는 구리(Copper)와 절연 재료(Dielectric)가 적층된 구조일 수 있다.

![4층 PCB 적층 구조와 Via 개념도](../assets/diagrams/pcb-stackup.svg)

```text
       부품 또는 RF 신호선
   ────── 구리 패턴 ──────        Layer 1: Signal
   ██████ 유전체 ██████         Dielectric / Substrate
   ══════ 넓은 구리면 ══════     Layer 2: Ground
   ██████ 유전체 ██████
   ══════ 넓은 구리면 ══════     Layer 3: Power / 다른 기능
   ██████ 유전체 ██████
   ────── 구리 패턴 ──────        Layer 4: Signal
```

위는 **예시**이며 실제 층 수·역할·두께는 제품마다 다르다.

| 용어 | 기능 | 기억할 점 |
| --- | --- | --- |
| Signal Trace | 구리 패턴으로 회로 사이 신호 연결 | RF에서는 폭·길이·주변 접지까지 설계 |
| Ground Plane | 기준 전위를 제공하고 귀환 전류 경로 형성 | 반드시 하나의 완벽한 0V 도체라는 뜻은 아님 |
| Dielectric / Substrate | 도체들을 절연하고 전자기장 분포에 영향 | 유전율 $\varepsilon_r$, 손실탄젠트 $\tan\delta$ 중요 |
| Via | 도금 구멍을 통해 구리층 연결 | 고주파에서는 기생 성분과 귀환 경로 고려 |
| Stack-up | 재료, 두께, 구리층의 배치 | RF 선로 특성의 출발점 |

### 1.1 Via가 중요한 이유

Via는 층을 연결하는 통로이지만 고주파에서는 길이, 주변 금속, Return Path에 따른 기생 인덕턴스 및 커패시턴스를 가진다. 따라서 **신호 Via**와 **접지 연결 Via**의 목적을 구분해서 설계한다.

## 2. Microstrip은 무엇인가?

대표적인 PCB 전송선로 중 하나로, **상부 신호 도체 + 절연 기판 + 하부 접지면**으로 구성된다.

![Microstrip의 신호선 폭 w와 기판 두께 h 단면도](../assets/diagrams/microstrip-cross-section.svg)

```text
                   공기 (Air)
             ┌─────────────┐
             │ Signal      │ ← 폭 w, 구리 신호선
             └─────────────┘
          ┌───────────────────┐
          │    Dielectric     │ ← 두께 h, 유전율 εr
          └───────────────────┘
          ═════════════════════ ← 넓은 Ground Plane

          신호 진행방향: 종이 안쪽 ↔ 바깥쪽
```

**전송선로는 단순한 구리선이 아니다.** 신호 도체, 접지면, 매질의 구조 전체가 전자기장을 결정한다.

다른 구조에는 Stripline(양쪽 접지면 사이의 신호선), Coplanar Waveguide(신호선과 양쪽 접지가 같은 면), SIW(상하 금속면과 Via 배열로 형성한 도파관)가 있다.

## 3. E-field: 전기장은 어디에 형성될까?

신호선이 접지면보다 높은 전위를 가지는 **한 순간**을 생각한다.

![Microstrip 전기장 자기장과 에너지 흐름의 개념도](../assets/diagrams/microstrip-fields.svg)

- 신호선과 접지면 사이의 전위차 때문에 전기장 $\mathbf E$가 생긴다.
- 전기장은 도체 바로 아래에만 있는 것이 아니라 가장자리에서 휘어나가며 **공기와 기판 양쪽**으로 분포한다. 이를 *Fringing field*라고 한다.
- RF 전압의 극성이 반대가 되면 전기장 방향도 바뀐다.

```text
              공기
          + + + + +     (어떤 순간의 신호선)
           [ SIGNAL ]
          ↘  ↓ ↓  ↙    E-field: 선로에서 접지면 쪽
         ┌─────────┐
         │기판 내부│
         │ ↓ ↓ ↓   │
         └─────────┘
         ═══════════   GROUND
```

실제 전기장선은 위의 단순한 화살표와 달리 공간 전체에 연속적으로 분포한다. 공기와 유전체 양쪽에 장이 존재하므로, Microstrip은 실무적으로 **유효 유전율 $\varepsilon_{\rm eff}$**을 사용하여 다룬다.

## 4. H-field: 자기장은 어디에 형성될까?

- 도체에 전류가 흐르면 주변에 자기장 $\mathbf H$가 생긴다.
- 오른손 법칙으로 신호선 전류 주변의 자기장 방향을 생각할 수 있다.
- Ground Plane에는 신호 전류에 대응하는 **귀환 전류(Return Current)**가 흐른다.
- 고주파에서는 귀환 전류가 신호선 아래에 집중되는 경향이 있어, 접지면의 끊김이나 급격한 구조 변화가 문제를 일으킬 수 있다.

```text
             ⊙ 신호 전류: 화면 밖 방향
          (  H가 주변을 감쌈  )
                SIGNAL
         ─────────────────────
                기판
         ═════════════════════
               GROUND
        (이에 대응하는 귀환 전류)
```

`⊙`는 관찰자를 향해 나오는 방향, `⊗`는 화면 안쪽으로 들어가는 방향을 나타낸다. 실제 Microstrip H-field는 신호선과 접지면의 전류 분포가 함께 결정하므로 완전한 원으로만 나타나지 않는다.

## 5. 그렇다면 RF 에너지는 어디로 흐를까?

전자기 에너지 흐름은 **Poynting vector**로 나타낸다.

$$
\mathbf S = \mathbf E \times \mathbf H
$$

여기서 $\mathbf E$와 $\mathbf H$가 수직일 때 그 외적의 방향으로 에너지 흐름을 이해할 수 있다. **RF 에너지는 구리 내부만이 아니라, 주로 도체 주변 공기와 유전체의 전자기장에 의해 전달된다.**

이 문장을 오해하면 안 된다. 구리 도체도 필수다. 도체 표면의 전류와 전하가 장을 형성하고 경계조건을 결정하며, 도체 손실이 발생할 수도 있다.

## 6. 전압·전류가 위치에 따라 달라지는 이유

저주파 회로에서는 짧은 도선을 거의 같은 전위의 연결이라고 근사하는 경우가 많다. 그러나 RF에서는 신호가 진행하는 동안 위상 변화가 생겨 전압과 전류가 **시간과 위치**의 함수가 된다.

손실이 없고 한 방향으로만 진행하는 정현파를 가정하면

$$
v(z,t) = V_0\cos(\omega t-\beta z)
$$

- $\omega=2\pi f$: 각주파수
- $\beta=2\pi/\lambda_g$: 위상상수
- $z$: 전송선로 진행 거리

즉 $-\beta z$ 때문에 같은 순간에도 위치마다 위상이 다를 수 있다.

Microstrip은 공기와 유전체가 함께 존재하므로 **완전한 TEM**보다 **Quasi-TEM(준 TEM)** 근사로 해석하는 경우가 많다. 고주파에서는 분산 및 이 근사의 한계를 검토한다.

## 7. 특성 임피던스 50Ω은 무엇인가?

이상적인 진행파에서

$$
Z_0 = \frac{V^+}{I^+}
$$

로 특성 임피던스를 정의할 수 있다. 이는 **선로 자체의 전압·전류 진행파 비**이며 단순히 선 끝에 연결한 부하 저항이 아니다.

손실이 없는 이상적인 전송선로에서는 단위 길이당 인덕턴스 $L'$와 정전용량 $C'$로

$$
Z_0=\sqrt{\frac{L'}{C'}}
$$

라고 쓸 수 있다.

Microstrip의 $Z_0$는 주로 **선로 폭 $w$, 접지까지의 거리 $h$, 유전체 $\varepsilon_r$**에 좌우된다.

| 다른 조건이 일정할 때 | 일반적인 특성 임피던스 변화 |
| --- | --- |
| 선로 폭 $w$ 증가 | $Z_0$ 감소 |
| 기판 두께 $h$ 증가 | $Z_0$ 증가 |
| 상대 유전율 $\varepsilon_r$ 증가 | $Z_0$ 감소 |

> [!important] 50Ω이 절대적인 자연법칙은 아니다
> RF 회로에서 널리 사용하는 시스템 기준값이다. PCB 설계자가 기판과 선로 형상을 조절해 목표 특성 임피던스에 가까워지도록 설계한다. 주파수가 높아지거나 선로가 전기적으로 길어질수록 도체 두께·표면 거칠기·제조 공차·분산·연결부 등의 영향을 점검해야 한다.

반사계수, $S_{11}$, VSWR, Smith Chart는 **다음 수업**에서 상세히 학습한다.

## 8. 주파수가 바뀌면 무엇이 달라질까?

핵심 식은 특정 주파수에 한정되지 않는다.

$$\lambda_0=\frac{c}{f}$$

Quasi-TEM Microstrip의 저손실 근사에서

$$\lambda_g\approx\frac{c}{f\sqrt{\varepsilon_{\rm eff}}}$$

이고, 선로 길이가 $\Delta l$만큼 다르면 진행파 위상차는

$$\Delta\phi=\frac{2\pi\Delta l}{\lambda_g}$$

이다.

| 주파수 | 자유공간 파장 $\lambda_0$ | 1 mm의 자유공간 위상차 |
| --- | --- | --- |
| 2.4 GHz | 약 125 mm | 약 2.9° |
| 10 GHz | 약 30 mm | 약 12° |
| 24 GHz | 약 12.5 mm | 약 28.8° |
| 77 GHz | 약 3.89 mm | 약 92.4° |

위 표의 위상차는 **자유공간 기준**이다. PCB 내 실제 위상차는 기판과 전송선로의 $\varepsilon_{\rm eff}$에 따라 달라진다.

**별도의 77 GHz Microstrip 예시:** $\varepsilon_{\rm eff}=2.8$이라면 $\lambda_g\approx2.33\,\mathrm{mm}$이고, 1 mm 길이 차이에 대응하는 진행파 위상차는 약 **155°**가 된다. 이 숫자는 모든 주파수·기판에 통용되는 값이 아니다.

안테나 배열이나 다중 채널 회로에서 선로 길이 차이가 있으면 위상이 달라질 수 있다. 설계에서 의도한 차이거나 보정 가능한 오차일 수 있으므로 길이가 다르다는 사실만으로 고장을 의미하지 않는다.

더 다양한 예시는 [[Frequency Scaling Examples]]에서 비교한다.

## 9. 교재와 함께 읽기

**교재:** C. Waldschmidt 외, *Millimeter Wave Radar* (2025), Chapter 9.

| 책에 인쇄된 쪽 | PDF 뷰어 쪽 | 절/그림 | 읽을 포인트 |
| --- | --- | --- | --- |
| p. 163 | 180 | §9.1 System Partitioning | MMIC와 안테나의 배치 방식 |
| p. 165 | 182 | §9.2.1 Material and Geometry Requirements | 유전체·도체 손실, 표면 거칠기 |
| p. 166 | 183 | §9.2.2 Millimeter Wave Printed Circuit Boards | 일반 PCB와 mmWave PCB 차이 |
| p. 167 | 184 | §9.2.3 Millimeter Wave Packages | MMIC 패키지 |
| p. 168–169 | 185–186 | §9.2.4 Transmission Lines and Transitions | Microstrip, Coplanar, SIW, 연결부 |
| p. 169 | 186 | Figure 9.3 | SIW의 상하 금속면과 Via |
| p. 170–171 | 187–188 | Figures 9.4, 9.5 | MMIC 연결, Patch Antenna 급전 |

> [!note] 교재 내용과 보충 설명의 구분
> 교재 Chapter 9에서는 PCB 기판 재료·공차, 전송선로 종류 및 mmWave 하드웨어 연결 문제를 다룬다. 본 노트의 전기장/자기장, Poynting vector, 50Ω 특성 임피던스와 주파수별 위상 비교은 이를 이해하기 위한 **전자기학·전송선로 이론 보충 학습**이다. 교재 그림은 저작권 보호 및 원본 품질을 위해 이 위키에 직접 복제하지 않고 페이지와 그림 번호로 안내한다.

## 10. 오늘 학습 점검

1. Microstrip이 구리 선로 하나가 아니라 **도체·접지면·유전체의 조합**인 이유는?
2. 전기장과 자기장은 어느 방향으로 형성되며, 에너지는 어느 쪽으로 이동할까?
3. Ground Plane의 귀환 전류가 중요한 이유는?
4. 선로 폭을 늘리면 특성 임피던스가 일반적으로 어떻게 달라지는가?
5. 동일한 1 mm 선로 길이 차이가 2.4 GHz와 77 GHz에서 다른 전기적 길이를 갖는 이유는?

**관련 주제:** [[Frequency Scaling Examples]] ·  [[S-Parameters|Impedance Matching / Reflection / S11]] · [[Transmission Lines and PCB]] · [[77 GHz Radar Bands]]
