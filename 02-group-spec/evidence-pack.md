# Evidence Pack — Chatbot hỗ trợ đặt lịch khám bệnh viện

Nộp kèm thin SPEC cuối Day 05.

## 1. Nhóm và track

**Tên nhóm:** Nhóm Chatbot đặt lịch khám bệnh viện  
**Track:** Healthcare / Hospital service workflow  
**Product/app đã chọn:** Chatbot hỗ trợ đặt lịch khám cho bệnh viện  
**Build slice đang nghĩ:** Chatbot hỏi nhanh triệu chứng/mục tiêu đi khám, gợi ý chuyên khoa phù hợp, đề xuất 2-3 khung giờ còn trống và chỉ tạo lịch sau khi user xác nhận.

## 2. Self-use evidence

Nhóm tự mô phỏng workflow đặt lịch khám của một bệnh nhân lần đầu đi khám tại bệnh viện.

| Observation | Screenshot/link | Path liên quan | Điều học được |
|---|---|---|---|
| Khi user chỉ nói "tôi đau bụng muốn đặt lịch khám", hệ thống không nên nhảy thẳng tới đặt lịch vì còn thiếu mức độ đau, thời gian đau, dấu hiệu nguy hiểm và chuyên khoa. | Screenshot self-use sẽ bổ sung trong Day 06 khi prototype chạy. | Low-confidence | Chatbot cần hỏi 2-4 câu phân loại trước khi gợi ý chuyên khoa. |
| User thường không biết nên chọn Nội tổng quát, Tiêu hóa, Tim mạch hay Cấp cứu nếu chỉ mô tả triệu chứng bằng ngôn ngữ đời thường. | Ghi chú self-use từ nhóm. | Happy / Low-confidence | AI hữu ích nhất ở bước chuyển mô tả triệu chứng thành gợi ý chuyên khoa, nhưng không được chẩn đoán bệnh. |
| Nếu user nhập triệu chứng có dấu hiệu nguy hiểm như "đau ngực dữ dội", "khó thở", "ngất", chatbot không nên tiếp tục flow đặt lịch thường. | Test case dự kiến. | Failure | Cần red-flag path: dừng đặt lịch thường và hướng dẫn liên hệ cấp cứu/nhân viên bệnh viện. |
| Sau khi có chuyên khoa, user vẫn cần thông tin slot khám rõ ràng: ngày, giờ, bác sĩ/khoa, chi phí dự kiến nếu có, và cách sửa thông tin. | Ghi chú self-use từ nhóm. | Correction | Prototype phải có bước xác nhận và cho phép sửa chuyên khoa/giờ khám trước khi tạo lịch. |

## 3. User / review / social evidence

Nhóm đã thu thập bằng chứng công khai từ hệ thống đặt lịch khám thực tế của Bệnh viện Bạch Mai (website bachmai.gov.vn, app Bạch Mai Care trên App Store, và các bài hướng dẫn/giải đáp chính thức của bệnh viện) để kiểm chứng các giả định ban đầu.

| Quote / review / observation | Nguồn | User là ai? | Pain/failure mode |
|---|---|---|---|
| Nhiều người dân gọi nhầm vào Hotline hoặc inbox Fanpage của bệnh viện để đặt lịch, nhưng các kênh này không có chức năng và không được phân quyền đặt lịch khám. | Bài hướng dẫn chính thức của BV Bạch Mai (bachmai.gov.vn). | Bệnh nhân/người nhà lần đầu đặt lịch, chưa rõ kênh đúng. | User không biết đặt lịch ở đâu, chọn sai kênh → mất thời gian, không đặt được lịch. |
| Bệnh viện công bố FAQ chính thức cho lỗi "Đăng nhập" — app báo lỗi, không đăng nhập được hoặc không xem được kết quả khám (do dùng bản app cũ). | Bài "Giải đáp thắc mắc về ứng dụng Bạch Mai Care" (bachmai.gov.vn). | Người bệnh tự dùng app để đặt lịch/tra cứu. | Workflow đặt lịch bị chặn ngay từ bước đăng nhập → bỏ cuộc, quay lại xếp hàng. |
| App hiện chỉ hỗ trợ đăng ký 1 chuyên khoa cho mỗi lần đặt lịch; muốn khám thêm khoa khác phải chờ bác sĩ thăm khám rồi mới tư vấn thêm. | FAQ chính thức Bạch Mai Care (bachmai.gov.vn). | Người bệnh có nhiều triệu chứng, không chắc cần khám mấy khoa. | User phải tự quyết định chọn 1 khoa ngay từ đầu mà không có hỗ trợ → dễ chọn sai khoa. |
| Bệnh viện phải liên tục nhắc người dùng "xóa app cũ, tải đúng bản Bạch Mai Care - Hồ sơ sức khỏe"; ghi chú cập nhật app (App Store) thừa nhận sửa lỗi và tối ưu chức năng đặt lịch qua nhiều phiên bản. | Trang app Bạch Mai Care trên App Store + thông báo của bệnh viện. | Người dùng phổ thông cài app trên điện thoại. | Trải nghiệm đặt lịch chưa ổn định, gây nhầm lẫn và lỗi lặp lại. |

### Phỏng vấn người dùng thật (bổ sung trước M1)

Nhóm đã phỏng vấn nhanh 1 người từng đặt lịch khám tại bệnh viện lớn. Trích các ý chính:

