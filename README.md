# TÀI LIỆU REVIEW CODE: DỰ ÁN CV CÁ NHÂN (100% HTML & CSS THUẦN)

Tài liệu này giải thích chi tiết bản chất kỹ thuật của từng dòng code trong 2 file `index.html` và `style.css` (phiên bản thuần HTML/CSS, không phụ thuộc thư viện bên ngoài).

---

## PHẦN 1: GIẢI THÍCH TỪNG DÒNG FILE `index.html`

File `index.html` có nhiệm vụ xây dựng **cấu trúc nội dung và ngữ nghĩa (Semantic HTML5)** cho trang CV.

### 1. Khai báo & Cấu hình đầu trang (`<head>`)

*   `<!DOCTYPE html>`: Chỉ thị (không phải thẻ HTML) ép trình duyệt chạy ở chế độ chuẩn HTML5 (*Standards Mode*), ngăn ngừa lỗi sai lệch cách tính kích thước hộp (`box-sizing`).
*   `<html lang="vi">`: Thẻ gốc bao bọc toàn bộ cây DOM. Thuộc tính `lang="vi"` khai báo ngôn ngữ tiếng Việt cho công cụ tìm kiếm (SEO) và trình đọc màn hình (Screen Reader).
*   `<head>`: Thẻ chứa siêu dữ liệu (Metadata) cấu hình cho trình duyệt, không hiển thị nội dung trực tiếp ra màn hình.
*   `<meta charset="UTF-8">`: Quy định bảng mã ký tự UTF-8 để hiển thị đầy đủ tiếng Việt có dấu, tránh lỗi font.
*   `<meta name="viewport" content="width=device-width, initial-scale=1.0">`: Ép chiều rộng khung nhìn của trang web bằng đúng chiều rộng thực tế của màn hình thiết bị (`device-width`) với tỷ lệ thu phóng 100% (`1.0`).
*   `<title>CV - Vũ Minh Tuân</title>`: Thiết lập tiêu đề hiển thị trên thanh tab của trình duyệt.
*   `<link rel="stylesheet" href="style.css">`: Liên kết file HTML với file `style.css` nằm cùng thư mục để áp dụng giao diện.
*   `</head>`: Đóng khu vực cấu hình đầu trang.

### 2. Khung giấy & Phần đầu CV (`<body>`, `.cv-page`, `<header>`)

*   `<body>`: Thẻ chứa toàn bộ nội dung hiển thị trực quan cho người dùng.
*   `<div class="cv-page">`: Thẻ khối (Block-level) dùng làm khung bao bọc (wrapper) toàn bộ nội dung CV, mô phỏng tờ giấy A4 nằm giữa màn hình.
*   `<header class="top-box">`: Thẻ ngữ nghĩa HTML5 đánh dấu phần đầu giới thiệu của CV. Gắn `class="top-box"` để dùng Flexbox xếp ảnh và chữ nằm ngang hàng.
*   `<img src="image1.png" alt="Ảnh đại diện" class="avatar">`: Thẻ tự đóng dùng để hiển thị hình ảnh. `src` trỏ đường dẫn tương đối tới file ảnh `image1.png` cùng thư mục; `alt` là văn bản thay thế hiển thị khi ảnh lỗi hoặc dành cho người khiếm thị.
*   `<div class="user-info">`: Khối gom nhóm toàn bộ phần văn bản bên phải thành **một phần tử con duy nhất** của `<header>`, giúp Flexbox không bị xếp dàn hàng ngang lộn xộn từng dòng chữ.
*   `<h1>Vũ Minh Tuân</h1>`: Tiêu đề cấp 1 — quan trọng nhất và duy nhất trên toàn trang, dùng để nhấn mạnh họ tên ứng viên.
*   `<p class="job">Intern Dev</p>`: Thẻ đoạn văn hiển thị vị trí ứng tuyển. Gắn `class="job"` để bên CSS vẽ đường kẻ ngang phân cách bên dưới.
*   `<p class="line">`: Thẻ đoạn văn đại diện cho một hàng thông tin liên hệ nằm ngang.
*   `<span>`: Thẻ nội dòng (Inline-level) dùng để khóa chặt từng cặp **[Nhãn + Giá trị]** thành một cụm thống nhất, tránh việc nhãn bị tách rời khỏi nội dung khi Flexbox chia khoảng cách (`gap`) hoặc rớt dòng.
*   `<span><strong>Ngày sinh:</strong> 30/10/2004</span>`: Cụm thông tin ngày sinh; thẻ `<strong>` giúp in đậm nhãn và nhấn mạnh tầm quan trọng của tiêu đề mục.
*   `<span><strong>SĐT:</strong> 0979972408</span>`: Cụm thông tin số điện thoại.
*   `<span><strong>Email:</strong> tuanhc123412@gmail.com</span>`: Cụm thông tin địa chỉ email.
*   `</p>`: Đóng hàng thông tin liên hệ thứ nhất.
*   `<p class="line">`: Mở hàng thông tin liên hệ thứ hai.
*   `<span><strong>Giới tính:</strong> Nam</span>`: Cụm thông tin giới tính.
*   `<span><strong>Địa chỉ:</strong> CT15, Greenpark, Khu đô thị Việt Hưng, Long Biên, Hà Nội</span>`: Cụm thông tin địa chỉ cư trú.
*   `</p>`: Đóng hàng thông tin liên hệ thứ hai.
*   `<p class="line">`: Mở hàng thông tin liên hệ thứ ba.
*   `<span><strong>Facebook:</strong> https://facebook.com</span>`: Cụm thông tin đường dẫn mạng xã hội.
*   `</p>`: Đóng hàng thông tin liên hệ thứ ba.
*   `</div>`: Đóng khối `.user-info`.
*   `</header>`: Đóng khu vực đầu trang `.top-box`.

