---
title : "AWS Architecture"
date :  "`r Sys.Date()`" 
weight : 1 
chapter : false
pre : " <b> 2.1. </b> "
---

ShopNow áp dụng kiến trúc microservices và được triển khai toàn bộ trên Amazon EKS nhằm tận dụng khả năng mở rộng, quản lý và tính sẵn sàng cao của Kubernetes trên AWS.

Các thành phần frontend và backend của hệ thống được đóng gói dưới dạng Helm Chart, giúp chuẩn hóa quá trình triển khai và dễ dàng quản lý phiên bản. Việc triển khai các thành phần này lên EKS được tự động hóa thông qua ArgoCD, đảm bảo tính nhất quán và khả năng kiểm soát cấu hình theo GitOps. Bên cạnh đó, cơ sở dữ liệu PostgreSQL được triển khai riêng biệt bằng Kustomize.

#### AWS EKS (Elastic Kubernetes Service)

AWS EKS là một dịch vụ Kubernetes được quản lý hoàn toàn (managed Kubernetes service) do Amazon Web Services cung cấp. Nó cho phép bạn triển khai, quản lý và mở rộng (scale) các ứng dụng container hóa mà không cần tự vận hành control plane của Kubernetes.

Nếu bạn muốn triển khai Kubernetes trên môi trường on-premise hoặc EC2 thủ công, bạn phải:

- Cài đặt và cấu hình Kubernetes control plane (API server, etcd, scheduler...)

- Quản lý bảo mật, cập nhật, scaling

- Cấu hình networking (CNI, LoadBalancer, DNS...)

- Tích hợp với IAM, logging, monitoring, autoscaling...

AWS EKS loại bỏ các bước thủ công này bằng cách tự động triển khai và vận hành control plane theo tiêu chuẩn high availability và bảo mật.

EKS tích hợp chặt chẽ với các dịch vụ AWS khác như IAM (quản lý quyền truy cập), VPC (mạng), CloudWatch (giám sát), và ALB (Load Balancer), mang lại khả năng vận hành linh hoạt, bảo mật và mở rộng. Ngoài ra, EKS hỗ trợ đầy đủ các công cụ phổ biến như kubectl, Helm, ArgoCD, giúp dễ dàng tích hợp vào quy trình CI/CD và GitOps. Đây là một lựa chọn lý tưởng để triển khai các ứng dụng container hóa quy mô lớn trên nền tảng đám mây.

#### AWS EKS Components

EKS gồm 2 thành phần chính:

**Control Plane (được AWS quản lý)**

- Bộ não của Kubernetes, vận hành toàn bộ hoạt động của cluster. Bao gồm các thành phần: Kubernetes API server, etcd (storage), controller manager, scheduler.

- Được triển khai trên nhiều Availability Zones (AZ) → Đảm bảo high availability (HA).

- AWS chịu trách nhiệm vận hành, cập nhật, và bảo mật các thành phần này.

**Worker Nodes (do bạn quản lý hoặc dùng AWS Fargate)**

- Là các EC2 instances hoặc serverless pods (Fargate) chạy ứng dụng thực tế, các container (pod) được chạy trên các node này.

- Có thể tạo thủ công hoặc bằng eksctl.

- Kết nối với control plane thông qua kubelet.

- Container runtime: Chạy container (thường là containerd)

- CNI plugin: Thiết lập mạng cho pod (dùng Amazon VPC CNI)

#### eksctl

EKS được triển khai bằng cách sử dụng cộng cụ **eksctl**. eksctl là một dòng lệnh (CLI) đơn giản và mạnh mẽ để tạo, quản lý và vận hành các Amazon EKS (Elastic Kubernetes Service) cluster trên AWS. Với eksctl việc tạo cluster được thực hiện dễ dàng và nhanh chóng hơn.







