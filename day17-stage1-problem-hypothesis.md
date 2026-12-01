# Lab ngày 17 · Chặng 1 — Đặt giả thuyết

**Case 5 — Ghi chú: Gom việc từ ghi chú**

- **Thời lượng:** 60 phút
- **Tên nhóm:** ………………………………………………
- **Thành viên:** ………………………………………………
- **Trạng thái:** Bản đề xuất để nhóm đối chiếu với suy luận cá nhân và thống nhất; chưa kiểm chứng.

## Mục tiêu

Reverse solution directive thành Problem Hypothesis và JTBD Hypothesis có thể kiểm chứng theo chuỗi:

**Solution → Change → Actor → Situation & Job → Pain → Evidence**

Tất cả nhận định về người dùng trong tài liệu này là giả thuyết, không phải dữ liệu phỏng vấn. Nhóm cần thực hiện 15 phút suy luận cá nhân không dùng AI theo yêu cầu bài lab trước khi hội tụ nội dung.

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

**Case đã chọn:** Case 5 — Ghi chú: Gom việc từ ghi chú.

### Solution directive

Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: 1. Tìm những câu có dạng việc cần làm. 2. Đoán hạn chót nếu ghi chú có nhắc ngày giờ. 3. Gom thành danh sách việc cần làm, xếp theo hạn. 4. Đặt nhắc việc cho từng mục.

| Thành phần | Solution đã mô tả | Giả định ngầm của solution |
|---|---|---|
| Trigger | Mỗi tối, tự chạy | Cuối ngày là thời điểm phù hợp để rà soát công việc. |
| Input | Ghi chú chữ, ảnh chụp, tin nhắn thoại trong ngày | Thông tin công việc nằm trong nhiều dạng ghi chú. |
| AI action | Nhận ra việc cần làm và đoán hạn | Người dùng chưa chuyển đầy đủ ghi chú thành việc cần làm; nội dung ghi chú có thể chứa thông tin về thời hạn. |
| Output | Danh sách việc có hạn, kèm nhắc việc | Việc tổ chức và nhắc lại công việc có thể giúp giảm bỏ sót. |
| User control | Người dùng sửa, xoá hoặc bỏ nhắc từng mục | Người dùng sẵn sàng rà soát và điều chỉnh kết quả. |

### Capability trung tính

Giúp người dùng nhận biết, tổ chức và theo dõi những công việc phát sinh từ các thông tin đã ghi lại, để có thể thực hiện chúng đúng thời điểm.

Capability này không phụ thuộc vào AI, hình thức ghi chú, thời điểm xử lý hoặc cơ chế thông báo cụ thể.

## 2. Change — Làm lộ chuỗi thay đổi được kỳ vọng

### Chuỗi thay đổi

**Solution:** Nhận diện và tổng hợp công việc từ ghi chú

→ **Thay đổi nhận thức:** Người dùng nhận biết các công việc cần thực hiện và thời hạn liên quan.

→ **Thay đổi hành vi:** Người dùng rà soát, xác nhận và đưa công việc vào kế hoạch thực hiện.

→ **Kết quả trung gian:** Công việc được theo dõi và xử lý đúng thời điểm hơn.

→ **Outcome kỳ vọng:** Giảm tình trạng bỏ sót công việc và trễ hạn do quên hoặc không nhận biết kịp thời.

### Các thay đổi được kỳ vọng

1. Người dùng nhận biết được những công việc còn tồn đọng trong các ghi chú đã tạo.
2. Người dùng chuyển từ việc chỉ lưu trữ thông tin sang chủ động rà soát, tổ chức và theo dõi công việc.
3. Người dùng giảm thời gian tìm kiếm lại thông tin, giảm bỏ sót công việc và giảm nguy cơ trễ hạn do quên.

### Phân biệt Output và Outcome

