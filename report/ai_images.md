# Ảnh sinh bằng AI

- Model / công cụ: **OpenAI `image_gen.imagegen` tích hợp**, gọi qua skill `imagegen` ngày 01/12/2026. **Tên/phiên bản model nền không được công cụ trả về**; không khẳng định đây là Stable Diffusion hay một phiên bản GPT Image cụ thể. Ảnh PNG RGB thực tế **1672×941 px**, 25/25 file cùng kích thước. Prompt yêu cầu ngang 16:9; tỷ lệ thực tế gần 16:9 do công cụ chọn đầu ra. Không resize/cắt ảnh nộp; chỉ thu nhỏ bản xem nhãn trong `out/preview/`. Số step, guidance, seed, chất lượng và phiên bản backend: **không cung cấp/không điều khiển được**. Không dùng SD 1.5 nên giấy phép CreativeML OpenRAIL-M không áp cho bộ ảnh này.
- Prompt (ghi các prompt đã dùng): bảng G1–G5 và nhật ký đầy đủ 25 prompt cuối cùng bên dưới; có lưu cả prompt lần gọi bị từ chối. Không có tham số negative prompt riêng; ràng buộc tránh lỗi được ghi trực tiếp trong prompt.
- Số ảnh sinh ra: **25 file ảnh nhận thành công / 26 lần gọi**. Số ảnh giữ lại: **25** (5 mỗi nhóm). Số ảnh loại sau xem: **0**; không có ảnh sai góc nhìn hoặc biến dạng nặng buộc bỏ. Có **1 lần gọi bị từ chối ở bước output**, không trả file, vì vậy không tính là một ảnh hỏng đã quan sát. Đã chốt danh sách và hash 25 ảnh trước detector; kiểm tra lại hash sau gán nhãn không đổi. Xem [manifest ảnh](ai_image_manifest.csv).
- Lỗi thường gặp ở ảnh AI: chữ/biển số không nhất quán, tay và gương nhỏ hòa chi tiết, mưa đều, ánh sáng quá đẹp, và mức độ khớp hành động G1 không đồng đều; dẫn chứng từng ảnh trong bảng rà soát.
- So với ảnh CARLA, ảnh AI hơn gì và kém gì: bối cảnh nhà phố, dây điện, xe máy, áo mưa, nón và trẻ mang cặp gần Việt Nam hơn; thêm ban ngày, sương và giờ tan tầm. Đổi lại không có instance mask/visibility/depth tự động, không có transform hay tốc độ vật thể, không kiểm soát chính xác số xe hoặc góc nắng/cường độ mưa bằng con số; có lỗi hình học/chữ và không thể tái lập đúng pixel khi thiếu seed/model version. Lưu prompt và hash chỉ truy vết ảnh đã chọn, không bảo đảm tái sinh.

## Prompt theo nhóm

