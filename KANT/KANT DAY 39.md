# KANT DAY 39

### GitHub Flow

- GitHub Flow : GitHub 에서 권장하는 간단한 협업 작업 방식, main 에서 직접 작업하지 않고 기능마다 브랜치를 만들어 작업한 뒤 Pull Request 로 main 에 합침
- branch(브랜치) : 원본(main)에서 갈라져 나와 따로 작업하는 갈래, 브랜치에서 뭘 해도 main 은 안 바뀜
- main : 기본 브랜치, 항상 정상 동작하는 상태로 유지
- merge(병합) : 브랜치의 변경 내용을 다른 브랜치(main)에 합치기

```
main ──●──────────────────●── (항상 정상 동작하는 상태)
        \                /
         ●──●──●────────      feature/1-member (회원 기능 작업)

순서
1. Issue 작성 (할 일 등록)
2. main 에서 기능용 브랜치 만들기
3. 브랜치에서 작업하고 커밋
4. 브랜치를 GitHub 에 push
5. Pull Request 열기
6. 리뷰(검토) 받고 수정
7. main 에 merge
8. 다 쓴 브랜치 삭제, 모두 main 을 pull 해서 최신화
```

### 브랜치 관련 명령어

```bash
git branch                       # 내 PC 의 브랜치 목록, * 표시가 지금 있는 브랜치
git branch -a                    # GitHub(원격) 브랜치까지 전부 보기 (-a = all)
git fetch origin                 # GitHub 의 새 커밋·새 브랜치 정보를 받아오기 (내 파일은 안 바뀜)
git log --all                    # 모든 브랜치의 커밋 기록 보기
git log --all --oneline --graph  # 한 줄씩 + 브랜치 갈래 그림으로 보기
git checkout feature/1-product-list  # 그 브랜치로 이동
git switch feature/1-product-list    # 같은 기능의 최신 명령어
git switch -c feature/3-cart     # 새 브랜치 만들고 이동 (-c = create)
git branch -d feature/3-cart     # 브랜치 삭제 (-d = delete)
```

- origin : clone 하거나 remote add 할 때 붙이는 GitHub 저장소 주소의 별명
- git fetch : GitHub 의 변경 내용을 .git 폴더 안으로만 받아옴, 내 작업 파일은 그대로
- git pull : git fetch + git merge, 받아온 내용을 내 파일에 합치기까지 함
- origin/브랜치명 : fetch 로 받아온 "GitHub 쪽 브랜치의 상태"를 내 PC 에서 보여주는 이름 (remote-tracking branch, 원격 추적 브랜치)
- git log --all : 기본 git log 는 지금 브랜치 기록만 보여줌, --all 을 붙이면 다른 브랜치·origin 브랜치 기록까지 전부 보여줌
- git checkout : 브랜치 이동 + 파일 되돌리기 기능이 섞여 있어서 헷갈림 → 브랜치 이동만 하는 git switch 가 새로 생김

```
팀원이 GitHub 에서 만든 브랜치를 내 PC 로 가져오는 흐름

git fetch origin
→ GitHub 에 새로 생긴 feature/1-product-list 정보를 받아옴 (origin/feature/1-product-list 생김)

git checkout feature/1-product-list
→ 내 PC 에는 아직 그 브랜치가 없지만, origin 에 같은 이름이 있으니까
  자동으로 내 PC 에 같은 이름의 브랜치를 만들고 GitHub 브랜치와 연결한 뒤 이동

fetch 를 안 하면 내 PC 는 새 브랜치가 생긴 걸 몰라서 checkout 이 실패함
```

### Issues

- Issues : 저장소에서 해야 할 일·버그·건의사항을 한 건씩 적어두는 게시판, 글 하나가 이슈 하나
- 번호 : #1, #2 ... 자동으로 붙음, 커밋·PR 에서 이 번호로 이슈를 연결함
- Labels : 분류 꼬리표 (bug, feature, documentation 등)
- Assignees : 담당자
- 상태 : Open(진행 중) / Closed(완료)

```
예)
#1 회원 기능 만들기
#2 오늘 할 일 정리 (docs)
#3 같은 이메일로 가입하면 오류 화면이 뜸 (bug)
```

- Issue 에서 브랜치 만들기 : 이슈 화면 오른쪽 Development → Create a branch → 브랜치 이름 입력 (예: feature/1-member) → 이슈와 브랜치가 자동으로 연결됨
- 브랜치 이름 규칙 : 종류/이슈번호-이름 → feature/1-member, feature/2-product

```
feature/ = 새 기능 작업
fix/     = 버그 수정
docs/    = 문서 작업
1, 2     = 연결된 이슈 번호 → 브랜치 이름만 봐도 어떤 이슈 작업인지 알 수 있음

Create a branch 후 "Checkout locally" 를 고르면 GitHub 가 명령어를 알려줌
git fetch origin
git checkout feature/1-member
```

### Pull Request (PR)

