# Memory Weaver — Bộ nhớ truyện sống cho SillyTavern

> [English](README.md) · **Tiếng Việt** — Hướng dẫn đầy đủ: [USER_GUIDE.vi.md](USER_GUIDE.vi.md) · [USER_GUIDE.md](USER_GUIDE.md)

<p align="center"><img src="docs/screenshots/memory-list.webp" alt="Memory Weaver dashboard: memories tagged by character and importance" width="400"></p>

Memory Weaver cho AI một **bộ nhớ sống của chính chat hiện tại**. Cứ mỗi N tin, một lượt AI chạy ngầm nén đoạn hội thoại mới thành các memory ngắn gọn; những memory liên quan nhất được chèn lại vào prompt để AI giữ đúng tên, lời hứa, vết thương, quan hệ và hệ quả — kể cả trong chat rất dài. Hoàn toàn độc lập, không cần extension nào khác.

> **Ngôn ngữ giao diện:** giao diện mặc định là **English**; chọn **Tiếng Việt** (hoặc **Tự động** — theo ngôn ngữ của SillyTavern) ở ô **Ngôn ngữ** trên cùng Extensions → Memory Weaver. Chỉ giao diện được dịch — prompt gửi cho AI giữ nguyên.

## Có gì mới

**v0.10.1** — memory ghi đúng tên bạn đang chơi: phiên Storyline chơi bằng một thẻ, `/send name=...`, hay đổi persona giữa chat.

**v0.10.0** — tab Cài đặt trong bảng điều khiển, chế độ Đơn giản / Nâng cao, và đèn tình trạng trên nút Memory.

Mọi phiên bản: [CHANGELOG.vi.md](CHANGELOG.vi.md).

---

## Cách hoạt động

1. Chat bình thường. Cứ mỗi **N tin được đếm** (mặc định 20 — tin hệ thống, tool call, tin narrator rỗng **không** tính), một lượt AI ngầm đọc đoạn chat mới + memory hiện có rồi trả về bản vá: **thêm fact mới, viết lại fact đã đổi, xoá fact hết giá trị**.
2. Memory lưu trong **local variable của chat** (`memoryWeaverState`) — **theo từng chat** (1 nhân vật, nhiều chat = nhiều bộ nhớ riêng; không theo nhân vật, không toàn cục), đi cùng file chat.
3. Khi tạo câu trả lời, extension chèn khối **[Chat Memories]** theo ngân sách token, cùng khối **câu chuyện tới giờ** (chương) và **[Schedule]** nếu bật.
4. **Vector recall (tuỳ chọn, tắt mặc định)**: extension giữ một index embedding **riêng cho từng chat** trên vector server có sẵn của SillyTavern (model local miễn phí) và kéo thêm memory cũ liên quan tới chủ đề đang nói — fact ngày 3 vẫn được nhớ lại ở ngày 40.
5. Trong chat **Storyline**, function `memory_keeper` của Storyline chiếu memory vào prompt narrator. Không có Storyline → vẫn chạy đầy đủ.

## Điểm nổi bật

- Lượt ghi nhớ ngầm mỗi N tin — xử lý phần tồn đọng **theo thứ tự**, không cắt tin; nút **Ghi nhớ ngay** và **Ghi nhớ toàn bộ** cho chat dài
- **Dashboard 5 tab**: Memories · Trong prompt · Cốt truyện · Lịch trình · Tình trạng
- Chẩn đoán **"AI có nhớ chuyện này không?"** kèm nút sửa 1 chạm
- **Ghim và khoá tách riêng**, thao tác hàng loạt, đổi tên/gộp tên, dọn trùng, mở tin gốc
- **Cốt truyện theo chương**, **AI gộp & dọn memory**, **hoàn tác cả một lượt**
- **Vector recall lai** theo chat — chèn ngay trong lượt (chờ tối đa *thời gian chờ recall*, mặc định 1500 ms)
- **Lịch trình** theo ngày truyện hoặc số tin, dời hạn, theo dõi bỏ lỡ, xong → tự thành memory
- Lệnh `/memories` và `MemoryWeaverAPI` v3 cho extension khác

