
# Semantic Release Setup Guide

이 가이드는 `semantic-release`를 사용하여 프로젝트의 자동 릴리스를 설정하는 방법을 설명합니다. 이 가이드는 GitHub Actions 및 Personal Access Token (PAT)을 사용하여 GitHub 레포지토리와 통합하는 방법을 포함합니다.

## Prerequisites

- Node.js와 npm이 설치되어 있어야 합니다.
- GitHub 계정과 레포지토리가 있어야 합니다.

## Step 1: 프로젝트 초기화

먼저 프로젝트 디렉토리를 초기화합니다. (이미 초기화되어 있는 경우 이 단계를 건너뛸 수 있습니다.)

```bash
npm init -y
```

## Step 2: Semantic Release 및 필요한 패키지 설치

`semantic-release`와 필요한 플러그인들을 설치합니다.

```bash
npm install --save-dev semantic-release @semantic-release/changelog @semantic-release/commit-analyzer @semantic-release/release-notes-generator @semantic-release/npm @semantic-release/github @semantic-release/exec husky @commitlint/cli @commitlint/config-conventional
```

## Step 3: Personal Access Token (PAT) 생성

1. GitHub에 로그인합니다.
2. 오른쪽 상단의 프로필 사진을 클릭하고 `Settings`를 선택합니다.
3. 왼쪽 사이드바에서 `Developer settings`를 클릭합니다.
4. `Personal access tokens` 메뉴를 클릭하고 `Tokens (classic)`을 선택합니다.
5. `Generate new token` 버튼을 클릭합니다.
6. `repo` (Full control of private repositories) 권한을 포함하여 필요한 권한을 선택합니다.
7. `Generate token` 버튼을 클릭하고, 생성된 토큰을 복사하여 안전한 곳에 저장합니다.

## Step 4: GitHub Actions에 PAT 추가

1. GitHub 레포지토리로 이동합니다.
2. `Settings` -> `Secrets and variables` -> `Actions` -> `New repository secret`을 클릭합니다.
3. `Name`에 `GH_TOKEN`을 입력하고, `Value`에 생성한 토큰을 입력합니다.
4. `Add secret` 버튼을 클릭하여 저장합니다.

## Step 5: Commitlint 설정

프로젝트 루트에 `commitlint.config.js` 파일을 생성하고 다음 내용을 추가합니다.

```javascript
// commitlint.config.js
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'body-max-line-length': [2, 'always', 100],
  },
};
```

## Step 6: Husky 설정

Husky를 초기화하고 Git 훅을 설정합니다.

```bash
npx husky install
npx husky add .husky/commit-msg 'npx --no-install commitlint --edit "$1"'
chmod +x .husky/commit-msg
```

## Step 7: Semantic Release 설정

프로젝트 루트에 `.releaserc` 파일을 생성하고 다음 내용을 추가합니다.

```json
{
  "branches": ["main"],
  "repositoryUrl": "https://github.com/rolroralra/gradle-version-catalog",
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    "@semantic-release/changelog",
    "@semantic-release/npm",
    "@semantic-release/github",
    "@semantic-release/exec"
  ],
  "verifyRelease": {
    "path": "@semantic-release/exec",
    "cmd": "echo \"NEXT_RELEASE_VERSION=${nextRelease.version}\" >> $GITHUB_ENV"
  }
}
```

## Step 8: GitHub Actions 워크플로 설정

프로젝트 루트에 `.github/workflows/release.yml` 파일을 생성하고 다음 내용을 추가합니다.

```yaml
name: Release

on:
  push:
    branches:
      - main

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v2
        with:
          fetch-depth: 0  # Fetch all history for tags

      - name: Install Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '14'

      - name: Install dependencies
        run: npm ci

      - name: Run semantic-release
        env:
          GH_TOKEN: ${{ secrets.GH_TOKEN }}
        run: |
          git remote set-url origin https://x-access-token:${{ secrets.GH_TOKEN }}@github.com/rolroralra/gradle-version-catalog.git
          npx semantic-release
```

## Step 9: 테스트 커밋 및 릴리스 실행

설정이 완료되면, 테스트 커밋을 만들어 `semantic-release`가 제대로 작동하는지 확인합니다.

```bash
git add .
git commit -m "test: commit message for testing semantic-release"
git push origin main
```

이 단계를 따르면 `semantic-release`가 GitHub 레포지토리에 버전 태그를 성공적으로 푸시할 수 있습니다. 추가적인 문제가 발생하면 CI 로그를 확인하여 구체적인 오류 메시지를 확인하고 추가적인 조치를 취합니다.
