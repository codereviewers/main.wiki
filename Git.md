# Git
## CLI
* `pwd`(print working directory): 현재 위치 출력
* `ls`(list): 파일 & 폴더 내용 출력
* `cd [경로]`(change directory): 폴더 변경
	* `..`: 상위폴더
	* `.`: 현재폴더
	* `~`: 홈폴더
* `touch [파일명]`: 파일 생성
* `mkdir [폴더명]`: 폴더 생성
* `rm [파일명]`: 파일 삭제
* `rm -r [폴더명]`(recursively): 폴더 삭제

## Git
> 버전을 통해 코드를 관리하는 도구
* SCM(Source Code Management): 코드 관리 도구
* VCS(Version Control System): 버전 관리 도구

### Git의 작동원리
* commit == 버전 == 스냅샷
* 왜 버전을 관리하는가?
	1. 과거 특정시점으로 돌아가기 위해
	2. 파일/프로젝트의 변경 이력을 알기 쉽게 하기 위해

### Git Command
* `git init`: Git으로 (폴더 단위로) 코드 관리 시작
* `git status`: Git 상태 출력 
	
```shell
On branch master -> master라는 브랜치에 있음

No commits yet -> 아직 commit 없음

nothing to commit (create/copy files and use "git add" to track) 
-> commit 할 것도 없음
```

```shell
Untracked files: -> 추적되지 않는 파일이 있음
  (use "git add <file>..." to include in what will be committed)
  -> commit될 것으로 포함시키고 싶으면 git add 사용해
        a.txt

nothing added to commit but untracked files present
-> commit하기 위해 추가된 것은 없음, 그러나 추적되지 않는 파일 있음 (use "git add" to track)
```
* `git add [파일/폴더]`: 변경 추적 리스트에 추가

```shell
Changes to be committed: -> commit할 변경 사항 있음
  (use "git rm --cached <file>..." to unstage)
        new file:   a.txt
```

* `git commt -m "메시지"`: 버전/스냅샷/커밋 생성

* `git log`: 커밋 목록 조회

### Git Branch
* `git branch`: 브랜치 목록 조회
* `git branch [브랜치명]`: 새로운 브랜치 생성
* `git checkout [브랜치명]`: 브랜치 이동
* `git merge [목적브랜치명]`: 브랜치 병합
	* S merge O: S 브랜치로 이동 후 & `git merge [목적브랜치]`
	* master가 test를 합친다.
		* `git checkout master` & `git merge test`
* `git branch -d [삭제할브랜치명]`: 브랜치 삭제

### Git merge scenario
#### 1. F-F Merge
* 분기 후 한쪽 브랜치에만 커밋이 있는 경우

#### 2. Auto Merge
* 분기 후 각각 브랜치에 커밋이 있지만,
* Conflict가 발생하는 파일의 중복이 없는 경우
* Merge commit을 통해 두 브랜치가 병합됨

#### 3. Merge with Confict
* 분기 후 각각 브랜치에 커밋이 있으면서
* Conflict가 발생하는 파일의 중복이 있는 경우
* Merge commit을 통해 두 브랜치가 병합됨

* git merge 실패 (conflict)
```
Auto-merging hello.txt
CONFLICT (add/add): Merge conflict in hello.txt
Automatic merge failed; fix conflicts and then commit the result.
-> 자동 merge가 실패했음. conflict를 고치고, 결과를 commit 하셈
```

* conflict 파일 수정 후, git status
```
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both added:      hello.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

* `git add` 직후, git status
```
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
        modified:   hello.txt
```