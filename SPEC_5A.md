# SPEC 5A — PHÂN TÍCH NGHIỆP VỤ & THIẾT KẾ GIẢI PHÁP MINI CRM XƯỞNG NỘI THẤT

- **Đơn vị sử dụng dự kiến:** Xưởng nội thất thi công căn hộ và nhà phố (tên dự kiến: Mộc An Interior).
- **Địa chỉ website dự kiến (chưa đăng ký):** `baogia.mocan-noithat.workers.dev`.
- **Ghi chú phạm vi:** Toàn bộ các phương án dưới đây là **đề xuất thiết kế cần anh chủ xưởng xác nhận** trước khi triển khai Bước 5B, chưa phải yêu cầu đã phê duyệt chính thức.

---

## 1. Bảy câu hỏi làm rõ nghiệp vụ gửi Anh Chủ Xưởng

Mỗi câu hỏi đi kèm một phương án khuyến nghị để anh dễ chọn **Đồng ý** hoặc **Sửa nhẹ** trước khi làm hệ thống.

1. **Cách tính giá dự kiến cho các hạng mục nội thất**
   - *Vấn đề cần làm rõ:* Khi khách tự chọn hạng mục (tủ bếp, tủ quần áo, giường, kệ TV, trọn gói phòng), xưởng muốn tính theo kích thước (mét dài, m2), theo số lượng bộ, và có chia theo chất liệu không?
   - *Phương án khuyến nghị:* Xây dựng bảng giá theo từng hạng mục với đơn vị quen thuộc (mét dài cho tủ bếp, m2 cho tủ áo/vách, bộ cho giường/bàn), kết hợp 2–3 mức chất liệu (Tiêu chuẩn, Khá, Cao cấp). Hệ thống hiển thị giá ước tính kèm dòng lưu ý cố định: *"Giá tham khảo, chưa phải giá hợp đồng chính thức"*. Công thức tính giá cụ thể sẽ chốt lại theo bảng giá thực tế của xưởng trước khi lập trình.
   - *Lý do:* Khách dễ tự xem nhanh trên điện thoại và tránh hiểu nhầm giá ước tính là giá ký hợp đồng. *(Anh chọn: Đồng ý / Sửa nhẹ)*

2. **Xử lý trùng số điện thoại và khách cũ quay lại**
   - *Vấn đề cần làm rõ:* Nếu một khách bấm gửi lặp lại trong vài phút hoặc khách cũ quay lại hỏi làm thêm hạng mục mới thì hệ thống nên xử lý thế nào?
   - *Phương án khuyến nghị:* Chuẩn hóa số điện thoại Việt Nam về 10 chữ số và giữ đúng một hồ sơ khách hàng cho mỗi số điện thoại. Nếu khách gửi lại **cùng nội dung trong vòng 15 phút**, hệ thống xem là yêu cầu lặp để tránh tạo đơn rác. Nếu khách gửi **nhu cầu khác**, hệ thống vẫn tiếp nhận yêu cầu mới, liên kết vào đúng hồ sơ cũ và ưu tiên giao lại cho sales đang phụ trách mà không ghi đè lịch sử trước đó.
   - *Lý do:* Không làm 2 sales gọi tranh một khách, đồng thời giữ đầy đủ lịch sử báo giá và chăm sóc. *(Anh chọn: Đồng ý / Sửa nhẹ)*

3. **Cơ chế phân công khách hàng cho 2 nhân viên sales**
   - *Vấn đề cần làm rõ:* Khách mới để lại số điện thoại sẽ do hệ thống tự chia lần lượt hay để anh chủ xưởng tự vào bấm giao việc?
   - *Phương án khuyến nghị:* Tự động phân công luân phiên (vòng tròn) cho 2 sales đang ở trạng thái hoạt động; mỗi yêu cầu chỉ gắn duy nhất một sales phụ trách. Khi một bạn nghỉ phép hoặc nghỉ việc, anh tắt nhận khách của bạn đó để đơn dồn sang người còn lại; anh luôn có quyền chuyển giao khách sang sales khác và hệ thống tự lưu lịch sử chuyển giao.
   - *Lý do:* Khách được gọi sớm ngay cả khi anh bận ở công trình, chia khách công bằng và không bị bỏ sót. *(Anh chọn: Đồng ý / Sửa nhẹ)*

