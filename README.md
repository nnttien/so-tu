# Sổ Từ

App học từ vựng và luyện đọc **tiếng Anh, tiếng Pháp**, giao diện tiếng Việt. Chạy trên Windows như một phần mềm, hoặc trên trình duyệt. Dữ liệu lưu ngay trên máy và học được khi mất mạng.

![Trang Hôm nay](docs/anh/hom-nay.png)

## Tính năng

**Từ vựng**
- Nhập danh sách từ file CSV, tự nhận tên cột tiếng Việt, Anh, Pháp.
- Ôn theo lịch lặp lại ngắt quãng bằng thuật toán FSRS-5.
- Thẻ hai chiều: từ mới thì nhìn từ nhớ nghĩa, lần sau nhìn nghĩa rồi gõ ra từ. Sai dấu được báo riêng.
- Phát âm từ và câu ví dụ, chọn giọng Anh, Mỹ, Pháp, Canada và tốc độ.

**Bài đọc**
- Dán bài bất kỳ, bấm vào từ hoặc bôi đen cụm từ để ghi nghĩa. Nghĩa hiện màu đỏ ngay cạnh từ.
- Điền từ: app đục lỗ những từ bạn đã ghi nghĩa trong bài để bạn gõ lại.
- Highlight 4 màu, ẩn nghĩa để tự kiểm tra, chỉnh cỡ chữ và nền.
- Từ đã ghi nghĩa tự vào sổ từ vựng kèm câu ví dụ.
- Xuất bài đã ghi chú thành ảnh để ôn trên điện thoại.

**Luyện đề**
- Dán cả bài lẫn câu hỏi, app tự tách và chia đôi màn hình.
- Nhận trắc nghiệm, True/False/Not Given, Yes/No/Not Given, Vrai/Faux, nối và điền từ.
- Đồng hồ đếm ngược hoặc đếm xuôi, tự chỉnh số phút.

**Chung**
- Tiếng Anh và tiếng Pháp tách riêng từ vựng, bài đọc, đề và lịch ôn.
- Sao lưu và khôi phục toàn bộ dữ liệu bằng một file.
- Có bản tối, dùng được trên màn hình điện thoại.

| Bài đọc có ghi nghĩa | Luyện đề chia đôi màn hình |
| --- | --- |
| ![Bài đọc](docs/anh/bai-doc.png) | ![Luyện đề](docs/anh/luyen-de.png) |

<img src="docs/anh/the-tu-dien-thoai.png" alt="Thẻ học từ trên điện thoại" width="260">

## Chạy app

### Trên Windows

Cần Windows 10 trở lên, Microsoft Edge hoặc Google Chrome, và [Git Bash](https://git-scm.com/downloads) để đóng gói.

```sh
sh desktop/build.sh
```

Lệnh trên tạo `dist/SoTu.exe` bằng trình biên dịch C# có sẵn trong Windows. Mở file đó là dùng được.

### Trên trình duyệt

Cần Python 3 (hoặc bất kỳ máy chủ file tĩnh nào).

```sh
python -m http.server 5173 --bind 127.0.0.1 --directory public
```

Mở http://localhost:5173. Mỗi địa chỉ web giữ dữ liệu riêng, nên dữ liệu ở đây không chung với `SoTu.exe`.

## File CSV

Dòng đầu là tên cột. Chỉ cần từ và nghĩa, các cột còn lại có thể bỏ.

```csv
word,meaning,example,ipa,deck
resilient,kiên cường,Small towns proved resilient.,/rɪˈzɪliənt/,IELTS
```

## Công nghệ

- HTML, CSS và JavaScript thuần (ES modules), không framework, không bước build cho phần web.
- IndexedDB để lưu dữ liệu, service worker để mở khi mất mạng, Web Speech API để phát âm.
- C# (.NET Framework có sẵn trong Windows) cho bản desktop: một máy chủ nhỏ chỉ nhận kết nối từ máy này, mở bằng cửa sổ Edge riêng.
- Supabase (Postgres, đăng nhập) cho phần đồng bộ, đang tắt.

## Cấu trúc thư mục

```text
so-tu/
├── public/                    Toàn bộ phần web của app
│   ├── index.html
│   ├── style.css              Màu, chữ và bố cục
│   ├── sw.js                  Mở app khi mất mạng
│   ├── config.js              Địa chỉ Supabase, để trống là chỉ lưu trên máy
│   ├── manifest.webmanifest   Tên và biểu tượng khi cài lên điện thoại
│   ├── icons/
│   │   ├── icon-192.png
│   │   └── icon-512.png
│   └── js/
│       ├── app.js             Khởi động, chuyển trang, từ vựng, học thẻ, cài đặt
│       ├── store.js           Lưu dữ liệu, sao lưu, đồng bộ
│       ├── fsrs.js            Tính lịch ôn
│       ├── csv.js             Đọc và ghi CSV
│       ├── speech.js          Phát âm
│       ├── reader.js          Màn hình bài đọc và ghi nghĩa
│       ├── text.js            Tách từ, gắn ghi chú đúng vị trí
│       ├── cloze.js           Điền từ vào bài đọc
│       ├── picture.js         Xuất bài đọc thành ảnh
│       ├── examview.js        Màn hình luyện đề chia đôi
│       ├── exam.js            Tách đề thành bài đọc và câu hỏi
│       ├── timer.js           Đồng hồ bấm giờ
│       ├── auth.js            Đăng nhập Supabase
│       └── ui.js              Nút, hộp thoại, biểu tượng dùng chung
├── desktop/                   Bản Windows
│   ├── SoTu.cs                Mã nguồn chương trình
│   ├── build.sh               Đóng gói ra dist/SoTu.exe
│   └── sotu.ico
├── supabase/
│   └── schema.sql             Bảng dữ liệu và quyền truy cập
├── docs/
│   ├── DESIGN.md              Quy tắc giao diện
│   ├── TRIEN-KHAI.md          Cách bật đồng bộ và đưa lên Vercel
│   └── anh/                   Ảnh trong README
├── vercel.json                Cấu hình khi đưa lên Vercel
├── .gitattributes
├── .gitignore
└── README.md
```

Thư mục `dist/` được tạo khi đóng gói và không đưa lên GitHub.

## Dữ liệu của bạn

- Bản Windows lưu dữ liệu ở `%LOCALAPPDATA%\SoTu`, không nằm trong file exe hay trong mã nguồn.
- Lưu bản sao ở **Cài đặt > Sao lưu**.
- Giọng đọc tự nhiên của Edge cần mạng. Font chữ tải từ Google Fonts.

## Tình trạng

- [x] Từ vựng, bài đọc, luyện đề, tiếng Pháp, đồng hồ, bản Windows
- [ ] Đăng nhập và đồng bộ giữa các thiết bị: đã viết mã, chưa chạy với Supabase thật ([hướng dẫn](docs/TRIEN-KHAI.md))
- [ ] Nhắc ôn hằng ngày
