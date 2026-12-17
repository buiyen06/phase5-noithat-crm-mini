# SPEC 5A — PHÂN TÍCH NGHIỆP VỤ & THIẾT KẾ GIẢI PHÁP MINI CRM XƯỞNG NỘI THẤT

- **Đơn vị áp dụng dự kiến:** Xưởng nội thất thi công căn hộ và nhà phố (tên dự kiến: Mộc An Interior).
- **Địa chỉ website dự kiến (chưa đăng ký):** `baogia.mocan-noithat.workers.dev`.
- **Phạm vi:** Các phương án dưới đây là đề xuất nghiệp vụ gửi anh chủ xưởng xem và xác nhận trước khi triển khai Bước 5B.

## 1. Bảy câu hỏi làm rõ nghiệp vụ gửi Anh Chủ Xưởng

Mỗi câu hỏi kèm sẵn phương án khuyến nghị để anh chọn **Đồng ý** hoặc **Sửa nhẹ**.

1. **Công thức tính giá dự kiến, chất liệu và chi phí đi kèm**
   - *Cần làm rõ:* Xưởng tính giá tham khảo theo kích thước (mét dài, m2) hay theo bộ; tách riêng **chất liệu nội thất** (như MDF chống ẩm, gỗ tự nhiên) với **phân khúc chất lượng** (Tiêu chuẩn, Khá, Cao cấp) thế nào; và đơn giá ước tính đã bao gồm **phụ kiện (bản lề, ray trượt), vận chuyển và lắp đặt** chưa?
   - *Khuyến nghị:* Dùng đơn vị quen thuộc theo từng hạng mục, cho chọn chất liệu và phân khúc chất lượng riêng, ghi rõ đơn giá tham khảo đã/chưa gồm phụ kiện, vận chuyển, lắp đặt kèm lưu ý cố định *"Giá tham khảo, chưa phải giá hợp đồng chính thức"*. Công thức cụ thể sẽ chốt theo bảng giá thực tế của xưởng trước khi triển khai. *(Đồng ý / Sửa nhẹ)*

2. **Xử lý trùng số điện thoại và khách cũ quay lại**
   - *Cần làm rõ:* Khi khách bấm gửi lặp trong vài phút hoặc khách cũ quay lại hỏi làm thêm hạng mục mới, hệ thống nên xử lý ra sao?
   - *Khuyến nghị:* Chuẩn hóa số điện thoại Việt Nam về 10 chữ số để giữ một hồ sơ khách duy nhất. Gửi lại cùng nội dung trong 15 phút được xem là yêu cầu lặp để tránh tạo đơn rác; gửi nhu cầu khác vẫn tạo yêu cầu mới gắn chung hồ sơ khách cũ và ưu tiên giao cho sales gần nhất đang phụ trách, không ghi đè lịch sử cũ. *(Đồng ý / Sửa nhẹ)*

3. **Phân công và chuyển giao theo từng yêu cầu báo giá giữa 2 nhân viên sales**
   - *Cần làm rõ:* Khách mới sẽ tự chia luân phiên hay anh tự giao; khi chuyển giao một yêu cầu báo giá giữa 2 sales thì xử lý quyền xem và doanh số thế nào?
   - *Khuyến nghị:* Tự động chia luân phiên cho 2 sales đang hoạt động; mỗi yêu cầu báo giá chỉ gắn duy nhất một sales phụ trách hiện tại. Việc phân quyền và chuyển giao được áp dụng theo từng yêu cầu báo giá: khi anh chuyển giao một yêu cầu sang sales mới, sales cũ lập tức mất quyền truy cập yêu cầu đó (và chỉ còn xem được các yêu cầu khác của cùng khách nếu vẫn đang phụ trách), sales mới xem được lịch sử chăm sóc cần thiết của yêu cầu đó để làm tiếp, còn anh xem toàn bộ lịch sử phân công và chăm sóc. Hệ thống lưu riêng người phụ trách tại thời điểm chốt đơn nên doanh số đã ghi nhận không tự động chuyển sang sales mới khi chuyển giao sau chốt; cơ chế tính doanh số hoặc hoa hồng cuối cùng áp dụng theo xác nhận của anh. *(Đồng ý / Sửa nhẹ)*

4. **Quy trình chăm sóc, thời hạn gọi khách mới và giờ làm việc**
   - *Cần làm rõ:* Xưởng muốn dùng những trạng thái nào, giới hạn bao nhiêu phút gọi khách mới thì tính là trễ, và khách gửi ngoài giờ làm việc tính hạn thế nào?
   - *Khuyến nghị:* Dùng 5 trạng thái chính: **Khách mới** -> **Đã liên hệ** -> **Đang tư vấn** -> **Đã chốt** hoặc **Không chốt** (tách riêng trạng thái **Đã chốt rồi hủy** do chủ xưởng ghi nhận). Đề xuất đánh dấu trễ nếu khách mới trong giờ làm việc (dự kiến 8:00–20:00) quá 30 phút chưa có ghi chú liên hệ; khách gửi ngoài giờ tính hạn từ đầu ca sáng hôm sau; quá lịch hẹn gọi lại chưa có ghi chú mới sẽ báo quá hạn. *(Đồng ý / Sửa nhẹ)*

