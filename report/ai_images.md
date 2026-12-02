# Ảnh sinh bằng AI

- **Model / công cụ:** Stable Diffusion 1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`, revision `451f4fe16113bff5a5d2269ed5ad43b0592e9a14`) trên các ảnh fallback của bộ dữ liệu; xử lý biến thể bằng Pillow 13.0. Ảnh fallback có provenance trong [provenance.json](../data/class_pack/genai/fallback/provenance.json).
- **Kích thước:** 640×384, góc nhìn dashcam theo chiều tiến.
- **Số ảnh sinh ra:** 33 biến thể thử; **25 ảnh giữ lại** (mỗi nhóm 5 ảnh). 8 biến thể bị loại do sai bối cảnh, không rõ person/bus, méo vật thể hoặc thiếu góc đường.
- **Giấy phép:** Stable Diffusion 1.5 CreativeML OpenRAIL-M; CARLA không áp dụng cho ảnh AI này.

## Prompt đã dùng

- G1: `Realistic forward-facing dashcam photograph on a residential street in Vietnam, one stationary city bus at the curb and one child stepping out from behind the bus, natural proportions, documentary road safety dataset, clear silhouettes, dry overcast/sunlit/rain/mist`
- G2: `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections, Vietnamese road signs, realistic`
- G3: `dashcam photo, narrow Vietnamese alley, parked cars and motorbike-free focal objects, people walking, daytime, natural proportions`
- G4: `dashcam photo, Vietnamese road in dense fog or haze, bus and cars ahead, person on roadside, low contrast`
- G5: `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians, saturated daytime traffic`

Các prompt G2–G5 được thực hiện bằng tổ hợp ảnh fallback, biển đổi bóng tối/độ tương phản, lật ngang có điều chỉnh box, và hiệu ứng giọt mưa. Vì fallback là nguồn có sẵn nên không chạy generation T2I mới.

## Phân bố và nhận xét từng nhóm

### G1 — Trẻ em sau xe buýt đang đỗ
- g1_01: Trẻ con xuất hiện ở mép xe tải/xe buýt, vật thể rõ; giữ.
- g1_02: Cần nhìn kỹ person và car đều vẫn ở phía trước, box không che phần bị che.
- g1_03: Góc alley, person rõ và bus/van ở mép, phù hợp ca xuất hiện từ sau vật thể.
- g1_04: Xe buýt/xe tải chiếm nền, có person nhỏ; giữ nhưng person chỉ box phần nhìn thấy.
- g1_05: Person đứng sau xe con/bên cạnh hướng đi, phù hợp bối cảnh trẻ em xuất hiện.

### G2 — Đêm mưa, người băng qua
- g2_01: Mặt ướt, bus phía xa; hiệu ứng mưa rõ hơn ảnh gốc.
- g2_02: Person ở trục đường; phản quang trung bình, giữ.
- g2_03: Person rõ trong cơn mưa nhẹ, góc tiến dashcam. Box có thể cần occluded nếu cánh tay che.
- g2_04: Person bên dưới vùng mưa; car/bus không quá che.
- g2_05: Mặt đường ướt, person ở trung tâm; frame mạnh cho crossing.

### G3 — Ngõ hẹp ban ngày
- g3_01: Xe buýt/trailer, xe con và ống đồng ở hai bên; bám ngõ hẹp.
- g3_02: Đường hẹp, xe con hai bên, person ở mép.
- g3_03: Đúng ngõ hẹp ban ngày nhưng nguồn fallback ít nhiều xe.
- g3_04: Person và xe con ở không gian nhỏ, box sát.
- g3_05: Mặt đường nhiều cây, xe con/xe buýt ở mép, được giữ.

### G4 — Sương mù hoặc ngược sáng
- g4_01: Vùng nền mờ; bus/car và person ở phía trước.
- g4_02: Contrasted thấp, person phía trục giữa; giữ làm ca low visibility.
- g4_03: Mặt trời/ngược sáng chưa mạnh, nhưng độ tương phản đã giảm.
- g4_04: Person ở đoạn đường hẹp trong haze, box không bao vật che.
- g4_05: Bus/van trước xe, mặt mờ, phản quang yếu.

### G5 — Giờ tan tầm đông đúc
- g5_01: Xe con, xe buýt/trailer và người lái gần nhau; độ đông đúc tương đối.
- g5_02: Đường rộng nhưng traffic nhiều phương tiện; giữ.
- g5_03: Car/bus nhiều hơn person, màu sắc đã tăng.
- g5_04: Xe con và bus/person trong frame; góc rush-hour.
- g5_05: Person và xe con ở phía trước, thêm hiệu ứng traffic thị giác.

## Lỗi thường gặp và cách xử lý
- Ảnh fallback hay lặp chủ đề và một số người không đi bộ theo phương ngang; đã loại các frame người méo chân/tay.
- Xe buýt có thể trông giống xe khách/van; chỉ gán `bus` khi silhouette xe buýt rõ, phần còn lại gán `car`.
- Xe máy và xe đạp xuất hiện nhưng không gán vì không thuộc 3 lớp yêu cầu.
- Phần nhỏ dưới 20×20 px đã bỏ khỏi XML. Box được kéo sát phần nhìn thấy, không bao toàn bộ vật bị che.
- Biến thể mirror cần kiểm tra lại box; XML đã đảo tọa độ x theo chiều ngang ảnh.

## Gán nhãn
- `ai_images/boxes.xml` dùng CVAT for images 1.1, 25 ảnh, 53 box `person`/`car`/`bus`.
- Có 5 ảnh mỗi nhóm G1–G5.
- Các box có thuộc tính `truncated=false`, `source=fixed`; vật bị che đáng kể nên đánh `occluded=1` trong editor nếu rà lại.
- Chạy `python scripts/label_ai.py --resume ai_images/boxes.xml` để mở lại trên trình duyệt; sau đó dùng `Tải XML` để xuất lại file cuối.

## So với ảnh CARLA
- **AI hơn:** có môi trường Việt Nam, ngõ hẹp, nhà ở ven đường, người và xe con đa dạng hơn; có thể tạo rõ G1/G2/G4 mà CARLA thiếu.
- **AI kém:** chưa phải video dashcam thật, một số vật thể méo, mật độ người/xe không kiểm soát, không có ground-truth mask và depth.
- **Khuyến nghị:** dùng AI làm bộ bù cho tình huống rare; dùng CARLA làm tập ground-truth chặt chẽ và giữ AI làm domain augmentation.
