# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Các nhận xét dưới đây đối chiếu trực tiếp ảnh RGB và ảnh overlay nhãn.

## 01. 0043cbf5.png
![0043...](../data/class_pack/road/qc/rgb/0043cbf5.png) ![nhãn](../labels_carla/overlay/0043cbf5.png)
- Hiện trạng: Ánh sáng chập tối, mưa mỏng, mặt đường ướt phản chiếu; xe buýt chiếm gần nửa khung và người đi bộ ở trước bên phải xe buýt. Đây gần kịch bản S-01, nhưng không có xe con nhìn thấy rõ.
- Nhận xét nhãn: Bus box sát phần nhìn thấy, person box [528,208,42,128], visibility 1.0. Nhiều instance xe/person chỉ là vật thể bị che hoàn toàn nên là `bbox=null`; nên giữ bus/person, lọc instance không có pixel.
- Cần cải thiện kịch bản: Giảm che khuất nhẹ bằng cách dịch người sang mép bên buýt 0,5–1 m; tăng một xe con trong vùng nhìn thấy.

## 02. 097fbf54.png
![097...](../data/class_pack/road/qc/rgb/097fbf54.png) ![nhãn](../labels_carla/overlay/097fbf54.png)
- Hiện trạng: Xe buýt nêu rõ ở gần như ngang đường, người đi bộ nhỏ ở mép phải, ánh sáng tối và mặt đường ít phản chiếu. So kịch bản vẫn đạt về buýt, người và đêm mưa.
- Nhận xét nhãn: Bus [96,52,659,271] visibility 0.938; person [620,207,48,145] visibility 1.0. Box người sát nhưng khoảng cách xa làm person dễ bị nhỏ; không thấy vật thiếu nhãn trong overlay.
- Cần cải thiện kịch bản: Tăng cường mưa có giọt mưa trên camera và bóng phản quang; giữ person nhưng thêm 20–30% người ở vị trí trung tâm hơn.

## 03. 1351ff43.png
![135...](../data/class_pack/road/qc/rgb/1351ff43.png) ![nhãn](../labels_carla/overlay/1351ff43.png)
- Hiện trạng: Cảnh tối, xe buýt to che phần lớn phía trước, người đi bộ ở cánh trái; mưa mặt đường được phản chiếu vừa. Có mặt đỗ xe nhưng ít xe con.
- Nhận xét nhãn: Bus [133,75,569,240] và person [394,210,40,120], cả hai box sát; person 0.999 nên giữ. Chỉ có 5 instance hoàn toàn che.
- Cần cải thiện kịch bản: Nâng độ mưa 42 lên 55–60 và quay frame khi người bước ra khỏi khoảng che của buýt.

## 04. 1ec8b76a.png
![1ec...](../data/class_pack/road/qc/rgb/1ec8b76a.png) ![nhãn](../labels_carla/overlay/1ec8b76a.png)
- Hiện trạng: Buýt nằm giữa khung, người đi bộ trước trục trái, xe con ở phía xa bên phải; mặt đường hơi phản sáng. Cảnh đạt bối cảnh S-01.
- Nhận xét nhãn: Person [264,200,44,123] và car [774,227,129,39] đều box nhìn thấy; bus [175,86,533,230] visibility 0.926. Xe con đủ lớn nên giữ.
- Cần cải thiện kịch bản: Cho xe con xuất hiện ở khoảng 15–25 m thay vì gần mép và đồng thời bắt đầu đi; mưa nên hiển thị rõ hơn.

## 05. 2b359456.png
![2b3...](../data/class_pack/road/qc/rgb/2b359456.png) ![nhãn](../labels_carla/overlay/2b359456.png)
- Hiện trạng: Góc gần buýt tạo độ che rất lớn, person ở giữa khung, xe con phía sau sát đáy gần như không đọc được. Mặt đường khô sáng hơn mong đợi.
- Nhận xét nhãn: Box xe con [444,295,77,5] visibility 0.012 quá mỏng; nên lọc theo ngưỡng diện tích/visibility. Person [409,205,46,156] box đúng và nên giữ.
- Cần cải thiện kịch bản: Lùi buýt hoặc lệch góc để person không bị che; giảm xe con yếu visibility và yêu cầu mưa/camera ướt.