4. **Quy trình chăm sóc khách hàng và nhắc gọi lại**
   - *Vấn đề cần làm rõ:* Anh muốn theo dõi tiến độ chăm sóc khách qua mấy bước để biết ngay sales đã gọi hay chưa?
   - *Phương án khuyến nghị:* Áp dụng quy trình gọn 5 trạng thái: **Khách mới** -> **Đã liên hệ** -> **Đang tư vấn** -> **Đã chốt** hoặc **Không chốt**. Mỗi lần tương tác đều lưu ghi chú, lịch sử đổi trạng thái và thời điểm dự kiến liên hệ lại. Màn hình của anh sẽ đánh dấu rõ khách mới chưa được gọi hoặc quá hạn liên hệ lại.
   - *Lý do:* Đơn giản để sales chịu cập nhật hàng ngày trên điện thoại, đủ thông tin để anh kiểm soát rớt đơn. *(Anh chọn: Đồng ý / Sửa nhẹ)*

5. **Cách tính báo cáo doanh số cuối tháng và đơn chốt bị hủy**
   - *Vấn đề cần làm rõ:* Cuối tháng anh muốn thống kê theo giá trị hợp đồng đã chốt, hay xưởng có cần theo dõi thêm số tiền khách đã chuyển khoản thực tế không?
   - *Phương án khuyến nghị:* Tách riêng 3 con số: (1) *Giá báo dự kiến* (chỉ tham khảo), (2) *Giá trị hợp đồng đã chốt*, và (3) *Tiền thực thu* (chỉ bật nếu anh cần ghi nhận từng đợt thanh toán). Báo cáo giá trị đơn chốt theo tháng chỉ cộng các đơn hợp lệ theo **ngày chốt**, loại trừ các đơn đã chốt nhưng sau đó bị hủy (vẫn giữ lịch sử hủy để đối chiếu). Không gọi giá trị đơn chốt là tiền thực thu khi chưa có nghiệp vụ thu tiền.
   - *Lý do:* Tránh nhầm báo giá nháp thành doanh số và không bị lệch số liệu khi có đơn hủy. *(Anh chọn: Đồng ý / Sửa nhẹ)*

6. **Phân quyền giữa Chủ xưởng và 2 Sales**
   - *Vấn đề cần làm rõ:* Sales có được xóa khách không chốt hoặc sửa lại giá trị hợp đồng sau khi đã chốt không?
   - *Phương án khuyến nghị:* Sales chỉ được đọc và cập nhật ghi chú, trạng thái trên đúng khách được giao; không được xem/sửa khách của sales kia, không được xóa hồ sơ hay lịch sử chăm sóc, và không tự sửa giá trị đơn sau khi đã chốt. Chủ xưởng xem toàn bộ, quản lý phân công, sửa bảng giá và điều chỉnh khi đơn chốt bị hủy.
   - *Lý do:* Ngăn xem trộm khách đồng nghiệp, xóa khách khó để làm đẹp tỷ lệ chốt hoặc sửa khống doanh số. *(Anh chọn: Đồng ý / Sửa nhẹ)*

7. **Kênh thông báo Telegram để vừa báo nhanh vừa không lộ khách giữa 2 sales**
   - *Vấn đề cần làm rõ:* Nếu bắn đầy đủ số điện thoại vào nhóm Telegram chung có cả 2 sales thì sales còn lại vẫn thấy được số của đồng nghiệp. Anh muốn nhận tin riêng hay dùng nhóm chung che số?
   - *Phương án khuyến nghị:* Hệ thống lưu khách hàng vào cơ sở dữ liệu trước rồi mới gửi Telegram. Ưu tiên gửi thông báo riêng cho đúng sales phụ trách và chủ xưởng; nếu xưởng vẫn muốn dùng nhóm Telegram chung thì tin nhắn trên nhóm chỉ hiển thị thông tin tóm tắt kèm số điện thoại đã che (`090***4567`), tên sales phụ trách và đường dẫn vào CRM để tránh lộ hồ sơ khách của sales khác.
   - *Lý do:* Đáp ứng đồng thời yêu cầu gọi khách ngay và bảo mật khách hàng giữa 2 sales. *(Anh chọn: Đồng ý / Sửa nhẹ)*

---

## 2. Thiết kế luồng nghiệp vụ, dữ liệu và phân quyền tối giản

### Bốn luồng nghiệp vụ chính

- **Khách hàng (tối ưu điện thoại 390px):** Chọn loại công trình và hạng mục -> nhập kích thước/số lượng dương hợp lệ và chất liệu -> xem giá dự kiến kèm lưu ý tham khảo -> nhập tên và số điện thoại Việt Nam hợp lệ -> bấm gửi (khóa nút chống bấm đúp) -> nhận mã yêu cầu xác nhận.
- **Nhân viên sales:** Đăng nhập -> nhận danh sách khách được phân công (lọc nhanh *Khách mới* và *Quá hạn liên hệ*) -> liên hệ khách -> ghi chú chăm sóc và đặt lịch liên hệ lại -> cập nhật trạng thái -> ghi nhận giá trị đơn khi chốt.
- **Chủ xưởng:** Đăng nhập -> theo dõi toàn bộ khách hàng và cảnh báo khách chưa chăm sóc/quá hạn -> quản lý phân công và chuyển giao sales -> cập nhật bảng giá -> xem báo cáo giá trị đơn chốt cuối tháng theo từng sales và toàn xưởng.
- **Telegram Bot:** Chỉ kích hoạt sau khi dữ liệu khách đã lưu thành công trên Supabase -> tạo bản ghi chờ gửi có khóa chống trùng -> gửi thông báo -> cập nhật trạng thái đã gửi hoặc thất bại; nếu thất bại, hiển thị cảnh báo cho chủ xưởng và hỗ trợ gửi lại.

