# Reference
* https://github.com/imguru-mooc/secure_coding_c
* https://www.kisa.or.kr/2060207?page=1&searchDiv=10&searchWord=%EC%8B%9C%ED%81%90%EC%96%B4%EC%BD%94%EB%94%A9&_csrf=8ac9620e-931b-425a-9d84-142a7556c6f5#fnPostAttachDownload

# 배경
* 개발할 때 오류를 잡는게 가장 싸게 먹힌다.
  * 릴리즈 이전 SW 취약점을 50% 줄이면, 침해사고 대응 비용 75% 감소 - Gartner
  * 보안 취약점의 92%는 네트워크가 아닌 애플리케이션에서 발견 - NIST
  * 릴리즈 이후 오류 수정은 약 $30,000 의 비용 소요, 하지만 개발 중 오류 수정은 약 $5,000 면 충분 - NIST
  * 릴리즈 이후 오류를 수정하고자 할 경우 설계 단계보다 비용 100 배 증가 - IBM 
![image](https://github.com/user-attachments/assets/e913a82b-9b22-4c4b-b6a3-c1e7593060dd)
_1) 출처: NIST(National Institute of Standards and Technology)_

# Tips
## 매크로 사용 시 do~while 구문을 사용하자

