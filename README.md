# GIA PHẢ STUDIO (GPStudio) — V1.2.16

**Phần mềm Quản lý Gia phả, Phả đồ, Phả ký – Tộc ước, Tài chính Dòng họ & Tra cứu Lý số 100% Offline cho Windows.**  
*Chia sẻ miễn phí 100% vì cộng đồng — Không thu phí, không quảng cáo, bảo mật dữ liệu tuyệt đối trên máy tính cá nhân.*

---

## 1. Điểm mới & Cải tiến nổi bật ở phiên bản V1.2.16

Phiên bản **V1.2.16** kế thừa toàn bộ tính năng lớn của `V1.2.15` *(Sổ Tay Hướng Dẫn 12 chương `F1`, tìm kiếm tiếng Việt không dấu, quy đổi Âm–Dương 2 chiều, trường trung lập Ghi chú bổ sung & biên soạn hàng loạt)* và tập trung siết chặt độ chính xác nghiệp vụ, kế toán và bảo mật sau đợt kiểm thử chuyên sâu 8 giai đoạn:

- **Chuẩn hóa Lịch Giỗ ngày 30 vào tháng thiếu & Sự kiện Dương lịch:** Tự động quy chiếu ngày giỗ `30 Âm lịch` sang ngày `29` trong các năm có tháng thiếu 29 ngày *(kèm chú thích rõ ràng)*, hỗ trợ chính xác cờ tháng nhuận (`death_lunar_leap`) và hiển thị đầy đủ các sự kiện tùy chỉnh Dương lịch thường niên.
- **Đồng bộ tự động Suất đinh ↔ Quỹ Dòng họ & Giao dịch nguyên tử:** Thu suất đinh 1 chạm hoặc cập nhật phiếu suất đinh tự động sinh/đồng bộ phiếu thu sang **Quỹ Dòng họ** kèm khóa chống sửa/xóa chéo gây lệch sổ; giữ nguyên nghĩa vụ suất đinh cho Nam Nội tộc (vẫn loại trừ Dâu/Rể ly hôn/tái giá); bọc giao dịch SQLite (`Transaction`) cho luồng Import JSON & Sổ Cho Vay.
- **Tăng độ chuẩn xác Phả hệ, Phả ký & Tiểu sử:** Tách rạch ròi STT sinh khỏi Bước 2 đồng bộ thế hệ/mã (bảo toàn 100% hộ đã khóa STT, hộ đa thê và hộ thiếu năm sinh); ưu tiên danh hiệu vinh danh **Liệt sĩ / Tử sĩ** trong Phả ký & bảo toàn chữ **"nhuận"** trong tiểu sử tự động.
- **Đồng nhất Lý Số & Cải thiện Tương thích ngược CSDL cũ:** Thống nhất Trụ Giờ **Dạ Tý (`23:00–23:59`)** giữa Tab Tứ Trụ Bát Tự và Tab Lịch Vạn Niên; sửa thứ tự tự động nâng cấp & tự chữa lành `member_type` khi khôi phục các bản sao lưu CSDL từ phiên bản rất cũ (`V1.2.05–V1.2.10`).
- **Siết chặt Bảo mật, Phân quyền & Hiệu năng:** Chặn tuyệt đối truy cập tệp ngoài thư mục lưu trữ ảnh (`Path Traversal`), thu hồi triệt để token ghi nhớ đăng nhập sau khi Đăng xuất/Đổi mật khẩu, đồng nhất quyền khóa mục **Tộc ước** với **Phả ký**, bảo toàn dấu che mờ `****` trên SĐT/CCCD cho Khách xem & Thủ quỹ, giải phóng bộ nhớ WebAssembly (`stmt.free()`) an toàn và xóa tooltip kép trên nút thu gọn Sidebar.

---

## 2. Tính năng cốt lõi

