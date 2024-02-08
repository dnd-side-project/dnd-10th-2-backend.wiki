# 🌿 CI/CD 파이프라인
## 🎯 전체 
![cicd](https://github.com/dnd-side-project/dnd-10th-2-backend/assets/78211281/f8484725-c3f9-4b09-aedb-f85c455e0aea)

## 🚀 동작 흐름
1. 개발자는 개발한 내용을 github에 commit&push를 수행합니다.
2. github action은 사전에 정의된 트리거에 따라 code formatting, testing, deploying 등을 수행합니다.
3. github action에서 deploy가 수행되면 서비스를 사전에 정의된 dockerfile 내용에 맞게 docker image로 빌드하고, image registry (ex. Docker hub, ECR)에 push합니다.
4. 그 후 github action에서 ECS에서 이전에 push docker image를 pull하여 서비스 이미지를 배포합니다. (배포 방법은 ecs에서 제공하는 ec2, fargate 등이 존재함)
5. 그리고 사용자로부터 들어오는 요청은 route 53을 통해 도메인을 제공하고, ALB를 통해 로드 밸런싱을 제공하여, 적절한 서비스에 접속할 수 있도록 합니다.

## ✅ 도입 목적
1. **개발 생산성 향상**: 반복되는 작업은 자동화하자
2. **Elasticity**: 필요한 순간에 필요한 만큼의 자원을 사용할 수 있도록 유연하게 구성하자
3. **통합된 개발 환경**: 팀원 간 개발 환경 차이로 발생하는 테스팅, 배포 비용을 줄이자