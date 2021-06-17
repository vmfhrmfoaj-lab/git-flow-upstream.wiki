cli에서 하는 작업은 local repository를 기준으로 작업 처리되므로(서버의 상태와 무관) fetch를 통해 최신버전을 유지하도록 노력한다.

```
git remote add upstream [url] #upstream 원격저장소 추가
git remote -v #원격 저장소 목록

git branch  #브런치목록
git branch -r #리모트 브런치목록
git branch -a #전체 브런치 목록

git rebase -i HEAD~2 #2개 작업 합치기

git fetch --all #전체
git fetch origin #origin remote
git fetch upstream #upstream remote

git checkout -b [branch] -t upstream/[branch]  # upstream/[branch]로부터 local에 브런치 생성및 체크아웃

git pull origin [branch]
git pull --rebase origin [branch]  #origin에서 pull한 후 내가 작업했던 내용을 뒤로 위치시킴

git push origin [branch] #push

git merge --no-ff [branch] #머지커밋

git tag [name] #태그 생성
git push upstream master 1.0.0 #마스터 브런치에 push
```