| Output — Team có thể tạo ra | Outcome — Team chỉ có thể ảnh hưởng |
|---|---|
| Danh sách việc cần làm | Giảm số công việc bị bỏ sót |
| Thông tin thời hạn | Giảm số lần trễ hạn do quên |
| Danh sách được sắp xếp | Giảm thời gian rà soát ghi chú |
| Thông báo nhắc việc | Cải thiện khả năng theo dõi công việc |

**Giả định quan trọng:** Nếu người dùng không xem, không tin tưởng hoặc không sử dụng danh sách công việc được tạo ra, solution chưa chắc tạo được outcome mong muốn. Nếu nguyên nhân trễ hạn là quá tải chứ không phải quên việc, việc tổng hợp danh sách có thể không giải quyết được vấn đề.

## 3. Actor — Xác định các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| Sinh viên, học viên | Ghi chú bài học, deadline, bài tập, công việc nhóm | Bỏ sót bài tập, quên deadline, mất thời gian tìm lại thông tin | Theo dõi tốt hơn công việc học tập |
| Nhân viên văn phòng | Ghi lại thông tin cuộc họp, yêu cầu và công việc phát sinh | Quên follow-up, bỏ sót đầu việc được giao | Giảm bỏ sót trách nhiệm công việc |
| Quản lý, trưởng nhóm | Ghi lại quyết định, phân công và các việc cần theo dõi | Quên kiểm tra tiến độ hoặc xử lý công việc phụ thuộc | Theo dõi công việc và phối hợp tốt hơn |
| Người ghi chú phục vụ đời sống cá nhân | Ghi lại lịch hẹn, việc gia đình, mua sắm và cam kết cá nhân | Quên lịch hẹn hoặc việc cần thực hiện | Quản lý công việc cá nhân tốt hơn |
| Đồng đội, người giao việc | Giao việc hoặc chờ kết quả từ người khác | Phải nhắc lại, chậm tiến độ do công việc bị bỏ sót | Giảm thời gian nhắc nhở và chờ đợi |

### Actor nhóm chọn để điều tra trước

Sinh viên, học viên có thói quen ghi chú thông tin liên quan đến học tập, bài tập, deadline và dự án nhóm.

### Vì sao chọn nhánh này thay vì actor khác?

- Có khả năng phát sinh nhiều công việc từ buổi học, trao đổi nhóm và thông báo khác nhau.
- Có thời hạn và trách nhiệm cụ thể, giúp tìm kiếm hậu quả thực tế của việc bỏ sót công việc.
- Có thể tiếp cận người thuộc nhóm actor này ngay trong buổi lab và tiếp tục fieldwork ở các ngày sau.
- Có thể khai thác tình huống gần đây thay vì yêu cầu interviewee tưởng tượng.

Đây là lựa chọn thu hẹp phạm vi điều tra ban đầu, không phải kết luận rằng actor này có pain lớn nhất.

## 4. Situation & Job — User đang cố làm gì trong tình huống nào?

### Chuỗi tình huống giả định

| Bước | Mô tả |
|---|---|
| Tình huống bắt đầu | Trong quá trình học tập hoặc làm dự án, học viên nhận được thông tin về một công việc cần thực hiện và ghi lại để xử lý sau. |
| User muốn hoàn thành việc gì | Nắm được các công việc mình cần thực hiện để không bỏ sót trách nhiệm và thời hạn. |
| Hiện tại họ có thể đang làm như thế nào | Dựa vào trí nhớ, đọc lại ghi chú, tìm kiếm thông tin hoặc tự chuyển công việc sang lịch và danh sách việc cần làm. |
| Điểm bắt đầu gặp vướng mắc | Khi cần xác định những công việc chưa hoàn thành, người dùng có thể phải rà soát nhiều thông tin hoặc không nhớ những việc đã ghi lại. |

### Mô tả Situation & Job

Khi đã ghi lại nhiều thông tin liên quan đến học tập và dự án trong ngày, học viên đang cố xác định những công việc cần thực hiện và thời hạn tương ứng bằng cách dựa vào trí nhớ, đọc lại ghi chú hoặc tự tổng hợp công việc vào các công cụ quản lý cá nhân.

### JTBD Hypothesis

