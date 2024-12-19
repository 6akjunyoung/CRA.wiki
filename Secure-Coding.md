# Reference
* [강의 자료](https://github.com/imguru-mooc/secure_coding_c)
* [한국진흥원 시큐어코딩](https://www.kisa.or.kr/2060207?page=1&searchDiv=10&searchWord=%EC%8B%9C%ED%81%90%EC%96%B4%EC%BD%94%EB%94%A9&_csrf=8ac9620e-931b-425a-9d84-142a7556c6f5#fnPostAttachDownload)

# 배경
* 개발할 때 오류를 잡는게 가장 싸게 먹힌다.
  * 릴리즈 이전 SW 취약점을 50% 줄이면, 침해사고 대응 비용 75% 감소 - Gartner
  * 보안 취약점의 92%는 네트워크가 아닌 애플리케이션에서 발견 - NIST
  * 릴리즈 이후 오류 수정은 약 $30,000 의 비용 소요, 하지만 개발 중 오류 수정은 약 $5,000 면 충분 - NIST
  * 릴리즈 이후 오류를 수정하고자 할 경우 설계 단계보다 비용 100 배 증가 - IBM 
  * <details>
        <summary>개발 단계별 버그 수정에 필요한 투입 비용 그래프</summary>

        ![image](https://github.com/user-attachments/assets/30a61028-bd87-408c-9db5-d0863e535ede)

        _출처: NIST(National Institute of Standards and Technology)_
    </details>

* 미국은 2002년 [연방정보보안관리법(FISMA)](https://ko.wikipedia.org/w/index.php?title=%EC%97%B0%EB%B0%A9%EC%A0%95%EB%B3%B4%EB%B3%B4%EC%95%88%EA%B4%80%EB%A6%AC%EB%B2%95(FISMA)&action=edit&redlink=1)을 제정해 [시큐어 코딩](https://ko.wikipedia.org/wiki/%EC%8B%9C%ED%81%90%EC%96%B4_%EC%BD%94%EB%94%A9)을 의무화했고, [마이크로소프트](https://ko.wikipedia.org/wiki/%EB%A7%88%EC%9D%B4%ED%81%AC%EB%A1%9C%EC%86%8C%ED%94%84%ED%8A%B8)는 [윈도우 비스타](https://ko.wikipedia.org/wiki/%EC%9C%88%EB%8F%84%EC%9A%B0_%EB%B9%84%EC%8A%A4%ED%83%80)를 개발할 때 시큐어 코딩을 도입했다. 대한민국의 경우 2012년 12월부터 SW 개발 단계부터 보안 취약점을 제거하는 '[SW 개발 보안 의무제](https://ko.wikipedia.org/w/index.php?title=SW_%EA%B0%9C%EB%B0%9C_%EB%B3%B4%EC%95%88_%EC%9D%98%EB%AC%B4%EC%A0%9C&action=edit&redlink=1)'가 시행되었다. 이에 따라 공공기관의 정보화 사업 중 40억원 이상의 발주는 시큐어 코딩을 의무화했고, 2014년 12월 31일까지는 20억원 미만의 사업에도 의무적으로 적용된다.[[1]](https://ko.wikipedia.org/wiki/%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4_%EA%B0%9C%EB%B0%9C_%EB%B3%B4%EC%95%88#cite_note-1)

# Tips
## PRE-01. 매크로에서는 매개 변수에 괄호를 사용하라
## PRE-02. 매크로로 치환될 영역은 반드시 괄호로 둘러싸야 한다
## PRE-03. 함수형의 매크로보다는 인라인이나 정적 함수를 사용하라
## PRE-04. 타입 인코딩 시 매크로 정의 대신 타입 정의를 사용하라
## PRE-05. 토큰들을 연결하거나 문자열 변환을 할 때 매크로 치환을 고려하라
## PRE-06. 헤더 파일에 항상 인클루드 가드를 둬라
## PRE-07. 복수 구문 매크로를 do-while 루프로 감싸라

