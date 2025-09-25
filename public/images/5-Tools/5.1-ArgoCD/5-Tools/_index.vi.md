---
title: "Cài đặt các công cụ cần thiết"
date: "`r Sys.Date()`"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

Trong phần này, chúng ta sẽ tiến hành thiết lập những công cụ quan trọng giúp hoàn thiện môi trường triển khai và giám sát ứng dụng trên **EKS Cluster**. Đây là những thành phần đóng vai trò cốt lõi trong việc:

- Triển khai ứng dụng tự động.
- Quản lý cổng API và bảo mật.
- Phân tích chất lượng mã nguồn.
- Giám sát hệ thống.
- Thu thập và phân tích log.

### Nội dung chi tiết

1. [Cài đặt ArgoCD và triển khai ứng dụng](5.1-ArgoCD/)
2. [Cài đặt và cấu hình Kong Gateway](5.2-Kong/)
3. [Cài đặt SonarQube - phân tích mã nguồn](5.3-SonarQube/)
4. [Cài đặt Monitoring Prometheus và Grafana bằng Helm](5.4-Prometheus/)
5. [Cài đặt ELK Stack - thu thập và phân tích log](5.5-ELK-Stack/)