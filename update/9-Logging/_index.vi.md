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

![Elasticsearch](/images/9-Logging/1.png)

Elasticsearch là một công cụ tìm kiếm và phân tích phần tán mã nguồn mở được xây dựng trên nền tảng Apache Lucene. Được phát triển bởi Shay Banon và ra mắt lần đầu vào năm 2010, Elasticsearch đã nhanh chóng trở thành một trong những công cụ tìm kiếm phổ biến nhất thế giới.

Elasticsearch cung cấp khả năng tìm kiếm near real-time (gần thời gian thực) thông qua giao diện RESTful API với định dạng dữ liệu JSON. Điều đặc biệt là Elasticsearch không chỉ là một search engine mà còn có khả năng phân tích và thống kê dữ liệu mạnh mẽ.

**Đặc điểm chính của Elasticsearch**

- Kiến trúc phân tán và khả năng mở rộng: Elasticsearch được thiết kế theo mô hình phân tán (distributed) với khả năng horizontal scalability tuyệt vời. Hệ thống có thể dễ dàng mở rộng bằng cách thêm node mới vào cluster mà không ảnh hưởng đến hoạt động.

- Tìm kiếm toàn văn bản mạnh mẽ: Elasticsearch hỗ trợ full-text search với các tính năng nâng cao như:

  - Tìm kiếm mờ (fuzzy search) - có thể tìm thấy kết quả ngay cả khi có lỗi chính tả.

  - Tự động hoàn thành (autocomplete).

  - Tách từ, tách câu và tạo chỉ mục thông minh.

  - Tìm kiếm với từ đồng nghĩa.

#### Logstash là gì?

![Logstash](/images/9-Logging/2.png)

Logstash là một thành phần của Elastic Stack (ELK Stack), đóng vai trò là đường ống xử lý dữ liệu (data pipeline) mã nguồn mở, giúp bạn thu thập, biến đổi và chuyển tiếp log hoặc bất kỳ dạng dữ liệu nào từ nhiều nguồn khác nhau đến đích mong muốn. Logstash hỗ trợ hơn 200 plugin để kết nối với đa dạng input (file, syslog, Beats, database, message queue…), filter (grok, mutate, date, geoip…) và output (Elasticsearch, Kafka, AWS S3, file, email…).

**Kiến trúc và cơ chế hoạt động** : Logstash vận hành theo mô hình pipeline gồm ba giai đoạn chính:

- Input: Thu thập sự kiện (events) từ nhiều nguồn đồng thời.

- Filter: Xử lý, phân tích và làm giàu sự kiện thông qua các plugin lọc.

- Output: Chuyển tiếp sự kiện đã được xử lý đến một hoặc nhiều đích (ví dụ: Elasticsearch, file, message queue).

Mỗi giai đoạn có thể sử dụng codecs để mã hóa/giải mã dữ liệu ngay khi luồng đi vào hoặc ra khỏi pipeline, cho phép tách biệt hoàn toàn khâu vận chuyển dữ liệu và khâu xử lý định dạng.

**Các thành phần chính**

|Thành phần|Mô tả|Ví dụ plugin|
|---|---|---|
|Input|Kết nối và thu thập dữ liệu từ nguồn bên ngoài|beats, file, syslog, http|
|Filter|Chuyển đổi, phân tích và chuẩn hóa dữ liệu|grok, mutate, date, geoip, drop, clone|
|Output|Gửi dữ liệu đã xử lý tới đích cuối|elasticsearch, kafka, file, stdout|

**Cấu hình pipeline cơ bản**

Ví dụ file cấu hình `logstash.conf`:

```text
input {
  beats {
    port => 5044
  }
}

filter {
  grok {
    match => { "message" => "%{COMBINEDAPACHELOG}" }
  }
  date {
    match => [ "timestamp", "dd/MMM/yyyy:HH:mm:ss Z" ]
  }
}

output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "weblogs-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
```

- Input: Nhận log từ Filebeat trên cổng 5044.

- Filter:

  - grok phân tích log Apache thành các trường có cấu trúc.

  - date ánh xạ trường timestamp thành @timestamp.

- Output:

  - Gửi dữ liệu đến Elasticsearch, tạo index theo ngày.

  - Hiển thị sự kiện lên stdout dưới dạng debug.

#### Kibana là gì?

![Kibana](/images/9-Logging/3.png)

Kibana là một công cụ trực quan hóa dữ liệu mã nguồn mở, được phát triển bởi Elastic và được sử dụng để trực quan hóa dữ liệu từ Elasticsearch. Kibana cung cấp các dashboard tương tác để tìm kiếm, phân tích và hiển thị dữ liệu từ Elasticsearch. 

Được ra mắt năm 2013 từ cộng đồng Elasticsearch, Kibana đã phát triển để trở thành trung tâm tập trung cho các giải pháp tích hợp được phát triển trên Elastic Stack, cung cấp một cổng thông tin cho người dùng và doanh nghiệp.

**Vai trò trong ELK Stack**

Trong bộ công cụ ELK Stack (Elasticsearch, Logstash, Kibana), Kibana là thành phần cuối cùng - "K" - đảm nhận vai trò quan trọng:

- **Elasticsearch**: Lưu trữ và tìm kiếm dữ liệu.

- **Logstash**: Thu thập và xử lý dữ liệu.

- **Kibana**: Trực quan hóa và tương tác với dữ liệu.

Kibana hoạt động như cầu nối giữa dữ liệu thô phức tạp và người dùng cuối, giúp chuyển đổi thông tin số liệu thành các biểu đồ, bảng biểu, bản đồ và nhiều hình thức trực quan sinh động khác.

**Tính năng chính của Kibana**

1. Trực quan hóa dữ liệu mạnh mẽ

Kibana cung cấp nhiều loại visualization để phù hợp với các nhu cầu phân tích khác nhau:

|Loại Visualization|Mô tả|Ứng dụng|
|---|---|---|
|Charts|Line, bar, area, pie charts|Phân tích xu hướng, so sánh dữ liệu|
|Maps|Geospatial visualizations|Phân tích dữ liệu địa lý|
|Metrics|Single value metrics|Hiển thị KPIs, số liệu quan trọng|
|Data Tables|Tabular data display|Xem dữ liệu chi tiết, báo cáo|
|Time Series|TSVB, Timelion|Phân tích dữ liệu theo thời gian|


#### Quy trình hoạt động của ELK Stack

Quy trình hoạt động của ELK Stack trong môi trường Kubernetes diễn ra theo các bước sau:

- **Thu thập log**: Filebeat chạy dưới dạng DaemonSet trên tất cả các node của cluster, tự động thu thập log từ các container.

- **Xử lý và chuyển đổi**: Logstash nhận dữ liệu từ Filebeat, thực hiện các tác vụ parsing, filtering và enrichment để chuẩn hóa format log.

- **Lưu trữ và indexing**: Elasticsearch nhận dữ liệu đã được xử lý từ Logstash và tạo index để lưu trữ, tìm kiếm nhanh chóng.

- **Trực quan hóa**: Kibana kết nối với Elasticsearch để hiển thị dữ liệu dưới dạng dashboard, biểu đồ và báo cáo trực quan.

#### Nội dung

1. [Cài đặt ELK Stack](9.1-ELK-Install/)
2. [Tạo Log Patterns](9.2-Log-Patterns/)
3. [Tạo Dashboards](9.3-Log-Dashboards/)
4. [Alerting cho Logs](9.4-Log-Alerting/)
5. [Log Retention và Archival](9.5-Log-Retention/)