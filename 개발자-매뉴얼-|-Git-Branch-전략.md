# 프로젝트 코딩 컨벤션

## 기본 가이드라인

Google의 [Java Style Guide](https://google.github.io/styleguide/javaguide.html)를 기반으로 합니다.
하지만, 다음과 같은 몇 가지 사항들을 수정하여 적용하고 있습니다.

- **라인의 최대 길이**: 100에서 120으로 변경
- **들여쓰기(indentation)**: 2 공백에서 4 공백으로 변경
- **여러 줄 정렬(Align when multiline)**: 여러 줄에 걸친 코드에 수직 정렬 적용

## Spring 프레임워크 네이밍 컨벤션

팀에서 정한 Spring 프레임워크의 맞춤형 네이밍 규칙을 채택하고 있습니다.
자세한
내용은 [Wiki - Spring Naming Convention](https://github.com/dnd-side-project/dnd-10th-2-backend/wiki/Spring-Framework-Naming-Conventions.md)
에서 확인하실 수 있습니다.

## 추가 정보

이 문서 외에도 프로젝트에 관한 더 많은 정보와 자료는 프로젝트의 [Wiki](https://github.com/dnd-side-project/dnd-10th-2-backend/wiki)에서 찾아보실 수 있습니다.

---

# 🌿 Git Branch 전략

## 🎯 전체 구조

- `main`: 라이브 서버에 Product로 출시되는 브랜치입니다.
- `develop`: 다음 출시 버전을 대비하여 개발하는 브랜치입니다.
- `feat`: 개별 기능 개발 브랜치입니다.

![image](https://github.com/dnd-side-project/dnd-10th-2-backend/assets/78211281/d5bd35c9-fdf7-4bf7-8dc3-55cc57d3a880)

## 🚀 작업 흐름

1. **`feat` 브랜치 : 기능 개발**
    - `develop` 브랜치에서 분기하여 `feat` 브랜치를 생성합니다 (예: `feat/new-login`).
    - 각 기능 단위별로 작업을 진행합니다.
    - Pull Request (PR) 및 코드 리뷰를 수행합니다.
    - Testing과 Formatting은 자동화되어 수행됩니다.

2. **`develop` 브랜치: 개발 완료**
    - `feat` 브랜치의 개발이 완료되면 `develop` 브랜치로 merge합니다.
    - 개발 중인 다음 버전의 기능들이 `develop` 브랜치에 모입니다.

3. **`main` 브랜치: 출시 준비**
    - 배포할 준비가 되면 `develop` 브랜치에서 `main` 브랜치로 PR을 수행합니다.
    - `main` 브랜치로의 merge는 다음 버전 출시 준비를 의미합니다.
    - 버전 태그가 커밋에 존재하지 않는 경우, 실제 출시는 진행되지 않습니다.

4. **`main` 브랜치: 출시**
    - 버전 태그가 커밋에 존재하는 경우, 라이브 서버에 배포되어 실제 Product로 출시됩니다.
