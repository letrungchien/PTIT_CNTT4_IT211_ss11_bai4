# PHÂN TÍCH: PHÂN TÍCH TÁC ĐỘNG CỦA CÁC LOẠI ĐỘ PHỦ MÃ NGUỒN

## Phần 1 - Phân tích logic

### 1. Tại sao dự án có thể đạt Line Coverage cao nhưng vẫn có nhiều bug logic?

Line Coverage (độ phủ dòng lệnh) đo số lượng dòng mã đã được thực thi khi chạy test.

Ví dụ:

* Tổng số dòng code: 100 dòng
* Test đã chạy qua 90 dòng

→ Line Coverage = 90%

Nghe có vẻ chất lượng rất cao, nhưng thực tế chưa chắc hệ thống đã được kiểm thử đầy đủ logic nghiệp vụ.

Nguyên nhân là vì:

* Một dòng code có thể chứa nhiều nhánh logic khác nhau.
* Test chỉ cần chạy qua dòng đó một lần là coverage được tính.
* Nhưng các trường hợp điều kiện khác nhau bên trong dòng đó có thể chưa từng được kiểm thử.

Điều này dẫn đến:

* Các nhánh điều kiện false chưa được test
* Các trường hợp exception chưa được test
* Các case biên chưa được test
* Các tình huống dữ liệu bất thường chưa được kiểm thử

Do đó:

Line Coverage cao chỉ cho biết:
“Code đã được chạy qua”

Chứ không đảm bảo:
“Logic đã được kiểm thử đầy đủ”

Đây là lý do dù dự án đạt 90% Line Coverage nhưng bug logic vẫn lọt lên staging.

---

## 2. Phân biệt Line Coverage và Branch Coverage

### Line Coverage

Line Coverage đo:

“Số dòng code đã được thực thi”

Công thức:

Line Coverage =
(Số dòng đã chạy / Tổng số dòng) × 100%

Ví dụ:

```java
if (age >= 18) {
    System.out.println("Adult");
}
```

Nếu test với:

```java
age = 20
```

thì dòng:

```java
System.out.println("Adult");
```

được chạy.

Coverage tool sẽ tính dòng đó đã covered.

Nhưng chưa chắc case:

```java
age < 18
```

đã được test.

---

### Branch Coverage

Branch Coverage đo:

“Tất cả các nhánh logic đã được kiểm thử hay chưa”

Ví dụ:

```java
if (age >= 18) {
    System.out.println("Adult");
} else {
    System.out.println("Minor");
}
```

Có 2 nhánh:

* true
* false

Để đạt 100% Branch Coverage:

phải test cả:

```java
age = 20
```

và

```java
age = 10
```

---

## 3. Tại sao Branch Coverage quan trọng hơn trong việc tìm bug logic?

Branch Coverage quan trọng hơn vì:

* Nó buộc tester phải kiểm thử cả các đường đi logic khác nhau.
* Nó giúp phát hiện:

    * lỗi điều kiện
    * lỗi edge case
    * lỗi xử lý exception
    * lỗi validation
    * lỗi nghiệp vụ

Trong thực tế:

Bug logic thường nằm ở:

* nhánh else
* nhánh catch
* điều kiện boundary
* trường hợp null
* dữ liệu âm
* dữ liệu rỗng

Những nhánh này thường ít được chạy nếu chỉ tập trung tăng Line Coverage.

Branch Coverage giúp phát hiện:

* code chết
* logic thiếu
* nhánh chưa được kiểm thử
* điều kiện sai

Do đó:

Branch Coverage phản ánh chất lượng test thực tế tốt hơn nhiều so với Line Coverage.

---

# Ví dụ 1 - If/Else

```java
public String checkDiscount(int total) {

    if (total >= 1000) {
        return "DISCOUNT";
    } else {
        return "NO_DISCOUNT";
    }
}
```

---

## Bộ test hiện tại

```java
checkDiscount(1500);
```

---

## Kết quả coverage

* Dòng if được chạy
* Dòng return "DISCOUNT" được chạy

→ Line Coverage có thể rất cao.

Nhưng:

Nhánh:

```java
else
```

chưa từng được test.

---

## Bug tiềm ẩn

Giả sử developer viết sai:

```java
return "NO_DISCOUNTT";
```

hoặc:

```java
return null;
```

Bug sẽ không bị phát hiện.

---

## Branch Coverage sẽ phát hiện như thế nào?

Branch Coverage yêu cầu:

* test nhánh true
* test nhánh false

Tester buộc phải thêm:

```java
checkDiscount(500);
```

Khi đó bug ở nhánh else sẽ bị phát hiện.

---

# Ví dụ 2 - Try/Catch

```java
public int divide(int a, int b) {

    try {
        return a / b;
    } catch (Exception e) {
        return -1;
    }
}
```

---

## Bộ test hiện tại

```java
divide(10, 2);
```

---

## Kết quả

* try được chạy
* return a / b được chạy

→ Coverage tool tính covered.

Nhưng:

Nhánh catch chưa từng được test.

---

## Bug tiềm ẩn

Giả sử catch xử lý sai:

```java
return 0;
```

hoặc:

```java
throw new RuntimeException();
```

Bug sẽ lọt qua toàn bộ test.

---

## Branch Coverage sẽ phát hiện

Tester phải test thêm:

```java
divide(10, 0);
```

Lúc này:

* nhánh catch được chạy
* lỗi xử lý exception được phát hiện

---

# Tổng kết

## Line Coverage

Ưu điểm:

* Dễ đo
* Dễ tăng
* Cho biết code đã được thực thi

Nhược điểm:

* Không đảm bảo logic đúng
* Không đảm bảo mọi nhánh được test
* Dễ tạo “ảo giác chất lượng”

---

## Branch Coverage

Ưu điểm:

* Kiểm thử đầy đủ logic hơn
* Phát hiện lỗi điều kiện
* Phát hiện edge cases
* Phản ánh chất lượng test thực tế tốt hơn

Nhược điểm:

* Khó đạt hơn
* Cần nhiều test case hơn

---

# Kết luận

Một dự án có Line Coverage cao chưa chắc đã chất lượng.

Điều quan trọng hơn là:

* các nhánh logic đã được kiểm thử chưa
* các trường hợp lỗi đã được test chưa
* các edge cases đã được xử lý chưa

Do đó, trong các hệ thống nghiệp vụ lớn như thương mại điện tử, quản lý đơn hàng, ngân hàng hoặc logistics:

Branch Coverage thường có giá trị thực tiễn cao hơn Line Coverage trong việc giảm bug logic trên staging và production.
