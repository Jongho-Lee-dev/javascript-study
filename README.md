
                       JavaScript Study 노트 정리 & 가이드


자바스크립트(JavaScript) 기초부터 이벤트 처리, DOM 조작, 비동기 통신(AJAX),
브라우저 저장소 및 인터랙티브 UI 구현까지 핵심 개념을 대폭 보완하여 일목요연하게 정리한 요약본이다.

-------------------------------------------------------------------------------
1강. document.getElementById('id이름')
-------------------------------------------------------------------------------
- 개념: HTML 문서에서 특정 id를 가진 요소를 선택하여 내용, 스타일, 속성을 변경한다.
- 주요 활용 예시:
```javascript
  // 텍스트/HTML 내용 변경
  document.getElementById('title').innerText = '안녕하세요!';
  document.getElementById('title').innerHTML = '<span>반갑습니다!</span>';

  // CSS 스타일 변경
  document.getElementById('title').style.color = 'blue';

  // 속성(src 등) 변경
  document.getElementById('image').src = 'profile.jpg';
```

-------------------------------------------------------------------------------
2강. onClick 속성 및 클래스를 활용한 스타일 변경
-------------------------------------------------------------------------------
- 인라인 이벤트 (onclick): HTML 태그에 직접 onclick 속성을 작성하여 JS 코드를 실행할 수 있다.
```javascript
  <button onclick="document.getElementById('alert').style.display = 'block';">열기</button>
```
- 클래스 변경을 통한 CSS 적용 (권장):
  JS에서 직접 스타일을 수정하기보다, CSS 클래스를 미리 정의해 두고 JS로 클래스를 토글/추가하는 것이 유지보수에 유리하다.


-------------------------------------------------------------------------------
3강. 함수(Function)를 활용한 코드 재사용
-------------------------------------------------------------------------------
- 개념: 자주 반복되는 코드 블록을 하나로 묶어 재사용 가능하게 만드는 문법이다.
- 구조:
```javascript
  function 함수명() {
    // 실행할 코드 작성
    document.getElementById('alert').style.display = 'block';
  }

  // 함수 호출
  함수명();
```

-------------------------------------------------------------------------------
4강. 함수의 파라미터(Parameter / 매개변수)
-------------------------------------------------------------------------------
- 개념: 함수 실행 시 외부에서 값을 전달받아 상황에 따라 유연하게 동작하도록 만든다.
- 활용 예시:
```javascript
  function showAlert(msg) {
    document.getElementById('alert').innerText = msg;
    document.getElementById('alert').style.display = 'block';
  }

  showAlert('아이디를 입력하세요.');
  showAlert('비밀번호를 입력하세요.');
```

-------------------------------------------------------------------------------
5강. getElementsByClassName 및 addEventListener
-------------------------------------------------------------------------------
- document.getElementsByClassName('클래스명')[인덱스]
  클래스명은 중복될 수 있으므로 HTMLCollection(유사 배열) 형태로 반환된다.
  따라서 몇 번째 요소인지 반드시 인덱스 [0], [1] 등을 지정해야 한다.
```javascript
  document.getElementsByClassName('title')[0].innerText = '첫 번째 제목';
```
- addEventListener('이벤트', 콜백함수)
  HTML과 JS 코드를 분리할 수 있는 정석적인 이벤트 등록 방식이다.
  한 요소에 여러 개의 이벤트를 중복 등록할 수 있다.
```javascript
  document.getElementById('btn').addEventListener('click', function() {
    console.log('버튼이 클릭되었습니다.');
  });
```
-------------------------------------------------------------------------------
6강. Bootstrap / classList / querySelector
-------------------------------------------------------------------------------
- Bootstrap 사용법: CDN 링크를 `<head>`에 추가하면 미리 디자인된 버튼, 모달, 네비바 등을 쉽게 활용할 수 있다.

- .classList 주요 메서드:
```javascript
  const target = document.querySelector('.box');

  target.classList.add('active');     // 클래스 추가
  target.classList.remove('active');  // 클래스 제거
  target.classList.toggle('active');  // 클래스 없으면 추가, 있으면 제거
  target.classList.contains('active'); // 클래스 존재 여부 확인 (true/false)
```

