# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_code` | `code: str`, `max_uses: int` | `str`: `Đã thêm mã XANH50 (2 lượt)` | Bẫy 3, 4: mã đã có, kể cả viết khác kiểu → `Mã đã tồn tại: XANH50`, số lượt cũ giữ nguyên. Bẫy 4: `max_uses < 1` → `Số lượt không hợp lệ: 0`, không thêm mã |
| `use` | `customer: str`, `code: str` | `str`: `Áp dụng XANH50 cho KH001 (còn 1 lượt)` | Bẫy 1, 3: khách dùng lại mã → `KH001 đã dùng mã XANH50`; dùng mã khác thì vẫn áp dụng. Bẫy 2: → `Mã XANH50 đã hết lượt`. Mã lạ → `Mã không tồn tại: TET2026`. Mọi lần từ chối đều không đổi dữ liệu |
| `remaining` | `code: str` | `int`: số lượt còn lại, từ 0 trở lên | Mã không có → `-1`. Bẫy 3: `xanh50` cho cùng kết quả với `XANH50` |

Đề không nói rõ khi mã vừa trùng vừa có số lượt sai, ví dụ `add_code("XANH50", 0)` lần thứ hai. Bài làm kiểm tra trùng mã trước, theo thứ tự các thông báo ở mục 2.1; dù thứ tự nào thì dữ liệu cũng không đổi.

## 2. Chạy tay use của kịch bản

Trước đó `add_code` đã thêm `XANH50` với 2 lượt. Đề ghi "sáu lệnh `use`", nhưng đoạn chạy thử có **năm** lệnh; bảng dưới ghi đủ cả năm.

| Lệnh | Lượt còn lại XANH50 | Các cặp (khách, mã) đã dùng | Thông báo |
|---|---|---|---|
| (ban đầu) | 2 | `{}` (rỗng) | |
| `use("KH001", "XANH50")` | 1 | `(KH001, XANH50)` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| `use("kh001", " xanh50")` | 1 | không đổi | `KH001 đã dùng mã XANH50` |
| `use("KH002", "XANH50")` | 0 | `(KH001, XANH50)`, `(KH002, XANH50)` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| `use("KH003", "XANH50")` | 0 | không đổi | `Mã XANH50 đã hết lượt` |
| `use("KH003", "TET2026")` | 0 | không đổi | `Mã không tồn tại: TET2026` |

## 3. Thiết kế dữ liệu, khóa tuple

| Câu hỏi | Lưu trong | Cách tra |
|---|---|---|
| Mã có tồn tại không, còn mấy lượt? | `self._remaining`: dict `mã → số lượt còn lại` | `code in self._remaining`, `self._remaining[code]`: O(1) trung bình |
| Khách đã dùng mã này chưa? | `self._used`: set các cặp `(khách, mã)` | `(customer, code) in self._used`: O(1) trung bình |

**Vì sao cặp (khách, mã) là tuple?**

- Quy tắc "một lần" áp dụng cho **cặp**, không cho riêng khách hay riêng mã. Nếu chỉ lưu khách thì khách không dùng được mã khác (sai bẫy 1).
- Phần tử của set phải băm được. Tuple gồm các chuỗi là bất biến nên băm được; list thì báo `TypeError: unhashable type`.
- Ghép thành một chuỗi `khách + mã` có thể nhầm: `"KH1" + "1A"` và `"KH11" + "A"` đều ra `"KH11A"`. Tuple giữ hai phần tách biệt.

**Các bước của `use`:** chuẩn hóa cả hai chuỗi, kiểm tra ba điều kiện (chỉ đọc dữ liệu), rồi mới trừ lượt và thêm cặp vào set. Vì phần ghi nằm sau mọi lệnh `return` từ chối nên yêu cầu bị từ chối không thể làm đổi dữ liệu, và hai thao tác ghi luôn đi cùng nhau.

## 4. Thứ tự kiểm tra

Một yêu cầu có thể vi phạm nhiều điều kiện cùng lúc; điều kiện được kiểm tra trước quyết định thông báo.

Ví dụ: mã `A` có 1 lượt, `KH1` đã dùng lượt đó, rồi `KH1` dùng lại `A`.

| Thứ tự | Thông báo |
|---|---|
| "Đã dùng" trước "hết lượt" (đúng đặc tả) | `KH1 đã dùng mã A` |
| "Hết lượt" trước "đã dùng" | `Mã A đã hết lượt` |

Cả hai đều từ chối và không đổi dữ liệu, nhưng thống kê số yêu cầu bị từ chối **theo lý do** sẽ lệch. Kiểm tra mã tồn tại phải đứng trước kiểm tra lượt, nếu không `self._remaining[code]` báo `KeyError`.

## 5. Chi phí nếu dùng list