## Nguyên tắc thiết kế

1. **Kho memory là nguồn sự thật duy nhất** — local variable của chat. Vector index chỉ là dữ liệu phái sinh, dựng lại được.
2. **Tất định trước, xác suất sau** — khối canon luôn có và có giới hạn; embedding chỉ *mở rộng độ phủ*.
3. **Tin được đếm** — N là N tin hội thoại thật.
4. **Tắt vector = như cũ** — tắt vector recall thì khối chèn giống hệt bản xếp theo mức quan trọng.
5. **Độc lập** — không import extension khác; Storyline tự tích hợp qua `MemoryWeaverAPI`.
6. **Mọi lần ghi đều được kiểm** — phạm vi chat, vòng đời, revision và dấu vân tay nguồn được kiểm trước khi ghi; xung đột thì từ chối cả khối.
7. **Độ phủ trung thực** — con trỏ chỉ tiến khi patch được ghi; sửa nguồn → *cần xem*; tin quá dài chặn rõ ràng thay vì bị cắt.

## Phân biệt với các hệ khác

- **CharMemory**: theo nhân vật, xuyên chat (card + Data Bank + Vector Storage). Memory Weaver là **theo từng chat**; vector recall tuỳ chọn chỉ index memory của chính chat hiện tại, và không bao giờ đụng dữ liệu CharMemory.
- **Character State**: số liệu runtime (chỉ số/hiệu ứng). Memory Weaver lưu **sự kiện tường thuật** (ai biết gì, lời hứa, vết thương…). Hai tầng khác nhau, dùng chung được.
- **World Info / các extension bộ nhớ dựa trên lorebook**: cơ chế khác (mục lore kích hoạt theo từ khoá).

## Tổng quan giao diện

**Nút trên send form** — **🧠 Memory** cạnh ô chat (sau nút Character Sheet nếu có cài character-state). Badge hiện `số tin chờ/ngưỡng` ở chế độ **Tự động** hoặc `N chờ` ở các chế độ khác, và đổi sang chữ trạng thái: **sẵn sàng**, **đang ghi…**, **lỗi**, **cần xem**, **N hẹn**, **tắt**. Bấm nút mở dashboard đúng tab liên quan.

**Dashboard** (nút hoặc `/memories`) — đầu trang có trạng thái, nút **Ghi nhớ ngay** và menu **⋯** (quét lại 60 tin gần nhất, AI gộp & dọn memory, xuất / nhập file `.md`, đồng bộ lại vector index, xoá toàn bộ lịch trình, xoá toàn bộ memory); thanh tiến độ mảnh; băng cảnh báo kèm nút sửa; và 5 tab:

| Tab | Nội dung |
|---|---|
| **Memories** | Danh sách: tìm không cần dấu, chip mức độ/tên, sắp xếp, lọc Trong prompt, sửa tại dòng, ghim / khoá, chọn nhiều, **Thêm memory** |
| **Trong prompt** | Đúng khối `[Chat Memories]` AI thấy ở tin kế tiếp + ô chẩn đoán "AI có nhớ chuyện này không?" |
| **Cốt truyện** | Các chương: viết chương tiếp theo / viết lại chương cuối, sửa, khoá, xoá |
| **Lịch trình** | Hẹn, ngày trong truyện, thêm / dời / xong / bỏ lỡ |
| **Tình trạng** | Cảnh báo, thống kê, lịch sử 10 lần chạy kèm thay đổi + hoàn tác, dọn trùng, trạng thái vector, công cụ (quét lại, dọn kho, xuất, nhập) |

