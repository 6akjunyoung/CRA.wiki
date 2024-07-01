
## Reference

- https://refactoring.com/catalog/
- https://refactoring.guru/refactoring/catalog

# 내용

## Jot down
<성능과_클린코드>
- 성능 문제는 20/100 정도밖에,,
- trade-off 관계 생각보다 많지 않을지도

# Pattern (GoF) 
* Factory Method
* Builder
* Singleton
- 생성자 뿐만 아니라 복사, 대입 연산자 막아줘야된다.
```
private:
    Singleton() {}
    Singleton& operator=(const Singleton& other) = delete;
    Singleton(const Singleton& other) = delete;
```

## Gtest
언어별 가장 인기있는 Unit Test Framwork
- C++ : Google Test (xUnit 기반)
- java : jUnit (xUnit 기반)

Github & Document
- https://github.com/google/googletest
- https://google.github.io/googletest/

### Windows
VisualStudio에서 솔루션에 Google Test 프로젝트 추가하여 활용

### Linux
1. 필수 도구 설치
```
sudo apt-get update
sudo apt-get install build-essential cmake git
```

2. Google Test 다운로드 및 빌드
```
git clone https://github.com/google/googletest.git
cd googletest
mkdir build
cd build
cmake ..
make
sudo make install
```

3. 테스트 컴파일 및 실행
```
g++ -std=c++11 -I /usr/local/include -L /usr/local/lib sample_test.cpp -lgtest -lgtest_main -pthread -o sample_test
```

4. 테스트 실행
```
./sample_test
```

5. 참고 이미지
![image](https://github.com/6akjunyoung/CRA/assets/65815603/208c6718-c740-4ee5-9aa9-79790a3ef347)


## OpenCppCoverage
- https://github.com/OpenCppCoverage/OpenCppCoverage/releases
- GTest 프로젝트 빌드 후 아래와 같이 솔루션 Powershell에서 입력 (프로젝트에서 include한 cpp파일만 나옴. header file은 coverage 포함 안됨)
```
OpenCppCoverage.exe --sources C:*.cpp --export_type=html:coverage -- .\x64\Debug\Sample-Test1.exe
```

![image](https://github.com/6akjunyoung/CRA/assets/65815603/b0da4953-1413-49b9-a444-94ad43e5c71c)
![image](https://github.com/6akjunyoung/CRA/assets/65815603/6dada0fa-e300-40a8-b41b-986d4d72c5ee)



## 정리
- Day1: 리팩토링 개념 계산 KATA
- Day2: ALU + WheelOfFortune + GildedRose if
- Day3: Martin Fowler. Video Rental
- Day4: Design pattern + Trivia KATA +

## 예고 (TDD)
- Day1: 리뷰 + TDD 개요
- Day2: TDD 응용
- Day3: Mocking gMock Library + Mocking TDD
- Day4: 팀프로젝트