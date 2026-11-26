# Báo cáo Day 13 — Nguyễn Tuấn Điệp, 2A202603057

## 1. Kết luận trước

- **Thông tin chung:** Học viên Nguyễn Tuấn Điệp — MSSV `2A202603057` · Task `D13-2A202603057` · 10 frame được giao: `s01f01`, `s01f55`, `s02f18`, `s02f54`, `s03f01`, `s03f55`, `s04f10`, `s04f43`, `s05f03`, `s05f41`.
- **Môi trường làm việc:** Windows 11, trình duyệt Google Chrome, CVAT Server `v2.81.0` (chạy Docker local tại `http://localhost:8080`). Làm bài độc lập trên máy cá nhân (chưa ghép cặp ngồi cạnh để đổi kiểm trực tiếp).
- **Tổng kết kết quả gán nhãn:** Toàn bài mình đã vẽ tổng cộng **101 cuboid** dạng Shape trong bán kính `≤ 50 m`; hai frame ít hộp nhất là `s03f55` và `s04f43` (cùng **6 cuboid**) do mật độ xe trong vùng `30 m` thưa hơn và một số cụm ở xa trên `40 m` quá ít điểm, không đủ cơ sở `15%–20%` thể tích để vẽ đoán. Phiếu `selfcheck` ghi nhận **11/101 cuboid** có cờ cảnh báo (chủ yếu là cờ biên kích thước ở các xe xa hoặc vướng gương/vật sát cạnh; 0 hộp rỗng, 0 hộp chồng đè, 0 hộp ngược trục dài–rộng). Mình tự tin nhất ở **độ cao đáy hộp (`z_bottom`) và hướng mũi tên `yaw`** của các xe trong tầm `30 m`, còn phần khó và dễ sai số nhất là **ước lượng chiều dài thực của các xe hai bánh và xe con ở khoảng cách `35 m – 50 m`** khi chỉ thấy 1 mặt quét thưa điểm.

**Cách thao tác CVAT 3D đã thực hiện:**
1. **Đổi góc nhìn:** Trên khung Perspective giữ chuột trái kéo để xoay góc nhìn 3D (xoay thẳng từ trên xuống để quan sát toàn cảnh 360°), giữ chuột phải kéo để dời tâm nhìn, lăn con lăn chuột để thu phóng và nháy đúp vào khoảng trống để quay về góc nhìn mặc định.
2. **Vẽ và chỉnh một cuboid:** Chọn công cụ Cuboid trên thanh trái, chọn đúng class rồi bấm **Shape** (không dùng Track), rê hộp tới cụm điểm LiDAR và nháy đúp để đặt; sau đó chỉnh tâm, chiều dài, chiều rộng và góc xoay `yaw` trên khung **Top**, rồi hạ sát đáy chạm mặt đường và chỉnh chiều cao trên hai khung **Side** và **Front** (tránh xoay nghiêng hộp ở Side/Front).
3. **Kiểm tra hướng và ảnh camera:** Bật tùy chọn **Appearance → Cuboid orientation** để hiện vạch mũi tên đỏ (`+X`) chỉ dọc về phía đầu xe hoặc hướng di chuyển, đối chiếu với 7 khung ảnh camera (`cam01`–`cam09`) và chạy `python scripts/lab.py sync` để xem ảnh chiếu tổng hợp trong `work/xem/`.

## 2. Đọc frame (Bước 2)