| Quote trực tiếp | User là ai? | Pain/insight |
|---|---|---|
| "Khó nhất là không biết nên đăng ký khoa nào cho đúng bệnh của mình." | Người từng tự đặt lịch khám tại bệnh viện lớn. | Xác nhận pain cốt lõi: chọn chuyên khoa, không phải thao tác đặt lịch. |
| "Tôi lên Google tìm nhưng mỗi nơi nói một kiểu nên khá rối." | (cùng người trên) | Nguồn thông tin hiện tại phân tán, mâu thuẫn → user không ra quyết định được. |
| "Có lúc đăng ký đại một khoa rồi đến nơi mới được hướng dẫn chuyển... Mất thời gian chờ đợi, đôi khi phải lấy số lại từ đầu." | (cùng người trên) | Hệ quả chọn sai khoa: tốn thời gian, phải làm lại thủ tục. |
| "Rất hữu ích. Tôi chỉ cần biết nên bắt đầu từ đâu thôi." (về ý tưởng chatbot gợi ý khoa từ triệu chứng) | (cùng người trên) | Xác nhận giá trị build slice: user cần điểm bắt đầu, không cần chẩn đoán. |
| "Tôi muốn biết bác sĩ nào phù hợp, thời gian khám còn trống, chi phí dự kiến và hướng dẫn chuẩn bị trước khi khám." | (cùng người trên) | Mở rộng scope mong muốn: bác sĩ, slot, chi phí, chuẩn bị trước khám. |

**Ghi chú trung thực:** Đây là 1 phỏng vấn. Để đủ mạnh trước checkpoint M1, nhóm nên phỏng vấn thêm 1-2 người nữa để kiểm tra pain có lặp lại không.

**Cách kiểm chứng:** Các bằng chứng trên lấy từ chính tài liệu công khai của Bệnh viện Bạch Mai và App Store (không phải giả định). Trước checkpoint M1 Day 06, nhóm sẽ bổ sung thêm 2-3 phỏng vấn nhanh người từng đặt lịch khám tại Bạch Mai để xác nhận lại các pain này bằng quote trực tiếp.

## 4. Competitor / analog evidence

| App / mô hình tham khảo | Họ xử lý task này thế nào? | Pattern học được | Có áp dụng trong 1 ngày không? |
|---|---|---|---|
| Form đặt lịch bệnh viện truyền thống | User tự chọn chuyên khoa, ngày, giờ, thông tin cá nhân. | Form rõ ràng nhưng không giúp user quyết định nên khám khoa nào. | Có. Dùng form xác nhận cuối flow. |
| Chatbot chăm sóc khách hàng | Thu thập intent, hỏi thêm thông tin, chuyển nhân viên khi không chắc. | Cần có confidence thấp và human handoff. | Có. Dùng trạng thái "AI chưa đủ chắc" và đề nghị nhân viên hỗ trợ. |
| Symptom checker / medical triage assistant | Hỏi triệu chứng theo bước, phân loại mức độ khẩn cấp, nhắc không thay thế bác sĩ. | Không chẩn đoán; chỉ gợi ý hướng đi và cảnh báo red flag. | Có một phần. Chỉ làm rule red-flag + gợi ý chuyên khoa đơn giản. |

## 5. Evidence -> Insight

```text
Evidence nổi bật nhất:
User mô tả nhu cầu khám bằng triệu chứng đời thường, nhưng hệ thống đặt lịch thường yêu cầu họ tự biết chuyên khoa và tự chọn slot.

Insight:
User không chỉ gặp vấn đề "không có chatbot đặt lịch".
Thật ra họ cần hỗ trợ ra quyết định an toàn trước khi đặt lịch: nên khám khoa nào, khi nào cần cấp cứu/nhân viên thật, và thông tin nào phải xác nhận trước khi tạo lịch.

Opportunity:
AI có thể giúp bằng cách biến mô tả triệu chứng thành gợi ý chuyên khoa + slot khám phù hợp, trong khi vẫn kiểm soát rủi ro bằng red-flag detection, low-confidence fallback và bước user xác nhận.
```

## 6. Evidence đổi SPEC như thế nào?

- [x] Đổi user chính.
- [x] Đổi pain statement.
- [x] Đổi build slice.
- [x] Đổi Auto/Aug decision.
- [x] Đổi 4 paths.
- [x] Đổi failure mode.
- [x] Đổi owner/test plan.

Ghi rõ 1-2 thay đổi quan trọng:

```text
Trước evidence, nhóm định build chatbot đặt lịch khám tổng quát: hỏi thông tin cá nhân, chọn bác sĩ, chọn ngày giờ, lưu lịch.

Sau evidence, nhóm đổi thành build một slice hẹp hơn:
Bệnh nhân lần đầu mô tả triệu chứng -> AI hỏi thêm 2-4 câu -> gợi ý chuyên khoa và 2-3 slot khám -> user xác nhận -> tạo lịch nháp.

Lý do:
Rủi ro lớn nhất không nằm ở thao tác đặt lịch, mà ở bước user không biết chọn chuyên khoa và AI có thể xử lý sai triệu chứng nguy hiểm. Slice mới vừa nhỏ hơn để demo trong 1 ngày, vừa thể hiện rõ giá trị AI và failure path.
```
