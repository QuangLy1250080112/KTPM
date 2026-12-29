# LAB01 — Kiểm thử đơn vị với JUnit

## Tổng quan

LAB01 giới thiệu quy trình kiểm thử đơn vị cho chương trình Java bằng JUnit Jupiter. Nội dung bao gồm cách tổ chức kiểm thử, sử dụng các kiểm thử thông thường và kiểm thử tham số, cũng như đánh giá hành vi của phương thức với nhiều bộ dữ liệu đầu vào.

Thư mục gồm tài liệu hướng dẫn/báo cáo và hai dự án mã nguồn độc lập. Tài liệu DOCX trình bày mục tiêu học tập, hướng dẫn thực hiện và bài tập; `Lab01_JUnit` minh họa các khái niệm JUnit cơ bản, còn `Lab01_ThucHanh` thực hành kiểm thử các lớp xử lý phép tính và chuỗi.

## Yêu cầu môi trường

Các dự án khai báo `maven.compiler.release` là **23**, do đó cần JDK 23 để biên dịch theo cấu hình hiện tại. Cần cài đặt Apache Maven và cấu hình `JAVA_HOME` cùng `PATH` để các lệnh `java` và `mvn` khả dụng trong terminal. Apache NetBeans có thể được sử dụng làm môi trường phát triển, nhưng không bắt buộc.

JUnit Jupiter **6.1.1** được khai báo trong các tệp `pom.xml` và Maven sẽ tải thư viện cần thiết khi biên dịch lần đầu; cần có kết nối mạng nếu dependency chưa được lưu trong Maven local repository.

## Cấu trúc nội dung

```text
LAB01/
├── LAB01_BùiNgôQuangLý_1250080112_CNPM2_DBCLVKTPM.docx
├── Lab01_JUnit/
│   ├── pom.xml
│   └── src/
└── Lab01_ThucHanh/
    ├── pom.xml
    └── src/
```

### `Lab01_JUnit`

Dự án minh họa `@ParameterizedTest`, `@ValueSource` và `@CsvSource`. Các bài kiểm thử tập trung vào phương thức kiểm tra số chẵn của `App` và các phương thức `isPrime` cùng `max` của `MathUtils`, bao gồm cả trường hợp dữ liệu hợp lệ và biên.

### `Lab01_ThucHanh`

Dự án thực hành với lớp `MayTinh` (cộng, trừ, nhân và kiểm tra số dương) cùng lớp `ChuoiTienIch` (đảo chuỗi, kiểm tra chuỗi đối xứng và đếm nguyên âm). Bộ kiểm thử kết hợp kiểm thử thông thường với kiểm thử tham số sử dụng `@ValueSource` và `@CsvSource`. Tài liệu bài lab đặt mục tiêu 18 lượt kiểm thử cho phần thực hành.

## Cài đặt và chạy kiểm thử

Tải hoặc sao chép repository về máy, bảo đảm JDK 23 và Maven đã được cài đặt, sau đó mở một terminal tại thư mục `LAB01`. Mỗi thư mục dự án là một Maven project riêng; chạy lệnh trong đúng thư mục tương ứng:

```powershell
cd .\Lab01_JUnit
mvn clean test
```

Để chạy dự án thực hành:

```powershell
cd ..\Lab01_ThucHanh
mvn clean test
```

Khi lệnh hoàn tất, Maven hiển thị kết quả kiểm thử trong terminal và lưu báo cáo Surefire dưới thư mục `target\surefire-reports`. Trong NetBeans, có thể mở từng thư mục chứa `pom.xml` như một Maven project, chờ IDE đồng bộ dependency, rồi chạy mục tiêu `test`.

## Tài liệu tham khảo trong repository

[Tài liệu LAB01 — Bài 1: Kiểm thử đơn vị với JUnit](LAB01_BùiNgôQuangLý_1250080112_CNPM2_DBCLVKTPM.docx) là nguồn hướng dẫn cho các nội dung và bài tập được giới thiệu ở trên.
