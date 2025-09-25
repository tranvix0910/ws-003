---
title: "Cài đặt ArgoCD và triển khai ứng dụng"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 5.1 </b> "
---

#### Cài đặt ArgoCD

- Tạo namespace `argocd`

```bash
kubectl create namespace argocd
```

- Cài đặt ArgoCD

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```







