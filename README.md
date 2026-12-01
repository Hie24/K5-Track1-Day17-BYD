# K5 · Track 1 · Day 17 — Báo cáo nhóm BYD

**Tên repo:** K5-Track1-Day17-BYD

**Case:** 5 — Ghi chú: Gom việc từ ghi chú

| Thành viên | Mã học viên | Lượt phỏng vấn |
| --- | --- | --- |
| Nguyễn Đức Hiếu | 2A202603772 | P01 — 10 lượt hỏi nội dung, bản ghi khoảng 6 phút 03 giây |
| Vũ Đức Minh | 2A202603673 | P02 — 8 lượt hỏi nội dung, bản ghi khoảng 7 phút 01 giây |

Báo cáo tổng hợp hai transcript do nhóm cung cấp, tách lời kể và diễn giải. Độ dài bản ghi lấy từ metadata, gồm mở đầu/kết thúc; nội dung âm thanh chưa được nghe đối chiếu độc lập trong lần biên tập này. P01/P02 là mã người tham gia; Q1, Q2… là thứ tự lượt hỏi trong từng cuộc phỏng vấn, không phải mốc thời gian. Một số lượt hỏi P02 gộp nhiều ý.

**Xác nhận ghi âm và chia sẻ:** Nhóm đã xác nhận cả hai người tham gia đồng ý ghi âm và chia sẻ tài liệu phỏng vấn để phục vụ bài lab, giảng viên/TA review. Bản ghi gốc và transcript được nộp trực tiếp trong thư mục `interview/`; không dùng recording link thay thế. Phạm vi truy cập repo cần phù hợp với phạm vi chia sẻ đã thống nhất.

| Interviewer | Bản ghi nộp trực tiếp | Transcript nộp kèm |
| --- | --- | --- |
| Nguyễn Đức Hiếu — 2A202603772 | `interview/2A202603772-recording.m4a` | `interview/Transcript_2A202603772_recording.txt` |
| Vũ Đức Minh — 2A202603673 | `interview/2A202603673-recording.m4a` | `interview/Transcript_2A202603673_recording.txt` |

## 1. Case đã chọn

**Case 5 — Ghi chú: Gom việc từ ghi chú.** Trong ứng dụng ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Solution directive ban đầu là để AI đọc ghi chú mới mỗi tối, nhận diện việc cần làm, suy đoán thời hạn, gom thành danh sách theo hạn và đặt nhắc việc; người dùng có thể sửa hoặc bỏ mục nhắc.

Nhóm chọn điều tra **sinh viên/học viên dùng ghi chú để lưu thông tin về bài tập, deadline và dự án cần xử lý sau**. Phạm vi nghiên cứu là toàn bộ quá trình tiếp nhận thông tin → ghi lại → nhận biết việc cần làm → theo dõi và lên kế hoạch → thực hiện → kết quả.

Câu hỏi nghiên cứu trung tâm: **Điều gì thực sự xảy ra từ lúc học viên ghi nhận một công việc đến khi việc đó được hoàn thành hoặc bị bỏ sót?** Nhóm không đưa solution directive cho người tham gia đánh giá trong problem interview.

## 2. Problem Hypothesis Brief

### 2.1. Reverse solution thành giả thuyết

**Capability trung tính:** Giúp người dùng nhận biết, tổ chức và theo dõi công việc từ thông tin đã ghi để thực hiện đúng thời điểm. Capability này không phụ thuộc vào AI, lịch chạy buổi tối hoặc cơ chế thông báo cụ thể.

| Thành phần trong solution | Giả định cần kiểm tra |
| --- | --- |
| Xử lý mỗi tối | Cuối ngày là lúc phù hợp để rà soát; chưa biết có áp dụng cho mọi người hoặc mọi việc |
| Đọc chữ, ảnh và thoại | Công việc thực sự nằm trong những dạng ghi chú này, không chỉ xuất phát từ kênh khác |
| Nhận diện đầu việc và thời hạn | Có đầu việc chưa được đưa vào cách theo dõi hiện tại; nội dung có đủ ngữ cảnh để hiểu đúng |
| Tạo danh sách và nhắc việc | Khó khăn nằm ở nhận biết/theo dõi; người dùng sẽ xem và dùng kết quả |
| Cho phép chỉnh sửa | Người dùng có thời gian và sẵn sàng xác nhận các suy đoán |

Chuỗi **Solution → Change → Actor → Situation & Job → Pain → Evidence** của nhóm:

