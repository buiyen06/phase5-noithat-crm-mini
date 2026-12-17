# SPEC 5A — PHÂN TÍCH NGHIỆP VỤ & THIẾT KẾ GIẢI PHÁP MINI CRM XƯỞNG NỘI THẤT

- **Đơn vị sử dụng dự kiến:** Xưởng nội thất thi công căn hộ & nhà phố (tên thương hiệu dự kiến: Mộc An Interior).
- **Địa chỉ website dự kiến (chưa đăng ký):** `baogia.mocan-noithat.workers.dev` (không dùng tên cá nhân).
- **Phạm vi Bước 5A:** Chốt nghiệp vụ, luồng vận hành, nhóm dữ liệu, phương án phòng ngừa rủi ro và hạ tầng 0 đồng/tháng trước khi lập trình ở Bước 5B.

---

## 1. Bảy câu hỏi làm rõ nghiệp vụ gửi Anh Chủ Xưởng

Dưới đây là 7 điểm còn mở từ tin nhắn ban đầu. Mỗi câu hỏi đều kèm sẵn phương án khuyến nghị để anh chỉ cần chọn **Đồng ý** hoặc **Sửa nhẹ**.

1. **Cách tính mức giá ước tính cho từng hạng mục nội thất**
   - *Vấn đề cần làm rõ:* Khi khách tự chọn hạng mục (tủ bếp, tủ quần áo, giường, kệ TV, trọn gói phòng), xưởng muốn tính theo mét dài, mét vuông hay theo bộ, và có chia cấp vật liệu không?
   - *Phương án khuyến nghị:* Thiết lập danh mục hạng mục chuẩn của xưởng theo đơn vị thực tế (mét dài cho tủ bếp, m2 cho tủ áo/vách, bộ cho giường/bàn) kết hợp 2–3 mức vật liệu (Tiêu chuẩn, Khá, Cao cấp). Hệ thống hiển thị khoảng giá ước tính (±10%) kèm lưu ý cố định: *"Giá ước tính tham khảo, chốt chính thức sau khi khảo sát thực tế"*.
   - *Lý do:* Khách dễ tự thao tác trên điện thoại trong khoảng 1 phút và tránh tranh cãi khi đo đạc thực tế có phát sinh. *(Xác nhận: Đồng ý / Sửa nhẹ)*

2. **Xử lý trùng số điện thoại và khách cũ quay lại**
   - *Vấn đề cần làm rõ:* Nếu một khách bấm gửi 2 lần liên tiếp trong vài phút, hoặc khách cũ tháng sau quay lại hỏi làm thêm hạng mục mới thì hệ thống nên tạo đơn mới hay gộp lại?
   - *Phương án khuyến nghị:* Chuẩn hóa số điện thoại Việt Nam 10 số làm mã định danh duy nhất của một hồ sơ khách hàng. Nếu cùng số điện thoại gửi lại trong vòng 15 phút, hệ thống gộp vào yêu cầu vừa tạo để tránh sinh đơn rác. Nếu khách cũ quay lại sau đó với nhu cầu mới, hệ thống tạo một yêu cầu báo giá mới gắn vào đúng hồ sơ khách cũ và ưu tiên giao lại cho nhân viên sales trước đây (chủ xưởng có thể đổi).
   - *Lý do:* Tránh 2 sales cùng gọi tranh một khách, đồng thời giữ trọn lịch sử làm việc của khách quay lại. *(Xác nhận: Đồng ý / Sửa nhẹ)*

3. **Cơ chế phân công khách cho 2 nhân viên sales**
   - *Vấn đề cần làm rõ:* Khách mới để lại số điện thoại sẽ do hệ thống tự chia lần lượt cho 2 sales hay để chủ xưởng tự vào phân công?
   - *Phương án khuyến nghị:* Hệ thống tự động chia vòng tròn (Round-Robin) giữa các sales đang ở trạng thái nhận khách. Khi một bạn nghỉ phép hoặc nghỉ việc, chủ xưởng tắt quyền nhận khách mới của bạn đó để đơn tự dồn sang người còn lại; chủ xưởng luôn có quyền chuyển khách sang sales khác bất cứ lúc nào.
   - *Lý do:* Khách được gọi ngay trong 5–10 phút kể cả khi chủ xưởng đang bận ở công trình, chia khách công bằng và không bị ứ đơn. *(Xác nhận: Đồng ý / Sửa nhẹ)*

