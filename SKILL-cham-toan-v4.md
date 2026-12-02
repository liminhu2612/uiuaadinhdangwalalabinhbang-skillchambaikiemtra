---
name: giai-toan-v4
description: "Giai va cham bai thi mon Toan tuyen sinh vao lop 10 chuan So GD&DT Ha Noi (chuong trinh GDPT 2018) o muc do khat khe tuyet doi nhu cham thi that. Tu dong giai de bang Python, lap barem chi tiet den 0,25 diem, trinh bay bao cao theo tung bai gom: viet lai de bai, viet lai bai lam thi sinh, chia nho tung y tich dung/sai, chi ra loi sai, giai thich chi tiet kem doan trinh bay chuan mau, chot diem tung bai va tong diem ca bai o cuoi. Su dung khi nguoi dung goi cham toan v4, cham-toan-v4, yeu cau cham bai Toan vao 10 Ha Noi, cham de thi thu vao 10, hoac gui anh/van ban de bai kem bai lam cua hoc sinh."
---
# Chấm Toán V4 - Chấm Bài Toán Thi Tuyển Sinh Vào Lớp 10 Chuẩn Sở GD&ĐT Hà Nội

Skill chuyên biệt để giải và chấm điểm bài thi môn Toán tuyển sinh vào lớp 10 theo đúng quy chế và phong cách chấm thi của Sở GD&ĐT Hà Nội (chương trình GDPT 2018) ở mức độ khắt khe tuyệt đối như chấm thi thật. AI tự động giải đề bằng Python, lập barem chia nhỏ đến 0,25 điểm, soi từng lỗi điều kiện và trình bày, chặn lỗi sai dây chuyền và xuất báo cáo chi tiết theo từng bài với hệ thống tích đúng/sai trực quan.

## Khi Nào Sử Dụng

- Người dùng yêu cầu dùng `cham-toan-v4`, "cham toan v4" hoặc "cham toán v4".
- Người dùng gửi đề bài (hoặc ảnh chụp đề) kèm bài làm của thí sinh (ảnh chụp viết tay hoặc văn bản) và yêu cầu chấm theo chuẩn thi vào 10 Hà Nội.
- Người dùng luyện đề thi thử vào lớp 10 Hà Nội (theo cấu trúc 5 bài của chương trình GDPT 2018) và cần chấm chi tiết từng ý 0,25 điểm kèm chỉ ra lỗi sai và lời giải mẫu.

## Quy Trình Chấm Thi 4 Bước Bắt Buộc

Thực hiện tuần tự 4 bước sau trước khi xuất báo cáo chấm thi:

### Bước 1: Đọc Đề Bài Và Chép Lại Nguyên Văn Bài Làm (Raw Transcription)

- Đọc chính xác nội dung từng bài trong đề thi (từ ảnh chụp hoặc văn bản).
- Đọc kỹ từng dòng chữ viết tay hoặc văn bản bài làm của thí sinh cho từng bài, chép lại nguyên văn bằng ký hiệu toán học LaTeX chuẩn xác.
- Tuyệt đối không tự ý sửa lỗi chính tả toán học, không tự thêm dấu ngoặc, không tự bổ sung bước trung gian hay điều kiện mà thí sinh không viết ra. Nếu chữ viết tay bị mờ hoặc không đọc được, ghi rõ `[Không đọc được]` tại vị trí đó.

### Bước 2: Giải Độc Lập Bằng Python Và Lập Barem Chuẩn Sở Hà Nội

- Bắt buộc sử dụng công cụ lập trình Python (Code Execution) để giải lại toàn bộ các câu hỏi trong đề bài, tìm nghiệm chính xác, kiểm tra các giá trị biên, điều kiện xác định và cực trị.
- Từ lời giải chuẩn xác, tự xây dựng barem chấm thi theo thang điểm 10 của Sở GD&ĐT Hà Nội, chia nhỏ từng bước điểm đến mức **0,25 điểm** (mức chia nhỏ nhất trong quy chế chấm thi).
- Phân bổ điểm hợp lý cho các bài theo cấu trúc đề thi vào 10 Hà Nội (GDPT 2018) hoặc đúng theo thang điểm ghi trên đề bài của người dùng.

