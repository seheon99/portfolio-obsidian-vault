---
title: 핑퐁
englishTitle: Ping Pong
description: 채팅하고 친구를 사귀며 실시간으로 겨루는 웹 탁구 게임
mainDrawing: ping-pong-main.svg
sample: false
---

## 문제

42 Seoul의 마지막 과제로, 실시간 탁구 게임과 채팅, 친구 기능을 갖춘 웹사이트를 만들었습니다. 친구가 접속 중인지 보여 주려면 누가 들어오고 나갔는지 정확히 알아야 합니다. 그런데 연결이 끊길 때는 누구의 연결인지 알 수 없었고, 창을 두 개 열었다가 하나만 닫아도 접속하지 않은 것으로 보였습니다.

## 결과

연결마다 붙는 고유한 값을 사용자와 짝지어 두고, 연결이 끊기면 그 값으로 누구인지 찾았습니다. 한 계정은 한 곳에서만 로그인하게 해서, 창 하나를 닫았다고 상태가 틀리는 일을 막았습니다.

로그인 방식도 JWT에서 세션으로 바꿨습니다. 로그아웃한 토큰을 막으려면 서버가 토큰을 기억해야 했고, 그렇다면 JWT를 쓸 이유가 없다고 판단했습니다.

## 맡은 역할

2021년 9월부터 12월까지 다섯 명이 시작한 팀에서 백엔드를 맡았습니다. NestJS와 GraphQL로 서버를 만들며 로그인과 접속 상태를 고쳤습니다. 처음으로 만든 웹 서비스입니다.

## 링크

- [GitHub](https://github.com/Trapscendence/ft_transcendence)
- [세션으로 바꾼 PR](https://github.com/Trapscendence/ft_transcendence/pull/132)
- [접속 상태를 고친 PR](https://github.com/Trapscendence/ft_transcendence/pull/143)
