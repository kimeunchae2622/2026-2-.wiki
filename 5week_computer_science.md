## 1-1. 알고리즘이란 무엇인가

(1)알고리즘의 정의  
-문제 해결을 위한 유한하고 명확한 절차

(2)기본 흐름  
-입력(데이터, 문제에 필요한 정보)->처리 단계(절차, 입력을 바탕으로 단계를 거처 해결)->출력(결과, 문제 해결의 결과물)

(3)길 찾기 사례  
-출발지, 목적지(입력)->경로 계산(처리 단계)->추천 경로(출력)

(4)오해 바로잡기  
-알고리즘은 프로그램이다(X)  
->알고리즘은 문제 해결을 위한 절차이고, 프로그램은 그 절차를 코드로 구현한 것임

(5)확인 질문  
-자판기 구매를 입력, 처리, 출력으로 나누어 보세요.  
->입력(돈을 넣고 음료 선택)->처리(금액 확인, 잔돈 계산)->출력(선택한 음료와 잔돈 배출)

## 1-2. 좋은 알고리즘의 조건

(1)다섯 조건  
-명확성(모든 단계가 명확하고 모호함이 없어야한다.)  
-유한성(유한한 수의 단계 후에 반드시 종료되어야 한다.)  
-정확성(각 단계가 정확하게 수행되어 올바른 결과를 만들어야 한다.)  
-일반성(다양한 입력에 대해 적용 가능해야 한다.)  
-효율성(시간과 자원을 효과적으로 사용해야 한다.)

(2)모호한 지시와 명확한 지시  
-적당히 가열(X)->모호해서 사람마다 다르게 해석될 수 있다.  
-중불 3분(O)->명확해서 누구나 같이 수행할 수 있다.

(3)종료 확인  

<img width="197" height="120" alt="1-2종료확인" src="https://github.com/user-attachments/assets/d7c4b230-2252-4e77-b7f4-b502658b0be4" />

(4)오해 바로잡기  
-결과만 맞으면 충분하다.(X)  
-시간, 자원, 예외도 확인해야한다.(O)  
->좋은 알고리즘은 정확한 결과뿐 아니라 시간, 자원 사용량, 예외 상황까지 고려해야 한다.

