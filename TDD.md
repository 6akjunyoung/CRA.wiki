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
1. bitbucket X
2. mercurial X

