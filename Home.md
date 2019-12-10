[강의 홈으로](https://github.com/dknife/dknife.github.io/wiki/Lecture_Homepage)

### 2019-2학기 동명대학교 게임공학과

[교육과정 개편을 위한 재학생 설문조사](https://forms.gle/aD5cQGXsF32sWtte6)

### 게임수학
--------------------------------

수업의 목표: 게임과 3차원 콘텐츠 제작에 필요한 수학적 지식을 이해한다.


[[성적확인|2018_GM_Scores]]

#### 강의 교재

게임프로그래머를 위한 수학과 OpenGL 프로그래밍 - 강영민 - GS인터비전

#### 수시고사 

##### 수시고사 1 (10월 16일) 

삼각형을 구성하는 세 개의 꼭지점 P0, P1, P2를 주면, P0가 변 P1, P2에 내린 수선의 발의 좌표를 구하라.

[정답](https://drive.google.com/file/d/1HhJur6bzpDOO2pu4ENAQQydtga9_YEmH/view?)

##### 수시고사 2 (10월 30일) 

중간 고사의 문제를 조금 바꾼 다음 문제를 풀어 보라. 

[문제지](https://github.com/dknife/2019_2_GameMath/blob/master/%EC%88%98%EC%8B%9C%EA%B3%A0%EC%82%AC2.pdf)

##### 도전과제 1 (10월 30일) 

다음 문제를 해결해 보라

[도전문제](https://drive.google.com/file/d/1uzdFJoM_LxTzg0vS3xt_sO5o2Eho9aUY/view?usp=sharing)

##### 수시고사 3 (11월 6일) 

다음 문제를 풀어 보라

[문제지](https://github.com/dknife/2019_2_GameMath/blob/master/%EC%88%98%EC%8B%9C%EA%B3%A0%EC%82%AC3.pdf)

##### 수시고사 4 (11월 13일) 

주어진 3x3 행렬의 역행렬을 구해 보라.

##### 수시고사 5 (12월 4일) 

주어진 2차원 좌표 (x,y)를 원점을 기준을 theta만큼 회전시켰을 때 놓이는 좌표 (x', y')를 얻을 수 있는 회전행렬을 유도해 보라.


#### 실습 환경

[Python](https://www.python.org/downloads/) download and install

[PyCharm IDE](https://www.jetbrains.com/pycharm/download/#section=windows) download and install

#### 숙제

숙제 1: 자신의 컴퓨터 (집이나 학습을 위해 사용할 수 있는 학교의 컴퓨터 등)에 파이썬과 파이참을 설치한 뒤, 직각 삼각형의 밑변과 높이 값에 따라 빗변의 값을 계산할 수 있는 프로그램을 작성해서 그 코드와 결과를 출력해 오라.

숙제 2: 현재 구현한 벡터 더하기와 빼기는 피연산 벡터 둘의 차원이 일치하지 않으면 연산을 수행하지 못 한다. 서로 다른 차원의 벡터가 들어오면 차원이 낮은 벡터는 높은 차원의 벡터가 추가로 가진 차원의 원소가 모두 0인 것으로 간주하고, 연산을 수행하도록 이를 고치라.
예를 들어 (1, 2, 3) + (1, 2) 는 (1, 2, 3) + (1, 2, 0) = (2, 3, 3)이 된다.

[해답](https://colab.research.google.com/drive/1WY6LDWFWphay5WljpBaV-mpNb9Bc1iCc#scrollTo=p9L8y2axzd6H)

#### 강의 노트

[강의 0](https://github.com/dknife/2019_2_GameMath/raw/master/LectureNotes/Lec1_Intro.pdf)

[강의노트](https://github.com/dknife/2019_2_GameMath/raw/master/LectureNotes/GameMathLectureNote_ALL.pdf)

학습 주제 1 - 소개

학습 주제 2 - 벡터의 이해와 벡터의 표현. 벡터의 크기 

학습 주제 3 - 벡터의 연산과 내적의 이해

학습 주제 4 - 행렬의 개념 이해

학습 주제 5 - Numpy를 이용한 벡터/행렬 다루기

학습 주제 6 - 행렬과 변환의 관계

학습 주제 7 - 동차좌표계

학습 주제 8 - 복소수와 공간

학습 주제 9 - 복소수 곱과 변환의 관계

학습 주제 10 - 사원수를 이용한 회전


#### 실습

##### 실습 10: 복소수의 이해

[Lab10-01 복소수 가시화](https://colab.research.google.com/drive/1S6RH6CZ-UVrtmbJwWRJSHKknLG7sAtsf)

[Lab10-02 복소수를 이용한 회전](https://colab.research.google.com/drive/1bUSZZtbEO7yMP8MbuMRUYCaYUvuvXqkC)

##### 실습 9: 동차좌표계에서의 변환

[Lab09-01 동차좌표 가시화](https://colab.research.google.com/drive/1kTFO2E5jH-B1OaNNZ80vuCfhP3Cdwf5a)

[Lab09-02 동차좌표 변환 행렬 가시화](https://colab.research.google.com/drive/171oYKfI7lDpxUN2zxbq5X3rlzz5dJDsz)

[Lab09-03 복잡한 행렬들](https://colab.research.google.com/drive/1fzd6Cky03gHMz0K4KoX-D6FnmqhY7i_O)

##### 실습 8: 행렬과 변환

[Lab08-01 3차원 행렬을 가시화하기](https://colab.research.google.com/drive/1lYt2No6fpMKNbtWkpeyjCfhIln4e9yOa)

[Lab08-02 회전행렬 만들기](https://colab.research.google.com/drive/13gH12rzvqBRzkTYghaXFt9wUrO2HqFjT)

##### 실습 7: Numpy로 벡터와 행렬 이해하기

[Lab07-02 행렬의 시각적 이해 1](https://colab.research.google.com/drive/1kLOw4SP8U7iOCet7N3ErEK_uylDz2KU5#scrollTo=EPhzY8RyewEw)

[Lab07-01 Numpy로 벡터와 행렬 이해하기](https://colab.research.google.com/drive/1cxLnb2_82dbda55dP3VHyqrNAPPmMUN6#scrollTo=_yEtjmio4rBX)

##### 실습 6: Numpy 활용하기

[Lab06-1 Numpy를 활용하기](https://colab.research.google.com/drive/13QHcELPfKVFwMraFav3z3QHJVbz4ps_X?pli=1&authuser=1#scrollTo=PBjpH7erbOSG)

##### 실습 5: 벡터 내적과 외적

[Lab05-1 벡터 내적과 외적](https://colab.research.google.com/drive/1PsDJRS1NObYg6Z9cckKeor-EH3L8veG4#scrollTo=xvWstgoXO2yG)

##### 실습 4: 다양한 벡터 연산

[Lab04-3 벡터 내적을 이용한 투영 벡터 구하기](https://colab.research.google.com/drive/1PsDJRS1NObYg6Z9cckKeor-EH3L8veG4#scrollTo=xvWstgoXO2yG)

[Lab04-2 벡터 내적](https://colab.research.google.com/drive/1XH7vVti6YdQPM-k4ch4o1MODkZ784Zaf#scrollTo=gYYMvgHnBQPa)

[Lab04-1 벡터 연산 - 더하기, 빼기, 스칼라 곱하기](https://colab.research.google.com/drive/1vJbsYaXgk4Ds2yQ9lBlX3F-dLQLRhtW1)


##### 실습 3: 벡터 연산

[Lab03-5 벡터 덧셈과 뺄셈 - 모든 차원 처리](https://colab.research.google.com/drive/1C5e4uqhhjzKnJmqBMTx23IhzNIB2Qj1e#scrollTo=R_lDSJqPM_TZ)

[Lab03-4 벡터 덧셈 - 3차원만 처리하는 버전](https://colab.research.google.com/drive/1e3dTRBt5tcqjaP4Q10Kviam-WRLm0Gqz)

[Lab03-3 벡터의 길이를 구하기와 정규화](https://colab.research.google.com/drive/1ZOAfLQToX-jCtD2MYk9zU_Ze_vK0MspP#scrollTo=HaaUraTN_cck)

[Lab03-2 벡터의 길이를 구하는 함수 만들어 보기](https://colab.research.google.com/drive/1JYR2gVs9nwngklPuIPhrDUT0IhUVylA6#scrollTo=wUKvKPvO1yYD)

[Lab03-1 간단한 함수 만들어 보기](https://drive.google.com/drive/folders/1BUN5zh186DW-HtQbpGmceYQdm7180G6N)


##### 실습 2: 벡터 다루기

[Lab02-1 간단한 벡터 길이 구하기](https://colab.research.google.com/drive/16ad9xgkK_mQS_Zjn-5eR44ijrMOfqZIP#scrollTo=tKJsdqpOL6Vm)

##### 실습 1: Python의 이해

[Lab01-3 반복문](https://colab.research.google.com/drive/1OdAo6ECERiwy-JEV7MPEFyGtQVp1AUs4#scrollTo=fOzPKmkODwP9)

[Lab01-2 조건 분기 if문](https://colab.research.google.com/drive/1PBzvsc2opIFUoom_ODbEcTO69mvChrS6#scrollTo=wSlt-MsF981J)

[Lab01-1 변수와 연산](https://colab.research.google.com/drive/1Mp2pIWgPn9You3vApiHx7kY0BnhP2ibR#scrollTo=1AnFPLyr7s0M)

[구글 Colab - colab.research.google.com](https://colab.research.google.com)










