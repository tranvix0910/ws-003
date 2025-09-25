---
title: "Triển khai ứng dụng với ArgoCD"
date: "`r Sys.Date()`"
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong phần này, chúng ta sẽ sử dụng **ArgoCD** để triển khai tự động toàn bộ hệ thống ứng dụng lên **EKS Cluster**, bao gồm cả tầng dữ liệu, các dịch vụ backend và frontend. Việc triển khai tuân theo mô hình **GitOps**, nơi toàn bộ cấu hình và trạng thái của hệ thống được quản lý thông qua Git, giúp đảm bảo tính nhất quán, dễ theo dõi và dễ rollback.

Việc triển khai được thực hiện theo **thứ tự phụ thuộc hợp lý giữa các thành phần**, nhằm đảm bảo dịch vụ khởi động ổn định, không xảy ra lỗi kết nối khi các thành phần chưa sẵn sàng.

#### Thứ tự triển khai ứng dụng

1. Frontend

2. Discovery Server

3. PostgreSQL

4. Keycloak-MySQL

5. Keycloak

6. User Service

7. Product Service

8. Cart Service

9. API Gateway

Tất cả các dịch vụ trên sẽ được truy cập thông qua **Ingress Controller** với **tên miền tùy chỉnh** được cấu hình sẵn trong Route 53.

#### Workflow

Để đơn giản hóa việc triển khai, toàn bộ quy trình sẽ được chia thành 3 giai đoạn chính:

Triển khai Frontend

- Build image từ mã nguồn giao diện người dùng.

- Push image lên Amazon ECR (Elastic Container Registry).

- Triển khai thông qua ArgoCD bằng Helm Chart.

Triển khai các hệ thống cơ sở dữ liệu

- Bao gồm PostgreSQL, Keycloak-MySQL và Keycloak.

- Sử dụng Kustomize để quản lý và cấu hình deployment các thành phần này.

Triển khai các dịch vụ chính của hệ thống

- Bao gồm các dịch vụ như: Discovery Server, User Service, Product Service, Cart Service và API Gateway.

- Các service sẽ được build image, push lên ECR, sau đó triển khai bằng Helm Chart thông qua ArgoCD.

#### Nội dung

1. [Triển khai Frontend](/6-Application/1-Frontend)

2. [Triển khai hệ thống Database](/6-Application/2-Database)

3. [Triển khai Backend Services](/6-Application/3-Backend-Services)