- querySelector & querySelectorAll:
  CSS 선택자 방식을 사용해 요소를 선택한다.
  querySelector(): 조건에 맞는 첫 번째 요소 1개만 반환.
  querySelectorAll(): 조건에 맞는 모든 요소를 NodeList로 반환.
```javascript
  document.querySelector('.menu-item').style.color = 'red'; // 첫 번째 요소만
  document.querySelectorAll('.menu-item')[1].style.color = 'blue'; // 두 번째 요소
```

-------------------------------------------------------------------------------
7강. jQuery 기초
-------------------------------------------------------------------------------
- $() 선택자: querySelector / getElementById 등을 간결하게 줄여 쓴 단축어이다.
  * 주의: jQuery 라이브러리 스크립트 태그가 작성된 JS 코드보다 위에 먼저 선언되어 있어야 정상 작동한다.

- $().on('event', function): addEventListener의 jQuery 축약 표현이다.

- 주요 축약 메서드 비교:
  [기능]               [순수 JavaScript]                     [jQuery]
  요소 선택            document.querySelector('.box')        $('.box')
  텍스트 변경          el.innerText = '안녕'                 $('.box').text('안녕')
  HTML 변경            el.innerHTML = '<p>안녕</p>'          $('.box').html('<p>안녕</p>')
  CSS 변경             el.style.color = 'red'                $('.box').css('color', 'red')
  클래스 토글          el.classList.toggle('show')           $('.box').toggleClass('show')
  숨기기 / 보이게 하기 el.style.display = 'none'             $('.box').hide(), $('.box').show()


-------------------------------------------------------------------------------
8강. One-way UI 애니메이션 및 모달창 전환
-------------------------------------------------------------------------------
- 애니메이션 구현 4단계 공식:
  1. 시작 스타일 작성 (CSS)
  2. 최종 스타일 작성 (CSS)
  3. 필요할 때 최종 스타일로 변경하도록 코드 작성 (JS - 클래스 추가/제거)
  4. 시작 스타일에 transition 속성 추가 (CSS)

- 서서히 나타나는 모달창 구현 (Fade In/Out):
  단순히 display: none / block을 쓰면 transition이 적용되지 않는다.
  visibility와 opacity를 함께 사용해야 부드러운 전환이 가능하다.
```javascript
  /* CSS */
  .modal {
    visibility: hidden;
    opacity: 0;
    transition: opacity 0.5s, visibility 0.5s;
  }
  .modal.show {
    visibility: visible;
    opacity: 1;
  }
```

-------------------------------------------------------------------------------
9강. Form과 Submit 이벤트
-------------------------------------------------------------------------------
- `<form>` 태그는 사용자의 입력을 받아 서버로 전달하는 역할을 한다.
- action 속성에는 전달받을 주소를 지정하며, button type="submit" 또는 입력창에서 Enter 입력 시 submit 이벤트가 발생한다.
- 입력값 가져오기:
```javascript
  $('form').on('submit', function(e) {
    var inputValue = $('input').val(); // Vanilla JS: document.querySelector('input').value
    console.log(inputValue);
  });
```

-------------------------------------------------------------------------------
10강. 폼 전송 막기 (preventDefault) 및 조건문 (else if)
-------------------------------------------------------------------------------
- e.preventDefault(): 기본 브라우저 동작을 중단시킨다.
- 조건문 (if / else if / else):
```javascript
  $('form').on('submit', function(e) {
    var val = $('input').val();

    if (val === '') {
      alert('아이디를 입력하세요!');
      e.preventDefault(); // 폼 전송 취소
    } else if (val.length < 6) {
      alert('아이디는 6자리 이상이어야 합니다!');
      e.preventDefault(); // 폼 전송 취소
    } else {
      // 통과 시 정상 제출
    }
  });
```

-------------------------------------------------------------------------------
11강. input 이벤트 vs change 이벤트
-------------------------------------------------------------------------------
- input 이벤트: 값이 1글자라도 변경되는 즉시 타이핑할 때마다 실시간으로 발생한다.
- change 이벤트: 값이 변경된 후 입력창 외부를 클릭하거나 엔터를 눌러 포커스를 잃었을 때 발생한다.
- if문의 조건: 조건식 내부에는 true 또는 false이 되는 Boolean 값이 들어가야 한다.


