# Student Analyzer - Unit Test

## Mục tiêu
- Viết chương trình phân tích điểm học sinh.
- Viết kiểm thử tự động bằng JUnit 5.

## Chức năng
1. `countExcellentStudents(List<Double> scores)`: Đếm số học sinh loại Giỏi (>= 8.0), bỏ qua điểm sai.
2. `calculateValidAverage(List<Double> scores)`: Tính trung bình các điểm hợp lệ.

## Chạy chương trình
1. Cài đặt Java 17+.
2. Dùng Maven hoặc Gradle để build project.
3. Chạy kiểm thử:
```bash
mvn test
