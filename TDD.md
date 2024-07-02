# git
1. setup
```
git config --global user.name xxx
git config --global user.email "xxx@gmail.com"
git config --global --replace-all user.email "xxx@gmail.com" //<<< 오류날 때
git config --global user.name
git config --global http.sslverify false                     //<<< SSL 막혀있을 때
```

2. 간단 용어
```
git add .
git commit -m 'message'
git commit -am 'message'  //<<< add + commit
git status                //<<< untracked file: 아직 관리 안하고 있음
git log --online          //<<< 한 줄로 나옴
```
3. combine (rebase, squash)
- https://meetup.nhncloud.com/posts/39

# Source tree
1. 설치
* bitbucket X
* mercurial X
2. token 추가
* `<username>:<token>@` 을 추가 -> `https://<username>:<token>@github.com/xxxx/xxxx.git`
* token 받는 곳: https://github.com/settings/tokens

# Visual studio
1. terminal을 git bash로 바꾸기 (ctrl + `)
![image](https://github.com/6akjunyoung/CRA/assets/65815603/31b9be71-98de-4f08-b34e-7f339a86b1b2)

2. 한글 이슈
![image](https://github.com/6akjunyoung/CRA/assets/65815603/6c6e0278-0293-41d1-9b34-89ec1cdfbcae)

3. gitignore for visual studio
* https://github.com/github/gitignore/blob/main/VisualStudio.gitignore