| Nhóm | Prompt chung định hướng (các biến thể cuối cùng ghi đầy đủ ở cuối) | Negative prompt |
|---|---|---|
| G1 | `dashcam photo, Vietnamese residential street, child emerging into view from behind a parked bus, camera car stopped safely` | Không có trường riêng; thêm ràng buộc an toàn/góc nhìn/hình học trong prompt |
| G2 | `dashcam photo, Vietnamese street at night, heavy rain, pedestrian crossing, wet road reflections` | Không có trường riêng |
| G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | Không có trường riêng |
| G4 | `dashcam photo, Vietnamese road in dense fog or low sun backlight, bus and cars ahead, person on roadside` | Không có trường riêng |
| G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians, helmeted riders` | Không có trường riêng |

G1 được giữ như nhóm trẻ cạnh/ló sau bus: `g1_01`, `g1_05` có che khuất rõ; `g1_02`, `g1_03`, `g1_04` chủ yếu trẻ đi cạnh xe hoặc người lớn. Đây là hạn chế về tuân thủ hành động prompt, không gọi tất cả năm ảnh là đã tái hiện trọn tình huống trẻ bất ngờ bước ra lòng đường. Cần sinh bổ sung ca trẻ vừa ló sau bus ở lần chạy sau. Không ghép/chế ảnh bằng code để thay nội dung sinh.

## Số ảnh và box sau rà soát

| Nhóm | Ảnh sinh | Giữ | Loại | person | car | bus | Tổng box |
|---|---:|---:|---:|---:|---:|---:|---:|
| G1 | 5 | 5 | 0 | 16 | 7 | 5 | 28 |
| G2 | 5 | 5 | 0 | 28 | 18 | 4 | 50 |
| G3 | 5 | 5 | 0 | 19 | 7 | 0 | 26 |
| G4 | 5 | 5 | 0 | 11 | 7 | 5 | 23 |
| G5 | 5 | 5 | 0 | 75 | 23 | 6 | 104 |
| **Tổng** | **25** | **25** | **0** | **149** | **62** | **20** | **231** |

## Cách gán nhãn và rà soát

Dùng **Ultralytics 8.4.224, YOLO11s (`yolo11s.pt`, COCO pretrained)**, CPU, `imgsz=1280`, confidence ≥0.20, IoU NMS 0.50. Map COCO 0→person, 2→car, 5→bus, 7→car; không nhận motorcycle/bicycle. Chỉ dùng detector làm đề xuất. Không thêm Ultralytics vào `requirements.txt`; cài riêng trong `.venv/`, trọng số ở `out/` và không commit.

Đã mở từng ảnh RGB trước/chung với quá trình rà ảnh và xem đủ **25 overlay tự động + 25 overlay sau sửa**, phóng vùng đông/xa khi cần. Màu: person đỏ, car xanh, bus vàng; dấu `*` ở bản xem nghĩa là occluded=1. Bản xem: `out/preview/auto/` và `out/preview/final/`, không đưa vào commit. Không dùng detector thay cho kiểm tra bằng mắt.

Đề xuất đầu: **248 box**. Sau rà: xóa **26** box giả/trùng, thêm **9** person bị sót, chỉnh lớp/tọa độ/cờ che khuất ở các box giữ lại; cuối cùng **231** box. XML có **139** box `source=fixed`, **92** box `source=auto` đã được xem và giữ; **136** box occluded=1. `source=fixed` bao gồm sửa thuộc tính occluded, không hàm ý mọi box đó đều bị đổi tọa độ. Không dùng thuộc tính khác ngoài `source`, `truncated`.

Rà bổ sung box người lái/ngồi trên xe hai bánh: đã xem lại đủ 25 ảnh trong `out/preview/rider_before/`, chỉnh **43 box person** theo đầu/mũ, thân, tay và chân nhìn thấy để loại phần mép lấy theo gương/tay lái/bánh xe, rồi xem lại 14 ảnh đã sửa trong `out/preview/rider_after/` (`g1_05.png`: 4; `g2_01.png`: 1; `g2_02.png`: 2; `g2_03.png`: 3; `g2_05.png`: 2; `g3_03.png`: 1; `g3_05.png`: 2; `g4_03.png`: 1; `g4_05.png`: 1; `g5_01.png`: 2; `g5_02.png`: 4; `g5_03.png`: 1; `g5_04.png`: 16; `g5_05.png`: 3); mọi box sửa đều có `source=fixed`, không đổi 149 person / 62 car / 20 bus, người đi bộ, box xe hoặc cờ occluded/truncated.
Một số mép cần nới để giữ phần người bị box cũ cắt mất: bàn tay ở `g5_01` và bàn chân ở `g2_01`, `g4_03`, `g5_02`; nếu hai chân còn thấy thấp hai bên xe thì rectangle vẫn chứa khoảng xe ở giữa, nhưng không lấy bánh/biển số làm cực box, còn vùng áo mưa tối ở `g2_03` và người nền G5 vẫn có sai số vài pixel khi tách người–xe.

Box sát phần cơ thể/xe thấy được; một người lái và một người ngồi sau là hai person. Bỏ đối tượng có một cạnh phần thấy được <20 px trên ảnh gốc; không gán nắp capo của xe camera, phản chiếu, bóng đổ, xe máy/xe đạp. Người mặc áo mưa vẫn là person; không kéo box thành full-body tưởng tượng sau xe/cột. Ô và túi xách chìa ra ngoài không quyết định biên person. Sương/thiếu sáng không tự động đồng nghĩa occluded. Với áo mưa hoặc xe máy che chân, rectangle có thể chứa khoảng nền/xe ở giữa các phần cơ thể, nhưng hai cực box dựa trên cơ thể nhìn thấy.

## Nhật ký xem và sửa từng ảnh

Mỗi hàng dưới đã xem lại overlay cuối. Số "đề xuất → cuối" là số box sau ngưỡng kích thước, không phải tổng vật thể tồn tại trong cảnh. Ba ảnh giữ toàn bộ đề xuất không cần sửa là `g3_02`, `g4_02`, `g4_04`.

| Ảnh | Đề xuất → cuối | Kiểm bằng mắt, sửa nhãn và lỗi ảnh còn lại |
|---|---:|---|
| [g1_01.png](../ai_images/g1_01.png) | 5 → 4 | Xóa car nhầm nắp capo; bật occluded cho trẻ cạnh cửa và bus bị trẻ che. Trẻ đứng cạnh cửa, chưa phải đang băng qua đường. |
| [g1_02.png](../ai_images/g1_02.png) | 4 → 3 | Xóa car nhầm capo; rà bus và trẻ ở mép xe. Trẻ hiện gần toàn thân bên vỉa hè nên mức che khuất yếu. |
| [g1_03.png](../ai_images/g1_03.png) | 3 → 3 | Giữ ba box, bật che khuất bus bởi cây/mép cảnh; bus cắt biên trái. Trẻ đứng cạnh cây, chưa đạt động tác bước từ sau bus. |
| [g1_04.png](../ai_images/g1_04.png) | 5 → 5 | Rà hai person riêng và tay trẻ chồng lên người lớn; giữ hai car ở xa. Trẻ có người lớn đi kèm bên bus, chưa tạo ca bất ngờ mạnh. |
| [g1_05.png](../ai_images/g1_05.png) | 14 → 13 | Xóa box gộp hai học sinh, giữ box riêng, chỉnh box trẻ ló mép bus và hai học sinh nền; rà che khuất người lái xe. Đây là ca G1 che khuất rõ nhất. |
| [g2_01.png](../ai_images/g2_01.png) | 11 → 11 | Chỉnh box hai người lái xe và người đứng sau áo mưa; bật occluded cho người trong quán/người sau người chính. Mặt/tay người băng hơi nhòe, các vệt mưa dày khá đều. |
| [g2_02.png](../ai_images/g2_02.png) | 10 → 8 | Xóa ba car giả ở xe máy/vùng lề và vùng chồng ô; thêm người lái xe thứ hai giữa đường, box người không bao cả ô. Biển hiệu/biển số và chi tiết bàn tay nhỏ chưa đáng tin. |
| [g2_03.png](../ai_images/g2_03.png) | 17 → 13 | Xóa bốn car giả hoặc trùng trên xe máy/đồ ven đường; đổi hai car thành person với box thân người lái. Bật che khuất và thu box người áo mưa tiền cảnh; mép áo và xe còn khó tách. |
| [g2_04.png](../ai_images/g2_04.png) | 5 → 4 | Xóa box car trùng, chỉnh box người dưới ô, bật occluded cho xe xa ló sau xe chính. Giữ ảnh không bus làm đối chứng; mưa nhiều nhưng phân bố khá đồng đều. |
| [g2_05.png](../ai_images/g2_05.png) | 14 → 14 | Rà hai áo mưa và hai người lái xe; bật che khuất cho người nền trong cửa hàng và sau người chính. Áo mưa/tay có vùng hòa vào nhau, không gộp hai người thành một. |
| [g3_01.png](../ai_images/g3_01.png) | 4 → 4 | Thu nhẹ đáy box người lái xe và bật occluded do xe che thân; giữ hai người đi bộ và xe đỗ. Biển xe đỗ gần như mất chữ, ảnh hơi trau chuốt hơn dashcam thực. |
| [g3_02.png](../ai_images/g3_02.png) | 5 → 5 | Đã xem RGB và hai lượt overlay; giữ nguyên cả năm box. Xe tải thùng gán car theo quy ước, xe máy đỗ không gán; ngõ vắng hơn prompt ba người ở cự ly xa. |
| [g3_03.png](../ai_images/g3_03.png) | 4 → 4 | Thu box người xách đồ để không lấy phần túi vượt cơ thể; rà người đạp xe và bật occluded. Gương xe đỏ và bàn tay nhỏ còn chi tiết khó xác định. |
| [g3_04.png](../ai_images/g3_04.png) | 6 → 4 | Xóa một box van trùng và một car giả trên xe máy nền; bật occluded cho van/người sát cửa/người lái xe. Góc cửa van và người đứng cạnh tạo che khuất hữu ích. |
| [g3_05.png](../ai_images/g3_05.png) | 10 → 9 | Xóa person trùng trên người lái xe nền, chỉnh box người đội nón và bật che khuất các người sau quầy/xe. Tay nhỏ và rau/hàng hóa có chi tiết lặp, không suy ra instance từ mảng màu. |
| [g4_01.png](../ai_images/g4_01.png) | 5 → 4 | Xóa person giả trên lá cờ; thu đáy box người lái xe, bật occluded. Sương giảm tương phản rõ nhưng khá đều, không suy ra visibility số học như CARLA. |
| [g4_02.png](../ai_images/g4_02.png) | 3 → 3 | Đã xem RGB và hai lượt overlay; giữ nguyên ba box. Không bật occluded chỉ vì sương: không vật nào che trực tiếp người đi bên trái. |
| [g4_03.png](../ai_images/g4_03.png) | 5 → 7 | Thêm hai người lái xe nhỏ bên trái, chỉnh đáy box người lái xe gần và bật occluded bus. Nắng chói và flare mạnh; vùng cháy sáng làm mất chi tiết nền. |
| [g4_04.png](../ai_images/g4_04.png) | 4 → 4 | Đã xem RGB và hai lượt overlay; giữ nguyên bốn box. Đốm đèn xa trong sương không đủ để nhận một vật thể/biên box riêng; người đi bộ không bị che bởi vật. |
| [g4_05.png](../ai_images/g4_05.png) | 7 → 5 | Xóa hai car trùng với minibus, giữ một bus; chỉnh box người lái xe và bật occluded xe xa. Biển số/chữ sau bus có nét sai, ánh sáng dạng ảnh quảng bá hơn camera thường. |
| [g5_01.png](../ai_images/g5_01.png) | 17 → 17 | Rà từng người lái/ngồi sau xe máy, bật occluded cho người xếp lớp và bus/xe bị tiền cảnh che; tách người ngồi sau khỏi người lái. Gương và bàn tay vùng đông có mép hòa, cần thận trọng. |
| [g5_02.png](../ai_images/g5_02.png) | 26 → 23 | Xóa hai car trùng và một person gộp/trùng gần cây; thu box hai người bị che trên lề trái và bật occluded. Mật độ cao nhưng một số xe có vẻ tiến sát người băng đường, không suy ra pha giao thông hợp lệ từ ảnh đơn. |
| [g5_03.png](../ai_images/g5_03.png) | 19 → 18 | Xóa car trùng với sedan chính, chỉnh hai box riêng cho người lái và người ngồi sau ở trái; bật occluded xe/người nền. Dấu hiệu Đà Nẵng rõ nhưng biển số/chữ không bảo đảm đúng thực tế. |
| [g5_04.png](../ai_images/g5_04.png) | 26 → 28 | Xóa bốn car giả/trùng gồm gương và xe máy, thêm sáu người lái xe bị sót, chỉnh ba person nền; bật occluded. Dòng xe hai bánh xa dễ hòa cụm; đèn đỏ không chứng minh mọi hướng chuyển động đều đúng luật. |
| [g5_05.png](../ai_images/g5_05.png) | 19 → 18 | Đổi van từ bus sang car; xóa car giả trên mảng thân bus; rà người lái xe và người bị che. Biển sau bus có hai cụm số không nhất quán, gương/xe nền có hình học khó tách. |

## Kiểm tra định dạng và khả năng mở lại

- Ghi bằng `simkit.cvat.write_xml`, đọc lại bằng `simkit.cvat.parse_xml(Path("ai_images/boxes.xml"), "Day17-ai-images", sizes, ROAD)`: **thành công**, 25 image và 231 box. Task name đúng `Day17-ai-images`, version 1.1; mỗi image có đúng kích thước file, tọa độ trong biên, `occluded=0|1`, `z_order=0`, chỉ ba lớp và hai thuộc tính cho phép.
- `python scripts/label_ai.py --resume ai_images/boxes.xml`: **thành công**, thông báo 25 ảnh và tạo `out/label_ai.html`. Lần chạy đầu gặp `UnicodeEncodeError` khi in tiếng Việt do stdout PowerShell dùng cp1252, sau khi bật `$env:PYTHONIOENCODING='utf-8'` lệnh chạy exit code 0. Không sửa source trình gán nhãn để giải quyết lỗi môi trường này.
- `python out/validate_lab.py`: **PASS** 30 mục/90 dòng CARLA, giữ nguyên 60 link và tiêu đề; 25 ảnh/5 nhóm và hash; XML/bounds/ngưỡng box. Không có cặp box cùng lớp IoU >0.8 còn lại cần rà thêm theo kiểm tra này; điều đó không tự chứng minh recall tuyệt đối.
- `python -m pip check`: **No broken requirements found**. `git diff --check`: không lỗi whitespace. `.gitignore` đã có `.venv/`, `/out/`, model, `.env` và token file dạng môi trường; không đưa các file đó vào commit.

Giới hạn còn lại: tên/phiên bản model sinh không được công cụ tiết lộ; G1 có ba ảnh mức che khuất yếu; người nền nhỏ/nhòe, áo mưa và ranh giới người–xe ở G2/G5 vẫn có sai số vài pixel, nên cần thêm người rà độc lập nếu dùng để huấn luyện nghiêm túc. Bộ này bổ sung dữ liệu học tập, chưa có kiểm chứng định lượng với ảnh dashcam thật. Chưa push/chưa nộp LMS; cần chủ repo duyệt git status/log trước khi push.

## Nhật ký prompt đầy đủ

Các khối sau là nguyên văn prompt cuối cùng của từng lần gọi nhận ảnh thành công, gồm cả ràng buộc tránh lỗi. Công cụ không nhận trường seed/negative prompt riêng trong các lần gọi này; `transparent_background=false` cho mọi ảnh.

### g1_01.png

```text
One realistic landscape dashcam photograph, Hanoi residential street in daylight. The camera car is stopped safely. A parked passenger minibus beside the right curb, a child on the sidewalk next to its front door preparing to walk, partly hidden by the bus. One passenger car on the street. Everyday peaceful Vietnamese neighborhood, buildings and overhead wires. Wide street-level view from inside a left-hand-drive car, slight hood visible. Natural human anatomy and realistic vehicles. No collision, injury or danger. No annotations or collage. Dataset image g1_01.png.
```

### g1_02.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Vietnamese residential street, schoolchild emerging into view from behind the rear of a parked yellow bus at the right curb, safely on the roadside. One sedan further ahead. Cloudy afternoon, low houses, hanging utility wires.
```

