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
