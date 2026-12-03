# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- Dùng model khởi tạo `yolo26n.pt`. Bộ test gồm 30 ảnh, có 66 box `car`, 10 box `truck` và 11 box `pedestrian`. Nhãn test được chốt trước khi chạy model và giữ nguyên qua các vòng.
- Vòng 0 dùng 20 ảnh theo danh sách gợi ý của kit, trải trên nhiều đoạn ghi để có nhiều bối cảnh đường phố. Vòng 1 và 2 dùng đúng danh sách model chọn.
- Áp dụng guideline chung: box ôm phần nhìn thấy, bỏ vật thấp hơn 16 px; pickup thông thường là `car`, xe buýt và rơ-moóc không gán. Không ghi nhận quy ước riêng ngoài guideline.
- Nhãn test và vòng 0 có dùng bản nháp hỗ trợ bởi AI, sau đó tôi kiểm tra, sửa và duyệt lại. Từ vòng 1, nhãn model gợi ý cũng được hỗ trợ rà soát trước khi tôi kiểm tra và duyệt.

## 2. Kết quả từng phase

Bảng lấy từ `results/summary.md`. Các vòng dùng cùng bộ test, weight khởi tạo và cấu hình train. Số ảnh train trong bảng là số ảnh tích lũy.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.858 | 0.745 | 0.839 | 0.789 | 0.876 | 0.809 | 0.888 |
| round0 | 20 | 0.841 | 0.742 | 0.759 | 0.750 | 0.858 | 0.753 | 0.912 |
| round1 | 35 | 0.850 | 0.793 | 0.839 | 0.816 | 0.874 | 0.765 | 0.911 |
| round2 | 50 | 0.892 | 0.800 | 0.874 | 0.835 | 0.900 | 0.869 | 0.908 |

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15/15 | 38 / 10 / 2 / 10 / 15 | `d19_192.jpg`: nhiều xe ở giao lộ và người cạnh cột đèn. Vật bị che và các lớp xuất hiện gần nhau có thể làm model phân vân. |
| round2 | 15/15 | 28 / 7 / 1 / 5 / 8 | `d19_051.jpg`: có box `car` và `truck` trùng trên chiếc pickup bên trái. Hình dáng pickup gần xe tải có thể gây nhầm lớp. |

Thống kê lấy từ `labels/round1.edits.json` và `labels/round2.edits.json`. Cả hai vòng đều đã duyệt hết ảnh được chọn.

## 4. Phân tích

Vòng 0 giảm so với baseline. Vòng 1 phục hồi một phần, đến vòng 2 mới vượt baseline và cho kết quả tổng thể tốt nhất. Điều này cho thấy thêm dữ liệu không bảo đảm điểm tăng ngay ở mỗi vòng.

So với baseline, `truck` cải thiện nhiều nhất nhưng vẫn có AP50 thấp nhất ở vòng cuối. Có thể do số ví dụ còn ít và dễ nhầm với pickup. `car` cải thiện sau khi bổ sung ảnh. `pedestrian` cũng cao hơn baseline, nhưng không tăng đều qua các vòng; người nhỏ hoặc bị che vẫn là trường hợp khó.

Hai ví dụ từ dự đoán vòng 2, đối chiếu với nhãn test:

- **Bỏ sót — `d19_084.jpg`:** người đứng cạnh xe buýt không được phát hiện. Người nhỏ và bị xe che một phần có thể là nguyên nhân.
- **Nhận nhầm — `d19_084.jpg`:** model dự đoán thêm lớp `truck` trên chiếc pickup đã có dự đoán `car`. Có thể model chưa phân biệt chắc pickup thông thường với xe tải, đồng thời chưa loại hết box trùng.

Các ví dụ dựa trên `results/round2/test_predictions.csv`, chỉ chứa dự đoán từ ngưỡng tin cậy 0,25; AP50 còn xét dự đoán dưới ngưỡng này.

Ảnh vòng 0 được chọn để trải nhiều bối cảnh, còn các vòng sau ưu tiên chỗ model chưa chắc chắn. Cách chọn này giúp tập trung công sức vào ảnh có lỗi, nhưng vẫn phải rà cả ảnh để tìm vật model bỏ sót. Kết quả cuối phù hợp với lợi ích của việc bổ sung dữ liệu đã sửa nhãn; chưa thể khẳng định active learning tốt hơn chọn ngẫu nhiên vì chưa có nhóm so sánh tương ứng.

## 5. Giới hạn

Bộ test chỉ có 30 ảnh từ ba đoạn ghi, số xe tải và người ít hơn xe con. Một vài dự đoán thay đổi cũng có thể làm điểm dao động, nên kết quả chưa đại diện cho mọi điều kiện đường phố. Chất lượng nhãn còn phụ thuộc cách hiểu guideline và việc kiểm tra thủ công.