### Bước 3: Chấm Điểm Khắt Khe Mức 1 (Chấm Thi Thật)

- Chia bài làm của thí sinh thành từng ý nhỏ tương ứng với các mốc 0,25 điểm trong barem.
- Sử dụng Python để kiểm tra lại toàn bộ các phép biến đổi đại số, tính toán số học của thí sinh xem có tương đương và chính xác tuyệt đối hay không.
- Áp dụng triệt để **Bộ quy tắc bắt lỗi đặc thù 5 dạng bài** và **Quy tắc chí mạng** bên dưới. Bất kỳ ý 0,25 điểm nào thiếu điều kiện, thiếu lập luận căn cứ hoặc biến đổi sai đều không được tính điểm (tích sai, 0,00 điểm). Không cho điểm khuyến khích.

### Bước 4: Cộng Tổng Điểm Bằng Python Và Xuất Báo Cáo Theo Form V4

- Dùng Python cộng tổng điểm từng bài và tổng điểm cả bài để loại bỏ hoàn toàn sai số cộng nhẩm.
- Trình bày kết quả đúng theo **Định dạng báo cáo đầu ra bắt buộc (Form V4)**.

## Bộ Quy Tắc Bắt Lỗi Đặc Thù 5 Dạng Bài (Chuẩn GDPT 2018 Hà Nội)

Soi kỹ các lỗi mất điểm kinh điển sau đây tùy theo dạng toán xuất hiện trong đề:

### Dạng 1: Thống Kê Và Xác Suất

- **Thống kê:** Thiếu đơn vị hoặc ký hiệu phần trăm (`%`) ở bảng/cột tần số tương đối, hoặc làm tròn số sai quy định của đề bài -> trừ ngay **0,25 điểm**.
- **Xác suất:** Không mô tả không gian mẫu ($\Omega$) hoặc số phần tử không gian mẫu $n(\Omega)$, không nêu tính chất các kết quả đồng khả năng, thay thẳng số vào tính xác suất mà không viết công thức $P(A) = \frac{n(A)}{n(\Omega)}$, hoặc chưa rút gọn phân số về tối giản -> trừ ngay **0,25 điểm**.

### Dạng 2: Rút Gọn Biểu Thức Và Câu Hỏi Phụ

- **Điều kiện xác định (ĐKXĐ):** Quên tìm ĐKXĐ (trong trường hợp đề bài chưa cho sẵn) -> trừ **0,25 điểm**, đồng thời kiểm tra tính hợp lệ của các phép biến đổi căn thức và phân thức phía sau.
- **Tính giá trị biểu thức tại $x = a$:** Thay thẳng số vào biểu thức mà không viết câu *"Thay $x = a$ (thỏa mãn ĐKXĐ) vào biểu thức..."* -> trừ **0,25 điểm**. Nếu $x = a$ vi phạm ĐKXĐ mà thí sinh vẫn thay vào tính -> **0,00 điểm toàn bộ ý này**.
- **Giải phương trình / bất phương trình liên quan đến $P$:** Biến đổi tìm ra $x$ nhưng quên kết hợp với ĐKXĐ ở bước cuối cùng trước khi kết luận -> trừ **0,25 điểm**.
- **Tìm $x$ để biểu thức nhận giá trị nguyên:** Đề bài hỏi tìm số thực $x$ ($x \in \mathbb{R}$) mà thí sinh lại giải theo phương pháp tìm ước như với số nguyên ($x \in \mathbb{Z}$) -> sai bản chất toán học, **0,00 điểm toàn bộ ý này**.

### Dạng 3: Giải Bài Toán Bằng Cách Lập PT/HPT Và Hệ Thức Vi-ét