Hai frame đọc kỹ là `s01f01` và `s01f55`. Ảnh minh họa: `t1-s01f01-3d.png`, `t1-s01f01-top.png`, `t1-s01f55-3d.png`, `t1-s01f55-top.png`.

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| `s01f01` | Phía trước xe (`-y`) hướng lên **cạnh trên** của ảnh; trục `+x` chỉ sang **cạnh trái**, trục `+y` chỉ xuống **cạnh dưới** (phía sau xe) | Khu vực gần xe khá phẳng, thấp hơn LiDAR khoảng `1,7 m – 1,8 m`; sang phía xa bên kia ngã tư (`~30 m`) mặt đường thoải thấp dần xuống khoảng `2,0 m – 2,1 m` | Xe tải phía trước lệch trái ở khoảng `41,4 m` (`s01f01#15`, `170` điểm) | Đủ 5 loại: `Car`, `Bus`, `Truck`, `Cyclist`, `Pedestrian` | Phía sau (`cam09`) có dãy xe con cùng chiều ở `9,6 m – 17,2 m`; bên phải (`cam07`, `cam08`) có người đi bộ (`~16,2 m`), người đi xe hai bánh (`11,9 m`), xe con (`21,2 m`) và xe buýt (`32,4 m`); bên trái (`cam05`, `cam06`) có xe con ở `20,2 m` | Một vài cụm nhỏ dưới `10` điểm dọc thềm vỉa hè xa `> 35 m` sát lùm cây và cột đèn, khó tách rời người đứng yên với vật tĩnh |
| `s01f55` | Phía trước xe (`-y`) hướng lên **cạnh trên** của ảnh; trục `+x` chỉ sang **cạnh trái**, trục `+y` chỉ xuống **cạnh dưới** | Mặt đường phẳng đều dọc trục đường thẳng, thấp hơn LiDAR ổn định khoảng `1,8 m` (`z_bottom` quanh `-1,79 m` đến `-1,86 m`) | Nhóm xe hai bánh phía trước lệch phải ở `38,4 m – 41,7 m` và xe con phía sau ở `38,9 m` | `Car`, `Cyclist` | Ngay phía sau (`cam09`) có 2 xe con ở gần (`6,6 m` và `7,3 m`) cùng 1 xe con ở xa `38,9 m`; lệch trái phía trước (`cam05`, `cam01`) có các xe con ở làn bên cạnh cách `11,8 m – 22,4 m` | Các vệt điểm mảnh ở rìa phải xa trên `42 m` bị che khuất một phần sau dải phân cách/hàng cây, nhìn camera quá nhỏ nên không gán |

**Đối chiếu vai trò của Camera và LiDAR từ hai frame trên:**
- **3 điều chỉ Camera cho biết:** (1) Phân biệt rõ **đầu xe và đuôi xe** (nhờ cụm đèn pha/kính chắn gió trước so với cụm đèn hậu đỏ) để đặt mũi tên `yaw` không bị ngược `180°`; (2) Phân biệt chính xác loại phương tiện có kích thước gần nhau như xe bán tải/van chở hàng (`Truck`) với SUV chở người (`Car`), hoặc người đang lái xe hai bánh (`Cyclist`) với người dắt bộ (`Pedestrian`); (3) Nhận diện màu sắc xe, vạch kẻ làn đường và vật thể thật ở xa khi đám mây điểm chỉ còn vài chấm thưa.
- **3 điều chỉ LiDAR cho biết:** (1) Khoảng cách ngang `dist_m` và tọa độ 3D `(x, y, z)` chính xác tới từng xăng-ti-mét trong không gian `360°` (kể cả ở góc nối mù giữa hai camera); (2) Độ cao thực của mặt đường quanh từng bánh xe để đặt đáy hộp `z_bottom` chạm đất mà không bị đánh lừa bởi phối cảnh 2D; (3) Kích thước vật lý thực `Dài × Rộng × Cao` tính bằng mét của các phương tiện ở gần không bị biến dạng co nhỏ theo chiều sâu như trên ảnh.

**Tám frame lướt:**

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| `s02f18` | Cạnh trên (`-y` hướng lên trên) | Có làn xe ngược chiều chạy sát bên trái không có dải phân cách cứng cao; ở rìa trước `49,3 m` xe con chỉ còn dải điểm mỏng thấp |
| `s02f54` | Cạnh trên (`-y` hướng lên trên) | Hai chiều xe chạy song song khá thoáng; các xe ở trên `32 m – 48 m` bị thưa điểm nhanh chỉ thấy mặt cản gần LiDAR |
| `s03f01` | Cạnh trên (`-y` hướng lên trên) | Xe dừng/di chuyển chậm theo hàng dày ở gần gốc LiDAR, xe trước che khuất phần đầu/đuôi của xe nối đuôi phía sau (`s03f01#8`, `#11`) |
| `s03f55` | Cạnh trên (`-y` hướng lên trên) | Có 2 xe buýt lớn ở `21,5 m` và `32,4 m` tạo vùng bóng che rộng làm khuyết hẳn các vòng tia LiDAR phía sau thân xe buýt |
| `s04f10` | Cạnh trên (`-y` hướng lên trên) | Lưu lượng đông ở cả hai chiều qua dải phân cách bên trái (`x ≈ 5,5 m`), có xe buýt lớn ở `27,2 m` bị che một phần |
| `s04f43` | Cạnh trên (`-y` hướng lên trên) | Khung cảnh thoáng, ít phương tiện gần, các xe phía trước và phía sau cách xa `24 m – 45,6 m` nên mật độ điểm giảm mạnh |
| `s05f03` | Cạnh trên (`-y` hướng lên trên) | Có xe con sát ngay bên phải (`3,30 m`, `5431` điểm) và xe tải lớn ngay phía sau (`11,12 m`, `3132` điểm) chắn một góc quét phía sau |
| `s05f41` | Cạnh trên (`-y` hướng lên trên) | Xe buýt rất lớn nằm sát phía sau bên trái (`6,06 m`, tới `11372` điểm) tạo mảng bóng tối LiDAR lớn ngay sau thân xe |

