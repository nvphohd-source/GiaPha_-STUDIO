# 🏮 Gia Phả Studio — V1.2.17

**Bộ công cụ số hóa Gia Phả toàn diện cho dòng họ Việt**  
*Chạy 100% Offline • Bảo mật dữ liệu cá nhân • Miễn phí vĩnh viễn vì cộng đồng*

- **Phiên bản hiện hành:** `V1.2.17` (Phát hành ngày `10/12/2026`)
- **Hệ điều hành:** Windows 10 / Windows 11 (64-bit)
- **Tác giả:** Nguyễn Văn Phơ
- **Trang tải bản phát hành mới nhất:** [GitHub Releases — V1.2.17](https://github.com/nvphohd-source/GiaPha_-STUDIO/releases/tag/V1.2.17)

---

## 📥 Tải về & Kiểm tra toàn vẹn tệp (`SHA-256`)

Chọn 1 trong 2 phiên bản phù hợp nhu cầu sử dụng (dữ liệu hoàn toàn tương thích nhau):

| Phiên bản | Khuyên dùng cho | Tên tệp phát hành | Dung lượng | Mã kiểm tra `SHA-256` |
| :--- | :--- | :--- | :---: | :--- |
| **Bản Cài đặt (Setup)** | Sử dụng lâu dài trên máy tính cá nhân; có biểu tượng Desktop/Start Menu, tự sao lưu an toàn khi gỡ và hỗ trợ cập nhật ngầm 1 chạm | `GPStudio.Setup.V1.2.17.EXE` | `[~137 MB]` | `[SHA-256: 65d72bea41efc1d06aede3192c7569f3550f07407ea9941a85f9918fb42f51b8]` |
| **Bản Di động (Portable)** | Chạy ngay không cần cài đặt, dễ chép vào USB mang theo; hỗ trợ cập nhật 1 chạm kèm hộp thông báo tiến trình | `GPStudio.Portable.V1.2.17.EXE` | `[~102 MB]` | `[SHA-256: 41b5f713dcddc2caf15d449b11004a80282f19bae0314974ed4f570faf950332]` |

> **Lưu ý khi mở lần đầu trên Windows:** Vì đây là phần mềm miễn phí phi thương mại (chưa mua chứng chỉ ký số trả phí), Windows SmartScreen có thể hiện bảng cảnh báo xanh *"Windows protected your PC"*. Quý vị chỉ cần bấm **More info (Thông tin thêm)** → **Run anyway (Vẫn chạy)** để cài đặt/mở bình thường.

---

## ✨ Có gì mới trong phiên bản V1.2.17

Phiên bản `V1.2.17` tập trung tối đa vào **an toàn cấu trúc phả hệ**, **chuẩn mực văn hóa gia phả Việt Nam** và **bảo vệ dữ liệu 2 lớp chống mất CSDL ngoài ý muốn**:

### 1. Khiên chặn 2 tầng bảo vệ cấu trúc cây Phả hệ (Fix P-0)
- **Công tắc an toàn "Cho phép bổ sung quan hệ" (mặc định TẮT):** Đặt trong *Cấu hình Gia phả* để ưu tiên quy trình nhập chuẩn từ gốc xuống ngọn (*Cha → Mẹ → Con*), hạn chế tối đa thao tác nối nhầm làm vỡ cây.
- **Nâng cấp hộp thoại "Thêm quan hệ" tách 4 thẻ độc lập:** Phân tách rõ `Cha` | `Mẹ` | `Vợ` (hoặc `Chồng`) | `Con cái`, lọc ứng viên chặt chẽ theo đúng Đời, Chi, Giới tính và Phân loại (`Nội tộc`, `Ngoại tộc`, `Con nuôi`, `Dâu`, `Rể`). Hỗ trợ chọn thêm nhiều con cùng lúc và tự động bỏ qua con đã có.
- **Khóa chặn triệt để mọi quan hệ vô lý ở cả Giao diện & Máy chủ:** Chặn vòng lặp huyết thống mọi độ sâu, chặn tự nối chính mình, chặn quá 1 Cha / 1 Mẹ, chặn nối chéo 2 hộ cha mẹ khác nhau, chặn hôn nhân cùng giới / trực hệ / cận huyết 3 đời / thông gia trực hệ, chặn nghịch lý năm sinh–năm mất (vẫn cho phép con di phúc sinh sau năm cha mất tối đa 1 năm), và khóa thao tác sửa giới tính/năm sinh gây phá vỡ quan hệ hiện hữu.
- **Nâng cấp Kiểm toán Phả hệ:** Bổ sung nhóm **"Lỗi quan hệ bất hợp lý (Nghiêm trọng)"** giúp tự động quét và chỉ đích danh các liên kết hỏng từ dữ liệu cũ.

### 2. Chuẩn hóa biên soạn Tiểu sử & Phả ký theo phong tục Việt Nam
- **Phân định chính xác danh vị hôn phối:** Tự động đối chiếu mốc niên đại để nhận diện đúng **Nguyên phối – Kế thất (tục huyền)** kể cả khi cả hai cụ bà đều đã khuất, và gọi trang trọng **Chính thất (bà cả) – Thứ thất (bà hai / bà ba)** cho trường hợp đa thê truyền thống xưa (loại bỏ hoàn toàn chữ khẩu ngữ *"(vợ hai)"*).
- **Tùy chọn "Danh vị hôn phối" linh hoạt:** Cho phép chọn tường minh (*Tự động theo niên đại / Nguyên phối / Kế thất / Thứ thất / Tái hôn*) trên từng liên kết hôn nhân.
- **Phân tách danh sách con theo từng người mẹ:** Trong tiểu sử người chồng có nhiều đời vợ, trình bày rõ con của từng bà theo dòng thời gian; tinh chỉnh câu nối tiểu sử con cái, câu phụng thờ bề trên và câu kết trang nhã cho người mất sớm dưới 50 tuổi (`hưởng dương`).

### 3. Bảo vệ dữ liệu 2 lớp chống mất CSDL khi gỡ cài đặt & Tự chữa lành DB
- **Lớp 1 — Cứu dữ liệu nóng ngay trong trình gỡ cài đặt:** Khi gỡ ứng dụng thật (bỏ qua khi cập nhật ngầm), trình gỡ tự động sao lưu toàn bộ CSDL (`.db`), cấu hình và ảnh đại diện ra thư mục đặt tên trung lập `SaoLuu_GiaPha_AnToan` (nằm ngoài thư mục cài đặt), tránh bị các công cụ dọn rác bên thứ 3 (Revo Uninstaller, IObit Uninstaller, Geek Uninstaller) xóa sạch dữ liệu gia phả.
- **Lớp 2 — Két sắt Auto-Backup xoay vòng & Khôi phục 1 chạm:** Áp dụng cho cả bản **Setup** và **Portable**, tự động sao lưu xoay vòng **5 bản gần nhất** cùng ảnh đại diện vào `Documents\SaoLuu_GiaPha_AnToan\AutoBackup\`. Khi cài lại trên máy mới hoặc thư mục `data/` bị xóa trắng, phần mềm tự động dò thấy và bật hộp thoại **Khôi phục 1 chạm**.
- **Tự làm sạch dữ liệu mồ côi (Self-Healing):** Tự động dọn các liên kết thừa trỏ tới hồ sơ đã xóa khi mở CSDL cũ, xóa tường minh theo Transaction SQLite và lọc chặt khóa ngoại khi khôi phục JSON — khắc phục dứt điểm lỗi chặn lưu ở một số hồ sơ Khởi tổ cũ.

### 4. Chuẩn hóa Form nhập liệu, Giao diện & Trải nghiệm cập nhật
- **Thông báo tiến trình tiếng Việt cho Update bản Portable:** Bổ sung hộp thông báo 3 bước tông giấy dó – đỏ son (đồng bộ với bản Setup) trong quá trình cập nhật 10–15 giây, kèm cơ chế tự hoàn tác nếu tệp bị khóa, không chớp màn hình đen.
- **Bảo toàn 100% thông tin Ngày mất & Giỗ chạp khi bỏ tích "Đã qua đời":** Không xóa trắng dữ liệu ngày giỗ/mộ phần khi bấm nhầm, đồng thời đảm bảo tuyệt đối không rò rỉ lịch giỗ hay huy hiệu liệt sĩ khi đang ở trạng thái *Còn sống*.
- **Gỡ bỏ lỗi hiển thị `"Mộ tại: Nhà thờ họ"`:** Đồng bộ giữa Trang chủ và trang Sự kiện — chỉ hiển thị `"Mộ tại: ..."` khi người dùng thực sự nhập vị trí mộ phần.
- **Tối ưu Form nhập liệu & tương phản màu sắc:** Ẩn mục chọn Vợ/Chồng khi tuổi `< 16` (vẫn hiện khi bỏ trống năm sinh), lọc đích danh theo Chi & Đời đã chọn, và nâng độ tương phản dòng hướng dẫn *Nhánh nữ xuất giá* rõ nét trên cả giao diện Sáng, Giấy dó và Tối.

---

## 🌟 Tính năng cốt lõi của Gia Phả Studio

- **Kết nối huyết thống & Phả đồ trực quan:** Quản lý Phả hệ không giới hạn đời/chi, tự động đánh mã thành viên & STT, xem 4 chế độ Phả đồ (Cây phả hệ, Sơ đồ tư duy, Bảng thống kê, Phả đồ in ấn khổ lớn Vector/PDF), tra cứu danh xưng 3 miền.
- **Tự động hoàn toàn biên soạn sách Gia phả:** Tự động biên soạn **Tiểu sử thành viên**, **Phả ký dòng họ** và **Tộc ước** chuẩn văn phong truyền thống, sẵn sàng xuất in ấn.
- **Gìn giữ nề nếp & Tài chính dòng họ:** Nhắc **Giỗ chạp – Mừng thọ** tự động theo Âm lịch (hỗ trợ chuẩn tháng nhuận 1900–2100), quản lý **Quỹ họ – Suất đinh – Khuyến học – Sổ cho vay – Khóa sổ năm**, tích hợp **Lịch Vạn Niên & Tra cứu Lý số**.
- **An tâm tuyệt đối:** Hoạt động 100% không cần Internet (chỉ dùng mạng khi người dùng bấm kiểm tra bản cập nhật), dữ liệu lưu cục bộ trên máy cá nhân, hỗ trợ sao lưu/khôi phục `.ZIP` và mã hóa bảo mật `AES-256-GCM`.

---

## 🧪 Chất lượng kiểm định (`V1.2.17`)

- Đạt **95 / 95 ca kiểm thử tự động (100% PASSED — 0 FAILED — 0 WARNING)** trên chuỗi 10 giai đoạn chuyên sâu (tương thích ngược CSDL, stress-test 6 đời, lịch Âm–Dương 1900–2100, hiệu năng tìm kiếm & kiểm toán trên 1.500 thành viên, tài chính, mã hóa AES-256-GCM, khiên chặn quan hệ P-0 và két sắt 2 lớp).

---

## 📜 Lịch sử các phiên bản trước

- **V1.2.16:** Việt hóa 100% trình cài đặt NSIS kèm màn hình chào mừng tông giấy dó – đỏ son; bổ sung chế độ cập nhật ngầm 1 chạm kèm hộp thông báo tiến trình tiếng Việt cho bản Setup.
- **V1.2.15:** Hoàn thiện bộ kiểm thử xuyên đêm 8 giai đoạn, chuẩn hóa trường ghi chú tạ thế trung lập (`deathNote`), tối ưu biên soạn tiểu sử/phả ký hàng loạt và Tôn vinh các cụ cao niên.

---

## ❤️ Tác giả & Giấy phép

Phần mềm **Gia Phả Studio** được phát triển và chia sẻ **miễn phí vĩnh viễn** nhằm mục đích gìn giữ cội nguồn, kết nối huyết thống và hỗ trợ các dòng họ Việt số hóa gia phả thuận tiện, an toàn.

- **Tác giả:** Nguyễn Văn Phơ
- **Báo lỗi & góp ý:** Vui lòng mở mục **Issues** trực tiếp trên kho lưu trữ [GitHub GiaPha_-STUDIO](https://github.com/nvphohd-source/GiaPha_-STUDIO/issues).
