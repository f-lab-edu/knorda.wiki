### 기존 AWS에서 사용했던 방식 (Kubernetes 미사용시)
1. Github Action을 통해 프로젝트 build 후 클라우드 파일 시스템에 업로드
   - 애플리케이션은 빌드 후 Docker image로 패키징
   - AWS S3
2. 이미지를 배포 서버에 다운로드
   - AWS CodeDeploy
3. blue-green 방식으로 신규 이미지를 배포
   - AWS CodeDeploy
   - blue, green 두 컨테이너의 port number를 다르게 하고, nginx로 포워딩되는 포트 number를 교체하는 방식

#### AWS to NCP
- CodeDeploy와 유사한 역할을 하는 것이 sourceDeploy로 보임
- S3 : Object Storage
- 도커 컨테이너 이미지 전용 서비스인 Container Registry 도 사용 가능할 것으로 보임