## 3. Ba cuboid có hướng dẫn (Bước 3)

Ảnh chụp minh họa: `t2-a-car.png`, `t2-b-bus-truck.png`, `t2-c-ped-cyclist.png`.

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | `s01f01`, `idx 1` | `Car` | Đúng (`271,5°`, dọc chiều xe chạy về `-y`) | Có (`z_bottom = -1,799 m`, hở đường `0,01 m`) | Đã kiểm đủ 3 view và `cam01`/`cam05` | Trong khoảng (`4,457 m × 1,888 m × 1,485 m`, khớp Sedan `3,8–5,0 m × 1,70–1,90 m × 1,40–1,60 m`) |
| (b) xe buýt hoặc xe tải | `s01f01`, `idx 15` | `Truck` | Đúng (`87,6°`, xe tải ngược chiều hướng `+y`) | Có (`z_bottom = -1,808 m`, khớp mặt đường) | Đã kiểm đủ 3 view và `cam03` | Trong khoảng (`6,382 m × 2,268 m × 2,905 m`, khớp Xe tải hộp `5,5–9,0 m × 2,00–2,55 m × 2,40–3,50 m`) |
| (c) người đi bộ hoặc xe hai bánh | `s01f01`, `idx 8` | `Pedestrian` | Đúng (`89,5°`, theo hướng bước đi) | Có (`z_bottom = -1,710 m`, hở đường `0,08 m`) | Đã kiểm đủ 3 view và `cam07` | Trong khoảng (`0,700 m × 0,530 m × 1,728 m`, khớp Người lớn `0,4–0,9 m × 0,5–0,9 m × 1,50–1,95 m`) |

- **Ghi nhận vòng hiệu chuẩn:** Ở vòng hiệu chuẩn trên task chung, sai lệch dễ gặp nhất giữa các bài là **cách kéo bù phần thân xe bị khuất bóng LiDAR** (người chỉ ôm phần điểm chữ L nhìn thấy nên hộp bị ngắn, người kéo dư) và **nhầm chiều mũi tên đỏ `+X`** giữa xe xuôi chiều (`~270°`) với xe ngược chiều (`~90°`). Thống nhất theo guideline: mũi tên đỏ `+X` luôn chỉ về đầu xe / hướng di chuyển thực tế trên camera, và khi xe chỉ lộ một mặt quét thì phải kết hợp ảnh camera với kích thước tham chiếu Bảng 4.3 để bao đủ phần khuất suy luận được.
- **Các vật bỏ qua vì không đủ cơ sở:** (1) Tại `s01f55`, góc phía trước bên phải ngoài `43 m` có vài chấm điểm rời rạc cạnh lùm cây nhưng trên `cam01`/`cam03` bị tối và quá nhỏ không nhận diện được hình dáng xe hay vật tĩnh (`LOW_VISIBILITY`, `UNCERTAIN_SCOPE`); (2) Tại `s04f43`, ở rìa xa gần `50 m` có vệt điểm dưới `15%` thể tích xe và bị khuất trên ảnh camera nên bỏ qua không đoán mò (`UNCERTAIN_SCOPE`).

