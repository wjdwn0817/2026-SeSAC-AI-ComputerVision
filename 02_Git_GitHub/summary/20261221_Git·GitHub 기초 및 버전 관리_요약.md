# Git·GitHub 기초 및 버전 관리 — 요약

> 원본: `20261221_Git·GitHub 기초 및 버전 관리.pdf` (72쪽)

---

## 1. 버전 관리와 Git·GitHub 이해

### 1.1 왜 버전 관리가 필요할까?
- `보고서_최종_진짜최종(1).docx` 문제: 이름만 바꿔 저장하면 최신본, 변경 내용, 변경한 사람을 알 수 없다.
- 코드는 하루에도 수십 번 고친다. "어제는 됐는데 오늘은 안 되는" 일이 반드시 생긴다.
- **버전 관리(Version Control)**: 파일이 바뀌어 온 과정을 시점별로 기록하고, 언제든 그 시점으로 돌아갈 수 있게 하는 것. 비유하면 **사진 찍기**다.
- 버전 관리를 쓰면 폴더에는 파일 하나만 남고, 지난 버전은 기록(사진첩)에 보관된다.

| 할 수 있는 일 | 효과 |
|---|---|
| ⏪ 되돌리기 | 잘 되던 시점으로 바로 복귀 |
| 🔍 비교하기 | 어떤 줄이 바뀌었는지 한눈에 확인 |
| 🙋 누가·언제·왜 | 기록마다 작성자·시간·이유가 남음 |
| 🔀 함께 작업 | 동시에 작업하고 나중에 합치기 |
| 🧪 안전한 실험 | 원본은 두고 새 시도 가능 |
| ☁️ 백업 | 원격에 올려 두면 새 컴퓨터에서 이어서 작업 |

### 1.2 Git과 GitHub
- **Git**: 가장 널리 쓰이는 버전 관리 프로그램. 내 컴퓨터에 설치하고, 인터넷 없이도 동작하며, 무료다. 비유하면 📷 **카메라**.
  - 2005년 리누스 토르발스(리눅스 개발자)가 만들었다. 여러 사람이 동시에 작업하는 상황을 위해 설계됐다.
  - 특징: 빠르다 / 모두가 전체 기록을 가진다 / 무료다.
- **GitHub**: Git 기록을 인터넷에 올려 공유·협업하는 웹사이트. 비유하면 ☁️ **클라우드 앨범**.
  - 2008년 시작, 2018년 마이크로소프트가 인수했다. 1억 명 이상의 개발자가 쓴다.

| | Git | GitHub |
|---|---|---|
| 정체 | 프로그램 | 웹사이트(서비스) |
| 위치 | 내 컴퓨터 | 인터넷 (github.com) |
| 인터넷 | 없어도 됨 | 필요 |
| 하는 일 | 변경 기록, 되돌리기 | 백업, 공유, 협업, 포트폴리오 |

> GitHub를 쓰려면 먼저 Git을 알아야 한다. 그래서 Git → GitHub 순서로 배운다.

### 1.3 AI 개발자와 Git·GitHub
- AI 개발은 실험의 연속이라 "제일 잘 됐던 그때"로 돌아가야 할 일이 많다.
- 전 세계 AI 기술과 코드는 대부분 GitHub에 공개된다.
- AI 서비스는 팀으로 만든다. 누가 무엇을 바꿨는지 기록하고 합치는 도구가 필요하다.
- AI가 코드를 잘못 고쳐도 Git 기록이 있으면 한 번에 되돌릴 수 있다.
- **GitHub가 곧 이력서다.** 채용에서 GitHub 주소를 자주 요구한다.
- 오늘 만드는 저장소가 과정 끝에 포트폴리오 GitHub 주소의 첫 페이지가 된다. 이후 Pull Request, 코드 리뷰, Issues로 팀 협업을 배운다.

---

## 2. 개발 환경 준비

### 2.1 Git 설치
- 설치 여부 확인: `git --version`
- **Windows**: https://git-scm.com/install/windows 에서 설치 파일을 받는다. 주요 권장 설정:
  - Default editor → **Visual Studio Code**
  - Initial branch name → **Override → `main`**
  - PATH → Git from the command line and also from 3rd-party software
  - Line ending → Checkout Windows-style, commit Unix-style
  - git pull 기본 동작 → Default (fast-forward or merge)
  - Credential helper → Git Credential Manager
  - 실험 기능(experimental options) → 체크 해제
