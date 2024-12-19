# Reference
* [강의 자료](https://github.com/imguru-mooc/secure_coding_c)
* [한국진흥원 시큐어코딩](https://www.kisa.or.kr/2060207?page=1&searchDiv=10&searchWord=%EC%8B%9C%ED%81%90%EC%96%B4%EC%BD%94%EB%94%A9&_csrf=8ac9620e-931b-425a-9d84-142a7556c6f5#fnPostAttachDownload)

# Background
* 개발할 때 오류를 잡는게 가장 싸게 먹힌다.
  * 릴리즈 이전 SW 취약점을 50% 줄이면, 침해사고 대응 비용 75% 감소 - Gartner
  * 보안 취약점의 92%는 네트워크가 아닌 애플리케이션에서 발견 - NIST
  * 릴리즈 이후 오류 수정은 약 $30,000 의 비용 소요, 하지만 개발 중 오류 수정은 약 $5,000 면 충분 - NIST
  * 릴리즈 이후 오류를 수정하고자 할 경우 설계 단계보다 비용 100 배 증가 - IBM 
  * ![image](https://github.com/user-attachments/assets/30a61028-bd87-408c-9db5-d0863e535ede)

* 미국은 2002년 연방정보보안관리법(FISMA)을 제정해 시큐어 코딩을 의무화했고, 마이크로소프트는 윈도우 비스타를 개발할 때 시큐어 코딩을 도입했다. 대한민국의 경우 2012년 12월부터 SW 개발 단계부터 보안 취약점을 제거하는 SW 개발 보안 의무제가 시행되었다. 이에 따라 공공기관의 정보화 사업 중 40억원 이상의 발주는 시큐어 코딩을 의무화했고, 2014년 12월 31일까지는 20억원 미만의 사업에도 의무적으로 적용된다.([Wiki](https://ko.wikipedia.org/wiki/%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4_%EA%B0%9C%EB%B0%9C_%EB%B3%B4%EC%95%88))

# Tips
## Preprocessor
### PRE-01. 매크로에서는 매개 변수에 괄호를 사용하라
* <details>
      <summary>예시</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  #include <stdio.h>
  #define SQR(x) x * x
  // #define SQR(x) (x) * (x)
  int main() {
     int result = SQR(1 + 2);     // 1 + 2 * 1 + 2
     printf("result = %d\n", result);
     return 0;
  }
  ```
  </details>

### PRE-02. 매크로로 치환될 영역은 반드시 괄호로 둘러싸야 한다
* <details>
      <summary>예시 1</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  #include <stdio.h>
  #define DBL(x) (x) + (x)   // 우선순위가 바뀌는 일을 방지
  // #define DBL(x) ((x) + (x))
  int main() {
     int result = DBL(2) * DBL(2);
     printf("result = %d\n", result);
     return 0;
  }
  ```
  </details>
* <details>
      <summary>예시 2</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  #include <stdio.h>
  #define INFO -1
  #define WARN -2
  #define ERR -3
  // #define INFO (-1)
  // #define WARN (-2)
  // #define ERR (-3)
  void log_print(int level, const char *msg) {
     if (level INFO)       // 컴파일 에러로 잡을 수 있다.
         printf(" [INFO] %s\n", msg);
     else if (level == WARN)
         printf("[WARNING] %s\n", msg);
     else if (level == ERR)
         printf(" [ERROR] %s\n", msg);
  }
  ```
  </details>
### PRE-03. 함수형의 매크로보다는 인라인이나 정적 함수를 사용하라
* <details>
      <summary>예시</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  #include <stdio.h>
  #define SQR(x) ((x) * (x))    // 사용된 인자에 대한 증가, 감소, 메모리 변수 접근 등은 부수 효과
  /*
  inline int SQR(int x) {
     return x * x;
  }
  */
  int main() {
     int i = 2;
     printf("%d\n", SQR(++i));
     return 0;
  }
  ```
  </details>

### PRE-04. 타입 인코딩 시 매크로 정의 대신 타입 정의를 사용하라
* <details>
      <summary>예시</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  #include <stdio.h>
  #define cstring char *  // 스코프(scope) 규칙이 적용 안된다.
  // typedef char * cstring;

  int main() {
     cstring name, tel;
     name = "honggildong";
     tel = "010-000-0000";
     printf("name: %s, tel: %s\n", name, tel);
     return 0;
  }
  ```
  </details>

### PRE-05. 토큰들을 연결하거나 문자열 변환을 할 때 매크로 치환을 고려하라
* ##: 매크로가 치환되는 과정에서 두 개의 토큰을 하나로 병합(concatencation)
* #: #연산자 다음에 있는 토큰을 문자열화
* <details>
      <summary>예시</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  #include <stdio.h>
  #define TOSTR(x) #x // __LINE__ 이 그대로 출력된다.
  /*
  #define _TOSTR(x) #x
  #define TOSTR(x) _TOSTR(x)
  */

  #define LOG(msg) printf("["__FILE__"("TOSTR(__LINE__)")] "msg)
    int main() {
    LOG("hello, world");
    return 0;
  }
  ```
  </details>

### PRE-06. 헤더 파일에 항상 인클루드 가드를 둬라
* <details>
      <summary>예시</summary>

  ```
  #ifndef _MATH_H_
  #define _MATH_H_
  ~~~
  #endif

  /* 이제는 pragma once */
  #pragma once
  ```
  </details>

### PRE-07. 복수 구문 매크로를 do-while 루프로 감싸라
* <details>
      <summary>예시 1 (semicolon)</summary>

  ```
  #include <stdio.h>
  #define SWAP(x, y) \
      int tmp = x; \
      x = y; \
      y = tmp;
  int main() {
     int x, y;
     int tmp;
     scanf("%d%d", &x, &y);
     if (x != y)
         SWAP(x, y);
     printf("x = %d, y = %d\n", x, y);
     return 0;
  }
  </details>

* <details>
      <summary>예시 2 (중괄호)</summary>

  ```
  #include <stdio.h>
  #define SWAP(x, y) \
       { int tmp = x; \
       x = y; \
       y = tmp; }

  int main() {
  int x, y;
  int tmp;
  scanf("%d%d", &x, &y);
  if (x != y)
      SWAP(x, y);
  else
      printf("same\n");
  printf("x = %d, y = %d\n", x, y);
      return 0;
  }
  ```
  </details>

* <details>
      <summary>예시 3 (문제 없음)</summary>

  ```
  #include <stdio.h>
  #define SWAP(x, y) \
      do { \
          int tmp = x; \
          x = y; \
          y = tmp; \
      } while (0)
  int main() {
  int x, y;
  scanf("%d%d", &x, &y);
  if (x != y)
      SWAP(x, y);
  else
      printf("same\n");
      printf("x = %d, y = %d\n", x, y);
      return 0;
  }
  ```
  </details>

## Declaration
### DCL-01. 변하지 않는 객체는 const로 보장해둬라
* const 위치에 따라 다르게 의미를 가지게 되니 잘 숙지해서 사용할 것
### DCL-02. 내부 스코프에서 변수 이름을 재사용하지 마라
### DCL-03. 상수 수식의 값을 테스트할 때는 정적 어썰션(static assertion) 을 사용해라
* assert는 runtime 중 발생하게되는 error이므로 Release에 포함되어서는 안된다.
* <details>
      <summary>static_assert 만들기</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  #define JOIN_AGAIN(x, y) x##y
  #define JOIN(x, y) JOIN_AGAIN(x, y)
  #define static_assert(e) \
     typedef char JOIN(assertion_failed_at_line, __LINE__) [(e) ? 1 : -1]

  struct Packet {
     char cmd;
     int len;
  };

  int main() {
     static_assert(sizeof(Packet) == 3);
     Packet data;
     // ...
     return 0;
  }
  ```
  </details>

### DCL-04. 프로그램 로직 상의 고정적인 값을 나타낼 때는 의미 있는 심볼릭 상수를 사용하라
* <details>
      <summary>예시 1</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  enum { RED, GREEN, BLUE };
  void draw_color(int color) {
     switch (color) {
     case RED: /* ... */ break;
     case GREEN: /* ... */ break;
     case BLUE: /* ... */ break;
     }
  }
  ```
  </details>
* <details>
      <summary>예시 2</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  #include <stdio.h>
  enum { BUFF_SIZE = 16 };
  int main() {
     char buff[BUFF_SIZE];
     fgets(buff, BUFF_SIZE, stdin);
     printf("%s\n", buff);
   return 0;
  }
  ```
  </details>
* <details>
      <summary>예시 2에서 생길만한 궁금증</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  Q. 왜 const가 아닌 enum을 사용할까?

  A. (ChatGPT) 
  과거의 제한 극복: C++98/03에서 const int는 반드시 컴파일타임 상수가 아니었으므로, 배열 크기 정의에 사용할 수 없던 문제를 해결하기 위해 enum이 사용되었습니다.
  현대적인 C++에서는 아래와 같이 constexpr을 사용하는 것이 권장됩니다.
  ex)
  constexpr int ArraySize = 10;
  int arr[ArraySize]; // OK, 컴파일타임 상수로 사용 가능
  ```
  </details>
* sizeof를 애용해라

### DCL-05. 함수 선언 시 적절한 타입 정보를 포함시켜라
* C에서는 아래 코드도 쓰레기 값을 갖고 실행이 된다. 워닝만 나옴.
* <details>
      <summary>위험 코드</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  #include <stdio.h>
  int main() {
     func(1, 2);
     return 0;
  }
  int func(int a, int b, int c) {
     printf("func(%d, %d, %d)\n", a, b, c);
     return 0;
  }
  ```
  </details>

### DCL-06. 가변 인자를 가진 함수에서는 함수 작성자와 함수 사용자 간의 약속이 지켜져야 한다.
### DCL-07. 함수의 의해 바뀌지 않을 값에 대한 포인터를 함수의 매개 변수로 사용할 때는 const로 정의하라.
* 포인터를 매개 변수로 하는 함수는 내부적으로 대상체의 값을 변경하는 위험이 존재한다. 때문에 의도하지 않는 변경을 막으려면 const 키워드를 사용해야 한다.
### DCL-08. 객체를 선언할 때 적절한 지속공간을 지정하라.
### DCL-09. 함수 인자에서 restrict로 지정된 소스 포인터와 목적 포인터가 동일한 객체를 참조하지 않게 하라
### DCL-10. 캐시되어서는 안 되는 데이터에는 volatile 을 사용하라
### DCL-11. 함수 정의와 맞지 않는 타입으로 함수를 변환하지 마라

## Expression
### EXP-01. 연산자 우선순위를 나타내는데 괄호를 사용하라
### EXP-02. 논리 연산자 AND와 OR의 단축 평가 방식을 알고 있어라.
### EXP-03. 구조체의 크기가 구조체 멤버들 크기의 합이라고 가정하지마라
### EXP-04. const를 캐스트로 없애지 마라
### EXP-05. 포인터 연산이 정확하게 수행되고 있는지 보장하라
### EXP-06. 타입이나 변수의 크기를 결정할 때는 sizeof를 사용하라
### EXP-07. 함수에 의해 반환되는 값을 무시하지 마라
### EXP-08. 어썰션의 부수 효과를 피하라
### EXP-09. 초기화되지 않는 메모리를 참조하지 마라
### EXP-10. 널 포인터가 역참조 되지 않음을 보장하라
### EXP-11. 함수의 반환 값을 인접한 다음 시퀀스 포인터에서 접근하거나 수정하지 마라

## Integer
### INT-01. 구현 시 사용되는 데이터 모델을 이해하라
* <details>
      <summary>2의 보수 체제와 signed/unsigned 동작</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  struct BIT
  {
      int number:1;     // only 0 or -1
  };
  int main()
  {
      BIT bit;
      bit.number = 1;
      if (bit.number == 1)
      {
          // It is impossible to get here.
      }
  }
  ```
  </details>

### INT-02. 정수 변환 규칙을 이해해라
### INT-03. 불분명한 소스에서 얻어지는 정수 값은 제한을 강제하라
### INT-04. 모든 가능한 입력을 처리할 수 없다면 문자 데이터 변환을 위해 입력 함수를 사용하지 마라
### INT-05. 문자열 토큰을 정수로 변환할 때는 strtol 함수나 다른 관련된 함수를 사용하라
### INT-06. 숫자 값에는 명시적으로 signed 또는 unsigned 값을 사용하라
### INT-07. 열거형 상수가 유일한 값으로 매핑되도록 보장하라
### INT-08. 표현식에서 signed, unsigned 표시가 없는 int 비트 필드의 타입을 가정하지 마라
### INT-09. 비트 연산자는 unsigned 피연산자에만 사용해라
### INT-10. unsinged 정수 연산이 래핑되지 않도록 주의하라
### INT-11. signed 정수의 연산이 오버플로되지 않도록 보장하라
### INT-12. 음수나 피연산자의 비트보다 더 많은 비트를 시프트하지 마라

## Float Point
### FLP-01. 부동 소수점의 제한을 이해해라
* <details>
      <summary>부동 소수점</summary>

  <!-- summary 아래 한칸 공백 두고 내용 삽입 -->
  ```
  float:  | Sign (1) | Exponent (8)  | Mantissa (23) |
  double: | Sign (1) | Exponent (11) | Mantissa (52) |
  ```
  </details>
### FLP-02. 정확한 계산이 필요할 때는 부동소수점 수를 배제할 수 있는지 고려하라
### FLP-03. 부동소수점 변수를 루프 카운터로 사용하지 마라
### FLP-04. 부동소수점 연산용 정수는 먼저 부동소수점으로 바꿔라
### FLP-05. 부동소수점 변환이 새로운 타입의 범위 안에 들어가는지 확인하라

## Array
### ARR-01. 배열의 크기를 얻을 때 포인터를 sizeof의 피연산자로 사용하지 마라
### ARR-02. 배열의 인덱스가 유효한 범위 안에 있음을 보장하라
### ARR-03. 충분한 크기의 공간에서 복사가 진행됨을 보장하라

## String
### STR-01. 문자열 상수를 가리키는 포인터는 const로 선언하라
### STR-02. strtok()에서 파싱되는 문자열이 보존된다고 가정하지 마라
### STR-03. 문자열을 위한 공간이 문자 데이터와 널 종료 문자를 담기에 충분함을 보장하라
### STR-04. 경계가 불분명한 소스로부터 고정된 길이의 배열에 데이터를 복사하지 마라

## Memory
### MEM-01. 동일한 추상화 레벨의 같은 모듈 안에서 메모리를 할당하고 해제하라
### MEM-02. 메모리 해제 후, 즉시 포인터에 새로운 값을 저장하라
### MEM-03. 메모리 할당 함수의 반환 값을 즉시 할당된 타입의 포인터로 변환시켜라
### MEM-04. 재사용을 위해 반환된 재사용 가능한 리소스에 있는 중요한 정보를 클리어하라
### MEM-05. 크기가 0인 할당을 수행하지 마라
### MEM-06. 메모리 할당 루틴이 메모리를 초기화해 줄 것이라 가정하지 마라
### MEM-07. 메모리 할당 에러를 찾아 해결하라

## File I/O
### FIO-01. 포맷 문자열을 사용할 때 주의하라
### FIO-02. 문자 입출력 함수의 반환 값을 캡처할 때는 int를 사용하라
### FIO-03. sizeof(char) == sizeof(int) 일 때는 파일의 끝이나 파일 에러를 찾기 위해 feof와 ferror 함수를 사용하라
### FIO-04. 문자 데이터를 읽었다고 가정하지 마라
### FIO-05. fgets 함수를 사용할 때 개행 문자가 읽힌다고 가정하지 마라
### FIO-06. 입출력 FILE 객체를 복사해서 사용하지 마라
### FIO-07. 플러시나 위치 조정 함수 없이 스트림으로부터 입출력을 교대로 수행하지 마라