## 06. 316d1b1d3.png
![316...](../data/class_pack/road/qc/rgb/316d1bd3.png) ![nhãn](../labels_carla/overlay/316d1bd3.png)
- Hiện trạng: Buýt che trung tâm, người đi bộ nhỏ ở mép phải, đường tối và mưa vừa. Vị trí người rõ nhưng rất gần cạnh buýt.
- Nhận xét nhãn: Bus [180,69,628,255] visibility 0.985; person [560,208,44,138] visibility 1.0. Box chính xác, không thấy vật bị sót.
- Cần cải thiện kịch bản: Thêm góc người ở sát mép buýt băng ngang thay vì đứng tách xa; tăng số frame chuyển động liên tục.

## 07. 3c3a5540.png
![3c3...](../data/class_pack/road/qc/rgb/3c3a5540.png) ![nhãn](../labels_carla/overlay/3c3a5540.png)
- Hiện trạng: Người ở trước buýt bên phải, hai xe con xuất hiện ở hai mép đáy; ánh sáng và độ phản quang ổn nhưng cảnh khá giống các frame liền kề.
- Nhận xét nhãn: Person box [500,211,38,119], bus box lớn; xe con trái [0,233,207,71] visibility 0.935, xe con trung tâm chỉ visibility 0.183 và box 82×18. Xe con mỏng nên rà kỹ.
- Cần cải thiện kịch bản: Tăng biến thiên seed/quỹ đạo xe con, giữ xe con trái vừa phải và loại/che box xe con quá nhỏ.

## 08. 40394169.png
![403...](../data/class_pack/road/qc/rgb/40394169.png) ![nhãn](../labels_carla/overlay/40394169.png)
- Hiện trạng: Người đi bộ ở mép trái buýt, xe con chỉ lộ một phần ở phía dưới; đêm mưa nhìn rõ vật đường.
- Nhận xét nhãn: Person [272,208,49,138] đúng; car [240,286,38,9] visibility 0.031 gần như thành một thanh, nên lọc; bus đạt 0.986.
- Cần cải thiện kịch bản: Giữ xe con ở vùng trung tâm phía trước thay vì mép đáy và tăng kích thước/hình dạng dễ nhận.

## 09. 4cdef839.png
![4cd...](../data/class_pack/road/qc/rgb/4cdef839.png) ![nhãn](../labels_carla/overlay/4cdef839.png)
- Hiện trạng: Buýt nằm chính giữa, người ở trung-trái khung, bầu trời tối và mặt đường lấm ướt; không thấy xe con phía trước.
- Nhận xét nhãn: Bus [107,52,614,275] visibility 0.988, person [506,209,43,133] visibility 1.0. Nhãn đều sát; không có vật đáng chú ý bị thiếu.
- Cần cải thiện kịch bản: Thêm xe con và ít nhất một người thứ hai khuất sau buýt ở 20–30% frame.

## 10. 506e3c94.png
![506...](../data/class_pack/road/qc/rgb/506e3c94.png) ![nhãn](../labels_carla/overlay/506e3c94.png)
- Hiện trạng: Buýt chiếm phần lớn khung, người đi bộ ở mép trái; mặt đường có mưa và ánh đèn nhẹ, đạt ca người+buýt.
- Nhận xét nhãn: Bus [122,67,604,255] và person [318,210,45,129] box sát, visibility lần lượt 0.98 và 1.0.
- Cần cải thiện kịch bản: Tăng góc nghiêng camera hoặc khoảng cách buýt để người có khoảng chạy dài hơn, thay vị trí người và buýt.

## 11. 5b7d2bfe.png
![5b7...](../data/class_pack/road/qc/rgb/5b7d2bfe.png) ![nhãn](../labels_carla/overlay/5b7d2bfe.png)
- Hiện trạng: Tương tự nhóm frame liền kề; buýt che chính giữa, người bên phải; mưa và đèn phản quang đủ thấy.
- Nhận xét nhãn: Bus [157,78,544,239], person [479,212,38,115] đều box sát; person cao 115 pixel nên là mẫu tốt.
- Cần cải thiện kịch bản: Tạo khoảng cách đủ lớn giữa các frame giống nhau bằng cách thay seed ánh sáng, độ ướt hoặc quỹ đạo người.

## 12. 6274601d.png
![627...](../data/class_pack/road/qc/rgb/6274601d.png) ![nhãn](../labels_carla/overlay/6274601d.png)
- Hiện trạng: Buýt rất gần camera, che gần hết chiều ngang; person ở cánh trái đường, căn chỉnh tương đối khớp S-01.
- Nhận xét nhãn: Bus [46,32,680,302] visibility 0.978, person [242,204,52,146] box đúng và visibility 1.0.
- Cần cải thiện kịch bản: Lùi buýt 10–12 m ở vài frame để tránh tỷ lệ buýt quá chiếm khung; giữ frame này làm ca che nặng.