| Bước | Nội dung |
| --- | --- |
| **Solution** | Tổng hợp đầu việc và thời hạn từ thông tin đã ghi |
| **Change** | Nhận biết việc còn tồn đọng → rà soát/xác nhận → đưa vào kế hoạch → theo dõi và thực hiện |
| **Actor** | Sinh viên/học viên có dùng ghi chú cho việc học và dự án |
| **Situation & Job** | Sau khi nhận nhiều thông tin, cần xác định đủ việc còn phải làm và thời hạn để không bỏ sót trách nhiệm |
| **Pain** | Có thể khó nhận biết/tìm lại việc từ ghi chú, hoặc đã biết việc nhưng khó ưu tiên và ước lượng thời gian |
| **Evidence** | Một lần gần đây có trình tự, hành vi và kết quả; cách xử lý hiện tại; chi phí, hậu quả; sự kiện trái giả thuyết và trường hợp làm tốt |

### 2.2. Phân biệt output và outcome

| Output có thể tạo | Outcome kỳ vọng cần quan sát |
| --- | --- |
| Danh sách đầu việc | Giảm việc bị bỏ sót |
| Thông tin thời hạn | Nhận biết việc đúng lúc để bắt đầu theo kế hoạch |
| Danh sách được sắp xếp | Giảm công sức rà soát/tìm lại thông tin |
| Nhắc việc | Cải thiện thực hiện và phối hợp, giảm làm gấp hoặc trễ hạn do quên |

Có danh sách/nhắc việc chưa bảo đảm outcome: người dùng có thể không xem, không tin kết quả hoặc vẫn thiếu thời gian thực hiện. Sau phỏng vấn, nhóm bổ sung rằng **đúng deadline vẫn có thể mất thời gian phối hợp và review**.

### 2.3. Actor, situation và JTBD

Nhóm đã cân nhắc sinh viên/học viên, nhân viên văn phòng, quản lý/trưởng nhóm và người ghi chú việc cá nhân. Đồng đội/người giao việc là bên chịu ảnh hưởng khi phải nhắc hoặc chờ kết quả. Nhóm chọn người học trước vì dễ tiếp cận trong lab, có công việc và thời hạn cụ thể, có thể kể sự kiện gần đây. Đây là lựa chọn phạm vi, chưa phải kết luận họ có pain lớn nhất.

**Situation & Job:** Khi đã ghi nhiều thông tin học tập/dự án, học viên cần xác định những việc chưa hoàn thành và thời hạn bằng trí nhớ, đọc lại ghi chú, tìm thông tin hoặc tự chuyển việc sang lịch/checklist.

**JTBD Hypothesis:** “Khi sắp xếp công việc học tập và dự án sau khi tiếp nhận nhiều thông tin, tôi muốn nắm rõ những việc còn phải thực hiện và thời hạn liên quan, để hoàn thành trách nhiệm mà không bỏ sót cam kết hoặc deadline.”

### 2.4. Hai giả thuyết cạnh tranh

**A — Khó nhận biết và theo dõi việc từ ghi chú:** Khi rà soát và lên kế hoạch cho công việc học tập/dự án, học viên có thói quen ghi chú khó xác định đầy đủ việc cần làm vì thông tin nằm xen lẫn trong nhiều nội dung và chưa được đưa vào cách theo dõi nhất quán, dẫn đến mất thời gian rà soát, bỏ sót việc hoặc phát hiện muộn so với kế hoạch.

**B — Khó ưu tiên và phân bổ thời gian:** Trong cùng bối cảnh, học viên đã biết việc và deadline nhưng nhiều nhiệm vụ cạnh tranh, ưu tiên chưa phù hợp hoặc ước lượng thiếu thời gian, dẫn đến làm gấp hoặc trễ hạn dù không quên việc.

Nhóm điều tra A trước vì có thể theo dấu hành vi ghi, tìm, rà soát và chuyển việc. Điểm phân biệt A/B là **người tham gia biết/nhớ việc và thời hạn vào lúc nào, rồi điều gì xảy ra trước kết quả**. Hai nguyên nhân có thể cùng tồn tại; nhóm không đặt mục tiêu chứng minh A đúng.

### 2.5. Evidence map và điều kiện sửa/bác bỏ

| Điều cần kiểm tra | Evidence làm tin hơn | Evidence làm nghi ngờ hoặc cần đổi hướng |
| --- | --- | --- |
| Situation có thật | Kể được lần gần đây đã ghi một việc để làm sau, rồi tìm/rà lại | Không dùng ghi chú cho đầu việc; vấn đề ở nguồn thông tin khác |
| A có ý nghĩa | Việc không được nhớ/phát hiện kịp thời, phải tìm nhiều bước hoặc cần người khác nhắc | Tìm rất nhanh, cách theo dõi ổn định và không có ảnh hưởng đáng kể |
| Cách xử lý hiện tại | Đã đọc lại ghi chú, lập checklist, chuyển sang lịch, đặt nhắc hoặc nhờ người khác | Cách hiện tại đã đủ hiệu quả; chưa cần giải pháp khác |
| Có hậu quả | Có sự kiện làm gấp, bỏ sót, dời kế hoạch, ảnh hưởng phối hợp hoặc review | Không có hậu quả; hoặc đã biết việc nhưng muộn chủ yếu vì thiếu thời gian/ưu tiên |
| Có sự lặp lại | Kể được nhiều sự kiện và phân biệt mức ảnh hưởng từng lần | Chỉ một hoàn cảnh cá biệt; không đủ cơ sở suy rộng |