- **Quản lý Phả hệ & Đồng bộ 5 bước:** Chuẩn định danh kép, hỗ trợ đa thê (*Đích – Thứ*), ly hôn/tái giá, con nuôi, mở nhánh ngoại, tự động rà soát 6 nhóm sai lệch, đánh mã thành viên ổn định và xác định Trưởng tộc / Trưởng chi / Người thờ cúng.
- **4 Chế độ Phả đồ & In Vector A4/A3:** *Sơ đồ cây, Sơ đồ phẳng, Mindmap, Bong bóng*; xuất PDF Vector sắc nét (đóng sách theo nhánh hoặc in ghép tấm toàn phả treo Từ đường).
- **Sách Phả ký (10 chương) & Tộc ước (15 mục):** Tự động biên soạn từ dữ liệu thật, xuất Prompt AI kèm JSON số liệu, khóa chương niêm phong và in 2 mặt đối xứng đóng gáy dày.
- **Ngoại phả & Phụ khảo:** Tra cứu danh xưng 3 miền (Bắc – Trung – Nam + thổ ngữ), lịch Giỗ chạp & Tưởng niệm 27/7, Danh sách Mừng thọ 4 bậc (`70–79`, `80–89`, `90–99`, `≥100`), Thống kê gia tộc, Biên niên sử & Phòng trưng bày ảnh.
- **Tài chính Dòng họ minh bạch:** Quản lý Suất đinh đồng bộ Quỹ Dòng họ, Quỹ Khuyến học, Sổ Cho Vay (khóa chặn vượt tồn quỹ), Khóa sổ năm, xuất Excel (`.xlsx`) & Báo cáo công khai A4 có 3 cột chữ ký.
- **Lịch Vạn Niên & Tra cứu Lý số:** Xem ngày tốt đối chiếu Bát tự, Thần số học, Tứ trụ, Lá số Tử vi & Vận hạn năm (bàn 4×4 + luận giải 12 cung), Phong thủy Bát trạch, Hợp hôn, Đặt tên, Văn khấn Gia tiên, Mượn tuổi & Xông đất; xuất đồng bộ **In A4 / PDF / Text (`.txt`)**.
- **An toàn & Tiện lợi:** Chạy 100% Offline, mã hóa `AES-256-GCM` thông tin nhạy cảm (CCCD/SĐT/Email), phân quyền 4 cấp, sao lưu/khôi phục trọn gói `.ZIP`, Sổ Tay Hướng Dẫn 12 chương (`F1`) và **Cập nhật 1 chạm** ngay trong cửa sổ `About`.

---

## 3. Tải về & Kiểm tra toàn vẹn (V1.2.16)

Tải trực tiếp tại mục **[Releases (V1.2.16)](../../releases/latest)** với 2 phiên bản dành cho Windows 10 / Windows 11 (64-bit):

| Phiên bản | Tên tệp | Dung lượng | Đặc điểm |
| :--- | :--- | :---: | :--- |
| **Portable (Chạy ngay)** | `GPStudio.Portable.V1.2.16.EXE` | `102 MB` | Không cần cài đặt, chép vào thư mục riêng hoặc USB chạy ngay. |
| **Installer (Cài đặt)** | `GPStudio.Setup.V1.2.16.EXE` | `136 MB` | Cài đặt cố định vào Windows, tự tạo lối tắt Desktop & Start Menu. |

**Mã kiểm tra toàn vẹn `SHA-256`:**
- `GPStudio.Portable.V1.2.16.EXE`: `SHA-256: 26a255333105f6364c0e31a191286615875d7498273e6a892aff24762d7fab7f`
- `GPStudio.Setup.V1.2.16.EXE`: `SHA-256: bcbe72b8f0fbb6d4ce098a64b2ff328d42cec976c35753625e3b942383898035`

---

## 4. Hướng dẫn cài đặt & Kích hoạt nhanh

1. **Vượt cảnh báo Windows SmartScreen lần đầu:** Do phần mềm chia sẻ miễn phí không mua chứng thư số thương mại, lần đầu chạy tệp `.EXE` nếu Windows hiện bảng xanh *Windows protected your PC*, hãy bấm **`More info`** → **`Run anyway`** (xem chi tiết tại tệp `HUONG_DAN_CAI_DAT.txt`).
2. **Trải nghiệm ngay Dữ liệu DEMO:** Tại màn hình kích hoạt, bấm nút **`Điền mã Demo`** (hoặc nhập Username: `demo` / Mã kích hoạt: `ABCDE-ABCDE-ABCDE`).
3. **Nhận Mã bản quyền chính thức (Miễn phí 100%):** Nhắn *Tên dòng họ / Người đăng ký* cho tác giả để nhận mã kích hoạt Offline vĩnh viễn:
   - **Tác giả:** Nguyễn Văn Phơ
   - **Zalo / Điện thoại:** `0976.913.318`
   - **Email:** `nvphohd@gmail.com`
   - 
