# S10-B01 [Dễ] Khởi tạo dự án, nhúng phông và bộ nhận diện cho trang Ô Mưa Phùn

- Mức độ: Dễ (EASY) · Thời gian dự kiến: 15 phút · Mức AI: AI-0 (tự làm, không nhờ AI viết mã, không nhờ AI tìm lỗi)
- Kiến thức: thẻ `link` nối CSS, Google Fonts, danh sách phông dự phòng; `box-sizing: border-box`; `rem` (Session 05 Lesson 01, 04; Session 07 Lesson 01, 02)

Tệp phát: `S10_B01.zip`, giải nén rồi mở thư mục `S10_B01/bai_01` (link tải gắn trên LMS)

## 1. Bối cảnh

Ô Mưa Phùn là cửa hàng trực tuyến nhỏ của hai cựu sinh viên, bán ô, áo mưa và đồ đi mưa, giao tới các ký túc xá quanh trường. Mùa mưa tới, hai anh muốn làm trang chủ mới. Người thiết kế đã bàn giao bản vẽ, một bạn khác đã viết xong HTML. Việc của bạn ở bài này: nối tệp CSS, nhúng phông và đặt màu, phông chung cho cả trang. Cửa hàng, sản phẩm, giá, địa chỉ đều là hư cấu.

## 2. Bạn nhận được

- `starter/index.html`: trang đủ nội dung và tên lớp, chưa có CSS. Trong `head` có một dòng chú thích đánh dấu chỗ đặt các thẻ `link`.
- `ban_giao_thiet_ke/thiet_ke.md`: bản bàn giao của người thiết kế (bảng màu, phông, khoảng cách, cách xếp từng vùng). Chỉ đọc.
- `ban_giao_thiet_ke/images/`: 8 ảnh sản phẩm (480 x 360).
- `kiem_tra.py`: script tự kiểm. Thư mục `cong_cu` nằm cạnh thư mục `bai_01` là công cụ của script: không sửa, không di chuyển.
- `mau/chang_1_390.png`: ảnh mẫu kết quả.

## 3. Việc cần làm

1. Trong `starter`, tạo thư mục `css` và tệp `css/style.css`. Chép cả thư mục `images` (8 ảnh) từ `ban_giao_thiet_ke` vào `starter`.
2. Trên Google Fonts, chọn Quicksand độ đậm 700 và Mulish độ đậm 400, 700 (mục 2 của `thiet_ke.md`). Thay dòng chú thích trong `head` của `index.html` bằng ba thẻ `link`: hai thẻ kết nối trước, một thẻ nhúng.
3. Thêm thẻ `link` nối `css/style.css`, đặt sau cùng (sau ba thẻ của phông).
4. Trong `css/style.css`, viết ba quy tắc theo ba dòng đầu của mục 4 trong `thiet_ke.md`: `*`, `body`, `h1, h2, h3`. Cỡ chữ của thân trang ghi `1rem`.

Cây thư mục sau khi làm:

```text
starter/
  index.html
  css/
    style.css
  images/
    o-gap-may-xam.png ... tui-chong-nuoc-dien-thoai.png   (8 tệp)
```

## 4. Kết quả mong đợi

- Mở trang: nền xanh xám rất nhạt, không còn khoảng trắng 8 px quanh trang (lề mặc định của `body` đã về 0), tiêu đề màu xanh mưa.
- Mọi thứ vẫn xếp dọc một cột như trang chưa có CSS: menu là danh sách có dấu chấm, tám thẻ chồng lên nhau, mỗi ảnh hiện đúng 480 px nên ở 390 px trang còn cuộn ngang. Bài này chỉ làm phần nhận diện, chưa dàn trang, nên như vậy là đúng.
- `python kiem_tra.py 1` báo mọi mục đạt.

Ở điện thoại (390 px):

![Kết quả mẫu, 390 px](mau/chang_1_390.png)

## 5. Tự kiểm trước khi nộp

1. Chạy `python kiem_tra.py 1`. Script đọc `starter/index.html` và `starter/css/style.css`, in "Đạt" hoặc "Chưa đạt" cho từng mục kèm dòng cần xem lại.
2. Gửi `index.html` tới trình kiểm W3C (`https://validator.w3.org/nu/`, chọn "file upload") và `css/style.css` tới trình kiểm CSS (`https://jigsaw.w3.org/css-validator/`, chọn "by file upload"): không lỗi.
3. Mở trang, F12, thẻ Elements, ngăn Computed: chọn một tiêu đề, xem mục Rendered Fonts có Quicksand.

Cách mở Terminal để chạy script:

1. VS Code: File > Open Folder, chọn thư mục `bai_01`.
2. Chọn Terminal > New Terminal.
3. Gõ lệnh rồi Enter. Windows báo không có `python` thì thử `py kiem_tra.py 1`; macOS thử `python3 kiem_tra.py 1`.

Lỗi thường gặp:

- Chép từng ảnh vào thẳng `starter` thay vì vào `starter/images`: trang mất ảnh, mục "Có thư mục images chứa đủ 8 ảnh sản phẩm" chưa đạt.
- Thẻ nhúng phông đặt sau thẻ nối `style.css`.
- Gõ sai tên phông (`Mullish`): khai báo vẫn hợp lệ nên trình duyệt lặng lẽ dùng Arial. Script báo ở mục "Tên phông web trong font-family trùng tên họ trong mã nhúng".

## 6. Nộp bài

Đẩy thư mục bài lên kho GitHub tên `[Tên lớp]_IT104_S10_B01` (ví dụ `CNTT1_IT104_S10_B01`). Ở gốc kho có thư mục `starter` gồm `index.html`, `css/style.css`, `images/`. Dán link kho vào ô nộp bài trên LMS. Mở kho công khai hoặc cấp quyền xem cho giảng viên.