-------------------------------------------------------------------------------
12강 ~ 13강. if문 활용 실습
-------------------------------------------------------------------------------
- 삼육구(369) 게임 예시:
```javascript
  function game369(num) {
    if (num % 3 === 0) {
      console.log("박수!");
    } else {
      console.log("통과!");
    }
  }
```
- 합격 여부 판정 예시:
```javascript
  function passOrFail(score1, score2) {
    if (score1 < 40 || score2 < 40) {
      console.log("불합격 (과락)");
    } else if (score1 + score2 >= 120) {
      console.log("합격");
    } else {
      console.log("불합격");
    }
  }
  ```


-------------------------------------------------------------------------------
14강. 변수 선언 방식 비교 (var, let, const)
-------------------------------------------------------------------------------
[구분]       [var]                          [let]                         [const]
재선언       가능                           불가능                        불가능
재할당       가능                           가능                          불가능 (상수)
스코프       함수 스코프 (Function Scope)   블록 스코프 (Block Scope {})   블록 스코프 (Block Scope {})


-------------------------------------------------------------------------------
15강. 변수 활용 문제
-------------------------------------------------------------------------------
- 연이율 계산 / 할인율 계산 함수:
```javascript
  // 예: 구매 금액에 따른 최종 결제 금액 계산
  function calculateTotal(price, isFirstPurchase) {
    let finalPrice = price * 0.9; // 기본 10% 할인
    if (isFirstPurchase) {
      finalPrice -= 1.5; // 첫 구매 추가 1.5$ 할인
    }
    return parseFloat(finalPrice.toFixed(2));
  }
  ```


-------------------------------------------------------------------------------
16강. 타이머 함수 (setTimeout, setInterval)
-------------------------------------------------------------------------------
- setTimeout(fn, ms): 지정한 시간이 지난 후 코드를 1회 실행한다.
- setInterval(fn, ms): 지정한 시간 간격마다 코드를 반복 실행한다.
- clearInterval(id): 작동 중인 setInterval을 중지시킨다.
```javascript
  // 5초 후 경고창 숨기기
  setTimeout(function() {
    $('.alert').hide();
  }, 5000);

  // 1초마다 카운트다운
  var count = 5;
  var timer = setInterval(function() {
    count--;
    console.log(count);
    if (count === 0) {
      clearInterval(timer); // 타이머 종료
    }
  }, 1000);
```

-------------------------------------------------------------------------------
17강. 문자검사 및 정규표현식 (RegEx)
-------------------------------------------------------------------------------
- includes() 메서드: 단순 포함 여부 확인 (str.includes('abc'))
- 정규표현식 .test(): 문자의 특정 패턴을 검사한다.
```javascript
  /abc/.test('abcdef'); // true (abc 포함 여부)
```
- 주요 정규식 문법 키워드:
  [A-Z]: 대문자 A부터 Z까지
  [a-z]: 소문자 a부터 z까지
  [0-9]: 숫자 0부터 9까지
  \S: 특수문자를 포함한 모든 문자 (공백 제외)
  ^a: a로 시작
  a$: a로 끝남
  a+: a가 1개 이상 연속됨
  a|b: a 또는 b

- 이메일 형식 검사 예시:
```javascript
  var emailReg = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
  emailReg.test('user@example.com'); // true
  ```


-------------------------------------------------------------------------------
18강. 함수 return 문과 형변환
-------------------------------------------------------------------------------
- return의 역할:
  1. 함수 실행의 결과값을 함수 호출 지점으로 반환한다.
  2. 함수 실행을 즉시 종료시킨다.

- 형변환 (Type Conversion):
  parseInt('123'): 문자열을 정수(Integer)로 변환.
  parseFloat('12.34'): 문자열을 실수(Float)로 변환.
  Number('123'): 숫자형으로 변환.


-------------------------------------------------------------------------------
19강 ~ 20강. 스크롤 이벤트 (Scroll Event) & 높이 측정
-------------------------------------------------------------------------------
- 스크롤 이벤트 등록: window 또는 특정 스크롤 영역 태그에 등록한다.
- 주요 스크롤 및 높이 속성:
  scrollTop: 현재 스크롤된 위쪽 위치값 (jQuery: $(window).scrollTop())
  scrollHeight: 요소의 전체 스크롤 가능한 세로 높이
  clientHeight: 화면에 실제로 보이는 요소의 순수 내부 높이

