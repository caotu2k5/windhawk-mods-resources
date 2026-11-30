# Modern Run Dialog UI

[English](README.md) · **Tiếng Việt** · [Русский](README.ru.md)

Modern Run Dialog UI thay hộp thoại **Chạy** (**Win + R**) và hộp thoại **Chạy tác vụ mới** trong Trình quản lý Tác vụ bằng cửa sổ có thể tùy chỉnh để mở ứng dụng, tệp và chạy lệnh.

Phiên bản này dựa trên [bản mod gốc của caotu2005](https://github.com/caotu2005/windhawk-mods/blob/modernrunui/mods/modern-run-dialog-ui.wh.cpp).

## Bố cục và chủ đề

<table align="center" width="100%">
  <tbody>
    <tr>
      <td valign="middle"><strong>Classic</strong></td>
      <td align="center" valign="middle"><a href="Assets/Previews/classic-history.png"><img src="Assets/Previews/classic-history.png" width="432" alt="Classic · Windows 11 Blur"></a><br>Windows 11 Blur</td>
      <td align="center" valign="middle"><a href="Assets/Previews/classic-idle.png"><img src="Assets/Previews/classic-idle.png" width="367" alt="Classic · Warm Paper"></a><br>Warm Paper<br><br><a href="Assets/Previews/classic-elevation.png"><img src="Assets/Previews/classic-elevation.png" width="497" alt="Classic · Dracula Velvet"></a><br>Dracula Velvet</td>
    </tr>
    <tr>
      <td valign="middle"><strong>Compact Mini-Pill</strong></td>
      <td align="center" valign="middle"><a href="Assets/Previews/pill-history.png"><img src="Assets/Previews/pill-history.png" width="298" alt="Compact Mini-Pill · Fluent Solid"></a><br>Fluent Solid</td>
      <td align="center" valign="middle"><a href="Assets/Previews/pill-idle.png"><img src="Assets/Previews/pill-idle.png" width="259" alt="Compact Mini-Pill · Liquid Glass"></a><br>Liquid Glass<br><br><a href="Assets/Previews/pill-minimal.png"><img src="Assets/Previews/pill-minimal.png" width="220" alt="Compact Mini-Pill · Emerald Slate"></a><br>Emerald Slate</td>
    </tr>
    <tr>
      <td valign="middle"><strong>Fluent</strong></td>
      <td align="center" valign="middle"><a href="Assets/Previews/fluent-history.png"><img src="Assets/Previews/fluent-history.png" width="414" alt="Fluent · Catppuccin Mocha"></a><br>Catppuccin Mocha</td>
      <td align="center" valign="middle"><a href="Assets/Previews/fluent-idle.png"><img src="Assets/Previews/fluent-idle.png" width="306" alt="Fluent · Windows 11 Mica"></a><br>Windows 11 Mica<br><br><a href="Assets/Previews/fluent-elevation.png"><img src="Assets/Previews/fluent-elevation.png" width="360" alt="Fluent · Nord Frost"></a><br>Nord Frost</td>
    </tr>
  </tbody>
</table>

## Tính năng

- **Lệnh tùy chỉnh và gợi ý.** Nhập tên để tìm ứng dụng và công cụ Windows. Có thể đặt tên ngắn cho lệnh, chương trình và tệp, cũng như yêu cầu quyền quản trị cho từng lệnh.
- **Lịch sử lệnh.** Lưu tối đa 50 lệnh gần đây. Có thể ghim hoặc xóa từng mục.
- **Máy tính và tìm kiếm trên web.** Nhập biểu thức như `sqrt(144)` hoặc `2^10`, rồi chọn kết quả để chèn vào ô nhập và sao chép vào bảng tạm. Dùng `google:<truy vấn>` để tìm trên trình duyệt mặc định.
- **Chạy với quyền quản trị.** Có thể chạy từng lệnh với quyền quản trị hoặc bật quyền quản trị mặc định. Mod giữ tùy chọn quyền đã chọn trong Trình quản lý Tác vụ.

## Cài đặt

<p align="center"><img src="Assets/Previews/settings.png" alt="Cửa sổ cài đặt Modern Run ở trang Cá nhân hóa"></p>

Các tùy chọn chung có trong cài đặt Modern Run và Windhawk. Cài đặt trong mod áp dụng cho người dùng hiện tại. Khi sửa một tùy chọn trong Windhawk, giá trị mới sẽ thay giá trị đã đặt trong mod cho tùy chọn đó.

### Cá nhân hóa

- Chọn chủ đề có sẵn và dùng bộ biểu tượng **Windows (Fluent)**. Chế độ màu có thể theo Windows hoặc đặt riêng thành sáng hay tối.
- Tùy chỉnh màu nền, độ mờ đục và độ bo góc của các bảng và hàng được tô sáng. Có thể dùng ảnh PNG, JPEG, BMP, WebP hoặc GIF động tối đa 25 MB làm nền.
- Có thể đặt màu viền cửa sổ, dùng viền mặc định, dùng viền theo Windows hoặc tắt viền.

### Bố cục và vị trí

- Chọn bố cục và vị trí cửa sổ, đồng thời có thể ghi nhớ vị trí. Chiều rộng có các lựa chọn **Mặc định**, **Hẹp**, **Rộng** hoặc giá trị tùy chỉnh. Chiều cao, cỡ chữ và tỷ lệ giao diện có thể chỉnh riêng.
- Ẩn riêng từng nút **Duyệt**, **Chạy**, **Đóng** hoặc **Cài đặt** trong mọi bố cục. Các thao tác đã ẩn sẽ xuất hiện trong menu chuột phải theo kiểu **Windows (Fluent)**.

### Hành vi

- Đặt số lệnh được lưu và số hàng hiển thị, ẩn lịch sử hoặc hiện ngày giờ theo định dạng khu vực của Windows.
- Có thể xóa nội dung ô nhập khi mở và đóng cửa sổ khi nhấp ra ngoài. Biểu tượng trên thanh tác vụ có thể thu nhỏ và khôi phục cửa sổ, đóng cửa sổ hoặc được ẩn.
- Có thể mặc định chạy với quyền quản trị và hiện trạng thái trong bảng riêng hoặc qua biểu tượng khiên cạnh ô nhập. Có thể bật **Ctrl + Enter** làm phím tắt bổ sung để đổi quyền.

### Ngôn ngữ hiển thị

Dùng ngôn ngữ hiển thị của Windows hoặc chọn tiếng Anh, tiếng Ả Rập, tiếng Ba Lan, tiếng Bồ Đào Nha (Brazil), tiếng Đức, tiếng Hà Lan, tiếng Hàn, tiếng Hindi, tiếng Indonesia, tiếng Ý, tiếng Mã Lai, tiếng Nga, tiếng Nhật, tiếng Pháp, tiếng Tây Ban Nha, tiếng Thái, tiếng Thổ Nhĩ Kỳ, tiếng Trung (giản thể hoặc phồn thể), tiếng Ukraina hoặc tiếng Việt.

### Thử nghiệm

- **Chủ đề macOS 27 (Thử nghiệm):** Chế độ giao diện tùy chọn, chưa phải chính thức, nằm trong thẻ **Thử nghiệm**. Tính năng này tùy biến hộp thoại Chạy và cửa sổ cài đặt Modern Run với 3 nút đèn giao thông kiểu macOS, hai kiểu nền **Mờ mặc định (Default Blur)** hoặc **Kính Liquid Glass** (kèm thanh trượt chỉnh độ trong từ Clear đến Tinted, mặc định 20%) và tự nhận diện phông **San Francisco (SF Pro)**. Vì đây chỉ là tính năng thử nghiệm và chưa phải chủ đề chính thức, giao diện và hành vi có thể thay đổi trong các bản cập nhật sau.

## Nền tảng

Cần Windows 10 hoặc 11 và [Windhawk](https://windhawk.net/). Kiểm soát Ứng dụng Thông minh (Smart App Control) có thể chặn tệp DLL không có chữ ký số do Windhawk biên dịch trên máy.

## Sử dụng và kiểm tra

### Cài đặt

#### Từ danh mục Windhawk (khuyên dùng)

Trong Windhawk, mở **Explore**, tìm **Modern Run Dialog UI** và chọn **Install**. [Trang mod trong danh mục Windhawk](https://windhawk.net/mods/modern-run-dialog-ui)

#### Từ mã nguồn (thủ công)

1. Mở [mã nguồn của mod](Mod/modern-run-dialog-ui.wh.cpp).
2. Nếu mod đã được cài, mở mod ở chế độ chỉnh sửa trong Windhawk. Nếu cài mới, chọn **Create a New Mod**.
3. Thay nội dung trình chỉnh sửa bằng toàn bộ mã nguồn, chọn **Compile Mod** và kiểm tra xem mod đã bật chưa.

### Sử dụng

Nhấn **Win + R** để mở Modern Run thay cho hộp thoại Chạy cổ điển. Nhập lệnh, tên ứng dụng hoặc đường dẫn đến tệp hay thư mục. Trong khi nhập, hộp thoại gợi ý các ứng dụng, công cụ Windows và lệnh tùy chỉnh phù hợp.

- Dùng **↑ / ↓** để duyệt lịch sử và gợi ý. Khi ô nhập trống, nhấn **↑** để mở lịch sử nếu tính năng này đang bật.
- **Tab** đưa mục đã chọn vào ô nhập để chỉnh sửa. **Enter** chạy mục đã chọn hoặc nội dung trong ô nhập.
- **Ctrl + Shift + Enter** đổi quyền cho lần chạy này.
- **Shift + Enter** chạy lệnh trong thiết bị đầu cuối.
- **Ctrl + O** mở hộp thoại chọn tệp, **Ctrl + ,** mở cài đặt Modern Run, còn **Esc** đóng cửa sổ.
- **Delete** xóa mục đã chọn khỏi lịch sử. Nhấp chuột phải vào mục để ghim hoặc xóa.

Dùng mục **Lệnh** trong cài đặt Modern Run để thêm, sửa hoặc xóa lệnh tùy chỉnh.

### Kiểm tra

Dùng Node.js để chạy các bài kiểm tra bố cục, cài đặt và bản địa hóa từ thư mục gốc của kho mã.

```powershell
node --test Modern_Run_Dialog_UI/Tests/dialog-layout.test.mjs
