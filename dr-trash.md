---
title: 분리수거 박사님
englishTitle: Dr. Trash
description: 쓰레기통의 카메라와 AI가 분리수거를 확인하고 점수를 주는 서비스
mainDrawing: dr-trash-main.svg
sample: false
---

## 문제

쓰레기통의 카메라가 버리는 장면을 찍으면 AI가 알맞게 버렸는지 판단하고, 앱이 점수와 순위를 보여 줍니다. 어려운 점은 끝나는 때를 정하는 일이었습니다. 사용자가 종료를 눌러 카메라를 멈춰도, AI는 이미 받은 사진을 약 3초 동안 더 처리했습니다. 바로 점수를 합하면 마지막에 버린 것이 빠질 수 있었습니다.

## 결과

카메라를 멈춘 뒤 5초를 기다렸다가 점수를 합했습니다. 끝났다는 신호를 확인하는 방식은 아니어서, AI가 더 느려지면 빠질 수 있다는 한계가 남았습니다. 이후 카메라마다 명령 채널을 나누고, 시작 명령에 이용 번호를 담았습니다.

순위를 빠르게 보여 주려고 넣었던 Redis는 다시 걷어 냈습니다. 점수 계산 방법이 바뀌면서, 두 곳에 나눠 두던 값을 PostgreSQL에서 조회할 때 바로 계산하게 했습니다.

## 맡은 역할

2022년 8월부터 11월까지 앱 2명, 서버 2명, AI 1명으로 이루어진 팀에서 서버를 맡았습니다. NestJS로 이용 시작과 종료, 점수와 순위 API를 만들고, Kafka로 카메라에 명령을 보냈습니다. 쓰레기통에 다는 카메라 기기의 코드도 작성했습니다.

## 링크

- [시연 영상](https://youtu.be/koXHCxJIRro)
- [GitHub](https://github.com/SeoulGreenJacket/Dr.Trash)
- [서버 (담당)](https://github.com/SeoulGreenJacket/Dr.Trash-BE)
