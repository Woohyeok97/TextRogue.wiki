## TBD (Trunk Based Development)
소규모 개발팀의 효율적인 협업과 빠르게 시장의 반응을 확인하기 위해 Trunk Based 전략을 채택

<br/>


## 컨벤션
- **작은 단위로 작업**
  - 기능을 작은 단위로 나누어 자주 병합
  - 빠른 개발과 시장 반응을 확인하기 위함

- **병합 전, 최신 main 브랜치 반영**
  - PR 작성 전 최신 main 브랜치를 작업 브랜치에 병합하여 충돌을 방지
  - 효율적인 협업을 위해 작업 브랜치와 main 브랜치의 충돌을 최소화

- **지속적 통합(CI)**
  - 모든 작업 브랜치는 PR 및 테스트 통과 후 main 브랜치에 병합
  - main 브랜치를 항상 동일하고 **'배포 가능한'** 상태로 유지하기 위함


<br/>

## 브랜치 네이밍 컨벤션
- **main 브랜치**
  - 새로운 브랜치 분기의 기준이 되는 소스코드

- **feature 브랜치**
  - 기능추가 작업이 이루어지는 브랜치

- **fix 브랜치**
  - 에러해결 작업이 이루어지는 브랜치

- **refactor 브랜치**
  - 기존 코드의 수정 및 개선 작업이 이루어지는 브랜치

<br/>

## 개발 플로우 예시
### 1. 새로운 작업 브랜치 생성 및 작업
```bash
git switch main
git pull origin main
git switch -c featrue/story-log
// 작업..
```

### 2. 작업 완료 후 병합 준비
```bash
git switch main
git pull origin main // -> 푸시전, 최신의 main 브랜치와 병합하여 충돌을 방지
git switch featrue/story-log
git merge main
```

### 3. 작업 브랜치 푸시
```bash
git add .
git commit -m "Feat: 작업내용"
git push origin feature/login
```

### 4. PR작성 및 테스팅
- 해당 작업에 대한 PR을 작성
- ESLint, Prettier, 빌드 등의 테스팅 CI를 실행 (Github Actions로 자동화됨)
- 이 과정에서 main 브랜치와의 충돌 여부와 배포가 가능한 상태인지 검증

### 5. 코드리뷰 및 main 브랜치 병합
- 테스팅 CI를 통과하고 작성한 PR이 승인되면 main 브랜치와 병합
- 병합된 main 브랜치는 CD를 통해 AWS Elastic Beanstalk에 배포 (Github Actions로 자동화됨)

<br/>
<br/>