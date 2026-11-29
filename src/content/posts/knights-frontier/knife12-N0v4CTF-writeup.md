---
title: '[CTF] N0v4CTF writeup'
published: 2026-11-28
description: '첫 CTF 입니다 와~...'
image: ''
tags: [knights Frontier]
category: 'CTF||Wargame'
draft: false 
lang: 'ko'
---

# 'X' 'X' 'X'  
Category: Misc/OSINT
> After a rough breakup, a guy going by 1HeartbrokenGuy has been pouring his emotions out on social media. Track him down and find out which song he plays on repeat every night.  <br/><br/>
Flag Format: NVR{SONG_TITLE_IN_CAPITAL_LETTERS}

## Approach
'이별 후', '1HeartbrokenGuy'라는 키워드에 주목했고,
social media라고해서 미국에서 자주 사용되는 SNS로 알고있는 reddit, insta, x에 검색했다.
검색하니 x에서 정확히 일치하는 계정이 하나 있었다.

## Profile Analysis
프로필에 들어가니 게시물이 6개 있었다. 상태 메세지에는 새벽 2시의 생각과 슬픈 노래들 이라고 적혀있었다. *(2 AM thoughts and sad songs. Still trying to move on.) *

문제를 푸는 시점에는 🎶💽 게시물이 22시간인가 23시간? 전 업로드였다. (새벽 2시 40분즈음) 그래서 어제자로 2시즈음에 올라왔을 I miss you 가 노래 이름인가 라는 생각이 잠깐 들었다.

## Reverse Image Search
일단 이미지부터 구글링 해보았다.

1 No meaningful result(무의미한 결과)  
2 Clean Bandit – I Miss You  
3 MCK – LIEM  
4 EXO – Universe  
5 No meaningful result  
6 No meaningful result  
7 MCK – Anh Không Muốn Nó Dễ Dàng  
8 Lana Del Rey – Norman Fucking Rockwell!  

## Flag Attempts
마침 이별 후 인데다, 게시글 중에서도 I MISS YOU가 있었기에 이것으로 입력해 보았다.

`NVR{I_MISS_YOU}`, `NVR{IMISSYOU}`, `NVR{I MISS YOU}`,를 모두 입력했는데 셋 다 정답 오류가 났었어서 무엇이 플래그인지는 모르겠다... 마지막에 입력한 것이 NVR{I MISS YOU} 였다.

---

# 팀 구성 및 등수
![](./img/12/members.png)
![](./img/12/members2.png)
![](./img/12/scoreboard.png)

# 소감
나이프 분들과 첫 CTF를 뛰었습니다. 고수분들과 함께할 수 있어서 영광이었습니다!!  
2시에 시작했는데 서버가 2번 터졌습니다. 첫경험이 그시기...하네요. 심지어 엄청난 버스를 타버린  
시작하자마자 서버가 터져서 문제를 한동안 못봤는데 보이신 분들은 되게 빠르게 풀으셔서 pwn이나 포렌식을 제대로 못 풀어본게 아쉬웠습니다. (40분쯤 지나고 문제를 처음보고 파일을 받는 사이에 문제가 풀려있음...예?) Wave2는 14:00시 였습니다. 학교 수업이 13:00-19:00 였는데 마치니깐 다 풀려있습니다(우와). 나중에 풀면서 공부를 좀 해보아야겠습니다.

사람이 많으면 어떻게 문제 조율을 하나 했는데 디스코드 봇이라는 신문물이... 너무 신기했습니다.

생각하던 CTF와는 달라서 충격을 받았습니다. 각자 풀고 접근법 공유하고... 뭐 그런 팀전(방식)일 줄 알았는데 AI차력쇼?...같다는 생각을... 했습니다. ~누가 더 AI를 잘 써서 빠르게 푸는가~
나는 아는게 없는데 다들 돌리시면서 이야기가 통하시길래... 놀라웠습니다. 이래서 AI, AI 하는구나... (사실 대회 직전에 큰 마음 먹고 클로드를 결제하고 cvp 신청을 했는데... 본인인증 단계에서 오류가 나서 거절 당했었습니다..ㅋㅋ)  
열심히 찾아봐야할 거리가 또 생겼네요. ~진짜 내가 이 분야를 공부해도 되는건가?~ 이번 대회를 통해 어떤 식으로 문제를 풀이하고 대회가 이루어지는지 경험할 수 있었습니다. 대화하시는 걸 들으면서도 AI 사용 이전에 기본적으로 상당한 지식이 기반이 되어야 하는 것 같다고 생각했습니다.

AI를 조금씩 쓰다보니 생각하는 능력이 점점 줄어드는 것 같아서 잘 안쓰는 편이었는데, AI를 잘 쓰는 방법을 앞으로 많이 공부해야겠다는 생각이 들었습니다. AI를 안쓰는건 그냥 도태되는 길이었군요.  
다음 대회에서는 오신트가 아닌 다른 카테고리 문제도 꼭 솔브할 수 있었으면 좋겠습니다...