### g1_03.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Quiet Vietnamese neighborhood near a school, child with backpack coming into view beside the front corner of a parked blue minibus on the left, safely on the sidewalk. One white car further down the street. Bright morning, concrete houses and potted plants.
```

### g1_04.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Vietnamese side street at dusk, child visible partly from behind a cream parked bus on the right, on the curb, an adult accompanying them, one sedan in the distance. Streetlights beginning to glow, realistic wet asphalt.
```

### g1_05.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Vietnamese residential road after school, child just becoming visible beyond the rear corner of a parked green passenger bus at left roadside, partly occluded, stationary camera car waiting. One parked hatchback on the right. Diffuse afternoon light, dense neighborhood and motorbikes.
```

### g2_01.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Hanoi street at night in heavy rain, visible rain streaks in headlights and puddle reflections. One adult in a raincoat crossing the street at a zebra crossing, one white sedan parked to the left, a bus further ahead on the right. Vietnamese shopfronts, a couple of motorbikes with helmeted riders. Realistic low-light camera grain.
```

### g2_02.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Da Nang urban road at night, strong rain with rain streaks and wet asphalt reflecting streetlights, two adults with umbrellas crossing ahead, a red passenger car on the left, a small bus parked on the right. Vietnamese low-rise shop buildings, plausible reflections and subdued lighting.
```

### g2_03.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Ho Chi Minh City street at night under heavy tropical rain, one pedestrian wearing a yellow rain poncho stepping across a zebra crossing, a blue city bus ahead to the left and two passenger cars to the right. A helmeted motorbike rider in foreground at left. Wet reflections, rain streaks, realistic motion softness.
```