### Các nhóm dữ liệu tối giản trên Supabase (mức nghiệp vụ)

1. **Nhân sự và vai trò (`staff_users`):** Tài khoản đăng nhập, vai trò (`owner` / `sales`), trạng thái hoạt động nhận khách, thứ tự chia luân phiên và định danh nhận tin Telegram (nếu dùng gửi riêng).
2. **Danh mục và bảng giá (`catalog_items`):** Hạng mục nội thất, đơn vị tính, mức chất liệu, đơn giá hiện hành và trạng thái hoạt động/ngừng bán (xóa mềm).
3. **Khách hàng (`customers`):** Định danh duy nhất bằng số điện thoại chuẩn hóa 10 chữ số, họ tên, nguồn khách và sales phụ trách hiện tại.
4. **Yêu cầu báo giá (`quote_requests`):** Liên kết 1 khách hàng và duy nhất 1 sales phụ trách, mã yêu cầu, tổng giá dự kiến lúc gửi, trạng thái chăm sóc, ngày dự kiến liên hệ lại, ngày chốt, giá trị đơn chốt, tiền thực thu (nếu bật) và lý do hủy/không chốt.
5. **Chi tiết báo giá (`quote_request_items`):** Lưu bản chụp cố định (snapshot) tên hạng mục, đơn vị, kích thước/số lượng, chất liệu và đơn giá tại thời điểm khách gửi để bảng giá mới không làm sai báo giá cũ.
6. **Lịch sử phân công (`assignment_logs`):** Chỉ thêm mới, lưu mọi lần chia tự động hoặc chủ xưởng chuyển giao sales.
7. **Lịch sử chăm sóc (`care_logs`):** Chỉ thêm mới, lưu toàn bộ ghi chú liên hệ và thay đổi trạng thái kèm người thực hiện và thời gian.
8. **Trạng thái thông báo Telegram (`telegram_notifications`):** Lưu khóa chống gửi lặp, trạng thái (`pending`, `sent`, `failed`), số lần thử và lỗi gần nhất.

### Phân quyền và kiểm soát truy cập

- Dự kiến áp dụng **Row Level Security (RLS)** trực tiếp tại cơ sở dữ liệu Supabase, không chỉ ẩn nút trên giao diện.
- **Khách vãng lai (`anon`):** Chỉ đọc danh mục đang hoạt động và gửi yêu cầu qua cổng tiếp nhận an toàn; không được đọc bảng khách hàng, yêu cầu hay nhân sự.
- **Sales (`sales`):** RLS ràng buộc theo tài khoản đăng nhập (`auth.uid()`), chỉ cho đọc và cập nhật trên đúng khách được phân công; mọi yêu cầu truy cập trái phép qua API trực tiếp vào khách của sales khác đều bị từ chối hoặc trả về 0 dòng; chặn tuyệt đối quyền xóa hồ sơ khách hàng, sửa/xóa lịch sử chăm sóc và sửa giá trị đơn sau khi đã chốt.
- **Chủ xưởng (`owner`):** Xem toàn bộ, chuyển giao phân công (sales cũ tự động mất quyền xem ngay khi chuyển), sửa bảng giá và xử lý đơn hủy sau chốt. Khi hai người cập nhật cùng một hồ sơ đồng thời, hệ thống kiểm tra phiên bản bản ghi (`updated_at`) để tránh ghi đè dữ liệu của nhau.

---

## 3. Sáu tình huống thực tế và phương án phòng ngừa

1. **Khách bấm gửi nhiều lần, gửi trùng SĐT hoặc hai khách gửi cùng lúc:**
   - *Rủi ro:* Tạo đơn rác, 2 sales gọi tranh một khách, hoặc chia luân phiên bị lệch khi hai khách gửi đồng thời.
   - *Phòng ngừa:* Khóa nút khi đang gửi; kiểm tra định dạng SĐT Việt Nam 10 số và kích thước/số lượng hợp lệ (> 0) ở cả giao diện lẫn cơ sở dữ liệu; cùng nội dung trong 15 phút thì gộp yêu cầu lặp, khác nhu cầu thì tạo yêu cầu mới gắn hồ sơ cũ; tuần tự hóa bước chia vòng tròn trong giao dịch DB để chia đều khi có nhiều khách gửi cùng lúc.