Không có workaround không tự động bác bỏ pain. Lời khen, ý định dùng sản phẩm và hậu quả ở dạng “nếu” không phải evidence về việc đã xảy ra. Nhóm sẽ sửa/bỏ A nếu việc đã được nhận biết đầy đủ, quy trình hiện tại đủ tốt hoặc nguyên nhân chính thuộc B hay một hướng khác.

### 2.6. Big 3 — Ba điều cần học

| Big 3 | Điều cần học | Evidence cần tìm |
| --- | --- | --- |
| **B1 — Current Behavior** | Ghi, tìm lại, tổ chức và theo dõi việc như thế nào? | Trình tự thực tế, công cụ, thời điểm rà soát, bước chuyển sang lịch/checklist |
| **B2 — Root Cause** | Không nhận biết/nhớ việc, hay biết nhưng không thực hiện được? | Thời điểm nhận biết, quyết định ưu tiên, việc diễn ra từ lúc nhận đến kết quả |
| **B3 — Problem Significance** | Khó khăn có lặp lại và đáng giải quyết không? | Chi phí tìm, hậu quả, số lần, nỗ lực tự xử lý và trường hợp không có khó khăn |

**Scary Question nội bộ:** Có phải nhóm đang gán việc trễ hạn cho ghi chú trong khi nguyên nhân thực sự là thiếu thời gian, ưu tiên hoặc một yếu tố khác? Không đọc nguyên văn câu này để dẫn người tham gia vào A/B.

### 2.7. Kết quả thực hành — P01, lượt Nguyễn Đức Hiếu

P01 kể buổi họp thứ Hai tuần trước, được giao tổng hợp khảo sát trước 23 giờ thứ Năm. Người tham gia ghi đầu việc, hạn và link vào Google Keep cùng ý tưởng slide, phần việc người khác và góp ý giáo viên; không tách đầu việc cá nhân. Sau họp chuyển sang bài môn khác, không đưa khảo sát vào lịch và hôm sau chỉ xem tin nhắn mới, không xem lại ghi chú.

Dự định là làm tối thứ Ba, gửi nháp thứ Tư. Khoảng 19 giờ thứ Năm, đồng đội hỏi tiến độ mới nhớ; sau đó tìm chat không thấy link, chuyển sang tìm Keep theo tên môn và đọc yêu cầu. Thời gian tìm/xác định đủ yêu cầu được ước lượng **khoảng 15 phút**. Kết quả được gửi lúc “11 giờ kém”, vẫn trước hạn 23 giờ, nhưng không có bản nháp sớm. Không suy ra giờ gửi chính xác hơn bản chép.

Hậu quả được kể: dời buổi ôn sang hôm sau; đồng đội chờ số liệu phải làm muộn; nhóm chỉ kiểm tra nhanh con số, chưa góp ý kỹ nhận xét. Chưa biết ảnh hưởng điểm số. P01 nhớ **hai lần cần người nhắc trong hai tuần**; lần tự đánh giá chỉ khoảng 10 phút thực hiện và ít ảnh hưởng. Đây là hai sự kiện của một người.

Sau đó, P01 thử chuyển việc sang Calendar sau họp, đặt nhắc cho chỉnh slide và hoàn thành sớm một ngày. Tuy nhiên, một bài lập trình khác đã có Calendar/nhắc từ đầu tuần vẫn muộn khoảng một giờ do làm thuyết trình trước, tối cuối mới code và gặp bug lâu hơn dự tính.

**Trích từ bản chép:**

- P01 Q5: “Sau khi đóng ghi chú thì mình lại không nhớ lại các việc đó cho đến lúc bạn hỏi”.
- P01 Q7: “Nhóm vẫn nộp đúng hạn nhưng chỉ kiểm tra nhanh được các con số có khớp hay không chứ chưa kịp góp ý kỹ về phần nhận xét”.
- P01 Q10: “Lần đó mình nhớ việc và biết deadline nhưng đã tính thiếu mất thời gian cần làm”.

**Diễn giải:** Sự kiện khảo sát phù hợp A; bài lập trình phù hợp B. Một lần dùng Calendar thành công chưa chứng minh thành thói quen. Chưa xác định ghi chú là nguyên nhân duy nhất hoặc A quan trọng hơn B.

### 2.8. Kết quả thực hành — P02, lượt Vũ Đức Minh

P02 kể lần ghi việc gần nhất cách buổi phỏng vấn hai ngày: trước khi ngủ ghi việc cho ngày hôm sau. Thường dành **5–10 phút lập kế hoạch** cuối ngày; nếu trong ngày nhớ ra việc cho ngày mai thì ghi ngay. Khi tìm lại, mở ứng dụng ghi chú và lướt những chữ đầu để nhận ra ghi chú cần tìm. Chưa có tên ứng dụng hoặc số đo thời gian tìm.

