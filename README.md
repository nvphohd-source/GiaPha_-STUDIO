# GIA PHẢ STUDIO (GPStudio) — V1.2.15

**Phần mềm Quản lý Gia phả, Phả đồ, Phả ký – Tộc ước, Tài chính Dòng họ & Tra cứu Lý số 100% Offline cho Windows.**  
*Chia sẻ miễn phí 100% vì cộng đồng — Không thu phí, không quảng cáo, bảo mật dữ liệu tuyệt đối trên máy tính cá nhân.*

---

## 1. Điểm mới nổi bật ở phiên bản V1.2.15

- **Sổ Tay Hướng Dẫn Sử Dụng (F1) hoàn toàn mới (12 Chương):** Tái cấu trúc mạch lạc theo đúng trình tự vận hành từ lúc khởi tạo CSDL đến khi in sách đóng gáy; mở đúng chương theo màn hình hoặc hộp thoại đang đứng; hỗ trợ tìm kiếm tiếng Việt không dấu và xuất bản in PDF đóng gáy đối xứng A4.
- **Tìm kiếm tiếng Việt không dấu toàn hệ thống & Nâng cấp "Tìm trong cây...":** Gõ không dấu (ví dụ `"Le Tien Du"`) trả về đầy đủ cả có dấu lẫn không dấu trên mọi phân hệ. Trên cả 4 chế độ Phả đồ (*Sơ đồ cây, Sơ đồ phẳng, Mindmap, Bong bóng*), tự động tô sáng nổi bật, tự trượt tâm màn hình, tự phóng lên `80%` kèm điều hướng `< 1/N >` (`Enter` / `Shift + Enter`).
- **Nhập Ngày giỗ (Âm lịch) mặc định & Quy đổi 2 chiều tức thì:** Ưu tiên nhập **Ngày giỗ (Âm lịch)** trước kèm tùy chọn **Tháng nhuận**, tự động quy đổi 2 chiều tức thì với **Ngày mất (Dương lịch)**.
- **Trường trung lập "Ghi chú bổ sung" & Chuẩn hóa nhận diện Liệt sĩ / Tử sĩ:** Bố trí ngang hàng `50/50` với *Nơi an táng*, tách bạch chuẩn xác `LIỆT SĨ` (`Liệt sĩ / Liệt sỹ`) và `TỬ SĨ` (`Tử sĩ / Tử sỹ`) trên chính hồ sơ thành viên, chấm dứt hoàn toàn việc gắn nhầm nhãn từ tiểu sử cha mẹ.
- **Chủ động biên soạn & Đồng bộ văn bản hàng loạt:** Bổ sung cặp tùy chọn loại trừ **`Cố định tiểu sử`** ↔ **`Tự động soạn tiểu sử`** trên từng hồ sơ và 3 nút biên soạn hàng loạt (*Tiểu sử, Phả ký, Tộc ước*) trong **Hệ thống → Đồng bộ dữ liệu** (tự động bỏ qua các mục đã cố định/khóa).
- **Hoàn thiện giao diện & sửa triệt để lỗi hiển thị:**
  - Đồng nhất trạng thái sống/mất trên bảng **Tôn vinh các cụ cao niên trong họ** (tự làm sạch ngày mất cũ khi chuyển từ *Đã qua đời* về *Còn sống*).
  - Khôi phục nút **`Lịch vạn niên`** bật/tắt 2 lần trên thanh tiêu đề (bấm lần 2 đóng lịch và trả về đúng màn hình & vị trí xuất phát; vô hiệu hóa bấm nhầm trên ô Lịch ngày).
  - Phóng to rõ nét tiêu đề khung `About` & Popup VietQR; trang bìa **Phả ký** bỏ chữ tiền tố *"Nguyên quán"* và in đậm nổi bật địa chỉ dòng họ.
  - Sửa dứt điểm lỗi tooltip kép khi bấm `?`, xóa nhãn mức khuyến học thừa trên Phiếu Thu/Chi và sửa triệt để lỗi khuất danh sách xổ xuống ở *Danh mục Trình độ Văn hóa & Chuyên môn*.

---

## 2. Tính năng cốt lõi

