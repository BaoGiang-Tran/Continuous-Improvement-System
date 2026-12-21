# Tạo lại tool "Sơ đồ phân khu 5S"

## Gửi cho Claude (tài khoản mới)

Đính kèm 2 file:
1. `Tool_so_do_phan_khu_5S.html` – mã nguồn đầy đủ của tool (một file, chạy độc lập)
2. `Huong_dan_tao_lai_tool.md` – file này

Rồi gõ:

> Tạo lại artifact từ file Tool_so_do_phan_khu_5S.html, giữ nguyên mã nguồn, đặt tên "Sơ đồ phân khu 5S". Khai báo capabilities: db và downloads. Đọc file Huong_dan_tao_lai_tool.md để hiểu tool.

## Yêu cầu kỹ thuật khi tạo lại

- Publish file HTML làm `index.html` của một artifact mới, không sửa mã.
- Capabilities cần khai báo: `{"db": {}, "downloads": {}}`
  - `db`: lưu bản vẽ từng nhà máy vào collection `maps`, mỗi document có id là mã nhà máy (TTCA, KSK, TTCS, ATN, NHS, PRS, AGL…), gồm các trường: `code`, `name`, `data` (JSON bản vẽ), `savedAt`, `zones`.
  - `downloads`: xuất PNG, PDF, file sao lưu .json.
- Thư viện ngoài duy nhất: `dxf-parser@1.1.2` (jsDelivr), chỉ tải khi nhập file AutoCAD.

## Tool làm được gì

Tool lập **Sơ đồ phân khu 5S & trách nhiệm quản lý** cho từng nhà máy, xuất ra bản vẽ khổ ngang (1950×1200) gồm: tiêu đề, mặt bằng, bảng phân công quản lý, ghi chú, ngày hiệu lực.

- **Chọn nhà máy**: 7 nhà máy có sẵn + thêm nhà máy khác. Mỗi nhà máy một bản vẽ riêng.
- **Bắt đầu**: từ bản vẽ mẫu (32 zone, 6 khu vực A–E, G), từ trang trống, từ **ảnh bản đồ** (Google Maps) hoặc từ **file AutoCAD .dxf**.
- **Công cụ vẽ**: Zone chữ nhật, Zone đa giác, Đường kẻ (đường xe / lối đi bộ / đường kẻ màu, vẽ theo từng điểm), Đường xe dạng khối, Lối đi bộ, Lối băng qua đường, Chữ, Ranh giới.
- **Ảnh bản đồ**: ảnh nằm trong khung mặt bằng và được in ra; khi có ảnh, zone không tô màu, chỉ viền màu, chữ cùng màu viền.
- **Khu vực**: chữ cái, tên Việt/Anh, quản lý chung, màu (bảng màu có sẵn hoặc màu tùy chọn).
- **Zone**: mã tự sinh (chữ khu vực + số), tên, người phụ trách; kiểm tra thiếu tên, thiếu người phụ trách, trùng mã.
- **Nhập AutoCAD (.dxf)**: chọn layer làm nền, layer làm zone, layer làm đường; hình khép kín thành zone, chữ bên trong thành tên zone; zone mới vào khu tạm "X · CHƯA PHÂN KHU".
- **Lưu**: tự lưu trên trình duyệt + nút Lưu lên hệ thống (db); cảnh báo trước khi ghi đè bản mới hơn.
- **Xuất**: PDF, PNG; sao lưu và mở lại file .json (tab Thông tin).
- Hoàn tác/làm lại, phím tắt (V, Z, P, L, R, W, C, T, B; Delete; mũi tên; Ctrl+D; Ctrl+Z/Y).

## Dữ liệu

Dữ liệu bản vẽ các nhà máy nằm trong artifact cũ, **không tự chuyển sang tài khoản mới**. Trước khi ngừng dùng tài khoản cũ: mở tool, chọn từng nhà máy, vào tab **Thông tin → Tải file sao lưu (.json)**. Ở tool mới: chọn đúng nhà máy → **Mở file sao lưu** → **Lưu**.

## Lịch sử phát triển (tóm tắt)

1. Dựng từ bản vẽ mẫu "5S Zone Layout & Responsibility Map" (PDF).
2. Thêm lưu theo nhà máy, xuất PDF/PNG, kiểm tra dữ liệu, chống ghi đè.
3. Thêm nhập AutoCAD (.dxf).
4. Thêm ảnh bản đồ Google Maps, zone đa giác, đường kẻ vẽ theo điểm; zone viền màu, không tô màu khi có ảnh. (Đã thử nhận diện tự động bằng AI từ ảnh nhưng kết quả chưa đạt nên đã bỏ.)