### g2_04.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Vietnamese neighborhood street at midnight in rain, an adult holding a dark umbrella crossing from the right sidewalk, one delivery van parked on left and a passenger car further ahead, no bus. Rain streaks illuminated by warm streetlights, puddles and reflective road. Street-level wide view.
```

### g2_05.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Hanoi old quarter road at rainy night, two pedestrians crossing side by side in raincoats, a green public bus at the right curb, one black sedan at left, two helmeted scooter riders ahead. Wet road reflections, clearly visible rain, narrow shop houses and trees.
```

### g3_01.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Narrow Vietnamese alley in daytime, one parked white hatchback tight against the right wall, two adults walking ahead with separated bodies, one helmeted scooter rider at left. Potted plants, old yellow houses and overhead cables. Soft morning light.
```

### g3_02.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Narrow Hanoi alley at noon, a parked dark sedan on the left and small delivery van on the right, three adults walking at different distances, several parked motorbikes without riders. Close shop houses and hanging laundry, realistic crowded space.
```

### g3_03.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Vietnamese residential alley on a bright cloudy day, elderly woman carrying groceries walking at right and a man walking at left, parked red passenger car, a helmeted rider on a bicycle ahead. Old walls, balconies, utility cables, no bus.
```

### g3_04.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Narrow Ho Chi Minh City alley in daytime, a parked silver van partly blocking the lane on the left, an adult emerging into view beside the van, a woman on the right sidewalk, one stationary motorbike rider ahead. Tropical plants, small concrete homes, no rain.
```