- **Quản lý Phả hệ & Đồng bộ 5 bước:** Chuẩn định danh kép, hỗ trợ đa thê (*Đích – Thứ*), ly hôn/tái giá, con nuôi, mở nhánh ngoại, tự động rà soát 6 nhóm sai lệch, đánh mã thành viên ổn định và xác định Trưởng tộc / Trưởng chi / Người thờ cúng.
- **4 Chế độ Phả đồ & In Vector A4/A3:** *Sơ đồ cây, Sơ đồ phẳng, Mindmap, Bong bóng*; xuất PDF Vector sắc nét (đóng sách theo nhánh hoặc in ghép tấm toàn phả treo Từ đường).
- **Sách Phả ký (10 chương) & Tộc ước (15 mục):** Tự động biên soạn từ dữ liệu thật, xuất Prompt AI kèm JSON số liệu, khóa chương niêm phong và in 2 mặt đối xứng đóng gáy dày.
- **Ngoại phả & Phụ khảo:** Tra cứu danh xưng 3 miền (Bắc – Trung – Nam + thổ ngữ), lịch Giỗ chạp & Tưởng niệm 27/7, Danh sách Mừng thọ 4 bậc (`70–79`, `80–89`, `90–99`, `≥100`), Thống kê gia tộc, Biên niên sử & Phòng trưng bày ảnh.
- **Tài chính Dòng họ minh bạch:** Quản lý Suất đinh, Quỹ Dòng họ, Quỹ Khuyến học, Sổ Cho Vay (khóa chặn vượt tồn quỹ), Khóa sổ năm, xuất Excel (`.xlsx`) & Báo cáo công khai A4 có 3 cột chữ ký.
- **Lịch Vạn Niên & Tra cứu Lý số:** Xem ngày tốt đối chiếu Bát tự, Thần số học, Tứ trụ, Lá số Tử vi & Vận hạn năm (bàn 4×4 + luận giải 12 cung), Phong thủy Bát trạch, Hợp hôn, Đặt tên, Văn khấn Gia tiên, Mượn tuổi & Xông đất; xuất đồng bộ **In A4 / PDF / Text (`.txt`)**.
- **An toàn & Tiện lợi:** Chạy 100% Offline, mã hóa `AES-256-GCM` thông tin nhạy cảm (CCCD/SĐT/Email), phân quyền 4 cấp, sao lưu/khôi phục trọn gói `.ZIP` và **Cập nhật 1 chạm** ngay trong cửa sổ `About`.

---

## 3. Tải về & Kiểm tra toàn vẹn (V1.2.15)

Tải trực tiếp tại mục **[Releases (V1.2.15)](../../releases/latest)** với 2 phiên bản dành cho Windows 10 / Windows 11 (64-bit):

| Phiên bản | Tệp tải về | Dung lượng | Phù hợp cho ai? |
| :--- | :--- | :--- | :--- |
| **Bản Portable (Chạy ngay)** | `GPStudio.Portable.V1.2.14.EXE` | `102 MB` | Không cần cài đặt. Chép vào ổ đĩa hoặc USB mang đi họp họ, mở lên là dùng ngay. |
| **Bản Cài đặt (Installer)** | `GPStudio.Setup.V1.2.14.EXE` | `131 MB` | Cài đặt cố định vào máy tính Windows, tự tạo biểu tượng ngoài màn hình Desktop & Start Menu. |

**Mã kiểm tra toàn vẹn SHA-256:**
- `GPStudio.Portable.V1.2.14.EXE`: `SHA-256: ada5c2801b046bf01aab8e5b2ada924445ede123b53bd31140b92d7af4f0411a`
- `GPStudio.Setup.V1.2.14.EXE`: `SHA-256: 995aa51c1ebe99286d83966b827ab42635af9a314bb738fffd7dbffb4d3ad9be`

---

## 4. Hướng dẫn cài đặt & Kích hoạt nhanh

1. **Vượt cảnh báo Windows SmartScreen lần đầu:** Do phần mềm chia sẻ miễn phí không mua chứng thư số thương mại, lần đầu chạy tệp `.EXE` nếu Windows hiện bảng xanh *Windows protected your PC*, hãy bấm **`More info`** → **`Run anyway`** (xem chi tiết tại tệp `HUONG_DAN_CAI_DAT.txt`).
2. **Trải nghiệm ngay Dữ liệu DEMO:** Tại màn hình kích hoạt, bấm nút **`Điền mã Demo`** (hoặc nhập Username: `demo` / Mã kích hoạt: `ABCDE-ABCDE-ABCDE`).
3. **Nhận Mã bản quyền chính thức (Miễn phí 100%):** Nhắn *Tên dòng họ / Người đăng ký* cho tác giả để nhận mã kích hoạt Offline vĩnh viễn:
   - **Tác giả:** Nguyễn Văn Phơ
   - **Zalo / Điện thoại:** `0976.913.318`
   - **Email:** `nvphohd@gmail.com`