4. **Trạng thái chăm sóc và theo dõi lịch sử gọi lại**
   - *Vấn đề cần làm rõ:* Chủ xưởng cần theo dõi tiến độ chăm sóc qua các mốc nào để biết ngay sales đã gọi hay chưa?
   - *Phương án khuyến nghị:* Áp dụng 6 trạng thái gọn rõ: **Mới vào** -> **Đã gọi / Đang tư vấn** -> **Đã hẹn khảo sát** -> **Đã gửi báo giá chi tiết** -> **Đã chốt đơn** hoặc **Không chốt / Tạm dừng** (bắt buộc ghi lý do). Mỗi lần liên hệ đều thêm một dòng ghi chú kèm thời gian và ngày hẹn gọi lại.
   - *Lý do:* Chủ xưởng chỉ cần nhìn mục khách "Mới vào chưa gọi" hoặc "Quá hạn hẹn gọi lại" là phát hiện ngay trường hợp quên chăm khách. *(Xác nhận: Đồng ý / Sửa nhẹ)*

5. **Cách xác định giá trị đơn chốt và báo cáo cuối tháng**
   - *Vấn đề cần làm rõ:* Báo cáo cuối tháng nên tính doanh số theo giá trị hợp đồng đã ký hay theo số tiền khách đã chuyển khoản thực tế?
   - *Phương án khuyến nghị:* Tách rõ 3 số liệu trên từng yêu cầu: (1) *Giá báo ước tính* (chỉ tham khảo, không cộng vào doanh thu), (2) *Giá trị hợp đồng chốt* (nhập khi chuyển trạng thái Đã chốt đơn), và (3) *Tiền đã thu/cọc* (tùy chọn ghi nhận). Báo cáo cuối tháng tính theo tổng giá trị hợp đồng chốt trong tháng, tách riêng các đơn chốt sau đó bị hủy để không đội doanh số.
   - *Lý do:* Không bị nhầm báo giá nháp thành doanh thu thật và dễ đối soát thưởng cho sales. *(Xác nhận: Đồng ý / Sửa nhẹ)*

6. **Giới hạn quyền hạn giữa Chủ xưởng và 2 Sales**
   - *Vấn đề cần làm rõ:* Sales có được xóa khách không chốt hoặc sửa lại giá hợp đồng sau khi đã chốt không?
   - *Phương án khuyến nghị:* Sales chỉ được xem và cập nhật ghi chú, trạng thái trên đúng khách được phân công; không được xem hoặc sửa khách của sales kia, không được xóa khách, không được sửa/xóa lịch sử ghi chú cũ và không tự sửa giá đơn sau khi chủ xưởng đã chốt. Chủ xưởng toàn quyền xem, điều phối phân công, quản lý bảng giá và điều chỉnh đơn hủy sau chốt.
   - *Lý do:* Ngăn chặn việc lấy số khách của đồng nghiệp hoặc xóa khách khó để làm đẹp tỷ lệ chốt. *(Xác nhận: Đồng ý / Sửa nhẹ)*

7. **Nội dung thông báo Telegram và bảo mật số điện thoại giữa 2 sales**
   - *Vấn đề cần làm rõ:* Nếu bắn nguyên số điện thoại khách vào nhóm Telegram chung có cả 2 sales thì sales còn lại vẫn thấy số điện thoại của đồng nghiệp. Xưởng muốn giữ nhóm chung hay gửi riêng?
   - *Phương án khuyến nghị:* Khi khách gửi yêu cầu, hệ thống lưu vào cơ sở dữ liệu trước rồi mới gửi tin Telegram. Tin nhắn về nhóm chung chỉ hiển thị: Mã yêu cầu, hạng mục quan tâm, mức giá ước tính, tên sales phụ trách, số điện thoại đã che một phần (`090***4567`) và đường dẫn mở thẳng vào hệ thống CRM. Khi đăng nhập CRM, chỉ đúng sales phụ trách và chủ xưởng mới thấy đủ số điện thoại.
   - *Lý do:* Giữ được tốc độ báo tin tức thì trên nhóm chung mà vẫn bảo vệ đúng yêu cầu không xem trộm khách giữa 2 sales. *(Xác nhận: Đồng ý / Sửa nhẹ)*

---

## 2. Thiết kế luồng nghiệp vụ, dữ liệu và phân quyền tối giản

### Bốn luồng vận hành chính