(5)확인 질문  
-학교 가는 절차를 다섯 조건으로 평가해 보세요.  
->등교 절차: 집 출발->차로 이동->학교 도착->교실 도착->수업 준비/ 명확성- 출발 시간과 이동 경로가 명확한가?(출발 시간과 이동경로를 미리 정한다.), 유한성-수업 전까지 모든 절차를 끝낼 수 있는가?(교통상황을 고려해 여유 있게 출발한다.), 정확성-정해진 강의실에 제시간에 도착하는가?(시간표와 강의실 위치를 미리 확인한다.), 일반성(교통체증이나 날씨가 달라져도 적용할 수 있는가?(실시간 교통상황을 확인하고 출발 시간과 경로를 조정한다.), 효율성-가장 적절한 시간과 비용으로 등교하는가?(이동 시간, 교통비, 혼잡도를 비교해 경로를 선택한다.)  
-등교 절차는 출발 시간과 경로를 명확히 정하고, 교통 상황과 예외를 고려해 정확하고 효율적으로 수업에 도착하도록 설계해야한다.

## 1-3. 입력 처리 출력으로 문제 보기

(1)입력  
-데이터(숫자, 문자, 논리값 등)  
-형식(정수, 실수, 문자열, 날짜 등)  
-범위(최솟값, 최댓값, 제약 조건 등)  
-입력은 문제의 출발점

(2)처리  
-계산->비교->조건->반복  
-계산(수식, 연산 수행)  
-비교(크기, 같음 등 비교 수행)  
-조건(참/거짓 판단, 분기 결정)  
-(반복 실행, 누적, 카운트 등)  
-문제를 해결하기 위한 논리적 단계들

(3)출력  
-결과 값(계산된 최종 값 또는 데이터)  
-표시 형식(표, 목록, 그래프, 텍스트 등)  
-오류 메시지(잘못된 입력, 예외, 경고 등 안내)  
-명확하고 이해하기 쉬운 출력 제공

(4)학점 계산기 사례  

<img width="190" height="133" alt="1-3학점계산기" src="https://github.com/user-attachments/assets/a1a15215-c54c-4c11-8a6c-208e58850df4" />

(5)확인 질문  
-택시 요금 계산기의 입력, 처리, 출력, 예외는?  
->입력(운행 정보)->처리(요금 계산)->출력(최종 요금 안내)->예외(잘못된 입력, 오류 처리)

## 1-4. 순서도로 알고리즘 표현하기

(1)기본 도형  

<img width="192" height="109" alt="1-4기본도형" src="https://github.com/user-attachments/assets/53bcbc9a-3959-43dd-a972-46c7a5b7d86a" />

(2)화살표  

<img width="188" height="104" alt="1-4화살표" src="https://github.com/user-attachments/assets/490976bd-64c1-4f0c-9201-6db36bdba018" />

(3)로그인 순서도  

<img width="192" height="115" alt="1-4로그인순서도" src="https://github.com/user-attachments/assets/1bef5520-aefc-4cfb-8448-36d4d9680bce" />

(4)점검 기준  
-모든 경로 연결  
-참, 거짓 표시  
-종료 존재

(5)확인 질문  
-20세 이상 판정 순서도를 그려 보세요.  

<img width="1366" height="1346" alt="1-4확인질문" src="https://github.com/user-attachments/assets/582ed5b5-2a11-480f-8139-41134c17ac29" />

## 1-5. 의사코드로 알고리즘 표현하기

(1)의사코드  
-자연어+프로그래밍 구조->문법보다 논리

(2)작성 규칙  
-한 줄 한 동작  
-들여쓰기  
-의미 있는 변수  
-일관된 표현

(3)큰 수 찾기  

<img width="169" height="110" alt="1-5큰수찾기" src="https://github.com/user-attachments/assets/c2b3a615-b615-4488-aaee-6c1aa41d5edc" />

(4)오해 바로잡기  
-의사코드는 아무렇게나 쓴 설명문이다(X)  
-구현 가능한 구체적 절차이다(O)  
->의사코드는 입력, 처리, 조건, 출력 등을 명확하게 표현한 절차이다.

(5)확인 질문  
-짝수, 홀수 판정 의사코드를 작성해 보세요.  
->

```
시작
    정수 N을 입력받는다.

    만약 N을 2로 나눈 나머지가 0이면
        "짝수"를 출력한다.
    그렇지 않으면
        "홀수"를 출력한다.
종료
```

<html>
<body>
<!--StartFragment--><html><head></head><body><h2><span>2-1. 순차 구조</span></h2><p><span>(1)순차 구조</span><br><span><img width="193" height="115" alt="2-1순차구조" src="https://github.com/user-attachments/assets/880cc357-51ff-4477-a107-6ed2c07ffaeb" /></span></p><p><span>(2)의존 관계</span><br><span>-입력-&gt;계산-&gt;출력</span><br><span>-순서 변경 시 결과 변경</span></p><p><span>(3)커피 주문 사례</span><br><span>-메뉴 선택-&gt;수량-&gt;금액-&gt;결제-&gt;영수증</span></p><p><span>(4)넓이 계산</span><br><span>-1)가로 입력-&gt;2)세로 입력-&gt;3)넓이=가로*세로-&gt;4)출력</span></p><p><span>(5)확인 질문</span><br><span>-직사각형 넓이 절차를 배열해 보세요.</span><br><span>-&gt;</span></p><pre><code><span>시작
    가로 길이를 입력받는다.
    세로 길이를 입력받는다.
    넓이 = 가로 × 세로
    넓이를 출력한다.
종료</span></code></pre><p><strong><span>한 줄 정리:</span></strong></p><blockquote><p><span>가로·세로 입력 → 넓이 계산 → 결과 출력</span></p></blockquote><h2><span>2-2. 선택 구조</span></h2><p><span>(1)참과 거짓</span><br><span>-조건(마름모)이 주어지면 참과 거짓을 구별해서 실행됨.</span></p><p><span>(2)세 가지 선택</span><br><span>-단일 선택(한 가지 경로만 선택)</span><br><span>-양자택일(두 가지 중 하나 선택)</span><br><span>-다중 선택(여러 가지 중 하나 선택)</span></p><p><span>(3)회원 할인</span><br><span>-회원인가?</span><br><span>-&gt;참-&gt;할인</span><br><span>-&gt;거짓-&gt;정상 가격</span></p><p><span>(4)경계값 주의</span><br><span><img width="195" height="125" alt="2-2경계값주의" src="https://github.com/user-attachments/assets/73e3610f-7554-4a7a-a677-260e027cb17d" /></span></p><p><span>(5)확인 질문</span><br><span>-점수별 A, B, C 조건을 작성해 보세요.</span><br><span>-&gt;</span></p>
등급 | 조건 (점수 범위)
-- | --
A | 90점 이상 (90~100점)
B | 80점 이상 90점 미만 (80~89점)
C | 80점 미만 (0~79점)