Các đầu việc được nêu gồm nộp bài thứ Sáu, hỏi leader về vấn đề chưa rõ trong build phase, sửa slide/gửi file trước buổi học. Người tham gia nói có lúc vừa nghe giảng vừa ghi nhầm/sai/viết tắt nên đọc lại không hiểu. Thường ít ghi thời gian cụ thể, chỉ thêm với việc rất gấp. Một số ví dụ vẫn có mốc tương đối như “thứ Sáu”, nên không kết luận mọi ghi chú đều thiếu deadline.

Khi được hỏi “nếu không tìm được”, P02 dự đoán sẽ bỏ tìm và tự nhớ trong đầu. **Đây là câu trả lời giả định**, chưa xác nhận đã thực sự bỏ việc hoặc chịu hậu quả. Chưa có một đầu việc được theo từ ghi đến kết quả, tần suất gặp khó khăn hay chi phí tìm thực tế. Thời gian 5–10 phút lập kế hoạch không được tính là thời gian lãng phí.

**Trích từ bản chép:**

- P02 Q2: “Mình chỉ tìm lại công việc trong ghi chú bằng cách thủ công là vào ứng dụng ghi chú rồi lướt xem những chữ cái đầu tiên để nhận biết ghi chú cần tìm và bấm vào”.
- P02 Q4: “Thường trước khi đi ngủ, mình sẽ dành tầm 5 đến 10 phút để nghĩ trong đầu và take note những việc cần làm cho ngày hôm sau khi lên lớp”.
- P02 Q8, một phần câu: “mình thường chỉ ghi các đầu việc chứ ít khi ghi thời gian cụ thể vào ghi chú”.

**Diễn giải:** Có thói quen chủ động rà soát; không mặc định người học chỉ lưu mà không tổ chức. Khó hiểu ghi tắt là hướng hỏi mới về ngữ cảnh, chưa đủ gắn hậu quả với A hoặc B. Lời gợi nhãn “lost context” của interviewer không được dùng thay bằng chứng người tham gia.

### 2.9. Gom insight — Bảng chung của hai thành viên

Bảng tổng hợp hai chi tiết từ lượt phỏng vấn của từng thành viên. Cột “nói hoặc làm” chỉ chép lời người tham gia từ transcript; cột “hiểu” là diễn giải sơ bộ của nhóm. Các câu trích chưa được nghe đối chiếu độc lập với âm thanh trong lần biên tập này.

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết của nhóm: ủng hộ / bác bỏ / chưa rõ |
| --- | --- | --- | --- |
| Nguyễn Đức Hiếu — 2A202603772 | P01 Q5: “Sau khi đóng ghi chú thì mình lại không nhớ lại các việc đó cho đến lúc bạn hỏi”. | Việc đã được ghi nhưng không được nhớ lại theo kế hoạch trong lần khảo sát; cần hiểu bước chuyển từ ghi nhận sang theo dõi. | **Ủng hộ A trong sự kiện này**; chưa chứng minh cấu trúc ghi chú là nguyên nhân duy nhất. |
| Nguyễn Đức Hiếu — 2A202603772 | P01 Q10: “Lần đó mình nhớ việc và biết deadline nhưng đã tính thiếu mất thời gian cần làm”. | Có thể trễ hạn dù đã nhận biết việc; ước lượng thời gian là cách giải thích cạnh tranh với quên việc. | **Ủng hộ B** trong lần lập trình; bác bỏ cách giải thích rằng mọi lần trễ hạn đều do quên, không bác bỏ A ở sự kiện khảo sát. |
| Vũ Đức Minh — 2A202603673 | P02 Q7: “Trong buổi học khi vừa nghe cô nói vừa ghi lại thì có thể ghi nhầm, ghi sai hoặc ghi tắt, dẫn đến lúc đọc lại không hiểu mình đã ghi gì”. | Khả năng hiểu lại nội dung có thể là rào cản khác với việc nhận biết đầu việc; cần hỏi một lần cụ thể và hậu quả. | **Chưa rõ đối với A/B**; gợi hướng điều tra ngữ cảnh, chưa có sự kiện hậu quả để xác nhận pain. |
| Vũ Đức Minh — 2A202603673 | P02 Q2: “Mình chỉ tìm lại công việc trong ghi chú bằng cách thủ công là vào ứng dụng ghi chú rồi lướt xem những chữ cái đầu tiên để nhận biết ghi chú cần tìm và bấm vào”. | Cách tìm hiện tại dựa vào việc nhận ra nội dung; chưa biết thao tác này nhanh, chậm hoặc có ảnh hưởng đáng kể không. | **Chưa rõ đối với A/B**; xác nhận cách tìm, chưa xác nhận khó khăn hay chi phí. |

