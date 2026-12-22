# Nhật ký Mini project 1

Đề đã chọn (`library`, `expenses` hoặc `room-booking`): `library`
Bản Antigravity: Antigravity
Mô hình agent đã dùng: Gemini Hydrogen (Medium)
Preset quyền (Settings > General > Global Permissions > Permission preset): Request Review
Hết hạn mức (nếu có, ghi từ lượt nào, phần nào tự làm): Không

## 1. Nhật ký làm việc với agent (AI-2)

Mỗi lượt gửi cho agent một dòng, đánh số 1, 2, 3... theo thứ tự gửi. Cột Bước ghi `Brainstorm`, `Plan` hoặc `Task k` (ví dụ `Task 3`). Lượt Brainstorm là các lượt hỏi đáp tới khi agent ghi spec; lượt Plan và lượt đầu của mỗi task gửi ở một hội thoại mới. Cột "Agent đáp" tóm tắt câu agent hỏi (giữ dấu ?), điều agent đề xuất, hoặc việc agent đã làm (tệp nào, lệnh nào, kết quả agent báo). Cột "Quyết định chốt" ghi điều đã chốt sau lượt đó (để trống nếu chưa chốt gì).

| Lượt | Bước | Mình gửi gì (tóm tắt) | Agent đáp: hỏi gì, đề xuất gì, làm gì | Quyết định chốt |
|---|---|---|---|---|
| 1 | Brainstorm | Gửi lời giao mở hỏi đáp nguyên văn theo đề `library` | Hỏi: Chị Ngọc muốn tìm sách theo trường nào (chỉ tên sách, hay cả tên sách và tên tác giả)? Khuyên cả tên và tác giả. | Chốt tìm trên cả tên sách và tên tác giả |
| 2 | Brainstorm | Chọn tìm cả tên sách và tác giả, gõ một từ khóa | Hỏi: Có cần hỗ trợ gõ không dấu, không phân biệt hoa thường không? Khuyên có, bỏ dấu khi so khớp. | Tìm không dấu, không phân biệt hoa thường |
| 3 | Brainstorm | Chọn có hỗ trợ không dấu, chữ thường; không cần phân trang | Hỏi: Khi tìm thấy sách, định dạng dòng in ra có hiển thị số bản còn như lệnh `books` không, và nếu không thấy thì in gì? | In giống `books` (có `còn x/y`); không thấy in `Không tìm thấy sách phù hợp` |
| 4 | Brainstorm | Chọn in giống `books` để biết còn/hết bản; không thấy báo nhẹ | Trình bày lại thiết kế lệnh `search <từ khóa>` và 4 lệnh hợp đồng, hỏi "Điều gì sai hoặc còn thiếu?" | Thống nhất toàn bộ thiết kế |
| 5 | Brainstorm | Xác nhận đúng rồi, không thiếu gì, yêu cầu ghi spec | Đã tạo `docs/specs/library.md` với trạng thái chờ duyệt và dừng lại | Hoàn thành bản nháp spec |
| 6 | Plan | Gửi lời giao lập plan cho `docs/specs/library.md` | Đọc spec, hợp đồng, `AGENTS.md`; tạo `docs/plans/library.md` chia 5 task nhỏ kèm `Run:` và `Expected:` | Có plan 5 task chi tiết |
| 7 | Task 1 | Giao làm Task 1 trong `docs/plans/library.md` | Tạo `src/helpers.js` với các hàm chuẩn hóa mã, bỏ dấu, đếm bản còn, kiểm tra quá hạn, sinh mã phiếu | Hoàn thành Task 1 |
| 8 | Task 2 | Giao làm Task 2 trong `docs/plans/library.md` | Tạo `src/commands/books.js` và cập nhật bộ điều phối trong `src/app.js` cho lệnh `books` | Hoàn thành Task 2 |
| 9 | Task 3 | Giao làm Task 3 trong `docs/plans/library.md` | Tạo `src/commands/borrow.js` đủ 6 bước kiểm tra lỗi và ghi `loans.json`; gắn vào `src/app.js` | Hoàn thành Task 3 |
| 10 | Task 4 | Giao làm Task 4 trong `docs/plans/library.md` | Tạo `src/commands/return.js`, `src/commands/overdue.js` và gắn vào `src/app.js` | Hoàn thành Task 4 |
| 11 | Task 5 | Giao làm Task 5 trong `docs/plans/library.md` | Tạo `src/commands/search.js`, cập nhật `USAGE` trong `src/app.js` và bổ sung lệnh `search` vào `AGENTS.md` | Hoàn thành Task 5 |