- **Khách hàng (ưu tiên điện thoại 390px):** Chọn loại công trình (căn hộ/nhà phố) và các hạng mục -> nhập kích thước/số lượng và mức vật liệu -> xem ngay khoảng giá ước tính kèm ghi chú tham khảo -> nhập họ tên và số điện thoại -> bấm gửi và nhận mã yêu cầu xác nhận.
- **Nhân viên sales:** Nhận thông báo có khách mới -> đăng nhập CRM -> xem danh sách khách được phân công (lọc nhanh "Chưa gọi" và "Đến hạn gọi lại") -> liên hệ khách -> ghi chú chăm sóc và cập nhật trạng thái -> nhập giá trị hợp đồng khi chốt đơn.
- **Chủ xưởng:** Đăng nhập -> xem toàn bộ danh sách khách, cảnh báo khách mới chưa được gọi quá 30 phút -> phân công hoặc chuyển khách giữa 2 sales -> cập nhật bảng giá hạng mục -> xem báo cáo cuối tháng (tổng khách, tỷ lệ gọi, số đơn chốt, tổng giá trị hợp đồng theo từng sales và toàn xưởng).
- **Bot Telegram:** Sau khi cơ sở dữ liệu lưu khách thành công, hệ thống tạo bản ghi chờ gửi (kèm khóa chống gửi trùng) -> gọi Telegram Bot API -> cập nhật trạng thái đã gửi hoặc gửi lỗi; nếu lỗi mạng, chủ xưởng thấy cảnh báo trên CRM và bấm gửi lại được ngay.

### Tám nhóm dữ liệu tối giản trên Supabase (mức nghiệp vụ)

1. **Nhân sự & vai trò (`staff_users`):** Liên kết tài khoản đăng nhập (`owner` hoặc `sales`), trạng thái đang làm việc/nhận khách mới và thứ tự chia vòng tròn.
2. **Danh mục & bảng giá (`catalog_items`):** Tên hạng mục, đơn vị tính, mức vật liệu, đơn giá hiện hành và trạng thái đang bán/ngừng bán (xóa mềm để không hỏng lịch sử).
3. **Khách hàng (`customers`):** Định danh duy nhất bằng số điện thoại Việt Nam chuẩn hóa 10 số, họ tên, nguồn đến (Facebook/Zalo/Web) và sales phụ trách hiện tại.
4. **Yêu cầu báo giá (`quote_requests`):** Liên kết khách hàng và duy nhất một sales phụ trách, mã yêu cầu, tổng giá ước tính tại thời điểm gửi, trạng thái chăm sóc, ngày hẹn gọi lại, giá trị hợp đồng chốt, tiền đã thu và lý do hủy/không chốt.
5. **Chi tiết báo giá (`quote_request_items`):** Lưu bản chụp cố định (snapshot) tên hạng mục, đơn vị, kích thước/số lượng và đơn giá tại thời điểm khách gửi để không bị thay đổi khi xưởng điều chỉnh bảng giá về sau.
6. **Lịch sử phân công (`assignment_logs`):** Bảng chỉ thêm mới, ghi lại mọi lần tự chia hoặc chủ xưởng chuyển khách giữa các sales.
7. **Lịch sử chăm sóc (`care_logs`):** Bảng chỉ thêm mới, lưu từng lần gọi điện, ghi chú và thay đổi trạng thái kèm người thực hiện và thời gian.
8. **Nhật ký thông báo Telegram (`telegram_notifications`):** Lưu khóa chống gửi trùng, trạng thái gửi (`pending`, `sent`, `failed`), số lần thử và mã lỗi để xử lý khi Telegram gián đoạn.

### Cơ chế phân quyền (áp dụng RLS tại tầng Database)

- **Khách vãng lai (`anon`):** Chỉ đọc danh mục đang hoạt động và gửi yêu cầu qua hàm tiếp nhận an toàn; không được đọc trực tiếp dữ liệu khách hàng, yêu cầu hay nhân sự.
- **Nhân viên sales (`sales`):** Chính sách Row Level Security (RLS) trên PostgreSQL lọc cứng theo mã tài khoản đăng nhập (`auth.uid()`), chỉ cho xem và cập nhật trên đúng khách được phân công; chặn tuyệt đối lệnh xóa dữ liệu trên mọi bảng nghiệp vụ và chặn sửa/xóa lịch sử chăm sóc.
- **Chủ xưởng (`owner`):** Xem và quản lý toàn bộ khách hàng, chuyển giao sales (ngay khi chuyển, sales cũ tự động mất quyền xem), cập nhật bảng giá, xử lý đơn hủy sau chốt và xem báo cáo tổng hợp.

---

## 3. Sáu tình huống thực tế và phương án phòng ngừa

1. **Khách bấm gửi nhiều lần liên tiếp hoặc trùng số điện thoại:**
   - *Rủi ro:* Mạng chập chờn khiến khách bấm gửi 2–3 lần tạo đơn rác và chia cho cả 2 sales tranh nhau gọi.
   - *Phòng ngừa:* Khóa nút gửi khi đang xử lý; chuẩn hóa số điện thoại về 10 chữ số; tự động gộp các yêu cầu trùng số điện thoại trong cửa sổ 15 phút ở tầng cơ sở dữ liệu và chỉ gửi 1 thông báo Telegram.
