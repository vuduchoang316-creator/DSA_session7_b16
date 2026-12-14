# Phân tích và thiết kế: phát hiện danh sách phát bị lặp vòng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trường hợp bình thường | Trường hợp đặc biệt / bẫy |
|---|---|---|---|
| has_loop_v1(head) | head: Node hoặc None, là node đầu danh sách liên kết đơn | Trả về False nếu đi tới None; trả về True nếu gặp lại chính node đã đi qua | Vòng về đầu, vòng về giữa hoặc node tự trỏ đều trả True; danh sách rỗng, một node kết thúc ở None, hoặc giá trị bài bị lặp nhưng node khác nhau đều trả False. Không thay đổi danh sách. |
| has_loop_v2(head) | head: Node hoặc None, là node đầu danh sách liên kết đơn | Trả về False nếu con trỏ nhanh đi tới None; trả về True nếu hai con trỏ gặp nhau | Các trường hợp vòng và không vòng giống has_loop_v1, kể cả danh sách rỗng, node tự trỏ và mã bài trùng lặp. Không thay đổi danh sách. |
| count_message(head) | head: Node hoặc None, là node đầu danh sách liên kết đơn | Trả về “Danh sách phát có n bài.” nếu có n node và không có vòng | None trả “Danh sách phát đang trống.”; danh sách có vòng trả “Danh sách phát bị lặp vòng, không thể đếm.” để tránh duyệt vô hạn. |

Lặp vòng được xác định bằng việc thăm lại cùng một node, không phải bằng việc trùng giá trị value.

## 2. Giải pháp 1: ghi nhớ các node đã thăm

Ý tưởng: Duyệt danh sách từ head và lưu từng node đã thăm vào một tập hợp. Trước khi lưu node hiện tại, kiểm tra node đó đã có trong tập hợp chưa; nếu có thì đã quay lại đúng node cũ và danh sách có vòng.

Hình minh họa (vòng từ node cuối về ZM003):

```text
ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005
                   ^                         |
                   +-------------------------+

Đã ghi nhớ: {ZM001, ZM002, ZM003, ZM004, ZM005}
Node tiếp theo là ZM003, đã có trong tập hợp => có vòng.
```

Tập hợp chứa tham chiếu tới các đối tượng Node, vì vậy hai node có cùng value nhưng là hai đối tượng khác nhau vẫn được xem là hai node riêng.

Mã giả:

```text
seen = tập hợp rỗng
current = head
trong khi current khác None:
    nếu current đã nằm trong seen:
        trả về True
    thêm current vào seen
    current = current.next
trả về False
```

Vì sao luôn dừng: Nếu danh sách không có vòng, con trỏ tới None sau hữu hạn node. Nếu có vòng, sau khi duyệt hết phần đầu danh sách và một vòng, current sẽ là node đã nằm trong seen, lúc đó hàm trả về True.

## 3. Giải pháp 2: hai con trỏ Floyd

Ý tưởng: Dùng slow đi một liên kết mỗi lượt và fast đi hai liên kết. Nếu danh sách kết thúc thì không có vòng; nếu có vòng, fast sẽ đuổi kịp slow bên trong vòng.

Hình minh họa (vòng từ node cuối về ZM003):

```text
ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005
                   ^                         |
                   +-------------------------+

Trong phần vòng, fast tiến nhanh hơn slow một node mỗi lượt;
cuối cùng hai con trỏ cùng chỉ tới một node => có vòng.
```

Mã giả:

```text
slow = head
fast = head
trong khi fast khác None và fast.next khác None:
    slow = slow.next
    fast = fast.next.next
    nếu slow chính là fast:
        trả về True
trả về False
```

Vì sao luôn dừng: Với danh sách không vòng, fast tiến tối đa hai liên kết mỗi lượt và cuối cùng tới None hoặc node cuối có next = None. Với danh sách có vòng, fast và slow di chuyển trong một số hữu hạn node đầu; trong vòng, khoảng cách giữa chúng giảm một node mỗi lượt theo modulo độ dài vòng, nên chúng sẽ gặp nhau.

## 4. So sánh và lựa chọn

