# Bài 3: Thiết kế màn hình đánh giá quán sau khi giao hàng

## Bước 1: Phân tích 4 tình huống

| Tình huống | Gửi được không? | Vì sao |
|---|---|---|
| **A:** 5 sao, không chọn lý do, không viết nhận xét | **Có** | Chấm 4 hoặc 5 sao thì không bắt buộc chọn lý do. |
| **B:** 2 sao, chưa chọn lý do nào | **Không** | Chấm 1 đến 3 sao thì bắt buộc chọn ít nhất 1 lý do. |
| **C:** 3 sao, đã chọn "Món nguội", nhận xét 215 ký tự | **Không** | Nhận xét vượt giới hạn 200 ký tự. |
| **D:** mở lại đơn hàng sau 49 giờ | **Không** | Chỉ được gửi đánh giá trong vòng 48 giờ. |

Ở tình huống C, khách đã làm đúng phần lý do nên lỗi chỉ nằm ở độ dài nhận xét. Nhận xét vượt 215 − 200 = **15 ký tự**.

## Bước 2: User flow ngắn 
<img width="583" height="600" alt="image" src="https://github.com/user-attachments/assets/a56ff442-6f8c-4f10-91a4-680b152db6ea" />

## Bước 3: Wireframe màn hình Đánh giá (đen, trắng, xám, chữ tiếng Việt)

```
┌──────────────────────────────────────┐
│  ←   Đánh giá đơn hàng               │
├──────────────────────────────────────┤
│        ☆   ☆   ☆   ☆   ☆             │
├──────────────────────────────────────┤
│  Cụm lý do (chỉ hiện khi 1–3 sao)    │
│  [ Món nguội ]  [ Giao chậm ]        │
│  [ Thiếu món ]  [ Lý do khác ]       │
├──────────────────────────────────────┤
│  ┌────────────────────────────────┐  │
│  │ Nhận xét (không bắt buộc)      │  │
│  │                                │  │
│  └────────────────────────────────┘  │
│                           0/200      │
├──────────────────────────────────────┤
│  Chọn ít nhất 1 lý do để quán        │
│  cải thiện nhé                       │
├──────────────────────────────────────┤
│  [ Bỏ qua ]   [ Gửi đánh giá ]       │
└──────────────────────────────────────┘
```

**Các thành phần:**
- **5 ngôi sao:** khách chấm từ 1 đến 5 sao.
- **Cụm lý do:** chỉ hiện khi khách chấm 1 đến 3 sao.
- **Ô nhận xét:** có bộ đếm 0/200 để khách biết còn bao nhiêu ký tự.
- **Câu nhắc:** "Chọn ít nhất 1 lý do để quán cải thiện nhé" có 42 ký tự, dưới giới hạn 60.
- **Nút Bỏ qua:** luôn có để khách thoát được.
- **Nút Gửi đánh giá:** bị khóa khi chưa đủ điều kiện.

**Lưu ý:** nếu nhận xét vượt 200 ký tự thì bộ đếm phải chuyển sang màu đỏ và nút "Gửi đánh giá" phải bị khóa.
