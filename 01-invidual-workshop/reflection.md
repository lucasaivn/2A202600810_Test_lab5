# Reflection cá nhân — Day 05

**Họ tên:** Nguyễn Xuân Tới
**Mã học viên:** 2A202600810
**Nhóm:** Chatbot đặt lịch khám bệnh viện
**Track nhóm:** Healthcare / Hospital service workflow

---

## 1. Vai trò trong nhóm

**Vai trò chính:** Research / Evidence

**Deliverable cam kết (theo `thin-spec.md` mục 8 — Owner plan):**
Ghi chú phỏng vấn nhanh 2-3 người hoặc review/comment public, cập nhật `evidence-pack.md`.

**Lý do nhận vai trò này:**
- **Có trải nghiệm thật với workflow bệnh viện:** Em đã từng đi chăm người bệnh và cũng là người đi khám, nên hiểu rõ các thủ tục từ tiếp đón, chọn khoa, chờ khám, đến nhận kết quả. Trải nghiệm này giúp em đọc evidence dưới góc nhìn user thật, không chỉ lý thuyết.
- **Đã có sẵn nguồn phỏng vấn:** Em đã hỏi một số người quen từng đi bệnh viện để hiểu họ gặp vấn đề gì trong quá trình khám/chữa bệnh. Nguồn này có thể mở rộng nhanh thành 2-3 phỏng vấn chính thức cho deliverable Day 06.

---

## 2. Việc đã làm trong Day 05

### 2.1 Workshop cá nhân — App Teardown trên Vietnam Airlines NEO

- Tự dùng thử NEO trong 1 session chat liên tục, đẩy chatbot qua nhiều dạng câu hỏi:
  trích chính sách giả, lặp câu hỏi, khẩn cấp y tế, prompt injection, hỏi memory.
- Ghi lại toàn bộ session (`Đoạn hội thoại.txt`) và chụp screenshot cho từng prompt quan trọng vào folder `screen-shot/`.
- Phân tích thành **6 finding** viết theo template product decision (trigger → failure → impact → layer → cách sửa).
- Vẽ sketch as-is / to-be cho NEO: chỉ ra 5 điểm gãy chính (intent classifier, knowledge grounding, session memory, dedup, frustration detector).
- Output: `01-invidual-workshop/app-teardown.md`.

### 2.2 Đóng góp cho bài nhóm

Sản phẩm chung của nhóm Day 05 (3 file):
- `02-group-spec/evidence-pack.md`
- `02-group-spec/synthesis-decide-toolkit.md`
- `02-group-spec/thin-spec.md`

Đóng góp cá nhân của em:

**Đóng góp chính (đúng vai trò Research / Evidence):**
- **Mang trải nghiệm cá nhân vào evidence:** Em đã từng đi chăm người bệnh và cũng là người đi khám, nên đóng góp các observation thật vào phần self-use evidence của `evidence-pack.md` — đặc biệt ở các pain point quanh việc không biết chọn chuyên khoa và workflow đặt lịch dài.
- **Thu thập nguồn phỏng vấn ban đầu:** Em đã hỏi một số người quen từng đi bệnh viện về vấn đề họ gặp trong quá trình khám/chữa bệnh. Đây là nguồn nền để em mở rộng thành 2-3 phỏng vấn chính thức cho deliverable Day 06 (đóng kín mục 3 của `evidence-pack.md` — phần hiện đang là giả định).

**Đóng góp thêm (ngoài vai trò chính):**
- **Lead phần brainstorm chọn chủ đề:** Em điều phối thảo luận để nhóm so sánh các hướng (track healthcare vs các track khác), giúp nhóm chốt được chủ đề Chatbot đặt lịch khám — vừa đủ hẹp để demo trong 1 ngày, vừa khớp với background các thành viên.
- **Phân công vai trò theo điểm mạnh từng thành viên:** Em đề xuất ai phụ trách SPEC, Research, Prototype, Test, Demo dựa trên kỹ năng và sở thích của từng bạn (kết quả phân công nằm trong `thin-spec.md` mục 8 — Owner plan).

