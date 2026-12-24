# Git·GitHub 기초 및 협업

## Day 01. Git·GitHub 기초 및 버전 관리

### 오늘 배운 내용

- 깃과 깃허브 기능과 사용방법
- 개발 환경 준비: Git 설치, GitHub 가입·2단계 인증, VS Code 설치, Git 초기 설정
- 터미널 기본 명령어: `pwd`, `ls`, `ls -a`, `cd`, `mkdir`, `code .`
- 로컬 저장소에서 Git 사용하기: `git init` → `git add` → `git commit` (main)
- GitHub 원격 저장소 연결과 `push`, `clone`, `pull`

### 핵심 개념

- **버전 관리**: 파일이 바뀌어 온 과정을 시점별로 기록해 두고, 언제든 그 시점으로 돌아갈 수 있게 하는 것
- **Git**: 버전을 기록하는 프로그램(카메라). 내 컴퓨터에 설치하고, 오프라인에서도 사용 가능
- **GitHub**: Git으로 기록한 저장소를 인터넷에 올려 두고 공유·협업하는 웹사이트(아이클라우드 같은 클라우드 앨범)
- **저장소(Repository, 레포)**: Git이 변경 이력을 기록하는 폴더. `git init` 하면 숨김 폴더 `.git`이 생김
- **Git의 3개 영역**: 작업 폴더 → (`git add`) → 스테이징 영역 → (`git commit`) → 저장소
- **파일 상태**: Untracked(새 파일) / Staged(기록 준비 완료) / Unmodified(기록과 같음) / Modified(기록과 달라짐)
- **커밋(commit)**: 그 순간 저장소 전체의 스냅샷. 작성자, 시간, 메시지, 고유 번호(해시)가 함께 저장됨
- **원격 저장소**: GitHub에 있는 저장소. 별명은 보통 `origin`. push·pull로 주고받는 단위는 파일이 아니라 커밋
- **브랜치(branch)**: 커밋이 쌓이는 작업 줄기. 기본 브랜치는 `main`
- **`.gitignore`**: Git이 무시할 파일을 적는 파일. 비밀값(`.env`), 민감한 데이터, 대용량 파일은 올리지 않기
- **마크다운(.md)**: `#`, `-`, `**` 같은 기호로 제목·목록·굵은 글씨를 표시하는 글쓰기 형식

### 실습 내용

- 터미널로 `sesac/git-practice` 폴더 만들기
- `git init`으로 저장소 만들고 `about-me.md` 첫 커밋 만들기
- GitHub에 `git-practice` 저장소를 만들고 `git remote add origin` → `git push origin main`
- 포트폴리오 템플릿으로 저장소를 만들고 `git clone` → README 수정 → push
- GitHub 웹에서 README를 고친 뒤 역으로 `git pull origin main`으로 내 컴퓨터 깃에 반영하기

### 새롭게 알게 된 점

- Git과 GitHub는 서로 다른 것. Git은 내 컴퓨터에서 기록하는 프로그램이고, GitHub는 그 기록을 인터넷에 올려 공유하는 서비스
- 왜 쓰는지: 되돌리기, 변경 내용 비교, 누가·언제·왜 바꿨는지 기록, 팀원과 함께 작업, 백업, 포트폴리오(GitHub가 곧 이력서)
- 어떻게 활용하는지: 파일 수정 → `git add` → `git commit` → `git push` 순서로 기록하고 올림
- 파일을 저장한 뒤 습관적으로 `git status`로 상태를 확인하면 좋음
- `git add .`은 현재 폴더의 모든 변경을 스테이징함
- 터미널에서는 명령어와 옵션 사이에 띄어쓰기가 필수 (예: `ls -a`, `cd ..`)
- push 전에는 꼭 pull로 최신 내용을 먼저 받아야 함 (작업 시작 전 pull, push 전에도 pull)
- 커밋 메시지는 `유형: 변경 내용` 형식으로 구체적이고 짧게 작성 (예: `docs: 자기소개 파일 작성`)

### 어려웠던 점

- Git, GitHub, 터미널 모두 처음 써 봐서 아직 익숙하지 않아 전반적으로 어려웠다.
- 그래도 오늘 배운 명령어들은 이해가 되는 정도라 나름 할 만했다.

### 추가로 공부할 내용git

- 터미널에서 명령어를 직접 입력하는 것에 익숙해지기
- `pwd`, `ls`, `cd`, `mkdir` 같은 기본 명령어와 add → commit → push 흐름을 반복해서 손에 익히기
