# Nhật ký thay đổi

**Tiếng Việt** · [English](#english)

## 1.1.0 (2026-12-09)

**Mới**

- Xem nhanh: chọn một tệp rồi bấm phím cách để xem trọn tệp trên một tấm lớn. Word, Excel, PowerPoint, PDF và hình hiện theo cỡ tấm, lật trang bằng ← →; ↑ ↓ sang tệp trước hay sau; phím cách hoặc Esc để đóng.
- Sửa tệp .txt, .md, .csv ngay trong Xem nhanh, với hai chế độ Thô và Định dạng (Markdown được dàn, CSV thành bảng). Ctrl+S để lưu; đóng khi chưa lưu thì được hỏi trước. Mỗi lần lưu, bản trước được giữ trong thư mục dữ liệu (`ban_sao_sua`); mã hoá và kiểu xuống dòng của tệp được giữ nguyên; tệp vừa đổi ở nơi khác thì không bị ghi đè.
- Khung Agent hiện hạn mức sử dụng còn lại của CLI, cho chọn mô hình và mức suy luận ngay trên khung.
- Mở và nối tiếp hội thoại có sẵn của Claude Code và Antigravity (app, IDE, CLI). Trước khi gửi, ứng dụng kiểm hội thoại có đang mở ở nơi khác không: với Claude Code thì tách sang nhánh mới, với Antigravity thì chờ nơi kia đóng, để hai bên không ghi đè nhau.

## 1.0.4 (2026-12-09)

**Mới**

- Kéo chuột từ chỗ trống, hoặc từ phần trống của một hàng chưa chọn, để chọn nhiều mục, ở mọi kiểu xem của thư mục. Kéo quá mép thì danh sách tự cuộn; giữ Shift để thêm, Ctrl để đảo.

**Thay đổi**

- Bấm vào chỗ trống thì bỏ chọn, như File Explorer.

## 1.0.3 (2026-12-09)

**Sửa lỗi**

- F5 làm mới dù con trỏ đang ở đâu, kể cả trong ô nhập Agent hay ô địa chỉ (trừ lúc đang đổi tên).
- Phím không còn mất tác dụng sau khi khung Xem trước, khung Agent hoặc Cây đóng lại.

**Thay đổi**

- Danh sách chớp một nhịp khi làm mới.
- F5 làm mới cả các mục ghim ở ngăn điều hướng; ở kết quả tìm cả máy thì tìm lại.

## 1.0.2 (2026-12-08)

**Mới**

- *Sắp xếp › Thêm…* mở bảng *Chọn chi tiết* như File Explorer: hơn 300 thuộc tính Windows (tác giả, album, kiểu máy ảnh, kích thước ảnh…), có ô lọc gõ không dấu hoặc gõ tên tiếng Anh. Mục đã đánh dấu dùng được để sắp xếp, nhóm và hiện thành cột ở kiểu *Chi tiết*.
- *Nhóm theo* nằm ở bảng con của *Sắp xếp*, có thêm *Ngày tạo*.

**Sửa lỗi**

- *Xem › Hiện* mở ngay cạnh bảng chính, bảng chính không còn biến mất.
- Tên ổ Google Drive bỏ phần đuôi bị cắt dở.

## 1.0.1 (2026-12-08)

- Chữ lớn hơn.
- Cài đặt *Tỷ lệ giao diện*: theo Windows hoặc từ 100% đến 250%.
- Trang Cài đặt lấp đầy cửa sổ và luôn một ngăn.
- Chữ không còn ra ngoài khung khi cỡ chữ lớn hoặc cửa sổ nhỏ.

## 1.0.0 (2026-12-06)

- Bản phát hành đầu tiên.

---

<a id="english"></a>

# Changelog

## 1.1.0 (2026-12-09)

**New**

- Quick look: select a file and press Space to see all of it on a large sheet. Word, Excel, PowerPoint, PDF and pictures are drawn at the size of the sheet, pages turned with ← →; ↑ ↓ go to the file before or after; Space or Esc closes.
- Edit .txt, .md and .csv files right in Quick look, in two views, Raw and Formatted (Markdown laid out, CSV as a table). Ctrl+S saves; closing with unsaved changes asks first. Each save keeps the previous version in the data folder (`ban_sao_sua`); the file's encoding and line endings are kept; a file changed elsewhere meanwhile is not overwritten.
- The Agent pane shows the CLI's usage left and lets you pick the model and reasoning effort right there.
- Open and continue existing conversations from Claude Code and Antigravity (app, IDE, CLI). Before sending, the app checks whether the conversation is open elsewhere: a Claude Code one continues on a new branch, an Antigravity one waits until the other side closes it, so the two never overwrite each other.

## 1.0.4 (2026-12-09)

**New**

- Drag the mouse from empty space, or from the empty part of a row that is not selected, to select several items, in every folder view. The list scrolls by itself past an edge; hold Shift to add, Ctrl to toggle.

**Changed**

- A click on empty space clears the selection, like File Explorer.

## 1.0.3 (2026-12-09)

**Fixed**

- F5 refreshes wherever the keyboard is, including the Agent prompt and the address bar (except while renaming).
- Keys no longer stop working after the Preview pane, Agent pane or Tree closes.

**Changed**

- The list blinks once when refreshed.
- F5 also refreshes the pinned items in the navigation pane, and runs a whole-PC search again.

## 1.0.2 (2026-12-08)

**New**

- *Sort › More…* opens *Choose details*, like File Explorer: 300+ Windows properties (authors, album, camera model, dimensions…) with a filter box. Ticked ones can be used to sort and group, and show as columns in *Details* view.
- *Group by* is now a submenu of *Sort* and adds *Date created*.

**Fixed**

- *View › Show* opens right beside its menu, which no longer disappears.
- Google Drive names drop their cut-off ending.

## 1.0.1 (2026-12-08)

- Larger text.
- *Interface scale* setting: follow Windows, or 100% to 250%.
- Settings fills the window and always has one pane.
- Text no longer runs outside its frame at large text sizes or in small windows.

## 1.0.0 (2026-12-06)

- First release.
