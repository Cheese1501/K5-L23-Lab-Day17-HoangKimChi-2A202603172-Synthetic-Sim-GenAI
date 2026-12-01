# Checklist

**Mở 08:00 ngày 01/12/2026 · Đóng 12:00 ngày 02/12/2026.**

## Chuẩn bị
- [x] Fork repo (public), clone, `pip install -r requirements.txt`
- [x] Đọc `SCENARIO.md`

## Phần 1 · CARLA (50 điểm)
- [x] Đủ 30 ảnh, mỗi ảnh có **Hiện trạng**, **Nhận xét nhãn** và **Cần cải thiện kịch bản**
- [x] Nhận xét riêng theo từng ảnh, có đối chiếu với kịch bản S-01
- [x] Tổng kết cả lô: 3 vấn đề lặp lại, tình huống còn thiếu, đề xuất lần chạy sau

## Phần 2 · Ảnh AI (50 điểm)
- [x] 20–30 ảnh trong `ai_images/`, đủ 5 nhóm, mỗi nhóm ít nhất 4 ảnh
- [x] Gán box `person`, `car`, `bus`; có `ai_images/boxes.xml`
- [x] `report/ai_images.md`: model, prompt, số ảnh sinh và giữ, lỗi thường gặp, so với CARLA

## Nộp
- [ ] `git push`, mở repo trên GitHub thấy đủ file
- [x] Repo **public**, không có token hay thông tin cá nhân
- [ ] Dán link repo lên LMS trước hạn

Kiểm tra ngày 01/12/2026: Python 3.12.10, đủ 25 ảnh (5/nhóm), 231 box; `parse_xml` và `label_ai.py --resume` thành công. Tool sinh ảnh không tiết lộ tên/phiên bản model nền, đã ghi rõ trong report. G1 có ba ảnh trẻ đứng cạnh bus, mức che khuất yếu; đây là hạn chế cần đọc cùng ô hoàn thành số lượng. Các mục nộp còn chờ chủ repo xác nhận push và nộp LMS. Chỉ stage file bài lab; file PDF ngoài danh sách bài nộp đang untracked được giữ nguyên.