- Pull Request : 내 브랜치의 변경 내용을 main 에 합쳐 달라고 GitHub 에서 요청하는 것, "내 변경을 당겨(pull) 가 주세요" 라는 뜻
- base : 합쳐질 대상 브랜치 (보통 main)
- compare : 합칠 내 브랜치 (feature/1-member)
- diff : 바뀐 부분, 추가된 줄은 초록 / 삭제된 줄은 빨강
- Review(리뷰) : 팀원이 코드를 보고 댓글을 남기는 것
- 참고 : GitLab 에서는 같은 기능을 Merge Request 라고 부름

```
PR 만드는 순서
1. 브랜치를 push 하면 GitHub 저장소 화면에 "Compare & pull request" 버튼이 뜸
2. base: main ← compare: feature/1-member 확인
3. 제목, 설명 작성 (설명에 Closes #1 처럼 연결할 이슈 적기)
4. Create pull request

PR 화면 탭
Conversation  = 설명, 댓글
Commits       = 이 PR 에 포함된 커밋 목록
Files changed = 바뀐 코드(diff), 줄마다 리뷰 댓글 가능

리뷰 종류
Comment         = 의견만 남김
Approve         = 승인, merge 해도 좋음
Request changes = 수정 요청

Merge pull request 버튼 → main 에 합쳐짐 → Delete branch 버튼으로 브랜치 삭제
```

```
conflict(충돌) = 같은 파일의 같은 부분을 두 브랜치가 다르게 바꿨을 때
                 PR 화면에 "This branch has conflicts" 가 뜨고 merge 버튼이 막힘
                 → 직접 어느 내용을 남길지 고른 뒤 다시 커밋해야 merge 가능
```

### Projects

- Projects : 이슈와 PR 을 모아서 진행 상태별로 정리하는 작업 보드
- 칸반(Kanban) : 카드를 상태별 칸으로 옮기며 일을 관리하는 방식
- 카드 : 이슈나 PR 하나
- 보기 방식 : Board(칸반 보드), Table(표), Roadmap(일정)
- 자동화(Workflows) : 이슈가 닫히면 카드를 자동으로 Done 으로 옮기는 등의 설정
- 여러 저장소의 이슈를 한 보드에 모을 수 있음

```
Todo(할 일)       In Progress(진행 중)     Done(완료)
#3 이메일 오류     #2 상품 목록              #1 회원 기능

Issue   = 할 일 카드 한 장
Project = 그 카드들을 모아서 진행 상황을 한눈에 보는 보드
```

### 커밋 메시지 규칙

- Conventional Commits : "타입: 설명" 형식으로 커밋 메시지를 통일하는 규칙, 기록만 보고도 무슨 작업인지 알 수 있음

```
feat     = 새 기능 추가          → feat: 회원 목록 페이지 추가
fix      = 버그 수정             → fix: 이메일 중복 시 오류 화면 수정
docs     = 문서 수정 (README 등)  → docs: 오늘 할일
style    = 코드 모양만 수정 (띄어쓰기, 세미콜론 등, 동작 변화 없음)
refactor = 동작은 같고 코드 구조만 개선
test     = 테스트 코드
chore    = 설정·패키지 등 기타 작업
```

```bash
git commit -m "docs: 오늘 할일 Closed #2"
# docs:     = 문서 작업
# Closed #2 = 이 커밋이 main 에 들어가면 #2 이슈를 자동으로 닫음
```

