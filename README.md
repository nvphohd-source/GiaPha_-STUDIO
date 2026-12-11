# 🏮 Gia Phả Studio — V1.3.0

**Phần mềm số hóa, lưu giữ và xuất bản Gia Phả toàn diện dành cho các dòng họ Việt Nam**  
*“Cây có cội, nước có nguồn” — 100% Offline • Bảo mật cục bộ • Miễn phí vĩnh viễn vì cộng đồng*

![Phiên bản V1.3.0](https://img.shields.io/badge/Phi%C3%AAn_b%E1%BA%A3n-V1.3.0-b45309?style=flat-square)
![Ngày phát hành 11/12/2026](https://img.shields.io/badge/Ph%C3%A1t_h%C3%A0nh-11%2F12%2F2026-1e3a8a?style=flat-square)
![Nền tảng Windows 10/11 64-bit](https://img.shields.io/badge/N%E1%BB%81n_t%E1%BA%A3ng-Windows_10%2F11_64--bit-0f766e?style=flat-square)
![Chế độ 100% Offline](https://img.shields.io/badge/V%E1%BA%ADn_h%C3%A0nh-100%25_Offline-15803d?style=flat-square)
![Miễn phí vì cộng đồng](https://img.shields.io/badge/Gi%E1%BA%A5y_ph%C3%A9p-Mi%E1%BB%85n_ph%C3%AD_v%C4%A9nh_vi%E1%BB%85n-9a3412?style=flat-square)
![Tác giả Nguyễn Văn Phơ](https://img.shields.io/badge/T%C3%A1c_gi%E1%BA%A3-Nguy%E1%BB%85n_V%C4%83n_Ph%C6%A1-7c2d12?style=flat-square)

---

## 📖 Đôi nét về Gia Phả Studio

Trong mỗi dòng họ Việt Nam, cuốn gia phả không chỉ là danh sách tên tuổi mà còn là sợi dây nối liền quá khứ với hiện tại, lưu giữ công đức tiền nhân và truyền lại gia phong cho con cháu mai sau. Tuy nhiên, gia phả viết tay trên giấy rất dễ phai mực, mối mọt, thất lạc qua biến thiên thời gian và khó cập nhật mỗi khi dòng họ thêm thế hệ mới.

**Gia Phả Studio** được xây dựng với mong muốn mang đến một công cụ **chuyên sâu, chuẩn mực văn hóa Việt, dễ sử dụng ngay cả với người lớn tuổi**, chạy hoàn toàn độc lập trên máy tính cá nhân mà không phụ thuộc vào dịch vụ đám mây hay mất bất kỳ chi phí duy trì nào. Mọi dữ liệu thiêng liêng của dòng họ đều nằm trọn trong quyền làm chủ của chính dòng họ mình.

👉 **Tải bản phát hành chính thức tại:** [**GitHub Releases — Gia Phả Studio V1.3.0**](https://github.com/nvphohd-source/GiaPha_-STUDIO/releases)

---

## 📥 Tải về & Kiểm tra Toàn vẹn (`SHA-256`)

Cả hai hình thức phân phối dưới đây đều đầy đủ 100% tính năng và dùng chung định dạng cơ sở dữ liệu:

| Hình thức phân phối | Tệp tải trên GitHub Assets | Dung lượng | Khuyên dùng cho | Mã kiểm tra `SHA-256` |
| :--- | :--- | :---: | :--- | :--- |
| **Bản Cài đặt (Setup)** | `GPStudio.Setup.V1.3.0.EXE` | **`109.22 MB`** | Máy tính cá nhân / Nhà thờ họ dùng lâu dài (tạo lối tắt Desktop & Start Menu, tự cứu hộ dữ liệu khi gỡ, cập nhật ngầm 1 chạm) | `0ebf1ca6d56db7fb20cc9c7eda86ccfeb74f11072e6679dfe70e9894a63490b7` |
| **Bản Di động (Portable)** | `GPStudio.Portable.V1.3.0.EXE` | **`83.75 MB`** | Chạy ngay không cần cài đặt, tiện đặt trong thư mục riêng hoặc chép thẳng vào USB mang đi họp họ (dữ liệu nằm gọn cạnh tệp `.EXE`) | `fb00850dd57254fd3344c3dab0f65202a85495ca2ca8674cf1769fb5e33cae77` |

> **Kiểm tra nhanh mã toàn vẹn `SHA-256` trên Windows PowerShell:**
>
>     Get-FileHash .\GPStudio.Setup.V1.3.0.EXE -Algorithm SHA256
>     Get-FileHash .\GPStudio.Portable.V1.3.0.EXE -Algorithm SHA256
>
> **Lưu ý khi mở lần đầu trên Windows:** Vì phần mềm được phát hành miễn phí phi thương mại cho cộng đồng (chưa gắn chứng chỉ ký số thương mại trả phí hàng năm), Windows SmartScreen có thể hiển thị bảng cảnh báo xanh *"Windows protected your PC"*. Quý vị chỉ cần bấm **More info (Thông tin thêm)** → **Run anyway (Vẫn chạy)** để cài đặt hoặc khởi động bình thường.
>
> **Lưu ý cho bản Di động (Portable):** Nên đặt tệp `.EXE` trong một thư mục riêng (ví dụ `D:\GiaPha_Studio\`) hoặc chạy trực tiếp trên USB / thẻ nhớ. Để bảo vệ dữ liệu, phần mềm tích hợp sẵn cơ chế nhận diện và hỗ trợ chuyển vào thư mục an toàn nếu người dùng vô tình mở tệp từ ổ hệ thống `C:\`, thư mục Windows hay trực tiếp trong tệp nén.

---

## 🌟 6 Khối Tính Năng Toàn Diện Của Gia Phả Studio

### 1. 🧬 Quản Lý Phả Hệ Đa Thế Hệ, Chuẩn Mực Huyết Thống & Danh Xưng 3 Miền
- **Hồ sơ dòng họ trọn vẹn, không giới hạn đời và chi:** Quản lý đầy đủ Nội tộc, Ngoại tộc, Dâu, Rể, Con nuôi và Nhánh nữ xuất giá; hỗ trợ linh hoạt trường hợp nhiều đời vợ theo **Quy tắc Đích – Thứ** (*Cổ truyền: Trọng Đích* hoặc *Hiện đại: Theo năm sinh*) cùng tùy chọn **Danh vị hôn phối** chuẩn mực (*Nguyên phối, Kế thất, Thứ thất, Tái hôn*).
- **Tự động hóa chuẩn phả hệ:** Tự động cấp **Mã thành viên** theo cấu trúc Đời – Chi – Thứ tự, tự tính Đời thứ, xác định ngôi vị **Trưởng tộc, Trưởng chi, Đích tôn, Người phụng thờ** (cho phép chỉ định thủ công khi cần), đồng thời bảo toàn nguyên vẹn thông tin lịch sử trong hồ sơ.
- **Khiên bảo vệ cấu trúc cây & Kiểm toán phả hệ:** Tích hợp hệ thống quy tắc kiểm tra chặt chẽ giúp ngăn chặn nhầm lẫn quan hệ (vòng lặp huyết thống, nối chéo hộ, nghịch lý năm sinh – năm mất), hộp thoại **Thêm quan hệ 4 thẻ** trực quan (*Cha, Mẹ, Vợ/Chồng, Con cái*) và công cụ **Đồng bộ & Kiểm toán dữ liệu** tự động phát hiện, chỉ điểm các hồ sơ thiếu thông tin để bổ sung kịp thời.
- **Tra cứu Danh xưng 2 chiều 3 miền Bắc – Trung – Nam:** Chỉ cần chọn 2 thành viên bất kỳ trong họ, phần mềm tự phân tích quan hệ huyết thống/thông gia và chỉ rõ cách xưng hô chuẩn xác theo tập quán từng vùng miền, đồng thời cho phép tùy chỉnh **thổ ngữ địa phương** đúng chất quê hương.

### 2. 🌳 Phả Đồ Vector 4 Chế Độ Trực Quan, Tìm Kiếm Tức Thì & Xuất Bản In Khổ Lớn
- **4 góc nhìn linh hoạt trên cùng một cơ sở dữ liệu:**
  - *Phả đồ Cây truyền thống:* Thể hiện rõ thứ bậc từng đời, từng chi, vợ chồng và con cháu.
  - *Sơ đồ Tư duy ngang (Mindmap):* Thu gọn/mở rộng nhanh từng nhánh lớn, lý tưởng cho dòng họ đông người.
  - *Phả đồ Bong bóng & Phả đồ Phẳng Canvas:* Quan sát toàn cảnh bức tranh đại gia đình mượt mà ở tốc độ cao.
- **Tìm kiếm tiếng Việt không dấu & định vị tức thì:** Hỗ trợ tìm nhanh theo tên, mã thành viên, đời thứ trên toàn hệ thống; trên màn hình Phả đồ có thanh **Tìm trong cây** tự động trượt tâm và đánh dấu từng kết quả `< 1/N >`.
- **In ấn & treo Nhà thờ họ sắc nét:** Hỗ trợ phóng to/thu nhỏ mượt mà, tùy biến hiển thị thông tin trên từng ô thành viên và kết xuất bản in chất lượng cao khổ **A4 / A3 / khổ lớn** để treo tại Từ đường hoặc chia sẻ cho các chi nhánh.

### 3. 📜 Biên Soạn Tự Động Sách Gia Phả (Tiểu Sử – Phả Ký – Tộc Ước) & Lưu Trữ Tư Liệu
- **Tự động biên soạn văn phong truyền thống:** Chỉ với một cú bấm, hệ thống tự tổng hợp dữ liệu phả hệ để viết trọn bộ **Tiểu sử từng thành viên**, **Phả ký dòng họ** và **Tộc ước gia phong** với ngôn từ trang trọng, mạch lạc, đúng đạo lý truyền thống Việt Nam.
- **Linh hoạt giữ bản viết tay tâm huyết:** Trang bị công tắc **Cố định tiểu sử** và cơ chế khóa từng chương/mục trong Phả ký – Tộc ước, đảm bảo mọi đoạn văn do các cụ hoặc ban biên soạn tự tay chỉnh chu sẽ luôn được bảo toàn tuyệt đối khi chạy cập nhật hàng loạt.
- **Phụ khảo & Phòng trưng bày tư liệu dòng tộc:** Lưu trữ khoa học 6 phân mục tư liệu quý (sắc phong, bia ký, gia huấn, ảnh nhà thờ họ, kỷ vật, sự kiện họp họ) kèm **Phòng trưng bày ảnh** hỗ trợ xem phóng to trình chiếu Lightbox.
- **Xuất bản sách Gia phả khổ A4:** Đóng gói sẵn bố cục trang bìa trang trọng (nổi bật danh xưng và địa chỉ dòng họ), mục lục và nội dung chuẩn mực, sẵn sàng in ấn thành cuốn gia phả lưu truyền lâu dài.

### 4. 🗓️ Nhắc Ngày Giỗ – Mừng Thọ & Quản Lý Tài Chính Dòng Họ Minh Bạch
- **Lịch sự kiện dòng họ chuẩn Âm lịch Việt Nam (`1900–2100`):** Tự động nhắc **Ngày giỗ Âm lịch** hằng năm (xử lý chuẩn xác ngày 30 tháng thiếu và tháng nhuận), lập danh sách **Mừng thọ 4 bậc cổ truyền** (70, 80, 90, 100+ tuổi), tôn vinh các cụ cao niên ngay trên Trang bìa và trang trọng ghi nhận **Liệt sĩ / Tử sĩ** của dòng họ.
- **Phân hệ Tài chính Dòng họ tách biệt & minh bạch:**
  - Quản lý **Suất đinh** hằng năm tự động đồng bộ 2 chiều với **Sổ Quỹ Dòng họ** (không lo nhập trùng phiếu).
  - Quản lý riêng **Quỹ Khuyến học – Khuyến tài** và **Sổ Cho Vay nội tộc** (tự động kiểm soát, chặn giải ngân vượt tồn quỹ thực tế).
  - Hỗ trợ **Khóa sổ quyết toán năm**, tự kết chuyển số dư đầu kỳ sang năm mới và xuất báo cáo thu chi **A4 / Excel** rõ ràng để công khai trong các kỳ họp họ.

### 5. 🧭 Lịch Vạn Niên & Tiện Ích Tra Cứu Văn Hóa – Lý Số Cổ Truyền
- **Lịch Vạn Niên thiên văn chuẩn múi giờ Việt Nam (`UTC+7`):** Đổi lịch Dương – Âm chính xác suốt 200 năm (`1900–2100`), hiển thị đầy đủ Can Chi ngày/tháng/năm, Tiết khí, Nạp âm Ngũ hành, 12 Trực và bảng 12 canh giờ trong ngày.
- **Tích hợp bộ công cụ tra cứu văn hóa – Lý số 100% Offline:** Cung cấp các tiện ích xem ngày Lịch Vạn Niên và tra cứu Lý số truyền thống phục vụ nhu cầu tìm hiểu văn hóa, đối chiếu lịch pháp trong sinh hoạt gia đình và dòng họ.
- **Cơ sở tham khảo bài bản & xuất bản rõ ràng:** Các công cụ tra cứu được xây dựng và đối chiếu dựa trên hệ thống tài liệu khảo cứu lịch pháp – văn hóa cổ truyền uy tín như ***Tử Vi Hàm Số* (Nguyễn Phát Lộc)**, ***Ngọc Hạp Thông Thư***, ***Hiệp Kỷ Biện Phương Thư*** cùng nhiều đầu sách cổ học kinh điển khác (được liệt kê minh bạch trong mục *Giới thiệu / About*). Mọi kết quả đều hỗ trợ **In A4 / Xuất PDF chuẩn dấu tiếng Việt / Xuất văn bản (.txt)** để tiện lưu giữ và tham khảo.

### 6. 🛡️ Vận Hành 100% Offline, An Toàn Dữ Liệu 2 Lớp, Bảo Mật `AES-256-GCM` & Trải Nghiệm Hiện Đại
- **Tuyệt đối riêng tư & làm chủ hoàn toàn:** Không cần kết nối Internet (chỉ dùng mạng khi người dùng chủ động kiểm tra bản cập nhật), **0 máy chủ trung gian, 0 thu thập dữ liệu, 0 quảng cáo**. Tích hợp **Chế độ DEMO độc lập** giúp người mới thoải mái tập thao tác mà không ảnh hưởng tới dữ liệu thật của dòng họ.
- **Bảo mật & phân quyền bài bản:** Mã hóa các trường thông tin nhạy cảm (*CCCD, số điện thoại, email*) bằng chuẩn **`AES-256-GCM`**; hỗ trợ **Phân quyền 4 cấp** (*Khách xem, Quản trị Tối cao, Biên tập Gia phả, Thủ quỹ*), **Nhật ký Thao tác** và **Mã khôi phục khẩn cấp**.
- **Bảo vệ Dữ liệu 2 Lớp (`SaoLuu_GiaPha_AnToan`):**
  - *Lớp 1 — Cứu hộ nóng khi gỡ cài đặt:* Trình gỡ tự động sao lưu toàn bộ CSDL và thư mục ảnh sang vùng an toàn ngoài thư mục cài đặt, tránh bị các phần mềm dọn rác bên thứ 3 xóa mất dữ liệu gia phả.
  - *Lớp 2 — Két sắt `AutoBackup` xoay vòng 5 bản & Khôi phục 1 chạm:* Tự động sao lưu dự phòng 5 bản gần nhất vào `Documents\SaoLuu_GiaPha_AnToan\AutoBackup\`. Khi cài lại máy hoặc dữ liệu bị xóa trắng, phần mềm tự phát hiện và bật hộp thoại **Khôi phục 1 chạm** lấy lại nguyên vẹn 100% gia phả; đồng thời hỗ trợ đóng gói/khôi phục toàn bộ bằng tệp `.ZIP`.
- **Thân thiện, dễ dùng cho mọi lứa tuổi:** Cung cấp **4 chế độ giao diện** (*Giấy dó cổ truyền, Sáng, Tối, Theo hệ thống*), **Trung tâm Cấu hình** khoa học kèm chú giải `?` và nhắc lưu tự động khi có thay đổi, **Sổ tay Hướng dẫn 12 chương theo ngữ cảnh (`F1`)** và cơ chế **Cập nhật 1 chạm** có hộp thông báo tiến trình tiếng Việt đồng bộ cho cả bản Setup và Portable.

---

## 🧪 Chất lượng Kiểm định (`V1.3.0`)

Trước khi phát hành, phiên bản **`V1.3.0`** đã trải qua quy trình kiểm định tự động khép kín **11/11 giai đoạn (`114/114` ca kiểm thử — `100% PASSED`, `0 FAILED`, `0 WARNING`)**, bao phủ đầy đủ từ tương thích ngược CSDL cũ, stress-test phả hệ 6 đời, đổi lịch Âm–Dương 200 năm, tìm kiếm trên 1.500 thành viên, khiên bảo vệ quan hệ huyết thống, hạch toán tài chính, mã hóa `AES-256-GCM` cho tới cơ chế sao lưu cứu hộ 2 lớp.

---

## 📜 Lịch sử các phiên bản (Tóm tắt)

- **`V1.3.0` (`11/12/2026`):** Tối ưu Trung tâm Cấu hình Hệ thống (rút gọn bố cục kèm chú giải `?`, tự nhắc lưu khi có thay đổi); thống nhất hộp thông báo tiến trình cập nhật tiếng Việt cho cả Setup & Portable kèm lá chắn vị trí chạy Portable; hoàn thiện trải nghiệm Lịch Vạn Niên – xuất PDF chuẩn dấu tiếng Việt, Sổ tay `F1` và danh mục tài liệu tham khảo trong *Giới thiệu (About)*.
- **`V1.2.17` (`10/12/2026`):** Bổ sung khiên bảo vệ cấu trúc Phả hệ đa tầng, hộp thoại *Thêm quan hệ 4 thẻ* và nhóm kiểm toán lỗi quan hệ; chuẩn hóa *Danh vị hôn phối* trong Tiểu sử & Phả ký; trang bị cơ chế bảo vệ dữ liệu 2 lớp `SaoLuu_GiaPha_AnToan` kèm *Khôi phục 1 chạm*.
- **`V1.2.16` (`10/12/2026`):** Việt hóa trọn vẹn trình cài đặt Windows kèm cập nhật ngầm 1 chạm; đồng bộ tự động 2 chiều giữa *Suất đinh* và *Quỹ Dòng họ*; hỗ trợ chuẩn ngày giỗ 30 tháng thiếu và tháng nhuận.
- **`V1.2.15` (`09/12/2026`):** Thêm tùy chọn *Cố định tiểu sử* cùng 3 nút biên soạn tự động hàng loạt (*Tiểu sử, Phả ký, Tộc ước*); nâng cấp tìm kiếm không dấu toàn hệ thống và định vị trượt tâm trên Phả đồ.
- **`V1.2.00` – `V1.2.14` (`05/12/2026` – `08/12/2026`):** Xây dựng Trung tâm Cấu hình 4 thẻ, Tra cứu Danh xưng 3 miền tùy chỉnh thổ ngữ, Phòng trưng bày tư liệu ảnh, 4 chế độ màu giao diện, bộ xuất in A4/PDF/Text và cập nhật 1 chạm trong *About*.

---

## 🤝 Lời Ngỏ & Kêu Gọi Cộng Đồng Chung Tay Góp Ý – Báo Lỗi

**Gia Phả Studio** được phát triển bằng tâm huyết cá nhân với tinh thần **chia sẻ miễn phí vĩnh viễn vì cộng đồng**, mong góp một phần nhỏ bé vào việc gìn giữ cội nguồn của các dòng họ Việt Nam.

Dù đã được rà soát, nắn nót và kiểm thử kỹ lưỡng qua nhiều vòng, **không có phần mềm nào có thể hoàn hảo tuyệt đối ngay từ đầu** — nhất là khi phong tục, cách gọi danh xưng và cấu trúc gia phả ở mỗi vùng miền, mỗi dòng họ trên dải đất Việt Nam lại vô cùng phong phú, đa dạng. Chính những trải nghiệm thực tế và góp ý thẳng thắn của quý vị mới là thước đo quý giá nhất để phần mềm ngày càng vững chắc, chuẩn mực hơn.

**Rất mong nhận được sự đồng hành của quý vị trong quá trình sử dụng:**
- 🐞 **Phát hiện & báo lỗi (Fix lỗi):** Nếu gặp bất kỳ trục trặc nào khi nhập liệu, hiển thị phả đồ, in ấn PDF, tính toán lịch hay cài đặt trên máy tính của mình, xin đừng ngần ngại phản hồi ngay để tác giả kịp thời kiểm tra và khắc phục ở các bản cập nhật tiếp theo.
- 💡 **Đóng góp ý kiến hoàn thiện:** Mọi đề xuất về phong tục vùng miền, câu chữ biên soạn tiểu sử – phả ký hay tính năng hữu ích cho công việc dòng họ đều luôn được trân trọng lắng nghe.

📬 **Gửi báo lỗi & góp ý trực tiếp tại:** [**GitHub Issues — GiaPha_-STUDIO**](https://github.com/nvphohd-source/GiaPha_-STUDIO/issues)  
*(Khi gửi báo lỗi, nếu tiện quý vị vui lòng ghi kèm **Phiên bản đang dùng**, **các bước thao tác dẫn tới lỗi** và **ảnh chụp màn hình** để tác giả tái hiện và sửa lỗi nhanh nhất!)*

---

### ❤️ Tác giả & Giấy phép
- **Tác giả:** Nguyễn Văn Phơ — Nhóm phần mềm PT&T
- **Giấy phép:** Phát hành miễn phí vĩnh viễn phục vụ cộng đồng các dòng họ Việt Nam (`MIT License`).
- 