- **macOS**: Homebrew(https://brew.sh/) 설치 후 `brew install git`

### 2.2 GitHub 가입
- https://github.com → Sign up
- **Username = 내 GitHub 주소** (`github.com/사용자이름`)이고 이력서에 들어가므로 신중히 정한다.
- **2단계 인증(2FA)** 필수: 프로필 → Settings → Password and authentication → Enable two-factor authentication

### 2.3 VS Code 설치
- https://code.visualstudio.com/
- Microsoft의 무료 에디터. 파일 편집, 터미널, Git, Markdown 미리보기를 한 화면에서 다룬다.
- **Markdown(.md)**: `#` 제목, `-` 목록, `**굵게**` 같은 기호로 서식을 표시하는 글쓰기 형식. GitHub의 `README.md`도 Markdown이다.
- 터미널 열기: 메뉴 터미널 → 새 터미널, 또는 ``Ctrl + ` ``
- 기본 터미널을 **Git Bash**로 바꾸면 macOS와 같은 명령어를 쓸 수 있다: `Ctrl+Shift+P` → Select Default Profile → Git Bash

### 2.4 터미널 첫걸음
- 터미널은 마우스로 하던 일을 글자로 명령하는 창이다. `~`는 홈 폴더를 뜻한다.

| 명령 | 뜻 |
|---|---|
| `pwd` | 현재 위치 확인 |
| `ls` / `ls -a` / `ls -al` | 폴더 내용 보기 / 숨김 파일 포함 / 자세히 |
| `cd 폴더` / `cd ..` / `cd ~` | 이동 / 상위 폴더 / 홈 폴더 |
| `mkdir 이름` | 폴더 만들기 |
| `clear` | 화면 정리 |
| `Ctrl + C` | 멈춘 명령 중단 |
| `q` | `:`이나 `(END)` 화면에서 나가기 |
| `code .` | 현재 폴더를 VS Code로 열기 |
| `↑` | 이전 명령 다시 쓰기 |

- ⚠️ 폴더 이름에는 **한글과 띄어쓰기를 쓰지 않는다**. 영문 소문자와 `-`를 쓴다.
- 실습: `~/sesac/git-practice` 폴더를 만든다.

### 2.5 Git 초기 설정 (컴퓨터마다 한 번)
```bash
git config --global user.name "Hong Gildong"
git config --global user.email "hong@example.com"   # GitHub 가입 이메일과 같게
git config --global init.defaultBranch main
git config --global pull.rebase false               # pull 시 merge 방식
git config --global --list                          # 설정 확인
```
- `--global`: 이 컴퓨터의 모든 저장소에 적용된다.
- ⚠️ 이메일이 GitHub 가입 이메일과 다르면 내 커밋으로 인정되지 않아 잔디(활동 기록)가 채워지지 않는다.

---

## 3. 내 컴퓨터에서 Git 사용하기

### 3.1 저장소 만들기
- **저장소(Repository, repo)**: Git이 변경 이력을 기록하는 폴더.
- `git init`을 실행하면 숨김 폴더 `.git`이 생긴다. 이 폴더가 모든 기록이 보관되는 앨범이다. `.git`이 있으면 Git 저장소, 없으면 그냥 폴더다.

### 3.2 Git의 3개 영역

| 영역 | 비유 |
|---|---|
| 🖊️ 작업 폴더 (Working Directory) | 과제를 쓰고 고치는 책상 |
| 📥 스테이징 영역 (Staging Area) | 제출할 과제를 골라 두는 곳 |
| 🗄️ 저장소 (Repository) | 제출한 과제와 이력을 보관하는 곳 |

**파일 상태 흐름**: `Untracked` → (`git add`) → `Staged` → (`git commit`) → `Unmodified` → (수정) → `Modified` → (`git add`) → `Staged` …

| 상태 | 의미 | VS Code 표시 |
|---|---|---|
| Untracked | 아직 추적하지 않는 새 파일 | U |
| Modified | 마지막 커밋 이후 변경됨 | M |
| Staged | 다음 커밋에 포함하도록 선택됨 | 스테이징된 변경 사항 |
| Unmodified | 마지막 커밋과 같음 | 표시 없음 |
| Deleted | 추적하던 파일이 삭제됨 | D |

### 3.3 첫 커밋 만들기
```bash
git status                       # 현재 상태 확인
git add test.md                  # 특정 파일 스테이징 (git add . = 전체)
git commit -m "테스트 파일 추가"   # 버전으로 기록
```
- **커밋(commit)**: 그 순간 저장소 전체의 스냅샷. 커밋 하나에 담기는 정보는 파일 내용, 작성자 이름·이메일, 시간, 메시지, 이전 커밋, **고유 번호(해시)**다.
- 해시는 커밋의 "주민등록번호"다. 40자리이고 보통 앞 7자리만 쓴다.
- 성공하면 마지막 `git status`에 `nothing to commit, working tree clean`이 나온다.

### 3.4 이력 살펴보기
- `git log`: 커밋 기록을 본다. `git log --oneline`은 한 줄 요약이고, 실무에서 더 많이 쓴다.
- `git diff`: 마지막 커밋 이후 바뀐 내용을 본다. `+`로 시작하는 초록 줄이 추가된 줄이다.
- `git diff 커밋A 커밋B`: 두 커밋을 비교한다. 해시는 앞 4~7자리만 써도 된다.
- **Git Graph** 확장(mhutchie)을 설치하면 커밋 기록을 그래프로 볼 수 있다.

### 3.5 좋은 커밋 습관
- 하루치를 한 번에 커밋하지도, 글자 하나마다 커밋하지도 않는다. **"한 문장으로 설명할 수 있는 변경" 하나마다** 커밋한다.
- 메시지 형식은 `유형: 변경 내용`이다.

| 유형 | 의미 | 예시 |
|---|---|---|
| feat | 새 기능 | feat: 회원가입 기능 추가 |
| fix | 오류 수정 | fix: 로그인 오류 수정 |
| docs | 문서 | docs: 자기소개 파일 작성 |
| style | 동작과 무관한 서식 변경 | style: 들여쓰기 정리 |
| refactor | 기능 변경 없는 구조 개선 | refactor: 중복 코드 정리 |
| test | 테스트 코드 | test: 로그인 테스트 추가 |
| chore | 설정·빌드 등 기타 | chore: 개발 환경 설정 |

- 좋은 메시지 규칙: ① 무엇을 했는지 구체적으로 ② 짧게 한 줄(50자 이내) ③ 6개월 뒤의 나나 처음 보는 팀원도 이해할 수 있게.

---

## 4. 되돌리기와 .gitignore

### 4.1 되돌리기 기초

| 하고 싶은 일 | 명령어 |
|---|---|
| 파일 수정 취소 | `git restore 파일명` / `git restore .` |
| `git add` 취소 | `git restore --staged 파일명` / `git restore --staged .` |
| 마지막 커밋 메시지 수정 | `git commit --amend -m "새 메시지"` |
| 마지막 커밋 취소, 변경 유지 | `git reset --soft HEAD~1` |
| 마지막 커밋 취소, 스테이징도 취소 | `git reset HEAD~1` |
| 마지막 커밋과 변경 사항까지 삭제 | `git reset --hard HEAD~1` |
| 특정 커밋 취소 (취소 커밋 생성) | `git revert 커밋번호` |

### 4.2 .gitignore
- **올리면 안 되는 파일**
  - 🔒 비밀값: 비밀번호 메모, API 키, `.env`
  - 🏥 민감 데이터: 환자 데이터, 기업 제공 데이터 (법적·윤리적 문제)
  - 📦 대용량: 데이터셋, 학습된 모델. 모든 버전이 보관되어 저장소가 커지고(200MB × 5번 커밋 ≈ 1GB), clone·pull이 느려지며, diff로 비교할 수 없다.
  - 🗑️ 자동 생성 파일: `.DS_Store`, `Thumbs.db`
- 공개 저장소는 전 세계에 노출되고, **파일을 지워도 과거 커밋에는 남는다**.
- **원칙**: 코드와 문서는 GitHub에 올린다. 데이터와 모델은 `data/`, `models/`에 두고 `.gitignore`로 제외한다. 데이터를 받는 방법은 `README.md`에 안내한다.
- 작성법 (저장소 최상위에 `.gitignore`, 한 줄에 패턴 하나):
  ```
  test.md      # 특정 파일
  *.csv        # 확장자 패턴
  data/        # 폴더 전체
  ```
- ⚠️ `.gitignore`는 **아직 추적하지 않는 파일에만** 효과가 있다. 이미 커밋한 파일은 아래처럼 추적에서 뺀다(로컬 파일은 유지된다).
  ```bash
  git rm --cached test.md
  git commit -m "개인 메모 파일을 추적 대상에서 제외"
  ```
  과거 커밋에는 여전히 남으므로, **저장소를 만들자마자 `.gitignore`부터 만드는 습관**이 중요하다.

---

## 5. GitHub 원격 저장소와 포트폴리오 시작하기

### 5.1 원격 저장소 이해하기

| | 💻 로컬 저장소 | ☁️ 원격 저장소 |
|---|---|---|
| 비유 | 휴대폰 갤러리 | 클라우드 앨범 |
| 위치 | 내 컴퓨터 | GitHub |
| 작업 | 편집, add, commit | 보관, 공유, 협업 |

- 올리기는 `push`, 내려받기는 `pull` / `clone`이다.
- 💡 주고받는 단위는 **커밋**이다. 커밋하지 않은 변경은 올라가지 않는다.

### 5.2 내 저장소를 GitHub에 올리기 (push)
1. GitHub에서 **+ → New repository**: 이름 `git-practice`, Public, README·.gitignore·license는 **체크하지 않음**.
   - Public: 누구나 볼 수 있다(포트폴리오용). Private: 나와 초대한 사람만 볼 수 있다(기업 프로젝트용).
2. 로컬 저장소와 연결하고 올린다.
   ```bash
   git remote add origin https://github.com/사용자명/git-practice.git
   git remote -v            # 연결 확인
   git push origin main     # main 브랜치의 커밋을 origin에 올리기
   ```
   - `origin`: 원격 저장소 주소의 관례적인 별명.
   - **브랜치(branch)**: 커밋이 쌓이는 작업 줄기. 기본값은 `main`이다.
3. 처음 push할 때는 **브라우저 로그인 → Authorize**로 인증한다. 비밀번호 입력 창이 뜨면 **PAT(Personal Access Token)**를 발급한다.
   - Settings → Developer Settings → Personal access tokens → Tokens (classic) → Generate new token → `repo` 체크
   - ⚠️ 토큰은 다시 볼 수 없으니 안전한 곳에 보관한다.
4. 웹에서 확인: `.gitignore`로 제외한 파일은 보이지 않는다. **N Commits**를 누르면 변경 내역을 볼 수 있다.

### 5.3 원격 저장소 가져오기 (clone)
- `git clone`은 기록(`.git`)과 origin 연결까지 통째로 복사한다. 그래서 `git init`이나 `git remote add` 없이 바로 push할 수 있다.
- 포트폴리오 만들기 흐름: 템플릿에서 **Use this template**으로 `portfolio` 저장소(Public) 생성 → **Code → HTTPS 주소 복사** → clone
  ```bash
  cd ~/sesac
  git clone 복사한주소
  cd portfolio
  ```
- ⚠️ clone은 반드시 `~/sesac`에서 한다. 다른 저장소 안에서 하면 저장소가 중첩되어 꼬인다.
- `README.md`의 Growth Log(Before)를 채운 뒤 add → commit → `git push origin main`.

### 5.4 GitHub와 내 컴퓨터 맞추기 (pull)
- GitHub 웹에서도 ✏️(Edit this file) → **Commit changes**로 직접 수정할 수 있다.
- 웹에서 생긴 커밋을 내려받는 방법:
  ```bash
  git fetch origin main   # 최신 커밋 정보만 가져옴 (파일에 반영 X)
  git pull origin main    # 가져와서 파일에 반영
  ```
- ⚠️ 받지 않은 원격 커밋이 있는 상태에서 push하면 **거절**된다. 습관처럼 **`pull → 작업 → … → pull → push`** 순서를 지킨다.
- 충돌 해결은 이후 심화 과정(「Git·GitHub 협업 및 버전 관리 실무」)에서 배운다.

---

## 6. 마무리

### 오늘 배운 명령어 총정리

| 하고 싶은 일 | 명령어 |
|---|---|
| 초기 설정 (한 번) | `git config --global user.name / user.email` |
| 저장소 만들기 | `git init` |
| GitHub 저장소 내려받기 | `git clone 주소` |
| 상태 보기 | `git status` |
| 바뀐 내용 보기 | `git diff` |
| 커밋할 파일 고르기 | `git add 파일` / `git add .` |
| 기록 남기기 | `git commit -m "메시지"` |
| 기록 보기 | `git log --oneline` |
| 수정 되돌리기 (커밋 전) | `git restore 파일` / `git restore .` |
| add 취소 | `git restore --staged 파일` / `.` |
| 방금 커밋 고치기 (push 전) | `git commit --amend -m "메시지"` |
| 커밋 취소 | `git reset [--soft / --hard] HEAD~1` |
| 예전 커밋 취소 | `git revert 커밋번호` |
| GitHub 주소 등록 | `git remote add origin 주소` |
| GitHub에 올리기 | `git push origin main` |
| GitHub에서 받기 | `git pull` |

### 매일의 루틴
📚 수업 → 📝 학습 내용 정리 → ✏️ 파일 수정 → `add` → `commit` → `push`

- 하루 기록은 짧아도 된다. 새로 알게 된 것, 실습한 것, 어려웠던 것을 남긴다.
- 매일 쌓인 기록은 수료할 때 **나의 성장 과정을 보여 주는 포트폴리오**가 된다.