2. **Telegram mất kết nối hoặc gửi lặp thông báo:**
   - *Rủi ro:* Mất số điện thoại khách khi Telegram lỗi mạng, hoặc gửi nhiều tin trùng gây nhiễu.
   - *Phòng ngừa:* Luôn lưu cơ sở dữ liệu trước khi gọi Telegram; quản lý trạng thái gửi bằng `telegram_notifications` có khóa chống trùng; cho phép gửi lại khi gặp lỗi mà không mất dữ liệu khách.
3. **Nhóm Telegram chung làm lộ thông tin khách của sales khác:**
   - *Rủi ro:* Sales B đọc được số điện thoại khách của sales A ngay trên Telegram dù website đã khóa quyền.
   - *Phòng ngừa:* Ưu tiên gửi tin riêng cho đúng sales phụ trách và chủ xưởng; nếu dùng nhóm chung thì chỉ gửi thông tin tóm tắt đã che số điện thoại (`090***4567`) kèm đường dẫn mở CRM.
4. **Sales xóa khách khó, tự sửa giá đơn chốt hoặc gọi API xem trộm khách đồng nghiệp:**
   - *Rủi ro:* Gian lận tỷ lệ chốt, sửa khống doanh số hoặc lấy khách của người khác bằng cách bỏ qua giao diện.
   - *Phòng ngừa:* Cưỡng chế RLS theo `auth.uid()` tại PostgreSQL, chặn lệnh xóa trên khách hàng/yêu cầu/lịch sử chăm sóc và khóa chỉnh sửa giá trị đơn sau khi đã chốt đối với vai trò sales.
5. **Bảng giá thay đổi sau khi khách đã nhận báo giá dự kiến:**
   - *Rủi ro:* Báo giá cũ đã gửi cho khách bị nhảy giá theo đơn giá mới, gây sai lệch đối chiếu.
   - *Phòng ngừa:* Lưu cố định đơn giá và thông tin hạng mục vào `quote_request_items` tại thời điểm gửi; ngừng bán hạng mục bằng xóa mềm thay vì xóa vật lý.
6. **Sai lệch báo cáo doanh số (nhầm giá dự kiến / đơn hủy) và lỗi giao diện điện thoại 390px:**
   - *Rủi ro:* Cộng nhầm giá báo dự kiến hoặc đơn đã hủy thành doanh số tháng; form báo giá tràn ngang trên điện thoại khiến khách thoát trang.
   - *Phòng ngừa:* Báo cáo tháng chỉ tính `contract_value` của đơn hợp lệ theo ngày chốt, tách riêng đơn hủy và không gọi là tiền thực thu khi chưa có nghiệp vụ thu tiền; thiết kế giao diện ưu tiên di động 390px không tràn ngang.

---

## 4. Phương án hạ tầng 0 đồng/tháng và bảo mật

| Thành phần | Nền tảng miễn phí | Giới hạn chính thức và lưu ý vận hành |
|---|---|---|
| Cơ sở dữ liệu & Đăng nhập | **Supabase Free** (0 đ/tháng) | 500 MB DB, 50.000 MAU, 5 GB egress, tối đa 2 project hoạt động. Tự tạm dừng sau 7 ngày không có truy cập và không có sao lưu tự động (cần xuất dữ liệu định kỳ). Với 20–30 khách/ngày, dung lượng ước tính dưới 5 MB/năm. |
| Website & API Edge | **Cloudflare Workers Free** (0 đ/tháng) | 100.000 lượt gọi/ngày, 10 ms CPU/lần gọi (không tính thời gian chờ mạng), 128 MB RAM. |
| Thông báo tức thì | **Telegram Bot API Free** (0 đ/tháng) | Khoảng 30 tin/giây toàn cục và 20 tin/phút trong một nhóm, đáp ứng dư tải 20–30 khách/ngày. |
| Lưu trữ mã nguồn | **GitHub Free** (0 đ/tháng) | Chỉ lưu mã nguồn và tài liệu, không lưu thông tin bí mật hay dữ liệu khách hàng. |

**Quản lý biến bí mật (Secrets):**
- Không lưu token, mật khẩu hay khóa truy cập trong mã nguồn GitHub hoặc `wrangler.jsonc`.
- Cục bộ: lưu trong `.env` / `.dev.vars` (chặn đẩy lên Git qua `.gitignore`).
- Môi trường chạy thật: nạp qua `npx wrangler secret put` trên Cloudflare Workers cho `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`; các yêu cầu quản trị sử dụng JWT người dùng đi qua RLS, không lộ khóa quản trị ra trình duyệt.