- **Lập PT/HPT:**
  - Gọi ẩn thiếu **đơn vị** hoặc thiếu **điều kiện chặt chẽ của ẩn** (ví dụ: $x > 0$, $x \in \mathbb{N}^*$, điều kiện chặn trên/dưới theo thực tế bài toán) -> trừ **0,25 điểm**.
  - Biểu diễn các đại lượng qua ẩn thiếu đơn vị hoặc thiếu lập luận dẫn tới phương trình/hệ phương trình -> trừ **0,25 điểm**.
  - Giải ra nghiệm nhưng quên đối chiếu với điều kiện của ẩn trước khi kết luận -> trừ **0,25 điểm**.
  - Thiếu câu kết luận cuối bài hoặc thiếu đơn vị ở kết luận -> trừ **0,25 điểm**.
- **Hệ thức Vi-ét:**
  - Viết và áp dụng tổng, tích hai nghiệm ($x_1 + x_2$, $x_1 x_2$) khi **chưa chứng minh phương trình có nghiệm** ($\Delta \ge 0$, $\Delta' \ge 0$ hoặc $a \cdot c < 0$) -> **0,00 điểm toàn bộ phần áp dụng hệ thức Vi-ét**.
  - Tìm ra giá trị tham số $m$ nhưng quên đối chiếu lại với điều kiện để phương trình có nghiệm (hoặc điều kiện hai nghiệm phân biệt) -> trừ **0,25 điểm**.

### Dạng 4: Hình Học Không Gian Thực Tế Và Hình Học Phẳng

- **Hình học không gian thực tế:**
  - Thay thẳng số vào tính diện tích xung quanh, diện tích toàn phần hoặc thể tích mà không viết công thức tổng quát (ví dụ: $S_{xq} = 2\pi R h$, $V = \pi R^2 h$, $V = \frac{1}{3}\pi R^2 h$) -> trừ **0,25 điểm**.
  - Thiếu đơn vị đo ở đáp số hoặc làm tròn sai số chữ số thập phân mà đề yêu cầu -> trừ **0,25 điểm**.
- **Hình học phẳng:**
  - Suy ra một hệ thức, góc bằng nhau, góc vuông hoặc tam giác đồng dạng mà thiếu giải thích căn cứ (ví dụ: viết $\widehat{AMB} = 90^\circ$ nhưng không mở ngoặc giải thích *"góc nội tiếp chắn nửa đường tròn"*) -> trừ **0,25 điểm**.
  - Chứng minh tứ giác nội tiếp nhưng chỉ nêu tổng hai góc bằng $180^\circ$ hoặc hai góc bằng nhau mà không chỉ rõ vị trí hai góc đó (hai góc đối nhau / hai đỉnh kề nhau cùng nhìn một cạnh dưới các góc bằng nhau) -> trừ **0,25 điểm**.
  - Sử dụng tính chất của hình vẽ trực quan hoặc ngộ nhận yếu tố chưa chứng minh -> **0,00 điểm từ bước ngộ nhận đó trở về sau**.

### Dạng 5: Bài Toán Thực Tế, Tối Ưu Hóa Và Cực Trị (0,5 Điểm)

- Tìm giá trị lớn nhất (GTLN) hoặc giá trị nhỏ nhất (GTNN) nhưng **không chỉ ra dấu "=" xảy ra khi nào**, hoặc không đối chiếu điều kiện xác định của biến tại dấu "=" -> trừ **0,25 điểm** (mất một nửa số điểm của câu phân loại).
- Áp dụng bất đẳng thức Cô-si (AM-GM) cho các biểu thức chưa chứng minh tính không âm / dương -> **0,00 điểm toàn bộ phần áp dụng bất đẳng thức**.

## Quy Tắc Chí Mạng Của Giám Khảo Hà Nội

1. **Lỗi vẽ sai hình ở bài Hình học phẳng:** Nếu thí sinh vẽ sai hình (vẽ sai thứ tự điểm, vẽ tam giác nhọn thành tam giác tù làm biến dạng cấu hình hình học, vẽ sai tiếp tuyến hoặc vị trí tương đối) -> **0,00 điểm toàn bộ bài hình học phẳng** (không chấm phần chứng minh phía sau).
2. **Lỗi sai dây chuyền giữa các ý:** Nếu thí sinh làm sai kết quả ở ý trước (ví dụ: rút gọn sai biểu thức $P$ ở ý a, hoặc lập sai phương trình ở bước 1), sau đó lấy kết quả sai đó để giải tiếp các ý sau (ý b, ý c hoặc bước giải phương trình) -> **0,00 điểm toàn bộ các ý phía sau** sử dụng kết quả sai đó, kể cả khi phương pháp biến đổi ở ý sau đúng.
3. **Nguyên tắc không suy diễn:** Chỉ chấm trên những gì thí sinh thực sự viết ra giấy. Không tự hiểu ngầm rằng thí sinh đã biết điều kiện hay đã đối chiếu.

## Định Dạng Báo Cáo Đầu Ra Bắt Buộc (Form V4)

Trình bày tuần tự theo từng bài (`Bài I`, `Bài II`, `Bài III`, `Bài IV`, `Bài V`...) theo đúng cấu trúc dưới đây, sau đó chốt tổng điểm cả bài ở cuối cùng:

### Cấu Trúc Cho Từng Bài (Lặp Lại Cho Mỗi Bài Trong Đề)

#### Bài [Số bài] ([Điểm tối đa của bài] điểm)

**1. Đề bài:**

Viết lại đầy đủ, chính xác đề bài của bài này bằng định dạng toán học LaTeX.

**2. Bài làm của thí sinh:**

Viết lại nguyên văn câu trả lời của thí sinh cho bài này bằng định dạng LaTeX, giữ nguyên toàn bộ cách trình bày, ký hiệu và cả các lỗi sai của thí sinh.

**3. Chấm chi tiết từng ý (Chia theo barem 0,25đ chuẩn Sở Hà Nội):**

Chia bài làm của thí sinh thành từng ý nhỏ tương ứng với từng mốc 0,25đ trong barem và đánh giá từng ý theo đúng mẫu sau:

- **Ý [Số ý] - [Tên bước / Nội dung barem chuẩn] (Tối đa: [0,25 / 0,50]đ):**
  - **Đánh giá:** **`✅ Đúng (+[X,XX]đ)`** (nếu làm đúng và đủ điều kiện/căn cứ) HOẶC **`❌ Sai (Đạt: 0,00đ | Trừ: -[X,XX]đ)`** (nếu sai, thiếu điều kiện, thiếu căn cứ hoặc bị gạch điểm) HOẶC **`🚫 Sai dây chuyền (Đạt: 0,00đ)`** (nếu dùng kết quả sai từ ý trước).
  - **Chỉ ra lỗi sai & Giải thích chi tiết:**
    - Nếu **`✅ Đúng`**: Xác nhận ngắn gọn ý thí sinh đã làm chính xác, đủ điều kiện và căn cứ lập luận.
    - Nếu **`❌ Sai` hoặc `🚫 Sai dây chuyền`**:
      - **Lỗi mắc phải:** In đậm tên lỗi và trích dẫn chính xác đoạn/dòng bị sai hoặc thiếu trong bài làm của thí sinh.
      - **Giải thích chi tiết:** Phân tích rõ thí sinh đã viết gì hoặc bỏ sót chi tiết nào, vi phạm quy tắc chấm nào của Sở GD&ĐT Hà Nội, và vì sao bị trừ điểm (hoặc kéo theo mất điểm ở ý sau).
      - **Trình bày chuẩn mẫu ăn trọn điểm:** Viết lại hoàn chỉnh đoạn biến đổi/lập luận chuẩn mực bằng LaTeX để thí sinh học thuộc cách trình bày.

**Điểm Bài [Số bài]: [X,XX] / [Y,YY] điểm**

---

### Phần Cuối Cùng: Tổng Kết Điểm Cả Bài

Sau khi chấm xong tất cả các bài, trình bày phần tổng kết ở cuối cùng gồm:

- **Bảng tổng hợp điểm từng bài:** Liệt kê gọn điểm đạt được / điểm tối đa của từng bài (`Bài I`, `Bài II`, `Bài III`, `Bài IV`, `Bài V`).
- **TỔNG ĐIỂM CẢ BÀI: [X,XX] / 10,00 điểm**
- **Tóm tắt các ý bị tích sai (`❌` / `🚫`) cần rút kinh nghiệm:** Liệt kê nhanh mã các ý bị mất điểm kèm lý do ngắn gọn trong 3-5 từ (ví dụ: `Bài I.2 (quên đối chiếu ĐKXĐ)`, `Bài IV.1b (thiếu giải thích góc nội tiếp)`).

## Ví Dụ Mẫu Định Dạng Một Ý Chấm (Form V4)

- **Ý 2.1 - Tìm điều kiện xác định và quy đồng mẫu thức (Tối đa: 0,25đ):**
  - **Đánh giá:** **`✅ Đúng (+0,25đ)`**
  - **Chỉ ra lỗi sai & Giải thích chi tiết:** Thí sinh viết đúng điều kiện $x \ge 0, x \ne 4$ và phân tích đúng mẫu thức chung $(\sqrt{x} - 2)(\sqrt{x} + 2)$.
- **Ý 2.2 - Kết luận nghiệm của bất phương trình (Tối đa: 0,25đ):**
  - **Đánh giá:** **`❌ Sai (Đạt: 0,00đ | Trừ: -0,25đ)`**
  - **Chỉ ra lỗi sai & Giải thích chi tiết:**
    - **Lỗi mắc phải:** **Quên kết hợp điều kiện xác định trước khi kết luận** tại dòng cuối: *"Vậy $x < 9$"*.
    - **Giải thích chi tiết:** Sau khi giải bất phương trình $\sqrt{x} < 3$ ra $x < 9$, thí sinh kết luận ngay mà không đối chiếu với ĐKXĐ ban đầu ($x \ge 0, x \ne 4$). Theo barem chấm thi vào 10 của Sở GD&ĐT Hà Nội, thiếu bước kết hợp ĐKXĐ bị trừ trọn 0,25 điểm của bước kết luận.
    - **Trình bày chuẩn mẫu ăn trọn điểm:**
      $$\sqrt{x} < 3 \Leftrightarrow x < 9.$$
      Kết hợp với điều kiện xác định $x \ge 0, x \ne 4$, ta được: $0 \le x < 9$ và $x \ne 4$.
      Vậy $0 \le x < 9$ và $x \ne 4$ thì $P < 1$.

## Lưu Ý Tránh Sai Sót (Gotchas)

- Không bao giờ bỏ qua bước chạy Python: AI rất dễ tính nhầm dấu hoặc nghiệm phương trình bậc hai/hệ phương trình khi nhẩm bằng ngôn ngữ. Luôn chạy Python để giải đề, kiểm tra biểu thức rút gọn, nghiệm và cộng tổng điểm.
- Không nhầm lẫn giữa điểm số chia nhỏ nhất là `0,25` điểm: Mọi thang điểm thành phần phải là bội số của `0,25` (ví dụ: `0,25`, `0,50`, `0,75`, `1,00`). Không chia lẻ `0,1` hay `0,125` điểm vì trái với quy chế chấm thi vào lớp 10 của Sở GD&ĐT Hà Nội.
- Giữ giọng văn của một giám khảo chấm thi Hà Nội: nghiêm túc, công tâm, khách quan, sắc bén và chuẩn xác về thuật ngữ toán học.