5. **Cách tính báo cáo cuối tháng và xử lý đơn chốt bị hủy**
   - *Cần làm rõ:* Cuối tháng anh muốn xem tổng giá trị hợp đồng chốt hay có theo dõi thêm tiền khách đã thanh toán thực tế không?
   - *Khuyến nghị:* Phân biệt rõ 3 chỉ số: *Giá báo dự kiến* (chỉ tham khảo), *Giá trị hợp đồng đã chốt* (tính theo ngày chốt) và *Tiền thực thu* (chỉ bật nếu xưởng có nhu cầu ghi nhận thanh toán; không gọi giá trị đơn chốt là tiền thực thu). Đơn chuyển sang **Đã chốt rồi hủy** (bắt buộc nhập lý do) vẫn giữ nguyên lịch sử nhưng được loại khỏi doanh số tháng. *(Đồng ý / Sửa nhẹ)*

6. **Giới hạn quyền hạn của Sales**
   - *Cần làm rõ:* Sales có được xóa khách không chốt hoặc sửa lại giá đơn sau khi đã chốt không?
   - *Khuyến nghị:* Sales chỉ đọc và cập nhật ghi chú, trạng thái trên đúng yêu cầu báo giá đang phụ trách; không được xem/sửa yêu cầu của sales kia, không được xóa dữ liệu, không sửa/xóa lịch sử chăm sóc và không tự sửa giá trị đơn sau khi đã chốt. *(Đồng ý / Sửa nhẹ)*

7. **Thông báo Telegram và bảo mật thông tin khách giữa 2 sales**
   - *Cần làm rõ:* Bắn đầy đủ số điện thoại vào nhóm chung có cả 2 sales sẽ làm lộ khách của nhau; anh muốn nhận tin riêng hay dùng nhóm chung che số?
   - *Khuyến nghị:* Lưu khách vào cơ sở dữ liệu trước khi gửi Telegram. Ưu tiên gửi thông báo riêng cho đúng sales phụ trách và anh chủ xưởng; nếu dùng nhóm chung thì chỉ gửi thông tin tóm tắt kèm số điện thoại đã che (`090***4567`), tên sales phụ trách và đường dẫn mở hệ thống. *(Đồng ý / Sửa nhẹ)*

## 2. Thiết kế luồng nghiệp vụ, dữ liệu và phân quyền tối giản

**Bốn luồng vận hành chính:**
- **Khách hàng (ưu tiên điện thoại 390px):** Chọn công trình và hạng mục -> nhập kích thước/số lượng dương hợp lệ, chất liệu và phân khúc -> xem giá tham khảo -> nhập tên và số điện thoại hợp lệ -> bấm gửi và nhận mã xác nhận.
- **Nhân viên sales:** Nhận thông báo -> đăng nhập xem đúng yêu cầu báo giá đang phụ trách (lọc khách mới, quá hạn) -> liên hệ, ghi chú, đặt lịch gọi lại và cập nhật trạng thái -> nhập giá trị đơn khi chốt.
- **Chủ xưởng:** Xem toàn bộ yêu cầu, cảnh báo khách trễ liên hệ/quá hạn -> phân công hoặc chuyển giao theo từng yêu cầu báo giá -> cập nhật bảng giá -> ghi nhận đơn hủy sau chốt -> xem báo cáo cuối tháng theo từng sales và toàn xưởng.
- **Bot Telegram:** Chỉ gửi sau khi lưu dữ liệu thành công; ghi nhận trạng thái gửi, chống gửi lặp và hỗ trợ gửi lại khi lỗi mạng.

**Bảy nhóm dữ liệu tối giản trên Supabase (mức nghiệp vụ):**
1. *Nhân sự & vai trò:* Tài khoản chủ xưởng/sales, trạng thái nhận khách, thứ tự chia luân phiên.
2. *Danh mục & bảng giá:* Hạng mục, đơn vị tính, chất liệu, phân khúc chất lượng, đơn giá hiện hành, trạng thái đang bán/ngừng bán.
3. *Khách hàng:* Định danh duy nhất theo số điện thoại 10 số, họ tên, nguồn khách (không lưu trùng sales phụ trách tại đây để tránh mâu thuẫn khi một khách có nhiều yêu cầu hoặc khi chuyển giao).
4. *Yêu cầu báo giá:* Liên kết khách hàng, lưu **người phụ trách hiện tại** (nguồn chuẩn duy nhất cho phân quyền và chuyển giao theo từng yêu cầu) và **người phụ trách lúc chốt đơn** (bảo toàn doanh số lịch sử), mã yêu cầu, tổng giá dự kiến lúc gửi, trạng thái, lịch hẹn gọi lại, ngày chốt, giá trị đơn chốt, tiền thực thu (nếu bật) và lý do không chốt/hủy.
5. *Chi tiết báo giá:* Lưu cố định tên hạng mục, kích thước/số lượng, chất liệu, phân khúc và đơn giá tại thời điểm khách gửi.
6. *Lịch sử phân công & chăm sóc:* Bản ghi chỉ thêm mới lưu mọi lần chuyển giao sales, ghi chú liên hệ và thay đổi trạng thái gắn theo từng yêu cầu báo giá.
7. *Nhật ký thông báo Telegram:* Trạng thái gửi (`pending`, `sent`, `failed`), khóa chống gửi trùng và hỗ trợ gửi lại.

