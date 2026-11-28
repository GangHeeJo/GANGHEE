---
title: "F1TENTH 자율주행 레이싱: 1/10 크기 차로 사람 없이 달리기"
date: 2026-08-27 18:00:00 +0900
categories: [Projects, Autonomous Driving]
tags: [f1tenth, roboracer, ros2, particle-filter, pure-pursuit]
mermaid: true
---

F1TENTH(RoboRacer)는 1/10 크기의 RC카에 2D 라이다와 온보드 컴퓨터를 얹고, 사람의 개입 없이 트랙을 가장 빠르고 안전하게 달리는 것을 겨루는 자율주행 레이싱입니다. 동아리에서 2026 IFAC RoboRacer Grand Prix를 목표로 준비했습니다.

## 주행 스택

```mermaid
flowchart LR
  S[센서<br/>LiDAR, VESC] --> L[위치추정<br/>파티클 필터]
  L --> P[경로계획<br/>레이스라인, 회피]
  P --> C[제어<br/>Pure Pursuit]
  C --> M[모터]
```

차는 미리 만든 지도 위에서 라이다 스캔을 맞춰 보며 자기 위치를 추정하고(파티클 필터), 최적화된 레이스라인을 따라가되 장애물이나 상대 차가 있으면 회피 경로를 만들고, Pure Pursuit로 그 경로를 따라가는 조향과 속도를 냅니다.

## 다룬 주제

- 시뮬레이터에서 실차와 같은 스택을 끝까지 돌리는 환경 구축과 검증
- 지도에서 트랙 중심선과 레이스라인을 자동으로 만드는 파이프라인
- 정적 장애물과 움직이는 상대 차를 구분하는 인식
- 추월 판단
- 주행 기록(rosbag)에서 문제의 원인을 층별로 찾아내는 진단
- 규칙 기반 제어 위에 얹는 강화학습

동아리 작업은 팀 블로그 [SNU ZERO](https://gangheejo.github.io/SNU-ZERO/)에 정리하고 있습니다.
