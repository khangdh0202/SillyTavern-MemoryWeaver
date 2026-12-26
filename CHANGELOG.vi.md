# Lịch sử phiên bản — Memory Weaver

> [English](CHANGELOG.md) · **Tiếng Việt**

Những thay đổi đáng chú ý. Số phiên bản khớp với `manifest.json`.

## [0.10.1] — 2026-12-27

- **Memory ghi đúng tên bạn đang chơi.** Trước đây tin của bạn luôn được ghi theo persona đang chọn, dù tin mang tên khác: phiên Storyline chơi bằng một thẻ, `/send name=...`, hay đổi persona giữa chat. Giờ lượt ghi nhớ đọc tên trên từng tin, nên chuyện của bạn không còn bị ghi cho người khác. Tin không có tên thì vẫn lấy persona.

## [0.10.0] — 2026-12-04

- **Tab Cài đặt trong bảng điều khiển**: phần cài đặt giờ nằm luôn trong bảng điều khiển.
- **Chế độ Đơn giản / Nâng cao**: Đơn giản chỉ ẩn các ô chuyên sâu, không tắt gì cả.
- **Đèn tình trạng** trên nút Memory.
- Chỉnh giao diện đồng bộ với các extension cùng bộ.

## [0.9.3] — 2026-12-03

- **Xử lý câu trả lời bị cắt vì giới hạn token.** Model suy luận tính cả phần suy nghĩ vào giới hạn trả lời nên câu trả lời ghi nhớ có thể bị cắt nửa chừng. Giờ mỗi lượt được tối đa 16384 token để trả lời (chỉ tính tiền phần thật sự sinh ra); vẫn bị cắt thì báo rõ và thử lại ngay với nửa số tin.
- Lượt dọn memory chạy từng đợt tối đa 40 mục, không còn hỏng khi danh sách dài.
- Lỗi thường gặp của model không còn làm mất cả lượt: tự sửa dấu ngoặc kép và xuống dòng thiếu escape, bỏ qua lệnh sửa một memory không tồn tại.
- Tab Tình trạng cảnh báo khi chưa kết nối API, kèm nút **Mở API Connections**.
- Bảng điều khiển hiện tên persona thay vì "USER".

## [0.9.2] — 2026-10-31

**Giao diện song ngữ**

- Giao diện English (mặc định) hoặc Tiếng Việt, kèm chế độ Tự động (theo SillyTavern). Cài đặt **Ngôn ngữ** mới ở đầu ngăn cài đặt; đổi là áp dụng ngay. Prompt gửi cho AI không bị dịch.

## [0.9.1]

**Sửa lỗi sau đợt rà soát**

- Hoàn tác lượt chạy "tất cả hoặc không": cả một đợt (mọi đoạn của một lần chạy) được hoàn tác cùng lúc, lưu thay đổi của 3 đợt gần nhất, lượt quá lớn bị đánh dấu không hoàn tác được, và không cho hoàn tác qua một lần xoá toàn bộ memory.
- Khôi phục từ chế độ Siêu thông minh hỏi trước khi hạ *số memory tối đa* xuống dưới số memory đang có.
- Tự gộp & dọn memory có bộ đếm được lưu lại và luân phiên qua các nhóm memory.
- Chương: giới hạn số lần tự thử lại mỗi đoạn, chặn ghi nhầm chat; chương bị cũ do sửa/xoá tin được đánh dấu kèm nút **Viết lại chương này**; chạm trần 60 chương thì gộp hai chương cũ nhất thay vì dừng.
- Lược kho: giữ bản dài hơn khi trùng, không bao giờ xoá cả hai bản, quy tắc "chi tiết tạm thời" chặt hơn, quét trùng gần nghĩa nhanh ~5 lần; nhóm "Cảnh hiện tại" không còn bị ghim/nền tảng chiếm hết chỗ.
- Giao diện: đoạn trích tin chưa ghi nhớ đúng với chữ tổ hợp NFD/Hangul, gợi ý khi đang tắt chèn vào prompt, gợi ý gộp tên theo từ, chặn Enter khi đang gõ IME, menu trên điện thoại, màu ở theme sáng.
- Khi tắt chèn vào prompt, extension không còn chờ vector recall trước khi AI trả lời.

## [0.9.0]

**"AI siêu thông minh"**