> Khi cần sắp xếp các công việc học tập và dự án sau khi tiếp nhận nhiều thông tin trong ngày, tôi muốn nắm rõ những việc mình còn phải thực hiện và thời hạn liên quan, để có thể hoàn thành các trách nhiệm mà không bỏ sót cam kết hoặc deadline.

JTBD này vẫn tồn tại ngay cả khi không có AI, ứng dụng ghi chú hay tính năng nhắc việc.

## 5. Pain — Viết các cách giải thích cạnh tranh

### Pain Hypothesis A — Khó nhận biết và theo dõi công việc từ ghi chú

Khi cần xác định các công việc học tập và dự án chưa hoàn thành, học viên gặp khó khăn trong việc nhận biết đầy đủ những việc cần thực hiện vì thông tin công việc nằm xen lẫn trong nhiều nội dung ghi chú và chưa được chuyển thành một hệ thống theo dõi nhất quán, dẫn đến mất thời gian rà soát, bỏ sót công việc hoặc phát hiện deadline quá muộn.

### Pain Hypothesis B — Khó ưu tiên và phân bổ thời gian thực hiện công việc

Khi cần xác định các công việc học tập và dự án chưa hoàn thành, học viên gặp khó khăn trong việc hoàn thành công việc đúng thời hạn vì có nhiều nhiệm vụ cạnh tranh về thời gian và chưa xác định được thứ tự ưu tiên phù hợp, dẫn đến trì hoãn công việc, quá tải hoặc trễ deadline ngay cả khi đã biết rõ mình cần làm gì.

### So sánh hai giả thuyết

| Thành phần | Hypothesis A | Hypothesis B |
|---|---|---|
| Situation | Khi cần rà soát các công việc đã phát sinh | Khi cần rà soát các công việc đã phát sinh |
| Actor | Học viên có thói quen ghi chú | Học viên có thói quen ghi chú |
| Job | Xác định đầy đủ các việc cần thực hiện | Xác định và hoàn thành công việc đúng hạn |
| Barrier | Thông tin công việc xen lẫn trong ghi chú, khó theo dõi | Xung đột ưu tiên và hạn chế về thời gian |
| Consequence | Mất thời gian tìm kiếm, bỏ sót hoặc phát hiện công việc quá muộn | Trì hoãn, quá tải hoặc trễ deadline |
| Dấu hiệu phân biệt | Không nhận biết đầy đủ hoặc không nhớ kịp thời | Đã biết rõ công việc nhưng không thể thực hiện đúng kế hoạch |

### Giả thuyết nhóm chọn để điều tra trước: A

**Lý do chọn:**

- Có thể điều tra qua những hành vi cụ thể như ghi chú, tìm kiếm, rà soát và chuyển thông tin thành công việc.
- Có thể tìm bằng chứng từ những sự kiện gần đây, công việc bị bỏ sót và cách người dùng đã chủ động xử lý.
- Có thể phân biệt với giả thuyết B bằng cách xác định người dùng có nhận biết công việc và deadline trước khi hậu quả xảy ra hay không.
- Đây là điểm hợp lý để bắt đầu điều tra, nhưng chưa có cơ sở kết luận A quan trọng hơn B.

Nếu interviewee đã có danh sách công việc đầy đủ nhưng vẫn trễ hạn vì quá tải, nhóm cần xem xét chuyển trọng tâm sang giả thuyết B. Hai nguyên nhân cũng có thể cùng tồn tại hoặc có nguyên nhân khác ngoài A và B.

## 6. Evidence — Xác định điều cần tìm trước khi viết câu hỏi