### 3. Các chuyên mục nội dung chính (`<section>`)

#### Mục 1: Mục tiêu nghề nghiệp
*   `<section>`: Thẻ ngữ nghĩa HTML5 chia tài liệu thành từng chuyên mục nội dung độc lập.
*   `<h2>MỤC TIÊU NGHỀ NGHIỆP</h2>`: Tiêu đề cấp 2 của chuyên mục, nằm trực tiếp trong `<section>` để thanh nền màu xám kéo dài sát 2 mép giấy.
*   `<div class="content">`: Khối chứa nội dung chi tiết, dùng để thụt lề trái/phải đồng đều cho tất cả các mục.
*   `<p>Là một sinh viên...</p>`: Thẻ đoạn văn mô tả tổng quan bản thân.
*   `<p><strong>Mục tiêu dài hạn:</strong></p>`: Tiêu đề in đậm nhấn mạnh mục tiêu dài hạn.
*   `<ul>`: Thẻ tạo danh sách không thứ tự (hiển thị dấu chấm tròn đầu dòng).
*   `<li>Xây dựng sự nghiệp...</li>`: Thẻ đại diện cho từng mục liệt kê bên trong danh sách `<ul>`.
*   `</ul>`: Đóng danh sách mục tiêu dài hạn.
*   `<p><strong>Mục tiêu ngắn hạn:</strong></p>`: Tiêu đề in đậm nhấn mạnh mục tiêu ngắn hạn.
*   `<ul>` ... `<li>Thành công gia nhập...</li>` ... `</ul>`: Danh sách liệt kê mục tiêu ngắn hạn.
*   `</div>`: Đóng khối `.content`.
*   `</section>`: Đóng chuyên mục Mục tiêu nghề nghiệp.

#### Mục 2: Học vấn
*   `<section>` & `<h2>HỌC VẤN</h2>`: Mở chuyên mục và tiêu đề Học vấn.
*   `<div class="content row">`: Gắn đồng thời **2 class**: `content` (thụt lề trái phải) và `row` (kích hoạt Flexbox xếp 2 cột nằm ngang).
*   `<span class="time">2022 - 2026</span>`: Cột bên trái hiển thị mốc thời gian.
*   `<p><strong>Học viện Nông Nghiệp Việt Nam | ...</strong></p>`: Cột bên phải hiển thị thông tin trường và chuyên ngành in đậm.
*   `</div>` & `</section>`: Đóng khối nội dung và chuyên mục Học vấn.

