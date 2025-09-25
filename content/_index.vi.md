---
title : "Triển khai Microservices Cloud-Native"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
---
# Triển khai Microservices Cloud-Native với CI/CD và GitOps

#### Tổng quan

Trong buổi Workshop này, bạn sẽ được hướng dẫn triển khai CI/CD một hệ thống ứng dụng theo kiến trúc Microservices, bao gồm Frontend được xây dựng bằng ReactJS và Backend được phát triển bằng Java Spring Boot. Hệ thống được thiết kế với các thành phần tách biệt, giao tiếp với nhau thông qua API Gateway và sử dụng Eureka Server để thực hiện service discovery. Dữ liệu được lưu trữ trong cơ sở dữ liệu PostgreSQL.

API Gateway được triển khai thông qua Kong Gateway một giải pháp mã nguồn mở mạnh mẽ giúp định tuyến, xác thực và kiểm soát truy cập giữa các dịch vụ.

Toàn bộ hệ thống được triển khai trên nền tảng Container Orchestration là Kubernetes, cụ thể là trên AWS Elastic Kubernetes Service (EKS). Việc tạo và cấu hình cụm EKS được thực hiện tự động thông qua công cụ eksctl.

Dự án áp dụng mô hình GitOps với ArgoCD, cho phép đồng bộ hóa trạng thái hạ tầng từ Git và tự động triển khai các thay đổi khi có cập nhật trong repository.

Quy trình CI/CD được thiết lập với AWS CodeBuild, tự động build và kiểm thử mã nguồn, sau đó tạo Docker Image và đẩy lên Amazon Elastic Container Registry (ECR). Để đảm bảo chất lượng mã nguồn và bảo mật, SonarQube được tích hợp vào pipeline để thực hiện phân tích tĩnh mã nguồn (Static Code Analysis), phát hiện các vấn đề về chất lượng và lỗ hổng bảo mật.

#### Yêu cầu để thực hiện Workshop

Mặc dù hệ thống được triển khai với mô hình phức tạp, tuy nhiên bạn sẽ được hướng dẫn chi tiết các triển khai từng thành phần để trở thành một hệ thống hoàn chỉnh.

Yêu cầu để thực hiện Workshop này bao gồm:

- Có tài khoản AWS, GitHub.
- Có kiến thức cơ bản về Docker, Kubernetes, CI/CD, GitOps, Helm.
- Quen thuộc với AWS CLI, eksctl, kubectl, helm.
- Hiểu biết cơ bản về các lệnh Shell và Git.
- Sở hữu tên miền riêng.

#### Thời gian thực hiện

Thời gian ước tính để thực hiện buổi Workshop này là khoảng 4 tiếng.

#### Chi phí

Chi phí ước tính khoảng 3$.

EKS Cluster control plane: $0.10/giờ.

EKS Cluster node group (t3.large): $0.1056/giờ x 3 nodes.

Route 53 Hosted Zone: $0.50/tháng.

Ngoài ra còn các chi phí khác như ECR, ALB, EBS nhưng chi phí này không đáng kể so với chi phí của EKS.

{{% notice warning %}}
Chi phí trên chỉ là ước tính và có thể thay đổi tùy thuộc vào số lượng node và thời gian thực hiện.
{{% /notice %}}

{{% notice note %}}
Nếu bạn đang sử dụng Free Tier hoặc hiện tại AWS đã cung cấp 200$ credit cho bạn, chi phí sẽ thấp hơn.
{{% /notice %}}

#### Github Repository

| Repository | Mô tả |
|----------------|------|
| [Frontend](https://github.com/tranvix0910/shopnow-frontend) | Repository chứa mã nguồn của ứng dụng Frontend được viết bằng ReactJS. |
| [Backend](https://github.com/tranvix0910/shopnow-backend) | Repository này chứa toàn bộ các Service và các công cụ cần thiết của hệ thống Microservices. |
| [User Service](https://github.com/tranvix0910/shopnow-user-service) | Repository chứa mã nguồn của User Service được viết bằng Java Spring Boot. |
| [Product Service](https://github.com/tranvix0910/shopnow-product-service) | Repository chứa mã nguồn của Product Service được viết bằng Java Spring Boot. |
| [Shopping Cart Service](https://github.com/tranvix0910/shopnow-shopping-cart-service) | Repository chứa mã nguồn của Shopping Cart Service được viết bằng Java Spring Boot. |
| [Config Server](https://github.com/tranvix0910/shopnow-config-server) | Repository chứa mã nguồn của Config Server được viết bằng Java Spring Boot. |
| [Discovery Server](https://github.com/tranvix0910/shopnow-discovery-server) | Repository chứa mã nguồn của Discovery Server được viết bằng Java Spring Boot. |
| [Helm Chart Frontend](https://github.com/tranvix0910/shopnow-frontend-config) | Helm Chart để triển khai Frontend của hệ thống. |
| [Helm Chart Backend](https://github.com/tranvix0910/shopnow-backend-config) | Helm Chart để triển khai Backend của hệ thống. |

#### Nội dung

 1. [Giới thiệu](1-Introduce/)
 2. [High Level Design](2-High-Level-Design/)
 3. [Thiết lập AWS Resource](3-AWS-Resource/)
 4. [Cấu hình EKS Cluster](4-EKS-Cluster/)
 5. [Cài đặt các công cụ cần thiết](5-Tools/)
 6. [Triển khai ứng dụng với ArgoCD](6-Application/)    
 7. [Triển khai CI/CD](7-CI-CD/)
 8. [Dọn dẹp Tài nguyên](8-Cleanup/)