## 13. 659549ba.png
![659...](../data/class_pack/road/qc/rgb/659549ba.png) ![nhãn](../labels_carla/overlay/659549ba.png)
- Hiện trạng: Buýt ở trung khung, person đi bộ bên phải; xe con xa và xe con mép trái chỉ ló mảnh.
- Nhận xét nhãn: Person [513,221,36,113] sát; hai xe con lần lượt visibility 0.028 và 0.265. Ô xe mỏng/chỉ một phần không đáng giữ làm car; bus 0.989.
- Cần cải thiện kịch bản: Giảm xe con bị che hoặc đổi sang vị trí trung tâm; giữ riêng 1 xe con làm cảnh bít tầm nhìn.

## 14. 6b3f55f3.png
![6b3...](../data/class_pack/road/qc/rgb/6b3f55f3.png) ![nhãn](../labels_carla/overlay/6b3f55f3.png)
- Hiện trạng: Người ở trước bên trái buýt, xe con rõ ở mép phải; đèn đường phản quang. Cảnh gần đạt nhưng nền ít Việt Nam vì đây là mô phỏng Town03.
- Nhận xét nhãn: Bus [130,66,615,263], person [354,208,48,140], car [779,227,181,59]; box đều hợp lý, car visibility 0.968.
- Cần cải thiện kịch bản: Thêm người đi hai chiều và xe buýt hơi lệch đường; buýt không chiếm quá nhiều diện tích.

## 15. 72f550e0.png
![72f...](../data/class_pack/road/qc/rgb/72f550e0.png) ![nhãn](../labels_carla/overlay/72f550e0.png)
- Hiện trạng: Person ở mép phải, buýt che trung-trái; xe khác hầu như bị che; mặt đường tối và ít mưa nhìn thấy.
- Nhận xét nhãn: Bus [175,86,564,230] và person [650,211,38,122] sát, person visibility 0.999.
- Cần cải thiện kịch bản: Tăng giọt mưa và phản quang vũng nước; thêm 1 xe con phía trước gần buýt để box đủ lớn.

## 16. 8a6f0943.png
![8a6...](../data/class_pack/road/qc/rgb/8a6f0943.png) ![nhãn](../labels_carla/overlay/8a6f0943.png)
- Hiện trạng: Hai người đi bộ xuất hiện, một ở mép phải và một gần mép khung; buýt vẫn chiếm phần lớn. Đây là frame đa dạng người khá tốt.
- Nhận xét nhãn: Hai person [604,207,48,145] và [759,187,53,187], visibility gần 1; bus [142,61,629,271]. Box hai người không che nhau.
- Cần cải thiện kịch bản: Chuẩn hóa vị trí hai người: một băng qua phía sau buýt, một bước ra mép, tạo mối quan hệ che khuất có chủ ý.

## 17. 8ebd5b5d.png
![8eb...](../data/class_pack/road/qc/rgb/8ebd5b5d.png) ![nhãn](../labels_carla/overlay/8ebd5b5d.png)
- Hiện trạng: Buýt gần như chiếm ngang khung, person ở mép trái; mặt đường tối và phản quang vừa. Góc tương đối lặp.
- Nhận xét nhãn: Bus [139,39,656,298], person [278,206,53,148], cả hai visibility cao. Nhãn box sát.
- Cần cải thiện kịch bản: Tăng biến thiên hướng người và thêm xe con hoặc xe tải nhỏ ở phía trước để bớt lặp.

## 18. 96ed17c4.png
![96e...](../data/class_pack/road/qc/rgb/96ed17c4.png) ![nhãn](../labels_carla/overlay/96ed17c4.png)
- Hiện trạng: Buýt lớn che phần lớn, person ở trung-trái, có nền tối; bóng đèn hiếm.
- Nhận xét nhãn: Bus [102,46,726,292] và person [530,205,52,163] đều sát, 26 instance khác bị che hoàn toàn.
- Cần cải thiện kịch bản: Dừng/làm chậm camera tại frame người bước ra khỏi bóng buýt; bớt vật bên ngoài class để giảm box null.

## 19. 9aa52ae6.png
![9aa...](../data/class_pack/road/qc/rgb/9aa52ae6.png) ![nhãn](../labels_carla/overlay/9aa52ae6.png)
- Hiện trạng: Buýt ở chính diện, người ở giữa-trái; mưa đêm rõ mức trung bình, nhưng không có xe con.
- Nhận xét nhãn: Bus [215,80,582,237], person [501,210,27,126] visibility 1.0. Person khá nhỏ nhưng vẫn trên 20×20.
- Cần cải thiện kịch bản: Mở rộng khung bằng cách lùi buýt khoảng 2 m và thêm xe con bên cạnh person.