- 스크롤 진행률 계산 공식:
```javascript
  window.addEventListener('scroll', function() {
    var scrollTop = document.documentElement.scrollTop;
    var scrollHeight = document.documentElement.scrollHeight;
    var clientHeight = document.documentElement.clientHeight;

    // 현재 스크롤 백분율
    var scrollPercent = (scrollTop / (scrollHeight - clientHeight)) * 100;
    console.log(scrollPercent + '%');
  });
  ```


-------------------------------------------------------------------------------
21강 ~ 22강. for 반복문 및 jQuery .eq() 활용
-------------------------------------------------------------------------------
- 기본 문법: for (let i = 0; i < 반복횟수; i++) { ... }
- 탭 메뉴 구현 시 .eq() 활용:
```javascript
  var tabBtn = $('.tab-button');
  var tabContent = $('.tab-content');

  for (let i = 0; i < tabBtn.length; i++) {
    tabBtn.eq(i).on('click', function() {
      tabBtn.removeClass('active');
      tabContent.removeClass('show');

      tabBtn.eq(i).addClass('active');
      tabContent.eq(i).addClass('show');
    });
  }
  ```


-------------------------------------------------------------------------------
23강. 이벤트 버블링 & 이벤트 객체 (e)
-------------------------------------------------------------------------------
- 이벤트 버블링: 자식 요소에서 이벤트가 발생하면 부모, 최상위 태그까지 이벤트가 위로 전파(확산)되는 현상이다.
- 이벤트 객체 e 주요 프로퍼티/메서드:
  e.target: 유저가 실제로 클릭한 최하위 요소
  e.currentTarget (또는 this): 이벤트 리스너가 실제로 붙어 있는 요소
  e.preventDefault(): 이벤트의 기본 동작(링크 이동, 폼 제출 등)을 방지
  e.stopPropagation(): 이벤트가 상위 부모 요소로 버블링되는 것을 차단


-------------------------------------------------------------------------------
24강. data-* 속성과 dataset
-------------------------------------------------------------------------------
- HTML data-* 속성: 태그 내에 커스텀 데이터를 숨겨 놓을 수 있다.
- JS dataset 접근: e.target.dataset.변수명
- 이벤트 위임(Event Delegation)을 통한 성능 최적화:
  반복문으로 여러 개 요소에 각각 이벤트 리스너를 달지 않고, 부모 요소 1개에만 이벤트 리스너를 달아서 처리하는 기술이다.
```javascript
  <div class="tab-group">
    <button data-id="0" class="tab-button">탭0</button>
    <button data-id="1" class="tab-button">탭1</button>
    <button data-id="2" class="tab-button">탭2</button>
  </div>

  $('.tab-group').on('click', function(e) {
    if (e.target.dataset.id !== undefined) {
      openTab(e.target.dataset.id);
    }
  });
  ```


-------------------------------------------------------------------------------
25강. 유용한 자바스크립트 주요 라이브러리
-------------------------------------------------------------------------------
- Swiper: 캐러셀 슬라이더
- Chart.js: 다양한 데이터 시각화 차트 생성
- AOS (Animate On Scroll): 스크롤 위치에 따른 스무스한 등장 애니메이션
- EmailJS: 백엔드 서버 없이 프론트엔드에서 직접 이메일 발송
- Lodash: 배열, 객체 데이터 조작 및 가공 편의 기능
- Fullpage.js: 원페이지 스크롤(PPT 형태) 웹페이지 제작


-------------------------------------------------------------------------------
26강 ~ 27강. Array(배열)와 Object(객체)
-------------------------------------------------------------------------------
- Array (배열): 순서(Index)가 있는 데이터 모음 ([ ] 대괄호)
```javascript
  var car = ['소나타', 50000, 'white'];
  console.log(car[0]); // '소나타'
```
- Object (객체): Key-Value(키-값) 쌍으로 이루어진 순서 없는 데이터 구조 ({ } 중괄호)
```javascript
  var carObj = { name: '소나타', price: 50000, color: 'white' };
  console.log(carObj.name);      // '소나타'
  console.log(carObj['price']); // 50000 
  ```