## 2. Duyệt spec và plan (AI-0)

Mỗi chỗ đã đọc kỹ khi duyệt là một dòng: chỗ giữ nguyên vì đúng, chỗ tự sửa hoặc thêm. Cột Tài liệu ghi `Spec` hoặc `Plan`. Quyết định ghi `Giữ`, `Sửa` hoặc `Loại bỏ`. Lý do dẫn hợp đồng, dữ liệu hoặc lệnh đã chạy.

| STT | Tài liệu | Chỗ | Quyết định | Lý do |
|---|---|---|---|---|
| 1 | Spec | Tiêu chí 1–15 cho 4 lệnh hợp đồng (`books`, `borrow`, `return`, `overdue`) | Giữ | Khớp từng chữ với `docs/contract.md` và dữ liệu mẫu `data/books.json`, `data/loans.json` |
| 2 | Spec | Tiêu chí 16–19 cho lệnh mới `search` | Sửa | Bổ sung rõ trường hợp thiếu từ khóa (`node scripts/try.js search`) trả mã thoát 1 để đủ trường hợp biên |
| 3 | Spec | Đầu tệp spec (`Người duyệt`, `Trạng thái`) | Sửa | Cập nhật từ chờ duyệt sang `Người duyệt: Thắng Lợi · Trạng thái: đã duyệt` |
| 4 | Plan | Thứ tự Task 1–5 và mục `Interfaces` | Giữ | Task sau chỉ dùng hàm/tệp do Task trước tạo (`src/helpers.js` ở Task 1), không ôm cả app |
| 5 | Plan | Các dòng `Run:` và `Expected:` ở từng task | Giữ | Bao phủ đủ 19 tiêu chí của spec và có lệnh `npm test` ở cuối Task 5 |

## 3. Kiểm từng task (AI-0)