### Evidence Map

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
|---|---|---|
| Situation có thật | User kể được một lần gần đây họ ghi lại thông tin công việc và sau đó phải tìm hoặc rà soát lại. | User không ghi chú công việc hoặc luôn quản lý công việc trực tiếp bằng một hệ thống riêng. |
| Pain có ý nghĩa | User kể được trường hợp mất nhiều công sức tìm lại công việc hoặc không phát hiện một việc cần thực hiện. | Việc tìm lại thông tin rất nhanh, không gây khó khăn hoặc không ảnh hưởng đáng kể. |
| Workaround tồn tại | User từng đọc lại ghi chú, tự lập checklist, sao chép việc sang lịch, đặt báo thức hoặc nhờ người khác nhắc. | User đã có phương pháp đơn giản, ổn định và hiệu quả; việc ghi chú không tạo ra khó khăn đáng kể. |
| Consequence tồn tại | Từng bỏ sót bài tập, phát hiện deadline muộn, phải làm gấp, bị đồng đội nhắc hoặc mất thời gian rà soát nhiều lần. | Không có hậu quả đáng kể, hoặc trễ hạn xảy ra dù user đã biết rõ công việc và thời hạn. |
| Pattern có lặp | User kể được nhiều tình huống tương tự xảy ra ở những thời điểm khác nhau. | Chỉ xảy ra một lần trong hoàn cảnh đặc biệt và không phản ánh cách làm việc thông thường. |

**Lưu ý:** Không có workaround không tự động bác bỏ pain; người dùng có thể chưa tìm được cách xử lý phù hợp.

### Mức độ giá trị của evidence

- **Evidence mạnh:** Sự kiện thực tế có trình tự, hành vi cụ thể, workaround, hậu quả hoặc tài liệu đối chiếu được user tự nguyện chia sẻ.
- **Evidence yếu:** Nhận xét chung về thói quen hoặc khó khăn nhưng không nhớ được tình huống cụ thể.
- **Không phải evidence kiểm chứng problem:** Lời khen tính năng, mong muốn giả định, dự đoán sẽ sử dụng sản phẩm hoặc đồng ý với ý kiến của interviewer.

## 7. Chốt Problem Hypothesis và park solution

### Problem Hypothesis nhóm mang sang Chặng 2

> Khi cần rà soát và lên kế hoạch cho các công việc học tập, bài tập và dự án, học viên có thói quen ghi chú gặp khó khăn trong việc xác định đầy đủ những việc cần thực hiện vì thông tin công việc nằm xen lẫn trong nhiều nội dung ghi chú và chưa được tổ chức thành một hệ thống theo dõi nhất quán, dẫn đến mất thời gian rà soát, bỏ sót công việc hoặc phát hiện thời hạn quá muộn.

### Điều gì phải đúng để giả thuyết đứng vững?

1. Học viên thực sự sử dụng ghi chú để lưu lại thông tin liên quan đến công việc cần thực hiện.
2. Một phần công việc trong ghi chú không được chuyển đầy đủ sang hệ thống theo dõi hiện tại.
3. User gặp khó khăn thực tế trong việc nhận biết hoặc tìm lại những công việc đó.
4. Khó khăn tạo ra chi phí về thời gian, công sức hoặc hậu quả đối với học tập và dự án.
5. Vấn đề có khả năng lặp lại và đủ quan trọng đối với user.
6. Việc không nhận biết công việc là một nguyên nhân thực sự của hậu quả, thay vì chỉ là sự trùng hợp.

### Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết?

- User không sử dụng ghi chú để lưu thông tin công việc.
- Quy trình quản lý công việc hiện tại hiệu quả, không gây khó khăn đáng kể.
- User hiếm khi bỏ sót công việc từ ghi chú hoặc không phải bỏ ra nhiều công sức rà soát.
- Nguyên nhân chủ yếu của việc trễ hạn là quá tải, thiếu thời gian hoặc trì hoãn, dù user đã biết rõ công việc.
- Thông tin công việc bị bỏ sót chủ yếu đến từ những nguồn khác, thay vì nội dung đã ghi chú.
- Những tình huống được ghi nhận chỉ mang tính cá biệt, không tạo thành vấn đề lặp lại.

### Solution Parking Lot

Các hướng dưới đây chỉ được lưu lại để cân nhắc sau khi thu thập evidence; chưa có hướng nào được chọn để xây dựng.

