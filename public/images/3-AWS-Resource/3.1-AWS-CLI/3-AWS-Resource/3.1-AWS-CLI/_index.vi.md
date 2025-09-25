---
title: "Cài đặt AWS CLI và eksctl"
date: "`r Sys.Date()`"
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

Chúng ta sẽ cài đặt AWS CLI trên các nền tảng khác nhau:

- Linux

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64-2.0.30.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

- MacOS

```bash
sudo ln -s /folder/installed/aws-cli/aws /usr/local/bin/aws
sudo ln -s /folder/installed/aws-cli/aws_completer /usr/local/bin/aws_completer
```

- Windows

```bash
msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi
```

- Sau khi cài đặt thành công, chúng ta có thể kiểm tra bằng lệnh:

```bash
aws --version
```





