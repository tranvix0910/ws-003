---
title: "Logging tập trung với ELK Stack"
date: "`r Sys.Date()`"
weight: 9
chapter: false
pre: " <b> 9. </b> "
---

Trong chương này, bạn sẽ được hướng dẫn triển khai hệ thống logging tập trung sử dụng ELK Stack (Elasticsearch, Logstash, Kibana) cho ứng dụng Microservices trên Amazon EKS. ELK Stack là giải pháp mạnh mẽ và phổ biến nhất hiện nay để thu thập, xử lý, lưu trữ và trực quan hóa log từ các container và ứng dụng trong môi trường Kubernetes.

ELK Stack bao gồm ba thành phần chính:

- **Elasticsearch**: Công cụ tìm kiếm và phân tích phân tán được xây dựng trên Apache Lucene, có khả năng lưu trữ, tìm kiếm và phân tích dữ liệu với quy mô lớn theo thời gian thực. Elasticsearch hỗ trợ đa ngôn ngữ, hiệu suất cao và tài liệu JSON không cần schema.

- **Logstash**: Công cụ thu thập dữ liệu nguồn mở cho phép thu thập dữ liệu từ nhiều nguồn khác nhau, chuyển đổi và gửi đến đích mong muốn. Với các bộ lọc được tích hợp sẵn và hỗ trợ hơn 200 plugin, Logstash giúp dễ dàng xử lý và chuẩn hóa log từ các nguồn khác nhau.

- **Kibana**: Giao diện trực quan hóa dữ liệu mã nguồn mở, được đặc biệt hóa cho việc làm việc với lượng dữ liệu lớn và thời gian thực. Kibana cung cấp các dashboard tương tác để tìm kiếm, phân tích và hiển thị dữ liệu từ Elasticsearch.

Ngoài ba thành phần chính, hệ thống cũng sử dụng **Filebeat** - một agent nhẹ được cài đặt trên các node để thu thập log từ container và chuyển đến Logstash để xử lý.

#### Elasticsearch là gì?

Elasticsearch là một công cụ tìm kiếm và phân tích phần tán mã nguồn mở được xây dựng trên nền tảng Apache Lucene. Được phát triển bởi Shay Banon và ra mắt lần đầu vào năm 2010, Elasticsearch đã nhanh chóng trở thành một trong những công cụ tìm kiếm phổ biến nhất thế giới.

Elasticsearch cung cấp khả năng tìm kiếm near real-time (gần thời gian thực) thông qua giao diện RESTful API với định dạng dữ liệu JSON. Điều đặc biệt là Elasticsearch không chỉ là một search engine mà còn có khả năng phân tích và thống kê dữ liệu mạnh mẽ.

**Đặc điểm chính của Elasticsearch**

- Kiến trúc phân tán và khả năng mở rộng: Elasticsearch được thiết kế theo mô hình phân tán (distributed) với khả năng horizontal scalability tuyệt vời. Hệ thống có thể dễ dàng mở rộng bằng cách thêm node mới vào cluster mà không ảnh hưởng đến hoạt động.

- Tìm kiếm toàn văn bản mạnh mẽ: Elasticsearch hỗ trợ full-text search với các tính năng nâng cao như:

  - Tìm kiếm mờ (fuzzy search) - có thể tìm thấy kết quả ngay cả khi có lỗi chính tả.

  - Tự động hoàn thành (autocomplete).

  - Tách từ, tách câu và tạo chỉ mục thông minh.

  - Tìm kiếm với từ đồng nghĩa.

#### Quy trình hoạt động của ELK Stack

Quy trình hoạt động của ELK Stack trong môi trường Kubernetes diễn ra theo các bước sau:

- **Thu thập log**: Filebeat chạy dưới dạng DaemonSet trên tất cả các node của cluster, tự động thu thập log từ các container.

- **Xử lý và chuyển đổi**: Logstash nhận dữ liệu từ Filebeat, thực hiện các tác vụ parsing, filtering và enrichment để chuẩn hóa format log.

- **Lưu trữ và indexing**: Elasticsearch nhận dữ liệu đã được xử lý từ Logstash và tạo index để lưu trữ, tìm kiếm nhanh chóng.

- **Trực quan hóa**: Kibana kết nối với Elasticsearch để hiển thị dữ liệu dưới dạng dashboard, biểu đồ và báo cáo trực quan.

#### Nội dung

2. [Cài đặt ELK Stack](9.2-ELK-Install/)
3. [Tạo Log Patterns](9.3-Log-Patterns/)
4. [Tạo Dashboards](9.4-Log-Dashboards/)
5. [Alerting cho Logs](9.5-Log-Alerting/)
6. [Log Retention và Archival](9.6-Log-Retention/)