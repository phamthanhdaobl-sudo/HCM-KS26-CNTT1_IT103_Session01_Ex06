# HCM-KS26-CNTT1_IT103_Session01_Ex06
# RÀ SOÁT PROMPT C.R.A.F.T VÀ BẢN NHÁP CỦA AI

**Họ và tên:** Phạm Thành Đạo  
**Lớp:** HCM-KS26-CNTT1  
**Tên bài:** HCM-KS26-CNTT1_IT103_Session01_Ex06

---

# PHẦN 1. RÀ SOÁT PHÁT HIỆN LỖI

## 1.1. Phân tích 3 prompt theo khung C.R.A.F.T

| Thành phần | P1 | P2 | P3 |
|---|---|---|---|
| Context (Bối cảnh) | Thiếu: chưa nêu ứng dụng, màn hình và tình huống cụ thể. | Có nhưng chưa đầy đủ: chỉ nêu tổng đơn 80.000đ, chưa nêu chi tiết tiền món và phí giao hàng. | Có nhưng thiếu dữ liệu đơn hàng thực tế 64.000đ tiền món và 16.000đ phí giao hàng. |
| Role (Vai trò) | Thiếu vai trò của AI. | Có: UX Copywriter. | Thiếu vai trò của AI. |
| Action (Hành động) | Có nhưng quá chung chung: chỉ yêu cầu viết thông báo lỗi. | Có: viết 3 phương án nút CTA. | Có: viết câu nhắc ưu đãi. |
| Format (Định dạng) | Thiếu giới hạn và định dạng đầu ra. | Yếu: chỉ yêu cầu ngắn gọn, chưa quy định giới hạn tối đa 20 ký tự cho nút CTA. | Có: tối đa 60 ký tự. |
| Tone (Giọng điệu) | Thiếu yêu cầu về giọng điệu. | Có: thân thiện. | Có: rõ ràng, không đổ lỗi. |

**Nhận xét:**

- P1 thiếu gần như toàn bộ thông tin cần thiết, khiến AI dễ tạo ra nội dung chung chung, không đúng ngữ cảnh.
- P2 đã có đủ 5 thành phần nhưng Context và Format chưa cụ thể. Đặc biệt, yêu cầu ngắn gọn chưa đảm bảo nút CTA nằm trong giới hạn 20 ký tự.
- P3 đã có Action, Format và Tone tương đối rõ ràng nhưng thiếu Role và dữ liệu cụ thể của đơn hàng hiện tại.

## 1.2. Phát hiện lỗi trong 3 bản nháp AI

| Bản nháp | Lỗi phát hiện | Giải thích |
|---|---|---|
| D1 | Sai lệch số liệu | AI tính số tiền cần mua thêm là 26.000đ, trong khi chính xác phải là 36.000đ. |
| D2 | Vượt giới hạn ký tự | Nội dung có 43 ký tự, vượt giới hạn 20 ký tự là 23 ký tự. |
| D3 | Vi phạm UX Heuristic | Đổ lỗi cho người dùng, hiển thị mã lỗi kỹ thuật 503 khó hiểu và không đưa ra hướng xử lý tiếp theo. |

**Phân tích chi tiết:**

- **D1 – Sai phép tính:** Mốc ưu đãi chỉ tính tiền món ăn, không tính phí giao hàng. Vì vậy: 100.000đ − 64.000đ = 36.000đ. AI đã nhầm số tiền cần mua thêm.
- **D2 – Quá dài:** Câu “Xác nhận đặt món và thanh toán 80.000đ ngay” có 43 ký tự, vượt giới hạn thiết kế của nút CTA.
- **D3 – Trải nghiệm không tốt:** Cụm từ “vì bạn đặt quá muộn” khiến người dùng cảm thấy bị đổ lỗi. Mã lỗi 503 là thông tin kỹ thuật không cần thiết đối với người dùng phổ thông. Ngoài ra, nội dung không gợi ý hành động tiếp theo.

---

# PHẦN 2. NỘI DUNG CHUẨN HÓA

## 2.1. Viết lại P1 theo đầy đủ khung C.R.A.F.T

**Prompt P1 sau khi chuẩn hóa:**

**C – Context (Bối cảnh):**

Bạn đang viết nội dung UX Writing cho ứng dụng đặt đồ ăn ShopeeFood. Người dùng đang ở màn hình giỏ hàng, chọn một tô Phở bò tái giá 64.000đ, phí giao hàng 16.000đ, tổng thanh toán hiện tại là 80.000đ. Chương trình ưu đãi giảm 15.000đ phí giao hàng khi tiền món ăn đạt tối thiểu 100.000đ, không tính phí giao hàng và phụ phí. Ngoài ra, cần xử lý tình huống quán đã đóng cửa.

**R – Role (Vai trò):**