| Tiêu chí | Giải pháp 1: tập hợp node đã thăm | Giải pháp 2: Floyd hai con trỏ |
|---|---|---|
| Thời gian (Big-O) | O(n) | O(n) |
| Bộ nhớ dùng thêm (Big-O) | O(n), lưu các node đã thăm | O(1), chỉ giữ một số lượng cố định con trỏ |
| Luôn dừng? | Có: kết thúc tại None hoặc phát hiện node đã có trong tập hợp | Có: danh sách thẳng làm fast tới None; nếu có vòng, hai con trỏ sẽ gặp nhau |
| Dễ đọc, dễ bảo trì | Trực quan, dễ giải thích; cần hiểu tập hợp lưu node chứ không chỉ lưu mã | Cần hiểu hai tốc độ con trỏ và lý do chúng gặp nhau, nhưng không phụ thuộc cấu trúc phụ |
| Phù hợp với bối cảnh | Dễ dùng để kiểm tra, nhưng phải cấp phát bộ nhớ tỷ lệ với kích thước danh sách | Phù hợp nhất cho điện thoại và danh sách tới 10.000 bài vì không cần bộ nhớ tăng theo số node |

Với 10.000 bài không lặp vòng:

- Giải pháp 1 phải ghi nhớ 10.000 tham chiếu node trong tập hợp.
- Giải pháp 2 chỉ cần hai biến con trỏ (slow, fast); bộ nhớ phụ không tăng theo số bài.

Chọn has_loop_v2 trong count_message: Hai giải pháp đều chạy O(n) và phát hiện đúng chu trình, nhưng Floyd chỉ dùng O(1) bộ nhớ phụ. Điều này phù hợp với yêu cầu kiểm tra mỗi lần mở danh sách trên điện thoại. Sau khi xác nhận không có vòng, count_message mới duyệt lần nữa để đếm; tổng thời gian vẫn là O(n).

## 5. Chạy tay

Ký hiệu None là không trỏ tới node nào. Danh sách bình thường gồm ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005 -> None. Danh sách có vòng dùng cùng năm node nhưng ZM005.next = ZM003.

### Giải pháp 1, danh sách bình thường

| Bước | current | seen sau bước | Kết quả |
|---:|---|---|---|
| 0 | ZM001 | {} | Chưa kết thúc |
| 1 | ZM002 | {ZM001} | Chưa kết thúc |
| 2 | ZM003 | {ZM001, ZM002} | Chưa kết thúc |
| 3 | ZM004 | {ZM001, ZM002, ZM003} | Chưa kết thúc |
| 4 | ZM005 | {ZM001, ZM002, ZM003, ZM004} | Chưa kết thúc |
| 5 | None | {ZM001, ZM002, ZM003, ZM004, ZM005} | Trả False |

### Giải pháp 1, danh sách bị lặp vòng về ZM003

| Bước | current | seen trước khi kiểm tra | Kết quả |
|---:|---|---|---|
| 0 | ZM001 | {} | Chưa gặp lại |
| 1 | ZM002 | {ZM001} | Chưa gặp lại |
| 2 | ZM003 | {ZM001, ZM002} | Chưa gặp lại |
| 3 | ZM004 | {ZM001, ZM002, ZM003} | Chưa gặp lại |
| 4 | ZM005 | {ZM001, ZM002, ZM003, ZM004} | Chưa gặp lại |
| 5 | ZM003 | {ZM001, ZM002, ZM003, ZM004, ZM005} | Đã có trong seen, trả True |

### Giải pháp 2, danh sách bình thường

| Bước | slow | fast | Kết quả |
|---:|---|---|---|
| 0 | ZM001 | ZM001 | Khởi tạo |
| 1 | ZM002 | ZM003 | Chưa gặp nhau |
| 2 | ZM003 | ZM005 | Chưa gặp nhau |
| 3 | ZM003 | ZM005 | Điều kiện lặp sai vì fast.next là None; trả False |

### Giải pháp 2, danh sách bị lặp vòng về ZM003

| Bước | slow | fast | Kết quả |
|---:|---|---|---|
| 0 | ZM001 | ZM001 | Khởi tạo |
| 1 | ZM002 | ZM003 | Chưa gặp nhau |
| 2 | ZM003 | ZM005 | Chưa gặp nhau |
| 3 | ZM004 | ZM004 | Hai con trỏ cùng node, trả True |