| STT | Hướng giải quyết có thể có | AI / Không sử dụng AI |
|---:|---|---|
| 1 | Tự động nhận diện công việc và thời hạn từ ghi chú, tổng hợp thành danh sách cần rà soát. | AI |
| 2 | Trợ lý rà soát ghi chú, đặt câu hỏi để user xác nhận công việc hoặc thời hạn chưa rõ. | AI |
| 3 | Gợi ý mức độ ưu tiên dựa trên thời hạn, cam kết và lịch trình. | AI |
| 4 | Cho phép user đánh dấu một đoạn ghi chú thành việc cần làm ngay khi ghi nhận. | Không sử dụng AI |
| 5 | Cung cấp quy trình rà soát ghi chú cuối ngày bằng checklist. | Không sử dụng AI |
| 6 | Sử dụng mẫu ghi chú có trường công việc, người phụ trách, deadline và trạng thái. | Không sử dụng AI |
| 7 | Cho phép chuyển thủ công công việc từ ghi chú sang lịch hoặc ứng dụng quản lý công việc đang sử dụng. | Không sử dụng AI |

Không mặc định hướng số 1 là tốt nhất chỉ vì đó là directive được giao. Không đưa Parking Lot cho interviewee xem trong problem interview.

## CHECKPOINT 1 — Problem Hypothesis

- [x] Ghi lại solution directive và diễn đạt capability trung tính.
- [x] Làm rõ chuỗi Solution → Change → Actor → Situation & Job → Pain → Evidence.
- [x] Phân biệt output và outcome.
- [x] Xem xét nhiều actor trước khi chọn actor điều tra.
- [x] Viết JTBD độc lập với solution.
- [x] Có hai cách giải thích cạnh tranh và lý do chọn giả thuyết A.
- [x] Nêu evidence ủng hộ và điều kiện sửa hoặc bác bỏ giả thuyết.
- [x] Có ít nhất năm hướng trong Solution Parking Lot, gồm hướng không dùng AI.
- [x] Không tuyên bố problem đã được validated.
- [ ] Từng thành viên đã hoàn thành suy luận cá nhân không dùng AI.
- [ ] Nhóm đã đối chiếu các nháp cá nhân và thống nhất nội dung cuối.

Các mục đã đánh dấu chỉ xác nhận nội dung có trong bản nháp; các hoạt động thực tế của nhóm chưa được xác nhận.

## Đầu vào cho Chặng 2

| Learning Goal | Điều nhóm thực sự cần học |
|---|---|
| LG1 — Current Behavior | User đang ghi nhận, tổ chức và theo dõi công việc phát sinh bằng cách nào? |
| LG2 — Root Cause | Khi công việc không được hoàn thành đúng hạn, nguyên nhân là không nhận biết công việc hay đã biết nhưng không thể thực hiện? |
| LG3 — Problem Significance | Vấn đề xảy ra thường xuyên đến đâu, gây hậu quả gì và user đã bỏ ra bao nhiêu công sức để xử lý? |

**Câu hỏi nghiên cứu trung tâm:** Điều gì thực sự xảy ra từ lúc học viên ghi nhận một công việc đến lúc công việc đó được hoàn thành hoặc bị bỏ sót?

## AI Usage Declaration — nội dung bổ sung vào README

- **Công cụ:** ChatGPT.
- **Cách sử dụng:** Tham khảo phân tích chuỗi Solution → Change → Actor → Situation & Job → Pain → Evidence; diễn đạt Problem Hypothesis, JTBD, các giả thuyết cạnh tranh, tiêu chí evidence và hướng giải quyết trong Solution Parking Lot; biên tập bản báo cáo Markdown.
- **Phạm vi:** Nội dung AI là bản nháp để nhóm thảo luận, không thay thế 15 phút suy luận cá nhân hoặc quyết định của nhóm. Không có interview data, lời trích dẫn user hay kết quả validation được tạo bởi AI.
- Nhóm cần rà soát và cập nhật khai báo này trong README theo cách sử dụng AI thực tế.
