---
title: "Dọn dẹp Tài nguyên"
date: "`r Sys.Date()`"
weight: 10
chapter: false
pre: " <b> 10. </b> "
---

Xóa Cluster EKS.

```bash
eksctl delete cluster --name workshop-2-cluster --region ap-southeast-1
```

Xóa ECR Repository.

```bash
aws ecr delete-repository --repository-name shopnow/shopnow-frontend --region ap-southeast-1
aws ecr delete-repository --repository-name shopnow/shopnow-api-gateway --region ap-southeast-1
aws ecr delete-repository --repository-name shopnow/shopnow-config-server --region ap-southeast-1
aws ecr delete-repository --repository-name shopnow/shopnow-discovery-server --region ap-southeast-1
aws ecr delete-repository --repository-name shopnow/shopnow-product-service --region ap-southeast-1
aws ecr delete-repository --repository-name shopnow/shopnow-user-service --region ap-southeast-1
aws ecr delete-repository --repository-name shopnow/shopnow-shopping-cart-service --region ap-southeast-1
```

Xóa IAM Policy ALB Ingress.

```bash
aws iam delete-policy --policy-arn arn:aws:iam::022499043310:policy/AWSLoadBalancerControllerIAMPolicy
```








