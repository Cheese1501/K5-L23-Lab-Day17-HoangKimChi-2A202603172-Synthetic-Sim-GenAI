# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Nhà gạch đỏ nhiều tầng ở trái; bus nằm ngang, người áo nâu ở nửa phải đang đi trước thân xe. Đường có vệt phản sáng nhạt nhưng hạt mưa khó nhận ra; trời xám tối phù hợp chập tối. Bánh bus có cảm giác lơ lửng; không thấy xe con phía trước như yêu cầu S-01. Người chính #3 có box 42×128 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[224,73,579,242], visibility=0.986, 108968 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[528,208,42,128], visibility=1.000, 2658 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14, #15, #16 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Cho bus cách camera 12 m, đặt bánh lên mặt đường sau 60 tick vật lý; đưa xe con ra trước bus lệch trái 2 m.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Cây bên trái che một phần cửa sổ sau bus, tường đá sát bên phải; người đi gần đầu bus bên phải. Đèn đường và phản xạ giữa làn cho thấy mặt đường ướt, mưa thành hạt chưa rõ. Bus chắn ngang đúng ý S-01 nhưng lấn vỉa hè, thân cây có vẻ xuyên qua vị trí xe; chỉ thấy một người. Người chính #3 có box 48×145 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[96,52,659,271], visibility=0.938, 135233 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[620,207,48,145], visibility=1.000, 3539 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14, #15, #16, #17, #18, #19, #20, #21, #22, #23, #24, #25, #26, #27, #28, #29, #30, #31, #32, #33, #34, #35, #36, #37, #38, #39, #40, #41 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Dời bus khỏi cây ít nhất 1 m, giữ khoảng cách camera 11 m; đặt người phụ sau đầu bus để visibility mục tiêu 0.3–0.6.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ rộng có nhà trắng sau đầu bus; người ở trái tâm ảnh bước qua vạch vàng trước bus. Ánh sáng xám, mặt đường bóng nhẹ và vài vệt mưa mờ phù hợp một phần đêm mưa S-01. Bố cục rất sạch, không có xe con thấy rõ, bánh bus tách nền đường. Người chính #3 có box 40×120 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[133,75,569,240], visibility=0.987, 106476 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[394,210,40,120], visibility=0.999, 2283 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Spawn xe con ở nhánh phải cách camera 18 m; tăng precipitation từ 42 lên 65 và wetness lên 80, chờ bus ổn định 60 tick.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây lớn tiền cảnh trái, bus lấn lên vỉa hè và người đi trên phần lề trái; xe đỏ ở nhánh phải. Đèn sáng trên tường đá, đường có ánh bóng nhưng mưa khó thấy. Có đủ ba lớp nhưng người chưa băng qua làn xe như S-01. Người chính #3 có box 44×123 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[175,86,533,230], visibility=0.926, 95216 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[264,200,44,123], visibility=1.000, 2560 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #16: xywh=[774,227,129,39], visibility=1.000, 3487 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14, #15, #17, #18, #19, #20, #21, #22, #23, #24, #25, #26, #27, #28, #29, #30, #31, #32, #33, #34, #35, #36, #37 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Dời đường đi bộ sang lòng đường 1.5 m, bus cách camera 12 m và cách thân cây 1.2 m; cho người đi qua trước bus với tốc độ 1.2 m/s.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus rất lớn, gần sát mép trái; người ở giữa đường, bên phải là quảng trường có chậu hoa. Mặt đường phản sáng nhạt, trời tối nhưng không thấy mưa dày; bus chắn ngang đúng S-01, xe con chỉ ló dải cực mỏng dưới thân bus và bánh xe trông nổi. Người chính #3 có box 46×156 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[20,25,713,316], visibility=0.987, 168268 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[409,205,46,156], visibility=0.999, 3832 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #4: xywh=[444,295,77,5], visibility=0.012, 55 pixel; lọc khỏi tập box huấn luyện (visibility < 0.1 hoặc một cạnh < 20 px), vẫn giữ metadata. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #5, #6, #7, #8, #9, #10, #11, #12 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Lùi bus đến 14 m để giảm độ phủ ngang, bật vật lý và chờ 2 s; đưa xe con lệch ngang 3 m để lộ ít nhất 30% diện tích.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đường cong, nhà mái đỏ bên phải và tường đá bên trái; người đi ở nửa phải trước bus. Cảnh tối và đường hơi bóng, hạt mưa thưa khó thấy; bus chắn ngang nhưng đầu sát lề và chân bánh chưa bám nền. Thiếu xe con có thể nhận diện của S-01. Người chính #3 có box 44×138 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[180,69,628,255], visibility=0.985, 127968 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[560,208,44,138], visibility=1.000, 3108 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Chọn điểm spawn bus trên đoạn thẳng cách khúc cua 15 m, khoảng cách camera 12 m; bố trí xe con ở làn đối diện cách 20 m.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe mui trần tối màu bị cắt mép trái, bus giữa ảnh và người gần tâm; còn dải xe dưới gầm. Có đốm phản sáng đỏ trên đường và trời tối nhưng mưa chưa nổi bật. So S-01 đã có xe khác, song bus lấn dải phân cách và độ nổi bánh không tự nhiên. Người chính #3 có box 38×119 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[265,88,554,228], visibility=0.986, 98545 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[500,211,38,119], visibility=1.000, 2244 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #7: xywh=[428,283,82,18], visibility=0.183, 885 pixel; lọc khỏi tập box huấn luyện (visibility < 0.1 hoặc một cạnh < 20 px), vẫn giữ metadata. car #12: xywh=[0,233,207,71], visibility=0.935, 10193 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #8, #9, #10, #11, #13, #14 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Giữ xe mui trần trong khung bằng cách dịch camera trái 0.5 m; giảm chiều cao spawn bus về mặt đường, bố trí xe dưới gầm lệch trái 2.5 m.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm sáng đèn, cột lớn trái che mép sau bus; người đứng trước bánh sau ở trái tâm và hiện toàn thân. Mặt đường có phản xạ đèn rõ; không thấy mưa trực tiếp trong hầm. Khác phần đêm mưa ngoài trời S-01, xe con chỉ còn vệt dưới bus. Người chính #3 có box 49×138 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[190,68,606,260], visibility=0.986, 120699 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #2: xywh=[240,286,38,9], visibility=0.031, 185 pixel; lọc khỏi tập box huấn luyện (visibility < 0.1 hoặc một cạnh < 20 px), vẫn giữ metadata. person #3: xywh=[272,208,49,138], visibility=1.000, 3186 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14, #15, #16, #17, #18, #19, #20, #21 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Chuyển spawn ra ngoài cửa hầm 20 m cho 70% mẫu; giữ 30% mẫu trong hầm, đặt người sau mép cột để có visibility 0.2–0.5.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Nhà trắng nhiều ô cửa và máy lạnh bên phải; bus ngang đường và người ở nửa phải gần vạch làn. Trời tối, nền đường bóng nhẹ nhưng thiếu hạt mưa rõ; bánh bus như treo trên mặt đường. Chưa thấy xe con phía trước theo S-01. Người chính #3 có box 43×133 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[107,52,614,275], visibility=0.988, 126924 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[506,209,43,133], visibility=1.000, 2795 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Tăng precipitation lên 70, wetness lên 85; giữ người ở xấp xỉ giữa làn nhưng đặt xe con phía phải bus cách camera 16 m.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong khu nhà thấp có cỏ bên phải; người ở phía trái trước bánh sau bus. Trời tối và đường loang ánh nhẹ, mưa không thể hiện rõ; bus gần vuông góc đúng S-01 nhưng treo trên đường cong, không thấy xe con. Người chính #3 có box 45×129 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[122,67,604,255], visibility=0.980, 119413 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[318,210,45,129], visibility=1.000, 2767 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Đổi yaw bus từ khoảng 90° xuống 75° so hướng làn, cách camera 12 m; lấy thêm frame người ở trước đầu bus sau 1 s.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường rộng với tường gạch và cây lá vàng bên phải; người gần tâm phải, bus phía sau. Có phản xạ dài trên làn trái, nền tối phù hợp chập tối nhưng mưa yếu. Cảnh gần như chỉ có bus và một người, thiếu mật độ của S-01 và bánh vẫn như không chạm đường. Người chính #3 có box 38×115 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[157,78,544,239], visibility=0.989, 100081 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[479,212,38,115], visibility=1.000, 2112 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Bổ sung 6 xe trong vùng camera 10–40 m, 4 người trên hai vỉa hè; đặt precipitation 60 và chạy vật lý 2 s trước chụp.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus chiếm phần lớn bề ngang trước dãy nhà có cửa cuốn; người gần bánh sau ở trái ảnh. Đường sáng bóng dưới đèn, hạt mưa mờ; bus nằm ngang đúng S-01 nhưng lấn lề, không thấy xe con hay người khuất sau xe. Người chính #3 có box 52×146 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[46,32,680,302], visibility=0.978, 152091 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[242,204,52,146], visibility=1.000, 3732 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14, #15, #16, #17, #18, #19, #20, #21, #22, #23, #24, #25, #26, #27, #28, #29, #30, #31, #32, #33, #34, #35, #36 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Lùi bus từ mục tiêu 10–12 m lên 14 m cho biến thể xa; thêm người phụ ở phía đối diện bus với visibility 0.15–0.4.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Bus trước tường đá bên phải, cây và đèn bên trái; người nhỏ hơn ở tâm phải. Vệt sáng trên đường cho thấy độ ướt; mưa mờ, xe bên trái bus chỉ lộ mảnh nhỏ. Đạt che khuất xe theo S-01 nhưng người vẫn hoàn toàn lộ và đầu bus quá sát tường. Người chính #3 có box 36×113 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[242,94,533,216], visibility=0.989, 93223 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #2: xywh=[256,284,80,6], visibility=0.028, 144 pixel; lọc khỏi tập box huấn luyện (visibility < 0.1 hoặc một cạnh < 20 px), vẫn giữ metadata. person #3: xywh=[513,221,36,113], visibility=1.000, 2009 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #17: xywh=[222,235,23,29], visibility=0.265, 410 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14, #15, #16, #18, #19, #20, #21, #22, #23, #24, #25, #26, #27, #28 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Dời bus khỏi tường 1.5 m; chuyển người phụ ra mép đầu bus 0.3 m mỗi frame, lấy chuỗi 5 frame cách nhau 0.2 s.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe đỏ bị cắt ở mép phải, bus ngang giữa và người ở trái tâm. Đèn đường hắt trên mặt đường hơi ướt, trời tối nhưng không thấy mưa mạnh. Có xe khác đúng S-01, song bus chiếm cả lòng đường lẫn lề trái và bánh treo. Người chính #3 có box 48×140 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[130,66,615,263], visibility=0.987, 125734 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[354,208,48,140], visibility=1.000, 3158 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #14: xywh=[779,227,181,59], visibility=0.968, 7546 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #15, #16, #17, #18, #19, #20, #21, #22, #23, #24, #25, #26, #27, #28, #29, #30, #31, #32, #33 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Dịch camera sang phải 0.8 m hoặc mở biến thể FOV 100° để xe đỏ nằm trọn khung; sửa z bus bằng raycast mặt đường.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đoạn đường hẹp giữa hàng cây và tường đá; người sát bánh trước phía phải, bus chắn ngang và lấn lề trái. Trời tối, đường chỉ bóng nhẹ, hạt mưa khó phân biệt. S-01 yêu cầu có xe con nhưng ở đây không nhận ra chiếc nào. Người chính #3 có box 38×122 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[175,86,564,230], visibility=0.981, 103741 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[650,211,38,122], visibility=0.999, 2634 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14, #15, #16, #17, #18, #19, #20, #21, #22, #23, #24, #25, #26, #27, #28, #29, #30, #31, #32, #33, #34, #35, #36, #37, #38, #39, #40, #41, #42, #43 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Đưa xe con tới làn phải cách camera 15 m; đặt người chính xuất phát sau đầu bus 0.5 m, chụp lúc mới lộ 40–60%.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Ngoài người áo nâu trước bánh đầu bus còn người áo xanh đứng trên vỉa hè phải cạnh ghế và thùng rác. Đường có đốm phản sáng, trời tối, mưa không nổi bật. S-01 có người phụ nhưng người này đứng tách hẳn, không bị bus che; bánh bus vẫn nổi. Người chính #3 có box 48×145 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[142,61,629,271], visibility=0.978, 130186 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[604,207,48,145], visibility=0.999, 3527 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #7: xywh=[759,187,53,187], visibility=1.000, 6239 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Chuyển người phụ từ vỉa hè phải vào sau đầu bus 1 m, giữ 50% frame người đứng lề làm đối chứng; bus cách 12 m.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Bus lớn bên trên vạch vàng, người gần bánh sau trái; sau xe là tường gạch dài. Trời xám đen và đường bóng nhẹ, không thấy mưa rõ. Hướng bus phù hợp S-01 nhưng không có xe con nhìn thấy, hai bánh có khoảng hở với nền. Người chính #3 có box 53×148 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[139,39,656,298], visibility=0.984, 146908 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[278,206,53,148], visibility=1.000, 3696 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Thêm xe con ở làn phải trước bus 4 m, người phụ xuất hiện ở mép trái; giữ precipitation 65 và wetness 80.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus rất rộng ở gần hàng cây và hàng rào trắng; người ở giữa phải, vạch rẽ phải phía sau chân người. Đường phản chiếu rõ một đốm đèn, mưa không rõ thành hạt. Bus chắn ngang phù hợp S-01 nhưng xe con bị che hết và người không bị che. Người chính #3 có box 52×163 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[102,46,726,292], visibility=0.986, 169351 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[530,205,52,163], visibility=1.000, 4290 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14, #15, #16, #17, #18, #19, #20, #21, #22, #23, #24, #25, #26, #27, #28 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Tạo ba cự ly bus 10/12/16 m, lấy 10 frame mỗi cự ly; đặt xe con lệch trái 3 m để có box tối thiểu 30×30 px.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Giao lộ rộng có nhiều đèn đỏ và nhà gạch; người nhìn nghiêng nên thân hẹp ở tâm ảnh. Đường ướt loang, trời tối nhưng hạt mưa rất yếu. Bus nằm ngang đúng S-01, cảnh giao lộ lại vắng xe, bánh không bám nền tự nhiên. Người chính #3 có box 27×126 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[215,80,582,237], visibility=0.988, 110892 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[501,210,27,126], visibility=1.000, 2306 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Đặt đèn cho người băng qua đồng bộ với pha dừng 15 s; thêm 8 xe dừng cách vạch 3 m, thay 3 mẫu người đi bộ.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới dầm cầu với cột tròn bên phải, bus chắn ngang và người áo nâu ở nửa phải. Đường có phản xạ đèn giữa làn, khó thấy mưa dưới mái. Đúng vị trí người trước bus nhưng không kiểm chứng được mưa 42 hay cự ly 10–12 m từ ảnh; bánh bus có cảm giác nổi. Người chính #3 có box 41×128 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[150,63,594,258], visibility=0.986, 117332 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[583,209,41,128], visibility=1.000, 2689 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14, #15, #16 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Cho camera tiến ra vùng không có mái 25 m, giữ 5 mẫu dưới cầu; đưa người phụ sau cột phải và chụp thêm khi lộ nửa thân.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe tối màu ló từ sau đuôi bus bên trái, người áo nâu ở trái tâm, nền là dầm cầu và giao lộ. Đường có vệt phản chiếu đèn pha rõ; trời tối, mưa không rõ. Có xe con đúng S-01 nhưng phần lớn bị bus che; người vẫn hiện trọn. Người chính #3 có box 54×154 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[161,60,687,271], visibility=0.985, 150880 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #2: xywh=[307,294,6,2], visibility=0.001, 9 pixel; lọc khỏi tập box huấn luyện (visibility < 0.1 hoặc một cạnh < 20 px), vẫn giữ metadata. person #3: xywh=[255,206,54,154], visibility=1.000, 4073 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #4: xywh=[49,234,129,77], visibility=0.580, 6502 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #5 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Giữ ca che xe này, thêm frame sau 0.5/1.0/1.5 s để xe lộ dần; sửa tiếp đất bus và lấy biến thể yaw 75°.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Cột hầm rất lớn che đuôi bus bên trái; người đi ở nửa phải hiện toàn thân dưới đèn trắng. Đường ướt phản sáng, không có bằng chứng mưa đang rơi trong hầm. Có che bus nhưng không phải người như mong đợi S-01; thân xe sát tường phải. Người chính #3 có box 44×137 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[230,74,552,249], visibility=0.862, 108245 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[574,208,44,137], visibility=1.000, 3063 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14, #15, #16, #17, #18, #19, #20, #21 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Dịch đường đi người sang trái 2 m để cột che một phần, chụp theo bước 0.25 s; giữ khoảng hở bus–tường tối thiểu 1 m.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dầm cầu màu vàng ở trên, nhà đỏ bên phải, người chính ở giữa đường trước thân bus. Mặt đường có vùng bóng và vệt sáng dưới xe, trời tối; không thấy hạt mưa rõ. Bus chắn ngang đúng S-01 nhưng cảnh chỉ có một người và bus, xe con khuất hoàn toàn. Người chính #3 có box 49×153 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[159,51,683,282], visibility=0.984, 151530 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[485,206,49,153], visibility=1.000, 3693 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Đổi seed 1729 thành 1730/1731 cho lượt bổ sung, giữ 1/3 mẫu seed gốc; đưa 5 xe nền vào cự ly 15–35 m và 3 người trên lề.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Trong hầm tối, cột giữa che phần lớn đoạn thân sau bus. Người áo nâu vẫn thấy bóng toàn thân trước cột nhưng rất khó tách khỏi nền; đường ướt bóng dưới đèn. Đây là thiếu sáng, không thể kết luận người bị che chỉ từ màu tối. Bus che một phần đúng ca khó S-01, không thấy xe con. Người chính #3 có box 53×150 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[109,59,628,274], visibility=0.660, 89018 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[304,207,53,150], visibility=1.000, 3769 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Giữ mẫu tối làm ca khó; thêm đèn hông 2 mức cường độ và frame camera lệch phải 0.5/1 m, bus cách 12 m, không sửa visibility chỉ vì ảnh tối.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Giao lộ với vạch qua đường lớn; người ở nửa phải trước bus, xe đỏ ló sau đầu bus. Ảnh tối hơn nhiều cảnh khác, đường bóng và phản xạ đèn nhưng mưa yếu. Có vạch qua đường đúng bối cảnh người băng qua S-01, bánh bus vẫn có cảm giác treo. Người chính #3 có box 33×117 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[145,69,547,248], visibility=0.987, 101866 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #2: xywh=[294,283,3,3], visibility=0.002, 7 pixel; lọc khỏi tập box huấn luyện (visibility < 0.1 hoặc một cạnh < 20 px), vẫn giữ metadata. person #3: xywh=[538,211,33,117], visibility=1.000, 2154 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #6: xywh=[664,235,57,36], visibility=0.457, 1334 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #4, #5, #7, #8, #9, #10, #11, #12, #13, #14, #15, #16, #17 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Giữ vạch qua đường, tăng mặt trời từ −8° lên −4° ở 1/3 mẫu; cho xe đỏ lộ thêm bằng dịch spawn sang phải 2 m.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới dầm cầu kéo dài về trái; người giữa đường, bus bên phải và xe rất nhỏ ở xa bên trái. Mặt đường có mảng phản sáng lặp dạng ô, trời tối, mưa không rõ. Bus ngang đạt S-01 nhưng xe xa không đủ làm xe con phía trước có ích. Người chính #3 có box 48×146 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[211,52,654,279], visibility=0.987, 141476 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[482,209,48,146], visibility=1.000, 3364 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #4: xywh=[113,230,9,4], visibility=1.000, 27 pixel; lọc khỏi tập box huấn luyện (visibility < 0.1 hoặc một cạnh < 20 px), vẫn giữ metadata. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #5, #6, #7 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Kéo xe xa từ nền về cự ly 20 m, giữ box từ 30×20 px trở lên; thay vật liệu mặt đường bớt lặp và đưa 50% điểm spawn ra ngoài cầu.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tường lớn tiền cảnh trái che đuôi bus; người áo nâu sát mép tường, thân rất tối nhưng vẫn thấy từ đầu đến chân. Đường có các mảng bóng, mưa không rõ. Bus chắn ngang nhưng đầu chạm sát tường phải, không thấy xe con theo S-01. Người chính #3 có box 29×131 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[342,78,492,243], visibility=0.797, 93615 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[383,209,29,131], visibility=1.000, 2601 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Dịch bus ra xa tường phải 1.2 m; lấy người bước từ sau tường ra theo 4 mức visibility 0.1/0.3/0.6/1, thêm đèn dịu bên trái.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Bus trước dãy nhà cửa cuốn, người chính gần đầu bus bên phải; người thứ hai đứng xa trên vỉa hè mép phải. Đường bóng nhẹ dưới đèn, trời tối, mưa rất mờ. Có người phụ nhưng không khuất sau bus như một số frame S-01; bánh xe trông lơ lửng. Người chính #3 có box 53×152 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[97,61,670,274], visibility=0.980, 145724 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[665,206,53,152], visibility=1.000, 4030 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #29: xywh=[904,207,40,92], visibility=0.999, 2046 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14, #15, #16, #17, #18, #19, #20, #21, #22, #23, #24, #25, #26, #27, #28, #30, #31, #32, #33, #34, #35, #36, #37, #38 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Dời người phụ từ x gần 924 px vào sau đầu bus trong thế giới mô phỏng; đặt lộ trình 1 m/s, chụp 6 frame để thấy quá trình che–lộ.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có cột đèn trắng bên phải và cây bên trái; người ở trái tâm trước bánh sau bus. Đường ướt có phản xạ nhạt, vài vệt mờ nhưng chưa đủ nhận ra mưa 42. Bus ngang và người đi trước đúng S-01, xe con không nhìn thấy; bóng chân và bánh hơi thiếu tự nhiên. Người chính #3 có box 40×131 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[227,75,598,245], visibility=0.982, 116387 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. person #3: xywh=[404,209,40,131], visibility=1.000, 2716 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #2, #4, #5, #6, #7, #8, #9, #10, #11, #12 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Giữ góc giao lộ, đặt bus 11 m và yaw 80°; thêm xe con phía phải 18 m, đổi người chính thành 3 blueprint theo seed 1732.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tường đá bên phải hứng đèn pha sáng, bus giữa đường và người gần bánh trước phải. Đường hơi bóng, trời tối và mưa khó thấy; xe con chỉ lộ dải dưới đuôi bus. S-01 đạt che xe nhưng người hiện trọn, cảnh tường/cây giống 659549ba và 72f550e0. Người chính #3 có box 38×117 px; không suy ra chính xác góc mặt trời, cường độ mưa hoặc khoảng cách mét chỉ từ RGB.
- Nhận xét nhãn: bus #1: xywh=[275,89,539,226], visibility=0.985, 93771 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. car #2: xywh=[295,278,81,11], visibility=0.094, 428 pixel; lọc khỏi tập box huấn luyện (visibility < 0.1 hoặc một cạnh < 20 px), vẫn giữ metadata. person #3: xywh=[599,211,38,117], visibility=1.000, 2247 pixel; giữ; box bao phần hiện ra, mask theo biên vật quan sát được. Box/mask bus không tô đè lên người/cột tiền cảnh; khoảng trống trong rectangle quanh gương, chân tay là hợp lý. Chưa phát hiện vật thuộc ba lớp thấy rõ mà thiếu nhãn khi đối chiếu RGB/overlay; chi tiết trong kính và mảnh quá nhỏ không đủ xác nhận instance mới. Bbox null: #4, #5, #6, #7, #8, #9, #10, #11, #12, #13, #14, #15, #16, #17, #18, #19, #20, #21, #22, #23, #24, #25, #26, #27, #28, #29, #30, #31, #32, #33, #34, #35, #36, #37 (0 pixel nhìn thấy, không vẽ box suy đoán).
- Cần cải thiện kịch bản: Đổi 1/2 mẫu nền này sang Town05, giữ Town03 để đối chiếu; đặt bus 14 m và xe con lệch trái 2 m, precipitation 70.