- 이슈 자동 닫기 키워드 : close, closes, closed / fix, fixes, fixed / resolve, resolves, resolved + #번호
- 동작 시점 : 커밋이 기본 브랜치(main)에 들어갈 때 닫힘, feature 브랜치에 커밋했다면 PR 이 merge 될 때 닫힘
- PR 설명에 적어도 같은 기능 (Closes #1)

### GitHub CLI (gh)

- gh : GitHub CLI(Command Line Interface), 터미널에서 GitHub 사이트 작업(저장소 만들기, 이슈, PR 등)을 하는 명령어 도구
- git 과 차이 : git 은 버전 관리 프로그램 자체, gh 는 GitHub 사이트 기능을 터미널에서 쓰게 해주는 도구
- 처음 한 번 : gh auth login 으로 내 GitHub 계정 로그인

```bash
gh auth login                       # GitHub 계정 로그인 (처음 한 번)
gh repo create kantproject --private  # GitHub 에 비공개 저장소 만들기 (--public = 공개)
gh browse                           # 지금 폴더의 GitHub 저장소 페이지를 브라우저로 열기
gh issue list                       # 이슈 목록 보기
gh pr create                        # 지금 브랜치로 PR 만들기
```

### 팀 프로젝트 저장소 처음 만들기 (팀장)

```bash
mkdir kant-project-1          # 프로젝트 폴더 만들기 (mkdir = make directory)
cd kant-project-1             # 그 폴더로 이동 (cd = change directory)
git init                      # 이 폴더를 git 저장소로 만들기 (.git 폴더 생성)

curl -o .gitignore https://raw.githubusercontent.com/github/gitignore/main/Node.gitignore
# GitHub 공식 Node.js 용 .gitignore 템플릿을 받아서 .gitignore 파일로 저장

echo "# Kant Project 1" > README.md
# "# Kant Project 1" 글자로 README.md 파일 만들기

gh repo create kantproject --private
# GitHub 에 비공개 저장소 만들기

git remote add origin https://github.com/계정명/kantproject.git
# 내 PC 저장소에 GitHub 저장소 주소를 origin 이라는 이름으로 연결

git add .
git commit -m "feat: Project Init"   # 첫 커밋 (Init = Initialize, 초기 설정)
git push origin main                 # GitHub 의 main 브랜치로 올리기
gh browse                            # 올라갔는지 브라우저로 확인
```

- curl : Client URL, 인터넷 주소의 내용을 받아오는 명령어
- -o 파일명 : 받아온 내용을 그 이름의 파일로 저장 (-o = output)
- raw.githubusercontent.com : GitHub 에 있는 파일의 원본 내용만 주는 주소 (화면 없이 글자만)
- github/gitignore : GitHub 가 만든 언어별 .gitignore 템플릿 모음 저장소 (Node, Python, Java 등)
- echo "글자" > 파일 : echo 는 글자를 출력하는 명령어, > 는 출력을 화면 대신 파일에 저장 (파일이 있으면 덮어씀, >> 는 이어 쓰기)
- git remote add origin 주소 : 원격 저장소(GitHub) 주소를 origin 이라는 별명으로 등록

```
주의
- 폴더 이름(kant-project-1)과 GitHub 저장소 이름(kantproject)은 달라도 되지만 보통 맞춰요
- push 할 때 "src refspec main does not match any" 오류 → 브랜치 이름이 master 라서
  git branch -M main 으로 이름을 바꾼 뒤 push
- git push -u origin main 으로 처음 올리면 다음부터 git push 만 쳐도 됨 (-u = upstream 설정)
- 비공개 저장소는 팀원을 초대해야 접근 가능
  저장소 Settings → Collaborators → Add people → 팀원 GitHub 아이디 입력 → 팀원이 메일로 수락

한 줄로 끝내는 방법 : gh repo create kantproject --private --source=. --remote=origin --push
                    (저장소 생성 + origin 연결 + push 를 한 번에)
```

### 팀 협업 흐름 (팀원)

```bash
# 1. 팀장이 Issue 작성 → Issue 화면에서 브랜치 생성 (feature/1-member, feature/2-product)

# 2. 팀원 : 팀 저장소를 내 PC 로 받기 (처음 한 번)
git clone https://github.com/계정명/kantproject.git
cd kantproject

# 3. 내가 맡은 브랜치로 이동
git fetch origin                    # 새로 생긴 브랜치 정보 받기 (clone 이후에 생긴 브랜치라면 필수)
git checkout feature/1-member       # 내 담당 브랜치로 이동
git branch                          # * feature/1-member 로 바뀌었는지 확인

# 4. 작업 (README.md 수정 → 저장)
git add .
git commit -m "docs: README 회원 기능 설명 추가 Closes #1"
git push                            # GitHub 의 feature/1-member 로 올라감

# 5. GitHub 에서 push 한 팀원이 PR 생성 (base: main ← compare: feature/1-member)
# 6. 다른 팀원이 리뷰 → Approve → Merge → Delete branch

# 7. 모두 main 최신화
git switch main
git pull
```

- git clone 주소 : GitHub 저장소를 통째로 내 PC 에 복사, origin 연결까지 자동
- 내 브랜치에서만 작업 : main 에서 바로 작업하면 팀원 작업과 섞여서 충돌이 나기 쉬움
- git push (브랜치에서) : checkout 으로 가져온 브랜치는 GitHub 브랜치와 이미 연결돼 있어서 git push 만 쳐도 그 브랜치로 올라감
- PR 은 push 한 사람이 생성 : 자기가 한 작업을 설명하고 리뷰를 요청하는 거라서
- merge 후 git pull : 다른 팀원의 작업이 합쳐진 최신 main 을 받아야 다음 작업에서 충돌이 적음

### Slack 연동

```
/github subscribe indiegamemaker/kant-project-1
```

- /github subscribe 소유자/저장소 : Slack 채널에서 그 GitHub 저장소의 알림을 받기 시작하는 명령어
- GitHub 앱(Slack 용) : Slack 워크스페이스에 GitHub 앱이 설치돼 있어야 동작, 비공개 채널은 /invite @GitHub 로 앱을 먼저 초대
- 받는 알림 : 이슈, PR, 커밋, 릴리스 등 저장소에서 생기는 일이 채널에 메시지로 올라옴
- /github unsubscribe 소유자/저장소 : 알림 끄기
- 쓰는 이유 : 팀원이 PR 을 올리거나 이슈가 닫히면 채널에서 바로 확인하고 리뷰할 수 있음









                                