**Cơ chế phân quyền:** Áp dụng Row Level Security (RLS) trực tiếp tại Supabase theo phạm vi từng *Yêu cầu báo giá*, không chỉ ẩn nút trên giao diện. Khách vãng lai chỉ xem danh mục đang bán và gửi yêu cầu; sales chỉ truy cập các yêu cầu báo giá mà mình là *người phụ trách hiện tại* cùng thông tin khách liên kết của đúng yêu cầu đó (mọi truy cập trái phép kể cả qua API trực tiếp đều bị chặn), không được xóa dữ liệu hay sửa giá sau chốt; chủ xưởng xem và điều phối toàn bộ.

## 3. Sáu tình huống thực tế và phương án phòng ngừa

1. **Khách bấm gửi lặp, trùng SĐT hoặc hai khách gửi cùng lúc:** Khóa nút khi gửi, kiểm tra SĐT 10 số và kích thước/số lượng hợp lệ ở cả giao diện lẫn cơ sở dữ liệu; gộp yêu cầu lặp cùng nội dung trong 15 phút; tạo yêu cầu mới gắn hồ sơ cũ nếu khác nhu cầu; tuần tự hóa chia luân phiên để chia đều khi nhiều khách gửi cùng lúc.
2. **Telegram lỗi mạng hoặc bắn trùng tin:** Lưu dữ liệu trước khi gọi Telegram; theo dõi trạng thái gửi để chống gửi lặp và cho phép gửi lại khi lỗi mà không mất số điện thoại khách.
3. **Nhóm Telegram chung làm lộ thông tin khách giữa 2 sales:** Ưu tiên gửi riêng cho sales phụ trách và chủ xưởng; nếu dùng nhóm chung thì che số điện thoại và yêu cầu đăng nhập đúng tài khoản để xem chi tiết.
4. **Sales xóa khách khó, sửa giá sau chốt hoặc xem trộm khách đồng nghiệp:** Cưỡng chế RLS theo người phụ trách hiện tại của từng yêu cầu báo giá trên cơ sở dữ liệu, cấm xóa dữ liệu kinh doanh, cấm sửa/xóa lịch sử chăm sóc và khóa sửa giá trị đơn sau chốt đối với sales.
5. **Đổi bảng giá sau khi khách đã xem báo giá:** Lưu cố định đơn giá và thông tin hạng mục lúc gửi trong chi tiết báo giá; ngừng bán hạng mục bằng xóa mềm để không làm sai báo giá cũ.
6. **Sai lệch báo cáo tháng và lỗi hiển thị điện thoại 390px:** Tách biệt giá dự kiến, đơn chốt hợp lệ, đơn hủy sau chốt và tiền thực thu; thiết kế giao diện chuẩn di động 390px không tràn ngang.

## 4. Phương án hạ tầng 0 đồng/tháng và quản lý cấu hình

| Thành phần | Nền tảng miễn phí | Hạn mức chính thức & Lưu ý vận hành |
|---|---|---|
| Cơ sở dữ liệu & Đăng nhập | **Supabase Free** | 500 MB DB, 50.000 MAU, tối đa 2 project hoạt động; tự tạm dừng sau 7 ngày không có truy cập và không có sao lưu tự động. Phù hợp giai đoạn khởi đầu với quy mô dự kiến 20–30 khách/ngày (dữ liệu chủ yếu dạng chữ/số), cần theo dõi dung lượng thực tế khi vận hành. |
| Website & API | **Cloudflare Workers Free** | 100.000 lượt gọi/ngày, 10 ms CPU/lần gọi (không tính thời gian chờ mạng), 128 MB RAM. |
| Thông báo tức thì | **Telegram Bot API Free** | Miễn phí theo giới hạn chống spam của Telegram, đáp ứng nhu cầu báo khách hàng ngày. |
| Mã nguồn | **GitHub Free** | Lưu trữ mã nguồn và tài liệu, không lưu dữ liệu khách hàng hay bí mật. |

**Phân loại biến cấu hình và bí mật:**
- *Biến cấu hình công khai* (không phải thông tin bí mật tuyệt đối, nhưng tách khỏi mã nguồn và chỉ an toàn khi đi kèm RLS): `SUPABASE_URL`, `SUPABASE_ANON_KEY`.
- *Biến bí mật (Secret)* — tuyệt đối không đưa lên GitHub hay trình duyệt: `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID` (và `SUPABASE_SERVICE_ROLE_KEY` chỉ dùng phía server nếu thật sự cần).
- Cục bộ lưu trong `.env` / `.dev.vars` (chặn đẩy lên Git qua `.gitignore`); trên Cloudflare Workers nạp toàn bộ bí mật bằng `npx wrangler secret put`.