### g3_05.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Vietnamese market alley in morning light, two parked compact cars on opposite sides, three distinct pedestrians walking between them, one helmeted scooter rider. Narrow lane, awnings, baskets and potted plants, realistic perspective and natural bodies.
```

### g4_01.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Vietnamese provincial road in dense morning fog, a yellow passenger bus ahead on the right and a silver passenger car at left, one adult standing on the roadside beside a bicycle, another helmeted motorbike rider ahead. Mist reduces contrast with distance, trees and low houses.
```

### g4_02.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Vietnamese small-town road in thick fog, a blue bus viewed from behind in the center distance, a white sedan closer on right, an adult in dark clothes walking on the left roadside. Diffuse grey morning light, modest shop houses and utility poles.
```

### g4_03.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Vietnamese city street facing low bright late-afternoon sun, backlighting and realistic lens glare, a bus ahead at right and a dark sedan at left, a pedestrian crossing ahead in silhouette, one helmeted motorbike rider on the right. Plausible visible outlines, houses and trees.
```

### g4_04.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Northern Vietnamese road in dense fog at dawn, green bus parked on the left roadside, red compact car ahead on right, two adults walking on right shoulder at distinct depths. Misty trees, low houses, flat natural contrast.
```

### g4_05.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Vietnamese suburban road facing low morning sun through light fog, cream minibus ahead, one silver sedan on left, one pedestrian at right roadside and helmeted scooter rider center. Soft backlit silhouettes and sun flare, realistic exposure.
```