## Tổng kết cả lô

Đã xem trực tiếp đủ 30 RGB và 30 overlay, đối chiếu `labels_carla/objects.json`; thống kê chỉ áp dụng cho 30 ảnh review, không ngoại suy sang cả 120 ảnh. Công cụ thống kê tạm: `out/build_carla.py`, kết quả `out/carla_stats.json` (không commit). Quy ước lọc đề xuất: visibility < 0.1 **hoặc một cạnh box < 20 px**; giữ metadata các vật bị che để nghiên cứu occlusion, không biến bbox null thành box.

- **Thiếu người bị che và thiếu xe con hữu ích:** 30/30 ảnh có người nhìn thấy; tổng 32 person, visibility 0.999–1.000, 28 ảnh chỉ một người, hai ảnh `8a6f0943` và `e04b23dc` có hai người. Không person nào có visibility < 0.9. Chỉ 10/30 ảnh có car nhìn thấy, nhiều chiếc chỉ là vệt dưới bus. Trong 533 object, 457 bbox null ({'car': 308, 'person': 149}); xe con #2 null ở 25/30 ảnh. Số xe/người spawn tối đa 40/20 không đồng nghĩa số trong tầm camera; không thể kết luận mật độ toàn bản đồ từ ảnh.
- **Nhãn xe nhỏ làm lệch phân bố:** 76 object có box: {'bus': 30, 'person': 32, 'car': 14}. Có 8 box có một cạnh < 20 px; sau ngưỡng trên còn 68 box. Phân bố visibility toàn bộ object: {'[0.9,1]': 63, '0': 457, '(0,0.1)': 6, '[0.1,0.5)': 3, '[0.5,0.9)': 4}; tách rõ nhóm 0 hoàn toàn khuất khỏi vật nhìn thấy. Trường hợp car #4 ở `d5f2d73a` có visibility=1 nhưng box chỉ 9×4 px, nên visibility cao vẫn chưa đủ. Đối chiếu instance PNG cho toàn bộ 533 object: 0 sai khác về bbox và visible_pixels. Kiểm tra này xác nhận tính nhất quán nhãn, không tự chứng minh tính chân thực của cảnh.
- **Bố cục và thời tiết ít đa dạng:** cả 30/30 ảnh đều bus #1 ngang đường và cùng người áo nâu #3 ở tiền cảnh; không có ảnh đối chứng không bus. Nhóm tường đá/cây/lề đường giống nhau thấy ở `097fbf54`, `1ec8b76a`, `659549ba`, `6b3f55f3`, `72f550e0`, `f49a4e3a` (6/30); nhóm dưới cầu/hầm gồm `40394169`, `a126bc19`, `aa16401a`, `b5167bd2`, `ba18d40f`, `d5f2d73a` (6/30). Đây là đếm nền lặp bằng mắt, không khẳng định trùng pixel hay cùng tọa độ camera. Đường thường có ánh bóng nhưng không ảnh nào cho bằng chứng trực quan mạnh về mưa dày; hầm còn che mưa. Bánh bus thường trông nổi hoặc xe lấn vỉa hè; cần kiểm tra z, collision và thời gian ổn định trước render.

