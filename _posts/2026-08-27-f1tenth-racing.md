---
title: F1TENTH 자율주행 레이싱 동아리
date: 2026-08-27 18:00:00 +0900
categories: [Projects, Autonomous Driving]
tags: [f1tenth, roboracer, ros2, particle-filter, pure-pursuit]
---

1/10 크기 RC카에 LiDAR와 온보드 컴퓨터를 얹어 사람의 개입 없이 트랙을 달리는 F1TENTH(RoboRacer) 자율주행 레이싱 동아리 활동입니다. 2026 IFAC RoboRacer Grand Prix를 목표로 준비했습니다.

## 주행 스택

```
센서(LiDAR, VESC) → 위치추정(파티클 필터) → 경로계획(레이스라인·회피) → 제어(Pure Pursuit) → 모터
```

- **환경:** ROS2(Foxy/Humble), f1tenth_gym 시뮬레이터와 실차
- **다룬 주제:** 시뮬레이션 검증, 맵에서 레이스라인 자동 생성, 장애물·상대차 인식, 추월 판단, 주행 기록(rosbag) 기반 문제 진단, 규칙 기반 제어 위에 얹는 강화학습

동아리 작업은 팀 블로그 [SNU ZERO](https://gangheejo.github.io/SNU-ZERO/)에 정리하고 있습니다.