Bạn là một UX Copywriter chuyên nghiệp, có kinh nghiệm viết nội dung giao diện cho ứng dụng đặt đồ ăn, ưu tiên tính dễ hiểu và trải nghiệm người dùng.

**A – Action (Hành động):**

Hãy viết và tối ưu 3 nội dung sau:

1. Câu nhắc người dùng mua thêm món để đạt điều kiện giảm 15.000đ phí giao hàng.
2. Nội dung nút CTA thể hiện hành động đặt món và tổng thanh toán 80.000đ.
3. Thông báo khi quán đã đóng cửa, đồng thời gợi ý người dùng tìm quán tương tự.

**F – Format (Định dạng):**

- Câu nhắc ưu đãi: tối đa 60 ký tự.
- Nút CTA: tối đa 20 ký tự.
- Thông báo quán đóng cửa: tối đa 60 ký tự.
- Ghi số ký tự thực tế sau mỗi nội dung.
- Trình bày kết quả theo bảng gồm: Nội dung, Câu viết, Số ký tự.

**T – Tone (Giọng điệu):**

Thân thiện, rõ ràng, ngắn gọn, tự nhiên; không đổ lỗi cho người dùng, không sử dụng mã lỗi kỹ thuật khó hiểu. Luôn hướng dẫn người dùng biết bước tiếp theo cần thực hiện.

**Yêu cầu bổ sung:**

- Tính toán chính xác số tiền cần mua thêm dựa trên tiền món ăn, không cộng phí giao hàng vào mốc ưu đãi.
- Không tự ý thay đổi số liệu nghiệp vụ.
- Đảm bảo nội dung phù hợp với giao diện ứng dụng di động.

## 2.2. Viết lại 3 nội dung sau khi kiểm duyệt

### D1 – Câu nhắc ưu đãi

**Nội dung cũ:**  
“Giỏ 64.000đ: Mua thêm 26.000đ để được giảm 15.000đ phí giao hàng”

**Lỗi:** Tính sai số tiền cần mua thêm. Số tiền chính xác là 36.000đ.

**Nội dung sau khi sửa:**

“Giỏ 64.000đ: Mua thêm 36.000đ để giảm 15.000đ phí ship”

- Số ký tự: **54 ký tự**.
- Giới hạn: 60 ký tự.
- Kết quả: Đạt yêu cầu.

### D2 – Nút CTA

**Nội dung cũ:**  
“Xác nhận đặt món và thanh toán 80.000đ ngay”

**Lỗi:** Có 43 ký tự, vượt giới hạn 20 ký tự là 23 ký tự.

**Nội dung sau khi sửa:**

“Đặt món • 80.000đ”

- Số ký tự: **17 ký tự**.
- Giới hạn: 20 ký tự.
- Kết quả: Đạt yêu cầu.

### D3 – Thông báo quán đóng cửa

**Nội dung cũ:**  
“Rất tiếc, quán đã đóng cửa vì bạn đặt quá muộn. Lỗi 503.”

**Lỗi:**
- Đổ lỗi cho người dùng bằng cụm từ “vì bạn đặt quá muộn”.
- Sử dụng mã lỗi kỹ thuật 503 không thân thiện.
- Không gợi ý hành động tiếp theo.

**Nội dung sau khi sửa:**

“Quán hiện đã đóng cửa. Bạn thử tìm quán tương tự nhé.”

- Số ký tự: **53 ký tự**.
- Giới hạn: 60 ký tự.
- Kết quả: Đạt yêu cầu.

---

## 2.3. Bảng tổng hợp kết quả sau chuẩn hóa

| Nội dung | Câu viết sau khi sửa | Số ký tự | Giới hạn | Kết quả |
|---|---|---:|---:|---|
| D1 – Nhắc ưu đãi | Giỏ 64.000đ: Mua thêm 36.000đ để giảm 15.000đ phí ship | 54 | 60 | Đạt |
| D2 – Nút CTA | Đặt món • 80.000đ | 17 | 20 | Đạt |
| D3 – Báo quán đóng cửa | Quán hiện đã đóng cửa. Bạn thử tìm quán tương tự nhé. | 53 | 60 | Đạt |

---

## 2.4. Kết luận

Qua bài tập, em nhận thấy việc sử dụng khung C.R.A.F.T giúp tạo prompt rõ ràng và có định hướng hơn. Tuy nhiên, nội dung do AI tạo ra không phải lúc nào cũng chính xác và có thể mắc lỗi về số liệu, giới hạn ký tự hoặc giọng điệu giao tiếp.

Vì vậy, trước khi đưa nội dung vào giao diện thực tế, cần kiểm tra lại phép tính, đếm ký tự và đánh giá trải nghiệm người dùng. AI chỉ là công cụ hỗ trợ, người thiết kế vẫn phải chịu trách nhiệm kiểm duyệt nội dung cuối cùng.