### 2.10. Đối chiếu với giả thuyết — Bốn câu trả lời của nhóm

**1. Tình huống, hành vi hay cách xoay xở tạm nào lặp lại ở hai người trở lên?** Cả P01 và P02 đều lưu đầu việc trong ghi chú và tự tìm/mở lại thông tin: P01 tìm qua chat rồi Keep; P02 lướt chữ đầu trong ứng dụng ghi chú. Đây là điểm chung về hành vi, chưa đủ kết luận cùng một pain. Chỉ P01 kể chi phí tìm khoảng 15 phút và ảnh hưởng phối hợp; P02 chưa nêu thời gian tìm. Hai lần cần người nhắc trong hai tuần là hai sự kiện của P01, không phải số người gặp vấn đề.

**2. Giả thuyết nào có bằng chứng ủng hộ, bị bác bỏ hoặc chưa được nhắc tới?** A có evidence từ lần khảo sát của P01: đã ghi nhưng không nhớ kịp kế hoạch, được đồng đội nhắc mới quay lại. B có evidence từ bài lập trình của P01: đã biết việc/hạn nhưng ước lượng thiếu thời gian. Chưa bác bỏ hoàn toàn A hoặc B; không áp dụng A cho mọi lần muộn. P02 chưa kể sự kiện đủ để phân biệt A/B; khó hiểu ghi tắt là hướng mới, không phải bằng chứng xác nhận B hoặc hậu quả do thiếu deadline. Chưa có evidence cho việc người dùng cần AI, muốn tự động xử lý mỗi tối hoặc chấp nhận hệ thống suy đoán thời hạn.

**3. Có điều gì bất ngờ, ngoài giả thuyết ban đầu?** P01 vẫn nộp đúng deadline nhưng phải dời lịch ôn, làm đồng đội chờ và giảm thời gian review, nên outcome cần xem cả phối hợp và làm đúng kế hoạch. P02 có thói quen rà soát trước khi ngủ và ghi bổ sung trong ngày, làm yếu giả định mọi người chỉ lưu mà không tổ chức; đồng thời việc đọc lại không hiểu ghi tắt mở thêm hướng ngữ cảnh. Không tính 5–10 phút lập kế hoạch của P02 thành thời gian tìm bị lãng phí.

**4. Điều gì còn là giả định, cần hỏi thêm hoặc thử ở ngày 19?** Cần hiểu vì sao P01 chuyển một số việc sang Calendar nhưng bỏ qua việc khác; cách mới có duy trì và cải thiện kết quả qua nhiều lần không. Với P02, cần chọn một ghi chú cụ thể, theo từ lúc viết đến kết quả, làm rõ một lần không hiểu nội dung, cách khôi phục thông tin, thời gian và hậu quả thật. Cần phân biệt tìm/lập kế hoạch/thực hiện, tìm trường hợp cách hiện tại đã đủ tốt và kiểm tra mức phổ biến ở người khác. Nếu thử prototype, quan sát hành vi thực hiện và kết quả thay vì chỉ hỏi thích hay sẽ dùng; xin phép riêng việc liên hệ/tham gia tiếp.

### 2.11. Insight Summary của nhóm

Ba insight dưới đây giữ phạm vi theo dữ liệu hiện có, chưa phải kết luận phổ biến cho mọi người học.

1. **Ở tình huống khảo sát của P01, ghi nhận công việc chưa bảo đảm người dùng nhớ lại và thực hiện theo kế hoạch.** Bằng chứng từ bảng: “Sau khi đóng ghi chú thì mình lại không nhớ lại các việc đó cho đến lúc bạn hỏi” (P01 Q5).
2. **Ở tình huống lập trình của P01, nhận biết việc và deadline vẫn chưa đủ để hoàn thành đúng hạn khi ước lượng thiếu thời gian.** Bằng chứng từ bảng: “Lần đó mình nhớ việc và biết deadline nhưng đã tính thiếu mất thời gian cần làm” (P01 Q10).
3. **Lời kể của P02 gợi rằng hiểu lại nội dung đã ghi là một rào cản cần kiểm tra riêng, bên cạnh việc nhận biết đầu việc.** Bằng chứng từ bảng: “Trong buổi học khi vừa nghe cô nói vừa ghi lại thì có thể ghi nhầm, ghi sai hoặc ghi tắt, dẫn đến lúc đọc lại không hiểu mình đã ghi gì” (P02 Q7); đây là lời kể chung, chưa có hậu quả cụ thể.

**Giả thuyết của nhóm: chưa đủ bằng chứng để kết luận chung.** A và B đều có sự kiện ủng hộ ở P01, nhưng P02 chưa cung cấp sự kiện hậu quả tương ứng; chưa xác định nguyên nhân chính, mức phổ biến hoặc sự phù hợp của solution AI.