**Cài đặt** (Extensions → Memory Weaver) — ô **Ngôn ngữ** (English / Tiếng Việt / Tự động), nút chế độ Siêu thông minh, phần **Cơ bản**, **Tính năng** và **Nâng cao** (thu gọn). Xem [bảng tham khảo cài đặt](USER_GUIDE.vi.md#14-tham-khảo-cài-đặt).

## Slash commands

Hành động luôn truyền qua tham số có tên `action=` (mặc định `view`); các tham số có tên đứng **trước** phần nội dung.

```
/memories                                              — mở dashboard (= action=view)
/memories action=add entity=Alice entity=Bob importance=3 Alice biết lối đi bí mật
/memories action=summarize                             — chạy ghi nhớ ngay
/memories action=recall [câu tra]                      — xem vector recall đang chọn gì (cần bật vector recall)
/memories action=delete id=<id>
/memories action=clear                                 — xoá toàn bộ memory (giữ lịch trình; hỏi trước)
/memories action=sched_add when=after:40 lead=5 Ăn sáng với Alice
/memories action=sched_add when=day:13 entity=Bob Đấu kiếm với Bob
/memories action=sched_done id=<id>                    — hoàn thành (+ tự lưu thành memory)
/memories action=sched_cancel id=<id>                  — huỷ hẹn
/memories action=sched_miss id=<id>                    — đánh dấu bỏ lỡ
/memories action=sched_postpone id=<id> amount=10      — dời hạn
/memories action=sched_clear                           — xoá sạch lịch trình (hỏi trước)
/memories action=clock day=13                          — đặt "hôm nay" của truyện
/memories action=vindex [rebuild=true]                 — trạng thái / dựng lại vector index của chat này
```

Không có `entity=` thì `add` gắn nhân vật đang chat (hoặc `USER`); mức quan trọng mặc định là 2.

## Xử lý sự cố

- **Không thấy memory sau N tin** — xem toast và lịch sử chạy ở tab **Tình trạng**; Console (F12) có các dòng `[Memory Weaver]`.
  - Lỗi API (vd `Not Found` / HTTP 404): ST server chỉ chuyển `statusText` của upstream; mở **console của server ST** — dòng `Chat completion request error: ...` in status + body gốc (với OpenRouter thường là "No endpoints found matching your data policy/provider preferences"). Kiểm tra model, Privacy/Data policy của OpenRouter, provider/quantization + "Allow fallbacks", plugin web search và Middle-out. Con trỏ được giữ; lần thử kế chạy sau N tin mới, hoặc bấm **Ghi nhớ ngay**.
  - `No message generated` / *The API returned an EMPTY completion*: thường là model reasoning đốt hết ngân sách 16384 token cho phần suy nghĩ. Từ v0.5.0 extension **không** tự đổi Reasoning Effort của bạn — tự hạ nó hoặc đổi model/provider.
  - `Optimizer output rejected: ... Raw (first 800 chars): ...`: model trả sai định dạng. Đổi model hoặc thêm chỉ dẫn vào "System prompt riêng cho lượt ghi nhớ".
  - Patch rỗng hợp lệ ("Không có gì mới cần lưu") không phải lỗi: con trỏ vẫn tiến.
- **Tự động không chạy** — chế độ phải là **Tự động** và extension đang bật; Console có dòng `Auto optimization queued: ...`. Sau một lần lỗi, lần thử kế chờ đủ N tin mới.
- **Bị chặn bởi một tin quá dài** — bấm toast hoặc **Bỏ qua tin này** trên cảnh báo; tin đó không chặn lại nữa và tự quay lại hàng chờ nếu được rút ngắn.
- **AI vẫn quên** — mở tab **Trong prompt**, dùng **AI có nhớ chuyện này không?**; ghim fact, nâng Cốt lõi, tăng dung lượng, hoặc bật vector recall. Trong chat Storyline, kiểm tra function **Memory Keeper** đã bật.
- **Memory bị khoá 🔒** — AI không sửa/xoá được và không bao giờ bị lược; thông báo trạng thái ghi rõ số thao tác bị bỏ qua trên mục đã khoá.

## Lưu trữ & riêng tư

- Dữ liệu nằm trong local variable `memoryWeaverState` của chính chat (`/getvar key=memoryWeaverState`). Xuất/nhập chat = memory đi theo chat.
- Vector index (nếu bật) là dữ liệu phái sinh trên máy chạy ST (`data/<user>/vectors/`); với model local mặc định, nội dung memory không rời khỏi máy bạn.
- Không gửi dữ liệu đi đâu ngoài LLM API đang cấu hình khi chạy lượt ghi nhớ / viết chương / dọn kho (và tới nhà cung cấp embedding cloud chỉ khi bạn tự chọn).

## Tương thích

- SillyTavern **1.18.0** trở lên
- Chat Completion và Text Completion
- Chạy độc lập; trong chat **Storyline** qua function `memory_keeper` (Storyline ≥ 0.1.20 cho nhánh vector recall, chờ tối đa 400 ms — `retrieval.waitBudgetMs`)
- Vector recall không cần gì bên ngoài — model embedding local phía server ST (tải một lần).

## Cài đặt

1. Thanh trên cùng của SillyTavern → **Extensions** (biểu tượng mảnh ghép)
2. **Install extension** → dán `https://github.com/khangdh0202/SillyTavern-MemoryWeaver` → **Install just for me**
3. Mở một chat bất kỳ — nút **🧠 Memory** xuất hiện cạnh ô gửi tin.

Cài bằng Git URL sẽ tạo thư mục `data/<user>/extensions/SillyTavern-MemoryWeaver/`; nếu chép tay thì tên thư mục tuỳ bạn. Không cần API key nào ngoài LLM bạn đang chat. Vector recall là tuỳ chọn và tắt mặc định.

## Thuộc một bộ extension

Chạy độc lập được, và kết hợp được với các extension cùng tác giả:

| Extension | Thêm gì |
|---|---|
| [Storyline](https://github.com/khangdh0202/SillyTavern-Storyline) | Chế độ chat người kể chuyện: bạn nhập vai nhân vật chính, AI kể cả thế giới |
| [Character State](https://github.com/khangdh0202/SillyTavern-CharacterStats) | Bảng nhân vật lâu dài, AI tự cập nhật |
| [Dice Weaver](https://github.com/khangdh0202/SillyTavern-DiceWeaver) | Xúc xắc d20 thật do AI kích hoạt |

## Tài liệu

| Tài liệu | Ngôn ngữ | Nội dung |
|---|---|---|
| [USER_GUIDE.vi.md](USER_GUIDE.vi.md) | Tiếng Việt | Hướng dẫn đầy đủ: dashboard, lịch trình, chương, vector recall, slash commands, cài đặt, xử lý sự cố |
| [USER_GUIDE.md](USER_GUIDE.md) | English | Full user guide |
| [README.md](README.md) | English | Overview |

## 🐞 Báo lỗi & hỗ trợ

Gặp lỗi hoặc có câu hỏi? Mở issue tại **[GitHub Issues](https://github.com/khangdh0202/SillyTavern-MemoryWeaver/issues/new/choose)** và chọn *Bug report* hoặc *Question / idea* — form sẽ hỏi đủ thông tin cần thiết.

Một báo lỗi tốt gồm:

- phiên bản SillyTavern và phiên bản Memory Weaver (panel Extensions → Manage extensions)
- API / model bạn đang dùng
- các bước tái hiện: bạn đã làm gì, mong đợi gì, thực tế xảy ra gì
- lỗi trong console trình duyệt (F12 → Console) nếu có — copy các dòng màu đỏ
- ảnh chụp màn hình khi hiển thị sai

Hãy xoá nội dung truyện riêng tư và API key trước khi đăng — issue là công khai.

## ❤️ Ủng hộ

Nếu Memory Weaver giúp bạn chơi vui hơn, hãy cân nhắc ủng hộ dự án:

[![Ko-fi](https://img.shields.io/badge/Support%20on-Ko--fi-ff5e5b?logo=kofi&logoColor=white)](https://ko-fi.com/kdturtle)

hoặc bấm nút **💜 Sponsor** ở đầu repo. Star repo, báo lỗi kèm log và góp ý tưởng cũng giúp rất nhiều — xem [DONATE.md](DONATE.md).

## Giấy phép

Phát hành theo [GNU General Public License v3.0 (GPL-3.0)](LICENSE) — tự do dùng, sửa và phân phối lại; mọi bản fork/phân phối lại phải giữ mã nguồn mở theo cùng giấy phép. © 2026 kdturtle.
