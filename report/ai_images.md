# Ảnh sinh bằng AI

## Công cụ và cách thực hiện

- Đợt thử nghiệm trên Colab: `stable-diffusion-v1-5/stable-diffusion-v1-5` qua Diffusers, ảnh 768×432; đợt đầu 25 ảnh và đợt sửa prompt 24 ảnh. Không dùng các ảnh này trong bộ nộp cuối.
- Bộ nộp cuối: công cụ tạo ảnh OpenAI tích hợp trong Codex, dùng chế độ tạo ảnh và chỉnh sửa ảnh. Công cụ không trả tên phiên bản model backend, nên không khẳng định một phiên bản cụ thể.
- 25 ảnh PNG riêng, kích thước thực 1672×941, riêng `g1_04.png` là 1671×941. Góc nhìn ngang tầm camera hành trình, bối cảnh Việt Nam.
- `g1_04.png` là biến thể chỉnh màu từ `g1_01.png`; `g1_05.png` được chỉnh từ `g1_03.png` với màu xe, áo, nền nhà và ánh sáng khác. Các biến thể liên quan nên nằm cùng một tập nếu sau này chia train/test để tránh rò rỉ dữ liệu.

## Prompt đã dùng

Toàn bộ prompt thực tế của 25 ảnh cuối nằm trong [ai_prompts.json](ai_prompts.json), gồm tên ảnh, công cụ và ảnh tham chiếu khi có. Các nhóm nội dung chính:

| Nhóm | Yêu cầu chính | Số giữ |
|---|---|---:|
| G1 | Trẻ đi bộ xuất hiện từ mép đầu xe buýt đang đỗ, một phần cơ thể còn bị che; đường dân cư ban ngày | 5 |
| G2 | Đêm mưa, người đi ngang trên vạch sang đường; đường ướt, người và xe còn rõ | 5 |
| G3 | Ngõ hẹp ban ngày, ô tô đỗ, người đi bộ ở các khoảng cách khác nhau | 5 |
| G4 | Sương mù hoặc ngược sáng; có bus, car và người bên lề | 5 |
| G5 | Giờ tan tầm đông xe, bus, ô tô, người lái xe hai bánh và người trên vỉa hè; góc dashcam | 5 |

Prompt nền yêu cầu một ảnh riêng, ảnh chụp chân thực, góc camera khoảng 1,5 m, màu tự nhiên, người/xe rõ để gán box; không ảnh ghép, góc trên cao, box hoặc nhãn in sẵn. G1 được mô tả là cảnh thực hành trên đường đóng với xe dừng, giữ quan hệ che khuất cần đánh giá. Các thông số khoảng cách và camera là yêu cầu prompt, không phải số đo vật lý đã xác minh từ ảnh.

## Số lượng và chọn ảnh

- Số ảnh đầu ra có tệp được rà: **74** (25 Colab lần đầu + 24 Colab sửa prompt + 25 ảnh bộ cuối). Những lượt công cụ không tạo được tệp không tính vào số ảnh đầu ra.
- Số ảnh giữ trong `ai_images/`: **25**, mỗi nhóm 5 ảnh. Không có ảnh cũ trộn trong bộ cuối.
- Không chọn 49 ảnh thử nghiệm Colab vào bộ cuối: 41 ảnh không chọn sau QC và 8 ảnh từng giữ tạm được thay bằng bộ mới để thống nhất chất lượng. Xem [ai_qc.csv](ai_qc.csv) và [ai_qc_retry.csv](ai_qc_retry.csv) để truy vết đánh giá hai đợt cũ; các tệp này là lịch sử QC, không phải danh sách ảnh nộp cuối.
- Ảnh gốc tải xuống và bản giữ tạm cũ được bảo toàn ngoài bộ ảnh nộp; thư mục `out/` là dữ liệu làm việc, được Git bỏ qua.

## Lỗi thường gặp và giới hạn