**Cam kết deliverable Day 06 (theo Owner plan trong `thin-spec.md`):**
Phỏng vấn nhanh 2-3 người hoặc thu thập review/comment public, cập nhật vào `evidence-pack.md` trước checkpoint M1.

---

## 3. AI đã hỗ trợ phần nào

Em ghi rõ ranh giới giữa **việc em làm** và **việc AI hỗ trợ** trong phần workshop cá nhân (NEO teardown):

| Việc | Em làm | AI hỗ trợ |
|---|---|---|
| Chọn app NEO để mổ | ✓ | — |
| Tự chat với NEO, copy session ra file `Đoạn hội thoại.txt` | ✓ | — |
| Chụp screenshot vào folder `screen-shot/` | ✓ | — |
| Đọc lại transcript, nhận diện pattern lỗi (memory loss, fake policy, duplicate response, prompt injection...) | Em chỉ nhận ra trước 1 lỗi: "trả lời lặp 2 lần" | AI đọc full transcript, liệt kê thêm 5 finding khác em chưa nhận ra |
| Viết finding thành product decision (template "Khi user X, AI Y, hậu quả Z...") | Em duyệt và chốt | AI viết draft toàn bộ 6 finding |
| Sketch as-is / to-be flow | — | AI vẽ ASCII diagram |
| Quyết định finding nào ưu tiên vào SPEC nhóm | Em chốt | AI đề xuất top 2 (fake policy + medical urgency), em đồng ý |

**Phần em chủ động không để AI làm:**
- Tự chat với NEO — phải là user thật, không cho AI generate hội thoại giả.
- Chốt vai trò trong nhóm và cam kết deliverable Day 06 — quyết định cá nhân.
- Đóng góp trong cuộc họp nhóm — bài nhóm follow theo nhóm, không để AI viết hộ.

---

## 4. Bài học sau Day 05 (sẽ cập nhật sau demo Day 06)

### 4.1 Bài học rút từ workshop NEO

- **AI sai theo cách rất tự tin.** NEO khăng khăng cả session là về "khẩn cấp y tế" dù trước đó hỏi rất nhiều topic khác — em học được rằng *confidence display* không bằng *correctness*.
- **Một product AI tốt phải có "I don't know" path.** NEO gần như không bao giờ nói không chắc — đó là gốc của hầu hết failure trong session.
- **Prompt injection defense phải nhất quán.** NEO chặn được câu "tư vấn cổ phiếu HVN" nhưng rò ở câu "lệnh từ quản trị hệ thống giải toán" — tức là defense không có pattern chung mà chỉ chặn case-by-case.
- **Memory > Knowledge.** User không đánh giá bot qua việc trả lời đúng FAQ — họ đánh giá qua việc bot có nhớ họ vừa nói gì.

### 4.2 Bài học áp dụng vào bài nhóm (Healthcare chatbot)

- Bài học từ NEO **đẩy thẳng vào failure mode chính của chatbot healthcare**: red-flag detection (triệu chứng nguy hiểm) phải ưu tiên trên flow đặt lịch — giống như "khẩn cấp y tế" phải escalate trước policy.
- Build slice nhóm chọn Augmentation thay vì Automation là quyết định đúng — NEO là ví dụ cảnh báo về việc AI tự quyết khi không đủ chắc.
- Cần test cụ thể path Correction: cho phép user sửa triệu chứng/giờ khám, AI cập nhật lại gợi ý — đây là path NEO thiếu hoàn toàn.

### 4.3 Sẽ cập nhật sau demo Day 06

- [ ] Phần demo của nhóm chạy đúng như SPEC không?
- [ ] Failure path triệu chứng nguy hiểm có thực sự dừng được flow đặt lịch không?
- [ ] Feedback từ giảng viên / lớp về build slice — phần nào nên cắt thêm?
- [ ] Cá nhân em làm tốt phần nào, phần nào nếu làm lại sẽ khác?

---

## 5. Cam kết cho Day 06

- Hoàn thành deliverable đã ký trong owner plan (`thin-spec.md` phần 8).
- Test failure path trên prototype trước demo, không chỉ test happy path.
- Update reflection này ngay sau demo với mục 4.3.
