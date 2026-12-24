# Bài 3 — Đơn ưu tiên của khách VIP ở GHN

Bản tham khảo có sử dụng Codex. Đề trên LMS ghi AI-0.

## Lỗi biên phải trong find_phone

Danh sách mẫu có 4 số và các chỉ số hợp lệ từ 0 đến 3. Khi tra `0988888888`, mã cũ chạy như sau.

| Vòng | lo | hi | mid | Kết quả |
| --- | ---: | ---: | ---: | --- |
| 1 | 0 | 4 | 2 | `0938765432` nhỏ hơn số cần tìm, nên đặt lo = 3. |
| 2 | 3 | 4 | 3 | `0977001122` nhỏ hơn số cần tìm, nên đặt lo = 4. |
| 3 | 4 | 4 | 4 | Truy cập `phones[4]` gây `IndexError`. |

Dòng `hi = len(phones)` làm câu hỏi “đoạn đang xét có nằm trong chỉ số hợp lệ không?” có đáp án **không** ngay khi khởi tạo, trước vòng 1. Đến vòng 3, `mid` mới thực sự vượt biên. Nếu số tồn tại thì mỗi lần thu hẹp vẫn giữ lại vị trí của nó, nên hàm gặp số đó và trả kết quả trước khi truy cập chỉ số 4.

Với danh sách rỗng, mã cũ đặt lo = hi = 0. Điều kiện `lo <= hi` đúng, mid = 0 và lần truy cập đầu tiên đã lỗi. Sửa thành `hi = len(phones) - 1` thì hi = -1 khi rỗng, nên hàm bỏ qua vòng lặp và trả `None`.

## Lỗi lọc đơn ở vị trí 0

Chỉ sửa biên phải sẽ cho `['GH10052', 'GH10088']`. Đơn `GH10021` bị thiếu vì `find_phone(vip, "0901112233")` trả `0`. Trong `if find_phone(vip_phones, phone):`, Python coi `0` là sai nên không thêm đơn.

Điều kiện đúng là `if find_phone(vip_phones, phone) is not None:`. Điều kiện `>= 0` gây `TypeError` khi số không có vì Python không so sánh `None` với số nguyên theo cách đó.

Với m đơn và n số VIP, mỗi đơn thực hiện một lần tìm nhị phân. Thời gian là O(m log n) với n từ 2 trở lên, so với O(mn) khi tìm tuần tự. Nếu danh sách VIP rỗng, mỗi lần tra trả ngay và tổng thời gian là O(m).

## Ca kiểm thử đã chạy

| Danh sách | Số cần tìm | Mong đợi | Thực tế |
| --- | --- | --- | --- |
| Rỗng | 0901112233 | `None` | `None` |
| Mẫu | 0800000000, nhỏ hơn mọi số VIP | `None` | `None` |
| Mẫu | 0988888888, lớn hơn mọi số VIP | `None` | `None` |
| Mẫu | 0901112233, vị trí đầu | `0` | `0` |
| Mẫu | 0977001122, vị trí cuối | `3` | `3` |

Kịch bản chính in đủ ba đơn ưu tiên theo thứ tự đầu vào. Bộ kiểm thử gốc đạt 5/5.
