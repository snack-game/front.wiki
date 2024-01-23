# Set Up
만약 pnpm이 설치되지 않은경우 아래 명령을 실행
```
npm install -g pnpm
```

```
pnpm install
```

```
pnpm run dev
```

# Git Convention
### commit type
```
feat: 새로운 피처
refactor: 리펙토링
fix: 버그, 에러등
```

### Branch
1. Issue를 템플릿 양식에 따라 작성합니다.
2. `devlop` 개발 브렌치에서 새로운 분기점을 생성합니다.
3. 브렌치 이름은(타입)/(이슈 번호)-(브렌치 이름)의 형식을 따릅니다. 예) feat/112-new-header

### PR
* PR의 제목은 (타입): (내용 요약)의 형식을 따릅니다.

### Merge
* 모든 개발 진행사항은 `develop` 브렌치에 통합됩니다.
* `develop` 브렌치에 Merge 시 `Squash and Merge`를 사용하고
* 새로운 피처가 준비되어 `master` 브렌치에 통합시 `Rebase And Merge`를 사용합니다.