## 4. Bốn hiện tượng chất lượng (Bước 4)

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | `s03f55` / `t4-1-bong-che.png` / frame cá nhân `D13-2A202603057` | **Giả thuyết:** Thân kim loại lớn và cao (`3,231 m`) của xe buýt `s03f55#6` (và tương tự ở `s05f41#1`) chắn hoàn toàn các tia laser phát thẳng từ gốc LiDAR, khiến tia không truyền xuyên qua phía sau xe được | Ngay phía sau thân xe buýt xuất hiện một rẻ quạt tối đen mất hẳn các vòng điểm mặt đường và khuyết một phần thân các xe đi phía sau | Với vật bị che một phần mà vẫn thấy `≥ 15%–20%` thể tích hoặc nhìn rõ trên camera thì bật `Occluded = true` và vẽ hộp bao trọn cả phần khuất suy luận được; vùng tối hoàn toàn không thấy gì trên cả camera thì không đoán |
| 2. Thưa ở xa | `s02f18` / `t4-2-thua-o-xa.png` / frame cá nhân `D13-2A202603057` | **Giả thuyết:** Các tia LiDAR phân kỳ theo góc quét dọc và ngang nên càng ra xa khoảng cách giữa hai tia kế cận càng giãn rộng, chỉ còn 1–2 vệt tia quét trúng phần cản xe | Xe con `s02f18#12` ở `49,28 m` chỉ còn `31` điểm nằm thành vệt mỏng (chiều cao điểm đo được chỉ `1,092 m`), khó thấy rõ nóc và đuôi xe | Nếu còn thấy khoảng `15%–20%` thể tích hoặc ảnh camera (`cam03`) xác nhận rõ xe thì mới vẽ và tham chiếu Bảng 4.3; nếu ít hơn và camera không rõ thì bỏ qua, ghi nhận `LOW_VISIBILITY` / `UNCERTAIN_SCOPE` |
| 3. Phản xạ thấp / ít điểm bất thường | `s01f55` / `t4-3-phan-xa-thap.png` / frame cá nhân `D13-2A202603057` | **Giả thuyết:** Bề mặt sơn tối màu hoặc mặt kính chắn gió nghiêng của xe làm hấp thụ tia hồng ngoại hoặc phản xạ gương lệch ra ngoài đầu thu LiDAR, kết hợp góc chiếu xiên | Xe con `s01f55#9` ở cự ly trung bình `16,92 m` chỉ thu được `98` điểm, ít hơn hẳn các xe cùng tầm `15 m – 17 m` như `s01f01#5` (`17,22 m` có `729` điểm) | Không vội coi ít điểm là vật nhỏ; cần đối chiếu kỹ ảnh camera để xác nhận đúng kích thước thật của xe con theo Bảng 4.3, tránh vẽ hộp bị hụt chiều cao hoặc chiều dài |
| 4. Điểm lạ | `s02f35` / `t4-4-diem-la.png` / mượn từ **task chung `D13-HC485087`** | **Giả thuyết:** Hiện tượng phản xạ đa đường (multipath) khi tia laser đập qua bề mặt kính hoặc thân xe bóng gần đó rồi mới phản hồi về cảm biến, làm thời gian bay của xung dài hơn thực tế nên máy tính ra tọa độ âm sâu dưới lòng đất | Một cụm khoảng `46` điểm nằm lơ lửng ở phía sau bên trái cách `~29 m` tại độ cao `z ≈ -13,5 m` (sâu hơn mặt đường thật tới khoảng `11 m`) | Tuyệt đối **không gán thành vật thể** (tránh tạo nhãn giả làm hỏng dữ liệu huấn luyện), và khi căn đáy hộp các xe trên đường không được kéo đáy chạy theo các điểm nhiễu âm dưới đất |

## 5. Số từ cuboid của tôi (Bước 5)

Số liệu trích xuất trực tiếp từ `submission/D13-2A202603057-bangA.csv` và `submission/D13-2A202603057-tukiem.csv`:

| Cuboid (frame, idx, class) | z | h | z đáy = z − h/2 | dist_m | r = √(x²+y²+z²) | yaw_deg | Nhận xét (lơ lửng / chìm / chạm đường) |
|---|---|---|---|---|---|---|---|
| `s01f01`, `idx 1`, `Car` | `-1,057 m` | `1,485 m` | `-1,799 m` | `4,23 m` | `4,36 m` | `271,5°` | **Chạm đường** (`ground_gap = 0,01 m`, sát khít mặt đường quanh xe) |
| `s03f55`, `idx 6`, `Bus` | `-0,112 m` | `3,231 m` | `-1,727 m` | `21,53 m` | `21,53 m` | `87,0°` | **Chạm đường** (`ground_gap = 0,17 m`, nằm trong ngưỡng bám mặt đường phẳng) |
| `s01f01`, `idx 3`, `Cyclist` | `-0,647 m` | `1,324 m` | `-1,309 m` | `11,94 m` | `11,96 m` | `284,6°` | Cao hơn mặt đường lòng xe khoảng `0,36 m` (`ground_gap = 0,36 m`, hơi cao nhẹ do đi gần phần thềm/lề và phần gầm bánh xe hai bánh thưa điểm, chưa vượt ngưỡng cờ lơ lửng `0,45 m`) |