<pre><code><span>시작
    점수를 입력받는다.

    만약 점수 &gt;= 90이면
        "A"를 출력한다.
    그렇지 않고 점수 &gt;= 80이면
        "B"를 출력한다.
    그렇지 않으면
        "C"를 출력한다.
종료</span></code></pre><h2><span>2-3. 반복 구조</span></h2><p><span>(1)횟수 반복</span><br><span>-정해진 횟수만큼 반복</span><br><span>-ex) 30명의 명단 춘력하기, 1번부터 30번까지 한 번씩 실행</span></p><p><span>(2)조건 반복</span><br><span>-조건이 참인 동안 반복</span><br><span>-ex) 비밀번호 입력(최대 3회 시도)</span></p><p><span>(3)반복문을 구성하는 네 가지 필수 요소</span><br><span>-초기값(반복을 시작하기 전에 처음 값을 설정)</span><br><span>-반복 조건(반복을 계속할지 결정하는 조건)</span><br><span>-실행 내용(반복할 때마다 수행할 작업/명령)</span><br><span>-상태 변화(조건이 언젠가 거짓이 되도록 값을 변화시킴)</span></p><p><span>(4)오류 주의</span><br><span>-무한 반복(조건이 항상 참이면 멈추지 않음)-&gt;프로그램이 멈추거나 시스템이 불안정해질 수 있음</span><br><span>-한 번 덜/더 실행(조건이나 상태 변화가 잘못되면 실행 횟수가 틀려짐)</span></p><p><span>(5)확인 질문</span><br><span>-1부터 10까지 합의 반복 요소를 정해보세요.</span><br><span>-&gt;초기값: 합계=0, 숫자=1/ 반복 조건: 숫자가 10이하일 때까지 반복/ 실행 내용: 합계= 합계+숫자/ 상태 변화: 숫자를 1씩 증가</span></p><h2><span>2-4. 변수와 상태 변화</span></h2><p><span>(1)변수</span><br><span>-이름을 붙인 저장 공간</span></p><p><span>(2)대입</span><br><span>-합계 = 합계 + 가격</span></p><p><span>(3)장바구니 사례</span><br><span><img width="194" height="121" alt="2-4장바구니" src="https://github.com/user-attachments/assets/b9424426-94f4-4579-bb01-12cb21326926" /></span></p><p><span>(4)주의사항</span><br><span>-초기화 필요(계산을 시작하기 전에 변수 값을 0으로 설정해야 정확함)</span><br><span>-변수 이름≠값(변수 이름은 기억 장소의 이름, 값은 그 장소에 저장된 데이터)</span></p><p><span>(5)확인질문</span><br><span>-3000원 상품 두 개에서 합계 변화를 적어보세요.</span><br><span>-&gt;초기 값: 합계=0, 상품 1개 추가-&gt;0+3000=3000원, 상품 2개 추가-&gt; 3000+3000=6000원</span></p><h2><span>2-5. 알고리즘 실행 추적</span></h2><p><span>(1)추적표</span><br><span>-단계(실행순서)</span><br><span>-명령(수행할 작업)</span><br><span>-조건(참/거짓 판단)</span><br><span>-변수 값(변수의 현재 값)</span><br><span>-출력(화면에 출력되는 값)</span></p><p><span>(2)1부터 3까지 합</span><br><span><img width="220" height="113" alt="2-5(3)" src="https://github.com/user-attachments/assets/868f01f8-4d13-4cda-bac1-5d9b209054fd" /></span></p><p><span>(3)시험 입력</span><br><span>-정상값(일반적인 입력, 올바른 결과가 나오는지 확인)</span><br><span>-경계값(경계에 있는 입력, 경계에서 문제가 없는지 확인)</span><br><span>-예외값(잘못된 입력, 예외 처리 또는 안전성 확인)</span></p><p><span>(4)오해 바로잡기</span><br><span>-예시 하나 성공=항상 정확하다(X)</span><br><span>-&gt;알고리즘의 정확성을 확인하려면 다양한 입력값과 예외 상황을 검증해야함.</span></p><p><span>(5)확인 질문</span><br><span>-반복 알고리즘의 변수 변화를 표로 적어보세요.</span><br><span><img width="1379" height="1208" alt="2-5확인질문" src="https://github.com/user-attachments/assets/ca395cba-3865-4e89-83e6-0d23d9fcda13" /></span></p></body></html><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body><h2><span>3-1. 문제 분해와 패턴 찾기</span></h2><p><span>(1)문제 분해</span><br><span>-큰 목표-&gt;해결 가능한 하위 문제</span></p><p><span>(2)온라인 주문 사례</span><br><span>-상품 찾기-&gt;장바구니-&gt;결제-&gt;배송확인</span></p><p><span>(3)패턴 찾기</span><br><span>-반복되는 입력, 처리, 출력 재사용</span><br><span>-입력-&gt;처리-&gt;출력 =&gt;이 패턴을 다른 문제에도 재사용</span></p><p><span>(4)주의사항</span><br><span>-문제를 무조건 작게 나누면 좋다(X)</span><br><span>-하위 문제의 경계와 연결 관계를 명확히 해야 한다(O)</span><br><span>-&gt;문제를 나눌 때는 각 하위 문제의 역할고 연결 관계를 명확히 해야한다.</span></p><p><span>(5)확인 질문</span><br><span>-학교 축제를 네 가지 하위 문제로 나누어 보세요.</span><br><span>-&gt;프로그램 기획, 예산 관리, 안전 관리, 홍보 활동</span></p><h2><span>3-2. 추상화와 모델링</span></h2><p><span>(1)추상화</span><br><span>-목적에 중요한 특징 선택</span><br><span>-불필요한 세부 숨김</span></p><p><span>(2)모델링 순서</span><br><span>-목적-&gt;변수 선택-&gt;관계-&gt;가정-&gt;검증</span></p><p><span>(3)지하철 노선도</span><br><span><img width="212" height="139" alt="3-2지하철" src="https://github.com/user-attachments/assets/bdf7b499-bb0b-4de9-9e6e-74763baa3dc4" /></span></p><p><span>(4)오해 바로잡기</span><br><span>-추상화는 대충 생략한다(X)</span><br><span>-목적에 따른 선택을 해야한다(O)</span><br><span>-&gt;추상화는 불필요한 세부 사항을 제외하고, 문제 해결에 필요한 핵심 정보만 남기는 것이다.</span></p><p><span>(5)확인 질문</span><br><span>-처음 방문한 학생용 학교 지도에 남길 정보는?</span><br><span>-&gt;처음 방문한 학생이 목적지를 쉽게 찾을 수 있도록 주요 건물의 위치, 이동 경로, 시설 용도만 표시함. 생략할 것은 자연환경, 건물 디자인 등</span></p><h2><span>3-3. 탐색 알고리즘</span></h2><p><span>(1)순차 탐색</span><br><span>-처음부터 하나씩</span><br><span>-정렬되지 않은 목록에서도 동작</span><br><span>-앞에서부터 차례대로 비교하여 찾음</span></p><p><span>(2)이진 탐색</span><br><span>-정렬된 목록의 가운데 비교-&gt;범위 절반</span><br><span>-반드시 정렬된 목록에서만 동작</span><br><span>-매 계단마다 탐색 범위를 절반으로 줄여 빠르게 찾음</span></p><p><span>(3)비교 사례</span><br><span><img width="185" height="127" alt="3-3비교사례" src="https://github.com/user-attachments/assets/aedb7c14-8372-4068-b7aa-9af9a860eb8c" /></span></p><p><span>(4)선택 기준</span><br><span>-정렬 여부(정렬되어 있으면 이진 탐색, 정렬되어 있지 않으면 순차 탐색)</span><br><span>-목록 크기(목록이 클수록 이진 탐색의 효과가 크게 증가)</span><br><span>-정렬 준비 비용(정렬이 되어 있지 않다면 정렬 비용(시간/공간)을 고려해야함)</span></p><p><span>(5)확인 질문</span><br><span>-1~100에서 73을 찾는 범위 변화를 말해 보세요.</span><br><span>-&gt;</span></p><ol start="1"><li><p><strong><span>1~100</span></strong><span> → 가운데 값 50 → 오른쪽 탐색</span></p></li><li><p><strong><span>51~100</span></strong><span> → 가운데 값 75 → 왼쪽 탐색</span></p></li><li><p><strong><span>51~74</span></strong><span> → 가운데 값 62 → 오른쪽 탐색</span></p></li><li><p><strong><span>63~74</span></strong><span> → 가운데 값 68 → 오른쪽 탐색</span></p></li><li><p><strong><span>69~74</span></strong><span> → 가운데 값 71 → 오른쪽 탐색</span></p></li><li><p><strong><span>73~74</span></strong><span> → 가운데 값 73 → 찾기 성공</span></p></li></ol><p><strong><span>한 줄 정리:</span></strong></p><blockquote><p><span>이진 탐색은 정렬된 데이터에서 가운데 값을 비교하여 탐색 범위를 절반씩 줄이며 원하는 값을 찾는다.</span></p></blockquote><h2><span>3-4. 정렬 알고리즘과 비교</span></h2><p><span>(1)정렬 기준</span><br><span><img width="227" height="109" alt="3-4정렬기준" src="https://github.com/user-attachments/assets/0d239050-0b04-4416-aae2-609a80d79451" /></span></p><p><span>(2)선택 정렬</span><br><span><img width="194" height="119" alt="3-4선택정렬" src="https://github.com/user-attachments/assets/20d8efda-2d36-4d8b-a2fe-78bd1e1d0e6f" /></span></p><p><span>(3)버블 정렬</span><br><span><img width="173" height="128" alt="3-4버블정렬" src="https://github.com/user-attachments/assets/9cf58454-b9c4-4c78-9044-1bf874aed3a8" /></span></p><p><span>(4)주의사항</span><br><span>-동점 처리(같은 값의 순서를 유지할지 여부를 정의해야함(안정 정렬 여부))</span><br><span>-한글, 대문자 규칙(문자 정렬 시 비교 규칙을 명확히 해야함(ex: 유니코드 순, 대소문자 구분 여부))</span><br><span>-기준 명확히(정렬 기준(키)과 방향을 코드와 문서에 정확히 기록해야함)</span></p><p><span>(5)확인 질문</span></p><ul><li><p><span>5, 2, 4, 1을 선택 정렬로 단계별 저일해 보세요.</span><br><span>-&gt;</span></p></li><li><p><strong><span>초기:</span></strong><span> 5, 2, 4, 1</span></p></li><li><p><strong><span>1단계:</span></strong><span> 1, 2, 4, 5 → 최솟값 1을 선택하여 5와 교환</span></p></li><li><p><strong><span>2단계:</span></strong><span> 1, 2, 4, 5 → 남은 값 중 최솟값 2는 이미 제자리</span></p></li><li><p><strong><span>3단계(완료):</span></strong><span> 1, 2, 4, 5 → 남은 값 중 최솟값 4도 이미 제자리</span></p></li></ul><p><strong><span>한 줄 정리:</span></strong></p><blockquote><p><span>선택 정렬은 남은 값 중 최솟값을 선택해 앞쪽에 배치하는 과정을 반복한다.</span></p></blockquote><h2><span>3-5. 알고리즘의 효율과 검증</span></h2><p><span>(1)평가 기준</span><br><span>-정확성</span><br><span>-실행 시간</span><br><span>-메모리</span><br><span>-이해, 유지보수</span><br><span>-예외 처리</span></p><p><span>(2)입력 크기</span><br><span><img width="230" height="125" alt="3-5입력크기" src="https://github.com/user-attachments/assets/1d450757-f3d2-4fa8-bf73-58afcc51547c" /></span></p><p><span>(3)탐색 비교</span><br><span><img width="202" height="102" alt="3-5탐색비교" src="https://github.com/user-attachments/assets/374d6098-da7e-40b2-890c-5d9f96a73959" /></span><br><span>-이진 탐색은 데이터가 정렬되어 있어야함.</span></p><p><span>(4)검증 과정</span><br><span>-테스트 입력-&gt;기대 결과-&gt;실제 결과-&gt;원인 수정-&gt;재시험</span></p><p><span>(5)확인 질문</span><br><span>-제출자 검색의 두 방법을 시간, 준비 비용으로 비교해 보세요.</span><br><span>-&gt;</span></p>
비교 기준 | 순차 탐색 | 이진 탐색
-- | -- | --
시간 복잡도 | O(n) | O(log n)
준비 비용 | 정렬 불필요 | 정렬 필요
전체 비용 | 검색 시간만 고려 | 정렬 시간 + 검색 시간

<ul><li><p><strong><span>순차 탐색</span></strong></p><ul><li><p><span>정렬 없이 바로 검색 가능</span></p></li><li><p><span>소량의 데이터나 일회성 검색에 적합</span></p></li></ul></li><li><p><strong><span>이진 탐색</span></strong></p><ul><li><p><span>정렬된 데이터에서 빠르게 검색 가능</span></p></li><li><p><span>반복 검색이나 대량의 데이터 검색에 적합</span></p></li></ul></li></ul><p><strong><span>한 줄 정리:</span></strong></p><blockquote><p><span>한 번 검색한다면 순차 탐색이 유리할 수 있고, 여러 번 검색한다면 정렬 후 이진 탐색이 유리할 수 있다.</span></p></blockquote></body></html><!--EndFragment-->
</body>
</html>