## 20. a126bc19.png
![a126...](../data/class_pack/road/qc/rgb/a126bc19.png) ![nhãn](../labels_carla/overlay/a126bc19.png)
- Hiện trạng: Person ở mép phải buýt, cảnh tối ướt; khung tương đối giống frame liền kề, ít đa dạng.
- Nhận xét nhãn: Bus [150,63,594,258] visibility 0.986, person [583,209,41,128] 1.0. Box hai vật sát.
- Cần cải thiện kịch bản: Thay đổi pitch hoặc hướng camera 1–2°, tạo frame thấp hơn hoặc nghiêng ngang để tăng góc nhìn.

## 21. a3cc7d29.png
![a3c...](../data/class_pack/road/qc/rgb/a3cc7d29.png) ![nhãn](../labels_carla/overlay/a3cc7d29.png)
- Hiện trạng: Người đi bộ ở mép trái, buýt lớn; xe con rõ ở mép trái và xe con rất mỏng ở phần chân buýt.
- Nhận xét nhãn: Person [255,206,54,154] đúng; car trái [49,234,129,77] visibility 0.58, car ở [307,294,6,2] visibility 0.001. Bus [161,60,687,271] 0.985.
- Cần cải thiện kịch bản: Lọc xe con 6×2 hoặc đổi nó sang vị trí ở giữa đường; giữ xe con lớn làm mẫu.

## 22. aa16401a.png
![aa1...](../data/class_pack/road/qc/rgb/aa16401a.png) ![nhãn](../labels_carla/overlay/aa16401a.png)
- Hiện trạng: Person ở mép phải buýt; buýt bị che cục bộ ở mép phải và độ sáng cao, nhưng vẫn đạt đêm mưa.
- Nhận xét nhãn: Bus [230,74,552,249] visibility 0.862; person [574,208,44,137] visibility 1.0. Nhãn bus hơi bao phần nền do box chưa hoàn toàn theo silhouette.
- Cần cải thiện kịch bản: Sửa/điều chỉnh box bus sát phần nhìn thấy hơn; tăng thời gian buýt đứng gần người.

## 23. b5167bd2.png
![b516...](../data/class_pack/road/qc/rgb/b5167bd2.png) ![nhãn](../labels_carla/overlay/b5167bd2.png)
- Hiện trạng: Buýt chiếm khung, person ở giữa-trái; độ tương phản mưa và nền giống nhau với nhiều frame gần.
- Nhận xét nhãn: Bus [159,51,683,282] visibility 0.984, person [485,206,49,153] 1.0. Box đúng.
- Cần cải thiện kịch bản: Thay đổi vị trí người sang bên trái hoặc phải nhưng không chỉ ở trung tâm; thêm xe con phía xa.

## 24. ba18d40f.png
![ba1...](../data/class_pack/road/qc/rgb/ba18d40f.png) ![nhãn](../labels_carla/overlay/ba18d40f.png)
- Hiện trạng: Buýt che phần lớn, person ở trung-trái; bề mặt buýt che do nền tối và frame ít xe con.
- Nhận xét nhãn: Bus [109,59,628,274] visibility 0.66 (có thể box bao phần bị che); person [304,207,53,150] 1.0. Person tốt để giữ.
- Cần cải thiện kịch bản: Lùi buýt và bớt các vật che ngang; ghi rõ bus visibility 0.66 nên xử lý lọc hoặc occluded.

## 25. cac46a37.png
![cac...](../data/class_pack/road/qc/rgb/cac46a37.png) ![nhãn](../labels_carla/overlay/cac46a37.png)
- Hiện trạng: Person ở trước buýt bên phải, hai xe con một rất mỏng, một ở mép phải; nền tối nhưng bầu cảnh rõ.
- Nhận xét nhãn: Person [538,211,33,117] đúng; xe mỏng [294,283,3,3] visibility 0.002 nên bỏ/lọc; xe [664,235,57,36] visibility 0.457 nên giữ nếu ngưỡng phù hợp. Bus 0.987.
- Cần cải thiện kịch bản: Đưa xe con vào vùng trung tâm đủ diện tích; không tạo hộp 3×3.