- **(a) Cuboid gần nhất và xa nhất:**
  - **Gần nhất:** `s05f03, idx 1` (`Car`, tâm tại `x = -3,265 m`, `y = -0,446 m`, `z = -0,851 m`) có khoảng cách ngang **`dist_m = 3,30 m`** và khoảng cách 3D **`r = 3,40 m`**.
  - **Xa nhất:** `s02f18, idx 12` (`Car`, tâm tại `x = 5,865 m`, `y = -48,933 m`, `z = -1,481 m`) có khoảng cách ngang **`dist_m = 49,28 m`** và khoảng cách 3D **`r = 49,31 m`** (ở xa `z` rất nhỏ so với `x, y` nên `r` gần như bằng `dist_m`).
- **(b) So sánh kích thước với Bảng 4.3:**
  - **Xe hai bánh (`s01f01, idx 3`, `Cyclist`):** `length = 1,514 m`, `width = 0,804 m`, `height = 1,324 m`. So với Bảng 4.3 (Xe đạp/xe máy có người: dài `1,6 – 2,3 m`, rộng `0,50 – 0,95 m`, cao `1,40 – 1,90 m`), chiều rộng `0,804 m` nằm chuẩn trong khoảng, còn chiều dài `1,514 m` và chiều cao `1,324 m` hụt nhẹ khoảng `0,08 m` dưới cận dưới vì tia LiDAR ở `11,94 m` không bắt trúng chóp lốp trước mảnh và phần tiếp đất sát mặt đường.
  - **Xe con (`s01f01, idx 6`, `Car`):** `length = 4,158 m`, `width = 2,539 m`, `height = 1,757 m`. So với Bảng 4.3 (dài `3,8 – 5,3 m`, rộng `1,70 – 2,10 m`, cao `1,40 – 2,10 m`), chiều dài và chiều cao hoàn toàn hợp lệ, riêng **chiều rộng `2,539 m` vượt ngoài khoảng `1,70 – 2,10 m`** vì hộp đang bao cả phần gương chiếu hậu hai bên và vệt điểm tán xạ ngang hông khi xe vào cua nhẹ ở ngã tư (`20,22 m`).
- **(c) Góc `yaw_deg` của xe cùng chiều và xe ngược chiều:**
  - Xe cùng chiều phía trước `s01f55, idx 1` (`Car`, `y = -8,720 m`) có **`yaw_deg = 269,0°`**, rất sát mốc **`270°`** (chỉ thẳng theo chiều `-y`).
  - Xe ngược chiều bên làn trái `s01f01, idx 12` (`Car`, `x = 12,806 m, y = -27,881 m`) có **`yaw_deg = 90,8°`**, rất sát mốc **`90°`** (chỉ ngược lại theo chiều `+y`).

**Mật độ theo khoảng cách (4 cuboid `Car` ở các cự ly tăng dần):**

| Cuboid (frame, idx, class) | dist_m | Số điểm (`points_in`) |
|---|---|---|
| `s05f03`, `idx 1`, `Car` | `3,30 m` | `5431 điểm` |
| `s04f43`, `idx 1`, `Car` | `6,78 m` | `1933 điểm` |
| `s04f10`, `idx 3`, `Car` | `15,00 m` | `786 điểm` |
| `s04f43`, `idx 2`, `Car` | `26,43 m` | `176 điểm` |