-------------------------------------------------------------------------------
28강. 데이터 바인딩 (Data Binding)
-------------------------------------------------------------------------------
- 자바스크립트 내의 데이터(서버 데이터 등)를 HTML 화면 요소에 Dynamic하게 연결하여 뿌려주는 과정이다.


-------------------------------------------------------------------------------
29강. `<select>` 태그 조작
-------------------------------------------------------------------------------
- `<select>` 요소의 값 변경은 'change' 이벤트를 통해 감지한다.
```javascript
  $('#select-option').on('change', function(e) {
    console.log(e.target.value); // 선택된 <option>의 value 값 반환
  });
```

-------------------------------------------------------------------------------
30강. JavaScript로 동적 HTML 생성하기
-------------------------------------------------------------------------------
1. document.createElement() 방식:
```javascript
   var li = document.createElement('li');
   li.textContent = '안녕하세요';
   document.querySelector('ul').appendChild(li);
```
2. Template Literals 방식 (추천):
```javascript
   var template = `<li>안녕하세요</li>`;
   document.querySelector('ul').insertAdjacentHTML('beforeend', template);
   // jQuery 방식: $('ul').append(template);
```

-------------------------------------------------------------------------------
31강. forEach() 배열 순회
-------------------------------------------------------------------------------
- 개념: 배열의 각 요소를 순차적으로 순회하며 전달된 함수를 실행한다.
- 특징: break 문을 사용할 수 없습니다.
```javascript
  var fruits = ['사과', '바나나', '포도'];

  fruits.forEach(function(item, index) {
    console.log(index + '번째 과일: ' + item);
  });
  ```


-------------------------------------------------------------------------------
32강. 배열/객체 활용 실습
-------------------------------------------------------------------------------
- 배열 내 상품 가격 총합 구하기 예시:
```javascript
  var products = [
    { title: 'Shirt', price: 20000 },
    { title: 'Pants', price: 30000 },
    { title: 'Cap', price: 15000 }
  ];

  var totalPrice = 0;
  products.forEach(function(item) {
    totalPrice += item.price;
  });
  console.log('총 금액:', totalPrice); // 65000
```

-------------------------------------------------------------------------------
33강 ~ 34강. AJAX 및 fetch() API
-------------------------------------------------------------------------------
- AJAX (Asynchronous JavaScript and XML): 페이지 전체를 새로고침하지 않고도 서버와 비동기적으로 데이터를 주고받는 기술이다.
- fetch() 문법:
```javascript
  fetch('https://api.example.com/data')
    .then(function(response) {
      return response.json(); // JSON 데이터를 파싱하여 JS 객체로 변환
    })
    .then(function(data) {
      console.log(data); // 받아온 데이터 사용
    })
    .catch(function(error) {
      console.error('에러 발생:', error);
    });
```

- jQuery AJAX 축약형:
```javascript
  $.get('https://api.example.com/data').done(function(data) {
    console.log(data);
  });
  ```


-------------------------------------------------------------------------------
35강. 배열 메서드 (sort, filter, map)
-------------------------------------------------------------------------------
- sort(): 배열 요소를 정렬한다. (원본 배열을 수정한다.)
```javascript
  var numbers = [7, 3, 5, 2, 10];

  // 오름차순 정렬
  numbers.sort((a, b) => a - b); // [2, 3, 5, 7, 10]

  // 내림차순 정렬
  numbers.sort((a, b) => b - a); // [10, 7, 5, 3, 2]
```
- filter(): 조건에 부합하는 요소만 추출하여 새로운 배열을 반환한다.
```javascript
  var newArr = numbers.filter(item => item > 4); // [10, 7, 5]
```
- map(): 모든 요소를 가공하여 새로운 배열을 반환한다.
```javascript
  var doubled = numbers.map(item => item * 2);
```

