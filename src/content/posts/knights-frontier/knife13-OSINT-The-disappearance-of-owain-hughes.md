---
title: 'OSINTTHE DISAPPEARANCE OF OWAIN HUGHES'
published: 2026-12-25
description: 'UK OSINT COMMUNITY - THE DISAPPEARANCE OF OWAIN HUGHES solutions'
image: ''
tags: [OSINT, Knights Frontier]
category: 'CTF||Wargame'
draft: false 
lang: ''
---

기본적으로 주어진 정보(pdf)는  
- 의뢰인은 **North Wales의 Hughes 가문**이다. (The Hughes family, North Wales)  
- **실종자**는 **Owain Hughes**로 **2006년 5월 19일 출생**이다.  
- **마지막으로 발견된 장소**는 North Wales의 **Llandudno**였으며, **추정 목적지**는 **South Wales**이다.

- 19세의 Owain Hughes가 갑자기 Llandudno에서 집을 떠났다. 논쟁도 없었고, 작별 인사도 없었으며, 가족과 공유할 명확한 계획도 없었다. 48시간 이내에 Owain의 폰은 무음이 되었으며, 가족은 짧은 메시지를 받았지만 본인 같지 않았다.  
- 최근 몇 달 동안 Owain은 **South Wales에 사는 여자친구**와 대화를 나눠왔다. 관계가 비밀은 아니지만, 이상하게도 사적이었음. 겹지인에 대한 언급을 멈췄고, 파악하기 더 어려워졌으며, 폰 화면을 아래로 향하게 하여 가까이 하기 시작했다. 평소 의지하던 사람들과도 거리를 두었다. 

- 가족들은 Owain이 정기 계획에 나타나는 것을 멈췄으며, 특정 사람들에게 답장을 멈추었고, 그의 루틴은 하룻밤 사이에 바뀌었다. 
- 처음에는 흥미로워보이지만 한번 빠지면 벗어나기 어려운, 잘못된 선택과 shortcuts을 격려하는 새로운 사회적 circle에 끌려들어갔을 가능성도 있다. 
- 범죄성, 피해, 강압이 모두 확인되지는 않았다. 침묵과 갑작스러운 relocation, 고립이 겹치면서 가족은 사실을 밝히기 위해 조사관을 고용할 정도로 상황이 심각하다.

최종적으로 알아내야할 것은 
1. Owain이 머물 가능성이 있는 곳은 어디인가
2. 그가 안전해보이고 자유롭게 행동하는가
3. 그가 지원이나 보호가 필요한 징후가 있는가
4. 증거를 바탕으로 가족이 다음에 해야할 일은 무엇인가

---

# The First Lead
> 첨부된 PDF와 이미지를 검토하여 실종된 인물의 full name, year of birth, 주로 거주하는 도시를 확인해라 

- 전체 이름: Owain Hughes
- 생년월일: 2006
- 주로 거주하는 도시: Llandudno

:spoiler[osintuk{Owain_Hughes_2006_Llandudno}]

# A Bittersweet Memory
> 오와인이 메모에서 언급하는 대상의 이름을 알아내라
오와인씨의 가족은 특히 오와인이 개와 함께 포즈를 취한 사진을 보고 혼란스러워했는데 오와인은 펫을 기르는 것이 허락된 적이 없었다. 가장 결정적인 단서는 특정 날짜가 적힌 사진과 앞면에 휘갈긴 손글씨 메모다. 메모의 내용은 "우리가 가장 좋아하는 장소... 왜 Kelly가 떠나야만 했을까?" 라고 적혀있다. 가족은 "Kelly"가 누구 또는 무엇을 가리키는지는 모른다.

- 사진에서 얻을 수 있는 정보로는 **2024년 7월 12일** 전 또는 당일 Kelly가 떠났다고 추측할 수 있다. 
- 해당 장소는 영국 **웨일스 북부의 Llandudno Pier**(부두)이다. 
- 개와 함께 찍은 사진을 확인한 결과 **07700900726** 이라는 숫자와 **SMITHY**라는 문자가 인식표에 새겨져 있었다. 