#### Mục 3: Kinh nghiệm làm việc
*   `<section>` & `<h2>KINH NGHIỆM LÀM VIỆC</h2>`: Mở chuyên mục và tiêu đề Kinh nghiệm.
*   `<div class="content row">`: Kích hoạt bố cục 2 cột ngang hàng.
*   `<span class="time">2022 - 2024</span>`: Cột thời gian bên trái.
*   `<div>`: Khối bọc 2 đoạn văn bên phải thành **1 cột duy nhất** để nằm ngang hàng với cột `.time`.
*   `<p><strong>Minh Khôi Education | <em>Giảng viên, gia sư môn Toán</em></strong></p>`: Dùng `<strong>` in đậm tên đơn vị và `<em>` để nhấn mạnh in nghiêng chức danh.
*   `<p>Có kinh nghiệm chuyên môn về môn Toán học</p>`: Đoạn văn mô tả chi tiết công việc.
*   `</div>`, `</div>`, `</section>`: Đóng lần lượt khối cột phải, khối `.content row` và chuyên mục Kinh nghiệm.

#### Mục 4: Người giới thiệu
*   `<section>` & `<h2>NGƯỜI GIỚI THIỆU</h2>`: Mở chuyên mục và tiêu đề Người giới thiệu.
*   `<div class="content">`: Khối nội dung thụt lề chuẩn (chỉ có 1 cột nên không dùng class `row`).
*   `<p><strong>Anh Đăng Văn Huy</strong></p>`: Tên người giới thiệu in đậm.
*   `<p>Develop - Tập đoàn Paraline Software</p>`: Chức vụ và tên công ty.
*   `<p>Email: huydv.paraline@gmail.com</p>`: Thông tin liên hệ người giới thiệu.
*   `</div>` & `</section>`: Đóng khối nội dung và chuyên mục Người giới thiệu.

#### Mục 5: Sở thích
*   `<section>` & `<h2>SỞ THÍCH</h2>`: Mở chuyên mục và tiêu đề Sở thích.
*   `<div class="content row">`: Tái sử dụng class `row` để xếp 2 danh sách `<ul>` bên trong thành **2 cột song song**.
*   `<ul><li>Nghe nhạc</li><li>Đi du lịch</li></ul>`: Cột danh sách sở thích thứ nhất.
*   `<ul><li>Chơi game</li></ul>`: Cột danh sách sở thích thứ hai.
*   `</div>` & `</section>`: Đóng khối nội dung và chuyên mục Sở thích.

### 4. Chân trang & Kết thúc tài liệu (`<footer>`)

*   `<footer>© topcv.vn</footer>`: Thẻ ngữ nghĩa HTML5 đánh dấu phần chân trang chứa thông tin nguồn/bản quyền.
*   `</div>`: Đóng khung giấy `.cv-page`.
*   `</body>`: Đóng phần thân trang web.
*   `</html>`: Đóng toàn bộ tài liệu HTML.

---

## PHẦN 2: GIẢI THÍCH TỪNG DÒNG FILE `style.css`

File `style.css` quyết định **bố cục, màu sắc, khoảng cách và kích thước** cho các phần tử HTML.

### 1. Reset CSS & Khung trang tổng thể

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```
*   `*`: Bộ chọn toàn cục (Universal Selector), áp dụng cho mọi thẻ HTML.
*   `margin: 0;`: Xóa sạch lề ngoài mặc định của trình duyệt để tránh sai lệch hiển thị giữa các trình duyệt khác nhau.
*   `padding: 0;`: Xóa sạch lớp đệm trong mặc định của trình duyệt (như ở thẻ `<ul>`, `<body>`).
*   `box-sizing: border-box;`: Ép trình duyệt tính kích thước `width` và `height` **bao gồm cả `padding` và `border` nằm gọn bên trong**, giúp khối không bị phình to làm vỡ bố cục.

```css
body {
    font-family: Arial, sans-serif;
    background-color: #e9ecef;
    color: #333;
    line-height: 1.6;
    padding: 30px 15px;
}
```
*   `font-family: Arial, sans-serif;`: Chọn font chữ không chân Arial; nếu máy người dùng không có sẽ dùng font không chân mặc định (`sans-serif`).
*   `background-color: #e9ecef;`: Tô nền tổng thể màu xám nhạt để làm nổi bật tờ CV màu trắng ở giữa.
*   `color: #333;`: Đặt màu chữ mặc định là xám đậm (dịu mắt hơn màu đen tuyệt đối `#000`).
*   `line-height: 1.6;`: Thiết lập chiều cao mỗi dòng bằng `1.6` lần cỡ chữ giúp văn bản thoáng, dễ đọc.
*   `padding: 30px 15px;`: Tạo khoảng đệm trên/dưới `30px` và trái/phải `15px` quanh mép màn hình.

