<Clean code 방법>

c
- 네이밍 / 메소드 추상화

cpp
- C언어 시절 클린코드
- OOP, 모듈화, ...


<공식 명칭>
- 필드: data member
- 함수: member function


<통상적인 Class와 Struct의 주 목적>
- Data 중심 객체  : Struct
- Action 중식 객체: Class

<Regression test>
- 코드 변경 전후로 통과해야할 테스트

<book>
- Clean code: 특정 부분에서 디테일
- 리팩토링: 클린코드 적용

<>
- 라이브러리 사용. 모두 같기 때문에 유지보수가 좋다

<UnitTest>
- xUnit: c언어 가능. 
- cpp -> Google Test. (라이브러리 설치가 어렵기 때문에 요새 vcpkg MSFT에서 밀고 있음.)
- Testframework도 유지보수 해야한다! (Helper method: 중복을 제거하는 method)

<가드절>
- invalid check
- precondition check code

<파라미터>
- const + &

<override>
- virtual에는 override 쓸 수 있지만, 아닌거에는 쓸수없다.


<depends_on>
- ..>: dependency. 약함. 함수 안에서 끝나는 경우. stack, factory return, param
- *->: has a (1. associate / 2. aggrigation / 3. composition) (1. 포인터, 2. 포인터 배열, 3. object 직접)
- -|>: 가장 강함