Mỗi task của plan một dòng, ghi sau khi đã tự chạy lệnh kiểm và đọc diff, trước khi commit task đó. Cột Commit ghi 7 ký tự đầu mã commit `Task k` (`git log --oneline`). Cột Ai làm ghi `Agent` hoặc `Tự làm` (khi hết hạn mức). Cột Lệnh kiểm ghi lệnh đã chạy trong dấu `` ` ``. Quyết định ghi `Giữ` (nhận bản agent), `Sửa` (sửa tay hoặc gửi một lượt `Còn lỗi:`) hoặc `Loại bỏ` (bỏ phần agent làm thừa hoặc sai). Ghi chú nói đã sửa gì, bỏ gì, vì sao.

| Task | Commit | Ai làm | Lệnh kiểm đã chạy | Kết quả | Quyết định | Ghi chú |
|---|---|---|---|---|---|---|
| Task 1 | `8f17661` | Agent | `node -e "const h = require('./src/helpers'); console.log(h.normalizeCode(' s03 '), h.stripAccents('Nguyễn Văn Hùng'))"` | `S03 nguyen van hung`, thoát 0 | Giữ | Đọc `src/helpers.js`, các hàm tách gọn, xử lý đúng `đ/Đ` và chuỗi rỗng |
| Task 2 | `0484726` | Agent | `node scripts/try.js books` | In đủ 8 đầu sách S01–S08 đúng số bản còn, mã thoát 0 | Giữ | Đọc diff `src/app.js` và `src/commands/books.js`, giữ nguyên khối `USAGE` |
| Task 3 | `192d84e` | Agent | `node scripts/try.js borrow s03 bd05 + books` và 6 ca lỗi `borrow` | Tạo phiếu `PM010`, trừ bản còn S03; 6 ca lỗi đúng thứ tự, mã thoát 1 | Giữ | Kiểm tra kỹ thứ tự 6 bước lỗi và giữ nguyên chữ người dùng gõ ở câu `Không có ...` |
| Task 4 | `66fbf74` | Agent | `node scripts/try.js return PM004`, `overdue`, `npm test` | `18/18` ca `contract.test.js` qua | Giữ | Đọc diff `return.js` và `overdue.js`, sắp xếp quá hạn đúng hạn sớm trước |
| Task 5 | `8161988` | Agent | `node scripts/try.js search mang`, `search hung`, `search python`, `search`, `npm test` | Tìm không dấu đúng, thiếu từ khóa thoát 1, `npm test` 18/18 qua | Giữ | Đọc diff `search.js`, `app.js`, `AGENTS.md`; không chạm `data/` hay `test/contract.test.js` |

## 4. Yêu cầu đã gửi

Chép nguyên văn từng lượt đã gửi, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Mình muốn hỏi đáp trước khi làm, chưa viết code. Repo đã có hợp đồng 4 lệnh trong docs/contract.md (giữ nguyên, không đổi) và file quy ước AGENTS.md. Yêu cầu của chị Ngọc: "Thư viện câu lạc bộ đang ghi mượn trả bằng sổ tay, cuối tuần chị dò sổ mới biết ai giữ sách quá hạn. Em làm giúp chị chương trình mượn, trả sách theo quy định của câu lạc bộ. À, các bạn hay nhắn hỏi thư viện có sách về chủ đề này chủ đề kia không, chị toàn phải mở sổ dò từng dòng."
Hãy đọc dự án rồi hỏi mình từng câu một về phần chưa rõ, mỗi câu kèm vài phương án và phương án bạn khuyên. Dừng lại chờ mình trả lời; mình trả lời ngắn.
Khi đã đủ, nêu các cách làm kèm đề xuất để mình chọn, rồi trình bày lại thiết kế; cuối phần trình bày hỏi "Điều gì sai hoặc còn thiếu?".
Chỉ khi mình xác nhận mới ghi spec vào docs/specs/library.md. Dưới tiêu đề ghi một dòng "Người duyệt: (chờ) · Trạng thái: chờ duyệt". Ba mục: User story ("Là ..., mình muốn ..., để ..."); Tiêu chí chấp nhận (đánh số; mỗi tiêu chí ghi lệnh node scripts/try.js trong dấu backtick → kết quả in ra đúng từng chữ trong dấu backtick → mã thoát; có cả trường hợp lỗi); Ngoài phạm vi.
Không sửa tệp nào khác, không commit. Ghi spec xong thì dừng, chưa lập plan.

### Lượt 2
Tìm theo cả tên sách và tên tác giả, gõ một từ khóa là ra.

### Lượt 3
Có, hỗ trợ gõ không dấu và chữ thường. Không cần phân trang hay sắp xếp cầu kỳ.

### Lượt 4
In giống lệnh books để thấy luôn số bản còn và hết; nếu không có thì in Không tìm thấy sách phù hợp.

### Lượt 5
Đúng rồi, không thiếu gì. Ghi spec vào docs/specs/library.md đi.

### Lượt 6
Lập plan cho spec đã duyệt docs/specs/library.md (mình đã sửa trực tiếp trong tệp và đã commit). Đọc lại spec, docs/contract.md và AGENTS.md rồi lưu plan vào docs/plans/library.md.
Đầu plan ghi một dòng **Spec:** `docs/specs/library.md`. Chia thành các task nhỏ, mỗi task có tiêu đề "### Task N: tên", mục **Files:** (Create hoặc Modify từng tệp), mục **Interfaces:** (Consumes chỉ nhắc task đứng trước; Produces), rồi các bước. Task nào cũng có dòng Run: với lệnh trong dấu backtick và dòng Expected: với kết quả cụ thể; không viết "chạy ổn", "đảm bảo...". Mỗi tiêu chí của spec phải có lệnh kiểm ở một task nào đó. Bước cuối của mỗi task là dừng để mình đọc diff, không có bước commit.
Không viết mã, không sửa tệp nào khác, không commit. Viết plan xong thì dừng, chưa làm theo plan.

### Lượt 7
Làm Task 1 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 8
Làm Task 2 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 9
Làm Task 3 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 10
Làm Task 4 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.

### Lượt 11
Làm Task 5 trong plan docs/plans/library.md. Chỉ làm đúng task này, chạy các lệnh kiểm (Run) của task và báo kết quả. Không sửa data/, không commit.