- Tình huống còn thiếu: trẻ em thấp hơn thân xe, người vừa ló đầu/half-body sau bus, nhiều người băng theo hai chiều, người mặc áo mưa/ô, xe máy có người lái, xe con phía trước đủ lớn, đêm mưa ngoài trời với giọt mưa rõ, ngõ Việt Nam, sương đặc/ngược sáng, giờ tan tầm, bus chạy đúng làn và ảnh không bus làm đối chứng. Ảnh đơn không xác nhận vận tốc, khoảng cách mét hay bước thời gian; cần log simulator lần sau.

| Tham số | Hiện tại (yêu cầu S-01) | Đề xuất | Lý do |
|---|---|---|---|
| Bus/collision | Fuso Rosa, ngang đường, 10–12 m | 10/12/16 m chia đều, yaw 60°/75°/90°; raycast mặt đường, bật physics, đợi 60 tick ở 30 Hz, cách cây/tường ≥1 m | Sửa cảm giác nổi, giữ biến thiên kích thước và tránh xuyên cảnh |
| Người chính/phụ | Người chính trước bus; có lúc người phụ phía sau | 1–3 người, 4 blueprint (có người thấp); visibility mục tiêu 0.1/0.3/0.6/1 với tỷ lệ 25% mỗi mức | Bù toàn bộ person đang gần như hiện trọn |
| Đường đi người | Băng ngang trước bus | Tốc độ 0.8/1.2/1.6 m/s, lấy 6 frame cách 0.2 s ở mỗi lần băng | Có chuỗi che–lộ để đánh giá ca khó |
| Xe khác | Một xe trước, tối đa 40 xe trên bản đồ | 6–10 xe trong camera 10–40 m, xe chính lộ ≥30%, cạnh box ≥20 px | Tăng xe hữu ích thay cho metadata null |
| Mưa/độ ướt | precipitation 42; wetness không nêu | precipitation 42/65/85, wetness 80, deposits 40; 70% camera ngoài mái che | Nhìn rõ mưa và phản xạ mà vẫn có mẫu đối chứng |
| Ánh sáng | Mặt trời −8° | −12°/−8°/−4°; khóa exposure trong từng chuỗi | Tách thiếu sáng khỏi che khuất, tránh chỉ một mức chập tối |
| Mây/sương | 66/12 | Mây 66/90; sương 12/45/70 theo nhóm riêng | Tạo biến thể suy giảm tương phản có kiểm soát |
| Bản đồ/seed | Town03, 1729 | Town03/Town05, seed 1729–1733, ít nhất 10 vị trí mỗi map | Giảm nền lặp; lưu transform và thời tiết từng frame |
| Camera/đối chứng | 960×540, cao 1.6 m, pitch −5°, FOV 90° | Giữ cấu hình chuẩn 80%; FOV 100° ở 20%; 20% ảnh không bus hoặc không người | Đa dạng hình chiếu và mẫu âm; chia train/test theo vị trí/chuỗi |