**Ẩn số còn lại:**

- Vì sao một đầu việc được chuyển sang công cụ theo dõi, còn việc khác không; cách xử lý có được duy trì không.
- Việc khó hiểu ghi tắt của P02 thực sự xảy ra thế nào, có gây chi phí/hậu quả và có lặp lại không.
- A, B và vấn đề ngữ cảnh ảnh hưởng tương đối ra sao; cải thiện nhận biết việc có cải thiện thực hiện hay không.
- Cách hiện tại đã đủ tốt với những ai; điều gì cần kiểm tiếp bằng hành vi thực tế ở ngày 19.

### 2.12. Solution Parking Lot

Các hướng được giữ lại để xem xét sau evidence, chưa chọn xây dựng và không trình bày cho interviewee trong problem interview:

| Hướng có thể cân nhắc | Loại |
| --- | --- |
| Nhận diện đầu việc/thời hạn, tạo danh sách chờ xác nhận | AI |
| Hỏi làm rõ nội dung hoặc thời hạn chưa đủ ngữ cảnh | AI |
| Gợi ý ưu tiên theo deadline, cam kết và lịch | AI |
| Đánh dấu thủ công một đoạn thành đầu việc ngay lúc ghi | Không cần AI |
| Checklist rà soát ghi chú cuối ngày | Không cần AI |
| Mẫu ghi có việc, người phụ trách, hạn và trạng thái | Không cần AI |
| Chuyển thủ công việc từ ghi chú sang lịch/công cụ đang dùng | Không cần AI |

## 3. Conversation Guide phiên bản cuối

**Phiên bản:** v3 — biên tập sau hai lượt phỏng vấn, ngày 01/12/2026. V1 là guide trước thực hành; v2 sửa từ P01; v3 bổ sung tín hiệu P02. Chưa có xác nhận cả hai thành viên đã dùng v3 trong một lượt mới.

### 3.1. Tuyển người và mở đầu

**Tiêu chí:** Người ngoài nhóm đang là sinh viên/học viên, đã ghi thông tin về một việc học tập/dự án cần làm sau trong 14 ngày gần đây. Không yêu cầu phải từng quên việc hoặc trễ hạn.

**Recruitment check:** “Trong 14 ngày gần đây, bạn có ghi lại thông tin về một việc học tập hoặc dự án cần thực hiện sau đó không?” Câu này chỉ tuyển đúng đối tượng, không dùng để xác nhận pain.

**Mở đầu:** “Nhóm mình đang tìm hiểu cách mọi người ghi lại thông tin và theo dõi việc học tập hoặc dự án. Mình muốn nghe trải nghiệm đã xảy ra; không có câu trả lời đúng hay sai. Buổi trao đổi dự kiến khoảng 15 phút. Bạn có thể bỏ qua câu hỏi hoặc dừng bất cứ lúc nào.”

**Xin phép:** “Bạn có đồng ý để nhóm ghi âm nhằm ghi chép, phân tích bài lab và chia sẻ bản ghi giới hạn với hai thành viên BYD cùng giảng viên/TA để review không?” Trước khi ghi, thống nhất thời hạn lưu và cách liên hệ khi cần yêu cầu xóa; ghi nhận câu trả lời. Không suy ra đồng ý công khai hoặc liên hệ lại từ đồng ý ghi âm.

### 3.2. Câu hỏi chính và probe

Big 3 là ba điều cần học, không giới hạn ba câu hỏi. Dùng các câu dưới theo mạch kể, hỏi từng ý và chờ trả lời; không đọc toàn bộ probe trong một lượt. Không pitch AI hoặc hỏi “bạn có muốn/dùng tính năng này không”.

