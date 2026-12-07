# GIA PHẢ STUDIO V1.2.11
**Phần mềm Gia Phả Điện Tử & Quản Lý Dòng Họ Ngoại Tuyến (100% Offline trên Windows)**

> **Tinh thần chia sẻ cộng đồng:** Gia Phả Studio được xây dựng với tâm huyết gìn giữ cội nguồn và chia sẻ **hoàn toàn miễn phí** tới bạn bè, các dòng họ trong xã và cộng đồng yêu thích văn hóa gia phả Việt Nam. Phần mềm **không kinh doanh, không thu phí** dưới mọi hình thức.

---

## 1. Tính năng nổi bật
- **Quản lý Phả hệ & Quan hệ phức tạp:** Hỗ trợ đầy đủ Nội tộc, Ngoại tộc, Dâu/Rể, Con nuôi, đa thê (quy tắc Trọng Đích / Theo năm sinh), ly hôn – tái hôn – tái giá và chỉ định người thừa tự, cúng giỗ.
- **4 chế độ Phả đồ & In ấn Vector:** Sơ đồ Cây, Sơ đồ Phẳng, Mindmap, Bong bóng; hỗ trợ in sách A4/A3 đóng gáy và ghép tấm lớn treo Từ đường không vỡ nét.
- **Biên soạn tự động:** Tự động sinh Tiểu sử chuẩn văn phong gia phả, Phả ký (10 phần), Tộc ước (15 phần) và Tra cứu Danh xưng 3 miền (Bắc – Trung – Nam).
- **Tài chính dòng họ & Phụ khảo:** Quản lý Suất đinh, Quỹ Dòng họ, Quỹ Khuyến học, Sổ Cho vay lấy lãi, Khóa sổ năm, Xuất Excel và Phòng trưng bày ảnh kỷ niệm.
- **Tra cứu Lý Số & Lịch Vạn Niên Offline:** Hoạt động hoàn toàn không cần Internet theo chuẩn lịch Việt Nam (UTC+7).
- **An toàn dữ liệu:** Lưu trữ cục bộ 100% trên máy tính người dùng, mã hóa thông tin nhạy cảm (`AES-256-GCM`), sao lưu & khôi phục trọn gói bằng 1 tệp `.ZIP`, phân quyền 4 cấp kèm Mã Khôi Phục Khẩn Cấp (`RCV-...`).

---

## 2. Tải về 2 phiên bản cài đặt (Windows 10 / 11 – 64-bit)

Truy cập mục **[Releases (Bản mới nhất)](../../releases/latest)** để tải một trong hai bộ cài bên dưới (mục **Assets**):

| Phiên bản | Tệp tải về | Dung lượng | Phù hợp cho ai? |
| :--- | :--- | :--- | :--- |
| **Bản Portable (Chạy ngay)** | `GPStudio.Portable.V1.2.11.EXE` | 94 MB | Không cần cài đặt. Chép vào ổ đĩa hoặc USB mang đi họp họ, mở lên là dùng ngay. |
| **Bản Cài đặt (Installer)** | `GPStudio.Setup.V1.2.11.EXE` | 119 MB | Cài đặt cố định vào máy tính Windows, tự tạo biểu tượng ngoài màn hình Desktop & Start Menu. |

**Mã kiểm tra toàn vẹn SHA-256:**
- `GPStudio.Portable.V1.2.11.EXE`: `1e69a8db40b872a97728a6f84f74e899c526119578e4a1879c51eb01be8dd59f`
- `GPStudio.Setup.V1.2.11.EXE`: `191d1fbe5ad6445a6957f2cb8a9884bf76643ac8978a9c5e40f87081881a6da3`

---

## 3. Hướng dẫn cài đặt & sử dụng lần đầu

### Bước 1: Mở phần mềm (Lưu ý Windows SmartScreen)
Do phần mềm chia sẻ miễn phí cộng đồng chưa mua chứng chỉ số thương mại, lần đầu mở tệp `.EXE`, Windows có thể hiện bảng xanh **"Windows protected your PC"**:
1. Bấm vào dòng chữ nhỏ **More info** *(Thông tin thêm)*.
2. Bấm nút **Run anyway** *(Vẫn chạy)* để mở phần mềm bình thường.

- **Với Bản Portable:** Nên đặt tệp `.EXE` vào một thư mục riêng (ví dụ: `D:\GiaPhaStudio\`) rồi nhấp đúp để chạy. Toàn bộ dữ liệu sẽ tự động lưu gọn trong thư mục `data/` nằm ngay cạnh tệp `.EXE`.
- **Với Bản Cài đặt (Installer):** Nhấp đúp tệp `GPStudio.Setup.V1.2.11.EXE` → bấm **Next / Install** để hoàn tất → mở biểu tượng **Gia Phả Studio** trên Desktop.

### Bước 2: Trải nghiệm ngay bằng Dữ liệu DEMO có sẵn
Cả 2 bộ cài đều đã tích hợp sẵn **CSDL Dữ liệu mẫu DEMO** (dòng họ mẫu nhiều thế hệ, đầy đủ phả đồ, tài chính, ảnh tư liệu và sự kiện để dùng thử thoải mái mà không ảnh hưởng dữ liệu thật):
- Tại màn hình Kích hoạt lần đầu, bấm nút **"Điền mã Demo"** (hoặc tự nhập Tên người dùng: `demo` • Mã: `ABCDE - ABCDE - ABCDE`) → bấm **Kích Hoạt Bản Quyền**.
- Có thể chuyển đổi qua lại giữa **Chế độ DEMO** và **Dữ liệu Chính thức** bất cứ lúc nào trong mục **Hệ thống → Cấu hình Hệ thống → Tab 4**.

### Bước 3: Lưu ý quan trọng khi nhập dữ liệu chính thức
- Khi khởi tạo tài khoản Quản trị Tối cao đầu tiên, hãy **in ra giấy hoặc ghi chép cẩn thận Mã Khôi Phục Khẩn Cấp (`RCV-...`)** kẹp vào sổ gia phả phòng khi quên mật khẩu.
- Định kỳ vào **Hệ thống → Cấu hình Hệ thống → Cấu hình Dữ liệu → Sao lưu trọn gói (.ZIP)** và lưu thêm 1 bản ra USB hoặc Google Drive để bảo vệ tư liệu dòng họ lâu dài.

---

## 4. Nhận Key kích hoạt chính thức (Hoàn toàn miễn phí)

Phần mềm cung cấp **Key kích hoạt miễn phí 100%** cho bạn bè, các dòng họ và cộng đồng sử dụng lâu dài (mỗi Key gắn theo tên dòng họ / người đăng ký và chạy ngoại tuyến vĩnh viễn).

Quý vị cần cấp Key cài đặt chính thức, vui lòng liên hệ trực tiếp Tác giả và gửi kèm **Tên người dùng / Tên dòng họ muốn đăng ký**:

- **Tác giả:** Nguyễn Văn Phơ
- **Email:** `nvphohd@gmail.com`
- **Zalo / Điện thoại:** `0976.913.318`

*Chúc các dòng họ xây dựng được bộ Gia Phả trang trọng, bền vững và gắn kết muôn đời con cháu!*