- **Quy luật mật độ:** Khi khoảng cách tới LiDAR tăng lên **gấp `2` lần** thì số điểm thu được trên thân xe giảm còn khoảng **`1/3` đến `1/4`** (xấp xỉ tỉ lệ nghịch với bình phương khoảng cách), khớp sát với xu hướng đường cong trung vị trên slide bài giảng (`1968 điểm` ở `0–10 m`, `718 điểm` ở `10–20 m`, `214 điểm` ở `20–30 m`, `72 điểm` ở `30–40 m`).
- **Tự kiểm và chỉnh sửa:**
  - **Hai cuboid đã sửa sau `preview` / `selfcheck`:** (1) **`s01f01, idx 10` (`Bus`, `32,40 m`)**: lần chạy tự kiểm trước bị cảnh báo `length < width` do mũi tên `yaw` đặt xoay ngang hông xe buýt; mình đã mở lại CVAT xoay `90°` dọc thân xe và căn lại kích thước thành `12,010 m × 2,913 m × 3,001 m` (`yaw_deg = 355,2°`), chạy lại `sync` đã hết sạch cờ lỗi này. (2) **`s02f18, idx 4` (`Car`, `16,46 m`)**: kiểm tra trên ảnh `preview` thấy xe nằm ở làn ngược chiều bên trái và bị che khuất một phần nên đã rà lại hướng `yaw_deg = 90,4°`, bật `occluded = 1` và hạ đáy khít mặt đường (`ground_gap = 0,00 m`).
  - **Các cảnh báo giữ nguyên (11 cờ còn lại):** Gồm các xe hai bánh ở rất xa gần `40 m` (`s01f55#10, #11, #12` chỉ lộ cụm người và thân giữa dài `0,81 m – 0,94 m`), xe ở rìa `49,28 m` (`s02f18#12` chỉ quét trúng phần thân dưới cao `1,09 m`), người đi bộ đi cạnh người khác/vỉa hè (`s01f01#7` báo điểm sát ngoài mép là điểm của người đi cạnh `s01f01#8`), và một số xe tải nhỏ/xe con bị che (`s01f01#4`, `s03f01#8`, `s05f03#8`). Mình giữ nguyên không kéo giả kích thước vì hộp hiện tại đã bám đúng cụm điểm thực tế và vị trí trên ảnh camera.
- **Đổi kiểm chéo:** Mình thực hiện bài thực hành độc lập trên máy cá nhân nên chưa ghép cặp đổi kiểm trực tiếp tại chỗ; thay vào đó mình đã tự đối chiếu chéo hai lần toàn bộ các con số ở Mục 5 (`z_bottom`, `dist_m`, `r`, `yaw_deg`, `points_in`) với hai file `D13-2A202603057-bangA.csv` và `D13-2A202603057-tukiem.csv`, đảm bảo trùng khớp 100%.

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

- **(a) Ý nghĩa đối với mô hình học máy:**
  - Nhãn 3D phải đo bằng **mét (m)** trong không gian thực thay vì pixel vì xe tự hành cần biết khoảng cách an toàn thực tế, kích thước vật lý và vận tốc tương đối để lập quỹ đạo phanh/tránh va chạm — còn số pixel trên ảnh 2D bị co giãn mạnh theo khoảng cách và tiêu cự từng ống kính.
  - Các vật thưa điểm cần quy tắc ngưỡng riêng (`15%–20%` thể tích kèm bằng chứng camera) vì nếu ép gán cả những cụm chỉ có 2–3 điểm nhiễu không rõ hình thù, tập huấn luyện sẽ nhiễm nhãn đoán mò sai kích thước/sai hướng, làm mô hình tăng báo động giả (False Positive) và học lệch hình học hộp ở tầm xa.
- **(b) Khai báo sử dụng AI:**
  - **Công cụ:** Trợ lý AI trong IDE (Antigravity / Gemini).
  - **Câu hỏi chính:** Hỏi cách thiết lập môi trường `.venv` và lệnh `scripts/lab.py` trên Windows PowerShell, giải thích quy tắc ngưỡng che khuất `15%–20%` thể tích trong guideline, và rà soát cấu trúc các mục cần nộp của báo cáo.
  - **Cách sử dụng kết quả:** Dùng hướng dẫn lệnh để chạy `dry`, `task`, `sync`, `check_submission.py` trên máy local, tự chỉnh lại hộp bị ngược trục trên CVAT và đối chiếu lại toàn bộ số đo thực tế từ Bảng A trước khi đưa vào báo cáo.
- **(c) Điều còn chưa chắc:** Ở các frame có xe chạy rất xa (`38 m – 49 m`, như nhóm `Cyclist` cuối đường ở `s01f55` hay xe con `s02f18#12`), chùm tia LiDAR chỉ quét ngang qua một phần thân làm chiều dài/chiều cao điểm thực tế nhỏ hơn kích thước chuẩn của xe; việc quyết định giữ hộp sát cụm điểm hay nới đủ theo Bảng 4.3 khi phần khuất trên camera cũng rất nhỏ vẫn là điểm mình cân nhắc kỹ nhất.
