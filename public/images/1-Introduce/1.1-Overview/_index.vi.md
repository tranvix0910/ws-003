---
title : "Kiến trúc tổng quan Microservices ShopNow"
date :  "`r Sys.Date()`" 
weight : 1
chapter : false
pre : " <b> 1.1 </b> "
---

#### Kiến trúc tổng quan

Dự án ShopNow áp dụng pattern *Database per Service* để đảm bảo tính độc lập giữa các microservices. Mỗi service sở hữu cơ sở dữ liệu riêng biệt, cho phép các đội phát triển làm việc độc lập và tối ưu hóa công nghệ phù hợp với từng domain cụ thể.

![Kiến trúc tổng quan](/images/arc-log-1.png)

**API Gateway** đóng vai trò là single entry point cho toàn bộ hệ thống backend. Nó thực hiện việc định tuyến các yêu cầu từ người dùng đến các dịch vụ nội bộ (User, Product, Cart) và xử lý xác thực, phân quyền thông qua tích hợp với Keycloak. Dự án sử dụng API Gateway là [Kong Gateway](https://konghq.com/kong/). Các thành phần chính của Kong Gateway sẽ được giới thiệu ở phần [1.1 Giới thiệu Kong Gateway](/1-Introduce/1.1-Kong-Gateway).

**Keycloak (Authentication & Authorization)** là dịch vụ quản lý danh tính và quyền truy cập mã nguồn mở. Cung cấp khả năng xác thực người dùng, phân quyền và bảo vệ các endpoint của microservice. Keycloak cung cấp giao diện web để quản lý danh tính và quyền truy cập cho các microservice.

![Keycloak](/images/1-Introduce/1.png)

**Config Server** quản lý cấu hình tập trung cho tất cả các microservice, giúp dễ dàng cập nhật cấu hình mà không cần build lại hoặc deploy lại ứng dụng. Thay vì mỗi microservice phải tự quản lý cấu hình của riêng mình, chúng có thể kết nối đến config server để lấy các thiết lập cần thiết, đặc biệt là khi triển khai trên nhiều môi trường khác nhau (dev, staging, production). 

**Discovery Server** cho phép các microservice đăng ký và tự động phát hiện lẫn nhau mà không cần chỉ định địa chỉ IP hoặc port tĩnh. Hỗ trợ khả năng scale và load balancing giữa các instance dịch vụ. Cụ thể hơn, discovery server hoạt động như một sổ đăng ký tập trung, nơi các dịch vụ tự động đăng ký và cập nhật trạng thái của mình (ví dụ: trạng thái "sẵn sàng" hoặc "không sẵn sàng"). Hệ thống sử dụng công nghệ [Spring Cloud Netflix Eureka](https://cloud.spring.io/spring-cloud-netflix/multi/multi_spring-cloud-eureka-server.html) làm discovery server.

![Discovery Server](/images/1-Introduce/2.png)

Toàn bộ các service trong hệ thống ShopNow đều cung cấp giao diện Swagger UI để hỗ trợ lập trình viên trong quá trình phát triển, kiểm thử, và tích hợp hệ thống. Việc cung cấp tài liệu API tự động này giúp các nhóm frontend/backend dễ dàng hiểu rõ chức năng và luồng xử lý của từng service.

**User Service** xử lý thông tin người dùng, đăng ký, cập nhật hồ sơ, và lịch sử mua sắm. Kết nối với cơ sở dữ liệu PostgreSQL riêng. User Service chịu trách nhiệm xử lý toàn bộ các tác vụ liên quan đến người dùng như:

![User Service](/images/1-Introduce/3.png)

**Product Service** quản lý danh sách sản phẩm, chi tiết sản phẩm, tồn kho, và thông tin liên quan. Có cơ sở dữ liệu PostgreSQL độc lập để lưu trữ thông tin sản phẩm. Product Service là dịch vụ phụ trách lưu trữ và phân phối thông tin liên quan đến:

![Product Service](/images/1-Introduce/4.png)

**Cart Service** quản lý giỏ hàng của người dùng, cho phép thêm/xoá/sửa sản phẩm trong giỏ. Sử dụng PostgreSQL làm nơi lưu trữ dữ liệu giỏ hàng. Cart Service cung cấp các chức năng thao tác giỏ hàng của người dùng, bao gồm:

![Cart Service](/images/1-Introduce/5.png)

#### Domain

Danh sách các Domain trong hệ thống ShopNow sau khi triển khai:

{{% notice note %}}
Bạn cần mua Domain trước để có thể triển khai được hệ thống và truy cập được vào hệ thống bằng Domain.
{{% /notice %}}

| Domain | Mô tả |
| --- | --- |
| [shopnow.tranvix.click](https://shopnow.tranvix.click) | Domain chính truy cập vào giao diện mua hàng của ShopNow |
| [kong-proxy.tranvix.click](https://kong-proxy.tranvix.click) | Kong Gateway được sử dụng để định tuyến các yêu cầu từ người dùng đến các dịch vụ nội bộ |
| [keycloak.tranvix.click](https://keycloak.tranvix.click) | Domain chính truy cập vào giao diện quản lý danh tính và quyền truy cập Keycloak |
| [discovery-server.tranvix.click](https://discovery-server.tranvix.click) | Truy cập giao diện Discovery Server của hệ thống ShopNow |
| [user-service.tranvix.click/swagger-ui/index.html](https://user-service.tranvix.click/swagger-ui/index.html) | Truy cập giao diện Swagger UI của User Service của hệ thống ShopNow |
| [product-service.tranvix.click/swagger-ui/index.html](https://product-service.tranvix.click/swagger-ui/index.html) | Truy cập giao diện Swagger UI của Product Service của hệ thống ShopNow |
| [cart-service.tranvix.click/swagger-ui/index.html](https://cart-service.tranvix.click/swagger-ui/index.html) | Truy cập giao diện Swagger UI của Cart Service của hệ thống ShopNow |