## 26. d5f2d73a.png
![d5f...](../data/class_pack/road/qc/rgb/d5f2d73a.png) ![nhãn](../labels_carla/overlay/d5f2d73a.png)
- Hiện trạng: Buýt lớn ở trung khung, người ở mép trái; có xe con nhỏ phía xa. Ánh sáng ổn cho ca che khuất.
- Nhận xét nhãn: Bus [211,52,654,279], person [482,209,48,146], car [113,230,9,4] box quá nhỏ; person visibility 1.0.
- Cần cải thiện kịch bản: Thêm xe con 20–30 m phía trước thay 9×4 px ở mép đáy; giữ person làm mục tiêu chính.

## 27. dc597ecd.png
![dc5...](../data/class_pack/road/qc/rgb/dc597ecd.png) ![nhãn](../labels_carla/overlay/dc597ecd.png)
- Hiện trạng: Buýt lệch phải, person ở khu vực giữa và một chút chắn bởi buýt; frame có khả năng che tốt.
- Nhận xét nhãn: Bus [342,78,492,243] visibility 0.797, person [383,209,29,131] visibility 1.0. Person box nhỏ 29 px nhưng vẫn rõ.
- Cần cải thiện kịch bản: Cố định person ở biên buýt và tăng từ từ visibility từ 0.5 đến 1.0 trong chuỗi frame.

## 28. e04b23dc.png
![e04...](../data/class_pack/road/qc/rgb/e04b23dc.png) ![nhãn](../labels_carla/overlay/e04b23dc.png)
- Hiện trạng: Hai người xuất hiện, một trước buýt và một gần mép khung; buýt ở trung tâm, cảnh đêm mưa rõ.
- Nhận xét nhãn: Person [665,206,53,152] và [904,207,40,92] đều visibility gần 1; bus [97,61,670,274] 0.98. Hai person đều lớn vừa.
- Cần cải thiện kịch bản: Tạo một người khuất sau buýt thay vì cả hai ở ngoài; tránh hai người quá xa mép.

## 29. e2d4c819.png
![e2d...](../data/class_pack/road/qc/rgb/e2d4c819.png) ![nhãn](../labels_carla/overlay/e2d4c819.png)
- Hiện trạng: Person bên trái buýt, buýt che trung tâm, mưa và phản quang vừa. Frame đạt kịch bản nhưng không có xe con.
- Nhận xét nhãn: Bus [227,75,598,245] và person [404,209,40,131], cả hai box sát và person visibility 1.0.
- Cần cải thiện kịch bản: Thêm xe con ở phía trước và nhãn giữ chặt khi xe con bị buýt che.

## 30. f49a4e3a.png
![f49...](../data/class_pack/road/qc/rgb/f49a4e3a.png) ![nhãn](../labels_carla/overlay/f49a4e3a.png)
- Hiện trạng: Người đi bộ ở mép phải buýt, xe con chỉ ló phía dưới, ánh sáng tối; cảnh gần khớp nhưng buýt quá lớn.
- Nhận xét nhãn: Bus [275,89,539,226] visibility 0.985, person [599,211,38,117] 1.0, car [295,278,81,11] visibility 0.094 nên box gần thành thanh.
- Cần cải thiện kịch bản: Lùi buýt 1–2 m và đặt xe con ở giữa khung với diện tích >20×20; giữ frame che nặng cục bộ chỉ vài frame.

## Tổng kết cả lô

- **3 vấn đề lặp lại nhiều nhất:**
  1. Xe buýt chiếm quá lớn phần khung: nhiều frame có bus box rộng 500–700 px, làm giảm không gian quan sát và che phần lớn xe/người phía sau.
  2. Box xe con thường quá mỏng hoặc visibility dưới 0.1 (ví dụ 77×5, 38×9, 6×2); đây là bóng/dải vật thể, không phải mẫu car đáng tin để huấn luyện.
  3. Góc và quỹ đạo người/buýt bị lặp lại, ít bước chuyển của person ra khỏi vùng che; mưa chủ yếu hiện bằng mặt đường, chưa có đủ giọt hoặc splash.
- **Tình huống còn thiếu:** người bước ra đột ngột từ sau buýt, trẻ em, nhiều người ở hai phía, xe con phía trước đủ lớn, vũng nước/mưa nặng, ngược sáng và sương.
- **Đề xuất kịch bản cho lần chạy sau:** Giữ seed 1729 và 960×540, nhưng cắt 40–50% frame ở buýt 10–12 m và thêm 30% frame buýt 12–15 m; đặt person ở hai bên buýt và thêm chuỗi 5 frame từ khuất đến lộ; tăng rain 42→55–70, puddles và headlight reflections; giữ xe con diện tích ≥20×20 và visibility ≥0.3, đồng thời tăng light variation quanh mặt trời −8°.
