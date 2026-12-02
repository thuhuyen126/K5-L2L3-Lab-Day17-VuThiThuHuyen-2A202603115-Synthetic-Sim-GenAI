# Ảnh sinh bằng AI

- **Nguồn/công cụ:** Theo xác nhận của người học, 20 ảnh được tạo bằng Gemini 4 Hydrogen. Tên file trong bộ hiện tại đã chuẩn hóa thành `g1_01.png`–`g5_04.png`. Không có seed hoặc prompt gốc đi kèm để xác minh.
- **Kích thước:** 17 ảnh 1376×768 và 3 ảnh 1408×768; giữ nguyên ảnh gốc, không ghép ảnh.
- **Số ảnh:** Bộ cuối có 20 ảnh, chia thành 5 nhóm, mỗi nhóm 4 ảnh. Không có nhật ký số ảnh đã tạo ban đầu hoặc số ảnh bị loại, nên chỉ xác nhận được 20 ảnh trong bộ cuối. Không phát hiện file trùng nội dung theo SHA-256.
- **Prompt:** Prompt gốc không được cung cấp. Các nhóm dưới đây được phân theo nội dung nhìn thấy và kịch bản mục tiêu, không phải prompt gốc đã xác minh.

## Phân nhóm

- **G1 — Người/ trẻ em gần xe buýt:** `g1_01.png` có trẻ em đi qua trước xe buýt đang đỗ. `g1_02.png`–`g1_04.png` là cảnh giao thông đông, người đi bộ gần xe buýt hoặc giao lộ; chưa thể xác nhận đó là trẻ em bước ra từ sau xe buýt. G1 vì vậy chỉ có một ảnh khớp trực tiếp kịch bản.
- **G2 — Đêm mưa, người qua đường:** `g2_01.png`–`g2_04.png` là các cảnh đường đô thị ban đêm, mặt đường ướt, người và phương tiện. Một ảnh có xe buýt rõ; các ảnh còn lại không nhất thiết có bus.
- **G3 — Ngõ hẹp ban ngày:** `g3_01.png`–`g3_04.png` có ngõ dân cư hẹp, người đi bộ, ô tô và nhiều xe máy đỗ. Không gán nhãn xe máy vì ngoài ba lớp yêu cầu.
- **G4 — Sương mù/ngược sáng:** `g4_01.png`–`g4_04.png` có bus/car và người trong sương hoặc ánh sáng ngược.
- **G5 — Giao thông đông:** `g5_01.png`, `g5_03.png`, `g5_04.png` có cảnh phố đông; `g5_02.png` thiên về đường có bus và ngược sáng, chưa đông như giờ tan tầm. Một số ảnh đông xe máy hơn ô tô.

## Gán nhãn

- `ai_images/boxes.xml` là CVAT for images 1.1, gồm 20 ảnh và **265 box**: 167 `person`, 75 `car`, 23 `bus`.
- Số box theo nhóm: G1 75, G2 56, G3 32, G4 20, G5 82. Trong XML có 39 box đánh dấu `occluded` và 2 đánh dấu `truncated`.
- Người học đã rà và chỉnh sửa box thủ công trên ảnh. XML cuối khớp tên và kích thước của cả 20 ảnh; tất cả box dùng đúng ba lớp và nằm trong biên ảnh. Đây là kiểm tra cấu trúc và tính nhất quán, không thay thế đánh giá độc lập về độ chính xác từng box.
- Không gán xe máy/xe đạp; bỏ qua vật thể quá nhỏ (khoảng dưới 20×20 px) theo hướng dẫn. Box chỉ bao phần nhìn thấy; các box ở mép ảnh được đánh dấu `truncated` khi phù hợp.
- Dùng `python scripts/label_ai.py --resume ai_images/boxes.xml` để mở lại bộ ảnh và hiệu chỉnh.

## Giới hạn và nhận xét

- Ảnh AI có bối cảnh Việt Nam, từ hẻm nhỏ ban ngày đến phố đông, mưa đêm và sương; chúng mở rộng bối cảnh so với cảnh CARLA Town03.
- Nhóm G1 chưa đủ bốn ảnh có đúng tình huống trẻ em xuất hiện từ sau xe buýt. Các ảnh còn lại chỉ là tình huống gần chủ đề; G5 cũng có một ảnh chưa đủ đông. Cần sinh thêm ảnh đúng yêu cầu nếu muốn đảm bảo nội dung nhóm.
- Điểm chưa thể hoàn thiện từ dữ liệu hiện có: prompt gốc, tổng số ảnh đã tạo và số ảnh loại. Không suy đoán các thông tin này; cần bổ sung từ lịch sử tạo ảnh nếu còn lưu.
- Ảnh AI là ảnh tổng hợp, không kèm mask/depth ground truth; nội dung và chất lượng cảnh có thể không đồng đều. So với CARLA, ảnh AI bổ sung bối cảnh Việt Nam đa dạng hơn, còn CARLA cung cấp bối cảnh mô phỏng có kiểm soát hơn.
