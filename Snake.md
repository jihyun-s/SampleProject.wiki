* 게임 개요\
백준 3190번 뱀 문제를 발전시켜 만든 MFC 게임\
[뱀 https://www.acmicpc.net/problem/3190](https://www.acmicpc.net/problem/3190)

***

* 게임 상세 설명
1. 규칙\
뱀이 나와서 기어다니는데, 뱀이 이리저리 기어다니다가 벽 또는 자기자신의 몸과 부딪히면 게임이 끝난다. 게임이 시작할 때 뱀은 맨위맨좌측(0,0) 에 위치하고 뱀의 길이는 1이다. 뱀은 처음에 오른쪽을 향한다. 뱀은 매 초마다 이동을 하는데 다음과 같은 규칙을 따른다.\
만약 이동한 칸에 빨간사과가 있다면 먼저 뱀은 몸길이를 늘려 머리를 다음칸에 위치시킨다. ( 즉, 몸길이가 늘어난다. )\
만약 이동한 칸에 초록사과가 있다면, 그 칸에 있던 사과가 없어지고 몸길이를 줄여서 꼬리가 위치한 칸을 비워준다.( 즉, 몸길이가 줄어든다. ) 방향은 동서남북으로 이동 가능하다.

2. 점수 계산법\
사과(빨간) 1개 = 30점\
사과(초록) 1개 = 50점\
한 칸 이동 시마다 = 5점

***

* UML [(UML.pptx)](https://github.com/jihyun-s/SampleProject/blob/master/%EC%B0%B8%EA%B3%A0%EB%AC%B8%EC%84%9C/%EB%B1%80_UML_20170626.pptx)
\
이미지>오른쪽버튼>새 탭에서 이미지 열기 선택\
[5차 UML]
![5차 UML](https://github.com/jihyun-s/SampleProject/blob/master/%EC%B0%B8%EA%B3%A0%EB%AC%B8%EC%84%9C/5%EC%B0%A8uml.png)

***

[4차 UML]
![4차 UML](https://github.com/jihyun-s/SampleProject/blob/master/%EC%B0%B8%EA%B3%A0%EB%AC%B8%EC%84%9C/4%EC%B0%A8uml.png)

***

[3차 UML]
![3차 UML](https://github.com/jihyun-s/SampleProject/blob/master/%EC%B0%B8%EA%B3%A0%EB%AC%B8%EC%84%9C/3%EC%B0%A8uml.png)

***

[2차 UML]
![2차 UML](https://github.com/jihyun-s/SampleProject/blob/master/%EC%B0%B8%EA%B3%A0%EB%AC%B8%EC%84%9C/2%EC%B0%A8uml.png)

***

[1차 UML]
![1차 UML](https://github.com/jihyun-s/SampleProject/blob/master/%EC%B0%B8%EA%B3%A0%EB%AC%B8%EC%84%9C/1%EC%B0%A8uml.png)