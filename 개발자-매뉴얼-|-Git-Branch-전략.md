# 🌿 Git Branch 전략

## 🎯 전체 구조

- `main`: 라이브 서버에 Product로 출시되는 브랜치입니다.
- `develop`: 다음 출시 버전을 대비하여 개발하는 브랜치입니다. (후에 `main` 브랜치에 merge)
- `feat`: 개별 기능 개발 브랜치입니다. (후에 `develop` 브랜치에 merge)

![image](https://github.com/dnd-side-project/dnd-10th-2-backend/assets/78211281/d5bd35c9-fdf7-4bf7-8dc3-55cc57d3a880)

## 🚀 작업 흐름

1. **`feat` 브랜치 : 기능 개발**
    - `develop` 브랜치에서 분기하여 `feat` 브랜치를 생성합니다 (예: `feat/new-login`).
    - 각 기능 단위별로 작업을 진행합니다.
    - Pull Request (PR) 및 코드 리뷰를 수행합니다.
    - Testing과 Formatting은 자동화되어 수행됩니다.

2. **개발 완료 (`develop` 브랜치)**
    - `feat` 브랜치의 개발이 완료되면 `develop` 브랜치로 merge합니다.
    - 개발 중인 다음 버전의 기능들이 `develop` 브랜치에 모입니다.

3. **출시 준비 (`main` 브랜치)**
    - 배포할 준비가 되면 `develop` 브랜치에서 `main` 브랜치로 PR을 수행합니다.
    - `main` 브랜치로의 merge는 다음 버전 출시 준비를 의미합니다.
    - 버전 태그가 커밋에 존재하지 않는 경우, 실제 출시는 진행되지 않습니다.

4. **출시 (`main` 브랜치)**
    - 버전 태그가 커밋에 존재하는 경우, 해당 커밋은 실제 Product로 출시됩니다.
    - 출시된 제품은 라이브 서버에 배포됩니다.