2024 7 12 Llandudno Pier kelly 로 검색해보았고, 해당 날짜에 폭풍 다라의 영향으로 [`Kelly's Ice Cream unit has completely gone.`](https://www.walesonline.co.uk/news/wales-news/storm-darragh-wrecks-pier-entire-30535745) 이라는 사실을 확인했다.  

:spoiler[osintuk{Kellys_Ice_Cream}]

# The Drone Footage
> 드론 영상이 촬영된 장소와 가장 가까운 마을 또는 정착지(settlement)의 이름을 찾아라 

가족들은 오와인이 남쪽으로 향했을 거라 짐작하며, 오와인이 여자친구를 만나러 갔을 때 정확한 위치 없이 왓츠앱으로 보낸 **해안가**의 영상 영상을 떠올렸다. (오와인은 드론 마니아)

![](./img/13/q3-1.png)
이미지 상으로 아래쪽에는 주차장으로 보이는 넓은 길이 보이고, 오른쪽 위에는 마을이 보인다. 

Google Maps를 켜서 위치를 확인해보자.  
여자친구는 South Wales에 거주한다. 영상의 Y자 모양의 도로가 흔하지 않을 것 같았고, 강의 하류 부분이 보이는 듯하여, 강이 있는 부분 위주로 찾아보았다. 

![](./img/13/q3-2.png)
리버 오그모어라는 강이 눈에 띈다. 
![](./img/13/q3-3.png)
조금 더 확대해보면 자동차가 늘어선 영상과 비슷한 도로가 보인다. 
![](./img/13/q3-4.png)
영상의 합류 도로 끝 건물은 공중 화장실이었다! 위치는 이곳이 맞는 것같다. 인근 마을의 이름은 Ogmore By Sea이다.

:spoiler[osintuk{Ogmore-By-Sea}]

# Static on the Line
> 오와인이 해당 음성 메시지를 보낼 당시 도착했던 기차역을 정확히 찾아내라

오와인의 친구는 사건 수사가 중단되기 직전에 받은 짧은 왓츠앱 음성 메시지를 받았다. 메시지 자체는 웨일스어로 되어있으며, "Dw i'n iawn, paid â phoeni. Bydda i'n cysylltu'n fuan" (괜찮아, 걱정하지 마. 곧 연락할게.)라고 남겼다. 기차에서 내리기 직전에 메시지를 보낸 

음성을 확인해보면 오와인의 말 뒤에 다른 말소리가 들린다. _크로쇼이 칸 디 카나로흐_ 라는 듯하다. 역에서 위치를 확인할 수 있는 멘트라면 '00에 온 것을 환영합니다' 라는 단어일 것 같아서 웨일스어로 환영합니다를 찾아보니 'Croeso'로 발음은 크로이소 라고 한다.  
그러면 칸 디 카나로흐가 역 이름이겠다. [역 리스트](https://en.wikipedia.org/wiki/List_of_railway_stations_in_Wales)에서 찾아본 결과 들었던 것과 비슷한 역은 Caerdydd Canolog, Wrecsam Canolog 두개로 보인다. '카나로흐'는 Canolog인 듯하고, 그럼 '칸 디'에 해당하는건 C발음으로 시작하는 Caerdydd일 가능성이 높겠다. 

:spoiler[osintuk{Caerdydd_Canolog}]

# [SIDE-QUEST] - The Vanished Mansion
> 1888년에 지어진 던레이븐 성(Dunraven Castle) 증축 부분의 1층 평면도를 찾아라. 북서쪽 날개의 침실과 드레스룸 바로 옆에 곡선형 돌출창이 있는 특별한 개인실이 있다. 평면도에 적힌 이 방의 이름은 무엇인가?

던레이븐 성은 20세기 중반에 폭파되여, 현재 담으로 둘러싸인 정원과 건물의 터(building's stone "footprint")밖에 남아있지 않다. 1888년 West and Slade의 건축가 Williams는 대규모 증축 계획을 담은 도면을 발표했다. 

`1888 ground floor plan for the Dunraven Castle additions` 로 찾아보니 [방이름이 적힌 도면](https://www.abebooks.co.uk/magazines-periodicals/1888-Dunraven-Castle-Glamorganshire-Messrs-Williams/32333190011/bd)이 나왔다. 
![](./img/13/q5-1.png)
북서쪽에 방이 3개가 보이긴 하는데, 흐려서 알아볼 수가 없다. 곡선형 돌출창이 있다고 했으니 맨 왼쪽의 방이겠다. 
![](./img/13/q5-2.png)
스케일링이 이렇게 밖에 안돼서 AI의 힘을 좀 빌렸다. own room이라고 한다.  

:spoiler[osintuk{own_room}]

# Digital Footprint
> 오와인의 X계정을 찾아 사용자 이름과 UID를 찾아라

오와인은 Cardiff에 있는 것으로 확인된 만큼, 그곳에서 무엇을 하고 있는지 확인해볼 필요가 있다. 그는 가족과 관련된 공식 소셜 미디어에서는 조용히 지냈지만, 인맥 유지를 위해 개인 계정을 사용했을 가능성이 있다. 

Owain Hughes로 찾아보니까 동명이인이 너무 많다... 개인정보를 뭔가 더 덧붙여야 할 것 같다. 2006년 5월 19일 출생과 을 거주지 Llandudno, North Wales를 써먹어야하나?  

Owain Hughes 06을 검색해보니 계정이 많이 나온다. 스크롤 하다 보면 초반에 받은 이미지와 비슷하게 생긴 프로필 사진이 하나 있다. 프로필에 들어가보면 위치가 Llandudno인 것을 확인할 수 있다. 이 계정이 맞는 것 같다. 
![](./img/13/q6-1.png)
![](./img/13/q6-2.png)

아이디는 owain_hughes06, UID는 2015498369553055744이다.  
UID는 [여기](https://tweethunter.io/twitter-id-converter)서 확인할 수 있다. 

:spoiler[osintuk{owain_hughes06_2015498369553055744}]

# The Name Behind the Screen
> 오와인의 여자친구 이름을 알아내라

X 게시물 검토중, Cardiff에 도착한 후 누구와 시간을 보내고 있는지 암시하는 단서를 찾았다. 
![](./img/13/q7-1.png)
게시글이 하나밖에 없는데다 여성의 이름으로 보이는 건 Emina 뿐이다.

:spoiler[osintuk{Emina}]

# [SIDE-QUEST] - What’s Occurrin’?
> 오와인의 프로필 자기소개에 사용된 참고자료의 출처를 파악하라

X 프로필 검토 중, 자기소개가 특정 언급이나 인용구 같다고 한다. `"and before you ask, no I don't!"` 을 검색해보니 
![](./img/13/q8-1.png)

영국 시트콤 Gavin & Stacey 에서 나오는 대사라고 한다. 

:spoiler[osintuk{Gavin_and_Stacey}]

# The Coded Twist
> Iestyn이 보낸 메세지를 해독하라

북웨일스에 있는 오와인과 가까운 친구로부터 메시지를 받았다. 친구는 오와인이 카디프를 떠난 후에도 간간히 연락을 주고받았지만, 다른 사람이 메세지를 볼까봐 걱정하는 듯 점점 모호한 내용으로 바뀌었다고 한다.  
오와인이 도망친 이유와 숨어 지내려는 이유를 설명해줄 수 있을 것이라고 우리에게 개인적으로 연락했다. 

```
4.6.1 / 12.14.2 / 16.53.3 / 19.14.1 / 21.3.3 / 32.2.1 / 7.7.3 / 14.9.1 / 19.20.6 / 26.4.1 / 34.6.4 / 50.1.1 / 40.29.3 / 29.1.2 / 39.24.6 / 44.19.4 / 28.19.1 / 41.1.2 / 50.35.4 / 55.35.1
``` 
이 암호의 내용이다. 

이런 형식이라면 책 페이지를 뜻할 것 같다는 생각이 들었는데, 문제에서는 책이 나온 적이 없다.  
초반에 주어진 한 번도 쓰이지 않은 사진으로 되돌아갔다. 
![](./img/13/q9-1.jpg)
책이 많은데 제목이 온전히 보이는 건 거을에 비친 책 하나다. 
![](./img/13/q9-2.png)
이미지를 좌우반전 시켜서 제목을 확인해보면 `<Y Gôil o 'Nunlle>` 처럼 보인다. 
Y Gôil o 'Nunlle pdf라고 검색하면 
![](./img/13/q9-3.png) 웹페이지를 못찾는다...
`https://hwb.gov.wales/`에서 Coeden을 검색해보면 책들을 확인할 수 있다. `Coeden Ddarllen Rhydychen: level 13 books (Welsh only)` 게시글에서 확인할 수 있었다. 

책은 해결했으니, 4.6.1 에서 각각 뭘 뜻하는 건지 알아내보도록 하자.  
제일 먼저 생각난 방식은 `페이지 번호.몇번째 줄.글자 위치` 였다. 
G e 까지 했는데 16페이지에 53번째 줄이라는게 존재할 수가 없다. 그러면 `페이지 번호.단어 위치.글자 위치` 일 수도 있겠다.  Falily abuse Me not iafe
```
F a l i l y a b u s e M e n o t i a f e
```
Falily_abuse_Me_not_iafe, Falily_abuse_me_not_iafe 다 쳐봤지만 풀리지 않았다. 웨일스어라서 안쳐주는건가 싶어서 영어로 변환하니까 문제가 풀리는 것을 확인할 수 있었다.  
뜻은 _가족 학대, 나는 안전하지 않다._ 라고 한다.  

:spoiler[osintuk{Family_abuse_Me_not_safe}]

# A Familiar Stop
> 오와인이 달리기 막바지에 잠시 멈췄던 장소 이름을 알아내라. 

오와인이 학대 당한다는 사실을 들은 이상, 윤리적으로 부모에게 오와인의 위치를 알려줄 수 없다. 수사를 중단한다면 다른 탐정을 고용하거나, 직접 찾아 나설지도 모른다. 때문에 전략을 바꿔 우리는 오와인을 먼저 찾아내기로 했다. 

오와인은 X 계정에 달리기 활동을 공유했다. 경로는 Cardiff Central과 through Bute Park이다. 경로의 마지막에 오와인은 특정 상점에 잠시 들른 듯하다.

X의 게시글에 있는 링크를 타고 들어가면 오와인이 달린 경로를 확인할 수 있다. 
![](./img/13/q10-1.png)
마지막에 들렸던 상점은 Tesco Express인 듯하다. 

:spoiler[osintuk{Tesco_Express}]

# Putting Together the Pieces
> 첨부된 찢어진 영수증을 복원하여 **결제에 사용된 카드 번호의 마지막 4자리**와 **클럽 카드 포인트 잔액** 정보를 추출하라

오와인은 Tesco에 들른 후 근처 버스 정류장에서 갑자기 달리기를 멈췄다. 추가 조사를 위해 우리는 해당 지역으로 이동하여 목격자들과 이야기를 나눴다. 한 목격자는 Tesco앞에서 젊은 커플이 말다툼하는 것을 봤다고 진술했다. 남성은 눈에 띄게 짜증이 나 보였으며, 버스 정류장 쪽으로 화를 내며 걸어가면서 손에 들고있던 종이를 찢었다. 

찢어진 영수증 조각을 맞춰보자. 누끼는 기본 이미지 프로그램으로 제거하고, ibis paint에서 맞췄다.
![](./img/13/q11-1.png)

결제에 사용된 카드 번호의 마지막 4자리는 0218, 클럽카드 포인트 잔액은 56이다. 

:spoiler[osintuk{0218_56}]

# The Gatekeepers
> 건물과 관련된 담당자의 이름과 면허 만료일을 확인하라

목격자는 여성을 혼자 두는 것이 불안해져 여성을 따라갔다. 입구 밖에서 열쇠를 찾느라 허둥대는 모습을  보고 괜찮은지 확인하기 위해 다가갔다. 여성은 괜찮다며 안으로 들어가고싶다고 중얼거렸고, 출입 카드 리더기에 열쇠를 대는 순간 목격자는 **열쇠고리에 701**이라는 숫자가 적힌 작은 플라스틱 태그가 달린 것을 보았다. 

아파트 번호는 확보했으나, 건물 담당자 연락처가 필요하다. 해당 건물은 Wood Street의 Black Sheep Coffee 맞은 편에 있다. 진행을 위해 이 건물을 담당하는 등록된 Managing Agent의 정보가 필요하다. 

Cadiff에서 Black Sheep Coffee를 찾아보면 두 곳이 나온다. Wood Street에 해당 건물이 존재한다고 했으므로 Southgate House가 맞을 것이다. 
![](./img/13/q12-1.png)
해당 건물이 여성이 들어갔던 건물이다. 
![](./img/13/q12-2.png)

![](./img/13/q12-3.png)
아파트 사이트 아래쪽의 Agent License를 확인해보면 아래와 같은 Licence를 확인할 수 있다.
![](./img/13/q12-4.png)

Agent이름은 **Urbanbubble**이고, 면허 만료일은 **12042028**이다. 

:::note
Managing Agent가 담당자로 하단의 Bethan Jones를 뜻하는 줄 알았는데, 이는 면허 발급 기관의 운영 매니저로 이 면허증을 승인/서명한 사람인 것이었다. 
:::

:spoiler[osintuk{Urbanbubble_Ltd-04122028}]

# Hidden in Plain Sight
> 지금까지 확보한 증거를 살펴보고 전화번호를 알 수 있는 단서 중 놓친 부분이 있는지 확인하라

관리 대행사는 사생활 보호 및 보안상의 이유를 들어 건물 내 세입자나 거주자에 대한 어떠한 정보도 제공하기를 거부했다. 아파트 초인종을 직접 눌러봤지만 응답이 없었다. 현재 Emina가 건물 안에 있는지, 사건 이후 해당 지역을 떠났는지 알 수 없다. 오와인의 행방이 여전히 묘연한 상황에서 그녀와 직접 연락하는 것이 중요하다.

초반에 주어진 이미지 중, 개와 함께 찍은 사진이 있었다. 개의 인식표에 숫자가 있었고, 오와인은 본가에서 개를 키우지 않았으므로, Emina의 개일 확률이 높다. **07700900726**이 새겨져 있었다. 

:spoiler[osintuk{07700900726}]

# The Quiet Place
> 이미지에 표시된 위치를 파악하고 오와인의 위치를 찾고 안부를 확인해라. 플래그는 동상의 모티브가 된 사람의 이름이다. 

Emina와 직접 연락이 닿았고 이야기를 나눴을 때, Tesco 앞에서 말다툼 후에는 오와인이 어디로 갔는지 모른다고 주장했다. 오와인은 곧바로 그 자리를 떠나 버스 정류장으로 향했고, 그 후 시야에서 사라져 행방을 알지 모른다고 한다. Emina는 오와인이 혼자 있고 싶어 했던 것이 처음이 아니며, 감정이 격해졌을 때 사람들로부터 멀리 떨어진 조용한 곳에서 마음을 정리하기 위해 특별히 가는 장소가 있다고 들었다. 이전에 사진을 받았으나 어디서 찍은 사진인지는 모른다고 한다. 

![](./img/13/q14-1.png)
아.. 뒷모습 어렵다  
일단 구글 렌즈에 던져주고 비슷한 동상을 찾는 도중 마주쳤다 이 녀석!!...
![](./img/13/q14-2.png)
`Former Barry Dock Office, Barry, Wales. Exterior Open daily. Free entry.` 라고 한다. 장소는 Former Barry Dock Office, Barry, Wales인가 보다.

![](./img/13/q14-3.png)
구글 지도에 검색해보면 이 위치가 나오고 조금만 위로 올리면 (또는 뒤에 statue를 추가해서 검색하면) 동상이 존재함과 이름을 확인할 수 있다.
![](./img/13/q14-4.png)
동상의 모티브가 된 사람의 이름은 David Davies이다. 

:spoiler[osintuk{David_Davies}]

---

# 후기
![](./img/13/all-solve.png)
OSINT라는 카테고리를 지난 대회로 처음 알게 되었다. 평소에 추리하는 것들을 좋아하는 편이라 풀면서 재미있었다. ~스토킹하는 기분이랄까~ 저..이미지로 장소 추리하는게 너무 어렵게? 느껴진다. 심심할 때 게임 하지 말고 오신트 문제 풀면 딱 좋을 것 같다.