Xét đúng dữ liệu của bẫy 5: 100.000 yêu cầu, 80.000 khách, mã có 60.000 lượt, mỗi khách dùng lần lượt rồi 20.000 khách đầu quay lại.

| Nhóm yêu cầu | Số phép so sánh khi tìm trong list |
|---|---|
| 60.000 khách đầu, đều chưa có trong list đang dài dần | 0 + 1 + … + 59.999 = 1.799.970.000 |
| 20.000 khách tiếp theo, quét hết list 60.000 phần tử | 20.000 × 60.000 = 1.200.000.000 |
| 20.000 khách đầu quay lại, tìm thấy ở vị trí 1 đến 20.000 | 1 + 2 + … + 20.000 = 200.010.000 |
| **Tổng** | **3.199.980.000, khoảng 3,2 tỷ** |

Với set, mỗi yêu cầu chỉ tra một lần, tổng khoảng 100.000 lần tra. Bài làm chạy bộ này trong khoảng 0,12 giây trên máy thử (giới hạn là 2 giây).

## 6. Bộ dữ liệu thử

Các lệnh viết gọn: `add` là `add_code`.

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| **Bẫy 1**: `add("A", 3)`, `add("B", 3)`; `KH1` dùng `A`, `A`, `B` | Áp dụng A (còn 2); `KH1 đã dùng mã A`; Áp dụng B (còn 2) | Đúng như mong đợi |
| **Bẫy 2**: `add("A", 1)`; `KH1`, `KH2`, `KH3` dùng `A` | Áp dụng (còn 0); hết lượt; hết lượt; `remaining` = 0 | Đúng như mong đợi |
| **Bẫy 3**: `add(" xanh50 ", 5)`; `use("KH001", "XANH50")`; `use(" kh001 ", "xanh50")`; `remaining("Xanh50")` | Áp dụng XANH50 (còn 4); `KH001 đã dùng mã XANH50`; 4 | Đúng như mong đợi |
| **Bẫy 4**: `add("XANH50", 2)`; `add("xanh50", 9)`; `remaining("XANH50")` | Đã thêm; `Mã đã tồn tại: XANH50`; vẫn là 2 | Đúng như mong đợi |
| **Bẫy 4**: `add("SANBAY", 0)`; `add("SANBAY", -3)`; `remaining("SANBAY")` | `Số lượt không hợp lệ: 0`; `Số lượt không hợp lệ: -3`; -1 | Đúng như mong đợi |
| **Bẫy 5**: 100.000 yêu cầu, 80.000 khách, 60.000 lượt | 60.000 áp dụng; 20.000 hết lượt; 20.000 đã dùng; còn 0; dưới 2 giây | Đúng như mong đợi; khoảng 0,12 giây |
| **Mã lạ**: sổ rỗng, `use("KH1", "c")` | `Mã không tồn tại: C`; `remaining("C")` = -1 | Đúng như mong đợi |

**Kịch bản riêng**: mã `TET` có 2 lượt, ba khách `KH001`, `KH002`, `KH003`; `KH001` dùng lại mã hai lần xen giữa.

| Lệnh | Dự đoán | Chạy thật |
|---|---|---|
| `use("KH001", "TET")` | `Áp dụng TET cho KH001 (còn 1 lượt)` | Khớp |
| `use("KH001", "TET")` | `KH001 đã dùng mã TET` | Khớp |
| `use("KH002", "TET")` | `Áp dụng TET cho KH002 (còn 0 lượt)` | Khớp |
| `use("KH001", "TET")` | `KH001 đã dùng mã TET` (không phải "hết lượt", vì "đã dùng" được kiểm tra trước) | Khớp |
| `use("KH003", "TET")` | `Mã TET đã hết lượt` | Khớp |

Kết quả chạy: `python luot_dung_ma.py` in đúng 9 dòng của đề; `pytest -q` → `6 passed`.

## 7. Độ phức tạp

Gọi m là số mã, u là số lần áp dụng thành công. Độ dài mã khách và mã khuyến mãi coi như hằng số.

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `normalize` | O(1), vì chuỗi ngắn (O(L) với chuỗi dài L) | O(1) |
| `add_code` | O(1) trung bình: một lần tra và một lần ghi dict | O(1): thêm tối đa một khóa |
| `use` | O(1) trung bình: tra dict, tra set, ghi dict, thêm vào set | O(1): thêm tối đa một cặp |
| `remaining` | O(1) trung bình: một lần `dict.get` | O(1) |

Cả sổ `PromoBook` chiếm **O(m + u)** bộ nhớ: m khóa trong dict và u cặp trong set. Yêu cầu bị từ chối không chiếm thêm bộ nhớ. "Trung bình" là vì khi nhiều khóa va chạm, một lần tra bảng băm có thể chậm hơn; xử lý q yêu cầu tốn O(q) trung bình.