-------------------------------------------------------------------------------
36강. DOM(Document Object Model) 및 로딩 이벤트
-------------------------------------------------------------------------------
- DOM 개념: 브라우저가 HTML 문서를 읽어 JS가 접근/조작할 수 있도록 트리 구조 객체로 변환한 것이다.
- DOMContentLoaded vs window.onload (load):
  DOMContentLoaded: HTML 태그 파싱이 완료되어 DOM 트리가 완성된 시점에 발생 (이미지, CSS 로드 미완료 상태여도 실행됨 - 더 빠름).
  load: HTML 뿐만 아니라 이미지, CSS, JS 파일 등 모든 리소스가 완전히 로드된 후 발생.

```javascript
  // DOM 생성 완료 시점
  document.addEventListener('DOMContentLoaded', function() {
    console.log('DOM 완성');
  });

  window.addEventListener('load', function() {
    console.log('이미지 포함 전체 로드 완료');
  });
```


-------------------------------------------------------------------------------
37강 ~ 38강. 브라우저 저장소
-------------------------------------------------------------------------------
[저장소]          [용량]    [유효 기간]           [데이터 타입]     [주요 용도]
localStorage      약 5MB    삭제 전까지 영구 보관  문자열 (String)   사용자 설정, 장바구니 등
sessionStorage    약 5MB    탭/브라우저 닫을 때   문자열 (String)   일회성 세션 정보
Cookie            약 4KB    만료일 설정 가능       문자열 (String)   인증 토큰, 세션 ID 등
IndexedDB         대용량    영구 보관              구조화된 객체     클라이언트측 대용량 DB
Cache Storage     대용량    영구 보관              Response 객체     PWA, 오프라인 static 자원

- localStorage 배열/객체 저장 및 수정 패턴:
```javascript
  // 1. 저장 시: JSON.stringify()로 문자열 변환
  const arr = ['사과', '바나나', '포도'];
  localStorage.setItem('fruit', JSON.stringify(arr));

  // 2. 조회 시: JSON.parse()로 객체/배열 복원
  const data = localStorage.getItem('fruit');
  const parsedArr = JSON.parse(data);

  // 3. 수정 시: 꺼내서 수정 후 다시 저장
  parsedArr.push('수박');
  localStorage.setItem('fruit', JSON.stringify(parsedArr));
```


-------------------------------------------------------------------------------
39강 ~ 40강. CSS position: sticky 및 스크롤 연동 
-------------------------------------------------------------------------------
- position: sticky:
  기본은 일반 배치 상태였다가, 스크롤이 지정한 top 위치에 도달하면 고정(fixed)되는 동작한다.
  * 주의: 부모 요소에 overflow: hidden이 적용되어 있거나 부모의 높이가 요소와 같으면 작동하지 않는다.

- 스크롤 위치에 따른 연속 변화:
  스크롤 값에 따른 Opacity나 Scale를 부드럽게 구현하는 식:
```javascript
  $(window).scroll(function() {
    var height = $(window).scrollTop();
    // 예: 스크롤 높이 600px ~ 1000px 구간에서 opacity 1 -> 0 변화
    var opacity = 1 - (height - 600) / 400;
    
    $('.card-box').css('opacity', opacity);
  });
```


-------------------------------------------------------------------------------
41강 ~ 43강. PC(Mouse) 및 모바일(Touch) UI 개발
-------------------------------------------------------------------------------
- 이벤트 대응 비교:
  [구분]        [PC (마우스)]     [모바일 (터치)]
  눌렀을 때     mousedown         touchstart
  움직일 때     mousemove         touchmove
  뗐을 때       mouseup           touchend

- 터치 좌표 가져오기 (clientX):
  마우스: e.clientX
  터치: e.touches[0].clientX 로 접근해야 한다.

- 캐러셀/드래그 슬라이드:
```javascript
  let startX = 0;
  let isSwiping = false;

  // 1. 눌렀을 때
  window.addEventListener('touchstart', function(e) {
    startX = e.touches[0].clientX;
    isSwiping = true;
  });

  // 2. 드래그 중
  window.addEventListener('touchmove', function(e) {
    if (!isSwiping) return;
    let moveX = e.touches[0].clientX - startX;
    console.log('이동 거리:', moveX);
  });

  // 3. 뗐을 때
  window.addEventListener('touchend', function(e) {
    isSwiping = false;
    // 이동 거리에 따라 슬라이드 넘김 처리
  });
  ```