1. **Sai quan hệ vật thể:** ở đợt đầu G1 có trẻ và xe nhưng trẻ không bước ra từ vùng bị bus che. Cần xem vị trí trẻ tại mép xe thay vì chỉ kiểm tra có đủ người/xe.
2. **Bỏ mất đối tượng chính:** G2 thường chỉ tạo đèn và mặt đường mưa; G4 có nhiều ảnh đường sương trống. Chọn lại các ảnh có vật đủ rõ để gán nhãn.
3. **Sai góc và mật độ:** các ảnh G5 đầu nhìn từ trên cao hoặc đường còn thưa, không đạt góc dashcam giờ cao điểm.
4. **Biến dạng và phong cách dựng hình:** có người/xe dính hoặc kéo dài, vật liệu quá sạch, màu quá rực và nét giống game. Bộ cuối đã giảm các lỗi lớn, nhưng vẫn có chi tiết chữ, biển số, phản chiếu hoặc hình dạng nhỏ không hoàn toàn tự nhiên.
5. **Độ đa dạng còn hạn chế:** G1 có hai ảnh chỉnh từ ảnh đã sinh; các ảnh cùng nhóm vẫn khá giống nhau về bố cục. Đây là dữ liệu bổ sung, chưa chứng minh đại diện đầy đủ giao thông thực tế.

## Gán nhãn

- Tệp: [`ai_images/boxes.xml`](../ai_images/boxes.xml), CVAT for images 1.1, task `Day17-ai-images`, đủ 25 ảnh và **157 box**.
- Thống kê: `person` 76, `car` 65, `bus` 16 (instance theo ảnh).
- `person`: người đi bộ và người lái xe hai bánh; `car`: ô tô con/xe tải/van; `bus`: xe buýt/xe khách. Không vẽ box cho bản thân xe máy hoặc xe đạp.
- Box theo phần nhìn thấy, không suy diễn phần bị che; bật `occluded` cho vật bị vật khác che và `truncated` khi bị cắt bởi mép ảnh. Không gán bóng đổ, người trong tranh/biển hiệu hoặc phản chiếu thành vật độc lập.
- Bỏ qua vật quá nhỏ, dưới khoảng 20×20 px, hoặc không phân biệt được hình dạng chắc chắn. Người trên xe hai bánh được bao theo phần người, không bao cả xe.
- Đã đối chiếu ảnh vẽ box theo từng nhóm, kiểm tra lớp/tọa độ/kích thước ảnh, và đọc lại XML bằng parser của repo. Nhãn 2D được rà theo ảnh; không có mask, depth hoặc visibility vật lý tự sinh cho bộ ảnh này.

## So với ảnh CARLA

| Khía cạnh | Bộ ảnh bổ sung | Lô CARLA |
|---|---|---|
| Bối cảnh | Thể hiện được nhà phố, ngõ hẹp và giao thông Việt Nam | Town03, khó đại diện trực tiếp đường Việt Nam |
| Tình huống | Bổ sung trẻ ở mép bus, người băng ngang đêm mưa, sương/ngược sáng, giờ tan tầm | Người nhìn thấy gần như toàn thân trong 30 frame, thiếu mức che khuất trung gian |
| Nhãn | Box phải rà và gán theo ảnh; không có thông tin 3D bảo đảm | Có mask instance/class, box, visibility từ mô phỏng, kiểm tra được tính nhất quán |
| Điều khiển | Prompt không bảo đảm đúng vật, vị trí hay mật độ; cần sinh lại và lọc | Có thể đặt actor, camera, thời tiết, seed và chạy lại có kiểm soát |
| Tính nhất quán | Ảnh trông tự nhiên hơn ở nhiều chi tiết nhưng có thể sai chữ, hình học và quan hệ vật thể | Có thể có lỗi bố trí/tiếp xúc mặt đường; hình học và metadata thuận lợi hơn cho truy vết |

Không suy từ mức chân thực thị giác rằng bộ ảnh này sẽ làm mô hình tốt hơn. Muốn kết luận cần huấn luyện đối chứng và đánh giá trên ảnh thật chưa dùng trong quá trình sinh/chọn ảnh.
