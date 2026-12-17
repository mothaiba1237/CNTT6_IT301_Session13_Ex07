
# PHÂN TÍCH LỖI GOM CHUYẾN THEO QUẬN

## 1. Phân tích lỗi dict.fromkeys

Code cũ:

```python
groups = dict.fromkeys(districts, [])
```

Lệnh này tạo một list duy nhất và gán cùng list đó cho tất cả các khóa.

### Chạy tay 7 chuyến

Ban đầu:

```python
{
    "Ba Đình": [],
    "Cầu Giấy": [],
    "Hai Bà Trưng": []
}
```

| Chuyến | groups sau khi xử lý |
|---|---|
| CX101 - Ba Đình | Ba Đình, Cầu Giấy, Hai Bà Trưng đều có [CX101] |
| CX102 - Cầu Giấy | Cả 3 quận đều có [CX101, CX102] |
| CX103 - Ba Đình | Cả 3 quận đều có [CX101, CX102, CX103] |
| CX104 - Long Biên | Cả 3 quận có [CX101, CX102, CX103]; Khác có [CX104] |
| CX105 - Cầu Giấy | Cả 3 quận có [CX101, CX102, CX103, CX105]; Khác có [CX104] |
| CX106 - Ba Đình | Cả 3 quận có [CX101, CX102, CX103, CX105, CX106]; Khác có [CX104] |
| CX107 - Gia Lâm | Cả 3 quận có [CX101, CX102, CX103, CX105, CX106]; Khác có [CX107] |

CX104 bị mất vì danh sách Khác bị gán lại ở CX107.

### Kiểm tra id

```python
print(id(groups["Ba Đình"]))
print(id(groups["Cầu Giấy"]))
print(id(groups["Hai Bà Trưng"]))
print(id(groups["Khác"]))
```

Ba quận được theo dõi có cùng id, chứng tỏ chúng dùng chung một list.

Khác có id khác.

Tổng cộng có 2 đối tượng list khác nhau trong groups cuối cùng.

## 2. Cách khởi tạo đúng

Thay:

```python
groups = dict.fromkeys(districts, [])
```

Bằng:

```python
groups = {district: [] for district in districts}
```

Mỗi quận được tạo một list riêng nên thêm chuyến vào quận này không ảnh hưởng quận khác.

## 3. Lỗi làm mất chuyến ở khóa Khác

Code cũ:

```python
groups["Khác"] = [code]
```

Mỗi lần gặp chuyến ngoài danh sách, chương trình tạo list mới và ghi đè list cũ.

Cách sửa:

```python
groups.setdefault("Khác", []).append(code)
```

setdefault lấy list đã có hoặc tạo list mới nếu chưa có, sau đó append thêm chuyến.

Hai cách sử dụng setdefault và if kiểm tra khóa đều có độ phức tạp trung bình O(1) cho mỗi lần xử lý.

## 4. Lỗi trong hàm busiest

Code cũ:

```python
return max(groups, key=len)
```

Hàm này so sánh độ dài tên quận (khóa dict), không phải số chuyến trong list.

Với kịch bản đề bài, Hai Bà Trưng được chọn vì tên quận này dài nhất, không phải vì có nhiều chuyến nhất.

Cách sửa bằng vòng lặp:

```python
def busiest(groups):
    if not groups:
        return None

    busiest_district = None
    max_trips = -1

    for district, codes in groups.items():
        if len(codes) > max_trips:
            max_trips = len(codes)
            busiest_district = district

    return busiest_district
```

Dùng dấu > để nếu hai quận bằng số chuyến thì giữ quận đứng trước.

## 5. Nếu đổi > thành >=

Nếu sử dụng >=, khi hai quận bằng số chuyến, quận đứng sau sẽ được chọn vì giá trị lớn nhất được cập nhật lại.

Đặc tả yêu cầu quận đứng trước nên phải sử dụng >.

Quy tắc này giúp kết quả ổn định, tránh điều xe dự phòng không nhất quán khi có nhiều quận cùng số chuyến.

## 6. Độ phức tạp Big-O

Gọi:
- n: số chuyến.
- k: số quận theo dõi.

Khởi tạo dict có k quận: O(k).

Duyệt n chuyến, mỗi lần kiểm tra khóa dict và append list: O(n) trung bình.

Vậy độ phức tạp trung bình của group_by_district là:

O(n + k).

Kiểm tra:

```python
district in groups
```

Có độ phức tạp trung bình O(1) vì groups là dict.

Không nên kiểm tra:

```python
district in districts
```

Vì districts là list, việc tìm kiếm có độ phức tạp O(k) mỗi lần.

Nếu dùng list, tổng thời gian có thể tăng lên O(n × k).

## 7. Năm bộ dữ liệu kiểm thử

### Bộ 1: Không có chuyến

```python
trips = []
districts = ["Ba Đình", "Cầu Giấy"]
```

Kết quả:

```python
{
    "Ba Đình": [],
    "Cầu Giấy": []
}
```

Quận đông nhất: Ba Đình (hai quận cùng 0 chuyến, chọn quận đứng trước).

### Bộ 2: Mọi chuyến đều ở quận ngoài danh sách

```python
trips = [
    ("CX101", "Long Biên"),
    ("CX102", "Gia Lâm")
]
districts = ["Ba Đình", "Cầu Giấy"]
```

Kết quả:

```python
{
    "Ba Đình": [],
    "Cầu Giấy": [],
    "Khác": ["CX101", "CX102"]
}
```

Quận đông nhất: Khác.

### Bộ 3: Danh sách quận rỗng

```python
trips = [
    ("CX101", "Ba Đình"),
    ("CX102", "Cầu Giấy")
]
districts = []
```

Kết quả:

```python
{
    "Khác": ["CX101", "CX102"]
}
```

Quận đông nhất: Khác.

### Bộ 4: Hai quận bằng số chuyến

```python
trips = [
    ("CX101", "Ba Đình"),
    ("CX102", "Cầu Giấy")
]
districts = ["Ba Đình", "Cầu Giấy"]
```

Kết quả:

```python
{
    "Ba Đình": ["CX101"],
    "Cầu Giấy": ["CX102"]
}
```

Quận đông nhất: Ba Đình vì đứng trước.

### Bộ 5: Quận có tên dài nhất nhưng ít chuyến nhất

```python
trips = [
    ("CX101", "Hai Bà Trưng"),
    ("CX102", "Ba Đình"),
    ("CX103", "Ba Đình"),
    ("CX104", "Ba Đình"),
    ("CX105", "Cầu Giấy"),
    ("CX106", "Cầu Giấy")
]

districts = ["Hai Bà Trưng", "Ba Đình", "Cầu Giấy"]
```

Kết quả:

```python
{
    "Hai Bà Trưng": ["CX101"],
    "Ba Đình": ["CX102", "CX103", "CX104"],
    "Cầu Giấy": ["CX105", "CX106"]
}
```

Quận đông nhất: Ba Đình.

Kết quả đúng vì chương trình đếm số chuyến, không so sánh độ dài tên quận.

## 8. Thứ tự khóa của dict

Thứ tự khóa sau khi sửa:

1. Các quận trong districts theo đúng thứ tự ban đầu.
2. Khóa Khác ở cuối nếu có ít nhất một chuyến ngoài danh sách.

Python dict duy trì thứ tự thêm khóa.

Các quận được tạo trước bằng dictionary comprehension. Khóa Khác chỉ được thêm khi gặp chuyến ngoài danh sách nên luôn đứng cuối mà không cần sắp xếp.
