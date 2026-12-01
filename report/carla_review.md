# Report review lô ảnh CARLA

Kịch bản đối chiếu: [S-01 trong SCENARIO.md](../SCENARIO.md). Nhãn sử dụng: [labels_carla](../labels_carla/README.md); không dùng `data/class_pack/road/qc/v1.json`.

Phương pháp: đối chiếu từng ảnh RGB với overlay; kiểm tra box, số pixel và lớp trong `objects.json` với mask instance/class. Nhận xét ảnh tĩnh chỉ đánh giá biểu hiện nhìn thấy, không xác nhận được tốc độ, hướng chuyển động thực, khoảng cách 10–12 m, seed hoặc các giá trị thời tiết. “Có vẻ nhấc khỏi đường” là quan sát cần kiểm tra trong mô phỏng, chưa phải kết luận về nguyên nhân vật lý. Visibility mô tả phần hình học nhìn thấy, không đo độ sáng hay độ dễ nhận diện.

Các đề xuất lọc dưới đây dành cho bước tạo tập huấn luyện; giữ nguyên dữ liệu và nhãn CARLA gốc. Bản ghi có `bbox_xywh: null`/0 pixel không đủ để kết luận vật bị che hoàn toàn hay nằm ngoài ảnh, cũng không mặc nhiên là nhãn thiếu.


## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Xe buýt chắn ngang đường trước tòa nhà đỏ bên trái; người đi bộ ở giữa đường, phía trước thân xe, thấy trọn người. Trời tối và mặt đường có vùng bóng nhưng mưa rơi chưa rõ; tình huống chắn đường phù hợp S-01, còn người vừa ló khỏi xe chưa được thể hiện.
- Nhận xét nhãn: Nhãn người chính #3: 42×128 px, visibility 1.000. Mask người tách khỏi thân xe dù hai box chồng nhau; box bus bao cả gương nên có khoảng nền ở góc phải, không phải mặc nhiên bị lệch. Không thấy ô tô độc lập rõ trong RGB để kết luận thiếu nhãn.
- Cần cải thiện kịch bản: Giữ vị trí chắn ngang, nhưng đặt người khởi đầu sau đầu xe rồi lấy frame lúc lộ khoảng 25%, 50% và toàn thân; kiểm tra tiếp xúc bánh xe với đường và thêm biến thể mưa rõ hơn.


## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Xe buýt rất lớn trong khung, một phần phía sau bị cây che; người nằm gần đầu xe bên phải và hiện rõ toàn thân. Có đèn đường, phản chiếu trên mặt đường và tường đá bên phải; cảnh phù hợp ánh sáng đêm nhưng chưa thấy người bị xe buýt che.
- Nhận xét nhãn: Nhãn người chính #3: 48×145 px, visibility 1.000. Mask bus chừa phần cây phía trước, visibility bus 0,938 phù hợp có che khuất. Box person bám đầu đến chân; cây che bus không đồng nghĩa người cũng bị che.
- Cần cải thiện kịch bản: Dời điểm xuất phát người sang phía xa của xe buýt, thêm frame trước khi người ra khỏi mép đầu xe; đổi vị trí cây và tăng mức mưa ở một số biến thể để tránh lặp bố cục.


## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Đường rộng có cột đèn hai bên, xe buýt chắn gần ngang và người ở gần vạch vàng giữa đường. Người có viền hơi nhòe; trời tối nhưng đường khá sáng, chưa có dấu hiệu mưa mạnh. Xe buýt trông như có khe hở dưới bánh.
- Nhận xét nhãn: Nhãn người chính #3: 40×120 px, visibility 0.999. Mask và box person theo phần người quan sát được; visibility 0,999 gần hoàn toàn nhìn thấy. Box/mask bus bao thân và bánh, không có dấu hiệu sai lớp rõ trên overlay.
- Cần cải thiện kịch bản: Rà lại độ cao đặt xe và bước ổn định vật lý trước khi chụp; bổ sung người bị đầu xe che và biến thể mưa mạnh hơn trên cùng đoạn đường.


## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Cây ở vỉa hè trái che một phần đuôi xe buýt; người đứng trước khu vực bánh sau, một xe con đỏ hiện ở xa bên phải. Đèn đường và vệt sáng trên tường tạo cảnh đêm, nhưng người vẫn lộ toàn thân và đường khá vắng.
- Nhận xét nhãn: Nhãn người chính #3: 44×123 px, visibility 1.000. Bus có visibility 0,926; mask không tô lên cây. Xe đỏ bên phải có nhãn car, box 129×39 px, visibility 1,0 nên có thể giữ. Người không bị cây che trong frame này.
- Cần cải thiện kịch bản: Thêm xe con ở cự ly trung bình để đa dạng lớp car, thay đổi vị trí người sang mép đầu xe và lấy chuỗi xuất hiện từ sau xe; tránh để cây che cùng một vùng thân xe ở nhiều frame.


## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt gần chiếm hết bề ngang ảnh, người đi bộ ở giữa đường và phía phải có các chậu cây trên vỉa hè. Khoảng hở dưới bánh xe khá rõ, làm xe trông lơ lửng. Ánh sáng phù hợp chập tối nhưng chưa thấy mưa rơi rõ.
- Nhận xét nhãn: Nhãn người chính #3: 46×156 px, visibility 0.999. Bus và person được tách mask đúng ở vùng chồng hình. Car #4 chỉ còn box 77×5 px, 55 pixel mask, visibility 0,012: quá ít bằng chứng thị giác để học nhận diện xe; nên đánh dấu bỏ qua khi làm tập huấn luyện box, giữ nhãn gốc để truy vết.
- Cần cải thiện kịch bản: Hạ xe về mặt đường sau khi kiểm tra va chạm; đưa xe con đang bị che ra vị trí nhìn thấy nhiều hơn và thêm người có mức che khuất trung gian thay vì chỉ người lộ toàn thân.


## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Xe buýt nằm ngang trên đoạn đường cong, nền là nhà trắng mái đỏ và hàng rào thấp; người ở bên phải tâm ảnh, hiện rõ toàn thân. Đường có phản sáng, trời tối; chưa thể hiện người bất ngờ xuất hiện từ sau xe như mục tiêu khó của S-01.
- Nhận xét nhãn: Nhãn người chính #3: 44×138 px, visibility 1.000. Box person và mask bám người, bus có visibility 0,985. Không thấy vật person/car rõ ngoài hai đối tượng chính mà bị bỏ nhãn trên overlay; nhận xét này giới hạn ở RGB hiện tại.
- Cần cải thiện kịch bản: Đa dạng hướng đi của người trên đường cong, đặt một số lần xuất phát phía sau đầu xe; bổ sung xe con nhìn thấy được và kiểm tra khoảng hở bánh xe trước khi xuất ảnh.


## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Xe con màu tối nằm sát mép trái ảnh, xe buýt chắn đường bên phải và người ở gần giữa. Đường có phản chiếu đỏ; nền nhà đỏ khác nhóm tường đá nhưng vẫn lặp xe buýt và người chính. Người đi bộ hoàn toàn lộ trước xe.
- Nhận xét nhãn: Nhãn người chính #3: 38×119 px, visibility 1.000. Car #12 có box 207×71 px chạm biên trái, giữ được nhưng cần ghi nhận bị cắt bởi khung hình. Car #7 chỉ lộ dải 82×18 px, visibility 0,183 nên bỏ qua cho huấn luyện box thông thường. Mask person không bị nhập vào bus.
- Cần cải thiện kịch bản: Dịch camera hoặc xe trái để có cả ca nguyên xe và ca bị cắt khung; di chuyển xe sau bus để lộ đủ hình dạng, đồng thời thêm frame người mới ló ra từ mép bus.


## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm hoặc dưới kết cấu kín, có cột lớn bên trái và đèn trắng trên trần; mặt đường phản chiếu mạnh. Người ở phía trái xe buýt vẫn nhìn thấy toàn thân. Cảnh này hữu ích cho thiếu sáng nhưng không trực tiếp thể hiện mưa ngoài trời của S-01.
- Nhận xét nhãn: Nhãn người chính #3: 49×138 px, visibility 1.000. Mask bus dừng tại biên cột; người có box riêng sát phần nhìn thấy. Car #2 chỉ còn 38×9 px, visibility 0,031 và 185 pixel mask: giữ làm thông tin mô phỏng, bỏ qua khi huấn luyện box cần hình dạng xe rõ.
- Cần cải thiện kịch bản: Tách nhóm hầm khỏi nhóm mưa ngoài trời khi đánh giá; thêm frame ở cửa hầm để có chuyển tiếp ánh sáng và người bị xe buýt che trước khi bước ra.


## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Xe buýt chắn đường sát dãy nhà trắng có cửa sổ và điều hòa, người phía trước gần bánh đầu xe. Bánh xe trông tách khỏi mặt đường; đường còn khá sáng dù bầu trời tối. Không thấy hạt mưa rõ và mật độ vật thể trong khung thấp.
- Nhận xét nhãn: Nhãn người chính #3: 43×133 px, visibility 1.000. Box bus bao phần gương và bánh; person có box/mask riêng bám toàn thân. Nhãn hiện hữu phù hợp hai vật chính; không suy ra xe ngoài ảnh là nhãn thiếu từ các bản ghi không có pixel.
- Cần cải thiện kịch bản: Kiểm tra độ cao xe so với mặt đường, thêm ánh sáng đêm đa dạng và người xuất hiện từ sau đầu xe; cho xe khác đi qua khung thay vì chỉ tăng số xe trên toàn bản đồ.


## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong cạnh nhà thấp, cỏ và tường gạch; người đứng trước bánh sau xe buýt. Bóng đổ lớn dưới xe và khoảng hở bánh làm tiếp xúc mặt đường thiếu tự nhiên. Trời tối nhưng mưa chưa rõ, người không bị che.
- Nhận xét nhãn: Nhãn người chính #3: 45×129 px, visibility 1.000. Box person theo đầu và chân, mask tách khỏi bánh xe dù chúng gần nhau. Visibility bus 0,980 và person 1,0 phù hợp ảnh chủ yếu không che khuất.
- Cần cải thiện kịch bản: Cho xe ổn định vật lý trên đoạn cong trước khi chụp, thay đổi khoảng cách người với bánh xe và lấy thêm chuỗi người còn ở phía khuất; tăng độ đa dạng thời tiết.


## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Xe buýt ở xa hơn tương đối so với các frame xe chiếm gần kín ảnh; người nhỏ hơn, nằm gần giữa đường, nền là tường gạch và hàng cây. Có mảng phản chiếu dưới đèn nhưng không thấy mưa rõ. Người vẫn hiện toàn thân.
- Nhận xét nhãn: Nhãn người chính #3: 38×115 px, visibility 1.000. Person có box 38×115 px, đủ lớn để giữ và mask bám hình người. Bus có visibility 0,989; hai lớp chính tách được rõ. Chưa có ca người nhỏ đồng thời bị che trong frame này.
- Cần cải thiện kịch bản: Giữ frame này làm mức kích thước người nhỏ hơn, bổ sung cùng vị trí với người lộ một phần và biến thể khoảng cách camera 8/12/16 m; các khoảng cách này là đề xuất thử nghiệm.


## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt chiếm phần lớn ảnh trước dãy nhà nhiều tầng; người ở nửa trái, gần bánh sau và vạch vàng. Đường bóng, bầu trời tối nhưng thân xe sáng; khoảng hở bánh xe còn dễ nhận thấy. Bố cục S-01 có bus ngang đường, thiếu giai đoạn người bị che.
- Nhận xét nhãn: Nhãn người chính #3: 52×146 px, visibility 1.000. Person có box 52×146 px và visibility 1,0, sát đầu/chân trên overlay. Bus visibility 0,978; mask chừa vị trí người nằm phía trước. Không thấy lỗi lớp rõ.
- Cần cải thiện kịch bản: Giảm số frame có cùng tỷ lệ xe lớn, bổ sung khoảng cách xa hơn và người đi từ sau đầu xe; rà tiếp xúc bánh với mặt đường và ánh sáng thân xe so với nền.


## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Xe buýt chắn đường cạnh tường đá bên phải, một đốm sáng mạnh trên tường; người ở giữa lệch phải. Có phần xe khác ló ra bên trái và sát gầm bus; mưa rơi vẫn khó nhận biết dù đường có phản sáng.
- Nhận xét nhãn: Nhãn người chính #3: 36×113 px, visibility 1.000. Car #2 chỉ 80×6 px, visibility 0,028 nên bỏ qua cho box huấn luyện. Car #17 có box 23×29 px nhưng chỉ 410 pixel mask, visibility 0,265: giữ riêng như ca khó có che khuất sau khi rà, không coi là xe rõ toàn thân. Người vẫn gần như không bị che.
- Cần cải thiện kịch bản: Thay vị trí xe con để có các mức lộ 25/50/75%, bổ sung frame người ở phía khuất bus; giảm lặp nền tường đá và biến thiên ánh sáng đèn.


## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Xe con đỏ ở mép phải, người ở nửa trái phía trước bus và nền tường đá có đèn hắt. Mặt đường sáng và hơi bóng; trời tối nhưng không thấy mưa rơi rõ. Bus có khoảng hở dưới bánh và người vẫn lộ toàn thân.
- Nhận xét nhãn: Nhãn người chính #3: 48×140 px, visibility 1.000. Car #14 có box 181×59 px chạm biên phải ảnh, visibility 0,968; mask/box bao phần xe trong khung nên giữ với lưu ý bị cắt khung. Person và bus có nhãn riêng, không thiếu xe đỏ trên overlay.
- Cần cải thiện kịch bản: Lấy thêm frame xe đỏ nằm trọn khung, điều chỉnh vị trí bus sát mặt đường; bổ sung người xuất hiện tại đầu xe và các mức mưa khác nhau trên đoạn đường này.


## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Người ở sát mép đầu xe buýt bên phải, nền tường đá và đèn đường giống một số ảnh trước. Đây là vị trí gần tình huống ló khỏi xe nhưng người đã hiện toàn thân. Mưa chưa rõ; đường phản sáng và có vùng tối dưới bus.
- Nhận xét nhãn: Nhãn người chính #3: 38×122 px, visibility 0.999. Person có box 38×122 px, visibility 0,999; không nên gán là bị bus che chỉ vì box person chồng box bus. Mask nhìn thấy của hai đối tượng đã tách nhau.
- Cần cải thiện kịch bản: Chụp sớm hơn trong quỹ đạo người để thu các frame chỉ lộ đầu hoặc nửa người ở mép đầu xe; thay đổi hướng đi để có cả hai chiều băng qua.


## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Có hai người: người chính ở sát đầu bus và một người áo xanh trên vỉa hè phải, cạnh ghế và thùng rác. Đường có phản sáng, bối cảnh nhà dân; cả hai người đều hiện rõ, nên tăng đa dạng số người nhưng chưa bổ sung người bị bus che.
- Nhận xét nhãn: Nhãn người chính #3: 48×145 px, visibility 0.999. Cả person #3 và #7 đều có mask/box riêng, không bỏ sót người áo xanh; box lần lượt 48×145 và 53×187 px. Visibility gần 1,0 cho cả hai, nên giữ cả hai.
- Cần cải thiện kịch bản: Giữ người trên vỉa hè làm đối tượng nền, đưa người chính về phía khuất trước khi băng qua; thêm các nhân vật khác về vóc dáng và trang phục, kiểm tra tiếp xúc bus với đường.


## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt lớn chắn ngang đường, người ở bên trái gần bánh sau; nền là nhà thấp, tường gạch và hàng cây. Người tách khỏi nền khá rõ, đường có ít vùng phản sáng. Xe có vẻ nhấc khỏi mặt đường, chưa thể hiện mưa rõ.
- Nhận xét nhãn: Nhãn người chính #3: 53×148 px, visibility 1.000. Box người 53×148 px bám toàn thân; bus visibility 0,984, mask bao cả hai bánh và chừa vùng người đứng trước. Không có dấu hiệu người bị xe che trong frame này.
- Cần cải thiện kịch bản: Ổn định xe trên mặt đường và chuyển người sang phía xa của bus để tạo che khuất thực; bổ sung xe con nhìn thấy được trên tuyến đường thay vì lặp bố cục hai vật.


## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Xe buýt rất lớn, nền có hàng rào trắng, cây và mũi tên rẽ trên mặt đường; người nằm ở nửa phải trước thân xe. Ánh đèn phản chiếu rõ trên đường nhưng không thấy mưa rơi. Khoảng hở dưới bánh và bóng xe làm cảnh thiếu tự nhiên.
- Nhận xét nhãn: Nhãn người chính #3: 52×163 px, visibility 1.000. Person có box 52×163 px, visibility 1,0, không bị bỏ sót ở vùng thân xe trắng. Bus visibility 0,986; mask giữ được viền thân và bánh ở mức xem overlay.
- Cần cải thiện kịch bản: Giảm lặp các frame bus chiếm phần lớn ảnh, đặt xe và người theo quỹ đạo phù hợp làn rẽ; sửa tiếp xúc bánh xe, thêm người bị che một phần và thay đổi cường độ mưa.


## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Cảnh giao lộ có đèn tín hiệu đỏ, nhà gạch và vạch ngang đường; người đứng nghiêng nên dáng hẹp, xe buýt chắn giao lộ. Mặt đường phản sáng, bối cảnh đêm hợp S-01 nhưng người đã ở phía camera và hiện toàn thân.
- Nhận xét nhãn: Nhãn người chính #3: 27×126 px, visibility 1.000. Box person rộng 27 px, cao 126 px: hẹp do tư thế chứ chưa đủ căn cứ nói box sai. Mask theo dáng nghiêng; bus visibility 0,988. Nên giữ người này để đa dạng tư thế.
- Cần cải thiện kịch bản: Thêm các frame người bắt đầu băng qua gần vạch qua đường và phía khuất bus; đồng bộ trạng thái tín hiệu với các xe khác để tình huống giao lộ có bối cảnh hợp lý hơn.


## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Xe buýt ở dưới cầu hoặc đường trên cao, có dầm và cột lớn hai bên; người ở bên phải tâm ảnh gần bánh đầu xe. Đường bóng và sáng dưới đèn, nhưng vùng có mái che không cho bằng chứng trực tiếp về mưa ngoài trời.
- Nhận xét nhãn: Nhãn người chính #3: 41×128 px, visibility 1.000. Box/mask person tách được khỏi bánh đầu xe. Bus visibility 0,986; cột bên phải nằm cạnh đầu xe, chưa làm giảm nhiều phần bus nhìn thấy. Không nên suy ra có người bị cột che từ ảnh này.
- Cần cải thiện kịch bản: Lấy thêm frame ở ranh giới vùng dưới cầu và ngoài trời để so sánh mưa/ánh sáng; bắt đầu người từ phía khuất xe và thay đổi điểm đặt camera để tránh lặp cùng vị trí cột.


## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Xe con tối ở mép trái với đèn sáng, người phía trước gần bánh sau và bus chắn ngang đường tại giao lộ. Có phản chiếu và nền công trình phía xa; cảnh đa dạng hơn các ảnh chỉ hai vật, nhưng người vẫn không bị che.
- Nhận xét nhãn: Nhãn người chính #3: 54×154 px, visibility 1.000. Car #4 có box 129×77 px, visibility 0,580, mask thể hiện phần xe lộ ngoài bus: giữ như ca xe che một phần. Car #2 chỉ 6×2 px và 9 pixel mask, visibility 0,001: bỏ qua khi huấn luyện box. Person hiện toàn thân.
- Cần cải thiện kịch bản: Giữ ca xe con che một phần nhưng lấy thêm frame lộ nhiều hơn; bố trí người xuất phát từ phía xa của bus, kiểm tra độ cao xe và thêm mức mưa nhìn thấy rõ.


## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, cột lớn bên trái che phần đuôi bus; người ở nửa phải trước thân xe và vẫn thấy toàn thân. Trần sáng nhưng gầm và mặt đường tối; xe buýt trông nhấc khỏi mặt đường. Không thể đánh giá mưa từ vùng có mái này.
- Nhận xét nhãn: Nhãn người chính #3: 44×137 px, visibility 1.000. Bus visibility 0,862 phù hợp đuôi bị cột che; mask không tô lên cột, box vẫn là hình chữ nhật nên chứa cả một ít nền. Person visibility 1,0 và có box riêng đúng vị trí.
- Cần cải thiện kịch bản: Giữ như ca bus bị che, thêm vị trí camera để cột che người ở nhiều mức riêng biệt; sửa tiếp xúc bánh xe, bổ sung ảnh ngoài hầm để cân bằng mục tiêu đêm mưa.


## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Xe buýt lớn dưới dàn dầm, phía phải là nhà có cửa kính và cột, người gần giữa đường. Thân xe trắng sáng, đường có phản chiếu; người hiện toàn thân. Bánh xe có khoảng hở với đường và cảnh chưa thể hiện trực tiếp mưa.
- Nhận xét nhãn: Nhãn người chính #3: 49×153 px, visibility 1.000. Person có box 49×153 px, mask sát thân và hai chân; bus visibility 0,984. Hai mask không nhập nhau ở vùng người chồng lên thân xe, không thấy sai lớp rõ.
- Cần cải thiện kịch bản: Đổi điểm dừng bus dọc đoạn dưới cầu và thêm frame chuyển ra ngoài trời; điều chỉnh chiều cao xe, thay người/đường đi để có ca trẻ em và người bị che một phần.


## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Cột hầm lớn che giữa xe buýt; người chính là bóng tối trước mặt cột nên rất khó nhận ra trong RGB, dù overlay hiện rõ. Xe buýt bị che thật, còn người có độ tương phản thấp với cột. Đây là ca thiếu sáng, không phải bằng chứng mưa ngoài trời.
- Nhận xét nhãn: Nhãn người chính #3: 53×150 px, visibility 1.000. Bus visibility 0,660 phù hợp phần thân bị cột che; mask chừa vùng cột. Person visibility 1,0, box 53×150 px và 3.769 pixel mask: người tối không đồng nghĩa visibility thấp. Nên giữ làm ca tương phản thấp, tránh sửa nhãn thành bị che chỉ từ độ tối.
- Cần cải thiện kịch bản: Thêm biến thể chiếu sáng vào người và thay vị trí cột/người để phân biệt thiếu sáng với che khuất; tạo thêm frame người thực sự ở sau xe buýt và ảnh ngoài hầm.


## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh tối tại vạch qua đường, xe buýt chắn ngang, người ở nửa phải và một phần xe đỏ ló sau đầu bus. Mặt đường ướt phản chiếu rõ hơn nhiều ảnh sáng, nhưng hạt mưa vẫn khó thấy. Người vẫn hiện toàn thân phía trước xe.
- Nhận xét nhãn: Nhãn người chính #3: 33×117 px, visibility 1.000. Car #6 có box 57×36 px, visibility 0,457: giữ như ca che một phần sau khi rà. Car #2 chỉ 3×3 px, 7 pixel mask, visibility 0,002: không phù hợp làm box nhận diện thông thường. Person có mask riêng dù RGB tối.
- Cần cải thiện kịch bản: Giữ điều kiện tối và vạch qua đường, thêm biến thể mưa rõ hơn; lấy chuỗi người ở sau bus rồi bước ra và cho xe đỏ lộ dần để có mức che khuất đa dạng.


## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu với dầm kéo dài về phía trái, bus ở gần và người giữa đường. Có một xe rất nhỏ phía xa bên trái; đường phản sáng nhưng vùng dưới mái không cho thấy mưa rơi trực tiếp. Khoảng hở dưới bánh bus vẫn rõ.
- Nhận xét nhãn: Nhãn người chính #3: 48×146 px, visibility 1.000. Car #4 có visibility 1,0 nhưng box chỉ 9×4 px, 27 pixel mask: quá nhỏ nên bỏ qua cho huấn luyện box, cho thấy visibility cao chưa đủ để chọn mẫu. Person 48×146 px và bus đều đủ lớn để giữ.
- Cần cải thiện kịch bản: Đưa xe xa lại gần để kích thước đủ nhận diện; rà độ cao bus và thêm chuỗi người bị che ở mép xe. Bổ sung frame ngoài vùng mái để thể hiện yêu cầu đêm mưa.


## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Cảnh rất tối cạnh tường đá; một kết cấu tối lớn bên trái che đuôi bus. Người là bóng mảnh sát mép vùng che, khó nhận ra nhưng thấy hình dáng. Mặt đường phản chiếu mạnh; không đủ căn cứ gọi người bị che nhiều chỉ từ ảnh tối.
- Nhận xét nhãn: Nhãn người chính #3: 29×131 px, visibility 1.000. Bus visibility 0,797, mask loại phần bị kết cấu bên trái che. Person có box 29×131 px, visibility 1,0; box hẹp phù hợp phần dáng nghiêng được thấy. Giữ như ca thiếu sáng, đối chiếu mask khi rà biên người.
- Cần cải thiện kịch bản: Bổ sung mức phơi sáng khác nhau cho cùng bố cục, cho người đi từ vùng khuất ra vùng sáng và bố trí một số frame người bị bus che thực sự; tránh chỉ có che khuất của bus.


## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Xe buýt chắn ngang trước nhà nhiều tầng; người chính ở sát đầu xe và thêm một người áo tối trên vỉa hè phải. Đường khá sáng với phản chiếu; trời tối nhưng mưa chưa rõ. Cả hai người đều hiện trọn trong khung.
- Nhận xét nhãn: Nhãn người chính #3: 53×152 px, visibility 1.000. Person #3 và #29 đều có box/mask, lần lượt 53×152 và 40×92 px; người phụ không bị bỏ sót. Visibility lần lượt 1,0 và 0,999; bus 0,980. Giữ cả hai người để tăng biến thiên kích thước.
- Cần cải thiện kịch bản: Giữ người phụ trên vỉa hè và thêm một người xuất hiện sau bus; thay đổi quỹ đạo, vóc dáng, thời tiết, đồng thời lấy frame ở vị trí xe buýt gần mặt đường tự nhiên hơn.


## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Đường tại giao lộ có đèn tín hiệu, xe buýt gần ngang và người ở nửa trái gần bánh sau. Có bóng nhòe/viền mờ quanh người và xe; đường phản sáng nhưng mưa rơi chưa rõ. Người vẫn lộ toàn thân phía trước bus.
- Nhận xét nhãn: Nhãn người chính #3: 40×131 px, visibility 1.000. Box person 40×131 px theo vùng người gọn hơn quầng nhòe; không nên mở rộng box chỉ để ôm toàn bộ vệt mờ ánh sáng. Bus visibility 0,982, mask tách lớp person khỏi thân xe.
- Cần cải thiện kịch bản: Kiểm tra thiết lập chuyển động/phơi sáng để phân biệt nhòe thật với lỗi dựng hình; thêm tốc độ người khác nhau và frame xuất hiện từ phía khuất bus tại giao lộ.


## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Xe buýt nằm ngang cạnh tường đá, người ở nửa phải; vùng sáng mạnh trên tường và phản chiếu dưới gầm nổi bật. Một phần xe con chỉ ló ở dưới đuôi bus. Khung cảnh đêm phù hợp một phần S-01 nhưng người không bị che.
- Nhận xét nhãn: Nhãn người chính #3: 38×117 px, visibility 1.000. Car #2 có box 81×11 px, visibility 0,094 và 428 pixel mask: nên bỏ qua cho box huấn luyện thông thường, không kéo box ra toàn bộ xe tưởng tượng phía sau. Person 38×117 px và bus có mask tách rõ.
- Cần cải thiện kịch bản: Dịch xe con ra ngoài phần che để lấy các mức nhìn thấy lớn hơn; giảm lặp nền tường đá, thay ánh sáng và đặt người xuất phát sau đầu xe để bổ sung tình huống còn thiếu.


## Tổng kết cả lô

### Kết quả đối chiếu nhãn

- Đã review 30/30 ảnh trong mẫu báo cáo. Có 30 instance bus, 32 instance person và 14 instance car có pixel nhìn thấy. Đây là số instance theo từng ảnh, không phải số vật duy nhất trong thế giới mô phỏng.
- Kiểm tra toàn bộ 30 cặp mask: box trong JSON khớp hình chữ nhật bao pixel instance; số `visible_pixels` khớp mask; các pixel instance mang đúng lớp person/car/bus trong mask class. Kết quả này xác nhận tính nhất quán giữa các tệp nhãn, không tự chứng minh mọi biên mask đều đúng với RGB. Khi xem overlay, chưa thấy lỗi lớp hoặc thiếu đối tượng lớn rõ ràng; vật nhỏ, vùng tối và các chi tiết qua cửa kính cần thận trọng.
- Cả 32 person có pixel nhìn thấy đều có visibility từ 0,999 đến 1,000. Trong 30 ảnh này chưa có ví dụ person nhìn thấy một phần với visibility thấp hoặc trung bình. Người tối ở `ba18d40f.png` và `dc597ecd.png` là ca khó về độ tương phản, không phải person có visibility thấp theo nhãn.
- Có 8 instance car có ít nhất một chiều box dưới 20 px, gồm `2b359456.png`, `3c3a5540.png`, `40394169.png`, `659549ba.png`, `a3cc7d29.png`, `cac46a37.png`, `d5f2d73a.png`, `f49a4e3a.png`. Đề xuất đánh dấu bỏ qua cho huấn luyện box thông thường, đồng thời bảo toàn nhãn gốc. Ví dụ xe 9×4 px ở `d5f2d73a.png` có visibility 1,0 nhưng vẫn quá nhỏ.

### 3 vấn đề lặp lại nhiều nhất