| ID | Câu hỏi chính | Probe theo câu chuyện | Big 3 |
| --- | --- | --- | --- |
| G1 | Bạn kể lại lần gần nhất bạn ghi thông tin về một việc học tập hoặc dự án cần làm sau đó được không? | Khi nào? Nhận việc từ đâu? Chọn một việc cụ thể để theo suốt buổi. | B1 |
| G2 | Lúc đó bạn đã ghi những thông tin gì? | Nếu tự nguyện cho xem: đoạn này lúc đó nghĩa là gì? Khi đọc lại đã hiểu/xử lý thế nào? Hạn được xác định và theo dõi ra sao? Không gán nhãn hay mặc định thiếu giờ gây quên. | B1, B2 |
| G3 | Sau khi ghi lại, bạn đã làm gì tiếp theo với việc này? | Theo dõi thế nào? Từ lúc đó đến lúc bắt đầu làm đã xảy ra những gì? | B1 |
| G4 | Kết quả thực tế so với dự định ban đầu như thế nào? | Nếu khác: khác ở bước nào? Nếu thuận lợi: cách làm nào đã giúp? | B2 |
| G5 | Từ lúc nhận việc đến khi bắt đầu làm, bạn nhớ đến việc và hạn vào những lúc nào? | Điều gì khiến nhớ? Nếu biết nhưng chưa làm: đã quyết định làm việc nào trước như thế nào? | B2 |
| G6 | Khi quay lại xử lý, bạn đã thực hiện những bước nào? | Hỏi thao tác tìm trước, rồi thời gian tìm trong lần ấy và cách ước lượng. Tách khỏi thời gian lập kế hoạch/thực hiện. | B1, B3 |
| G7 | Trong lần vừa kể, việc theo dõi và thực hiện đã ảnh hưởng thế nào đến thời gian, kế hoạch hoặc người liên quan, nếu có? | Nếu trả lời “nếu/thường”, xin một lần đã xảy ra. Kể cả khi đúng hạn, hỏi phối hợp và review; nếu không có hậu quả thì ghi nhận. | B3 |
| G8 | Trong hai tuần gần đây, bạn còn lần nào quay lại xử lý một việc đã ghi chú không? | Lần đó diễn ra và kết thúc thế nào? Tách số lần khỏi mức ảnh hưởng từng lần. | B3 |
| G9 | Sau lần đó, bạn có thay đổi cách theo dõi việc không? | Đã thử gì, lúc nào, kết quả? Nếu dùng lịch/checklist: kể lần chuyển/lần không chuyển và quyết định lúc ấy. | B1, B3 |
| G10 | Bạn kể thêm một việc tương tự gần đây và cách theo dõi từ đầu đến cuối được không? | So sánh cách ghi, thời điểm biết việc, ưu tiên và kết quả; không định trước lần khác phải thất bại. | B2, B3 |

### 3.3. Phản xạ khi câu trả lời lệch khỏi sự kiện

| Dạng câu trả lời | Cách hỏi tiếp |
| --- | --- |
| Lời khen giải pháp | Cảm ơn rồi quay về việc vừa kể và cách đã theo dõi/thực hiện |
| Nhận xét chung hoặc dự đoán | “Bạn kể một lần gần nhất chuyện đó thực sự xảy ra được không?” |
| Đề xuất tính năng | Hỏi việc họ cần làm, lần gần nhất đã xử lý bằng cách nào và kết quả |
| Không có khó khăn | Tìm hiểu cách hiện tại đã giúp; không ép thừa nhận pain |

### 3.4. Kết thúc và nhịp phỏng vấn

Tóm tắt câu chuyện và hỏi người tham gia có cần sửa/bổ sung không. Hỏi còn chi tiết nào chưa được đề cập. Xin phép riêng việc liên hệ lại cho buổi nghiên cứu tiếp theo; lưu thông tin liên hệ riêng tư nếu được đồng ý.

| Nội dung | Kế hoạch |
| --- | --- |
| Tuyển đúng người, giới thiệu, consent | 2 phút |
| Câu chuyện và hành vi | 5 phút |
| Nguyên nhân | 3 phút |
| Ảnh hưởng, sự lặp lại, cách xử lý | 4 phút |
| Kết thúc | 1 phút |

### 3.5. Những chỉnh sửa sau thực hành

| Vị trí | Trước khi sửa / lỗi cụ thể | Evidence/tín hiệu | Nội dung sau sửa và lý do |
| --- | --- | --- | --- |
| G9 | Chỉ hỏi chung về công cụ/workaround | P01 không chuyển khảo sát sang lịch nhưng dùng Calendar cho việc khác | So sánh lần chuyển/lần không chuyển để hiểu quyết định, không mặc định chỉ thiếu nhắc |
| G10 | Câu đã dùng yêu cầu sẵn một lần biết việc nhưng kết quả khác dự định | Câu hỏi định hướng loại câu chuyện cần kể | Hỏi việc tương tự rồi so sánh; chấp nhận cả cách làm hiệu quả |
| G7 | Chỉ tập trung trễ deadline sẽ bỏ sót hậu quả | P01 vẫn đúng hạn nhưng phải dời ôn và giảm thời gian góp ý | Hỏi tác động kế hoạch, phối hợp, review dù không trễ |
| G8 | Probe về lần trước chưa neo khoảng thời gian | P01 có hai lần trong hai tuần nhưng mức ảnh hưởng khác nhau | Neo hai tuần và hỏi hậu quả từng lần |
| G2 | P02 được gợi nhãn “lost context” và lý do không ghi giờ | Lời kể ghi tắt/sai khó hiểu và chỉ thêm giờ khi gấp | Để user giải thích đoạn ghi và một lần dùng lại, rồi hỏi cách theo dõi hạn; không gán nguyên nhân |
| G6 | P02 được hỏi cùng lúc cách tìm, thời gian và cách nhanh nhất | Chỉ trả lời được cách tìm; 5–10 phút ở câu khác là lập kế hoạch | Hỏi từng ý, tách loại thời gian và neo vào một lần thật |
| G7 | Hỏi “nếu không tìm được” | P02 chỉ nêu hậu quả giả định | Hỏi chuyện đã xảy ra; nếu chưa có sự kiện thì ghi chưa đủ evidence |
| Mở đầu/kết thúc | P01 có lời đồng ý ghi; bản chép P02 không thể hiện phần consent | Nhóm đã xác nhận quyền ghi âm và chia sẻ của cả hai; bản chép chưa ghi đầy đủ phạm vi và việc liên hệ lại | Chuẩn hóa cách ghi nhận quyền ghi/chia sẻ ngay khi mở đầu; hỏi riêng thời hạn lưu và liên hệ lại, không suy ra từ consent ghi âm |