- **📖 Cốt truyện theo chương** (tab **Cốt truyện**): cứ khoảng 100 tin đã ghi nhớ, AI viết một chương tóm tắt (ai làm gì, quan hệ đổi ra sao, lời hứa, mạch còn bỏ ngỏ). "Câu chuyện tới giờ" được đưa vào prompt chính và vào cả lượt ghi nhớ. Sửa / khoá / xoá / viết lại được.
- **🧹 AI gộp & dọn memory**: AI đọc lại kho — gộp câu trùng, thay fact cũ bằng fact mới, bỏ chi tiết vụn, chuẩn hoá tên. Không thêm mới, không đụng mục khoá/ghim; có thể tự chạy sau mỗi N lượt.
- **↩ Xem & hoàn tác một lượt ghi nhớ**: tab Tình trạng hiện memory được thêm/sửa/xoá trong các lượt gần nhất + nút **Hoàn tác lượt này**.
- **Recall đúng lượt**: trước khi AI trả lời, extension chờ (mặc định tối đa 1,5 giây) để vector recall theo tin MỚI NHẤT kịp vào prompt.
- Lược kho v2 (bỏ câu trùng và chi tiết tạm thời trước, giữ fact nền tảng, chống "lạm phát" mức Cốt lõi); AI xem lại nhiều memory cũ hơn mỗi lượt (mặc định 150, chỉnh được tới 300).
- Nút **⚡ Bật chế độ Siêu thông minh** trong cài đặt, kèm **Khôi phục cài đặt cũ**.

## [0.8.0]

**"AI có nhớ chuyện này không?"**

- Ô chẩn đoán trong tab **Trong prompt**: mỗi memory khớp có kết luận (đang trong prompt / không vừa dung lượng / bị bộ lọc loại / lượt này chưa liên quan) kèm nút sửa ngay; tìm cả trong tin chưa ghi nhớ.
- **📌 Ghim vào prompt** (luôn được chèn, hạn mức riêng) tách khỏi **🔒 Khoá** (chỉ chặn AI sửa/xoá và chống bị lược).
- Sửa bộ chọn recall (không còn phí ~30% ngân sách); dọn memory trùng gộp 1 chạm; đổi tên/gộp tên nhân vật; nhảy tới tin gốc; **Ghi nhớ toàn bộ** cho chat dài chưa ghi nhớ; token ước tính mỗi lượt; ngân sách mặc định một lượt 6000 → 12000.
- Nút trên send form hiện **cần xem** (vàng) khi lịch sử bị sửa, thay vì **lỗi** (đỏ).
- Sửa lỗi: ô "Số memory tối đa" xoá memory khi đang gõ; "Rà soát lại" làm mất đoạn bị sửa trước đó; "Bỏ qua" đánh dấu cả tin chưa đọc là đã ghi nhớ; xuất/nhập file mất dữ liệu; undo lịch trình đè thay đổi mới; vector recall dùng kết quả cũ cho tin mới.

## [0.7.0]

**Dashboard làm lại**

- Dashboard theo tab, danh sách hiện ngay đầu, một thanh cuộn, thanh tab dính trên cùng; tab **Trong prompt** hiện đúng khối `[Chat Memories]` AI thấy ở tin kế tiếp, kèm nhãn **AI đang thấy** trên từng memory.
- Cảnh báo kèm nút xử lý (thử lại, rà soát lịch sử bị sửa, bỏ qua tin quá dài), lịch sử 10 lần chạy, tìm không cần dấu, chip lọc, thao tác hàng loạt (khoá / đổi mức / xoá), nút send form có trạng thái, cài đặt gọn hơn (danh sách / xuất / nhập memory chuyển vào dashboard).
- Sửa lỗi: chat mới bị báo "chưa đối chiếu (legacy)" mãi; tin dài bị cắt ở 1500 ký tự mà vẫn tính là đã ghi nhớ (bỏ từ v0.6.5 — tin không bao giờ bị cắt nữa); kho ~100+ memory khiến mỗi lượt chỉ xử lý 1 tin; "Quét lại" kéo lùi con trỏ hoặc chạy song song; chữ Việt tổ hợp (NFD) làm hỏng chống trùng; memory đã khoá không xoá được; dời hẹn hoặc hạ "số hẹn tối đa" làm mất hẹn; lời chào bị đếm lại mỗi lần mở chat.

## [0.6.0]

**Kiểm soát & hoàn thiện**

- Khoá memory chống AI sửa/xoá và chống bị lược; hoàn tác 1 cấp cho thao tác xoá; bỏ qua tin quá dài; dòng "lượt chạy cuối" (model + thời gian + token ước tính); xuất/nhập markdown; recall inspector + `/memories action=recall`; AI tự ghi hẹn (TẮT mặc định); xoá chat dọn luôn vector index; tiêu chí mức quan trọng + "sàn gần đây".

## [0.5.0]

**Lõi vững chắc**

- Một "cửa ghi" duy nhất chặn mọi ghi sai khi đổi chat / sửa tin giữa chừng / xoá; lượt ghi nhớ đọc phần tồn đọng theo thứ tự (≤ 60 tin mỗi đoạn, mặc định ≤ 2 đoạn mỗi lượt, giới hạn theo ngân sách token ước tính); patch được kiểm tra cấu trúc và bị từ chối nguyên khối khi xung đột; sửa tin đã ghi nhớ → trạng thái *cần xem*; state hỏng không bao giờ bị ghi đè (bản sao lưu trong `memoryWeaverState_recovery`).
