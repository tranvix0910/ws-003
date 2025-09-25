---
title: "Triển khai CI/CD"
date: "`r Sys.Date()`"
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

Như vậy là quá trình triển khai ứng dụng trên ArgoCD đã hoàn tất. Ở phần [High Level Design](/2-High-Level-Design/2.2-CI-CD-Pipeline/) chúng ta đã có một workflow để triển khai ứng dụng. Tiếp theo chúng ta sẽ cấu hình CodeBuild để thực hiện các bước trong workflow đó.

Chúng ta sẽ cấu hình file `buildspec.yml`, CodeBuild thông qua file này sẽ thực hiện các stage được cấu hình để thực hiện các bước triển khai.

Các stage chính thực hiện trong Pipeline:

- **Install**: Cài đặt các phụ thuộc cần thiết cho quá trình build như SonarQube CLI, Docker,...

- **Tạo Tag**: Tạo tag mới cho Docker Image theo cấu trúc sau `${COMMIT_TAG}_${COMMIT_HASH}`

- **Code Scan**: Bước này sẽ do SonarQube thực hiện để quét code và đưa ra kết quả phân tích ở Server SonarQube.

- **Đăng nhập vào ECR**: Đăng nhập vào Amazon ECR để đẩy Docker Image lên ECR.

- **Build Docker Image**: Tạo Docker Image với tag mới và đẩy lên Amazon ECR.

- **Push Docker Image**: Đẩy Docker Image lên Amazon ECR.

- **Cập nhật tag image trong file cấu hình (values.yaml)**: Tự động cập nhật image tag mới vào repository chứa Helm charts.

Để thực hiện các bước trên, chúng ta cần cấu hình CodeBuild với các IAM cần thiêt để có thể kết nối đến các dich vụ khác như ECR, Secrets Manager. Chúng ta cần tạo Secret Key ở SonarQube và Github để có thể Commit và gửi report việc quét mã nguồn về SonarQube.

#### Nội dung

1. [Tạo Secret Key](/7-CI-CD/1-Create-Secret-Key/)
2. [Cấu hình IAM cho CodeBuild](/7-CI-CD/2-IAM-CodeBuild/)
3. [Cấu hình CodeBuild](/7-CI-CD/3-CodeBuild/)
4. [Thiết lập file buildspec.yml](/7-CI-CD/4-Buildspec/)
5. [Kiểm tra Pipeline](/7-CI-CD/5-Check-Pipeline/)
6. [Tạo Pipeline cho các Service khác](/7-CI-CD/6-Create-Pipeline/)