## 4. Practice Reflection

### Nguyễn Đức Hiếu — 2A202603772

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?** Q1 hỏi về lần gần nhất ghi thông tin công việc đã mở ra câu chuyện họp thứ Hai, việc tổng hợp khảo sát và hạn 23 giờ thứ Năm. Các câu sau nhờ đó theo được việc ghi vào Keep, không xem lại, nhớ khi được hỏi và tìm lại yêu cầu; không chỉ nhận xét chung về thói quen.
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?** Cần hỏi tiếp vì sao việc khảo sát không được chuyển sang Calendar dù người tham gia đã dùng lịch cho việc khác. Q10 nên trung tính hơn vì đang yêu cầu sẵn một lần kết quả khác dự định. Dù quyền ghi âm/chia sẻ đã được nhóm xác nhận, cần ghi nhận phạm vi rõ trong lời mở đầu, xác nhận tóm tắt và xin liên hệ lại; bản chép chưa thể hiện đầy đủ các bước này.
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** G9 đào sâu lần có/không chuyển việc sang lịch; G10 dùng công việc tương tự không định trước kết quả; G7 hỏi hậu quả dù đúng hạn; mở đầu/kết thúc làm rõ consent. Bản hiện hành còn tiếp nhận tín hiệu P02 về hiểu lại ghi chú, tách loại thời gian và neo hậu quả vào sự kiện. Những sửa đổi giúp phân biệt nguyên nhân thay vì coi tổng hợp/nhắc việc giải quyết được cả A/B.

### Vũ Đức Minh — 2A202603673

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?** Q1 hỏi “lần gần nhất” giúp người tham gia nhớ lần ghi việc cách đó hai ngày, trước khi ngủ để chuẩn bị hôm sau. Q6 xin xem ghi chú giúp có ví dụ nộp bài thứ Sáu, hỏi leader và sửa slide. Tuy vậy, chưa theo một đầu việc đến kết quả; lần sau cần chọn một ví dụ và đào sâu toàn bộ diễn biến.
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?** Q2 gộp nhiều ý nên thiếu thời gian tìm thực tế; Q3 hỏi “nếu” nên nhận câu trả lời giả định. Q5/Q8 có dẫn dắt về nhớ hết và “lost context”. Cần hỏi từng ý, dùng từ của user, xin một lần thật đọc lại không hiểu và cách xử lý/kết quả. Nhóm đã xác nhận consent ghi âm/chia sẻ; lần sau cần thể hiện rõ việc ghi nhận trong ghi chép phỏng vấn.
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** G2 thêm probe ý nghĩa đoạn ghi và theo dõi hạn; G6 tách thao tác tìm khỏi thời lượng; G7 chuyển từ giả định sang sự kiện đã xảy ra. Quy tắc hỏi từng ý/không gán nhãn giúp giảm dẫn dắt và tránh tính 5–10 phút lập kế hoạch thành chi phí tìm ghi chú.

## 5. AI Support Log

| Người dùng / phạm vi xác định | AI hỗ trợ gì? | Điểm sai, hời hợt hoặc giới hạn | Cách xử lý trong báo cáo / việc cần tự xác nhận |
| --- | --- | --- | --- |
| Người tổng hợp repo BYD trong phiên làm việc này; chưa có log tách riêng từng thành viên cho mọi chặng | ChatGPT/Codex hỗ trợ diễn đạt capability, chuỗi giả thuyết, JTBD, evidence map và hướng giải quyết | Bản nháp chỉ là suy luận; không thay thế suy luận cá nhân hoặc quyết định nhóm | Giữ A/B và điều kiện bác bỏ; tách output/outcome; không tuyên bố validated. Nhóm cần xác nhận người dùng AI theo từng phần trước nộp |
| Người tổng hợp báo cáo từ hai lượt Hiếu/Minh | Codex hỗ trợ tổ chức bảng gom insight, bốn câu đối chiếu và Insight Summary | Lời kể chung của P02 chưa có sự kiện hậu quả; AI chưa nghe đối chiếu âm thanh độc lập | Kiểm tra trích dẫn với transcript, tách nguyên văn/diễn giải, giữ phạm vi từng sự kiện và nêu rõ ẩn số cần kiểm tiếp |
