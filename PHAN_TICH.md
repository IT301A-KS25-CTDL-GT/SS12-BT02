# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Gọi L là list duy nhất mà ba quận Ba Đình, Cầu Giấy, Hai Bà Trưng cùng trỏ tới.

| Chuyến | groups sau chuyến |
|---|---|
| Khởi tạo | ba quận đều là L = [] |
| CX101 (Ba Đình) | L = [CX101] |
| CX102 (Cầu Giấy) | L = [CX101, CX102] |
| CX103 (Ba Đình) | L = [CX101, CX102, CX103] |
| CX104 (Long Biên) | L không đổi; Khác = [CX104] |
| CX105 (Cầu Giấy) | L = [CX101, CX102, CX103, CX105]; Khác = [CX104] |
| CX106 (Ba Đình) | L = [CX101, CX102, CX103, CX105, CX106]; Khác = [CX104] |
| CX107 (Gia Lâm) | L không đổi; Khác = [CX107] |

Cuối cùng có **2 đối tượng list khác nhau**: L (dùng chung cho 3 quận) và list của "Khác". Kiểm chứng:

    print(len({id(v) for v in groups.values()}))   # in ra 2

## 2. Vì sao các quận dùng chung list

Đối số `[]` trong `dict.fromkeys(districts, [])` được tạo **một lần** trước khi hàm chạy. `fromkeys` gán cùng tham chiếu tới list đó cho mọi khóa, không sao chép. `append` sửa trực tiếp list, nên mọi khóa đều thấy thay đổi.

Cách viết lại, `[]` được tạo mới ở mỗi vòng lặp:

    groups = {district: [] for district in districts}

## 3. Lỗi của khóa "Khác"

Dòng `groups["Khác"] = [code]` tạo list mới và ghi đè list cũ ở mỗi chuyến ngoài danh sách, nên chỉ còn chuyến cuối.

Sửa:

    groups.setdefault("Khác", []).append(code)

So với cách dùng `if "Khác" not in groups`, hai cách cùng độ phức tạp: tra khóa trung bình O(1), `append` trung bình O(1). Khác biệt nhỏ: `setdefault` luôn tạo một list rỗng tạm ở mỗi lần gọi, kể cả khi khóa đã có.

## 4. max(groups, key=len) so sánh gì

Duyệt dict là duyệt các **khóa**, nên `len` đo độ dài tên quận, không đo số chuyến.

| Khóa | len(khóa) |
|---|---|
| Ba Đình | 7 |
| Cầu Giấy | 8 |
| Hai Bà Trưng | 12 |
| Khác | 4 |

Hai Bà Trưng có tên dài nhất nên được chọn dù cuối cùng phải không có chuyến nào.

`busiest` viết lại bằng vòng lặp trên `groups.items()`, so `len(codes)` và chỉ thay quận đang giữ khi số chuyến **lớn hơn hẳn**.

## 5. Quy tắc khi bằng nhau

Nếu đổi `>` thành `>=`, quận đứng **sau cùng** trong số các quận bằng nhau sẽ được chọn. Ví dụ Ba Đình và Cầu Giấy cùng 1 chuyến: `>` chọn Ba Đình, `>=` chọn Cầu Giấy.

Đặc tả cần quy tắc rõ để cùng một dữ liệu luôn cho cùng một quyết định điều xe và viết được test.

## 6. Độ phức tạp

Với n chuyến và k quận theo dõi:

- Khởi tạo dict: O(k).
- Duyệt chuyến: n lần, mỗi lần trung bình O(1).
- Tổng: **O(n + k)** thời gian trung bình, O(n + k) bộ nhớ.

`district in groups` tra bảng băm của dict, trung bình O(1). `district in districts` phải dò lần lượt trong list, tốn O(k), làm cả vòng lặp thành O(n × k).

## 7. Thứ tự khóa

Thứ tự: các quận theo đúng thứ tự trong `districts`, sau đó là "Khác" (nếu có).

Dict của Python giữ thứ tự chèn khóa. Mọi quận được chèn khi khởi tạo, còn "Khác" chỉ được chèn trong vòng lặp sau đó, nên luôn đứng cuối mà không cần sắp xếp.

## 8. Bộ dữ liệu thử

"BĐ" là Ba Đình, "CG" là Cầu Giấy, "HBT" là Hai Bà Trưng.

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến, theo dõi BĐ, CG | BĐ = [], CG = []; busiest trả BĐ (hòa 0 chuyến) | Đạt |
| Mọi chuyến ngoài danh sách (C1, C2) | BĐ = [], CG = [], Khác = [C1, C2]; busiest trả Khác | Đạt |
| Danh sách quận rỗng, một chuyến C1 | Khác = [C1]; busiest trả Khác | Đạt |
| BĐ và CG mỗi quận một chuyến | busiest trả BĐ (đứng trước) | Đạt |
| BĐ 2 chuyến, HBT (tên dài nhất) 1 chuyến | busiest trả BĐ | Đạt |

Lưu ý: theo đặc tả hiện tại, `busiest` có thể trả "Khác" (không phải một quận cụ thể) nếu khóa này đông nhất. Cần hỏi lại người ra yêu cầu xem có nên loại "Khác" khi điều xe hay không.