2. **Telegram nghẽn mạng hoặc gửi trùng thông báo:**
   - *Rủi ro:* Gọi Telegram trước khi lưu dữ liệu làm mất luôn số điện thoại khách khi Telegram lỗi, hoặc thử lại nhiều lần gây spam nhóm.
   - *Phòng ngừa:* Luôn lưu khách hàng vào Supabase thành công trước trong một giao dịch an toàn; ghi nhật ký `telegram_notifications` kèm khóa chống trùng; nếu gửi lỗi vẫn giữ nguyên khách trong CRM, báo lỗi cho chủ xưởng và hỗ trợ gửi lại có kiểm soát.
3. **Nhóm Telegram chung làm lộ số điện thoại của sales khác:**
   - *Rủi ro:* Dù website đã khóa quyền xem chéo, sales B vẫn đọc được số điện thoại khách của sales A ngay trên nhóm Telegram chung.
   - *Phòng ngừa:* Tin nhắn nhóm chung chỉ hiển thị số điện thoại đã che (`090***4567`), tên sales phụ trách và đường dẫn vào CRM; chỉ tài khoản đúng quyền mới xem được số đầy đủ sau khi đăng nhập.
4. **Sales cố tình xóa khách khó hoặc gọi API trực tiếp để xem trộm khách đồng nghiệp:**
   - *Rủi ro:* Gian lận tỷ lệ chốt đơn hoặc lấy khách của người khác bằng cách bỏ qua giao diện.
   - *Phòng ngừa:* Cưỡng chế phân quyền RLS ngay tại PostgreSQL theo JWT đăng nhập; cài ràng buộc/trigger cấm lệnh xóa trên khách hàng, yêu cầu và lịch sử chăm sóc.
5. **Xưởng tăng giá vật liệu sau khi đã gửi báo giá ước tính cho khách:**
   - *Rủi ro:* Tháng này khách xem 120 triệu, tháng sau gỗ tăng lên 140 triệu khiến báo giá cũ bị nhảy số khi mở lại.
   - *Phòng ngừa:* Chụp cố định đơn giá và tên hạng mục vào `quote_request_items` tại thời điểm khách gửi; danh mục cũ chỉ chuyển sang ngừng bán (xóa mềm), không xóa vật lý.
6. **Báo cáo cuối tháng tính nhầm giá ước tính hoặc đơn chốt bị hủy thành doanh thu & lỗi hiển thị Mobile 390px:**
   - *Rủi ro:* Cộng nhầm báo giá nháp hoặc đơn hủy làm sai doanh số tháng; giao diện báo giá bị tràn ngang trên điện thoại 390px khiến khách từ Facebook/Zalo thoát trang.
   - *Phòng ngừa:* Báo cáo cuối tháng chỉ tổng hợp cột `contract_value` của các đơn ở trạng thái Đã chốt và chưa hủy; giao diện khách hàng thiết kế chuẩn di động 390px (không tràn ngang, nút bấm rõ ràng).

---

## 4. Phương án hạ tầng 0 đồng/tháng và bảo mật

| Thành phần | Nền tảng (Gói miễn phí) | Hạn mức chính thức & Lưu ý vận hành |
|---|---|---|
| Cơ sở dữ liệu & Đăng nhập | **Supabase Free** (0 đ/tháng) | 500 MB DB, 50.000 MAU, 5 GB egress, tối đa 2 project hoạt động. *Giới hạn cần lưu ý:* tự tạm dừng sau 7 ngày không có truy cập và không có sao lưu tự động (cần xuất dữ liệu định kỳ). Quy mô 20–30 khách/ngày ước tính dùng dưới 5 MB/năm. |
| Website & API Edge | **Cloudflare Workers Free** (0 đ/tháng) | 100.000 lượt gọi/ngày, 10 ms CPU/lần gọi (không tính thời gian chờ mạng gọi Supabase/Telegram), 128 MB RAM. |
| Thông báo tức thì | **Telegram Bot API Free** (0 đ/tháng) | Giới hạn ~30 tin/giây và ~20 tin/phút trong một nhóm, đáp ứng dư tải nhu cầu 20–30 khách/ngày. |
| Lưu trữ mã nguồn | **GitHub Free** (0 đ/tháng) | Quản lý mã nguồn và tài liệu, không lưu mật khẩu hay khóa truy cập. |

**Quản lý biến bí mật (Secrets):**
- Tuyệt đối không đưa token, mật khẩu hay khóa kết nối vào GitHub hoặc file cấu hình `wrangler.jsonc`.
- Khi phát triển cục bộ: lưu trong `.env` / `.dev.vars` (khai báo chặn trong `.gitignore`).
- Khi chạy thực tế trên Cloudflare Workers: nạp toàn bộ qua lệnh `npx wrangler secret put` cho các biến: `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` (mọi thao tác của nhân viên và chủ xưởng đi qua JWT đăng nhập kết hợp RLS, không lộ khóa quản trị ra trình duyệt).