```css
.cv-page {
    max-width: 850px;
    margin: 0 auto;
    background-color: #fff;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    padding-bottom: 30px;
}
```
*   `max-width: 850px;`: Giới hạn chiều rộng tối đa của tờ CV là `850px` trên màn hình lớn, nhưng vẫn tự động co lại nếu mở trên màn hình nhỏ.
*   `margin: 0 auto;`: Căn giữa khối CV ra chính giữa màn hình (`0` trên/dưới, `auto` tự chia đều khoảng trống trái/phải).
*   `background-color: #fff;`: Tô nền màu trắng cho tờ giấy CV.
*   `box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);`: Đổ bóng mờ (lệch ngang `0`, lệch dọc `4px`, độ nhòe `12px`, màu đen mờ 10%) tạo hiệu ứng tờ giấy nổi trên nền xám.
*   `padding-bottom: 30px;`: Tạo khoảng trống `30px` ở cạnh đáy tờ CV.

2. Phần đầu CV (.top-box, .avatar, .user-info)

css .top-box { display: flex; align-items: center; padding: 40px 50px 25px; gap: 35px; } 
• display: flex;: Kích hoạt Flexbox để xếp .avatar và .user-info nằm ngang hàng nhau.
• align-items: center;: Căn giữa ảnh đại diện và khối chữ theo chiều dọc (trục phụ).
• padding: 40px 50px 25px;: Viết tắt 3 giá trị: Trên 40px - Trái/Phải 50px - Dưới 25px.
• gap: 35px;: Tạo khoảng cách 35px chính xác giữa ảnh đại diện và khối thông tin chữ.
css .avatar { width: 145px; height: 145px; border-radius: 50%; object-fit: cover; background-color: #ddd; } 
• width: 145px; & height: 145px;: Khóa kích thước ảnh thành hình vuông 145x145px.
• border-radius: 50%;: Bo cong 4 góc 50% để biến hình vuông thành hình tròn tuyệt đối.
• object-fit: cover;: Giữ nguyên tỷ lệ gốc của ảnh, phóng to/cắt gọn phần rìa cho vừa khung tròn mà không làm méo hay dẹt khuôn mặt.
• background-color: #ddd;: Màu nền xám giữ chỗ trong trường hợp chưa chèn file ảnh thật.
css .user-info { flex: 1; } 
• flex: 1;: Cho phép khối .user-info tự động giãn ra chiếm toàn bộ phần chiều ngang còn thừa bên cạnh ảnh đại diện.

3. Tên, Chức danh & Thông tin liên hệ (h1, .job, .line)

css h1 { font-size: 32px; color: #213547; } 
• font-size: 32px;: Đặt cỡ chữ lớn nhất trang cho họ tên ứng viên.
• color: #213547;: Tô màu xanh đen trầm hiện đại.
css .job { font-size: 16px; font-weight: bold; color: #555; padding-bottom: 10px; margin-bottom: 15px; border-bottom: 1px solid #d1d5db; } 
• font-size: 16px; & font-weight: bold;: Cỡ chữ bằng một nửa tên chính và in đậm để phân cấp thông tin.
• color: #555;: Màu xám trung tính, dịu hơn màu của h1.
• padding-bottom: 10px;: Tạo khoảng thở 10px từ chân chữ xuống đường kẻ ngang.
• margin-bottom: 15px;: Đẩy cụm thông tin liên hệ bên dưới lùi xa đường kẻ ngang 15px.
• border-bottom: 1px solid #d1d5db;: Kẻ đường viền dưới dày 1px, nét liền (solid), màu xám nhạt.
css .line { display: flex; flex-wrap: wrap; gap: 20px; font-size: 13.5px; margin-bottom: 6px; } 
• display: flex;: Xếp các cụm <span> nằm ngang hàng trên một dòng.
• flex-wrap: wrap;: Cho phép các cụm <span> tự động rớt xuống dòng dưới nếu dòng quá dài, tránh tràn khung.
• gap: 20px;: Tạo khoảng cách 20px đều nhau giữa các cụm thông tin.
• font-size: 13.5px;: Cỡ chữ nhỏ gọn cho thông tin liên hệ.
• margin-bottom: 6px;: Khoảng cách 6px giữa các hàng thông tin.
css .line strong { color: #1f2937; } 
• .line strong: Bộ chọn con cháu, chỉ nhắm vào thẻ <strong> (các nhãn như Ngày sinh:, SĐT:, Email:) nằm bên trong .line.
• color: #1f2937;: Tô màu xám than đậm giúp phần nhãn nổi bật rõ nét hơn phần giá trị thông tin phía sau.

4. Các mục nội dung chính (section, h2, .content)

css section { margin-bottom: 20px; } 
• margin-bottom: 20px;: Tạo khoảng cách 20px tách biệt giữa các chuyên mục lớn.
css h2 { background-color: #f3f4f6; color: #2c3e50; text-align: center; font-size: 17px; padding: 8px 0; margin-bottom: 15px; } 
• background-color: #f3f4f6;: Tô nền xám nhạt. Vì .cv-page không có padding ngang và h2 là thẻ block (rộng 100%) nên dải nền này kéo dài chạm sát 2 mép giấy.
• color: #2c3e50;: Màu chữ xanh than đậm.
• text-align: center;: Căn chữ tiêu đề vào chính giữa thanh ngang.
• font-size: 17px;: Cỡ chữ tiêu đề mục.
• padding: 8px 0;: Tạo độ dày trên/dưới 8px cho thanh nền xám (0 ở hai bên).
• margin-bottom: 15px;: Đẩy phần nội dung bên dưới lùi xuống 15px.
css .content { padding: 0 55px; font-size: 14px; } 
• padding: 0 55px;: Thụt lề trái và phải 55px cho toàn bộ nội dung bên dưới tiêu đề, giúp chữ nằm gọn vào trong lòng tờ giấy.
• font-size: 14px;: Cỡ chữ chuẩn của phần nội dung văn bản.
css .content p { margin-bottom: 5px; } 
• .content p: Chọn thẻ <p> bên trong .content, tạo khoảng cách dưới 5px giữa các đoạn văn (do đã reset margin: 0 ở đầu file).
css .content ul { margin-left: 20px; margin-bottom: 8px; } 
• margin-left: 20px;: Đẩy danh sách <ul> thụt vào 20px để các dấu chấm tròn đầu dòng nằm thẳng hàng với lề chữ (bù lại phần margin: 0 đã reset ở đầu file).
• margin-bottom: 8px;: Tạo khoảng trống 8px phía dưới danh sách.

5. Bố cục 2 cột & Chân trang (.row, .time, footer)

css .row { display: flex; gap: 60px; } 
• display: flex;: Xếp cột thời gian bên trái và cột nội dung bên phải nằm ngang hàng nhau.
• gap: 60px;: Tạo khoảng cách 60px giữa 2 cột.
css .time { width: 120px; flex-shrink: 0; color: #444; } 
• width: 120px;: Cố định chiều rộng cột thời gian là 120px.
• flex-shrink: 0;: Cấm Flexbox tự động bóp hẹp cột thời gian lại khi nội dung cột bên phải quá dài.
• color: #444;: Màu chữ xám đậm cho mốc thời gian.
css footer { text-align: right; padding: 20px 30px 0 0; font-size: 12px; color: #777; } 
• text-align: right;: Căn dòng bản quyền sát về bên phải.
• padding: 20px 30px 0 0;: Viết tắt 4 cạnh theo chiều kim đồng hồ: Trên 20px - Phải 30px - Dưới 0 - Trái 0.
• font-size: 12px; & color: #777;: Cỡ chữ nhỏ và màu xám nhạt cho thông tin chân trang.
