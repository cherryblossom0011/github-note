# 이미 올라간 파일 제거하기  

> 깃허브에 실수로 올라가버린 파일을 제거하는 법

_제거해도 기록은 남으니 주의하도록 하자 -> 완전 인멸은 레포 삭제_  


<br>

#### 1. 캐시 제거
```
# 단일 파일 제거
$ git rm --cached 파일명

# 폴더 전체 제거
$ git rm --cached -r 폴더명/

# 모든 캐시 초기화
$ git rm --cached -r .
```


#### 2. 스테이징-커밋-푸쉬
```
$ git add .
$ git commit -m "fix: Remove 파일명"
$ git push
```