### g5_01.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Crowded Ho Chi Minh City street at rush hour in late-afternoon light, one public bus at right, three passenger cars in traffic, several helmeted scooter riders with clearly separated visible heads and torsos, two pedestrians on sidewalk. Vietnamese shops, cables and trees.
```

### g5_02.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Hanoi busy avenue during evening rush hour, green city bus ahead left, passenger cars and four helmeted motorbike riders nearby, one adult crossing at zebra crossing as the camera car waits, people on sidewalks. Overcast golden dusk, normal plausible traffic spacing.
```

### g5_03.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Da Nang urban street at afternoon rush hour, cream passenger bus in right lane, several cars and a small delivery truck in traffic, helmeted scooter riders in foreground left, pedestrians on right pavement. Clear daylight and Vietnamese shop houses.
```

### g5_04.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Busy Vietnamese intersection at rush hour, camera car stopped before a zebra crossing. Red city bus ahead to left, two passenger cars on right, four helmeted scooter riders waiting, two adults crossing on the marked crossing. Early evening streetlights, realistic traffic.
```

### g5_05.png

```text
Use case: photorealistic-natural. One realistic landscape 16:9 dashcam photograph from a stopped left-hand-drive car at 1.6m height, slight hood edge at bottom. Everyday Vietnam, plausible human anatomy and vehicles, natural perspective. No collision or injury. No collage, labels, boxes, watermark or captions. Crowded Vietnamese city road after work, blue public bus at right curb, a white van and two sedans in traffic, several helmeted riders ahead and two pedestrians walking on left sidewalk. Warm late afternoon, street stalls and trees, plausible vehicle geometry.
```

### Lần gọi đầu G1 bị từ chối, không có file ảnh

Kết quả: `moderation_blocked`, bước `output`; không đánh giá hay gán nhãn một file không được trả về. Đã đổi sang prompt xe camera dừng an toàn, trẻ ở vỉa hè; prompt g1_01 thành công ở trên.

```text
Use case: photorealistic-natural. Generate one landscape 16:9 realistic dashcam photograph for road-object annotation, NOT a collage. Vietnamese residential street, child stepping out from behind the front end of a parked cream minibus on the right, child partly occluded, one car ahead on the left, quiet Hanoi neighborhood with narrow houses and overhead cables, overcast daylight. Camera inside a left-hand-drive car 1.6m high, slight hood edge at bottom, wide street view. Plausible anatomy and vehicle geometry. A small number of clearly separated subjects large enough to annotate. No annotations, watermark, inset, or captions. Output intended filename g1_01.png.
```
