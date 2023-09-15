## 커밋 컨벤션

### 커밋 메시지

* 가능한 한글로 작성
* 세부적으로 커밋 작성
* `prefix: 내용` 형식으로 작성
  * 50자 이내로 작성한다.
  * header에만 작성한다.

### 커밋 메시지 prefix

Prefix | 내용
-- | --
feat | 새로운 기능을 추가할 경우
fix | 기능을 수정한 경우
docs | 문서에 관련된 모든 것을 한 경우(생성, 수정, etc...)
style | 코드 포맷(세미 콜론, prettier) 수정한 경우
refactor | 프로덕션 코드 리팩토링(변수명 개선 등)
chore | 빌드 태스크 업데이트, 패키지 매니저 설정 (실제 production 코드 변경은 없음) ex. package.json 변경

## Git 모델

### Github flow

![image](https://github.com/prgrms-fe-devcourse/FEDC4_Campers_Jaeho/assets/66409882/3c8070d5-b2d7-48bc-ab5d-7999af1d974c)

### Github

1. 원본(upstream) 레포 Fork → 개인 레포(origin)
2. 로컬에서 git clone 후 main 브랜치를 기준 작업 브랜치를 만들어 진행
  * 작업 브랜치 이름 규칙
    * [prefix/이슈_번호-작업_사항(kebab-case로 명명)]
3. 작업 완료시 개인 레포(origin)으로 push
  * git push origin 작업 브랜치
    * ex) git push origin featre/10-initial-setting
4. 개인 레포(origin)에서 원본 레포(upstream)로 PR 제출
  * 작업 브랜치명: feature/11-login-button
  * PR시 : main ← feature/login-button
5. PR merge가 된 이 후 local에서 다음과 같은 동작을 실행하여 최신화한다.
  * `git pull upstream main`
  * `git push origin main`
![image](https://github.com/prgrms-fe-devcourse/FEDC4_Campers_Jaeho/assets/66409882/f0c9e635-eb8e-4c44-9987-c1bf0293b066)
5단계에 명시된 `git push origin main` 대신 `Sync fock` 버튼을 눌러서 `Update branch`도 가능하다.
6. merge가 된 branch는 삭제한다.
### Issue, PR

#### Issue

* Issue 제목 작성시 `refactor`, `bug`, `feat`가 존재하는데 이슈의 주요한 것을 선택해 작성한다.(fix, chore의 경우 feat 템플릿을 사용하로독 한다)
* 체크박스에 할 일 목록들이 있는데 최대한 세부적으로 작성하도록 한다.

#### PR

* Issue의 제목과 PR의 제목을 일치 혹은 동일한 의미를 가지게 작성한다.
* Issue에 있던 할 일 목록들과 매칭이 되게 작성한다.(꼭 일치하는 것이 아닌 흐름을 일치하게 한다)

#### git fetch -p

git fetch -p 명령어는 Git에서 사용되며, 다음과 같은 역할을 합니다:

git fetch: 원격 저장소에서 로컬로 최신 변경 사항을 가져오는 명령어입니다. 이 명령을 실행하면 원격 저장소의 최신 데이터를 로컬 저장소로 가져올 수 있습니다.

-p 또는 --prune: 이 옵션은 로컬 저장소에 더 이상 존재하지 않는 원격 브랜치를 제거합니다. 원격 저장소에서 브랜치가 삭제되었거나 더 이상 존재하지 않는 경우, 로컬 저장소에서도 이와 관련된 정보를 제거하는 역할을 합니다. 이렇게 하면 로컬 저장소가 최신 상태를 유지하고 불필요한 정보가 축적되지 않습니다.