1. **Thiếu biến thiên che khuất của người, dù đây là mục tiêu chính của S-01.** Người chính thường nằm ở phía camera, đứng trước thân hoặc bánh xe và lộ toàn thân, ví dụ `0043cbf5.png`, `72f550e0.png`, `e04b23dc.png`. Box chồng lên bus không có nghĩa người bị bus che. Lô có bus bị cây/cột che, nhưng chưa thay thế được tình huống người mới ló ra sau xe buýt.
2. **Tiếp xúc xe buýt với mặt đường thiếu tự nhiên trong nhiều frame.** Ở `2b359456.png`, `4cdef839.png`, `96ed17c4.png`, `d5f2d73a.png`, khoảng hở và bóng dưới bánh làm bus trông như nhấc khỏi đường. Cần kiểm tra cao độ, va chạm, độ dốc mặt đường và thời điểm chụp sau bước ổn định vật lý; chưa thể chốt nguyên nhân chỉ từ RGB.
3. **Độ đa dạng điều kiện quan sát còn hạn chế so với mục tiêu đêm mưa.** Hầu hết ảnh có cùng mẫu bus trắng/xanh và người chính mặc trang phục tương tự; nhiều ảnh lặp nền tường đá (`1ec8b76a.png`, `659549ba.png`, `72f550e0.png`, `f49a4e3a.png`). Đường bóng và đèn phản chiếu khá rõ nhưng hạt mưa khó phân biệt. Nhóm hầm/dưới cầu (`40394169.png`, `aa16401a.png`, `ba18d40f.png`) hữu ích cho thiếu sáng nhưng không thể hiện trực tiếp mưa ngoài trời. Số vật nhìn thấy trong nhiều frame thấp; không thể từ đó xác nhận hoặc phủ nhận số xe/người trên toàn bản đồ.

### Tình huống còn thiếu

- Chuỗi trước–trong–sau khi người bước khỏi phía khuất bus, đặc biệt person có visibility khoảng 0,25/0,50/0,75; người xuất hiện ở cả đầu và đuôi xe, nhiều khoảng cách.
- Trẻ em, người có vóc dáng/trang phục khác, nhiều người băng qua; hai người phụ ở `8a6f0943.png` và `e04b23dc.png` mới bổ sung ít ví dụ.
- Các mức mưa rõ ràng, sương dày và ngược sáng; phân tách ảnh ngoài trời với ảnh hầm để đánh giá đúng mục tiêu thời tiết.
- Xe con đủ lớn và nhìn thấy rõ ở nhiều vị trí; hiện có nhiều car chỉ còn dải dưới gầm hoặc vài pixel. Cần thêm giao thông đi vào vùng camera, thay vì chỉ tăng số actor trên bản đồ.
- Bối cảnh đường phố Việt Nam, ngõ hẹp và giờ tan tầm đông; đây là các hướng phù hợp để bổ sung bằng 5 nhóm ảnh AI.

### Đề xuất kịch bản cho lần chạy sau

1. **Giữ một cấu hình đối chứng S-01** với các tham số yêu cầu, ghi lại metadata thực tế khi chạy. Không suy ngược seed, khoảng cách hay cường độ mưa từ ảnh.
2. **Kiểm tra bố trí vật lý trước khi xuất:** đặt bus theo mặt đường, kiểm tra va chạm với cột/tường, cho mô phỏng ổn định rồi xác nhận bánh tiếp xúc đường. Loại frame xuyên vật hoặc lơ lửng rõ.
3. **Tạo quỹ đạo che khuất chủ động:** cho người khởi đầu ở phía xa bus, đi qua mép đầu/đuôi; lấy mẫu theo visibility mục tiêu khoảng 0,25/0,50/0,75/1,00, lưu riêng frame chưa thấy người. Thử khoảng cách camera–bus 8/12/16 m và hai hướng băng qua; đây là các biến thể đề xuất ngoài cấu hình gốc.
4. **Tạo các nhóm thời tiết/ánh sáng có đối chứng:** so sánh mức mưa 20/42/70 và mặt trời −8°/−15°; biến thiên độ ướt mặt đường, đèn và sương. Kiểm tra RGB để bảo đảm thay đổi nhìn thấy được. Nhóm có mái che được báo cáo riêng.
5. **Đa dạng vật và nền:** thay người chính bằng nhiều blueprint, có trẻ em nếu bộ mô phỏng hỗ trợ; bố trí xe con trong vùng nhìn camera với box đủ lớn, cân bằng đường dân cư, giao lộ và dưới cầu. Lưu thêm seed khác nhau thay vì chỉ thay frame trên cùng bố cục.
6. **QC và chọn mẫu:** kiểm tra box/mask/lớp như trên; thống kê theo kích thước, visibility, cảnh và thời tiết. Bỏ qua box cực nhỏ trong tập huấn luyện thông thường, tách ca che khuất nặng thành tập khó, giảm frame gần trùng nhau. Bảo toàn nhãn và metadata gốc để truy vết.
