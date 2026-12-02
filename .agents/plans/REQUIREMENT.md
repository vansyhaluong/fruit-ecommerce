---
title: "ĐẶC TẢ YÊU CẦU HỆ THỐNG"
subtitle: "Website thương mại điện tử kinh doanh trái cây"
date: "2026-08-07"
lang: vi
output: html_document
---

# 1. Thông tin tài liệu

| Thuộc tính | Giá trị |
|---|---|
| Tên hệ thống | Website thương mại điện tử kinh doanh trái cây |
| Loại tài liệu | Đặc tả yêu cầu phần mềm (SRS) |
| Phiên bản | 1.6 – Đơn giản hóa quản lý mật khẩu Giai đoạn 2 |
| Trạng thái | Đã đồng bộ quyết định đóng Giai đoạn 2; không có tính năng tự khôi phục mật khẩu trong MVP |
| Nguồn | `initial-requirements.md` và các quyết định đã xác nhận trong phỏng vấn |
| Phạm vi phát hành | MVP, dự kiến 3–6 tháng |

## 1.1. Lịch sử thay đổi

| Phiên bản | Ngày | Thay đổi |
|---|---|---|
| 1.2 | 2026-08-05 | Bổ sung tính năng khách không đăng nhập tự hủy đơn và đồng bộ vòng đời thanh toán MoMo. |
| 1.3 | 2026-08-06 | Chuẩn hóa cổng thanh toán/lần thanh toán và nghĩa vụ hoàn tiền; đồng bộ quy trình đăng ký/đăng nhập/khôi phục/trạng thái/phiên đăng nhập của tài khoản khách hàng; tách danh mục sản phẩm dùng chung khỏi SKU theo cửa hàng; thay tính năng khách không đăng nhập tự hủy bằng chủ tài khoản tự hủy và hỗ trợ khách không đăng nhập qua cửa hàng; loại bỏ tra cứu đơn không đăng nhập và báo cáo tuổi tồn kho khỏi MVP; chốt công thức hoàn tiền/VAT/doanh thu/AOV, chuyển đổi trạng thái danh mục sản phẩm và mức ưu tiên phân tích dữ liệu; giữ các tham số hiệu năng, bảo mật và nhà cung cấp chưa xác nhận dưới dạng Câu hỏi mở/Đề xuất. |
| 1.4 | 2026-08-07 | Chốt đơn hàng không đăng nhập không có trang/API công khai để tự tra cứu; giữ quy trình đặt hàng không cần tài khoản, `customer_account_id = NULL`, dữ liệu chốt số điện thoại/email và hỗ trợ tìm/xử lý đơn hàng qua hệ thống quản trị nội bộ; đồng bộ tiêu chí chấp nhận, ma trận truy xuất, tham chiếu trạng thái/bảo mật và loại bỏ phiên/mã xác thực/giới hạn tần suất tra cứu đơn không đăng nhập khỏi phạm vi áp dụng. |
| 1.5 | 2026-08-09 | Chốt OQ-028 đến OQ-031 trong phạm vi Giai đoạn 2: giới hạn tần suất đăng ký và đăng nhập nội bộ 10 yêu cầu/phút/IP; khóa tạm thời tài khoản khách hàng sau 5 lần đăng nhập thất bại/15 phút/tài khoản+IP; giới hạn yêu cầu đặt lại mật khẩu 3 lần/60 phút/tài khoản, mã băm dùng một lần có thời hạn 30 phút và mã mới vô hiệu hóa mã cũ; phiên đăng nhập khách hàng hết hạn sau 2 giờ không hoạt động/tối đa 24 giờ/cho phép nhiều phiên đồng thời; đổi hoặc đặt lại mật khẩu sẽ thu hồi mọi phiên cũ. Khôi phục thủ công và xác minh email khôi phục không mở trong MVP Giai đoạn 2. Email đặt lại mật khẩu gửi trực tiếp sau khi hoàn tất giao dịch vì mã gốc không được lưu trong bảng hàng đợi gửi thông báo (Outbox). |
| 1.6 | 2026-08-09 | **Thay thế các phần khôi phục mật khẩu của phiên bản 1.5:** bỏ tính năng quên/đặt lại mật khẩu công khai, email khôi phục và email/liên kết/mã đặt lại mật khẩu khỏi MVP. Khách hàng đã đăng nhập tự đổi mật khẩu bằng mật khẩu hiện tại; Quản trị viên tổng thực hiện đặt lại mật khẩu có ghi nhật ký kiểm toán. Cả hai thao tác đều tăng `security_version`, thu hồi mọi phiên đăng nhập khách hàng và không thay đổi cấu trúc cơ sở dữ liệu nền. |

## 1.2. Quy ước

- **Yêu cầu (Requirement):** Yêu cầu bắt buộc của MVP.
- **Quyết định (Decision):** Quyết định nghiệp vụ đã được xác nhận.
- **Giả định (Assumption):** Giả định đã được người có thẩm quyền xác nhận.
- **Đề xuất (Recommendation):** Đề xuất chưa phải yêu cầu nếu chưa được xác nhận.
- **Câu hỏi mở (Open Question):** Thông tin chưa chốt; phải được giải quyết tại mốc được chỉ định.
- **Bắt buộc (Must):** Bắt buộc trong MVP.
- **Nên có / Giai đoạn sau (Should/Later):** Không thuộc tiêu chí nghiệm thu MVP trừ khi có yêu cầu thay đổi được phê duyệt.

Đề xuất không được dùng làm tiêu chí nghiệm thu hoặc ràng buộc bắt buộc. Câu hỏi mở chỉ trở thành Yêu cầu sau khi có quyết định được ghi nhận và cập nhật phiên bản tài liệu.

# 2. Tổng quan hệ thống

Hệ thống là website thương mại điện tử bán lẻ trái cây cho khách cá nhân và doanh nghiệp. Khách đặt hàng không cần tài khoản, thanh toán toàn bộ trước khi cửa hàng xác nhận và nhận hàng trong ngày qua dịch vụ Xanh SM do cửa hàng tự đặt chuyến.

MVP vận hành một cửa hàng nhưng mô hình dữ liệu phải hỗ trợ mở rộng chuỗi. Nội dung sản phẩm dùng chung toàn hệ thống; giá, trạng thái bán, tồn kho, khu vực phục vụ và dữ liệu vận hành riêng theo cửa hàng.

Hệ thống quản lý tồn thành phẩm theo SKU, tồn giữ cho đơn hàng, thanh toán, giao hàng, mã giảm giá phần trăm, VAT, hoàn tiền, nội dung và báo cáo. Quản lý nguyên liệu, lô, FEFO, đóng gói, bao bì, hao hụt và giá vốn thuộc giai đoạn sau.

# 3. Mục tiêu

1. Cho phép khách hoàn thành mua trái cây trực tuyến trong tối đa ba bước.
2. Hỗ trợ khách không có tài khoản và người ít sử dụng công nghệ.
3. Đồng bộ vòng đời đơn hàng, thanh toán, giao hàng và tồn kho bằng các trạng thái độc lập.
4. Kiểm soát tồn thành phẩm theo SKU và ngăn bán vượt tồn.
5. Phân tách dữ liệu và quyền truy cập theo cửa hàng.
6. Cho phép mở thêm cửa hàng mà không phải thay đổi mô hình dữ liệu cốt lõi.
7. Cung cấp nhật ký kiểm toán và báo cáo phục vụ vận hành, tài chính và kho.

# 4. Tiêu chí thành công

| ID | Phân loại | Tiêu chí | Mục tiêu/trạng thái |
|---|---|---|---|
| SC-001 | **Quyết định** | Nghiệm thu chức năng | Toàn bộ yêu cầu Bắt buộc phải đạt tiêu chí chấp nhận hoặc có ngoại lệ được Chủ sở hữu sản phẩm phê duyệt |
| SC-002 | **Câu hỏi mở** | Tỷ lệ tạo đơn và thanh toán thành công | Chưa có ngưỡng định lượng được khách hàng xác nhận |
| SC-003 | **Câu hỏi mở** | Độ chính xác tồn thành phẩm | Chưa có ngưỡng định lượng được khách hàng xác nhận |
| SC-004 | **Câu hỏi mở** | Thời gian xác nhận đơn | Chưa có cam kết mức dịch vụ (SLA) được khách hàng xác nhận |
| SC-005 | **Câu hỏi mở** | Tỷ lệ giao trong ngày | Chưa có tỷ lệ mục tiêu được khách hàng xác nhận |

Các giá trị từng được đề xuất như 99%, 98%, 90% hoặc 95% chỉ là **Đề xuất**, không phải tiêu chí nghiệm thu bắt buộc.

# 5. Phạm vi MVP

## 5.1. Trong phạm vi

- Website khách hàng tương thích đa màn hình (responsive).
- Danh mục sản phẩm, tìm kiếm, danh mục cha–con và mùa vụ.
- Sản phẩm có biến thể/SKU đóng gói cố định.
- Giỏ hàng và đặt hàng không cần tài khoản.
- Tài khoản khách hàng tùy chọn; khách có thể đăng nhập bằng số điện thoại và mật khẩu hoặc tiếp tục đặt hàng không cần tài khoản.
- Địa chỉ Google Maps và phí giao theo khoảng cách.
- Thanh toán tự động qua MoMo và một cổng thanh toán VietQR có webhook/IPN được xác thực cùng API truy vấn trạng thái; chưa chốt nhà cung cấp VietQR.
- Mã giảm giá phần trăm do Quản trị viên tổng quản lý.
- Lịch sử đơn hàng thuộc tài khoản cho khách đã đăng nhập; khách không đăng nhập chỉ xem kết quả trong phiên vừa tạo và phải liên hệ cửa hàng về sau.
- Quản lý trạng thái đơn hàng, thanh toán và giao hàng độc lập.
- Giao hàng qua Xanh SM, đặt chuyến và cập nhật thủ công.
- Tồn thành phẩm theo SKU và cửa hàng.
- Nhập tăng, xuất giảm, giữ tồn, hoàn giữ, kiểm kê và điều chỉnh tồn thành phẩm.
- Hóa đơn VAT được phát hành ngoài hệ thống và ghi nhận kết quả.
- CMS cơ bản, SEO kỹ thuật và tối ưu hình ảnh.
- Hai vai trò nội bộ: Quản trị viên tổng và Quản lý cửa hàng.
- Báo cáo và xuất tệp Excel/PDF.
- Sẵn sàng dữ liệu cho nhiều cửa hàng.

## 5.2. Ngoài phạm vi MVP

- Bán sỉ, bảng giá sỉ và phê duyệt khách sỉ.
- Tính năng tài khoản ngoài các Quyết định MVP đã xác nhận, như tự đổi số điện thoại đăng nhập hoặc tự liên kết đơn hàng không đăng nhập theo email/số điện thoại.
- Điểm thưởng, hạng thành viên và phân tích khách hàng quay lại.
- Đặt hàng định kỳ, công nợ doanh nghiệp và thanh toán một phần.
- Giảm số tiền cố định, giảm tự động, giảm theo sản phẩm/danh mục, miễn phí vận chuyển và cộng dồn nhiều mã.
- Thanh toán khi nhận hàng (COD) và VNPay.
- Chuyển khoản ngân hàng thủ công, tải lên ảnh biên lai và xác minh ảnh thanh toán; các nội dung này thuộc **Giai đoạn sau**.
- Bán hàng tại quầy (POS), đơn tại quầy và đơn do nhân viên nhập hộ.
- Khách nhận hàng tại cửa hàng.
- Đặt lịch giao ngày tương lai hoặc chọn khung giờ.
- Tích hợp API Xanh SM; ứng dụng tài xế.
- Tách một đơn từ nhiều cửa hàng và tự động phân đơn khi mở chuỗi.
- Điều chuyển kho giữa các cửa hàng.
- Quản lý nguyên liệu, lô, hạn sử dụng, FEFO, đóng gói thành phẩm, bao bì, hao hụt và giá vốn.
- Đánh giá sản phẩm, tin tức, công thức, trò chuyện nội bộ.
- Zalo ZNS và SMS/OTP tự động.
- Meta Pixel.

# 6. Tác nhân

| Tác nhân | Mô tả | Phạm vi dữ liệu |
|---|---|---|
| Khách hàng đã đăng nhập | Người mua có tài khoản khách hàng và phiên đăng nhập hợp lệ | Đơn hàng thuộc tài khoản có `customer_account_id` khớp tài khoản |
| Khách không đăng nhập | Người mua sử dụng quy trình đặt hàng không cần tài khoản | Danh mục sản phẩm, thanh toán và trang kết quả của phiên vừa tạo; không có quyền truy cập lại đơn hàng không đăng nhập trên website |
| Quản lý cửa hàng | Người vận hành một hoặc nhiều cửa hàng được phân công | Chỉ dữ liệu các cửa hàng được phân công |
| Quản trị viên tổng | Người quản trị toàn hệ thống | Toàn hệ thống |
| MoMo | Hệ thống thanh toán bên ngoài | Giao dịch MoMo tương ứng |
| Cổng thanh toán VietQR | Nhà cung cấp được chọn sau thử nghiệm trên môi trường sandbox và ký hợp đồng, danh sách rút gọn gồm payOS hoặc SePay Payment Gateway | Yêu cầu thanh toán, mã QR, webhook/IPN và dữ liệu truy vấn tương ứng |
| Google Maps | Dịch vụ chuẩn hóa địa chỉ và tính quãng đường | Địa chỉ/tọa độ cần thiết cho yêu cầu bản đồ |
| Xanh SM | Đối tác giao hàng được cửa hàng sử dụng ngoài website | Không tích hợp API trong MVP |
| Bộ lập lịch hệ thống | Tác nhân tự động | Hết hạn đơn hàng, giải phóng tồn, cảnh báo và tác vụ định kỳ |

# 7. Quy tắc nghiệp vụ

| ID | Quy tắc nghiệp vụ |
|---|---|
| BR-001 | MVP chỉ bán lẻ; mọi khách hàng sử dụng giá bán lẻ của cửa hàng. |
| BR-002 | Mỗi đơn hàng MVP thuộc đúng một cửa hàng. |
| BR-003 | Khách phải thanh toán toàn bộ; không COD, đặt cọc, công nợ hoặc thanh toán một phần. |
| BR-004 | Giá hiển thị là giá đã bao gồm thuế áp dụng. |
| BR-005 | Giá sản phẩm và phí giao được chốt khi tạo đơn; thay đổi cấu hình sau đó không làm đổi đơn cũ. |
| BR-006 | Mỗi mức đóng gói là một SKU có mã, trọng lượng/quy cách, đơn vị bán, giá, trạng thái và tồn riêng. |
| BR-007 | Thành phẩm được đóng gói trước; không cân lại và không điều chỉnh tiền khi xử lý đơn. |
| BR-008 | Tồn khả dụng trực tuyến = tồn vật lý − tồn đang giữ − tồn an toàn. |
| BR-009 | “Tạm hết hàng” là trạng thái hiệu dụng theo từng SKU tại cửa hàng, được suy ra khi tồn khả dụng ≤ 0 hoặc SKU bị tạm khóa vận hành tại cửa hàng; không phải trạng thái danh mục sản phẩm dùng chung. SKU tạm hết không được thêm vào giỏ tại cửa hàng đó. |
| BR-010 | **Đã được thay thế một phần bởi BR-047 đến BR-056 trong phiên bản 1.3.** Quy tắc cũ yêu cầu gửi bằng chứng chuyển khoản/VietQR trong 15 phút không còn áp dụng cho MVP. Hệ thống vẫn giữ tồn khi tạo đơn và quản lý thời hạn theo `order_payment_deadline` cùng `provider_attempt_expires_at`. |
| BR-011 | Đơn đã thanh toán không tự hết hạn vì cửa hàng chưa xác nhận. |
| BR-012 | Tồn được trừ chính thức khi cửa hàng xác nhận đơn. |
| BR-013 | Trước khi chuẩn bị, hủy đơn tự hoàn tồn; từ lúc chuẩn bị trở đi phải kiểm tra và phân loại hàng. |
| BR-014 | **Đã được thay thế trong phiên bản 1.3.** Tải lên ảnh biên lai, trạng thái chờ nhân viên xác minh và xác minh ảnh thanh toán không thuộc MVP; chuyển khoản thủ công thuộc Giai đoạn sau. |
| BR-015 | Đơn hàng chỉ hoàn thành sau khi giao hàng thành công. |
| BR-016 | Tiền đã thu ghi nhận khi thanh toán thành công; doanh thu chỉ ghi nhận khi đơn hoàn thành. |
| BR-017 | Doanh thu tiền hàng thuần = tiền hàng sau giảm giá của đơn hàng hoàn thành − khoản hoàn tiền được phân bổ vào tiền hàng. Không gồm phí giao. Giá trị đơn trung bình (AOV) = doanh thu tiền hàng thuần sau hoàn / số đơn hàng hoàn thành trong kỳ; đơn hàng hoàn thành rồi hoàn toàn bộ vẫn nằm trong mẫu số. Khoản hoàn tiền ghi nhận vào ngày thực tế hoàn, không hồi tố báo cáo ngày doanh thu gốc. |
| BR-018 | Không tự thay sản phẩm thiếu/hỏng. Nếu không thể đáp ứng bất kỳ mặt hàng nào, cửa hàng phải từ chối hoặc hủy toàn bộ đơn; MVP không hỗ trợ hủy riêng từng dòng sản phẩm trong đơn. Hủy từng dòng hàng và việc tính lại khuyến mãi, VAT, phí giao, tồn và hoàn tiền thuộc Giai đoạn sau. |
| BR-019 | Khách đã đăng nhập chỉ tự hủy đơn hàng thuộc tài khoản của mình theo `customer_account_id` khi đơn ở trạng thái Chờ xác nhận. Khách không đăng nhập không tự hủy trên website mà phải liên hệ cửa hàng; sau xác nhận, mọi khách đều phải trao đổi với cửa hàng và tác nhân nội bộ có quyền quyết định. |
| BR-020 | Khiếu nại sai hàng, thiếu hàng hoặc hàng hỏng được trao đổi qua Zalo; thời hạn tiếp nhận là Câu hỏi mở, chưa phải cam kết SLA bắt buộc. |
| BR-021 | Kết quả khiếu nại được lưu gồm: lý do, phương án, số tiền hoàn và ghi chú; nội dung trao đổi Zalo không lưu trên hệ thống. |
| BR-022 | Hoàn tiền có thể một phần hoặc toàn bộ. Quản lý cửa hàng có thể đề nghị; hệ thống tự tạo yêu cầu Chờ hoàn khi khách hủy đơn đã thanh toán; Quản trị viên tổng phê duyệt và ghi bằng chứng hoàn. Không có SLA cố định. |
| BR-023 | Mọi khoản hoàn tiền được thực hiện ngoài hệ thống; bằng chứng/mã giao dịch phải được nhập lại vào hệ thống. |
| BR-024 | Phí giao = công thức cửa hàng cấu hình áp dụng trên quãng đường Google Maps; phí tại bước đặt hàng là phí cuối cùng khách phải trả. |
| BR-025 | Cửa hàng chịu chênh lệch giữa phí thu của khách và phí Xanh SM thực tế. |
| BR-026 | Chỉ giao trong ngày và mặc định giao sớm nhất; ghi chú giao hàng là tùy chọn. |
| BR-027 | Địa chỉ ngoài vùng phục vụ hoặc vượt quãng đường tối đa không được tạo đơn hoặc thanh toán. |
| BR-028 | Sau giờ ngừng nhận đơn, chức năng đặt hàng bị khóa; Quản lý cửa hàng có thể khóa sớm thủ công. |
| BR-029 | Luồng thông thường không được chuyển lùi trạng thái; chỉ Quản trị viên tổng được sửa lùi kèm lý do và ghi nhật ký kiểm toán. |
| BR-030 | Đơn ở trạng thái Tạm dừng vẫn giữ tồn và hiển thị thông báo chung cho khách khi xử lý ngoại lệ sau xác nhận. Nguyên nhân “quá hạn xác minh ảnh chuyển khoản/VietQR” **đã được thay thế**; thời hạn ngoại lệ sau xác nhận được chốt tại OQ-004. |
| BR-031 | Danh mục sản phẩm dùng chung có đúng ba trạng thái `DRAFT`, `PUBLISHED`, `DISCONTINUED`. Chỉ cho phép `DRAFT → PUBLISHED`, `PUBLISHED → DRAFT`, `PUBLISHED → DISCONTINUED`, `DRAFT → DISCONTINUED`; `DISCONTINUED` là trạng thái kết thúc và không được xuất bản lại. Muốn bán lại phải tạo bản ghi sản phẩm mới hoặc nhân bản có liên kết lịch sử. SKU theo cửa hàng quản lý bật/tắt bán, giá, tồn, tồn an toàn và trạng thái vận hành theo từng cửa hàng; hết tồn/tạm ngừng bán không đổi danh mục sản phẩm sang `DISCONTINUED`. |
| BR-032 | Dữ liệu đã có lịch sử giao dịch không được xóa vĩnh viễn. |
| BR-033 | Chỉ Quản trị viên tổng được thay đổi giá bán; giá của đơn hàng đã tạo không đổi theo cập nhật sau đó. |
| BR-034 | MVP chỉ hỗ trợ mã giảm giá theo phần trăm trên tiền hàng đủ điều kiện, không gồm phí giao; áp dụng giới hạn giảm tối đa trước khi cộng phí giao và làm tròn đến 1 đồng. |
| BR-035 | Mỗi đơn tối đa một mã, không cộng dồn. Quản trị viên tổng có thể cấu hình thời gian hiệu lực, giá trị đơn tối thiểu, mức giảm tối đa, tổng lượt dùng và giới hạn theo số điện thoại. |
| BR-036 | Hệ thống giữ một lượt mã khi tạo đơn, ghi nhận đã dùng khi thanh toán thành công và giải phóng lượt giữ khi đơn hết hạn. |
| BR-037 | Cửa hàng từ chối/hủy đơn thì trả lại lượt dùng; khách tự hủy thì không trả lại lượt dùng, kể cả lượt mới ở trạng thái giữ. Tiền hoàn căn cứ trên số tiền thực trả. |
| BR-038 | **Đã được thay thế trong phiên bản 1.3.** Không còn luồng khách gửi bằng chứng hoặc Quản trị viên phục hồi đơn vì tiền đến muộn. Thanh toán được nhà cung cấp xác minh sau khi đơn hàng ở `CANCELLED` hoặc `EXPIRED` phải ghi nhận `PAID`, giữ nguyên đơn hàng và tạo đúng một `PENDING_REFUND`; khách muốn mua phải tạo đơn hàng mới. |
| BR-039 | Đơn hàng thuộc tài khoản chỉ xác định quyền sở hữu bằng `customer_account_id`. Số điện thoại người nhận, email khôi phục hoặc dữ liệu khách không đăng nhập không tạo quyền sở hữu; đơn hàng không đăng nhập không tự liên kết và không xuất hiện trong lịch sử tài khoản chỉ vì trùng email/số điện thoại. |
| BR-040 | Khách hàng có tài khoản tự hủy hợp lệ hoặc tác nhân nội bộ hủy đơn hàng không đăng nhập phải chuyển đơn sang `CANCELLED` và giải phóng tồn đúng một lần. Nếu thanh toán đã `PAID` thì tạo đúng một nghĩa vụ hoàn tiền ở `PENDING_REFUND`; nếu xác nhận đã thanh toán đến sau thì cũng tạo đúng một nghĩa vụ và không phục hồi đơn hàng. |
| BR-041 | Khi trạng thái đơn hàng là Chờ xác nhận, giao diện khách không hiển thị nhãn Chờ xác nhận đơn độc: chưa có lần thanh toán hoặc lần thanh toán ở `INITIATED` → Chờ thanh toán; lần thanh toán ở `PENDING` → Đang xử lý thanh toán; lần thanh toán chính ở `PAID` → Đã thanh toán – chờ cửa hàng xác nhận; trạng thái `PENDING_VERIFICATION` **đã được thay thế** và loại khỏi luồng cổng thanh toán. |
| BR-042 | Chỉ Quản trị viên tổng được truyền/cập nhật trường giá. Yêu cầu của Quản lý cửa hàng phải dùng danh sách trường được phép; nếu chứa trường giá thì API từ chối toàn bộ yêu cầu và không thay đổi dữ liệu. |
| BR-043 | Mỗi đơn hàng có thể có nhiều lần thanh toán. Mỗi lần thanh toán có ID nội bộ, nhà cung cấp, mã tham chiếu của nhà cung cấp, khóa chống trùng lặp (idempotency key), số tiền, loại tiền tệ, trạng thái, `created_at`, `provider_attempt_expires_at`, mã giao dịch của nhà cung cấp khi có và dữ liệu kiểm toán. Lần thanh toán ở `FAILED` hoặc `EXPIRED` không được tái sử dụng; thử thanh toán lại phải tạo lần thanh toán mới. |
| BR-044 | Thanh toán chỉ chuyển sang `PAID` sau khi hệ thống máy chủ (backend) xác minh cơ chế xác thực của nhà cung cấp và khớp ngữ cảnh nhà cung cấp/đơn vị bán, mã tham chiếu thanh toán, mã tham chiếu đơn hàng, số tiền, loại tiền tệ và trạng thái giao dịch. URL chuyển hướng sau thanh toán, tham số truy vấn phía trình duyệt hoặc ảnh chụp màn hình không được dùng để quyết định kết quả thanh toán. |
| BR-045 | Tạo lần thanh toán, nhận phản hồi tự động/IPN, truy vấn trạng thái, chọn lần thanh toán chính, hủy đơn, giải phóng tồn, giữ/tiêu thụ lượt mã và tạo nghĩa vụ hoàn tiền phải đảm bảo không gây tác động trùng lặp (idempotent); yêu cầu hoặc tín hiệu phản hồi lặp lại không được tạo tác động nghiệp vụ trùng. |
| BR-046 | Khi tín hiệu phản hồi không đến, đến chậm hoặc trạng thái chưa rõ, hệ thống phải truy vấn nhà cung cấp trước khi kết luận. Quá thời gian chờ, lỗi 5xx hoặc thiếu tín hiệu phản hồi không tự chuyển thanh toán sang `FAILED`/`EXPIRED`. Tín hiệu phản hồi/truy vấn thành công đến sau vẫn phải ghi nhận đúng sự thật tài chính theo BR-052 và BR-053. |
| BR-047 | MVP chỉ hỗ trợ MoMo và một cổng thanh toán VietQR có yêu cầu thanh toán riêng, webhook/IPN được xác thực và API truy vấn trạng thái. Chuyển khoản ngân hàng thủ công, tải lên/xác minh ảnh biên lai và quyền nhân viên tự chuyển thanh toán qua cổng sang `PAID` thuộc Giai đoạn sau. |
| BR-048 | `order_payment_deadline` là hạn nghiệp vụ để tạo hoặc hoàn tất lần thanh toán; `provider_attempt_expires_at` là hạn riêng của lần thanh toán do nhà cung cấp trả về hoặc được xác định từ hợp đồng tích hợp đã chốt. Không gán cứng một thời hạn dùng chung cho mọi nhà cung cấp. |
| BR-049 | Không tạo lần thanh toán mới sau `order_payment_deadline`. Lần thanh toán được tạo hợp lệ trước thời hạn này có thể tiếp tục tới `provider_attempt_expires_at`. Khi kết quả khởi tạo không rõ ràng, phải truy vấn lần thanh toán hiện tại trước khi thử lại, không tạo lần thanh toán trùng. |
| BR-050 | Thanh toán và đơn hàng có vòng đời độc lập. Thanh toán đạt `PAID` khi đơn hàng còn ở `PENDING_CONFIRMATION` không tự động xác nhận đơn hàng; cửa hàng vẫn phải xác nhận theo quyền và điều kiện nghiệp vụ. |
| BR-051 | Tín hiệu phản hồi sai chữ ký/cơ chế xác thực, sai nhà cung cấp, ngữ cảnh đơn vị bán, mã tham chiếu thanh toán/đơn hàng, số tiền hoặc loại tiền tệ phải bị từ chối và ghi nhật ký kiểm toán; không được ghi `PAID`, không tự gắn sang đơn hàng khác và không tạo tác động tồn/mã/hoàn tiền. |
| BR-052 | Nếu thanh toán được xác minh `PAID` sau khi đơn hàng đã `CANCELLED` hoặc `EXPIRED`, đơn hàng giữ nguyên trạng thái, hệ thống tạo đúng một nghĩa vụ hoàn tiền ở `PENDING_REFUND`, không tự mở lại/chuẩn bị/giao hàng và Quản trị viên không được phục hồi đơn hàng trong MVP. |
| BR-053 | Nếu nhiều lần thanh toán của một đơn hàng cùng đạt `PAID`, lần thanh toán thành công đầu tiên được chọn nguyên tử làm lần thanh toán chính. Mọi khoản thu thành công dư vẫn được ghi nhận và mỗi khoản dư tạo đúng một nghĩa vụ hoàn tiền ở `PENDING_REFUND`; không cộng tiền dư vào đơn hàng và không lặp việc giữ/trừ tồn. |
| BR-054 | Lần thanh toán chỉ có các trạng thái `INITIATED`, `PENDING`, `PAID`, `FAILED`, `EXPIRED`. Nghĩa vụ hoàn tiền có vòng đời riêng gồm `PENDING_REFUND`, `PARTIALLY_REFUNDED`, `REFUNDED`; hoàn tiền không đổi lần thanh toán `PAID` sang trạng thái hoàn tiền. `PENDING_VERIFICATION` không thuộc luồng cổng thanh toán. |
| BR-055 | Hoàn tiền trong MVP có thể thực hiện thủ công ngoài cổng thanh toán. Hệ thống phải lưu số tiền phải hoàn, cấu phần tiền hàng/phí giao, số đã hoàn, mã giao dịch hoặc bằng chứng tham chiếu và nhật ký kiểm toán; bằng chứng hoàn không được dùng để quyết định thanh toán ban đầu. |
| BR-056 | Chuẩn tích hợp nhà cung cấp dùng chung phải được hiện thực cho MoMo và cổng thanh toán VietQR; ánh xạ trạng thái, chữ ký/xác thực, thời hạn hiệu lực, cơ chế thử lại và điểm cuối API truy vấn riêng của từng nhà cung cấp nằm trong hồ sơ tích hợp đã được kiểm thử trên môi trường sandbox. |
| BR-057 | MVP không cung cấp trang công khai hoặc API để khách không đăng nhập tự tra cứu đơn hàng. Mã đơn hàng, số điện thoại hoặc email không phải cơ chế cấp quyền truy cập dữ liệu đơn hàng không đăng nhập trên website. |
| BR-058 | Ngay sau khi tạo đơn hàng không đăng nhập, website hiển thị trong phiên hiện tại: mã đơn hàng, trạng thái tạo đơn và thanh toán hiện tại lấy từ máy chủ, hướng dẫn lưu mã, số điện thoại/Zalo, giờ hỗ trợ và hướng dẫn cung cấp thông tin cho cửa hàng khi cần hỏi trạng thái hoặc yêu cầu hủy. Trang kết quả không cấp quyền xem lại đơn hàng sau phiên hiện tại. |
| BR-059 | Khách đã đăng nhập chỉ xem đơn hàng thuộc tài khoản có `customer_account_id` khớp tài khoản. Đơn hàng không đăng nhập có `customer_account_id = NULL`, không tự liên kết theo số điện thoại/email và không xuất hiện trong lịch sử tài khoản khi khách đăng nhập hoặc tạo tài khoản sau đó. |
| BR-060 | Trước khi đơn hàng được xác nhận, tác nhân nội bộ có quyền chỉ được cập nhật cho đơn hàng không đăng nhập các thông tin: tên người nhận, số điện thoại liên hệ, ghi chú giao hàng và chi tiết địa chỉ không làm đổi cửa hàng phục vụ, vùng giao, quãng đường tính phí hoặc phí giao. Không sửa trực tiếp sản phẩm, số lượng, giá, mã giảm, phí giao đã chốt, số tiền phải trả, phương thức thanh toán, VAT sau khi phát hành hóa đơn, `customer_account_id`, lần thanh toán hoặc trạng thái thanh toán. |
| BR-061 | Nếu thay đổi địa chỉ làm đổi quãng đường, phí giao, vùng phục vụ hoặc cửa hàng xử lý, MVP phải hủy đơn hàng theo quy tắc hiện hành và hướng dẫn khách tạo đơn hàng mới. Sau khi đơn hàng đã xác nhận hoặc bắt đầu chuẩn bị, yêu cầu thay đổi thực hiện theo chính sách vận hành riêng, không tự động cập nhật và phải ghi nhật ký kiểm toán. |
| BR-062 | Tài khoản khách hàng là tùy chọn; đặt hàng không cần tài khoản luôn được duy trì. Đơn hàng thuộc tài khoản và đơn hàng không đăng nhập dùng chung luồng xử lý đơn hàng/thanh toán/tồn kho; `customer_account_id` trên đơn hàng được phép để trống (`NULL`). |
| BR-063 | Số điện thoại/email người nhận trên đơn hàng chỉ là dữ liệu chốt thông tin đơn hàng; số điện thoại người nhận chốt trên đơn được chuẩn hóa E.164 và tách biệt ngữ nghĩa với số điện thoại đăng nhập. Số điện thoại chuẩn hóa của tài khoản phải là duy nhất; không cho tạo tài khoản thứ hai cùng số điện thoại chuẩn hóa và không dùng dữ liệu người nhận hay đơn hàng không đăng nhập để suy diễn quyền sở hữu tài khoản. |
| BR-064 | Đơn hàng thuộc tài khoản chỉ xác định quyền sở hữu bằng `customer_account_id`; đăng nhập hoặc tạo tài khoản sau khi đặt hàng không đăng nhập không làm đơn hàng không đăng nhập xuất hiện trong lịch sử tài khoản. |
| BR-065 | Mật khẩu tài khoản khách hàng tối thiểu 8 ký tự; không bắt buộc chữ hoa, chữ số hoặc ký tự đặc biệt. |
| BR-066 | Khách hàng không tự đổi số điện thoại đăng nhập trong MVP. Số điện thoại chuẩn hóa không tự được giải phóng do tài khoản không hoạt động lâu; trường hợp số điện thoại bị tái sử dụng/tranh chấp phải đưa tài khoản vào trạng thái `UNDER_DISPUTE` và chỉ Quản trị viên tổng được xử lý sau khi xác minh thủ công có ghi nhật ký kiểm toán. |
| BR-067 | **Đã được thay thế bởi Quyết định phiên bản 1.6:** email khôi phục không được thu thập hoặc sử dụng cho việc khôi phục mật khẩu hay đăng nhập trong MVP; các trường dữ liệu nền liên quan được giữ ở trạng thái chưa sử dụng/dự phòng cho tương lai. |
| BR-068 | Khi khách hàng quên mật khẩu, chỉ Quản trị viên tổng được thực hiện đặt lại mật khẩu trực tiếp sau quy trình hỗ trợ vận hành. Thao tác đặt lại phải ghi nhật ký kiểm toán tác nhân/đối tượng/kết quả, tăng `security_version`, thu hồi mọi phiên đăng nhập khách hàng; không tạo phiên mới, không đổi số điện thoại, không tự kích hoạt lại `DISABLED` hoặc kết thúc `UNDER_DISPUTE`. Quản lý cửa hàng không có quyền này trong MVP. |
| BR-069 | Tài khoản khách hàng có đúng các trạng thái nghiệp vụ `ACTIVE`, `TEMPORARILY_LOCKED`, `DISABLED`, `UNDER_DISPUTE`; mọi chuyển đổi trạng thái phải có tác nhân, lý do, thời điểm và ghi nhật ký kiểm toán. Khách hàng và Quản lý cửa hàng không được đổi trạng thái tài khoản. |
| BR-070 | `TEMPORARILY_LOCKED` có thể do hệ thống áp dụng vì đăng nhập thất bại hoặc kiểm soát rủi ro tạm thời; chặn đăng nhập mới nhưng không thu hồi phiên đăng nhập hiện hữu chỉ vì lỗi đăng nhập thất bại. Hệ thống có thể tự mở khóa khi hết thời hạn nếu không có hạn chế khác; Quản trị viên tổng có thể mở khóa thủ công kèm lý do và nhật ký kiểm toán. |
| BR-071 | Chỉ Quản trị viên tổng được chuyển tài khoản vào hoặc ra khỏi `DISABLED` hoặc `UNDER_DISPUTE`. Chuyển vào một trong hai trạng thái này phải vô hiệu hóa toàn bộ phiên đăng nhập hiện hữu và chặn mọi yêu cầu được bảo vệ ngay sau khi hoàn tất giao dịch cơ sở dữ liệu. |
| BR-072 | Đặt lại mật khẩu bởi quản trị viên không tự kích hoạt lại tài khoản `DISABLED` và không tự kết thúc `UNDER_DISPUTE`. |
| BR-073 | Thu hồi phiên đăng nhập logic phải có hiệu lực ngay khi giao dịch bảo mật hoàn tất. Mỗi yêu cầu được bảo vệ phải kiểm tra trạng thái tài khoản và phiên bản bảo mật/phiên đăng nhập hiện hành; mã phiên chưa hết hạn không được vượt qua lệnh thu hồi. Đổi hoặc đặt lại mật khẩu phải thu hồi các phiên hiện có, trừ phiên mới được chính sách phát hành rõ ràng sau khi hoàn tất đặt lại. |
| BR-074 | MVP không dùng Zalo OTP hoặc SMS OTP cho đăng ký, đăng nhập, khôi phục hay đặt lại mật khẩu. |
| BR-075 | Mỗi nghĩa vụ hoàn tiền có ID riêng, đơn hàng, lần thanh toán/khoản thu nguồn, khóa nghiệp vụ duy nhất, lý do, tiền hàng phải hoàn, phí giao phải hoàn, tổng phải hoàn, số đã hoàn, số còn phải hoàn, trạng thái, thời điểm và nhật ký kiểm toán. |
| BR-076 | Một lần thanh toán `PAID` có thể phát sinh không hoặc nhiều nghĩa vụ hoàn tiền theo các lý do hợp lệ; tổng tiền đã hoàn từ mọi nghĩa vụ không được vượt khoản tiền thực thu có thể hoàn của lần thanh toán đó. |
| BR-077 | Tạo và cập nhật nghĩa vụ hoàn tiền phải nguyên tử và không trùng lặp theo sự kiện nghiệp vụ. Thanh toán thành công sau khi hủy/hết hạn và mỗi lần thanh toán thành công dư tạo đúng một nghĩa vụ riêng; thử lại không tạo nghĩa vụ hoặc bản ghi hoàn tiền trùng. |
| BR-078 | MVP không xác minh quyền sở hữu số điện thoại đăng nhập. Giao diện phải nêu rõ số điện thoại là định danh đăng nhập và khách hàng phải nhập đúng số của mình; rủi ro người khác đăng ký trước số được chấp nhận và xử lý qua bộ phận hỗ trợ/Quản trị viên tổng đặt lại mật khẩu hoặc xử lý tranh chấp, không xử lý qua đơn hàng không đăng nhập. |
| BR-079 | **Đã được thay thế bởi Quyết định phiên bản 1.6:** không có luồng xác minh hoặc thay đổi email khôi phục trong MVP. Các trường dữ liệu sẵn có chỉ là năng lực dự phòng và không được suy diễn là đã xác minh hay có thể sử dụng. |
| BR-080 | Nếu chưa phát sinh chuyến giao hoặc chi phí giao thực tế thì hoàn toàn bộ phí giao. Nếu chi phí giao đã phát sinh, Quản trị viên tổng quyết định phần phí giao được hoàn và bắt buộc lưu lý do cùng nhật ký kiểm toán. |
| BR-081 | Mỗi khoản hoàn tiền một phần phải chỉ rõ riêng phần hoàn tiền hàng và phần hoàn phí giao; hệ thống không tự phân bổ. Hoàn tiền toàn bộ bằng tổng tiền đã thu chưa hoàn trừ khoản không hoàn được Quản trị viên tổng xác nhận hợp lệ có lý do và nhật ký kiểm toán. |
| BR-082 | Hủy đơn trước khi phát hành hóa đơn thì không phát hành và đánh dấu yêu cầu VAT đã hủy. Hủy/hoàn sau phát hành do kế toán điều chỉnh, thay thế hoặc hủy ngoài website; website chỉ ghi nhận kết quả, số hóa đơn liên quan, ngày xử lý, loại xử lý và bằng chứng tham chiếu. |

# 8. Yêu cầu chức năng

## 8.1. Khách hàng và gian hàng trực tuyến

### FR-CUSTOMER-001 — Xem và tìm kiếm sản phẩm

- **Mô tả:** Khách xem danh mục sản phẩm, tìm theo tên/mô tả và lọc theo danh mục, mùa vụ, còn/hết hàng.
- **Tác nhân:** Khách hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Danh mục sản phẩm có sản phẩm đã xuất bản.
- **Dữ liệu đầu vào:** Từ khóa, danh mục, mùa vụ, trạng thái tồn.
- **Luồng chính:** Mở danh sách → nhập/chọn bộ lọc → hệ thống trả về sản phẩm phù hợp và phân trang.
- **Luồng ngoại lệ:** Không có kết quả; tham số lọc không hợp lệ; dịch vụ tạm lỗi.
- **Kết quả đầu ra:** Danh sách sản phẩm, SKU khả dụng, giá cửa hàng và trạng thái bán.
- **Quy tắc nghiệp vụ:** BR-006, BR-009, BR-031.
- **Tiêu chí chấp nhận:** Kết quả chỉ chứa sản phẩm đã xuất bản; tổ hợp bộ lọc dùng phép giao (AND); tìm kiếm không phân biệt hoa/thường; SKU hết hàng không thể mua.
- **Trường hợp kiểm thử quan trọng:** Từ khóa có/không kết quả; danh mục cha/con; nhiều mùa vụ; SKU cuối cùng hết hàng; phân trang.
- **Phụ thuộc:** FR-PRODUCT-001, FR-PRODUCT-003.
- **Giai đoạn:** MVP.

### FR-CUSTOMER-002 — Xem chi tiết sản phẩm

- **Mô tả:** Hiển thị tên, mô tả, ảnh, giá, lượt bán, trạng thái và các SKU/quy cách của sản phẩm.
- **Tác nhân:** Khách hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Sản phẩm trên danh mục dùng chung ở trạng thái `PUBLISHED`; SKU theo cửa hàng tồn tại tại cửa hàng hiện hành.
- **Dữ liệu đầu vào:** Đường dẫn tĩnh (slug)/ID sản phẩm, cửa hàng hiện hành.
- **Luồng chính:** Mở URL → tải dữ liệu → chọn SKU → hiển thị giá và khả năng mua.
- **Luồng ngoại lệ:** Sản phẩm ở `DRAFT`/`DISCONTINUED`; SKU theo cửa hàng tắt bán; SKU tạm hết theo BR-009; đường dẫn tĩnh cũ.
- **Kết quả đầu ra:** Chi tiết sản phẩm hoặc trang không khả dụng/chuyển hướng phù hợp.
- **Quy tắc nghiệp vụ:** BR-005 đến BR-009.
- **Tiêu chí chấp nhận:** Lượt bán chỉ tính từ đơn hoàn thành; giá đúng cửa hàng; đường dẫn tĩnh cũ chuyển hướng 301 tới đường dẫn mới; SKU tạm hết không thêm được vào giỏ.
- **Trường hợp kiểm thử quan trọng:** Nhiều SKU; sản phẩm hết toàn bộ SKU; đường dẫn tĩnh thay đổi; ảnh thiếu văn bản thay thế (alt text) bị chặn xuất bản.
- **Phụ thuộc:** FR-PRODUCT-001, FR-PRODUCT-002.
- **Giai đoạn:** MVP.

### FR-CUSTOMER-003 — Quản lý giỏ hàng

- **Mô tả:** Khách thêm SKU, sửa số lượng, xóa, nhập tối đa một mã giảm giá phần trăm và xem tổng tiền tạm tính.
- **Tác nhân:** Khách hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** SKU đang bán và tồn khả dụng > 0.
- **Dữ liệu đầu vào:** SKU, số lượng, mã giảm giá tùy chọn.
- **Luồng chính:** Thêm → kiểm tra tồn → áp dụng/loại mã → cập nhật tiền hàng, giảm giá, phí giao và tổng → lưu giỏ theo phiên làm việc của khách.
- **Luồng ngoại lệ:** SKU hết hàng, vượt tồn, giá/trạng thái thay đổi, số lượng không hợp lệ, mã không hợp lệ/hết lượt/không đạt điều kiện.
- **Kết quả đầu ra:** Giỏ hàng hợp lệ và tổng tiền hàng hiện tại.
- **Quy tắc nghiệp vụ:** BR-005, BR-008, BR-009, BR-034 đến BR-037.
- **Tiêu chí chấp nhận:** Không cho số lượng ≤ 0 hoặc vượt tồn khả dụng; kiểm tra lại giá/tồn/mã trước khi đặt hàng; tối đa một mã; hiển thị riêng số tiền giảm.
- **Trường hợp kiểm thử quan trọng:** Thêm trùng SKU; sửa vượt tồn; SKU ngừng bán; mã hợp lệ/hết hạn/hết lượt; đạt/không đạt giá trị tối thiểu; giới hạn theo số điện thoại.
- **Phụ thuộc:** FR-INVENTORY-003, FR-PROMOTION-001.
- **Giai đoạn:** MVP.

### FR-CUSTOMER-004 — Đặt hàng không cần tài khoản

- **Mô tả:** Khách đặt hàng không tài khoản bằng họ tên, số điện thoại và địa chỉ nhận hàng; ghi chú tùy chọn.
- **Tác nhân:** Khách hàng, Google Maps.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Giỏ hàng hợp lệ; cửa hàng đang nhận đơn.
- **Dữ liệu đầu vào:** Họ tên, số điện thoại, địa chỉ, tọa độ, ghi chú, lựa chọn VAT, phương thức thanh toán.
- **Luồng chính:** Nhập thông tin → Google Maps gợi ý địa chỉ → ghim vị trí nếu không chắc chắn → tính phí/tổng → xác nhận → tạo đơn.
- **Luồng ngoại lệ:** Không xác định được tọa độ; ngoài vùng hoặc vượt khoảng cách; sau giờ nhận đơn; giỏ/mã giảm thay đổi; Google Maps lỗi.
- **Kết quả đầu ra:** Đơn ở trạng thái Chờ xác nhận, mã đơn, số tiền cần thanh toán và tồn được giữ. Với đơn hàng không đăng nhập, trang kết quả trong phiên hiện tại hiển thị trạng thái tạo đơn/thanh toán lấy từ máy chủ, hướng dẫn lưu mã, số điện thoại hoặc Zalo, giờ hỗ trợ và hướng dẫn cung cấp thông tin cho cửa hàng khi cần hỏi trạng thái/thay đổi/yêu cầu hủy.
- **Quy tắc nghiệp vụ:** BR-002 đến BR-005, BR-010, BR-024 đến BR-028.
- **Tiêu chí chấp nhận:** Tối đa ba bước; bắt buộc họ tên/số điện thoại/địa chỉ; ngoài vùng hoặc vượt khoảng cách thì không được tạo đơn/thanh toán; tổng tiền sau giảm và phí giao được chốt trước thanh toán; trang kết quả chỉ hiển thị đơn hàng vừa tạo trong ngữ cảnh hiện hành và đáp ứng BR-058; trạng thái thanh toán đọc từ máy chủ, không tin URL chuyển hướng sau thanh toán hay tham số truy vấn trên URL; không có đường dẫn/biểu mẫu công khai để mở đơn khác, tự sửa hoặc tự hủy. Khi ngữ cảnh phiên không còn hợp lệ, tải lại trang chỉ hiển thị hướng dẫn liên hệ cửa hàng và không khôi phục quyền bằng mã đơn + số điện thoại/email.
- **Trường hợp kiểm thử quan trọng:** Địa chỉ hợp lệ/không chắc chắn; ngoài vùng; cửa hàng khóa nhận đơn; tồn thay đổi đồng thời; tải lại trang khi ngữ cảnh còn/hết hiệu lực; sửa URL chuyển hướng/tham số truy vấn; thử nhập/gửi lặp mã đơn khác; thử tự sửa/tự hủy.
- **Phụ thuộc:** FR-ORDER-001, FR-STORE-002, FR-PAYMENT-001.
- **Giai đoạn:** MVP.

### FR-CUSTOMER-005 — Tra cứu đơn hàng không đăng nhập — Đã được thay thế

- **Mô tả:** **Đã được thay thế bởi BR-057 và Quyết định MVP phiên bản 1.4.** Không triển khai trang/API công khai, phiên/mã xác thực khách không đăng nhập hoặc giới hạn tần suất dành riêng cho việc khách không đăng nhập tự tra cứu đơn hàng.
- **Tác nhân:** Khách không đăng nhập.
- **Ưu tiên:** Không áp dụng.
- **Ghi chú xử lý lịch sử:** Không tồn tại đường dẫn/API công khai cho khách không đăng nhập nhập mã đơn + số điện thoại/email để đọc dữ liệu đơn hàng; mã đơn hàng không cấp quyền truy cập website. Nội dung này không phải tiêu chí chấp nhận của một yêu cầu chức năng đang áp dụng.
- **Giai đoạn:** Đã được thay thế; không thuộc MVP.

### FR-CUSTOMER-006 — Yêu cầu hóa đơn VAT

- **Mô tả:** Khách chọn xuất hóa đơn VAT và nhập đủ thông tin tại bước đặt hàng.
- **Tác nhân:** Khách hàng, Quản lý cửa hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Đang ở bước đặt hàng.
- **Dữ liệu đầu vào:** Tên đơn vị, mã số thuế, địa chỉ đơn vị, email nhận hóa đơn, tên người nhận.
- **Luồng chính:** Chọn VAT → nhập/kiểm tra dữ liệu → lưu vào dữ liệu chốt của đơn hàng → cửa hàng xuất hóa đơn ngoài hệ thống → cập nhật số/trạng thái hóa đơn.
- **Luồng ngoại lệ:** Thiếu trường dữ liệu; thông tin không hợp lệ; phát hành thất bại; đơn hàng bị hủy/hoàn trước hoặc sau khi hóa đơn được phát hành.
- **Kết quả đầu ra:** Yêu cầu VAT và kết quả phát hành gắn với đơn hàng.
- **Quy tắc nghiệp vụ:** Giá đã gồm thuế; dữ liệu đơn cũ không đổi theo hồ sơ cửa hàng mới; áp dụng BR-082.
- **Tiêu chí chấp nhận:** Không cho hoàn tất đặt hàng có VAT khi thiếu trường bắt buộc; hủy trước phát hành ghi yêu cầu VAT đã hủy và không phát hành; sau phát hành website không tự điều chỉnh hóa đơn mà lưu kết quả kế toán gồm số hóa đơn liên quan, ngày/loại xử lý và bằng chứng tham chiếu; Quản lý cửa hàng chỉ xem đơn thuộc cửa hàng; mọi cập nhật đều ghi nhật ký kiểm toán.
- **Trường hợp kiểm thử quan trọng:** Đơn không VAT; thiếu mã số thuế/email; cập nhật số hóa đơn trùng; hủy trước phát hành; hoàn một phần/toàn bộ sau phát hành.
- **Phụ thuộc:** FR-ADMIN-004.
- **Giai đoạn:** MVP.

### FR-CUSTOMER-007 — Khách hàng đã đăng nhập tự hủy đơn

- **Mô tả:** Cho phép khách hàng đã đăng nhập tự hủy đơn hàng thuộc tài khoản của mình khi đơn vẫn ở trạng thái `PENDING_CONFIRMATION` — Chờ xác nhận.
- **Tác nhân:** Khách hàng đã đăng nhập, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Phiên đăng nhập hợp lệ; `customer_account_id` của đơn hàng khớp tài khoản hiện hành; đơn ở `PENDING_CONFIRMATION`; cửa hàng chưa xác nhận, chuẩn bị hoặc giao hàng.
- **Dữ liệu đầu vào:** Định danh đơn hàng, phiên đăng nhập, lý do hủy bắt buộc, xác nhận cuối và khóa chống trùng lặp (idempotency key) hoặc cơ chế tương đương.
- **Luồng chính:** Khách mở đơn hàng trong lịch sử tài khoản → hệ thống xác minh quyền sở hữu bằng `customer_account_id` → chỉ hiển thị nút Hủy khi đơn ở Chờ xác nhận → khách nhập/chọn lý do → hệ thống cảnh báo hậu quả hủy và quy tắc mã giảm → khách xác nhận → máy chủ mở giao dịch cơ sở dữ liệu, kiểm tra lại phiên đăng nhập, quyền sở hữu, trạng thái và khóa chống trùng lặp → chuyển `CANCELLED` → giải phóng tồn và xử lý lượt mã đúng một lần → tạo nghĩa vụ hoàn tiền nếu thanh toán đã `PAID` → ghi nhật ký kiểm toán → trả về một kết quả nghiệp vụ duy nhất.
- **Luồng ngoại lệ:** Phiên đăng nhập không hợp lệ/hết hạn; đơn không thuộc tài khoản; cửa hàng xác nhận trước khi giao dịch hủy hoàn tất; trạng thái không cho phép; yêu cầu lặp; cập nhật đồng thời; tác vụ tạo nghĩa vụ hoàn tiền sau khi hoàn tất giao dịch bị lỗi và phải thử lại không gây trùng lặp.
- **Kết quả đầu ra:** Đơn hàng chuyển sang `CANCELLED`; tồn kho và lượt mã được xử lý đúng một lần; chưa có thanh toán `PAID` thì chưa tạo hoàn tiền; thanh toán đã hoặc về sau được nhà cung cấp xác minh `PAID` tạo đúng một `PENDING_REFUND`; đơn hàng không tự mở lại.
- **Quy tắc nghiệp vụ:** BR-019, BR-037, BR-039, BR-040, BR-045, BR-052; quyền sở hữu đơn hàng thuộc tài khoản chỉ dựa trên `customer_account_id`, không dựa trên số điện thoại người nhận; chỉ tự hủy ở `PENDING_CONFIRMATION`; toàn bộ tác động phải chống lặp (idempotent); không hoàn lượt mã khi BR-037 quy định không hoàn; thanh toán thành công sau khi hủy không phục hồi đơn hàng.
- **Tiêu chí chấp nhận:** Chỉ chủ sở hữu đơn hàng thuộc tài khoản được tự hủy; nút Hủy chỉ xuất hiện ở Chờ xác nhận; đơn hàng không đăng nhập không thể hủy trong màn hình tài khoản; không hủy được đơn của tài khoản khác; cửa hàng xác nhận trước khi giao dịch hoàn tất thì lệnh hủy thất bại; nhấn đúp/thử lại không lặp tác động; thanh toán thành công sau khi hủy tạo đúng một `PENDING_REFUND`; đơn hàng không tự chuyển sang xác nhận/chuẩn bị/giao; nhật ký kiểm toán có tác nhân, thời điểm, lý do và kết quả.
- **Trường hợp kiểm thử quan trọng:** Đơn thuộc tài khoản chưa/đã thanh toán; đơn tài khoản khác; đơn không đăng nhập cùng số điện thoại đăng nhập; tranh chấp đồng thời với thao tác xác nhận của cửa hàng; nhấn đúp/thử lại; phiên đăng nhập hết hạn; tín hiệu phản hồi đã thanh toán sau khi hủy; đơn có mã giảm; thử lại tạo nghĩa vụ hoàn tiền sau lỗi.
- **Phụ thuộc:** Cơ chế tài khoản khách hàng theo Quyết định tại Mục 24; FR-ORDER-002, FR-ORDER-003, FR-PAYMENT-004, FR-PAYMENT-006, FR-INVENTORY-003, FR-PROMOTION-002, NFR-SECURITY-003, NFR-SECURITY-004.
- **Giai đoạn:** MVP.

### FR-CUSTOMER-008 — Hỗ trợ trạng thái và hủy đơn hàng không đăng nhập qua cửa hàng

- **Mô tả:** Khách không đăng nhập không có quyền tự đọc hoặc tự hủy đơn hàng không đăng nhập trên website; khi cần hỏi trạng thái, thay đổi thông tin hoặc yêu cầu hủy, khách phải liên hệ cửa hàng qua kênh hỗ trợ được công bố.
- **Tác nhân:** Khách không đăng nhập, Quản lý cửa hàng, Quản trị viên tổng. Trong MVP, Quản lý cửa hàng thực hiện nghiệp vụ nhân viên cửa hàng theo Ma trận phân quyền theo vai trò.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Khách cung cấp mã đơn hàng và thông tin đối chiếu theo quy trình xác minh thủ công; tác nhân nội bộ đã đăng nhập và có quyền trên cửa hàng của đơn hàng.
- **Dữ liệu đầu vào:** Mã đơn hàng, thông tin đối chiếu; nếu yêu cầu thay đổi thì gồm trường đề nghị, giá trị mới và lý do. Mã đơn + số điện thoại/email không được dùng làm thông tin xác thực trên website.
- **Luồng chính:** Khách liên hệ kênh hỗ trợ → tác nhân nội bộ tra cứu trong hệ thống quản trị nội bộ theo phạm vi cửa hàng → đối chiếu thông tin theo quy trình cửa hàng → nếu không đạt thì không tiết lộ toàn bộ dữ liệu → nếu đạt thì trả lời trạng thái, cập nhật trường được BR-060 cho phép hoặc hủy khi trạng thái cho phép → ghi tác nhân, lý do, dữ liệu trước/sau và thời điểm → xử lý các tác động tồn/mã/thanh toán/hoàn tiền đúng quy tắc.
- **Luồng ngoại lệ:** Xác minh không đạt; đơn hàng không tồn tại/đã kết thúc; tác nhân sai phạm vi cửa hàng; trường dữ liệu bị cấm sửa; địa chỉ làm đổi quãng đường/phí/vùng/cửa hàng; đơn hàng đã xác nhận/chuẩn bị; yêu cầu lặp/đồng thời; thanh toán được xác minh sau khi hủy.
- **Kết quả đầu ra:** Khách không đăng nhập nhận thông tin/kết quả qua kênh hỗ trợ; đơn hàng hợp lệ được cập nhật hoặc chuyển `CANCELLED` đúng một lần; thanh toán thành công sau khi hủy tạo đúng một `PENDING_REFUND` và không mở lại đơn hàng.
- **Quy tắc nghiệp vụ:** BR-039, BR-040, BR-057 đến BR-061; quy trình thủ công không tạo phiên/mã truy cập cho khách không đăng nhập; đơn hàng không đăng nhập không tự liên kết tài khoản; nhân viên không hủy khi trạng thái/quyền không cho phép; thao tác hủy chống lặp; website hiển thị kênh, giờ hỗ trợ và thông tin cần cung cấp tại bước đặt hàng/trang kết quả.
- **Tiêu chí chấp nhận:** Không có trang/API công khai hoặc biểu mẫu cho khách không đăng nhập tự mở đơn, tự sửa hoặc tự hủy; tác nhân nội bộ được phép tìm kiếm/xử lý trong hệ thống quản trị nội bộ theo phạm vi cửa hàng; xác minh không đạt không tiết lộ toàn bộ đơn hàng; chỉ các trường tại BR-060 được sửa trước xác nhận; thay đổi địa chỉ thuộc BR-061 buộc hủy và tạo đơn mới; mọi thao tác sửa/hủy có tác nhân, lý do, dữ liệu trước/sau, thời điểm; không tạo phiên/mã xác thực cho khách không đăng nhập; thanh toán sau khi hủy không mở lại đơn hàng; đơn hàng không đăng nhập không xuất hiện trong lịch sử tài khoản.
- **Trường hợp kiểm thử quan trọng:** Sửa từng trường được phép; cố sửa sản phẩm/số lượng/giá/mã/phí/tổng/thanh toán/VAT đã phát hành/`customer_account_id`; địa chỉ cùng/khác vùng-phí-cửa hàng; đơn đã xác nhận/chuẩn bị; xác minh đạt/không đạt; tác nhân khác cửa hàng; thử lại/tranh chấp đồng thời; phản hồi đã thanh toán sau khi hủy; số điện thoại/email khách không đăng nhập trùng tài khoản.
- **Phụ thuộc:** FR-ORDER-002, FR-ORDER-003, FR-PAYMENT-004, FR-PAYMENT-006, FR-INVENTORY-003, FR-PROMOTION-002, NFR-SECURITY-003, NFR-SECURITY-006, BR-060, BR-061.
- **Giai đoạn:** MVP.

### FR-CUSTOMER-009 — Lịch sử đơn hàng thuộc tài khoản

- **Mô tả:** Khách đã đăng nhập xem danh sách và chi tiết các đơn hàng thuộc quyền sở hữu của tài khoản.
- **Tác nhân:** Khách hàng đã đăng nhập.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Phiên đăng nhập hợp lệ.
- **Dữ liệu đầu vào:** Tài khoản hiện hành, bộ lọc/phân trang tùy chọn và định danh đơn hàng khi xem chi tiết.
- **Luồng chính:** Hệ thống truy vấn đơn hàng theo `customer_account_id` → hiển thị lịch sử và trạng thái đơn hàng/thanh toán/giao hàng → cho phép hành động hợp lệ như FR-CUSTOMER-007.
- **Luồng ngoại lệ:** Phiên đăng nhập hết hạn; đơn hàng không thuộc tài khoản; đơn hàng là đơn không đăng nhập; truy cập trực tiếp ID của tài khoản khác.
- **Kết quả đầu ra:** Chỉ các đơn hàng thuộc tài khoản hiện hành.
- **Quy tắc nghiệp vụ:** BR-039, BR-041, BR-059; không suy diễn quyền sở hữu hoặc bổ sung lịch sử từ số điện thoại/email.
- **Tiêu chí chấp nhận:** Đơn hàng không đăng nhập không xuất hiện dù trùng số điện thoại/email hoặc được tạo trước khi đăng ký; truy cập chéo tài khoản bị từ chối; trạng thái lấy từ máy chủ.
- **Trường hợp kiểm thử quan trọng:** Tài khoản có/không có đơn hàng; đơn không đăng nhập cùng số điện thoại/email; đăng ký/đăng nhập sau khi đặt hàng không đăng nhập; truy cập đơn tài khoản khác; phiên đăng nhập hết hạn.
- **Phụ thuộc:** FR-ORDER-002, NFR-SECURITY-004.
- **Giai đoạn:** MVP.

### FR-CUSTOMER-010 — Đăng ký tài khoản khách hàng

- **Mô tả:** Cho phép khách tạo tài khoản khách hàng bằng số điện thoại đăng nhập chưa xác minh quyền sở hữu và mật khẩu, không làm mất quy trình đặt hàng không cần tài khoản.
- **Tác nhân:** Khách hàng, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Dữ liệu đầu vào:** Số điện thoại chuẩn hóa E.164 và mật khẩu đáp ứng BR-065.
- **Luồng chính:** Hiển thị cảnh báo số điện thoại là định danh đăng nhập và phải là số của khách hàng → chuẩn hóa E.164 → kiểm tra tính duy nhất của số điện thoại chuẩn hóa → tạo tài khoản không qua OTP số điện thoại → ghi nhật ký kiểm toán.
- **Luồng ngoại lệ:** Dữ liệu sai; số điện thoại chuẩn hóa đã tồn tại; vượt giới hạn tần suất truy cập.
- **Quy tắc nghiệp vụ:** BR-062 đến BR-067, BR-074, BR-078; không tự liên kết đơn hàng không đăng nhập và đơn hàng không đăng nhập không phải bằng chứng quyền sở hữu.
- **Tiêu chí chấp nhận:** Không tạo được tài khoản thứ hai cùng số điện thoại chuẩn hóa; mật khẩu 8 ký tự hợp lệ dù không có chữ hoa/số/ký tự đặc biệt; giao diện hiển thị cảnh báo về số điện thoại; không gửi Zalo/SMS OTP; số điện thoại đăng nhập và dữ liệu chốt người nhận tách biệt; đơn hàng không đăng nhập cũ không xuất hiện.
- **Phụ thuộc:** OQ-028.
- **Giai đoạn:** MVP.

### FR-CUSTOMER-011 — Đăng nhập tài khoản khách hàng

- **Mô tả:** Khách hàng đăng nhập bằng số điện thoại chuẩn hóa E.164 và mật khẩu hoặc tiếp tục mua hàng không đăng nhập.
- **Tác nhân:** Khách hàng, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Luồng chính:** Chuẩn hóa số điện thoại → xác thực mật khẩu và trạng thái tài khoản → cấp phiên đăng nhập → ghi nhật ký kiểm toán.
- **Luồng ngoại lệ:** Sai thông tin đăng nhập; `TEMPORARILY_LOCKED`; `DISABLED`; `UNDER_DISPUTE`; vượt giới hạn tần suất truy cập.
- **Quy tắc nghiệp vụ:** BR-065, BR-069 đến BR-074; thông báo lỗi không tiết lộ số điện thoại/tài khoản có tồn tại hay không.
- **Tiêu chí chấp nhận:** Chỉ thông tin đăng nhập hợp lệ và trạng thái cho phép mới tạo phiên đăng nhập; khóa tạm thời do đăng nhập thất bại không tự thu hồi phiên cũ; tài khoản bị vô hiệu hóa hoặc đang tranh chấp không tạo phiên; đặt hàng không cần tài khoản vẫn hoạt động.
- **Phụ thuộc:** FR-CUSTOMER-014, NFR-SECURITY-007, OQ-028.
- **Giai đoạn:** MVP.

### FR-CUSTOMER-012 — Đổi mật khẩu khi đã đăng nhập

- **Mô tả:** Khách hàng đã đăng nhập tự đổi mật khẩu bằng mật khẩu hiện tại.
- **Tác nhân:** Khách hàng, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Luồng chính:** Xác thực mật khẩu hiện tại → kiểm tra mật khẩu mới và xác nhận mật khẩu → cập nhật nguyên tử giá trị băm mật khẩu và tăng `security_version` → ghi nhật ký kiểm toán `PASSWORD_CHANGED` → đăng xuất và yêu cầu đăng nhập lại.
- **Luồng ngoại lệ:** Chưa đăng nhập; mật khẩu hiện tại sai; xác nhận mật khẩu không khớp; mật khẩu không đạt chính sách.
- **Tiêu chí chấp nhận:** Sai mật khẩu hiện tại không đổi giá trị băm/`security_version`; thành công sẽ thu hồi toàn bộ phiên đăng nhập kể cả phiên hiện tại; mật khẩu cũ không đăng nhập được, mật khẩu mới đăng nhập được; nhật ký kiểm toán không chứa mật khẩu/mã phiên.
- **Giai đoạn:** MVP.

### FR-CUSTOMER-013 — Đặt lại mật khẩu bởi quản trị viên

- **Mô tả:** Khách hàng quên mật khẩu liên hệ cửa hàng/quản trị viên/bộ phận hỗ trợ; Quản trị viên tổng có quyền đặt mật khẩu mới trực tiếp cho khách hàng trong hệ thống quản trị nội bộ.
- **Tác nhân:** Quản trị viên tổng, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Luồng chính:** Quản trị viên tổng đã đăng nhập chọn khách hàng → nhập mật khẩu mới + xác nhận mật khẩu → tầng ứng dụng kiểm tra quyền → cập nhật nguyên tử giá trị băm mật khẩu và tăng `security_version` → ghi nhật ký kiểm toán tác nhân/đối tượng/kết quả → khách hàng đăng nhập lại.
- **Luồng ngoại lệ:** Chưa đăng nhập; khách hàng/Quản lý cửa hàng gọi thao tác; đối tượng không tồn tại; xác nhận mật khẩu/mật khẩu không hợp lệ.
- **Quy tắc nghiệp vụ:** Không có tính năng tự quên/đặt lại mật khẩu công khai; không email khôi phục, không email/liên kết/mã đặt lại mật khẩu, không OTP, SMS, Zalo OTP hoặc câu hỏi bảo mật. Các trường/bảng khôi phục sẵn có giữ ở trạng thái chưa sử dụng/dự phòng, không thay đổi cấu trúc nền.
- **Tiêu chí chấp nhận:** Chỉ Quản trị viên tổng được đặt lại mật khẩu trong MVP; mọi phiên đăng nhập cũ của khách hàng bị thu hồi; mật khẩu cũ thất bại/mật khẩu mới đăng nhập được; không phát hành phiên đăng nhập mới; nhật ký kiểm toán không chứa mật khẩu/giá trị băm/mã phiên.
- **Phụ thuộc:** NFR-SECURITY-007.
- **Giai đoạn:** MVP.

### FR-CUSTOMER-014 — Trạng thái tài khoản và thu hồi phiên đăng nhập

- **Mô tả:** Thực thi vòng đời tài khoản khách hàng và vô hiệu hóa phiên đăng nhập theo Quyết định bảo mật.
- **Tác nhân:** Hệ thống, Quản trị viên tổng. Khách hàng chỉ chịu tác động, không được đổi trạng thái tài khoản.
- **Ưu tiên:** Bắt buộc.
- **Luồng chính:** Kiểm tra tác nhân/chuyển đổi trạng thái → chuyển trạng thái trong giao dịch cơ sở dữ liệu → cập nhật phiên bản bảo mật/phiên đăng nhập và ghi nhật ký kiểm toán nếu chuyển đổi yêu cầu thu hồi → hoàn tất giao dịch → mọi yêu cầu được bảo vệ kiểm tra trạng thái/phiên bản hiện hành và từ chối phiên đã thu hồi.
- **Luồng ngoại lệ:** Chuyển đổi sai; cập nhật đồng thời; thu hồi thất bại; yêu cầu đang chạy tại thời điểm hoàn tất giao dịch.
- **Quy tắc nghiệp vụ:** BR-069 đến BR-073; chỉ Quản trị viên tổng đổi `DISABLED`/`UNDER_DISPUTE`; hệ thống có thể tự khóa/mở khóa tạm thời; Quản trị viên tổng được mở khóa thủ công; Khách hàng/Quản lý cửa hàng không được đổi trạng thái.
- **Tiêu chí chấp nhận:** Yêu cầu dùng phiên cũ sau khi hoàn tất giao dịch vô hiệu hóa/tranh chấp hoặc đổi/đặt lại mật khẩu bị từ chối dù mã phiên chưa hết hạn; khóa tạm thời không làm phiên cũ mất hiệu lực chỉ vì đăng nhập thất bại; tự mở khóa chỉ xảy ra khi hết hạn và không có hạn chế khác; Quản trị viên mở khóa phải có lý do; chuyển đổi/thu hồi chống lặp và ghi nhật ký kiểm toán đầy đủ.
- **Phụ thuộc:** NFR-SECURITY-003, NFR-SECURITY-007, OQ-031.
- **Giai đoạn:** MVP.

## 8.2. Sản phẩm

### FR-PRODUCT-001 — Quản lý danh mục sản phẩm dùng chung

- **Mô tả:** Quản trị viên tổng tạo/sửa/khóa sản phẩm, mô tả, ảnh, danh mục cha–con và mùa vụ.
- **Tác nhân:** Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Quản trị viên tổng đăng nhập hợp lệ.
- **Dữ liệu đầu vào:** Tên, mô tả, ảnh, danh mục, mùa vụ, SEO, trạng thái.
- **Luồng chính:** Tạo `DRAFT` → nhập dữ liệu/xem trước → xuất bản thành `PUBLISHED`; Quản trị viên có thể đưa `PUBLISHED` về `DRAFT` để gỡ tạm/chỉnh sửa hoặc chuyển `DRAFT`/`PUBLISHED` sang `DISCONTINUED`.
- **Luồng ngoại lệ:** Thiếu dữ liệu; đường dẫn tĩnh trùng; ảnh sai định dạng; dữ liệu đã có giao dịch không thể xóa.
- **Kết quả đầu ra:** Danh mục sản phẩm dùng chung đã lưu/xuất bản.
- **Quy tắc nghiệp vụ:** Trạng thái danh mục sản phẩm chỉ gồm `DRAFT`, `PUBLISHED`, `DISCONTINUED`; BR-031, BR-032. Trạng thái bán/tạm hết không thuộc danh mục dùng chung.
- **Tiêu chí chấp nhận:** Chỉ bốn chuyển đổi tại BR-031 được chấp nhận; không chuyển khỏi `DISCONTINUED`; bán lại bản ghi đã ngừng kinh doanh phải tạo bản ghi mới/nhân bản có liên kết lịch sử; một sản phẩm gắn được nhiều danh mục và mùa vụ; chỉ `PUBLISHED` có thể xuất hiện trên gian hàng trực tuyến khi SKU theo cửa hàng được bật và khả dụng; danh mục dùng chung không sửa được bởi Quản lý cửa hàng; mọi thay đổi được ghi nhật ký kiểm toán.
- **Trường hợp kiểm thử quan trọng:** Bốn chuyển đổi hợp lệ; cố xuất bản lại/đưa về nháp bản ghi `DISCONTINUED`; hết tồn/tắt SKU theo cửa hàng không đổi trạng thái danh mục dùng chung; danh mục cha bị khóa; nhiều mùa vụ; đường dẫn tĩnh trùng; xóa sản phẩm đã bán.
- **Phụ thuộc:** FR-ADMIN-002.
- **Giai đoạn:** MVP.

### FR-PRODUCT-002 — Quản lý SKU, giá và trạng thái bán theo cửa hàng

- **Mô tả:** Quản trị viên tổng quản lý SKU/quy cách và giá; Quản lý cửa hàng chỉ bật/tắt trạng thái bán và cập nhật các trường được phân quyền.
- **Tác nhân:** Quản trị viên tổng, Quản lý cửa hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Sản phẩm tồn tại; tác nhân có quyền với cửa hàng.
- **Dữ liệu đầu vào:** Quản trị viên: mã SKU, trọng lượng, đơn vị, giá, tồn an toàn và cấu hình SKU theo cửa hàng; Quản lý: bật/tắt bán/trạng thái vận hành SKU theo cửa hàng và các trường phi giá trong danh sách cho phép.
- **Luồng chính:** Quản trị viên tạo/cập nhật SKU và giá → Quản trị viên hoặc Quản lý bật/tắt trạng thái bán theo quyền → API lọc theo danh sách cho phép của tác nhân → lưu lịch sử.
- **Luồng ngoại lệ:** SKU trùng; giá âm/thiếu; Quản lý gửi trường giá hoặc trường ngoài danh sách cho phép; tác nhân ngoài phạm vi cửa hàng.
- **Kết quả đầu ra:** SKU theo cửa hàng có cấu hình bật/tắt bán, trạng thái vận hành, giá và tồn riêng theo cửa hàng; trạng thái tạm hết được suy ra theo BR-009.
- **Quy tắc nghiệp vụ:** BR-005 đến BR-009, BR-031, BR-033, BR-042.
- **Tiêu chí chấp nhận:** Chỉ Quản trị viên cập nhật giá; Quản lý bật/tắt SKU theo cửa hàng đúng phạm vi cửa hàng; API của Quản lý từ chối toàn bộ yêu cầu chứa giá; giá không đổi sau yêu cầu bị từ chối; trạng thái danh mục sản phẩm không bị thay đổi bởi thao tác SKU theo cửa hàng; trạng thái tạm hết không lan sang cửa hàng khác; đơn cũ giữ dữ liệu chốt.
- **Trường hợp kiểm thử quan trọng:** Quản trị viên đổi giá; Quản lý gửi giá qua giao diện/API/gán hàng loạt trái phép; yêu cầu hỗn hợp giá + trạng thái; cửa hàng khác; tồn chạm ngưỡng; SKU ngừng bán.
- **Phụ thuộc:** FR-STORE-002, FR-INVENTORY-003.
- **Giai đoạn:** MVP.

### FR-PRODUCT-003 — Danh mục và mùa vụ

- **Mô tả:** Quản trị viên tổng quản lý cây danh mục và mùa vụ tùy chỉnh, cho phép gắn nhiều giá trị vào sản phẩm.
- **Tác nhân:** Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Quản trị viên đăng nhập.
- **Dữ liệu đầu vào:** Tên, quan hệ cha–con, trạng thái; tên mùa vụ, thời gian hiệu lực nếu cấu hình.
- **Luồng chính:** Tạo/sắp xếp → gắn sản phẩm → xuất bản.
- **Luồng ngoại lệ:** Chu trình cây danh mục; xóa nút đang dùng; mùa vụ trùng.
- **Kết quả đầu ra:** Dữ liệu lọc/trình đơn/trang chủ.
- **Quy tắc nghiệp vụ:** Không xóa vĩnh viễn danh mục/mùa vụ đã dùng; chỉ khóa.
- **Tiêu chí chấp nhận:** Không tạo được chu trình; sản phẩm có thể thuộc nhiều danh mục và mùa vụ.
- **Trường hợp kiểm thử quan trọng:** Danh mục nhiều cấp; khóa danh mục; lọc nhiều mùa vụ.
- **Phụ thuộc:** Không.
- **Giai đoạn:** MVP.

### FR-PRODUCT-004 — Quản lý hình ảnh

- **Mô tả:** Tải lên, sắp xếp, tối ưu và xuất bản ảnh sản phẩm/banner.
- **Tác nhân:** Quản trị viên tổng; Quản lý cửa hàng đối với nội dung riêng của cửa hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Tác nhân có quyền nội dung tương ứng.
- **Dữ liệu đầu vào:** JPG/PNG/WebP ≤ 10 MB, văn bản thay thế (alt text), thứ tự.
- **Luồng chính:** Tải ảnh lên → kiểm tra → lưu ảnh gốc → sinh các kích thước tương thích đa màn hình và định dạng WebP/AVIF → xem trước.
- **Luồng ngoại lệ:** Sai loại/kích thước; xử lý ảnh thất bại; thiếu văn bản thay thế cho ảnh quan trọng.
- **Kết quả đầu ra:** Ảnh tối ưu và siêu dữ liệu ảnh.
- **Quy tắc nghiệp vụ:** Tối đa 10 ảnh/sản phẩm; giữ ảnh gốc.
- **Tiêu chí chấp nhận:** Chặn tệp không hợp lệ; ảnh xuất bản có nguồn ảnh tương thích đa màn hình; ảnh quan trọng có văn bản thay thế.
- **Trường hợp kiểm thử quan trọng:** Tệp 10 MB/vượt 10 MB; 10/11 ảnh; lỗi tối ưu ảnh.
- **Phụ thuộc:** NFR-PERFORMANCE-001, NFR-USABILITY-002.
- **Giai đoạn:** MVP.

## 8.3. Đơn hàng và giao hàng

### FR-ORDER-001 — Tạo đơn và giữ tồn

- **Mô tả:** Tạo đơn hàng, giữ tồn và giữ lượt mã trong thời gian khách thực hiện bước thanh toán ban đầu.
- **Tác nhân:** Khách hàng, Bộ lập lịch hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Dữ liệu đặt hàng hợp lệ, tồn đủ, cửa hàng đang nhận đơn.
- **Dữ liệu đầu vào:** Dữ liệu chốt giỏ hàng, khách hàng, địa chỉ, giảm giá, phí giao, VAT, thanh toán.
- **Luồng chính:** Kiểm tra lại → tạo mã ngẫu nhiên → lưu dữ liệu chốt → giữ tồn → đặt trạng thái Chờ xác nhận/Chờ thanh toán.
- **Luồng ngoại lệ:** Cạnh tranh tồn; cấu hình cửa hàng thiếu; tạo đơn lặp; lỗi hệ thống.
- **Kết quả đầu ra:** Một đơn hàng thuộc một cửa hàng, bản ghi giữ tồn/lượt mã và các mốc hết hạn.
- **Quy tắc nghiệp vụ:** BR-002, BR-005, BR-010, BR-011, BR-036, BR-043, BR-048, BR-049.
- **Tiêu chí chấp nhận:** Tạo đơn và giữ tồn nhất quán; không bán vượt tồn; yêu cầu lặp không tạo đơn trùng.
- **Trường hợp kiểm thử quan trọng:** Hai khách mua SKU/lượt mã cuối; thử lại tạo đơn/lần thanh toán; lần thanh toán trước/sau `order_payment_deadline`; hết hạn phía nhà cung cấp; phản hồi/truy vấn muộn.
- **Phụ thuộc:** FR-INVENTORY-003, FR-PAYMENT-001.
- **Giai đoạn:** MVP.

### FR-ORDER-002 — Quản lý vòng đời đơn hàng

- **Mô tả:** Quản lý trạng thái đơn hàng theo sơ đồ tại Mục 10.
- **Tác nhân:** Khách hàng, Quản lý cửa hàng, Quản trị viên tổng, Bộ lập lịch hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Đơn tồn tại; tác nhân có quyền; điều kiện chuyển trạng thái đạt.
- **Dữ liệu đầu vào:** Trạng thái đích, lý do, ghi chú.
- **Luồng chính:** Kiểm tra quyền/điều kiện → cập nhật → chạy tác động kho/doanh thu/hoàn tiền → ghi nhật ký kiểm toán.
- **Luồng ngoại lệ:** Chuyển sai; sửa lùi không phải Quản trị viên; trạng thái kết thúc; thao tác đồng thời.
- **Kết quả đầu ra:** Trạng thái mới và lịch sử bất biến.
- **Quy tắc nghiệp vụ:** BR-012 đến BR-016, BR-029, BR-030, BR-039 đến BR-056.
- **Tiêu chí chấp nhận:** Không bỏ bước; mọi chuyển trạng thái có tác nhân/thời điểm; sửa lùi chỉ Quản trị viên + lý do; giao diện khách dùng nhãn kết hợp đơn hàng/thanh toán theo BR-041.
- **Trường hợp kiểm thử quan trọng:** Hủy từng giai đoạn; xác nhận khi chưa thanh toán; khách và cửa hàng cập nhật đồng thời; ba nhãn Chờ xác nhận theo trạng thái thanh toán; thanh toán thành công sau khi đơn hủy/hết hạn; giao thành công.
- **Phụ thuộc:** FR-PAYMENT-001, FR-PAYMENT-003, FR-PAYMENT-006, FR-INVENTORY-003.
- **Giai đoạn:** MVP.

### FR-ORDER-003 — Hủy, từ chối và hết hạn

- **Mô tả:** Xử lý khách hàng có tài khoản tự hủy theo quyền sở hữu, tác nhân nội bộ hủy đơn hàng không đăng nhập sau xác minh hỗ trợ, cửa hàng từ chối/hủy và hệ thống tự hết hạn.
- **Tác nhân:** Khách hàng, Quản lý cửa hàng, Quản trị viên tổng, Bộ lập lịch hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Đơn hàng chưa ở trạng thái kết thúc.
- **Dữ liệu đầu vào:** Lý do, người thao tác.
- **Luồng chính:** Xác minh quyền và trạng thái trong giao dịch cơ sở dữ liệu → cập nhật Đã hủy → giải phóng/kiểm tra tồn → tạo Chờ hoàn nếu đã trả → xử lý lượt mã → ghi nhật ký kiểm toán.
- **Luồng ngoại lệ:** Phiên tài khoản/quyền sở hữu không hợp lệ; khách không đăng nhập yêu cầu cửa hàng nhưng xác minh không đạt; cửa hàng vừa xác nhận; khách hủy sau xác nhận; trạng thái kết thúc; yêu cầu lặp; tạo Chờ hoàn thất bại.
- **Kết quả đầu ra:** Đơn kết thúc phù hợp, tồn kho và tài chính đồng bộ.
- **Quy tắc nghiệp vụ:** BR-010, BR-013, BR-018, BR-019, BR-022, BR-037 đến BR-040, BR-045 đến BR-055.
- **Tiêu chí chấp nhận:** Tuân thủ FR-CUSTOMER-007 và FR-CUSTOMER-008; khách hàng có tài khoản không tự hủy sau xác nhận; khách không đăng nhập không có API tự hủy; đơn `CANCELLED`/`EXPIRED` không được phục hồi trong MVP; thanh toán xác minh `PAID` sau đó tạo đúng một `PENDING_REFUND`; khách muốn mua phải tạo đơn mới.
- **Trường hợp kiểm thử quan trọng:** Hủy đơn đã/chưa thanh toán; tranh chấp đồng thời với xác nhận của cửa hàng và tín hiệu phản hồi thanh toán; nhấn đúp/thử lại; nhiều lần thanh toán cùng thành công; thanh toán thành công sau khi hủy/hết hạn.
- **Phụ thuộc:** FR-CUSTOMER-007, FR-CUSTOMER-008, FR-PAYMENT-004, FR-INVENTORY-003.
- **Giai đoạn:** MVP.

### FR-ORDER-004 — Tạm dừng đơn hàng

- **Mô tả:** Tạm dừng đơn khi cần liên hệ hoặc xử lý ngoại lệ sau xác nhận; không dùng trạng thái này cho tải lên/xác minh ảnh thanh toán.
- **Tác nhân:** Quản lý cửa hàng, Quản trị viên tổng, Bộ lập lịch hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Đơn ở Đã xác nhận, Đang chuẩn bị hoặc Sẵn sàng giao và có ngoại lệ hợp lệ.
- **Dữ liệu đầu vào:** Lý do, thời hạn cấu hình.
- **Luồng chính:** Lưu trạng thái trước → Tạm dừng và giữ tồn → cảnh báo Quản lý cửa hàng → tiếp tục về trạng thái trước hoặc xử lý theo quyết định hợp lệ.
- **Luồng ngoại lệ:** Tạm dừng ở trạng thái không hợp lệ; thời hạn thiếu; đơn bị hủy đồng thời.
- **Kết quả đầu ra:** Đơn tạm dừng có ghi nhật ký kiểm toán; khách thấy thông báo chung.
- **Quy tắc nghiệp vụ:** BR-030.
- **Tiêu chí chấp nhận:** Không lộ ghi chú nội bộ; tiếp tục đúng trạng thái trước; mọi cảnh báo được ghi nhật ký kiểm toán; không dùng Tạm dừng để phục hồi đơn `EXPIRED` do thanh toán đến sau.
- **Trường hợp kiểm thử quan trọng:** Tạm dừng từng trạng thái sau xác nhận; hết hạn ngoại lệ; Quản trị viên sửa lùi.
- **Phụ thuộc:** OQ-004 phải đóng trước UAT.
- **Giai đoạn:** MVP.

### FR-ORDER-005 — Quản lý giao hàng Xanh SM thủ công

- **Mô tả:** Quản lý cửa hàng đặt Xanh SM ngoài hệ thống và cập nhật trạng thái giao hàng.
- **Tác nhân:** Quản lý cửa hàng, Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Đơn đã xác nhận và sẵn sàng theo luồng.
- **Dữ liệu đầu vào:** Trạng thái, mã chuyến/tài xế nếu có, ghi chú, thời gian.
- **Luồng chính:** Tạo chuyến ngoài hệ thống → cập nhật Chờ tài xế → Đang giao → thành công/thất bại.
- **Luồng ngoại lệ:** Hủy chuyến; giao thất bại; hoàn hàng.
- **Kết quả đầu ra:** Lịch sử giao hàng và trạng thái đơn hàng liên kết.
- **Quy tắc nghiệp vụ:** Không tích hợp API; giao thành công tự hoàn thành đơn.
- **Tiêu chí chấp nhận:** Giao thất bại cho phép Quản lý chọn giao lại/hoàn hàng/hủy; hàng hoàn phải kiểm tra chất lượng.
- **Trường hợp kiểm thử quan trọng:** Hủy chuyến; giao lại; giao thành công; hoàn hàng hỏng.
- **Phụ thuộc:** FR-ORDER-002, FR-INVENTORY-002.
- **Giai đoạn:** MVP.

### FR-ORDER-006 — Ghi nhận kết quả khiếu nại

- **Mô tả:** Quản lý cửa hàng ghi kết quả trao đổi Zalo, không xây phân hệ trò chuyện/khiếu nại trực tiếp trên website.
- **Tác nhân:** Quản lý cửa hàng, Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Đơn đã giao; phản ánh thuộc thời hạn chính sách đã được xác nhận.
- **Dữ liệu đầu vào:** Lý do, phương án giao bổ sung/đổi/hoàn tiền, số tiền, ghi chú.
- **Luồng chính:** Trao đổi ngoài hệ thống → nhập kết quả → tạo tác vụ kho/giao/hoàn tiền.
- **Luồng ngoại lệ:** Ngoài thời hạn chính sách; lý do ngoài chính sách; thiếu dữ liệu.
- **Kết quả đầu ra:** Hồ sơ kết quả khiếu nại gắn với đơn hàng.
- **Quy tắc nghiệp vụ:** BR-020 đến BR-023.
- **Tiêu chí chấp nhận:** Chỉ lý do sai/thiếu/hỏng được đánh dấu hợp lệ; tiền hoàn cần Quản trị viên tổng phê duyệt.
- **Trường hợp kiểm thử quan trọng:** Giao thiếu; đổi hàng; hoàn một phần/toàn bộ; phản ánh muộn.
- **Phụ thuộc:** FR-PAYMENT-004, OQ-012.
- **Giai đoạn:** MVP.

## 8.4. Thanh toán

### FR-PAYMENT-001 — Chọn và khởi tạo thanh toán

- **Mô tả:** Hỗ trợ thanh toán toàn bộ qua MoMo hoặc một cổng thanh toán VietQR; mỗi lần thử tạo một lần thanh toán độc lập.
- **Tác nhân:** Khách hàng, MoMo, Cổng thanh toán VietQR, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Đơn hàng chưa qua `order_payment_deadline`, chưa được thanh toán đủ bởi lần thanh toán chính và phương thức/nhà cung cấp đã cấu hình.
- **Dữ liệu đầu vào:** Nhà cung cấp, mã tham chiếu đơn hàng, số tiền, loại tiền tệ, URL chuyển hướng sau thanh toán và khóa chống trùng lặp.
- **Luồng chính:** Tạo lần thanh toán `INITIATED` với ID riêng → gửi yêu cầu máy chủ tới máy chủ → lưu mã tham chiếu nhà cung cấp, thời hạn nhà cung cấp và dữ liệu trả về → chuyển `PENDING` hoặc trạng thái cuối đã xác minh → trả mã QR/URL thanh toán cho khách.
- **Luồng ngoại lệ:** Khởi tạo quá thời gian chờ/lỗi 5xx hoặc phản hồi không rõ; nhà cung cấp từ chối; thời hạn đã qua; số tiền/loại tiền tệ sai; nhấn đúp; lần thanh toán tương tự đang xử lý.
- **Kết quả đầu ra:** Một lần thanh toán có đầy đủ dữ liệu theo BR-043, gắn một đơn hàng và không tái sử dụng sau `FAILED`/`EXPIRED`.
- **Quy tắc nghiệp vụ:** BR-003 đến BR-005, BR-043 đến BR-049, BR-054, BR-056; không COD, chuyển khoản thủ công, thanh toán tại cửa hàng, VNPay hoặc thanh toán một phần.
- **Tiêu chí chấp nhận:** Không tạo lần thanh toán mới sau `order_payment_deadline`; thử lại khởi tạo cùng khóa chống trùng lặp không tạo lần thanh toán/giao dịch nhà cung cấp trùng; kết quả khởi tạo không rõ được truy vấn trước khi thử lại; số tiền/loại tiền tệ bằng dữ liệu chốt đơn hàng; mỗi lần thanh toán có mã tham chiếu và thời hạn nhà cung cấp hợp lệ trước khi hiển thị phương thức thanh toán.
- **Trường hợp kiểm thử quan trọng:** MoMo/VietQR; nhấn đúp; khởi tạo quá thời gian chờ nhưng nhà cung cấp đã tạo; thử lại cùng/khác khóa; trước/sau thời hạn; hai lần thanh toán nối tiếp; lần cũ ở `FAILED`/`EXPIRED`.
- **Phụ thuộc:** FR-ORDER-001.
- **Giai đoạn:** MVP.

### FR-PAYMENT-002 — Xác nhận chuyển khoản/VietQR thủ công — Đã được thay thế

- **Mô tả:** **Đã được thay thế trong phiên bản 1.3.** Chuyển khoản ngân hàng thủ công, tải lên ảnh biên lai và nhân viên xác minh ảnh không thuộc MVP.
- **Tác nhân:** Không áp dụng trong MVP.
- **Ưu tiên:** Giai đoạn sau.
- **Điều kiện trước:** Chỉ được tái mở bằng yêu cầu thay đổi được Chủ sở hữu sản phẩm phê duyệt.
- **Dữ liệu đầu vào:** Chưa xác định.
- **Luồng chính:** Không có trong MVP; nếu triển khai ở Giai đoạn sau phải có yêu cầu chức năng, phân quyền, thời hạn và sơ đồ trạng thái riêng, không dùng chung luồng cổng thanh toán.
- **Luồng ngoại lệ:** Không áp dụng.
- **Kết quả đầu ra:** Không áp dụng.
- **Quy tắc nghiệp vụ:** BR-014, BR-038 và phần bằng chứng thủ công của BR-010 đã được thay thế; áp dụng BR-047.
- **Rào chắn phạm vi:** MVP không hiển thị tính năng tải lên ảnh, không nhận ảnh biên lai và không cho Quản lý/Quản trị viên tự chuyển lần thanh toán qua cổng sang `PAID`; đây không phải tiêu chí chấp nhận của yêu cầu chức năng đang áp dụng.
- **Trường hợp kiểm thử quan trọng:** Giao diện/API tải ảnh không tồn tại; API cũ bị loại bỏ hoặc từ chối; API nội bộ không có thao tác đặt trạng thái `PAID` thủ công cho thanh toán qua cổng.
- **Phụ thuộc:** Không.
- **Giai đoạn:** Giai đoạn sau.

### FR-PAYMENT-003 — Hồ sơ tích hợp nhà cung cấp MoMo

- **Mô tả:** Hiện thực chuẩn tích hợp nhà cung cấp thanh toán dùng chung cho MoMo qua API khởi tạo, IPN máy chủ tới máy chủ và API truy vấn trạng thái.
- **Tác nhân:** Khách hàng, MoMo, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Đơn vị chấp nhận thanh toán MoMo và thông tin xác thực theo môi trường đã cấu hình.
- **Dữ liệu đầu vào:** Ngữ cảnh đơn vị bán, `requestId`, `orderId`, số tiền, loại tiền tệ, yêu cầu/phản hồi khởi tạo, thời hạn nhà cung cấp, `transId`, IPN, chữ ký số, mã kết quả, thời điểm giao dịch hiệu lực và phản hồi truy vấn.
- **Luồng chính:** FR-PAYMENT-001 tạo lần thanh toán → gọi API khởi tạo → lưu mã tham chiếu/thời hạn → nhận IPN hoặc truy vấn → xác minh chữ ký số và các trường bắt buộc → ánh xạ kết quả nhà cung cấp sang trạng thái BR-054 → áp dụng BR-050 đến BR-053.
- **Luồng ngoại lệ:** Khởi tạo/truy vấn quá thời gian chờ; IPN lặp/chậm/sai chữ ký; sai đơn vị bán/đơn hàng/số tiền; trạng thái chờ kéo dài; tín hiệu phản hồi sau khi đơn hủy/hết hạn; nhiều lần thanh toán cùng thành công.
- **Kết quả đầu ra:** Trạng thái thanh toán chống lặp và nhật ký kiểm toán kỹ thuật.
- **Quy tắc nghiệp vụ:** BR-043 đến BR-056; URL chuyển hướng sau thanh toán không quyết định thanh toán; kết quả chưa rõ phải truy vấn; mọi cập nhật đều chống lặp.
- **Tiêu chí chấp nhận:** MoMo đáp ứng chuẩn FR-PAYMENT-006; IPN/truy vấn hợp lệ có thể ghi `PAID`; tín hiệu phản hồi lặp không ghi tiền hai lần; sai chữ ký/đơn vị bán/đơn hàng/số tiền/loại tiền tệ bị từ chối; quá thời gian chờ/5xx không chuyển thành thất bại; thanh toán thành công sau khi hủy/hết hạn tạo đúng một nghĩa vụ hoàn tiền và không mở lại đơn hàng.
- **Trường hợp kiểm thử quan trọng:** Khởi tạo trước/sau hạn; MoMo hết hạn; thành công/thất bại/đang chờ; lặp lại; can thiệp trái phép; có URL chuyển hướng nhưng không có phản hồi máy chủ; phản hồi trễ nhưng thanh toán đúng hạn; phản hồi trễ và thanh toán sau hạn; truy vấn phục hồi kết quả.
- **Phụ thuộc:** FR-PAYMENT-006, tài liệu/API MoMo và OQ-007.
- **Giai đoạn:** MVP.

### FR-PAYMENT-004 — Hoàn tiền thủ công có phê duyệt

- **Mô tả:** Quản lý cửa hàng hoặc hệ thống tạo yêu cầu Chờ hoàn; Quản trị viên tổng phê duyệt, thực hiện hoàn tiền ngoài hệ thống và nhập bằng chứng.
- **Tác nhân:** Hệ thống, Quản lý cửa hàng, Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Có khoản đã thanh toán và lý do hợp lệ.
- **Dữ liệu đầu vào:** Tổng số tiền phải hoàn, cấu phần tiền hàng, cấu phần phí giao, lý do, phương thức, mã giao dịch hoặc bằng chứng tham chiếu hoàn tiền.
- **Luồng chính:** Quản lý đề nghị hoặc hệ thống tạo từ sự kiện nghiệp vụ hợp lệ → xác định riêng tiền hàng/phí giao → `PENDING_REFUND` → Quản trị viên tổng phê duyệt cấu phần và khoản không hoàn hợp lệ nếu có → thực hiện ngoài hệ thống → nhập mã/bằng chứng tham chiếu → ghi nhận hoàn một phần/toàn bộ.
- **Luồng ngoại lệ:** Số tiền vượt khoản đã thu; thiếu bằng chứng; nhiều lần hoàn vượt tổng.
- **Kết quả đầu ra:** Nghĩa vụ hoàn tiền độc lập ở `PENDING_REFUND`, `PARTIALLY_REFUNDED` hoặc `REFUNDED`, có tiền hàng/phí giao/tổng phải hoàn, số đã hoàn và số còn lại; lần thanh toán nguồn vẫn ở `PAID`.
- **Quy tắc nghiệp vụ:** BR-022, BR-023, BR-040, BR-045, BR-052 đến BR-055, BR-075 đến BR-077, BR-080, BR-081; tổng hoàn ≤ tổng đã thu có thể hoàn; không SLA cố định; khoản hoàn ghi nhận tại ngày thực tế hoàn.
- **Tiêu chí chấp nhận:** Quản lý/khách không tự phê duyệt; hoàn tiền một phần luôn nhập riêng phần tiền hàng và phần phí giao, không tự động phân bổ; chưa phát sinh chi phí giao thì hoàn toàn bộ phí giao, đã phát sinh thì quyết định của Quản trị viên phải có lý do/nhật ký kiểm toán; hoàn toàn bộ tuân theo BR-081; chưa có mã/bằng chứng tham chiếu thì không ghi đã hoàn; nghĩa vụ hoàn chống lặp; số còn lại = tổng phải hoàn − số đã hoàn; tổng hoàn không vượt tiền đã thu; lần thanh toán nguồn vẫn giữ `PAID`; bằng chứng hoàn không thay đổi thanh toán ban đầu.
- **Trường hợp kiểm thử quan trọng:** Khách hủy đơn đã trả; thanh toán sau khi hủy/hết hạn; hai lần thanh toán thành công; nhấn đúp; hoàn một phần nhiều lần; hoàn toàn bộ; từ chối; thiếu tham chiếu; vượt số tiền đã thu.
- **Phụ thuộc:** FR-REPORT-001.
- **Giai đoạn:** MVP.

### FR-PAYMENT-005 — Đối soát thanh toán

- **Mô tả:** Quản lý cửa hàng đối soát hằng ngày theo cửa hàng; Quản trị viên tổng xem toàn chuỗi; hỗ trợ xuất Excel.
- **Tác nhân:** Quản lý cửa hàng, Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Có giao dịch trong kỳ.
- **Dữ liệu đầu vào:** Ngày, cửa hàng, phương thức, trạng thái, kết quả đối soát.
- **Luồng chính:** Lọc → so khớp → đánh dấu/ghi chênh lệch → xuất Excel.
- **Luồng ngoại lệ:** Chênh lệch; giao dịch muộn; tệp xuất lỗi.
- **Kết quả đầu ra:** Báo cáo và lịch sử đối soát.
- **Quy tắc nghiệp vụ:** Quản lý chỉ xem cửa hàng được phân công; thao tác xuất dữ liệu được ghi nhật ký kiểm toán.
- **Tiêu chí chấp nhận:** Có trạng thái chưa/đã đối soát và ghi chú chênh lệch; số tổng khớp dữ liệu nguồn.
- **Trường hợp kiểm thử quan trọng:** MoMo, cổng thanh toán VietQR, phản hồi/truy vấn muộn, lần thanh toán dư, giao dịch hoàn tiền, phân quyền cửa hàng.
- **Phụ thuộc:** FR-PAYMENT-003, FR-PAYMENT-006, FR-PAYMENT-007.
- **Giai đoạn:** MVP.

### FR-PAYMENT-006 — Chuẩn cổng thanh toán, phản hồi tự động và truy vấn trạng thái

- **Mô tả:** Chuẩn hóa cách mọi cổng thanh toán tạo lần thanh toán, xác thực phản hồi tự động/IPN, truy vấn trạng thái và cập nhật thanh toán/đơn hàng/hoàn tiền.
- **Tác nhân:** MoMo, Cổng thanh toán VietQR, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Hồ sơ tích hợp nhà cung cấp, ngữ cảnh đơn vị bán, thông tin xác thực và điểm cuối API từng môi trường đã cấu hình.
- **Dữ liệu đầu vào:** Mã tham chiếu thanh toán/đơn hàng, mã tham chiếu nhà cung cấp, ngữ cảnh đơn vị bán, số tiền, loại tiền tệ, mã giao dịch nhà cung cấp, chữ ký/dữ liệu xác thực, trạng thái, thời điểm hiệu lực và siêu dữ liệu sự kiện gốc an toàn.
- **Luồng chính:** Nhận tín hiệu phản hồi hoặc kết quả truy vấn → xác thực nguồn → tìm lần thanh toán theo nhà cung cấp/đơn vị bán/mã tham chiếu → khớp đơn hàng/số tiền/loại tiền tệ → loại bỏ trùng lặp/khóa xử lý → ánh xạ trạng thái → chọn lần thanh toán chính nếu đã thanh toán → cập nhật sổ cái thanh toán → áp dụng tác động lên đơn hàng/hoàn tiền → ghi nhật ký kiểm toán → gửi xác nhận đã nhận.
- **Luồng ngoại lệ:** Phản hồi lặp/chậm; sai chữ ký; sai đơn vị bán/mã tham chiếu/số tiền/loại tiền tệ; phản hồi và truy vấn mâu thuẫn; truy vấn quá thời gian chờ/5xx; lần thanh toán không tồn tại; nhiều lần thanh toán cùng thành công; đơn hàng đã hủy/hết hạn.
- **Kết quả đầu ra:** Lần thanh toán, sổ cái thanh toán và nghĩa vụ hoàn tiền độc lập hội tụ không trùng lặp theo BR-043 đến BR-056 và BR-075 đến BR-077.
- **Quy tắc nghiệp vụ:** Không dùng URL chuyển hướng sau thanh toán làm nguồn sự thật; phản hồi không đến hoặc trạng thái chưa rõ phải truy vấn; quá thời gian chờ/5xx không là thất bại; phản hồi sai khớp không được gắn sang đơn hàng khác.
- **Tiêu chí chấp nhận:** Một sự kiện nhà cung cấp xử lý lặp chỉ tạo một sự kiện sổ cái thanh toán và một tập tác động nghiệp vụ đi kèm; phản hồi giả mạo/sai khớp không đổi trạng thái; truy vấn phục hồi được phản hồi bị thất lạc; thanh toán sau khi hủy/hết hạn tạo đúng một `PENDING_REFUND`; lần thanh toán thành công đầu tiên được chọn nguyên tử; lần thanh toán thành công dư không làm tăng số tiền đã trả của đơn hàng.
- **Trường hợp kiểm thử quan trọng:** Gửi lặp/phát lại; phản hồi và truy vấn chạy đồng thời; phản hồi hợp lệ đến sau truy vấn; phản hồi sai chữ ký/số tiền/mã tham chiếu/đơn vị bán; nhà cung cấp lỗi 5xx; khởi tạo chưa rõ kết quả; thanh toán sau hủy/hết hạn; hai lần thanh toán cùng thành công.
- **Phụ thuộc:** NFR-SECURITY-005, NFR-RELIABILITY-001, OQ-022 đến OQ-026.
- **Giai đoạn:** MVP.

### FR-PAYMENT-007 — Hồ sơ tích hợp cổng thanh toán VietQR

- **Mô tả:** Hiện thực chuẩn FR-PAYMENT-006 cho một cổng thanh toán VietQR được chọn sau kiểm thử môi trường sandbox và ký hợp đồng; danh sách rút gọn gồm payOS và SePay Payment Gateway.
- **Tác nhân:** Khách hàng, Cổng thanh toán VietQR, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** OQ-022 đã đóng; đơn vị bán, tài khoản quyết toán, thông tin xác thực, webhook và hồ sơ môi trường thử nghiệm/chính thức đã cấu hình.
- **Dữ liệu đầu vào:** Yêu cầu khởi tạo thanh toán, mã QR/URL thanh toán, mã tham chiếu nhà cung cấp, thời hạn nhà cung cấp, webhook/IPN, dữ liệu xác thực, mã giao dịch nhà cung cấp và phản hồi truy vấn.
- **Luồng chính:** Tạo lần thanh toán/mã QR riêng cho đơn hàng → chuyển `PENDING` → nhận webhook/IPN hoặc truy vấn → xác thực và ánh xạ trạng thái nhà cung cấp → áp dụng chuẩn chung.
- **Luồng ngoại lệ:** Nhà cung cấp không tạo được mã QR/mã tham chiếu/thời hạn; webhook không đến/lặp/sai; truy vấn không rõ; trạng thái không ánh xạ được; tài khoản nhận tiền/đơn vị bán sai; nhà cung cấp giới hạn tần suất hoặc gián đoạn.
- **Kết quả đầu ra:** Lần thanh toán VietQR được xác nhận tự động và truy xuất được tới giao dịch nhà cung cấp.
- **Quy tắc nghiệp vụ:** Không dùng dịch vụ chỉ sinh ảnh VietQR; nhà cung cấp bắt buộc có webhook/IPN được xác thực và API truy vấn; không có thao tác nhân viên tự đặt `PAID`.
- **Tiêu chí chấp nhận:** Môi trường sandbox đạt chu trình khởi tạo–sinh QR–webhook–truy vấn; mã QR/mã tham chiếu riêng cho từng lần thanh toán; chỉ chuyển `PAID` sau khi xác thực và khớp đầy đủ; bảng ánh xạ thời hạn/trạng thái được phê duyệt; phản hồi và truy vấn chống lặp.
- **Trường hợp kiểm thử quan trọng:** Môi trường sandbox của payOS hoặc SePay; mã QR riêng từng lần thanh toán; thành công/thất bại/hết hạn/đang chờ; phản hồi lặp/thiếu; sai số tiền/mã tham chiếu/đơn vị bán; mức độ sẵn sàng ngữ cảnh đơn vị bán cho nhiều cửa hàng.
- **Phụ thuộc:** FR-PAYMENT-006, OQ-022 đến OQ-026.
- **Giai đoạn:** MVP.

## 8.5. Khuyến mãi

### FR-PROMOTION-001 — Quản lý mã giảm giá phần trăm

- **Mô tả:** Quản trị viên tổng tạo, sửa, kích hoạt và khóa mã giảm giá phần trăm.
- **Tác nhân:** Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Quản trị viên đăng nhập hợp lệ.
- **Dữ liệu đầu vào:** Mã, phần trăm giảm, thời gian hiệu lực và các điều kiện tùy chọn gồm giá trị đơn tối thiểu, mức giảm tối đa, tổng lượt dùng, giới hạn theo số điện thoại.
- **Luồng chính:** Tạo mã → cấu hình điều kiện → kiểm tra → kích hoạt → theo dõi lượt giữ/đã dùng.
- **Luồng ngoại lệ:** Mã trùng; phần trăm ngoài khoảng hợp lệ; thời gian/điều kiện không hợp lệ; sửa mã đã có đơn hàng áp dụng.
- **Kết quả đầu ra:** Mã sẵn sàng áp dụng hoặc bị khóa.
- **Quy tắc nghiệp vụ:** BR-034 đến BR-037; chỉ Quản trị viên có quyền quản lý.
- **Tiêu chí chấp nhận:** Không tạo được mã trùng; thay đổi không làm đổi đơn hàng đã tạo; mọi thay đổi đều ghi nhật ký kiểm toán.
- **Trường hợp kiểm thử quan trọng:** Kích hoạt/khóa; thời gian biên; giới hạn tổng lượt; giới hạn theo số điện thoại; mức giảm tối đa.
- **Phụ thuộc:** FR-ADMIN-002.
- **Giai đoạn:** MVP.

### FR-PROMOTION-002 — Áp dụng và hoàn lượt mã

- **Mô tả:** Khách áp dụng tối đa một mã; hệ thống tính giảm, giữ/ghi nhận/giải phóng hoặc hoàn lượt theo vòng đời đơn hàng.
- **Tác nhân:** Khách hàng, Hệ thống, Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Giỏ có tiền hàng > 0 và mã đang hiệu lực.
- **Dữ liệu đầu vào:** Mã, số điện thoại, tiền hàng, thời điểm, trạng thái đơn/thanh toán và nguyên nhân hủy.
- **Luồng chính:** Xác minh điều kiện → tính phần trăm/mức trần → giữ lượt khi tạo đơn → ghi nhận đã dùng khi thanh toán hoặc khi khách tự hủy.
- **Luồng ngoại lệ:** Mã hết hạn/hết lượt; không đạt giá trị tối thiểu; số điện thoại vượt giới hạn; đơn hết hạn/hủy/hoàn tiền.
- **Kết quả đầu ra:** Tiền giảm, tổng thanh toán và trạng thái lượt mã.
- **Quy tắc nghiệp vụ:** BR-034 đến BR-037; giảm trên tiền hàng, không gồm phí giao, làm tròn đến 1 đồng.
- **Tiêu chí chấp nhận:** Tối đa một mã; phép tính và hạn mức lượt dùng nhất quán khi thao tác đồng thời; cửa hàng hủy trả lại lượt, khách tự hủy chuyển lượt giữ thành đã dùng hoặc giữ nguyên lượt đã dùng.
- **Trường hợp kiểm thử quan trọng:** Lượt cuối đồng thời; đơn hết hạn; cửa hàng/khách hủy; hoàn một phần/toàn bộ; thay đổi giỏ hàng sau khi áp dụng mã.
- **Phụ thuộc:** FR-ORDER-001, FR-ORDER-003, FR-PAYMENT-004.
- **Giai đoạn:** MVP.

## 8.6. Kho hàng

### FR-INVENTORY-001 — Quản lý tồn thành phẩm theo SKU

- **Mô tả:** Ghi nhận tăng/giảm tồn thành phẩm theo SKU và cửa hàng.
- **Tác nhân:** Quản lý cửa hàng, Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** SKU và cửa hàng tồn tại.
- **Dữ liệu đầu vào:** SKU, cửa hàng, số lượng, loại giao dịch, chứng từ và lý do.
- **Luồng chính:** Tạo phiếu nhập tăng/xuất giảm → kiểm tra → xác nhận → cập nhật tồn và ghi nhật ký kiểm toán.
- **Luồng ngoại lệ:** Số lượng không hợp lệ; xuất vượt tồn; tác nhân ngoài phạm vi; sửa phiếu đã xác nhận.
- **Kết quả đầu ra:** Số dư tồn vật lý theo SKU/cửa hàng và sổ giao dịch kho.
- **Quy tắc nghiệp vụ:** Không quản lý nguyên liệu, lô, FEFO, đóng gói, bao bì, hao hụt hoặc giá vốn trong MVP; không sửa trực tiếp số dư.
- **Tiêu chí chấp nhận:** Mọi thay đổi có chứng từ, tác nhân, thời gian và số dư trước/sau; không có tồn vật lý âm.
- **Trường hợp kiểm thử quan trọng:** Nhập tăng; xuất giảm; xuất vượt tồn; nhiều cửa hàng; phiếu trùng.
- **Phụ thuộc:** FR-STORE-001, FR-PRODUCT-002.
- **Giai đoạn:** MVP.

### FR-INVENTORY-002 — Kiểm kê và điều chỉnh tồn thành phẩm

- **Mô tả:** Kiểm kê SKU và điều chỉnh chênh lệch theo luồng phê duyệt.
- **Tác nhân:** Quản lý cửa hàng, Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** SKU có tồn tại cửa hàng; ngưỡng duyệt đã cấu hình.
- **Dữ liệu đầu vào:** SKU, số đếm thực tế, lý do và chứng từ tùy chọn.
- **Luồng chính:** Nhập số đếm → tính chênh lệch → Quản lý duyệt trong ngưỡng hoặc gửi Quản trị viên tổng → cập nhật tồn.
- **Luồng ngoại lệ:** Vượt ngưỡng; số âm; sửa phiếu đã duyệt.
- **Kết quả đầu ra:** Giao dịch điều chỉnh và nhật ký kiểm toán.
- **Quy tắc nghiệp vụ:** Vượt ngưỡng tiền hoặc tỷ lệ thì cần Quản trị viên tổng duyệt; giá trị ngưỡng thuộc OQ-003.
- **Tiêu chí chấp nhận:** Chỉ cập nhật sau phê duyệt; lưu số trước/sau, tác nhân và lý do.
- **Trường hợp kiểm thử quan trọng:** Bằng/vượt từng ngưỡng; từ chối; kiểm kê lại; điều chỉnh do hàng hỏng.
- **Phụ thuộc:** OQ-003 phải đóng trước UAT.
- **Giai đoạn:** MVP.

### FR-INVENTORY-003 — Tồn khả dụng, giữ và trừ tồn

- **Mô tả:** Tính tồn khả dụng trực tuyến, giữ khi tạo đơn, trừ khi xác nhận và giải phóng theo vòng đời đơn/thanh toán.
- **Tác nhân:** Hệ thống, Quản lý cửa hàng, Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Có tồn thành phẩm.
- **Dữ liệu đầu vào:** SKU, cửa hàng, số lượng và sự kiện đơn hàng/thanh toán.
- **Luồng chính:** Tính theo BR-008 → giữ khi tạo đơn → tiếp tục giữ theo `order_payment_deadline`/lần thanh toán hợp lệ → trừ khi cửa hàng xác nhận hoặc giải phóng khi đơn kết thúc.
- **Luồng ngoại lệ:** Cạnh tranh đồng thời; phản hồi/truy vấn muộn; nhà cung cấp xác minh đã thanh toán sau khi tồn đã giải phóng; nhiều lần thanh toán thành công; đơn Tạm dừng; số dư âm.
- **Kết quả đầu ra:** Tồn vật lý, tồn đang giữ, tồn an toàn và tồn khả dụng nhất quán.
- **Quy tắc nghiệp vụ:** BR-008 đến BR-013, BR-043 đến BR-053.
- **Tiêu chí chấp nhận:** Không có tồn khả dụng âm; không bán vượt tồn; phản hồi/truy vấn hoặc nhiều lần thanh toán thành công không tự giữ/trừ tồn lần nữa; thanh toán thành công sau khi đơn hủy/hết hạn chỉ tạo hoàn tiền, không tự giao hàng.
- **Trường hợp kiểm thử quan trọng:** SKU cuối cùng; hai lượt đặt hàng đồng thời; phản hồi/truy vấn đúng hạn/trễ; thanh toán thành công sau khi đơn hết hạn/hủy; hai lần thanh toán thành công; thời hạn đơn hàng và thời hạn nhà cung cấp; hủy đơn.
- **Phụ thuộc:** FR-ORDER-001, FR-ORDER-003, FR-PAYMENT-001, FR-PAYMENT-004, FR-PAYMENT-006.
- **Giai đoạn:** MVP.

### FR-INVENTORY-004 — Tồn thấp và hết hàng trực tuyến

- **Mô tả:** Cấu hình ngưỡng cảnh báo riêng cho từng SKU và cảnh báo trên bảng điều khiển.
- **Tác nhân:** Quản trị viên tổng, Quản lý cửa hàng, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** SKU tồn tại tại cửa hàng.
- **Dữ liệu đầu vào:** Ngưỡng cảnh báo và tồn an toàn.
- **Luồng chính:** Lưu ngưỡng → giám sát → cảnh báo → suy ra tạm hết cho SKU theo cửa hàng theo BR-009.
- **Luồng ngoại lệ:** Ngưỡng âm/thiếu; tồn thay đổi đồng thời.
- **Kết quả đầu ra:** Bảng điều khiển cảnh báo và trạng thái khả dụng SKU theo cửa hàng, không thay đổi trạng thái danh mục sản phẩm dùng chung.
- **Quy tắc nghiệp vụ:** Ngưỡng cấu hình riêng theo SKU/cửa hàng.
- **Tiêu chí chấp nhận:** Cảnh báo đúng khi chạm ngưỡng; tự mở bán lại khi tồn khả dụng > 0 và SKU không bị khóa.
- **Trường hợp kiểm thử quan trọng:** Chạm/vượt ngưỡng; nhập thêm hàng; SKU bị khóa.
- **Phụ thuộc:** FR-PRODUCT-002.
- **Giai đoạn:** MVP.

## 8.7. Cửa hàng

### FR-STORE-001 — Quản lý hồ sơ cửa hàng

- **Mô tả:** Quản trị viên tổng tạo/sửa/khóa cửa hàng với đầy đủ dữ liệu vận hành.
- **Tác nhân:** Quản trị viên tổng; Quản lý cửa hàng sửa dữ liệu cửa hàng được phép.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Tác nhân đăng nhập hợp lệ.
- **Dữ liệu đầu vào:** Mã/tên, địa chỉ/tọa độ, điện thoại/Zalo, giờ hoạt động, vùng phục vụ, khoảng cách, phí giao, ngân hàng/QR, trạng thái, người quản lý, VAT.
- **Luồng chính:** Tạo bản nháp → cấu hình → kiểm tra danh mục kiểm tra → kích hoạt.
- **Luồng ngoại lệ:** Thiếu cấu hình; mã trùng; đóng khi còn đơn chưa kết thúc.
- **Kết quả đầu ra:** Cửa hàng sẵn sàng hoặc chưa sẵn sàng nhận đơn.
- **Quy tắc nghiệp vụ:** Chỉ kích hoạt khi đủ cấu hình; BR-032.
- **Tiêu chí chấp nhận:** Thiếu bất kỳ cấu hình bắt buộc nào thì không cho kích hoạt; mọi thay đổi được ghi nhật ký kiểm toán.
- **Trường hợp kiểm thử quan trọng:** Thiếu giá/vùng/quản lý; khóa; mở lại.
- **Phụ thuộc:** FR-ADMIN-001.
- **Giai đoạn:** MVP.

### FR-STORE-002 — Giá, vùng phục vụ và phí giao theo cửa hàng

- **Mô tả:** Quản trị viên tổng cấu hình giá SKU; Quản trị viên hoặc Quản lý cửa hàng cấu hình vùng, quãng đường tối đa và công thức phí trong phạm vi được cấp.
- **Tác nhân:** Quản trị viên tổng, Quản lý cửa hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Cửa hàng/SKU tồn tại.
- **Dữ liệu đầu vào:** Giá, khu vực, số km tối đa, phí mở cửa, số km đầu, phí mỗi km, quy tắc làm tròn.
- **Luồng chính:** Quản trị viên nhập giá; tác nhân có quyền nhập cấu hình giao hàng → kiểm tra → có hiệu lực → lưu lịch sử.
- **Luồng ngoại lệ:** Công thức thiếu/âm; phạm vi không hợp lệ.
- **Kết quả đầu ra:** Cấu hình đặt hàng và giao hàng theo cửa hàng.
- **Quy tắc nghiệp vụ:** BR-005, BR-024, BR-027, BR-031, BR-033.
- **Tiêu chí chấp nhận:** Quản lý cửa hàng không sửa được giá qua giao diện/API; đơn hàng lưu dữ liệu chốt về giá/công thức/khoảng cách/phí; thay đổi không sửa đơn cũ.
- **Trường hợp kiểm thử quan trọng:** Mốc km; làm tròn; ngoài vùng; thay đổi giá.
- **Phụ thuộc:** OQ-001, OQ-002 phải đóng trước UAT.
- **Giai đoạn:** MVP.

### FR-STORE-003 — Tạm ngừng và đóng cửa hàng

- **Mô tả:** Phân biệt tạm ngừng nhận đơn và đóng cửa hàng vĩnh viễn.
- **Tác nhân:** Quản trị viên tổng; Quản lý cửa hàng được khóa nhận đơn thủ công trong phạm vi cửa hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Cửa hàng tồn tại.
- **Dữ liệu đầu vào:** Trạng thái, lý do, thời gian.
- **Luồng chính:** Tạm ngừng → chặn đơn mới, tiếp tục xử lý đơn cũ; đóng vĩnh viễn → kiểm tra hết đơn đang xử lý → khóa vĩnh viễn.
- **Luồng ngoại lệ:** Còn đơn khi đóng; mở nhận đơn khi thiếu cấu hình.
- **Kết quả đầu ra:** Trạng thái cửa hàng và lịch sử.
- **Quy tắc nghiệp vụ:** Dữ liệu lịch sử được giữ nguyên.
- **Tiêu chí chấp nhận:** Không đóng được khi còn đơn chưa kết thúc; tạm ngừng không tự hủy đơn cũ.
- **Trường hợp kiểm thử quan trọng:** Tạm ngừng khi còn đơn; đóng khi có/không còn đơn; mở lại.
- **Phụ thuộc:** FR-ORDER-002.
- **Giai đoạn:** MVP.

### FR-STORE-004 — Khởi tạo cửa hàng mới

- **Mô tả:** Danh mục sản phẩm dùng chung tự hiển thị; Quản trị viên tổng cấu hình giá/bật SKU và dữ liệu vận hành trước khi kích hoạt.
- **Tác nhân:** Quản trị viên tổng.
- **Ưu tiên:** Nên có (mức sẵn sàng mở chuỗi trong MVP).
- **Điều kiện trước:** Danh mục sản phẩm dùng chung tồn tại.
- **Dữ liệu đầu vào:** Hồ sơ cửa hàng và cấu hình SKU.
- **Luồng chính:** Tạo cửa hàng → danh mục dùng chung xuất hiện nhưng chưa mở bán → cấu hình → phân công quản lý → kích hoạt.
- **Luồng ngoại lệ:** Thiếu cấu hình; SKU chưa có giá.
- **Kết quả đầu ra:** Cửa hàng mới độc lập dữ liệu vận hành.
- **Quy tắc nghiệp vụ:** Không tự sao chép giá; BR-031.
- **Tiêu chí chấp nhận:** Dữ liệu cửa hàng không rò rỉ sang Quản lý khác; SKU chưa bật không xuất hiện để bán.
- **Trường hợp kiểm thử quan trọng:** Cửa hàng thứ hai; quản lý phụ trách nhiều cửa hàng; báo cáo tổng hợp.
- **Phụ thuộc:** FR-ADMIN-001, FR-PRODUCT-002.
- **Giai đoạn:** Mức sẵn sàng trong MVP.

## 8.8. Quản trị và CMS

### FR-ADMIN-001 — Quản lý tài khoản và phân công cửa hàng

- **Mô tả:** Quản trị viên tổng tạo, khóa, đặt lại mật khẩu và phân công Quản lý cho một hoặc nhiều cửa hàng.
- **Tác nhân:** Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Quản trị viên đăng nhập.
- **Dữ liệu đầu vào:** Danh tính, vai trò, cửa hàng, trạng thái.
- **Luồng chính:** Tạo tài khoản cá nhân → phân vai trò/cửa hàng → kích hoạt.
- **Luồng ngoại lệ:** Trùng định danh; xóa tài khoản đã có lịch sử; phân công cửa hàng đang khóa.
- **Kết quả đầu ra:** Tài khoản và phạm vi dữ liệu.
- **Quy tắc nghiệp vụ:** Không dùng chung tài khoản; dữ liệu có lịch sử chỉ khóa.
- **Tiêu chí chấp nhận:** Quản lý chỉ truy cập cửa hàng được giao; mọi thay đổi quyền ghi nhật ký kiểm toán.
- **Trường hợp kiểm thử quan trọng:** Một/nhiều cửa hàng; thu hồi quyền; phiên đăng nhập hiện tại.
- **Phụ thuộc:** NFR-SECURITY-001.
- **Giai đoạn:** MVP.

### FR-ADMIN-002 — Phân quyền và bảo vệ dữ liệu

- **Mô tả:** Thực thi Ma trận phân quyền theo vai trò tại Mục 9 trên cả giao diện và API.
- **Tác nhân:** Quản trị viên tổng, Quản lý cửa hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Đăng nhập hợp lệ.
- **Dữ liệu đầu vào:** Yêu cầu truy cập.
- **Luồng chính:** Xác thực → kiểm tra vai trò + cửa hàng → cho phép/từ chối → ghi nhật ký kiểm toán nếu nhạy cảm.
- **Luồng ngoại lệ:** Hết phiên; vai trò thay đổi; truy cập chéo cửa hàng.
- **Kết quả đầu ra:** Dữ liệu đúng phạm vi hoặc lỗi không tiết lộ dữ liệu.
- **Quy tắc nghiệp vụ:** Quản trị viên tổng toàn hệ thống; Quản lý cửa hàng theo phân công.
- **Tiêu chí chấp nhận:** Không thể vượt quyền bằng URL/API; truy cập/xuất dữ liệu cá nhân (PII) được ghi nhật ký kiểm toán.
- **Trường hợp kiểm thử quan trọng:** Truy cập trái phép theo mã đối tượng (IDOR); đổi mã cửa hàng; tài khoản bị khóa; nhiều cửa hàng.
- **Phụ thuộc:** FR-ADMIN-001.
- **Giai đoạn:** MVP.

### FR-ADMIN-003 — CMS cơ bản

- **Mô tả:** Quản lý banner, giới thiệu, chính sách, liên hệ và cam kết chất lượng với bản nháp/xem trước/xuất bản.
- **Tác nhân:** Quản trị viên tổng; Quản lý cửa hàng đối với nội dung riêng của cửa hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Có quyền nội dung.
- **Dữ liệu đầu vào:** Nội dung, ảnh, tiêu đề SEO, mô tả SEO, đường dẫn tĩnh (slug), ảnh chia sẻ mạng xã hội, URL chuẩn (canonical), cấu hình lập chỉ mục (index/noindex).
- **Luồng chính:** Tạo bản nháp → xem trước → xuất bản thủ công.
- **Luồng ngoại lệ:** Đường dẫn tĩnh trùng; thiếu dữ liệu; Quản lý sửa nội dung chung.
- **Kết quả đầu ra:** Trang công khai có phiên bản xuất bản.
- **Quy tắc nghiệp vụ:** Không hẹn lịch xuất bản; nội dung chung chỉ Quản trị viên tổng chỉnh sửa.
- **Tiêu chí chấp nhận:** Bản nháp không công khai; xem trước truy cập có kiểm soát; thay đường dẫn tĩnh tạo chuyển hướng 301.
- **Trường hợp kiểm thử quan trọng:** Quyền quản lý; xuất bản/gỡ xuất bản; đường dẫn tĩnh cũ.
- **Phụ thuộc:** FR-PRODUCT-004.
- **Giai đoạn:** MVP.

### FR-ADMIN-004 — Nhật ký kiểm toán (Audit log)

- **Mô tả:** Ghi và tra cứu nhật ký bảo mật/nghiệp vụ trong thời hạn lưu trữ được phê duyệt.
- **Tác nhân:** Quản trị viên tổng; hệ thống ghi tự động.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Có sự kiện cần ghi.
- **Dữ liệu đầu vào:** Tác nhân, thời gian, hành động, đối tượng, dữ liệu trước/sau, IP/ngữ cảnh, lý do.
- **Luồng chính:** Sự kiện phát sinh → ghi bất biến → Quản trị viên lọc/tra cứu.
- **Luồng ngoại lệ:** Ghi nhật ký lỗi; dữ liệu nhạy cảm không được ghi dạng thô.
- **Kết quả đầu ra:** Nhật ký kiểm toán đầy đủ.
- **Quy tắc nghiệp vụ:** Bao gồm đăng nhập, tài khoản/quyền, sản phẩm/giá, yêu cầu của Quản lý bị từ chối vì chứa giá, kho, khách hàng có tài khoản tự hủy, tác nhân nội bộ xem/xử lý đơn không đăng nhập, đơn hàng/giao hàng, phản hồi/truy vấn nhà cung cấp, thanh toán/hoàn tiền, cấu hình, xem/xuất dữ liệu cá nhân (PII).
- **Tiêu chí chấp nhận:** Người dùng không sửa/xóa được nhật ký; tìm theo tác nhân/thời gian/đối tượng; sự kiện hủy ghi kết quả thành công/thất bại nhưng không lộ số điện thoại thô; MoMo ghi mã giao dịch và kết quả xác minh nhưng không ghi khóa bí mật/chữ ký thô; thời hạn lưu trữ được kiểm thử theo OQ-013.
- **Trường hợp kiểm thử quan trọng:** Giá cũ/mới; yêu cầu Quản lý chèn giá; đăng nhập sai; khách hàng có tài khoản hủy/thua tranh chấp đồng thời; tác nhân nội bộ xem/hủy đơn không đăng nhập; phản hồi nhà cung cấp lặp/đến trễ/sai chữ ký; xuất danh sách khách hàng; sửa lùi trạng thái.
- **Phụ thuộc:** NFR-SECURITY-001, OQ-013.
- **Giai đoạn:** MVP.

## 8.9. Báo cáo

### FR-REPORT-001 — Bảng điều khiển và báo cáo kinh doanh

- **Mô tả:** Báo cáo doanh thu, số đơn, giá trị đơn trung bình (AOV), bán chạy, phương thức thanh toán, trạng thái xấu và hoàn tiền.
- **Tác nhân:** Quản trị viên tổng, Quản lý cửa hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Có dữ liệu; tác nhân có phạm vi truy cập.
- **Dữ liệu đầu vào:** Khoảng thời gian, cửa hàng, trạng thái, sản phẩm, phương thức.
- **Luồng chính:** Chọn bộ lọc → tính số liệu → hiển thị → xem chi tiết sâu.
- **Luồng ngoại lệ:** Không có dữ liệu; kỳ báo cáo quá lớn; dữ liệu đang cập nhật.
- **Kết quả đầu ra:** Doanh thu tiền hàng thuần, số đơn hàng hoàn thành, AOV, phí giao báo cáo riêng, SKU bán chạy, số liệu theo cửa hàng, trạng thái thanh toán/đơn hàng và hoàn tiền.
- **Quy tắc nghiệp vụ:** BR-016, BR-017; Quản lý xem riêng và tổng hợp các cửa hàng được giao. Khoản hoàn tiền thuộc kỳ theo ngày thực tế hoàn và không sửa ngược báo cáo ngày doanh thu gốc.
- **Tiêu chí chấp nhận:** Doanh thu tiền hàng thuần và AOV tính đúng BR-017; đơn hàng hoàn thành rồi hoàn toàn bộ vẫn nằm trong mẫu số AOV; hoàn tiền chỉ trừ doanh thu theo cấu phần tiền hàng; phí giao và khoản hoàn phí giao báo cáo riêng; tổng chi tiết sâu bằng tổng báo cáo.
- **Trường hợp kiểm thử quan trọng:** Đơn hoàn thành/hủy; hoàn tiền hàng/phí giao một phần; hoàn toàn bộ sau kỳ gốc; nhiều cửa hàng; múi giờ.
- **Phụ thuộc:** FR-ORDER-002, FR-PAYMENT-004.
- **Giai đoạn:** MVP.

### FR-REPORT-002 — Báo cáo tồn thành phẩm

- **Mô tả:** Báo cáo số dư tồn, tồn khả dụng, tồn thấp, hết hàng và lịch sử nhập/xuất/giữ/giải phóng/điều chỉnh thành phẩm theo SKU. Tuổi tồn, tồn lâu và chỉ báo gần đúng chu kỳ tồn không thuộc MVP.
- **Tác nhân:** Quản trị viên tổng, Quản lý cửa hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Có dữ liệu kho.
- **Dữ liệu đầu vào:** Cửa hàng, ngày, SKU và loại giao dịch.
- **Luồng chính:** Lọc → tính số dư/cảnh báo → hiển thị chi tiết giao dịch.
- **Luồng ngoại lệ:** Không có dữ liệu; SKU bị khóa.
- **Kết quả đầu ra:** Số dư, tồn khả dụng, tồn thấp/hết và lịch sử giao dịch tồn SKU.
- **Quy tắc nghiệp vụ:** Chỉ dữ liệu cửa hàng được phép; số liệu lấy từ sổ giao dịch tồn thành phẩm; không tính hoặc xuất tuổi tồn/tồn lâu/chỉ báo gần đúng trong MVP.
- **Tiêu chí chấp nhận:** Tổng báo cáo khớp số dư/tồn khả dụng, truy ngược được nhập/xuất/giữ/giải phóng/điều chỉnh và không có trường/chỉ báo tuổi tồn.
- **Trường hợp kiểm thử quan trọng:** Nhập/xuất/giữ/giải phóng/điều chỉnh; SKU khóa; cửa hàng khác; kiểm tra không có tuổi tồn/tồn lâu.
- **Phụ thuộc:** FR-INVENTORY-001 đến FR-INVENTORY-004.
- **Giai đoạn:** MVP.

### FR-REPORT-003 — Xuất báo cáo

- **Mô tả:** Xuất các báo cáo được phép sang định dạng XLSX và PDF.
- **Tác nhân:** Quản trị viên tổng, Quản lý cửa hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Báo cáo đã lọc; tác nhân có quyền.
- **Dữ liệu đầu vào:** Bộ lọc, định dạng tệp.
- **Luồng chính:** Yêu cầu xuất → tạo tệp → tải xuống → ghi nhật ký kiểm toán.
- **Luồng ngoại lệ:** Dữ liệu quá lớn; tạo tệp lỗi; hết quyền.
- **Kết quả đầu ra:** Tệp XLSX hoặc PDF phản ánh đúng bộ lọc.
- **Quy tắc nghiệp vụ:** Không xuất ngoài phạm vi dữ liệu; mọi lần xuất dữ liệu đều ghi nhật ký kiểm toán.
- **Tiêu chí chấp nhận:** Tổng và định dạng số/ngày đúng; tệp PDF không cắt cột thiết yếu; tệp XLSX mở được bình thường.
- **Trường hợp kiểm thử quan trọng:** Tiếng Việt Unicode; nhiều trang; không dữ liệu; quản lý nhiều cửa hàng.
- **Phụ thuộc:** FR-REPORT-001, FR-REPORT-002.
- **Giai đoạn:** MVP.

## 8.10. Phân tích dữ liệu và tích hợp tìm kiếm

Các yêu cầu chức năng trong mục này có ưu tiên **Nên có (Should)** và không phải điều kiện chặn các chức năng thương mại điện tử cốt lõi.

### FR-ANALYTICS-001 — Google Analytics 4

- **Mô tả:** Nếu triển khai trong MVP, ghi nhận tối thiểu các sự kiện `view_item`, `add_to_cart`, `begin_checkout`, `purchase`, `refund`.
- **Tác nhân:** Hệ thống, Bộ phận Tiếp thị.
- **Ưu tiên:** Nên có.
- **Điều kiện trước:** Quy tắc đồng ý/quyền riêng tư và danh sách tham số cho phép đã được phê duyệt; cấu hình đúng môi trường.
- **Dữ liệu đầu vào:** Sự kiện thương mại điện tử và các tham số không chứa dữ liệu cá nhân (PII) nằm trong danh sách cho phép.
- **Luồng chính:** Phát sinh sự kiện nghiệp vụ → kiểm tra sự đồng ý của người dùng → loại bỏ dữ liệu ngoài danh sách cho phép/PII → gửi đúng môi trường → đối chiếu bằng công cụ gỡ lỗi.
- **Luồng ngoại lệ:** Chưa có sự đồng ý; công cụ phân tích bị chặn; gửi lặp; cấu hình sai môi trường.
- **Quy tắc nghiệp vụ:** Không gửi họ tên, email, số điện thoại, địa chỉ, tọa độ chi tiết, mã đơn hàng công khai hoặc dữ liệu có thể trực tiếp nhận diện khách. Sự kiện `purchase` chỉ phát khi máy chủ xác nhận sự kiện nghiệp vụ hợp lệ; `refund` phản ánh khoản hoàn thực tế đã ghi nhận.
- **Tiêu chí chấp nhận:** Năm sự kiện tối thiểu xuất hiện đúng một lần theo định danh sự kiện trong kiểm thử; không sự kiện/dữ liệu truyền tải nào chứa PII; không gửi khi quy tắc đồng ý không cho phép; lỗi công cụ phân tích không chặn đặt hàng/thanh toán/đơn hàng.
- **Phụ thuộc:** NFR-PRIVACY-001, OQ-037.
- **Giai đoạn:** MVP (Nên có).

### FR-ANALYTICS-002 — Google Tag Manager

- **Mô tả:** Nếu dùng GTM trong MVP, quản lý thẻ theo dõi theo quyền xuất bản, danh sách cho phép và phân tách môi trường.
- **Tác nhân:** Quản trị viên được ủy quyền, Bộ phận Tiếp thị được ủy quyền.
- **Ưu tiên:** Nên có.
- **Điều kiện trước:** Chủ sở hữu vùng chứa (container), người có quyền xuất bản và danh sách thẻ/nhà cung cấp cho phép đã được phê duyệt.
- **Luồng chính:** Tạo thay đổi → rà soát/xem trước → kiểm tra quyền riêng tư/danh sách cho phép → tác nhân có quyền xuất bản đúng môi trường → lưu phiên bản/nhật ký của GTM.
- **Luồng ngoại lệ:** Thẻ/nhà cung cấp ngoài danh sách cho phép; tác nhân không có quyền; vùng chứa/môi trường sai; thẻ thu thập PII.
- **Quy tắc nghiệp vụ:** Tách biệt môi trường phát triển/tiền kiểm thử/chính thức; chỉ tác nhân được phê duyệt có quyền xuất bản; không dùng thẻ tùy chỉnh để vượt qua quy tắc đồng ý hoặc gửi PII.
- **Tiêu chí chấp nhận:** Tác nhân không có quyền không xuất bản được; thẻ ngoài danh sách cho phép bị chặn theo quy trình; môi trường chính thức không dùng nhầm vùng chứa thử nghiệm; kiểm thử dữ liệu truyền tải không có PII.
- **Phụ thuộc:** FR-ANALYTICS-001, NFR-PRIVACY-001, OQ-037.
- **Giai đoạn:** MVP (Nên có).

### FR-ANALYTICS-003 — Google Search Console

- **Mô tả:** Nếu triển khai trong MVP, xác minh tên miền và khai báo sơ đồ trang web (sitemap) phục vụ theo dõi khả năng lập chỉ mục.
- **Tác nhân:** Quản trị viên/Bộ phận Tiếp thị được ủy quyền.
- **Ưu tiên:** Nên có.
- **Điều kiện trước:** Có quyền xác minh tên miền và sơ đồ trang web môi trường chính thức hợp lệ.
- **Luồng chính:** Xác minh tên miền → gửi sơ đồ trang web chính thức → kiểm tra trạng thái đọc sơ đồ trang web và lỗi phạm vi lập chỉ mục.
- **Luồng ngoại lệ:** Xác minh thất bại; sơ đồ trang web không truy cập được hoặc sai môi trường.
- **Quy tắc nghiệp vụ:** Sơ đồ trang web chỉ chứa URL công khai đủ điều kiện lập chỉ mục; trang đặt hàng và trang kết quả đơn hàng giữ `noindex`.
- **Tiêu chí chấp nhận:** Tên miền được xác minh; sơ đồ trang web chính thức được chấp nhận và không chứa trang đặt hàng, trang kết quả đơn hàng hoặc URL riêng tư.
- **Phụ thuộc:** FR-ADMIN-003, NFR-SEO-001.
- **Giai đoạn:** MVP (Nên có).

# 9. Ma trận phân quyền theo vai trò

Ký hiệu: **G** = toàn hệ thống; **S** = cửa hàng được phân công; **Sở hữu** = đơn hàng thuộc tài khoản có `customer_account_id` khớp tài khoản; **—** = không có quyền.

| Chức năng | Khách hàng | Quản lý cửa hàng | Quản trị viên tổng |
|---|---:|---:|---:|
| Xem danh mục sản phẩm công khai | G | G | G |
| Tạo/sửa danh mục sản phẩm dùng chung | — | — | G |
| Quản lý danh mục/mùa vụ/SEO | — | — | G |
| Sửa giá bán | — | — | G |
| Bật/tắt trạng thái bán tại cửa hàng | — | S | G |
| Quản lý mã giảm giá phần trăm | — | — | G |
| Quản lý nội dung chung | — | — | G |
| Sửa liên hệ/giờ/nội dung riêng cửa hàng | — | S | G |
| Tạo đơn trực tuyến | Không đăng nhập hoặc có tài khoản | — | — |
| Xem lịch sử/chi tiết đơn hàng | Chỉ tài khoản: Sở hữu theo `customer_account_id`; khách không đăng nhập: — | S | G |
| Khách hàng có tài khoản tự hủy trước xác nhận | Sở hữu theo `customer_account_id` + phiên đăng nhập | — | — |
| Khách không đăng nhập hỏi trạng thái/thay đổi/hủy | Chỉ liên hệ hỗ trợ; không có quyền trên website | Quản trị nội bộ, S | Quản trị nội bộ, G |
| Đăng ký/đăng nhập tài khoản khách hàng | Sở hữu | — | — |
| Đổi mật khẩu bằng mật khẩu hiện tại | Sở hữu | — | — |
| Tự đổi số điện thoại đăng nhập | — | — | — |
| Đặt lại mật khẩu bởi quản trị viên | Yêu cầu hỗ trợ | — | G; bắt buộc ghi nhật ký kiểm toán |
| Chuyển vào/ra `DISABLED`, `UNDER_DISPUTE` | — | — | G; bắt buộc lý do và nhật ký kiểm toán |
| Mở khóa `TEMPORARILY_LOCKED` thủ công | — | — | G; bắt buộc lý do và nhật ký kiểm toán |
| Xác nhận/từ chối/hủy/tạm dừng đơn | — | S | G |
| Sửa lùi trạng thái | — | — | G, lý do bắt buộc |
| Cập nhật giao hàng | — | S | G |
| Tự xác nhận thanh toán qua cổng là `PAID` | — | — | — |
| Xem/đối soát thanh toán nhà cung cấp | — | S | G |
| Tạo yêu cầu Chờ hoàn | Kích hoạt gián tiếp khi tự hủy đơn đã thanh toán | S | G |
| Phê duyệt hoàn tiền | — | — | G |
| Nhập/xuất/kiểm kê tồn thành phẩm | — | S | G |
| Duyệt điều chỉnh trong ngưỡng | — | S | G |
| Duyệt vượt ngưỡng | — | — | G |
| Quản lý cửa hàng | — | S, trường được phép | G |
| Tạo/kích hoạt/đóng cửa hàng | — | — | G |
| Quản lý tài khoản/phân công | — | — | G |
| Xem báo cáo | — | S, riêng và tổng hợp | G |
| Xuất báo cáo | — | S | G |
| Xem nhật ký kiểm toán | — | — | G |
| Xem dữ liệu khách hàng | Sở hữu | S | G |
| Xóa dữ liệu chưa có giao dịch | — | — | G |

# 10. Quy trình nghiệp vụ và trạng thái

## 10.1. Quy trình đặt hàng chính

```mermaid
flowchart TD
    A[Khách xem sản phẩm] --> B[Giỏ hàng]
    B --> C[Nhập họ tên, điện thoại, địa chỉ]
    C --> D[Google Maps xác định tọa độ và quãng đường]
    D --> X{Trong vùng và khoảng cách cho phép?}
    X -->|Không| Y[Chặn tạo đơn và thanh toán]
    X -->|Có| E[Áp dụng tối đa một mã và tính phí/tổng tiền]
    E --> F[Kiểm tra tồn và lượt mã lần cuối]
    F --> G[Tạo đơn, giữ tồn và giữ lượt mã]
    G --> H{Chọn MoMo hoặc cổng thanh toán VietQR}
    H --> I[Tạo lần thanh toán INITIATED trước thời hạn thanh toán đơn hàng]
    I -->|Nhà cung cấp chấp nhận yêu cầu| J[PENDING đến kết quả cuối hoặc hết hạn nhà cung cấp]
    I -->|Kết quả khởi tạo không rõ| U[Truy vấn lần thanh toán hiện tại trước khi thử lại]
    U --> J
    J -->|Phản hồi hoặc truy vấn đã xác thực: PAID| K[PAID, đơn hàng vẫn chờ cửa hàng xác nhận]
    J -->|Nhà cung cấp xác nhận thất bại cuối| V[FAILED; có thể tạo lần thanh toán mới nếu đơn còn hạn]
    J -->|Nhà cung cấp xác nhận hết hạn| W[EXPIRED; có thể tạo lần thanh toán mới nếu đơn còn hạn]
    G -->|Quá hạn thanh toán đơn và không có lần thanh toán hợp lệ đang xử lý| L[Đơn hàng EXPIRED, hoàn giữ tồn và lượt mã]
    J -->|PAID sau khi đơn CANCELLED hoặc EXPIRED| Z[Giữ nguyên đơn hàng và tạo nghĩa vụ hoàn tiền PENDING_REFUND]
    K --> M[Cửa hàng xác nhận và trừ tồn]
    M --> N[Chuẩn bị hàng]
    N --> O[Sẵn sàng giao]
    O --> P[Đặt Xanh SM thủ công]
    P --> Q[Đang giao]
    Q -->|Thành công| R[Hoàn thành và ghi nhận doanh thu]
    Q -->|Thất bại| S[Quản lý chọn giao lại, hoàn hàng hoặc hủy]
```

## 10.2. Trạng thái đơn hàng

| Trạng thái | Ý nghĩa | Có thể chuyển tới |
|---|---|---|
| Chờ xác nhận | Trạng thái nội bộ của đơn hàng đã tạo nhưng cửa hàng chưa xác nhận; thanh toán có vòng đời độc lập và nhãn hiển thị cho khách phụ thuộc lần thanh toán theo bảng bên dưới | Đã xác nhận, Đã từ chối, Đã hủy, Đã hết hạn |
| Đã xác nhận | Đã thanh toán và cửa hàng nhận đơn | Đang chuẩn bị, Tạm dừng, Đã hủy |
| Đang chuẩn bị hàng | Đang xử lý/đóng gói đơn | Sẵn sàng giao, Tạm dừng, Đã hủy |
| Sẵn sàng giao | Hàng sẵn sàng bàn giao | Tạm dừng, Đã hủy, Hoàn thành thông qua giao thành công |
| Tạm dừng | Xử lý ngoại lệ vận hành sau xác nhận; không dùng cho tải lên/xác minh ảnh hoặc phục hồi đơn hết hạn do thanh toán đến sau | Trạng thái trước hoặc trạng thái kết thúc theo quyết định hợp lệ |
| Hoàn thành | Giao thành công, ghi nhận doanh thu | Không chuyển trong luồng thường |
| Đã từ chối | Cửa hàng không nhận đơn | Không chuyển trong luồng thường |
| Đã hủy | Khách/cửa hàng/hệ thống hủy | Không chuyển trong luồng thường |
| Đã hết hạn | Quá `order_payment_deadline` mà đơn chưa có lần thanh toán chính `PAID` và không còn lần thanh toán hợp lệ được phép tiếp tục | Không phục hồi trong MVP; thanh toán xác minh `PAID` về sau tạo `PENDING_REFUND`, khách phải tạo đơn mới |

```mermaid
stateDiagram-v2
    [*] --> ChoXacNhan
    ChoXacNhan --> DaXacNhan: Đã thanh toán + cửa hàng xác nhận
    ChoXacNhan --> DaTuChoi: Cửa hàng từ chối
    ChoXacNhan --> DaHuy: Khách hủy có kiểm tra giao dịch / nội bộ hủy
    ChoXacNhan --> HetHan: Quá order_payment_deadline theo BR-048/049
    DaXacNhan --> DangChuanBi
    DaXacNhan --> TamDung
    DangChuanBi --> SanSangGiao
    DangChuanBi --> TamDung
    SanSangGiao --> TamDung
    TamDung --> DaXacNhan: Tiếp tục về trạng thái trước
    TamDung --> DangChuanBi: Tiếp tục về trạng thái trước
    TamDung --> SanSangGiao: Tiếp tục về trạng thái trước
    TamDung --> DaHuy: Hết hạn ngoại lệ sau xác nhận
    DaXacNhan --> DaHuy
    DangChuanBi --> DaHuy
    SanSangGiao --> DaHuy
    SanSangGiao --> HoanThanh: Giao thành công
    HoanThanh --> [*]
    DaTuChoi --> [*]
    DaHuy --> [*]
    HetHan --> [*]
```

### 10.2.1. Nhãn hiển thị cho khách khi đơn đang Chờ xác nhận

| Trạng thái thanh toán | Nhãn bắt buộc hiển thị cho khách | Ý nghĩa |
|---|---|---|
| Chưa có lần thanh toán hoặc `INITIATED` | Chờ thanh toán | Yêu cầu thanh toán đang được tạo hoặc khách chưa có lần thanh toán `PENDING`; không được diễn đạt là cửa hàng đang duyệt đơn |
| `PENDING` | Đang xử lý thanh toán | Hệ thống đang chờ tín hiệu phản hồi hoặc truy vấn kết quả từ nhà cung cấp |
| Lần thanh toán chính `PAID` | Đã thanh toán – chờ cửa hàng xác nhận | Tiền đã được máy chủ xác minh và cửa hàng chưa xác nhận nhận đơn |
| Lần thanh toán mới nhất `FAILED`/`EXPIRED`, đơn còn hạn | Thanh toán chưa thành công – vui lòng thử lại | Lần thử đã kết thúc; lần thử mới phải tạo lần thanh toán mới |

Không hiển thị riêng nhãn `Chờ xác nhận` cho khách. Bảng nhãn trên áp dụng cho lịch sử đơn hàng thuộc tài khoản và trang kết quả khách không đăng nhập trong phiên vừa tạo. Khách hàng có tài khoản chỉ có thể hủy đơn hàng thuộc quyền sở hữu theo `customer_account_id`; khách không đăng nhập không có quyền đọc lại đơn hàng hoặc nút tự hủy trên website và được hướng dẫn liên hệ cửa hàng. Khi thực hiện hủy, máy chủ phải khóa/kiểm tra lại đơn hàng trong giao dịch cơ sở dữ liệu: giao dịch hủy chỉ thắng khi cửa hàng chưa xác nhận. Đơn hàng hủy giải phóng tồn theo BR-040; lần thanh toán được xác minh `PAID` trước hoặc sau đó tạo đúng một `PENDING_REFUND`. URL chuyển hướng sau thanh toán chỉ phục vụ điều hướng trải nghiệm người dùng và giao diện phải đọc trạng thái từ máy chủ.

Trang kết quả cho khách không đăng nhập chỉ tồn tại trong ngữ cảnh phiên tạo đơn hàng hiện tại theo BR-058. Sau khi rời đi hoặc hết ngữ cảnh này, website không cung cấp đường dẫn/API để khôi phục dữ liệu đơn hàng bằng mã đơn, số điện thoại hoặc email; khách không đăng nhập phải liên hệ cửa hàng.

## 10.3. Trạng thái thanh toán

Mỗi lần thanh toán có vòng đời riêng. Một đơn hàng có thể có nhiều lần thanh toán nhưng tối đa một lần thanh toán chính dùng để thanh toán đơn hàng.

| Mã trạng thái | Điều kiện vào | Tác nhân chuyển |
|---|---|---|
| `INITIATED` | Hệ thống đã tạo lần thanh toán, ID nội bộ và khóa chống trùng lặp; yêu cầu khởi tạo đang gửi hoặc kết quả chưa chắc chắn | Hệ thống |
| `PENDING` | Nhà cung cấp đã chấp nhận yêu cầu và chưa trả kết quả cuối | Hệ thống sau khởi tạo/phản hồi/truy vấn đã xác thực |
| `PAID` | Máy chủ xác minh ngữ cảnh nhà cung cấp/đơn vị bán, mã tham chiếu thanh toán/đơn hàng, số tiền, loại tiền tệ, thông tin xác thực và trạng thái thành công | Chỉ Hệ thống qua phản hồi/truy vấn nhà cung cấp |
| `FAILED` | Nhà cung cấp xác nhận thất bại cuối; thiếu phản hồi, quá thời gian chờ hoặc lỗi 5xx không đủ điều kiện | Hệ thống qua phản hồi/truy vấn nhà cung cấp |
| `EXPIRED` | Nhà cung cấp xác nhận lần thanh toán hết hiệu lực và truy vấn không cho thấy thành công; hoặc theo quy tắc ánh xạ hết hạn đã được hồ sơ nhà cung cấp phê duyệt | Hệ thống |

`PENDING_VERIFICATION` và mọi chuyển đổi dựa trên ảnh biên lai **đã được thay thế** và loại khỏi luồng cổng thanh toán trong phiên bản 1.3.

```mermaid
stateDiagram-v2
    [*] --> INITIATED
    INITIATED --> PENDING: Nhà cung cấp chấp nhận khởi tạo
    INITIATED --> FAILED: Nhà cung cấp từ chối chắc chắn
    INITIATED --> INITIATED: Khởi tạo không rõ, truy vấn cùng lần thanh toán
    PENDING --> PAID: Phản hồi/truy vấn xác thực thành công
    PENDING --> FAILED: Nhà cung cấp xác nhận thất bại cuối
    PENDING --> EXPIRED: Nhà cung cấp xác nhận hết hạn
    FAILED --> [*]
    EXPIRED --> [*]
```

Các mốc thời gian tối thiểu phải lưu tách biệt: `order_payment_deadline`, `attempt.created_at`, `provider_attempt_expires_at`, `provider_effective_paid_at`, `callback_received_at`, `last_queried_at` và các lần chuyển đổi trạng thái. Lần thanh toán tạo trước hạn đơn hàng được xử lý tới hạn của nhà cung cấp. Phản hồi/truy vấn `PAID` sau khi đơn `CANCELLED` hoặc `EXPIRED` vẫn ghi nhận tiền và tạo nghĩa vụ hoàn tiền; đơn hàng không phục hồi. Nếu nhiều lần thanh toán đạt `PAID`, lần đầu tiên được chọn nguyên tử làm lần thanh toán chính, các lần dư tạo nghĩa vụ hoàn tiền riêng. Lần thanh toán `FAILED`/`EXPIRED` không được mở lại; lần thử mới phải là lần thanh toán mới.

### 10.3.1. Trạng thái nghĩa vụ hoàn tiền

Nghĩa vụ hoàn tiền là đối tượng độc lập; lần thanh toán nguồn vẫn ở `PAID` trong suốt quá trình hoàn. Mỗi nghĩa vụ lưu riêng hoàn tiền hàng, hoàn phí giao, tổng phải hoàn, số đã hoàn và số còn lại.

| Mã trạng thái | Điều kiện vào | Tác nhân chuyển |
|---|---|---|
| `PENDING_REFUND` | Nghĩa vụ hoàn đã được tạo không trùng lặp từ một sự kiện nghiệp vụ hợp lệ | Hệ thống/Quản lý/Quản trị viên tạo theo quyền |
| `PARTIALLY_REFUNDED` | Quản trị viên ghi nhận một hoặc nhiều khoản hoàn nhưng tổng đã hoàn nhỏ hơn số phải hoàn | Quản trị viên tổng |
| `REFUNDED` | Tổng đã hoàn bằng số phải hoàn của nghĩa vụ | Quản trị viên tổng |

```mermaid
stateDiagram-v2
    [*] --> PENDING_REFUND
    PENDING_REFUND --> PARTIALLY_REFUNDED: Ghi nhận hoàn một phần
    PENDING_REFUND --> REFUNDED: Ghi nhận hoàn đủ
    PARTIALLY_REFUNDED --> PARTIALLY_REFUNDED: Ghi nhận thêm nhưng chưa đủ
    PARTIALLY_REFUNDED --> REFUNDED: Hoàn đủ phần còn lại
    REFUNDED --> [*]
```

Thanh toán sau khi hủy/hết hạn và mỗi lần thanh toán thành công dư phải tạo đúng một nghĩa vụ theo khóa nghiệp vụ duy nhất. Nhiều nghĩa vụ có thể tham chiếu cùng lần thanh toán `PAID`, nhưng tổng đã hoàn không vượt khoản thu có thể hoàn; mọi lần ghi nhận hoàn lưu mã tham chiếu, ngày thực tế hoàn và nhật ký kiểm toán. Mỗi lần hoàn cập nhật nguyên tử: `số còn lại = tổng phải hoàn − số đã hoàn`; nếu số còn lại > 0 sau khi đã hoàn thì chuyển `PARTIALLY_REFUNDED`, nếu bằng 0 thì chuyển `REFUNDED`.

## 10.4. Trạng thái giao hàng

| Trạng thái | Ý nghĩa |
|---|---|
| Chưa tạo chuyến | Chưa đặt Xanh SM |
| Chờ tài xế nhận hàng | Đã đặt chuyến, chờ nhận |
| Đang giao | Hàng đã bàn giao tài xế |
| Đã giao thành công | Kích hoạt tự hoàn thành đơn |
| Giao thất bại | Quản lý chọn giao lại/hoàn hàng/hủy |
| Đã hủy chuyến | Chuyến bị hủy |
| Đã hoàn hàng về cửa hàng | Hàng trở lại và phải kiểm tra chất lượng |

```mermaid
stateDiagram-v2
    [*] --> ChuaTaoChuyen
    ChuaTaoChuyen --> ChoTaiXe
    ChoTaiXe --> DangGiao
    ChoTaiXe --> HuyChuyen
    DangGiao --> GiaoThanhCong
    DangGiao --> GiaoThatBai
    GiaoThatBai --> ChoTaiXe: Đặt giao lại
    GiaoThatBai --> HoanVeCuaHang
    GiaoThatBai --> HuyChuyen
    GiaoThanhCong --> [*]
    HoanVeCuaHang --> [*]
```

## 10.5. Trạng thái tài khoản khách hàng

| Trạng thái | Ý nghĩa | Tác động phiên đăng nhập |
|---|---|---|
| `ACTIVE` | Tài khoản được phép đăng nhập và dùng chức năng tài khoản | Phiên hợp lệ tiếp tục theo chính sách |
| `TEMPORARILY_LOCKED` | Tạm chặn đăng nhập mới do đăng nhập thất bại/chính sách | Không thu hồi phiên hiện hữu chỉ vì đăng nhập thất bại |
| `DISABLED` | Tài khoản bị vô hiệu hóa | Thu hồi toàn bộ phiên khi hoàn tất giao dịch |
| `UNDER_DISPUTE` | Tài khoản đang được kiểm soát do tranh chấp | Thu hồi toàn bộ phiên khi hoàn tất giao dịch |

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: Tạo tài khoản theo chính sách đã duyệt
    ACTIVE --> TEMPORARILY_LOCKED: Chính sách khóa khi đăng nhập sai
    TEMPORARILY_LOCKED --> ACTIVE: Hết khóa/được mở hợp lệ
    ACTIVE --> DISABLED: Quản trị viên + lý do/nhật ký kiểm toán
    TEMPORARILY_LOCKED --> DISABLED: Quản trị viên + lý do/nhật ký kiểm toán
    ACTIVE --> UNDER_DISPUTE: Quản trị viên + xác minh/lý do/nhật ký kiểm toán
    TEMPORARILY_LOCKED --> UNDER_DISPUTE: Quản trị viên + xác minh/lý do/nhật ký kiểm toán
    UNDER_DISPUTE --> ACTIVE: Quản trị viên giải quyết tranh chấp
    UNDER_DISPUTE --> DISABLED: Quản trị viên + lý do/nhật ký kiểm toán
    DISABLED --> ACTIVE: Quản trị viên kích hoạt rõ ràng
```

Đặt lại mật khẩu bởi quản trị viên không phải là chuyển đổi trạng thái tài khoản. Hệ thống có thể áp dụng/tự mở `TEMPORARILY_LOCKED`; Quản trị viên có thể mở khóa thủ công kèm lý do. Chỉ Quản trị viên tổng được chuyển vào/ra `DISABLED` và `UNDER_DISPUTE`; Khách hàng/Quản lý cửa hàng không có quyền. Mọi chuyển đổi và thu hồi phiên đăng nhập logic phải ghi nhật ký kiểm toán; yêu cầu sau khi hoàn tất giao dịch bảo mật phải kiểm tra trạng thái và phiên bản bảo mật mới.

## 10.6. Trạng thái danh mục sản phẩm và SKU theo cửa hàng

- Danh mục sản phẩm dùng chung có đúng ba trạng thái `DRAFT`, `PUBLISHED`, `DISCONTINUED`; chỉ cho phép `DRAFT → PUBLISHED`, `PUBLISHED → DRAFT`, `PUBLISHED → DISCONTINUED`, `DRAFT → DISCONTINUED`. `DISCONTINUED` là trạng thái kết thúc; muốn bán lại phải tạo bản ghi mới hoặc nhân bản có liên kết lịch sử. Mọi chuyển đổi đều ghi nhật ký kiểm toán.
- SKU theo cửa hàng: bật bán hoặc tắt bán độc lập theo cửa hàng; trạng thái vận hành/tồn khả dụng có thể làm SKU “Tạm hết hàng” tại một cửa hàng mà không đổi danh mục sản phẩm dùng chung hoặc ảnh hưởng cửa hàng khác.
- Gian hàng trực tuyến chỉ hiển thị/mở bán khi danh mục dùng chung ở `PUBLISHED`, SKU theo cửa hàng đang bật bán và SKU không bị tạm hết theo BR-009.

# 11. Quản lý kho

## 11.1. Mô hình tồn

- Chỉ quản lý thành phẩm theo số đơn vị SKU và cửa hàng.
- Giỏ/hộp quà: thành phẩm có tồn riêng; không tự trừ công thức thành phần khi bán.
- Các nhóm số dư tối thiểu: tồn vật lý, tồn đang giữ, tồn an toàn và tồn khả dụng.
- Không hỗ trợ điều chuyển liên cửa hàng trong MVP.
- Nguyên liệu, lô, hạn dùng, FEFO, đóng gói, bao bì, hao hụt và giá vốn là **Quyết định: Giai đoạn sau**.

## 11.2. Sổ giao dịch kho

Mọi thay đổi số dư phải phát sinh từ chứng từ/giao dịch: nhập tăng, xuất giảm, giữ tồn, giải phóng giữ, bán, kiểm kê hoặc điều chỉnh. Không cho sửa trực tiếp số dư.

## 11.3. Ngoài phạm vi kho MVP

Không tính hoặc báo cáo giá vốn trong MVP. Không có phiếu đóng gói, truy xuất lô, FEFO, hạn dùng, tồn nguyên liệu, bao bì hoặc hao hụt.

# 12. Quản lý chuỗi cửa hàng

- MVP có một cửa hàng nhưng mọi đơn hàng, kho, giá, trạng thái bán, người dùng, báo cáo, vùng và phí giao phải gắn phạm vi cửa hàng.
- Danh mục sản phẩm, ảnh, mô tả, danh mục và mùa vụ dùng chung toàn hệ thống.
- Giá, tồn, tồn an toàn, trạng thái bán và cấu hình giao hàng riêng cho từng cửa hàng.
- Cửa hàng mới không tự nhận giá; Quản trị viên tổng phải cấu hình và bật từng SKU.
- Quản lý cửa hàng có thể phụ trách nhiều cửa hàng và xem báo cáo riêng/tổng hợp trong phạm vi được giao.
- Tách đơn nhiều cửa hàng, tự phân đơn và điều chuyển kho thuộc Giai đoạn sau.

# 13. Quản trị nội dung và SEO

## 13.1. Trang chủ

Bao gồm banner, danh mục nổi bật, sản phẩm bán chạy, trái cây theo mùa, trái cây văn phòng, quà tặng, cam kết chất lượng, chính sách giao hàng, thông tin cửa hàng/liên hệ, nút gọi và Zalo. Không có đánh giá khách hàng trong MVP.

## 13.2. Nội dung CMS

Banner, giới thiệu, giao hàng, thanh toán, đổi trả/khiếu nại, bảo mật, cửa hàng/liên hệ và cam kết chất lượng. Có bản nháp, xem trước và xuất bản thủ công; không hẹn lịch xuất bản.

## 13.3. SEO kỹ thuật

- Sơ đồ trang web XML (Sitemap XML) và tệp `robots.txt`.
- URL chuẩn (Canonical URL) và chuyển hướng 301 khi đổi đường dẫn tĩnh (slug).
- Dữ liệu có cấu trúc (Structured data) cho Sản phẩm, Đường dẫn điều hướng (Breadcrumb) và Tổ chức/Doanh nghiệp địa phương.
- Chặn lập chỉ mục (`noindex`) đối với giỏ hàng, đặt hàng, trang kết quả khách không đăng nhập và trang quản trị.
- Tiêu đề SEO, mô tả thẻ meta, đường dẫn tĩnh (slug), ảnh chia sẻ mạng xã hội, URL chuẩn và cấu hình lập chỉ mục (`index`/`noindex`).
- URL thân thiện, duy nhất.

# 14. Tích hợp bên ngoài

| Hệ thống | Phạm vi MVP | Ngoài phạm vi/ghi chú |
|---|---|---|
| MoMo | Khởi tạo thanh toán, phản hồi tự động có xác minh và truy vấn trạng thái giao dịch | Hoàn tiền thực hiện thủ công ngoài hệ thống |
| Cổng thanh toán VietQR | Tạo yêu cầu thanh toán/mã QR riêng cho từng lần thanh toán, webhook/IPN được xác thực và API truy vấn theo mã tham chiếu | Chọn payOS hoặc SePay sau thử nghiệm sandbox và ký hợp đồng theo OQ-022 đến OQ-026; không chấp nhận dịch vụ chỉ sinh ảnh QR |
| Google Maps | Gợi ý/chuẩn hóa địa chỉ, tọa độ và quãng đường | Phải có thông tin xác thực riêng cho từng môi trường |
| Xanh SM | Cửa hàng đặt chuyến thủ công | Không tích hợp API |
| Zalo | Nút mở trò chuyện và trao đổi thủ công | Không tích hợp ZNS |
| Hệ thống hóa đơn | Phát hành ngoài website, nhập số/trạng thái vào hệ thống | Không tích hợp trực tiếp |
| Google Analytics 4 | **Nên có**; năm sự kiện thương mại điện tử tối thiểu theo FR-ANALYTICS-001 | Không gửi PII; phụ thuộc quy tắc đồng ý/quyền riêng tư OQ-037; không chặn luồng thương mại |
| Google Tag Manager | **Nên có**; quản trị thẻ theo dõi theo FR-ANALYTICS-002 | Quyền xuất bản, danh sách cho phép và tách môi trường; phụ thuộc OQ-037 |
| Google Search Console | **Nên có**; xác minh tên miền và sơ đồ trang web theo FR-ANALYTICS-003 | Không chặn luồng thương mại; sơ đồ trang web không chứa URL riêng tư/không lập chỉ mục |

# 15. Báo cáo

1. Doanh thu và số đơn theo thời gian.
2. Giá trị đơn trung bình (AOV).
3. Sản phẩm/SKU bán chạy.
4. Tuổi tồn/tồn lâu/chỉ báo chu kỳ tồn — **Giai đoạn sau**, không thuộc MVP; chỉ xem xét khi có lớp tồn kho hoặc quy tắc phân bổ nhập–xuất đủ tin cậy.
5. Tồn thấp và hết hàng.
6. Lịch sử kiểm kê và điều chỉnh tồn.
7. Doanh thu theo cửa hàng.
8. Phương thức/trạng thái thanh toán.
9. Đơn hủy, hết hạn, từ chối và giao thất bại.
10. Hoàn tiền.
11. Xuất XLSX và PDF.

Báo cáo hiệu quả khuyến mãi và khách quay lại là **Câu hỏi mở**, chưa phải yêu cầu MVP. Trang quản trị mã vẫn phải hiển thị số lượt giữ, đã dùng và còn lại để vận hành FR-PROMOTION-001.

# 16. Yêu cầu phi chức năng

### NFR-PERFORMANCE-001 — Thời gian phản hồi

- **Tên:** Mục tiêu hiệu năng cần được phê duyệt.
- **Mô tả:** Các phân vị/ngưỡng cho tải trang, API, giỏ hàng và tạo đơn hàng chưa được Chủ sở hữu sản phẩm phê duyệt. Các con số p95 tải trang 3 giây, API 2 giây, giỏ hàng 2 giây và tạo đơn 3 giây chỉ là Đề xuất, không phải tiêu chí nghiệm thu hiện hành.
- **Tác nhân:** Mọi người dùng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** OQ-014, OQ-032 đến OQ-034 đã đóng và có hồ sơ kiểm thử được phê duyệt.
- **Luồng chính:** Chạy tải đại diện theo hồ sơ kiểm thử → đo phía máy khách/máy chủ theo điểm đo đã chốt → báo cáo phân vị, thông lượng và tỷ lệ lỗi.
- **Luồng ngoại lệ:** Dịch vụ bên ngoài được giả lập hoặc đo tách theo hồ sơ kiểm thử, không che giấu lỗi nội bộ.
- **Quy tắc:** Hồ sơ kiểm thử phải chốt thiết bị/hệ điều hành/trình duyệt, băng thông-độ trễ-tỷ lệ mất gói mạng, trạng thái bộ nhớ đệm, tập dữ liệu, tổ hợp hành trình người dùng, lượng truy cập đồng thời, giai đoạn tăng tải, thời lượng duy trì tải ổn định, dịch vụ nhà cung cấp giả lập/thật, điểm đo và ngưỡng lỗi; không dùng giá trị trung bình thay phân vị.
- **Tiêu chí chấp nhận:** Chỉ nghiệm thu theo ngưỡng và hồ sơ được Chủ sở hữu sản phẩm phê duyệt tại OQ-032 đến OQ-034; trước khi đóng Câu hỏi mở, không dùng các Đề xuất làm điều kiện đạt/không đạt.
- **Phụ thuộc:** NFR-SCALABILITY-001, OQ-014, OQ-032 đến OQ-034.
- **Giai đoạn:** MVP.

### NFR-PERFORMANCE-002 — Tối ưu ảnh

- **Tên:** Ảnh tương thích đa màn hình (responsive).
- **Mô tả:** Sinh định dạng WebP/AVIF và nhiều kích thước, áp dụng tải trễ (lazy-load) phù hợp, giữ bản gốc.
- **Tác nhân:** Khách hàng, Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Ảnh hợp lệ.
- **Luồng chính:** Tải ảnh lên → xử lý → phân phối biến thể phù hợp.
- **Luồng ngoại lệ:** Lỗi xử lý phải thông báo và không xuất bản ảnh hỏng.
- **Quy tắc:** Tối đa 10 ảnh/sản phẩm, 10 MB/tệp.
- **Tiêu chí chấp nhận:** Trình duyệt nhận đúng định dạng/kích thước hỗ trợ; phương án dự phòng hoạt động.
- **Phụ thuộc:** FR-PRODUCT-004.
- **Giai đoạn:** MVP.

### NFR-SECURITY-001 — Xác thực và phiên đăng nhập nội bộ

- **Tên:** Bảo mật đăng nhập.
- **Mô tả:** Riêng tài khoản nội bộ Quản trị viên tổng/Quản lý cửa hàng: mật khẩu ≥ 12 ký tự gồm chữ hoa, chữ thường, chữ số, ký tự đặc biệt; khóa 15 phút sau 5 lần sai; hết phiên sau 30 phút không hoạt động; không lưu mật khẩu ở dạng đọc lại được. Chính sách tài khoản khách hàng tách riêng tại BR-065 và NFR-SECURITY-007.
- **Tác nhân:** Quản trị viên tổng, Quản lý cửa hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Có tài khoản.
- **Luồng chính:** Xác thực → cấp phiên đăng nhập → gia hạn hợp lệ → hết hạn/đăng xuất.
- **Luồng ngoại lệ:** Sai mật khẩu, bị khóa, tài khoản ngừng hoạt động.
- **Quy tắc:** Quản trị viên được buộc đăng xuất/đặt lại mật khẩu Quản lý; không áp dụng xác thực đa yếu tố (MFA) trong MVP.
- **Tiêu chí chấp nhận:** Đạt toàn bộ kiểm thử chính sách và vô hiệu hóa phiên đăng nhập.
- **Phụ thuộc:** FR-ADMIN-001.
- **Giai đoạn:** MVP.

### NFR-SECURITY-002 — Bảo vệ dữ liệu và tệp

- **Tên:** Dữ liệu khách hàng, thanh toán và tệp tải lên.
- **Mô tả:** Mã hóa khi truyền tải; kiểm tra quyền theo cửa hàng; áp dụng danh sách trường cho phép theo tác nhân; không lưu dữ liệu thẻ; kiểm tra loại/kích thước tệp; xác minh chữ ký/dữ liệu giao dịch bên ngoài; không ghi khóa bí mật vào nhật ký.
- **Tác nhân:** Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Dữ liệu đi vào/ra hệ thống.
- **Luồng chính:** Xác thực, kiểm tra hợp lệ, phân quyền, ghi nhật ký kiểm toán.
- **Luồng ngoại lệ:** Truy cập trái phép, gán hàng loạt trái phép (mass assignment), trường không được phép, tín hiệu phản hồi giả mạo hoặc tệp độc hại bị từ chối.
- **Quy tắc:** Dữ liệu cá nhân (PII) chỉ Quản trị viên tổng toàn hệ thống và Quản lý đúng cửa hàng được xem; GTM/công cụ phân tích không nhận PII; API của Quản lý từ chối toàn bộ yêu cầu sản phẩm nếu có trường giá; thanh toán qua cổng chỉ đổi trạng thái sau khi xác minh cơ chế xác thực và khớp nhà cung cấp/đơn vị bán/mã tham chiếu/số tiền/loại tiền tệ/trạng thái.
- **Tiêu chí chấp nhận:** Kiểm thử IDOR, tải tệp, chèn mã độc (injection), gán hàng loạt trái phép, chèn trường giá, giả mạo/phát lại phản hồi và rò rỉ dữ liệu không phát hiện lỗi mức nghiêm trọng cao.
- **Phụ thuộc:** FR-ADMIN-002.
- **Giai đoạn:** MVP.

### NFR-SECURITY-003 — Nhật ký kiểm toán

- **Tên:** Nhật ký bất biến.
- **Mô tả:** Ghi và lưu các sự kiện đã xác nhận, bao gồm khách hàng có tài khoản xem/hủy đơn, tác nhân nội bộ xem/xử lý đơn không đăng nhập, từ chối cập nhật giá, lần thanh toán, phản hồi tự động/IPN, truy vấn trạng thái, chọn lần thanh toán chính và hoàn tiền, trong thời hạn lưu trữ được phê duyệt.
- **Tác nhân:** Hệ thống, Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Sự kiện xảy ra.
- **Luồng chính:** Ghi và cho Quản trị viên tìm kiếm.
- **Luồng ngoại lệ:** Cơ chế cảnh báo khi không ghi được sự kiện quan trọng.
- **Quy tắc:** Không cho sửa/xóa bởi người dùng ứng dụng; thời hạn 24 tháng chỉ là **Đề xuất**.
- **Tiêu chí chấp nhận:** Truy vết đầy đủ tác nhân/thời điểm/dữ liệu trước/dữ liệu sau; kiểm thử thời hạn lưu trữ theo giá trị được đóng tại OQ-013.
- **Phụ thuộc:** FR-ADMIN-004, OQ-013.
- **Giai đoạn:** MVP.

### NFR-SECURITY-004 — Bảo vệ thao tác khách hàng có tài khoản tự hủy

- **Tên:** Xác thực quyền sở hữu, chống giả mạo và xử lý lặp khi khách hàng có tài khoản tự hủy.
- **Mô tả:** Bảo vệ API hủy đơn hàng thuộc tài khoản bằng phiên đăng nhập, quyền sở hữu `customer_account_id`, chống giả mạo yêu cầu liên trang (CSRF) hoặc cơ chế tương đương, giao dịch cơ sở dữ liệu và cơ chế chống trùng lặp; không cung cấp API cho khách không đăng nhập tự hủy.
- **Tác nhân:** Khách hàng đã đăng nhập, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Khách có phiên đăng nhập hợp lệ và đơn hàng thuộc tài khoản.
- **Luồng chính:** Kiểm tra phiên/CSRF/quyền sở hữu/khóa chống trùng lặp → mở giao dịch cơ sở dữ liệu → đối chiếu lại `customer_account_id` và `PENDING_CONFIRMATION` → hủy đúng một lần → ghi nhật ký kiểm toán.
- **Luồng ngoại lệ:** Phiên hết hạn; CSRF sai; quyền sở hữu sai; đơn không đăng nhập; cửa hàng vừa xác nhận; đơn đã kết thúc; yêu cầu lặp hoặc chạy đồng thời.
- **Quy tắc:** Không suy quyền sở hữu từ số điện thoại/email; cùng khóa chống trùng lặp trả cùng kết quả và không lặp tác động; phiên hiện hữu tuân theo vòng đời tài khoản đã xác nhận.
- **Tiêu chí chấp nhận:** Không thể hủy bằng URL trực tiếp, phiên tài khoản khác, đơn không đăng nhập, CSRF sai hoặc sau khi cửa hàng xác nhận; yêu cầu lặp/đồng thời chỉ tạo một lần chuyển trạng thái, hoàn tồn và nghĩa vụ hoàn tiền.
- **Trường hợp kiểm thử quan trọng:** CSRF; phiên hết hạn; tài khoản khác; đơn không đăng nhập cùng số điện thoại; hai thẻ trình duyệt/thử lại; hủy đồng thời với xác nhận; đơn chưa/đã thanh toán; phản hồi đã thanh toán đến sau.
- **Phụ thuộc:** FR-CUSTOMER-007, FR-ORDER-003, NFR-SECURITY-003.
- **Giai đoạn:** MVP.

### NFR-SECURITY-005 — Bảo vệ tích hợp nhà cung cấp thanh toán

- **Tên:** Xác thực phản hồi tự động/IPN và bảo vệ thông tin xác thực.
- **Mô tả:** Mọi phản hồi tự động/IPN và kết quả truy vấn phải được xác thực theo hồ sơ tích hợp nhà cung cấp trước khi thay đổi thanh toán; khóa bí mật không được gửi ra giao diện người dùng hoặc ghi vào nhật ký dạng thô.
- **Tác nhân:** Hệ thống, MoMo, Cổng thanh toán VietQR.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Hồ sơ đơn vị bán và thông tin xác thực đúng môi trường.
- **Luồng chính:** Xác thực chữ ký/khóa bí mật/mã xác thực → khớp đơn vị bán/nhà cung cấp/mã tham chiếu/số tiền/loại tiền tệ/trạng thái → loại bỏ trùng lặp → xử lý.
- **Luồng ngoại lệ:** Chữ ký sai hoặc phát lại; thông tin xác thực hết hạn/xoay vòng khóa; phản hồi từ đơn vị bán khác; dữ liệu truyền tải bị chỉnh sửa; API bị dò quét.
- **Quy tắc:** URL chuyển hướng sau thanh toán không có quyền đổi trạng thái; so sánh dữ liệu xác thực an toàn; thông tin xác thực phân tách giữa môi trường thử nghiệm và chính thức cũng như theo ngữ cảnh đơn vị bán; nhật ký phải che khóa bí mật và PII.
- **Tiêu chí chấp nhận:** Phản hồi giả mạo, phát lại, sai đơn vị bán/mã tham chiếu/số tiền/loại tiền tệ không đổi trạng thái thanh toán/đơn hàng; quy trình xoay vòng khóa bảo mật được kiểm thử; Quản lý/Quản trị viên không có API đặt lần thanh toán qua cổng sang `PAID`.
- **Phụ thuộc:** FR-PAYMENT-006, OQ-022 đến OQ-026.
- **Giai đoạn:** MVP.

### NFR-SECURITY-006 — Không có quyền truy cập công khai vào đơn hàng không đăng nhập

- **Tên:** Loại bỏ bề mặt truy cập công khai đối với đơn hàng không đăng nhập.
- **Mô tả:** Website/API công khai không cung cấp chức năng đọc đơn hàng không đăng nhập bằng mã đơn, số điện thoại, email hoặc tổ hợp các giá trị này. Trang kết quả chỉ hiển thị đơn vừa tạo trong ngữ cảnh hiện hành, không biến mã đơn thành thông tin xác thực và không cho khách không đăng nhập tự sửa/hủy.
- **Tác nhân:** Khách không đăng nhập, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Quy tắc:** BR-057 đến BR-061; đơn không đăng nhập có `customer_account_id = NULL`; URL chuyển hướng không cấp quyền đọc đơn hoặc quyết định thanh toán; tác nhân nội bộ chỉ truy cập qua xác thực và phạm vi cửa hàng; quy trình hỗ trợ không tạo phiên/mã truy cập cho khách không đăng nhập.
- **Tiêu chí chấp nhận:** Không có đường dẫn/API công khai hoặc biểu mẫu nhập mã/số điện thoại/email để mở đơn không đăng nhập; gửi mã + số điện thoại/email không trả dữ liệu; đăng nhập/tạo tài khoản sau khi đặt hàng không đăng nhập không làm đơn xuất hiện; trạng thái thanh toán luôn lấy từ máy chủ; URL chuyển hướng/tham số truy vấn không cấp quyền hay đổi trạng thái; khi ngữ cảnh trang kết quả hết hiệu lực, tải lại chỉ hiện hướng dẫn liên hệ; khách không đăng nhập không tự sửa/hủy.
- **Trường hợp kiểm thử quan trọng:** Đoán mã đơn; mã + đúng/sai số điện thoại/email; mở lại URL kết quả sau khi ngữ cảnh hết hạn; URL chuyển hướng/tham số truy vấn giả mạo; mở đơn khác; thao tác tự sửa/tự hủy; số điện thoại/email khách không đăng nhập trùng tài khoản; tác nhân nội bộ truy cập chéo cửa hàng.
- **Phụ thuộc:** FR-CUSTOMER-004, FR-CUSTOMER-008, FR-CUSTOMER-009, NFR-SECURITY-003.
- **Giai đoạn:** MVP.

### NFR-SECURITY-007 — Bảo vệ tài khoản khách hàng, khôi phục và phiên đăng nhập

- **Tên:** Xác thực khách hàng và thu hồi phiên đăng nhập logic.
- **Mô tả:** Bảo vệ đăng ký, đăng nhập, khách hàng đổi mật khẩu, đặt lại mật khẩu bởi quản trị viên, trạng thái tài khoản và phiên đăng nhập theo BR-062 đến BR-074, BR-078 và BR-079.
- **Tác nhân:** Khách hàng, Quản trị viên tổng, Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Quy tắc:** Số điện thoại chuẩn hóa duy nhất nhưng chưa xác minh quyền sở hữu; mật khẩu khách hàng tối thiểu 8 ký tự không bắt buộc phối hợp ký tự; mọi yêu cầu được bảo vệ kiểm tra trạng thái tài khoản/phiên bản bảo mật; `DISABLED`/`UNDER_DISPUTE` và đổi/đặt lại mật khẩu thu hồi phiên ngay sau khi hoàn tất giao dịch; khóa tạm thời do đăng nhập sai không tự thu hồi phiên cũ; không có quên/đặt lại mật khẩu công khai, email khôi phục, mã/liên kết/email đặt lại, Zalo/SMS OTP.
- **Tiêu chí chấp nhận:** Đạt kiểm thử sai thông tin đăng nhập, tấn công dò mật khẩu/giới hạn tần suất, vượt kiểm soát trạng thái tài khoản, thu hồi phiên sau khi hoàn tất giao dịch, xác minh mật khẩu hiện tại và ranh giới quyền đặt lại mật khẩu bởi quản trị viên.
- **Trường hợp kiểm thử quan trọng:** Mật khẩu đúng 8 ký tự không phối hợp ký tự; số điện thoại E.164; mật khẩu hiện tại sai; xác nhận mật khẩu không khớp; gọi đặt lại mật khẩu trái quyền; tài khoản vô hiệu hóa/tranh chấp; khóa tạm thời khi còn phiên cũ; gửi yêu cầu ngay sau khi hoàn tất giao dịch thu hồi phiên.
- **Phụ thuộc:** FR-CUSTOMER-010 đến FR-CUSTOMER-014, NFR-SECURITY-003, OQ-028 đến OQ-031.
- **Giai đoạn:** MVP.

### NFR-PRIVACY-001 — Sự đồng ý của người dùng và dữ liệu phân tích

- **Tên:** Ranh giới bảo vệ quyền riêng tư cho công cụ phân tích/thẻ theo dõi.
- **Mô tả:** Công cụ phân tích/thẻ theo dõi chỉ hoạt động theo chính sách đồng ý/quyền riêng tư được duyệt và không được thu thập PII.
- **Tác nhân:** Khách hàng, Quản trị viên/Bộ phận Tiếp thị được ủy quyền, Hệ thống.
- **Ưu tiên:** Bắt buộc nếu triển khai bất kỳ FR-ANALYTICS nào; không áp dụng nếu toàn bộ tích hợp Nên có bị hoãn.
- **Quy tắc:** Tham số/nhà cung cấp phải nằm trong danh sách cho phép; trạng thái đồng ý được áp dụng trước khi gửi; không dùng URL, lớp dữ liệu (data layer) hoặc thẻ tùy chỉnh để lộ PII; thời hạn lưu trữ và căn cứ pháp lý phải đóng tại OQ-037 trước khi đưa vào vận hành chính thức.
- **Tiêu chí chấp nhận:** Kiểm thử lưu lượng mạng/lớp dữ liệu không thấy PII; từ chối đồng ý không gửi sự kiện bị cấm; thay đổi trạng thái đồng ý có hiệu lực theo chính sách; môi trường/thẻ ngoài danh sách cho phép không được xuất bản.
- **Phụ thuộc:** FR-ANALYTICS-001, FR-ANALYTICS-002, OQ-037.
- **Giai đoạn:** MVP có điều kiện.

### NFR-RELIABILITY-001 — Hội tụ phản hồi và truy vấn thanh toán

- **Tên:** Tính chống trùng lặp và phục hồi trạng thái thanh toán.
- **Mô tả:** Phản hồi lặp/chậm, truy vấn lặp, khởi tạo quá thời gian chờ và tác vụ thử lại phải hội tụ về một kết quả tài chính duy nhất, không tạo tác động nghiệp vụ trùng.
- **Tác nhân:** Hệ thống, nhà cung cấp thanh toán.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Lần thanh toán tồn tại hoặc kết quả khởi tạo đang chưa rõ.
- **Luồng chính:** Loại bỏ trùng lặp/khóa xử lý → đọc lại trạng thái → truy vấn khi cần → cập nhật sổ cái/lần thanh toán → hoàn tất giao dịch các tác động nghiệp vụ nguyên tử hoặc thử lại an toàn.
- **Luồng ngoại lệ:** Hai phản hồi đồng thời; phản hồi và truy vấn mâu thuẫn; nhà cung cấp lỗi 5xx/quá thời gian chờ; nhiều lần thanh toán thành công; đơn hàng hủy/hết hạn đồng thời.
- **Quy tắc:** Quá thời gian chờ/5xx/thiếu phản hồi không là thất bại; lần thanh toán chính và nghĩa vụ hoàn tiền phải có định danh nghiệp vụ duy nhất; xác nhận đã nhận lặp lại không lặp tác động nghiệp vụ.
- **Tiêu chí chấp nhận:** Các kịch bản đồng thời/lặp tạo đúng một lần thanh toán chính, một lần tác động tồn/mã và đúng một nghĩa vụ hoàn tiền cho mỗi khoản thu cần hoàn.
- **Phụ thuộc:** FR-PAYMENT-001, FR-PAYMENT-006.
- **Giai đoạn:** MVP.

### NFR-SCALABILITY-001 — Quy mô mục tiêu

- **Tên:** Quy mô tải cần xác nhận.
- **Mô tả:** Hệ thống phải được kiểm thử theo số SKU, người dùng đồng thời, số đơn/ngày và số cửa hàng do Chủ sở hữu sản phẩm xác nhận trước kiểm thử hiệu năng.
- **Tác nhân:** Hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** OQ-014, OQ-033 và OQ-034 đã đóng và có dữ liệu/tải kiểm thử đại diện.
- **Luồng chính:** Chạy tải và tăng dần quy mô dữ liệu.
- **Luồng ngoại lệ:** Dịch vụ bên ngoài được giả lập/đo tách.
- **Quy tắc:** 1.000 SKU, 50 người dùng đồng thời, 500 đơn/ngày và 10 cửa hàng chỉ là **Đề xuất**, không phải yêu cầu đã xác nhận.
- **Tiêu chí chấp nhận:** Đạt NFR-PERFORMANCE-001 ở quy mô, tổ hợp tải kiểm thử, giai đoạn tăng tải và thời lượng duy trì tải được phê duyệt.
- **Phụ thuộc:** NFR-PERFORMANCE-001, OQ-014, OQ-033, OQ-034.
- **Giai đoạn:** MVP.

### NFR-USABILITY-001 — Tương thích đa màn hình và trình duyệt

- **Tên:** Thiết bị hỗ trợ.
- **Mô tả:** Hai phiên bản mới nhất của Chrome, Edge, Firefox, Safari; Android Chrome/iOS Safari trên hai phiên bản hệ điều hành chính gần nhất; độ rộng màn hình từ 360 px trở lên.
- **Tác nhân:** Mọi người dùng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Thiết bị thuộc phạm vi hỗ trợ.
- **Luồng chính:** Thực hiện toàn bộ luồng mua hàng và quản trị.
- **Luồng ngoại lệ:** Trình duyệt ngoài phạm vi nhận thông báo phù hợp nếu không hoạt động.
- **Quy tắc:** Không cuộn ngang ở luồng mua hàng chính.
- **Tiêu chí chấp nhận:** Bộ kiểm thử đa trình duyệt đạt yêu cầu; chức năng quản trị sử dụng được trên thiết bị hỗ trợ.
- **Phụ thuộc:** Không.
- **Giai đoạn:** MVP.

### NFR-USABILITY-002 — Khả năng truy cập

- **Tên:** WCAG 2.1 AA.
- **Mô tả:** Luồng mua hàng chính tuân thủ tiêu chuẩn WCAG 2.1 mức AA.
- **Tác nhân:** Khách hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Giao diện hoàn thiện.
- **Luồng chính:** Kiểm thử tự động và thủ công bằng bàn phím/trình đọc màn hình.
- **Luồng ngoại lệ:** Ngoại lệ phải được ghi nhận và phê duyệt trước nghiệm thu.
- **Quy tắc:** Nhãn biểu mẫu, điểm tập trung (focus), độ tương phản, văn bản thay thế (alt text) và thông báo lỗi phải truy cập được.
- **Tiêu chí chấp nhận:** Không có lỗi WCAG mức A/AA nghiêm trọng trên luồng danh mục sản phẩm–đặt hàng–trang kết quả.
- **Phụ thuộc:** FR-PRODUCT-004.
- **Giai đoạn:** MVP.

### NFR-AVAILABILITY-001 — Thời gian hoạt động liên tục (Uptime)

- **Tên:** Khả dụng dịch vụ.
- **Mô tả:** Mức độ khả dụng và cách loại trừ thời gian bảo trì phải được Chủ sở hữu sản phẩm phê duyệt trước khi đưa vào vận hành chính thức.
- **Tác nhân:** Mọi người dùng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Môi trường vận hành chính thức đang hoạt động.
- **Luồng chính:** Giám sát thời gian hoạt động liên tục và sự cố.
- **Luồng ngoại lệ:** Bảo trì có thông báo trước; sự cố từ nhà cung cấp bên ngoài được ghi nhận riêng nhưng vẫn tổng hợp báo cáo.
- **Quy tắc:** Mức 99,5% mỗi tháng chỉ là **Đề xuất**, không phải SLA đã xác nhận.
- **Tiêu chí chấp nhận:** Báo cáo thời gian hoạt động chứng minh đạt giá trị SLA được đóng tại OQ-015.
- **Phụ thuộc:** OQ-006, OQ-015.
- **Giai đoạn:** MVP.

### NFR-AVAILABILITY-002 — Sao lưu và khôi phục

- **Tên:** RPO/RTO.
- **Mô tả:** Sao lưu mỗi giờ, mục tiêu điểm khôi phục (RPO) ≤ 1 giờ, mục tiêu thời gian khôi phục (RTO) ≤ 4 giờ.
- **Tác nhân:** Vận hành hệ thống.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Môi trường vận hành chính thức có dữ liệu.
- **Luồng chính:** Sao lưu tự động → kiểm tra → diễn tập khôi phục.
- **Luồng ngoại lệ:** Sao lưu lỗi phải cảnh báo và thử lại.
- **Quy tắc:** Bản sao lưu phải được bảo vệ khỏi quyền truy cập ứng dụng thông thường.
- **Tiêu chí chấp nhận:** Diễn tập khôi phục đạt RPO/RTO với dữ liệu kiểm chứng.
- **Phụ thuộc:** Hạ tầng triển khai sau giai đoạn thiết kế.
- **Giai đoạn:** MVP.

### NFR-MAINTAINABILITY-001 — Cấu hình thay vì gán cứng trong mã nguồn

- **Tên:** Cấu hình nghiệp vụ theo cửa hàng.
- **Mô tả:** Giá, tồn an toàn, vùng/km, phí giao, giờ nhận đơn, ngưỡng duyệt và thời hạn tạm dừng phải cấu hình được theo quyền; chỉ Quản trị viên tổng được cấu hình giá.
- **Tác nhân:** Quản trị viên tổng, Quản lý cửa hàng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Cửa hàng tồn tại.
- **Luồng chính:** Cập nhật cấu hình → kiểm tra hợp lệ → có hiệu lực → ghi nhật ký kiểm toán.
- **Luồng ngoại lệ:** Thiếu/không hợp lệ thì không cho kích hoạt nghiệp vụ liên quan.
- **Quy tắc:** Đơn hàng/chứng từ lưu dữ liệu chốt khi cần.
- **Tiêu chí chấp nhận:** Thay đổi cấu hình không cần sửa mã nguồn và không làm thay đổi giao dịch lịch sử.
- **Phụ thuộc:** FR-STORE-002.
- **Giai đoạn:** MVP.

### NFR-SEO-001 — Khả năng lập chỉ mục

- **Tên:** SEO kỹ thuật.
- **Mô tả:** Thực hiện đầy đủ các yêu cầu tại Mục 13.3.
- **Tác nhân:** Công cụ tìm kiếm, Quản trị viên tổng.
- **Ưu tiên:** Bắt buộc.
- **Điều kiện trước:** Trang đã xuất bản.
- **Luồng chính:** Thu thập sơ đồ trang web → xử lý URL chuẩn/dữ liệu có cấu trúc → lập chỉ mục các trang được phép.
- **Luồng ngoại lệ:** Trang riêng tư/không lập chỉ mục không được đưa vào sơ đồ trang web.
- **Quy tắc:** Đặt hàng, giỏ hàng, trang kết quả khách không đăng nhập và trang quản trị luôn giữ `noindex`.
- **Tiêu chí chấp nhận:** Sơ đồ trang web hợp lệ; dữ liệu có cấu trúc không có lỗi nghiêm trọng; chuyển hướng 301 và URL chuẩn hoạt động đúng.
- **Phụ thuộc:** FR-ADMIN-003.
- **Giai đoạn:** MVP.

# 17. Dữ liệu và bảo mật

## 17.1. Dữ liệu khách hàng lưu trên đơn

- Họ tên, số điện thoại, địa chỉ chuẩn hóa, tọa độ và ghi chú tùy chọn.
- Dữ liệu chốt hóa đơn VAT khi được yêu cầu.
- Đơn hàng thuộc tài khoản có `customer_account_id` bắt buộc trỏ tới tài khoản sở hữu; đơn hàng không đăng nhập có `customer_account_id = NULL`.
- Số điện thoại/email người nhận là dữ liệu chốt thông tin đơn hàng; thông tin chốt người nhận và số điện thoại đăng nhập có ngữ nghĩa tách biệt; không tự liên kết đơn hàng không đăng nhập theo email hoặc số điện thoại.
- Không lưu dữ liệu thẻ hoặc thông tin xác thực thanh toán của khách.

## 17.2. Phạm vi truy cập

- Quản trị viên tổng: toàn hệ thống.
- Quản lý cửa hàng: đơn hàng và khách hàng của cửa hàng được phân công.
- Khách đã đăng nhập: chỉ đơn hàng thuộc tài khoản có `customer_account_id` khớp tài khoản.
- Khách không đăng nhập: không có quyền truy cập lại đơn hàng trên website; chỉ xem trang kết quả trong phiên vừa tạo và liên hệ cửa hàng về sau.

## 17.3. Xóa và lưu giữ

- Dữ liệu chưa có giao dịch có thể bị Quản trị viên tổng xóa.
- Dữ liệu đã có lịch sử chỉ được khóa/ngừng hoạt động.
- Chính sách thời hạn lưu trữ theo loại dữ liệu thuộc OQ-005 và phải chốt trước UAT.

# 18. Giả định đã được xác nhận

| ID | Phân loại | Giả định/điều kiện đã xác nhận |
|---|---|---|
| AS-001 | **Giả định** | MVP vận hành một cửa hàng. |
| AS-002 | **Giả định** | Cửa hàng cung cấp logo, ảnh, dữ liệu sản phẩm, giá và chính sách; đội dự án nhập liệu ban đầu. |
| AS-003 | **Giả định** | Cửa hàng có quan hệ hợp tác và tự đặt chuyến Xanh SM. |
| AS-004 | **Giả định** | Cửa hàng tự phát hành hóa đơn VAT ngoài website. |
| AS-005 | **Giả định** | Cửa hàng trao đổi với khách qua Zalo ngoài website. |
| AS-006 | **Giả định** | Thời gian/ngân sách được điều chỉnh để giữ đủ phạm vi MVP đã xác nhận. |

# 19. Ràng buộc

1. Dự kiến triển khai MVP trong 3–6 tháng.
2. Không chọn nền tảng công nghệ, cơ sở dữ liệu hay kiến trúc cụ thể trong tài liệu yêu cầu này.
3. Đặt hàng không cần tài khoản luôn được duy trì; khách có thể đăng nhập bằng số điện thoại và mật khẩu hoặc không đăng nhập. Không dùng Zalo OTP/SMS OTP; đơn hàng thuộc tài khoản và đơn hàng không đăng nhập dùng chung luồng xử lý nghiệp vụ.
4. MVP chỉ hỗ trợ MoMo và một cổng thanh toán VietQR theo chuẩn tại BR-047 đến BR-056; thanh toán được xác nhận bằng phản hồi tự động/IPN hoặc API truy vấn đã xác thực, không dựa vào URL chuyển hướng hay ảnh chụp. Chuyển khoản thủ công và tải lên/xác minh ảnh biên lai thuộc Giai đoạn sau.
5. Giao hàng chỉ trong ngày và không tích hợp API Xanh SM.
6. Nhiều cấu hình nghiệp vụ phải được chốt trước UAT; hệ thống không được nhận đơn nếu cấu hình bắt buộc còn thiếu.
7. Chỉ hai vai trò nội bộ; Quản lý cửa hàng đảm nhiệm toàn bộ vận hành cửa hàng.

# 20. Rủi ro

| ID | Rủi ro | Ảnh hưởng | Giảm thiểu yêu cầu |
|---|---|---|---|
| R-001 | Google Maps hoặc cấu hình vùng xác định sai địa chỉ | Chặn nhầm khách hợp lệ hoặc tính sai phí | Hiển thị địa chỉ/tọa độ để khách xác nhận; cho sửa/ghim lại; không cho thanh toán ngoài phạm vi |
| R-002 | **Đã được thay thế trong phiên bản 1.3:** bằng chứng đúng hạn nhưng nhân viên xác minh chậm | Không còn áp dụng cho luồng cổng thanh toán MVP | Chuyển khoản thủ công và tải lên/xác minh biên lai thuộc Giai đoạn sau; không triển khai màn hình Chờ xác minh trong MVP |
| R-003 | **Đã được thay thế:** không có OTP cho khách không đăng nhập tự truy cập/hủy đơn trên website | Không còn API công khai cho khách không đăng nhập tự xem hoặc tự hủy đơn | Áp dụng BR-057 và NFR-SECURITY-006; khách không đăng nhập liên hệ cửa hàng |
| R-004 | Không có xác thực đa yếu tố (MFA) cho tài khoản nội bộ | Chiếm tài khoản gây tác động lớn | Chính sách mật khẩu/khóa tạm/phiên đăng nhập, nhật ký kiểm toán và đặt lại mật khẩu cưỡng bức |
| R-005 | Chỉ hai vai trò nội bộ | Quyền Quản lý cửa hàng rộng | Tài khoản cá nhân, phạm vi dữ liệu theo cửa hàng và nhật ký kiểm toán đầy đủ |
| R-006 | Hoàn tiền ngoài hệ thống, không SLA cố định | Chậm hoặc thiếu đối soát | Quản trị viên tổng phê duyệt, bắt buộc bằng chứng, có báo cáo chờ hoàn |
| R-007 | Đặt Xanh SM thủ công | Trạng thái/phí thực tế có thể lệch | Quản lý cập nhật thủ công, khách trả phí đã chốt, cửa hàng chịu chênh lệch |
| R-008 | Cấu hình vận hành hoặc yêu cầu phi chức năng chưa có giá trị | Không thể nghiệm thu UAT/kiểm thử tải chính xác | Đóng các Câu hỏi mở theo hạn ghi tại Mục 21 |
| R-009 | MVP không quản lý lô/hạn dùng/giá vốn | Không truy xuất được nguồn lô hoặc lợi nhuận thực | Ghi rõ Giai đoạn sau; không trình bày báo cáo lô/giá vốn như dữ liệu MVP |
| R-011 | Mã giảm giá bị sử dụng đồng thời ở lượt cuối | Vượt hạn mức chương trình | Giữ lượt nguyên tử khi tạo đơn và giải phóng theo BR-036/037 |
| R-010 | Chỉ có logo, thiếu bộ nhận diện thương hiệu | Chậm nghiệm thu giao diện | Chốt bảng màu/phông chữ/phong cách trước khi duyệt thiết kế |
| R-012 | Khách hàng có tài khoản hủy đồng thời khi cửa hàng xác nhận, hoặc tác nhân nội bộ hủy đơn không đăng nhập đồng thời với cập nhật khác | Hủy nhầm đơn đã nhận hoặc trạng thái/tồn không nhất quán | Trong cùng giao dịch cơ sở dữ liệu, khóa/kiểm tra trạng thái đơn và quyền sở hữu bằng `customer_account_id` hoặc quyền quản trị nội bộ theo phạm vi cửa hàng; chỉ một thao tác thắng; kiểm thử tranh chấp đồng thời |
| R-013 | Thử lại hoặc mở hai thẻ trình duyệt gây hủy/hoàn tồn/tạo Chờ hoàn nhiều lần | Sai tồn kho và tạo nhiều yêu cầu hoàn tiền | Khóa chống trùng lặp, thao tác nghiệp vụ duy nhất và giao dịch cơ sở dữ liệu; kiểm thử lặp/đồng thời |
| R-014 | Quản lý cửa hàng chèn trường giá qua API/gán hàng loạt trái phép | Thay đổi giá trái quyền | Danh sách trường cho phép theo tác nhân; từ chối toàn bộ yêu cầu có trường giá; ghi nhật ký kiểm toán và kiểm thử API trực tiếp |
| R-015 | Phản hồi nhà cung cấp đến trễ, lặp hoặc mâu thuẫn với thời hạn | Ghi sai đã trả, lặp tác động nghiệp vụ hoặc bỏ sót tiền đã thu | Lưu riêng `order_payment_deadline` và `provider_attempt_expires_at`; truy vấn khi phản hồi thiếu/chưa rõ; xác thực và chống trùng lặp; nếu đơn đã `CANCELLED`/`EXPIRED` thì giữ nguyên đơn và tạo đúng một `PENDING_REFUND` |
| R-016 | Phản hồi sai chữ ký, đơn vị bán, số tiền, loại tiền tệ hoặc mã tham chiếu | Ghi nhận nhầm tiền cho đơn hàng | Từ chối chuyển `PAID`, ghi nhật ký kiểm toán, cảnh báo vận hành và đối chiếu bằng API nhà cung cấp |
| R-017 | Kết quả khởi tạo/truy vấn không rõ do quá thời gian chờ hoặc lỗi 5xx | Tạo lần thanh toán trùng hoặc kết luận thất bại sai | Truy vấn lần thanh toán hiện tại trước khi thử lại; không coi lỗi kỹ thuật là `FAILED`/`EXPIRED`; dùng khóa chống trùng lặp |
| R-018 | Nhiều lần thanh toán của cùng đơn hàng đều `PAID` | Thu dư, lặp giữ/trừ tồn hoặc thiếu nghĩa vụ hoàn tiền | Chọn lần thanh toán chính nguyên tử; mỗi khoản thu dư tạo đúng một `PENDING_REFUND`; không cộng vào giá trị đã trả của đơn hàng |
| R-019 | Nhà cung cấp VietQR chưa chốt hoặc năng lực thực tế khác tài liệu công khai | Chậm tích hợp/UAT hoặc thiếu webhook/truy vấn/đối soát | Đóng OQ-022 đến OQ-026 bằng thử nghiệm sandbox, hợp đồng và kiểm thử hợp đồng tích hợp trước khi khóa nhà cung cấp |
| R-020 | Khách không đăng nhập phụ thuộc kênh hỗ trợ để hỏi trạng thái/thay đổi/hủy | Tăng tải vận hành, chậm phản hồi hoặc xác minh nhầm người | Công bố kênh/giờ hỗ trợ; quy trình xác minh vận hành; phạm vi dữ liệu nội bộ; nhật ký kiểm toán; không dùng mã + số điện thoại làm thông tin xác thực website |
| R-021 | Số điện thoại đăng nhập không được xác minh quyền sở hữu; MVP không có tự khôi phục mật khẩu | Người khác đăng ký trước số hoặc khách mất mật khẩu | Số điện thoại chuẩn hóa duy nhất; chính sách giới hạn tần suất/khóa/phiên; Quản trị viên tổng đặt lại mật khẩu/hỗ trợ và xử lý tranh chấp có nhật ký kiểm toán; không suy quyền sở hữu từ đơn hàng không đăng nhập |
| R-022 | Phiên đăng nhập không phản ánh lệnh thu hồi ngay sau khi hoàn tất giao dịch bảo mật | Tài khoản bị vô hiệu hóa/tranh chấp vẫn truy cập được | Áp dụng BR-071/073, FR-CUSTOMER-014 và kiểm thử yêu cầu ngay sau khi hoàn tất giao dịch |
| R-023 | Trộn trạng thái hoàn tiền vào trạng thái lần thanh toán | Mất sự thật thanh toán đã `PAID`, sai đối soát hoặc hoàn trùng | Tách nghĩa vụ hoàn tiền độc lập theo BR-075 đến BR-077 và Mục 10.3.1 |
| R-024 | Dùng trạng thái tạm hết hàng toàn cục | Tắt nhầm SKU ở mọi cửa hàng hoặc làm sai danh mục sản phẩm | Tách trạng thái danh mục sản phẩm và SKU theo cửa hàng theo BR-009/031; kiểm thử chéo cửa hàng |
| R-025 | Báo cáo tuổi tồn khi không có lớp tồn kho/lô/phân bổ nhập–xuất | Số liệu bị hiểu sai là tuổi thật của từng đơn vị hàng | Quyết định OQ-035 loại toàn bộ báo cáo tuổi tồn/chỉ báo gần đúng khỏi MVP; chỉ xem xét ở Giai đoạn sau khi có mô hình đủ tin cậy |
| R-026 | Công cụ phân tích/thẻ theo dõi bị triển khai thiếu sự đồng ý hoặc gửi PII | Rủi ro quyền riêng tư, dữ liệu sai hoặc xuất bản thẻ trái phép | GA4/GTM/GSC ở mức Nên có, không chặn thương mại cốt lõi; áp dụng FR-ANALYTICS-001 đến 003, NFR-PRIVACY-001 và đóng phần đồng ý/lưu trữ tại OQ-037 trước khi vận hành chính thức |

# 21. Câu hỏi mở và điều kiện trước UAT

| ID | Câu hỏi mở | Chủ sở hữu quyết định | Hạn chốt |
|---|---|---|---|
| OQ-001 | Phí mở cửa, số km đầu, phí mỗi km tiếp theo và quy tắc làm tròn là bao nhiêu? | Chủ cửa hàng/Quản trị viên tổng | Trước UAT đặt hàng |
| OQ-002 | Danh sách vùng phục vụ và quãng đường tối đa là gì? | Chủ cửa hàng/Quản trị viên tổng | Trước UAT đặt hàng |
| OQ-003 | Ngưỡng tiền và tỷ lệ cho điều chỉnh tồn là bao nhiêu? | Chủ cửa hàng/Quản trị viên tổng | Trước UAT kho |
| OQ-004 | Thời hạn tối đa của trạng thái Tạm dừng đối với ngoại lệ sau xác nhận là bao nhiêu? | Chủ cửa hàng/Quản trị viên tổng | Trước UAT đơn hàng |
| OQ-005 | Thời gian lưu trữ theo từng loại dữ liệu khách hàng, đơn hàng, thanh toán, hóa đơn và sao lưu là bao lâu? | Chủ cửa hàng + tư vấn pháp lý/kế toán | Trước UAT bảo mật |
| OQ-006 | Bảo trì phải thông báo trước 24 giờ, 48 giờ hay thời gian khác? | Chủ sở hữu sản phẩm/Vận hành | Trước khi vận hành chính thức |
| OQ-007 | Tài khoản đơn vị chấp nhận thanh toán MoMo, thông tin xác thực Google Maps và dữ liệu môi trường sandbox tương ứng đã sẵn sàng chưa? | Chủ cửa hàng | Trước kiểm thử tích hợp |
| OQ-008 | Mã màu, phông chữ và phong cách hình ảnh thương hiệu là gì? | Chủ cửa hàng | Trước khi duyệt giao diện |
| OQ-009 | Số lượng tồn thành phẩm có bắt buộc là số nguyên cho mọi SKU không? | Chủ cửa hàng | Trước UAT kho |
| OQ-010 | Giá trị ban đầu cho tồn an toàn và ngưỡng cảnh báo từng mặt hàng sẽ được nhập theo mẫu nào? | Quản lý cửa hàng | Trước khi nạp dữ liệu UAT |
| OQ-011 | **Đã được thay thế trong phiên bản 1.3:** thời hạn tối đa để nhân viên xác minh bằng chứng chuyển khoản/VietQR. Luồng này đã chuyển sang Giai đoạn sau. | Chủ sở hữu sản phẩm | Đã đóng bởi Quyết định M1 |
| OQ-012 | Thời hạn khách được phản ánh sai/thiếu/hỏng sau khi nhận hàng là bao nhiêu? | Chủ cửa hàng | Trước UAT khiếu nại |
| OQ-013 | Nhật ký kiểm toán phải lưu trong bao lâu? Giá trị 24 tháng chỉ là Đề xuất. | Chủ sở hữu sản phẩm/Bảo mật | Trước UAT bảo mật |
| OQ-014 | Mức tải mục tiêu: số SKU, người dùng đồng thời, đơn/ngày và số cửa hàng là bao nhiêu? | Chủ sở hữu sản phẩm | Trước kiểm thử hiệu năng |
| OQ-015 | SLA thời gian hoạt động liên tục chính thức và cách loại trừ thời gian bảo trì là bao nhiêu? Giá trị 99,5% chỉ là Đề xuất. | Chủ sở hữu sản phẩm/Vận hành | Trước khi vận hành chính thức |
| OQ-016 | Mục tiêu độ chính xác tồn thành phẩm là bao nhiêu? Giá trị 98% chỉ là Đề xuất. | Chủ sở hữu sản phẩm/Vận hành kho | Trước UAT kho |
| OQ-017 | SLA xác nhận đơn đã thanh toán là bao nhiêu? Mốc 15 phút chỉ là Đề xuất cho vận hành, không phải thời hạn thanh toán. | Chủ cửa hàng | Trước UAT đơn hàng |
| OQ-018 | MVP có cần báo cáo hiệu quả khuyến mãi ngoài số lượt giữ/đã dùng/còn lại không? | Chủ sở hữu sản phẩm | Trước UAT báo cáo |
| OQ-019 | Giá trị đơn tối thiểu của mã giảm được tính trước hay sau giảm giá; phần trăm giảm có cho phép số thập phân không? | Chủ sở hữu sản phẩm | Trước UAT khuyến mãi |
| OQ-020 | **Đã được thay thế:** thời lượng phiên tra cứu đơn hàng không đăng nhập; MVP không có chức năng tra cứu hoặc phiên tra cứu đơn không đăng nhập. | Chủ sở hữu sản phẩm/Bảo mật | Đã đóng bởi Quyết định bỏ tra cứu đơn không đăng nhập |
| OQ-021 | **Đã được thay thế:** giới hạn tần suất cho API khách không đăng nhập tự hủy; API này không tồn tại theo FR-CUSTOMER-008. Vì không có API công khai truy cập đơn không đăng nhập nên cũng không có giới hạn tần suất riêng cho mục đích này. | Chủ sở hữu sản phẩm/Bảo mật | Đã đóng bởi Quyết định hủy đơn không đăng nhập qua cửa hàng |
| OQ-022 | Chọn payOS hay SePay làm cổng thanh toán VietQR sau khi kiểm tra môi trường sandbox và điều khoản hợp đồng? | Chủ sở hữu sản phẩm/Kỹ thuật/Tài chính | Trước khi khóa thiết kế tích hợp |
| OQ-023 | Bảng ánh xạ chính xác trạng thái, mã lỗi, thời hạn hiệu lực, lịch thử lại webhook, tần suất truy vấn định kỳ/giới hạn tần suất và cơ chế xác thực của nhà cung cấp được chọn là gì? | Kỹ thuật/Nhà cung cấp | Trước khi phát triển tích hợp thanh toán |
| OQ-024 | Giá trị/cách cấu hình `order_payment_deadline` là bao lâu và bắt đầu tính từ mốc nào? | Chủ sở hữu sản phẩm/Vận hành | Trước UAT thanh toán |
| OQ-025 | Ngữ cảnh đơn vị bán, tài khoản nhận tiền, thông tin xác thực theo môi trường, tài khoản quyết toán và mô hình nhiều cửa hàng của nhà cung cấp được chọn là gì? | Chủ sở hữu sản phẩm/Tài chính/Kỹ thuật | Trước kiểm thử tích hợp |
| OQ-026 | Chi phí, thời gian tích hợp và kích hoạt ban đầu, lịch quyết toán, quy trình đối soát và SLA hỗ trợ theo hợp đồng là gì? | Chủ sở hữu sản phẩm/Tài chính/Nhà cung cấp | Trước khi ký hợp đồng/vận hành chính thức |
| OQ-027 | **Đã đóng, phần khôi phục đã được thay thế bởi phiên bản 1.6:** MVP không xác minh quyền sở hữu số điện thoại, không dùng SMS/Zalo OTP; số điện thoại chuẩn hóa E.164 duy nhất; số điện thoại tái sử dụng/tranh chấp xử lý qua `UNDER_DISPUTE` và Quản trị viên tổng/bộ phận hỗ trợ, không dùng đơn hàng không đăng nhập làm bằng chứng sở hữu. | Chủ sở hữu sản phẩm/Bảo mật | Đóng bởi Quyết định phiên bản 1.3/1.6 |
| OQ-028 | **Đã đóng:** đăng ký và đăng nhập nội bộ giới hạn 10 yêu cầu/phút/IP; đăng nhập khách hàng khóa tạm `TEMPORARILY_LOCKED` 15 phút sau 5 lần sai/15 phút/tài khoản+IP. Giới hạn yêu cầu đặt lại mật khẩu đã được thay thế vì MVP không có tính năng tự yêu cầu đặt lại công khai. | Chủ sở hữu sản phẩm/Bảo mật | Đóng bởi Quyết định phiên bản 1.6 ngày 2026-08-09 |
| OQ-029 | **Đã được thay thế/đã đóng:** MVP không có xác minh email khôi phục, email/liên kết/mã đặt lại mật khẩu hoặc tính năng tự đặt lại mật khẩu. Cấu trúc cơ sở dữ liệu sẵn có giữ ở trạng thái chưa sử dụng/dự phòng. | Chủ sở hữu sản phẩm/Bảo mật | Đóng bởi Quyết định phiên bản 1.6 ngày 2026-08-09 |
| OQ-030 | **Đã đóng:** khách hàng quên mật khẩu liên hệ bộ phận hỗ trợ; chỉ Quản trị viên tổng được đặt lại mật khẩu trực tiếp, có ghi nhật ký kiểm toán và thu hồi phiên đăng nhập. Không có quy trình cấp quyền khôi phục công khai/thủ công. | Chủ sở hữu sản phẩm/Bảo mật/Vận hành | Đóng bởi Quyết định phiên bản 1.6 ngày 2026-08-09 |
| OQ-031 | **Đã đóng cho Giai đoạn 2:** hết phiên sau 2 giờ không hoạt động, thời hạn tối đa 24 giờ, khách hàng được dùng nhiều phiên đồng thời; đổi/đặt lại mật khẩu tăng `security_version` và thu hồi toàn bộ phiên cũ, không tự phát hành phiên mới; vô hiệu hóa/tranh chấp chặn và thu hồi phiên; khóa tạm thời không thu hồi phiên hợp lệ hiện hữu. | Chủ sở hữu sản phẩm/Bảo mật | Đóng bởi Quyết định Giai đoạn 2 ngày 2026-08-09 |
| OQ-032 | Ngưỡng/phân vị/tỷ lệ lỗi mục tiêu cho từng hành trình người dùng và API là bao nhiêu? Các con số 3 giây/2 giây hiện chỉ là Đề xuất. | Chủ sở hữu sản phẩm | Trước khi thiết kế kiểm thử hiệu năng |
| OQ-033 | Hồ sơ kiểm thử thiết bị, hệ điều hành/trình duyệt, băng thông/độ trễ/mất gói mạng, trạng thái bộ nhớ đệm và điểm đo máy khách/máy chủ là gì? | Chủ sở hữu sản phẩm/Kỹ thuật/QA | Trước khi thiết kế kiểm thử hiệu năng |
| OQ-034 | Tổ hợp tải kiểm thử, lượng người dùng đồng thời, thông lượng, giai đoạn tăng tải, thời lượng duy trì ổn định, tập dữ liệu và nhà cung cấp giả lập/thật cho kiểm thử tải là gì? | Chủ sở hữu sản phẩm/Kỹ thuật/QA | Trước khi thực thi kiểm thử hiệu năng |
| OQ-035 | **Đã đóng:** loại bỏ tuổi tồn, tồn lâu và chỉ báo gần đúng khỏi MVP; chuyển sang Giai đoạn sau khi có lớp tồn kho hoặc quy tắc phân bổ nhập–xuất đủ tin cậy. | Chủ sở hữu sản phẩm/Vận hành kho | Đóng bởi Quyết định phiên bản 1.3 |
| OQ-036 | **Đã đóng:** GA4, GTM và Search Console đều ở mức Nên có, không chặn luồng thương mại cốt lõi. | Chủ sở hữu sản phẩm/Tiếp thị | Đóng bởi Quyết định phiên bản 1.3 |
| OQ-037 | **Còn mở một phần:** đã chốt năm sự kiện GA4 tối thiểu và cấm PII; cần chốt chính sách đồng ý/quyền riêng tư, danh sách tham số cho phép, thời hạn lưu trữ và căn cứ pháp lý trước khi đưa công cụ phân tích vào vận hành chính thức. | Chủ sở hữu sản phẩm/Tiếp thị/Pháp lý | Trước khi vận hành chính thức công cụ phân tích |
| OQ-038 | **Đã đóng:** cấu phần hoàn tiền, quy tắc phí giao/hoàn một phần/hoàn toàn bộ, VAT, doanh thu tiền hàng thuần, AOV và ngày ghi nhận hoàn tiền theo BR-017, BR-075, BR-080 đến BR-082. | Chủ sở hữu sản phẩm/Tài chính/Kế toán | Đóng bởi Quyết định phiên bản 1.3 |
| OQ-039 | **Đã đóng:** chỉ bốn chuyển đổi trạng thái tại BR-031; `DISCONTINUED` là trạng thái kết thúc, bán lại phải tạo bản ghi mới/nhân bản có liên kết lịch sử. | Chủ sở hữu sản phẩm | Đóng bởi Quyết định phiên bản 1.3 |
| OQ-040 | **Đã đóng:** chỉ Quản trị viên tổng đổi `DISABLED`/`UNDER_DISPUTE`; hệ thống tự khóa/mở khóa tạm thời, Quản trị viên tổng được mở khóa có lý do/nhật ký kiểm toán; Khách hàng/Quản lý cửa hàng không đổi trạng thái. | Chủ sở hữu sản phẩm/Bảo mật/Vận hành | Đóng bởi Quyết định phiên bản 1.3 |

# 22. Tiêu chí nghiệm thu tổng thể

1. Mỗi yêu cầu chức năng mức Bắt buộc đạt toàn bộ tiêu chí chấp nhận và các trường hợp kiểm thử quan trọng.
2. Không còn lỗi mức Nghiêm trọng/Cao về thanh toán, phân quyền, rò rỉ dữ liệu, bán vượt tồn hoặc sai doanh thu.
3. Sơ đồ trạng thái được thực thi đúng quyền và không cho chuyển trạng thái trái phép qua giao diện/API.
4. Các giao dịch tạo đơn/lần thanh toán, chọn lần thanh toán chính, giữ/trừ/hoàn tồn, phản hồi/truy vấn và tạo nghĩa vụ hoàn tiền có tính nguyên tử và chống trùng lặp.
5. Báo cáo đối chiếu được tới đơn hàng/giao dịch kho/thanh toán nguồn.
6. Ma trận phân quyền theo vai trò đạt kiểm thử truy cập ngang và truy cập chéo cửa hàng.
7. Các Câu hỏi mở có hạn “Trước UAT” phải được đóng và bổ sung thành cấu hình/dữ liệu kiểm thử mẫu UAT.
8. Đạt toàn bộ yêu cầu phi chức năng về hiệu năng, khả dụng, sao lưu, trình duyệt và WCAG trong phạm vi đã xác nhận.
9. Dữ liệu mẫu/ban đầu được cửa hàng xác nhận về nội dung, giá, tồn SKU, mã giảm giá và chính sách.
10. Chủ sở hữu sản phẩm ký xác nhận biên bản UAT và danh sách ngoại lệ được chấp thuận.
11. Luồng khách hàng có tài khoản xem/tự hủy đạt kiểm thử phiên đăng nhập, quyền sở hữu bằng `customer_account_id`, CSRF, chống trùng lặp và tranh chấp đồng thời với xác nhận cửa hàng; khách không đăng nhập không có trang/API công khai đọc lại đơn hàng hoặc nút/API tự hủy và được hướng dẫn liên hệ cửa hàng; đơn đã trả chỉ hiển thị Chờ hoàn trước khi Quản trị viên nhập mã giao dịch hoặc bằng chứng tham chiếu hoàn tiền.
12. Trang kết quả khách không đăng nhập trong phiên tạo đơn hiển thị đủ BR-058, lấy trạng thái thanh toán từ máy chủ, không thể dùng URL chuyển hướng hay mã + số điện thoại/email để truy cập lại đơn hàng; không có phiên/mã xác thực hoặc giới hạn tần suất riêng cho truy cập đơn công khai.
13. Giao diện khách không hiển thị nhãn Chờ xác nhận đơn độc; bốn tổ hợp trạng thái thanh toán tại Mục 10.2.1 hiển thị đúng trong ngữ cảnh được phép.
14. MoMo và cổng thanh toán VietQR được chọn đều đạt kiểm thử hợp đồng tích hợp về khởi tạo/truy vấn lần thanh toán, phản hồi lặp/đến trễ/thiếu, chữ ký sai, đơn vị bán/số tiền/loại tiền tệ/mã tham chiếu sai, quá thời gian chờ/5xx và hết hạn; kết luận chỉ dựa trên dữ liệu nhà cung cấp đã được máy chủ xác minh.
15. Thanh toán `PAID` sau khi đơn ở `CANCELLED`/`EXPIRED`, hoặc lần thanh toán `PAID` dư, giữ nguyên vòng đời đơn hàng và tạo đúng một `PENDING_REFUND` cho từng khoản phải hoàn; không lặp tác động tồn/mã giảm/giao hàng.
16. API sản phẩm từ chối toàn bộ yêu cầu của Quản lý cửa hàng chứa trường giá và không làm thay đổi giá hoặc các trường khác trong yêu cầu đó.
17. Tài khoản khách hàng đạt kiểm thử số điện thoại chuẩn hóa duy nhất, mật khẩu 8 ký tự không yêu cầu phối hợp ký tự, đổi mật khẩu khi đã đăng nhập, Quản trị viên tổng đặt lại mật khẩu, không tồn tại API tự đặt lại mật khẩu công khai, trạng thái tài khoản và thu hồi phiên theo BR-062 đến BR-074, BR-078, BR-079.
18. Danh mục sản phẩm dùng chung chỉ dùng `DRAFT`, `PUBLISHED`, `DISCONTINUED`; chỉ bốn chuyển đổi BR-031; `DISCONTINUED` là trạng thái kết thúc; SKU theo cửa hàng bật/tắt/tạm hết độc lập theo từng cửa hàng.
19. Lần thanh toán `PAID` không đổi sang trạng thái hoàn tiền; nghĩa vụ hoàn tiền độc lập, chống trùng lặp, lưu đủ cấu phần và không hoàn vượt tiền thực thu theo BR-075 đến BR-077, BR-080, BR-081; báo cáo/VAT tuân thủ BR-017/BR-082.
20. Hiệu năng chỉ được đánh giá đạt/không đạt sau khi OQ-014 và OQ-032 đến OQ-034 đóng; các Đề xuất hiện tại không phải ngưỡng nghiệm thu.
21. Nếu triển khai các tích hợp phân tích mức Nên có, FR-ANALYTICS-001 đến 003 và NFR-PRIVACY-001 phải đạt; việc hoãn các tích hợp này không làm trượt UAT thương mại cốt lõi.

# 23. Ma trận truy xuất mức cao

| Mục tiêu | Yêu cầu chính |
|---|---|
| Mua hàng có hoặc không có tài khoản | FR-CUSTOMER-003, 004, 006 đến 014, FR-ORDER-001 |
| Hủy đơn hàng theo quyền sở hữu/kênh hợp lệ | FR-CUSTOMER-007, 008, FR-ORDER-003, FR-PAYMENT-004, FR-INVENTORY-003, BR-019, BR-037, BR-039, BR-040, BR-045, NFR-SECURITY-004 |
| Đơn hàng–thanh toán–giao hàng nhất quán | FR-ORDER-002 đến 005, FR-PAYMENT-001, 003 đến 006, BR-047 đến BR-056, BR-075 đến BR-077, Mục 10.3.1 |
| Lịch sử tài khoản và trang kết quả khách không đăng nhập | FR-CUSTOMER-004, 008, 009, BR-057 đến BR-061, NFR-SECURITY-006, Mục 10.2.1 |
| Đăng ký tài khoản, khôi phục, trạng thái và phiên đăng nhập | FR-CUSTOMER-010 đến 014, BR-062 đến BR-074, BR-078, BR-079, NFR-SECURITY-007, Mục 10.5, OQ-028 đến OQ-031 |
| Danh mục dùng chung và SKU theo cửa hàng | FR-PRODUCT-001, 002, FR-INVENTORY-004, BR-009, BR-031, Mục 10.6 |
| Giá chỉ do Quản trị viên tổng quản lý | FR-PRODUCT-002, FR-ADMIN-002, BR-042, Ma trận phân quyền theo vai trò |
| Chuẩn cổng thanh toán | FR-PAYMENT-001, 003, 006, BR-043 đến BR-056, Mục 10.1 và 10.3, NFR-SECURITY-002, NFR-SECURITY-005, NFR-RELIABILITY-001 |
| Hồ sơ cổng thanh toán VietQR | FR-PAYMENT-007, OQ-022 đến OQ-026, Mục 14 và 26 |
| Không bán vượt tồn | FR-INVENTORY-003, BR-008 đến BR-013 |
| Quản lý tồn thành phẩm | FR-INVENTORY-001 đến 004, BR-008 đến BR-014 |
| Khuyến mãi phần trăm | FR-PROMOTION-001, 002, BR-034 đến BR-037 |
| Mở rộng chuỗi | FR-STORE-001 đến 004, BR-031 |
| Bảo vệ dữ liệu cửa hàng và API công khai | FR-ADMIN-001, 002, 004, NFR-SECURITY-001 đến 007 |
| Báo cáo kiểm chứng được | FR-REPORT-001 đến 003, FR-PAYMENT-004, BR-016, BR-017, BR-075, BR-080 đến BR-082 |
| Báo cáo tuổi tồn kho (Giai đoạn sau) | FR-REPORT-002 chỉ có số dư/tồn khả dụng/tồn thấp/hết/lịch sử; OQ-035 đã đóng loại tuổi tồn kho khỏi MVP |
| Hồ sơ kiểm thử hiệu năng | NFR-PERFORMANCE-001, NFR-SCALABILITY-001, OQ-014, OQ-032 đến OQ-034 |
| Phân tích dữ liệu và tìm kiếm (Nên có) | FR-ANALYTICS-001 đến 003, NFR-PRIVACY-001, OQ-037; không chặn thương mại cốt lõi |
| Trải nghiệm đa thiết bị | NFR-USABILITY-001, 002, NFR-PERFORMANCE-001 |

# 24. Lịch sử quyết định phạm vi quan trọng

| Hạng mục quyết định | Kết quả cuối |
|---|---|
| Kinh doanh | Chỉ bán lẻ trong MVP; khách doanh nghiệp mua theo giá lẻ và có thể yêu cầu xuất hóa đơn VAT |
| Cửa hàng | Một cửa hàng khi ra mắt, dữ liệu sẵn sàng cho nhiều cửa hàng |
| Trọng lượng | Thành phẩm đóng gói cố định, không cân lại |
| Thanh toán phiên bản 1.2 — **Đã được thay thế** | Chuyển khoản ngân hàng, VietQR động và MoMo; trả toàn bộ; không COD/thanh toán tại cửa hàng. Lịch sử được giữ lại nhưng luồng chuyển khoản thủ công/ảnh biên lai không còn thuộc MVP phiên bản 1.3. |
| Thanh toán phiên bản 1.3 — **Đang áp dụng** | MVP chỉ có MoMo qua API/IPN/truy vấn và một cổng thanh toán VietQR có webhook/IPN được xác thực + API truy vấn; không tải lên/xác minh ảnh, không chuyển khoản thủ công, không tự đặt trạng thái `PAID` cho thanh toán qua cổng. |
| Giao hàng | Xanh SM thủ công; Google Maps + công thức phí; chỉ giao trong ngày |
| Phạm vi giao | Ngoài vùng hoặc vượt khoảng cách thì chặn tạo đơn và thanh toán |
| Khuyến mãi | MVP có tối đa một mã giảm giá phần trăm/đơn; chỉ Quản trị viên tổng quản lý |
| Khách hàng phiên bản 1.2 — **Đã được thay thế** | Chỉ khách không đăng nhập, không tài khoản, không OTP |
| Khách hàng phiên bản 1.3 — **Đang áp dụng** | Đặt hàng không cần tài khoản luôn có; tài khoản khách hàng đăng nhập bằng số điện thoại chuẩn hóa E.164 duy nhất + mật khẩu; số điện thoại chưa được xác minh quyền sở hữu trong MVP vì không dùng SMS/Zalo OTP. Quyền sở hữu tài khoản đối với đơn hàng chỉ dựa trên `customer_account_id`; đơn hàng không đăng nhập không tự liên kết theo số điện thoại hoặc email. |
| Bảo mật tài khoản phiên bản 1.5 — **Đã được thay thế** | Luồng email khôi phục/gửi mã đặt lại mật khẩu bị thay thế bởi Quyết định phiên bản 1.6. |
| Bảo mật tài khoản phiên bản 1.6 — **Đang áp dụng** | Mật khẩu khách hàng tối thiểu 8 ký tự không yêu cầu phối hợp ký tự. Khách hàng đã đăng nhập đổi mật khẩu bằng mật khẩu hiện tại; quên mật khẩu do Quản trị viên tổng đặt lại có ghi nhật ký kiểm toán. Không có quên/đặt lại công khai, email khôi phục, email/liên kết/mã đặt lại hoặc OTP trong MVP. Đổi/đặt lại tăng `security_version`, thu hồi mọi phiên và buộc đăng nhập lại. Phiên khách hàng hết hạn sau 2 giờ không hoạt động/tối đa 24 giờ và cho phép nhiều phiên đồng thời. |
| Danh mục sản phẩm/SKU theo cửa hàng phiên bản 1.3 — **Đang áp dụng** | Danh mục sản phẩm dùng chung chỉ có `DRAFT`, `PUBLISHED`, `DISCONTINUED`; chuyển đổi hợp lệ là `DRAFT → PUBLISHED`, `PUBLISHED → DRAFT`, `PUBLISHED → DISCONTINUED`, `DRAFT → DISCONTINUED`. `DISCONTINUED` là trạng thái kết thúc và không xuất bản lại trong MVP. Bật/tắt bán và hết tồn thuộc SKU theo cửa hàng, không thuộc danh mục dùng chung. |
| Kho | MVP chỉ quản lý tồn thành phẩm theo SKU; kho nâng cao và giá vốn thuộc Giai đoạn sau |
| Giá bán | Chỉ Quản trị viên tổng được thay đổi; đơn đã tạo giữ dữ liệu chốt |
| Khách tự hủy phiên bản 1.2 — **Đã được thay thế** | Khách không đăng nhập tự hủy sau khi tra cứu mã + số điện thoại. |
| Khách tự hủy phiên bản 1.3 — **Đang áp dụng** | Khách hàng có tài khoản tự hủy đơn thuộc quyền sở hữu khi ở Chờ xác nhận; khách không đăng nhập liên hệ cửa hàng và không có API tự hủy; thanh toán thành công sau khi hủy tạo đúng một Chờ hoàn. |
| Truy cập đơn không đăng nhập phiên bản 1.4 — **Đang áp dụng** | MVP không có trang/API công khai để khách không đăng nhập tự xem lại đơn; không có phiên/mã xác thực hoặc giới hạn tần suất riêng cho việc tra cứu. Khách không đăng nhập chỉ xem kết quả trong phiên tạo đơn rồi liên hệ cửa hàng; mã đơn + số điện thoại/email không cấp quyền truy cập website. |
| Thời hạn MoMo phiên bản 1.2 — **Đã được thay thế** | Khởi tạo trong 15 phút; sau khởi tạo giữ đơn/tồn đến kết quả cuối hoặc hết hạn MoMo. Mốc cố định này không còn dùng làm thời hạn chung trong phiên bản 1.3. |
| Thời hạn thanh toán phiên bản 1.3 — **Đang áp dụng** | Tách `order_payment_deadline` và `provider_attempt_expires_at`; không tạo lần thanh toán mới sau hạn đơn, lần thanh toán hợp lệ trước hạn được xử lý đến hạn nhà cung cấp; thanh toán thành công sau khi đơn hết hạn tạo đúng một `PENDING_REFUND`, không phục hồi đơn hàng. |
| Nhiều lần thanh toán phiên bản 1.3 — **Đang áp dụng** | Một đơn hàng có thể có nhiều lần thanh toán; không tái sử dụng lần thanh toán `FAILED`/`EXPIRED`; lần thanh toán thành công đầu tiên được chọn nguyên tử làm lần thanh toán chính, các khoản thanh toán thành công dư tạo nghĩa vụ hoàn tiền riêng. |
| Nghĩa vụ hoàn tiền phiên bản 1.3 — **Đang áp dụng** | Nghĩa vụ hoàn tiền có vòng đời riêng; lần thanh toán nguồn vẫn ở `PAID`; mỗi sự kiện nghiệp vụ tạo nghĩa vụ không trùng lặp và tổng hoàn không vượt tiền thực thu. |
| Chỉ số chưa xác nhận | Tải hệ thống, thời gian hoạt động liên tục, SLA xác nhận/khiếu nại, thời hạn lưu nhật ký kiểm toán và độ chính xác tồn là Câu hỏi mở/Đề xuất |
| Nội bộ | Chỉ Quản trị viên tổng và Quản lý cửa hàng; sử dụng tài khoản cá nhân |
| Chuỗi | Không điều chuyển kho/tách đơn/tự phân đơn trong MVP |

# 25. Đề xuất không phải Yêu cầu bắt buộc

Các giá trị dưới đây từng được đề xuất nhưng chưa được khách hàng xác nhận. Chúng không được dùng làm tiêu chí nghiệm thu cho tới khi Câu hỏi mở tương ứng được đóng:

| Đề xuất | Câu hỏi mở liên quan |
|---|---|
| Quy mô 1.000 SKU, 50 người dùng đồng thời, 500 đơn/ngày, 10 cửa hàng | OQ-014 |
| Thời gian hoạt động liên tục 99,5% mỗi tháng | OQ-015 |
| 90% đơn đã thanh toán được xác nhận trong 15 phút | OQ-017 |
| Khách phản ánh sai/thiếu/hỏng trong 2 giờ | OQ-012 |
| Nhật ký kiểm toán lưu 24 tháng | OQ-013 |
| Độ chính xác tồn thành phẩm đạt 98% | OQ-016 |
| Giới hạn tần suất khách không đăng nhập tự hủy 5 yêu cầu/15 phút | **Đã được thay thế cùng OQ-021 vì không còn API khách không đăng nhập tự hủy** |
| p95 tải trang 3 giây, API 2 giây, giỏ hàng 2 giây, tạo đơn 3 giây | OQ-032 đến OQ-034 |

Lưu ý: không có thời hạn 15 phút dùng chung cho thanh toán qua cổng. Giá trị `order_payment_deadline` còn mở tại OQ-024; `provider_attempt_expires_at` lấy theo từng lần thanh toán/nhà cung cấp. Đề xuất “cửa hàng xác nhận đơn trong 15 phút” thuộc OQ-017 và không phải thời hạn thanh toán.

# 26. Ma trận năng lực nhà cung cấp VietQR ứng viên — Thông tin tham khảo, không phải Yêu cầu bắt buộc

Ma trận dưới đây hỗ trợ đóng OQ-022 đến OQ-026; không phải quyết định chọn nhà cung cấp. Trạng thái “Có” chỉ phản ánh năng lực công khai đã rà soát; mọi mục về hành vi biên, SLA, chi phí và mô hình đơn vị bán vẫn phải xác nhận bằng môi trường sandbox và hợp đồng. Dịch vụ chỉ sinh ảnh VietQR mà không có webhook/IPN được xác thực và API truy vấn không đạt phạm vi MVP.

| Tiêu chí | payOS | SePay Payment Gateway | Cần xác nhận trước khi khóa |
|---|---|---|---|
| Tạo yêu cầu thanh toán | Có — API tạo liên kết/yêu cầu thanh toán | Có — API khởi tạo thanh toán/đơn hàng | Kiểm thử hợp đồng tích hợp yêu cầu/phản hồi và tính chống trùng lặp |
| Sinh mã QR riêng cho đơn hàng | Có — mã QR/liên kết thanh toán gắn `orderCode`/liên kết thanh toán | Có — thanh toán theo hóa đơn/đơn hàng riêng | Tính duy nhất khi thử lại cùng lần thanh toán |
| Mã tham chiếu duy nhất từng lần thanh toán | Có `paymentLinkId` và `orderCode`; đơn vị bán phải bảo đảm ánh xạ lần thanh toán | Có mã tham chiếu hóa đơn/đơn hàng; đơn vị bán phải bảo đảm duy nhất | Kiểu dữ liệu, độ dài, tính duy nhất và quy tắc thử lại |
| Webhook/IPN được xác thực | Có cơ chế chữ ký/HMAC công khai | Có webhook/IPN với khóa bí mật/xác thực cấu hình được | Chuẩn hóa dữ liệu, xoay vòng khóa, cửa sổ chống phát lại và chính sách IP |
| Truy vấn theo mã tham chiếu | Có API lấy yêu cầu thanh toán theo ID/mã đơn | Có API truy vấn đơn hàng theo hóa đơn/mã tham chiếu | Tính nhất quán cuối cùng của trạng thái, giới hạn tần suất và chính sách truy vấn định kỳ |
| Trạng thái thành công/thất bại/hết hạn | Có trạng thái yêu cầu thanh toán; ánh xạ trạng thái kết thúc cần kiểm thử hợp đồng | Có trạng thái cổng thanh toán; ánh xạ trạng thái kết thúc cần kiểm thử hợp đồng | Ánh xạ chính xác sang `PAID`/`FAILED`/`EXPIRED` tại OQ-023 |
| Thử lại webhook | Có công bố thử lại khi điểm cuối nhận lỗi | Có cơ chế webhook; chính sách thử lại chi tiết cần xác nhận | Lịch thử lại, điều kiện xác nhận đã nhận và thời gian lưu sự kiện |
| Chống trùng lặp (Idempotency) | Hệ thống đơn vị bán vẫn phải chống trùng lặp theo sự kiện/mã tham chiếu nhà cung cấp | Hệ thống đơn vị bán vẫn phải chống trùng lặp theo sự kiện/mã tham chiếu nhà cung cấp | Nhà cung cấp có hỗ trợ khóa chống trùng lặp khi khởi tạo/truy vấn hay không |
| Khớp đơn vị bán, số tiền, loại tiền tệ, mã tham chiếu | Dữ liệu truyền tải/API có các trường đối chiếu cốt lõi; cần kiểm thử ngữ cảnh đơn vị bán | Dữ liệu truyền tải/API có thông tin đơn/giao dịch và các trường đối chiếu cốt lõi; cần kiểm thử ngữ cảnh đơn vị bán | Trường định danh đơn vị bán chính thức và loại tiền tệ hỗ trợ |
| Môi trường thử nghiệm (Sandbox) | Có môi trường/tài liệu thử nghiệm; độ tương đồng với môi trường chính thức cần xác nhận | Có môi trường thử nghiệm | Kiểm thử phản hồi trễ/lặp/sai chữ ký/sai số tiền/quá thời gian chờ/lỗi 5xx |
| Quyết toán và đối soát | Có dữ liệu giao dịch/đối soát; quy trình hợp đồng chưa khóa | Có dữ liệu giao dịch/đối soát; quy trình hợp đồng chưa khóa | Giờ chốt sổ, chu kỳ quyết toán, tệp/API đối soát, xử lý lệch |
| Chi phí tích hợp/phí giao dịch | Chưa khóa; phụ thuộc gói/hợp đồng hiện hành | Có bảng giá công khai theo phương thức/gói nhưng hợp đồng thực tế chưa khóa | Tổng chi phí, VAT, phí tối thiểu, phí hoàn tiền/đối soát |
| Thời gian kích hoạt ban đầu | Công bố kích hoạt nhanh; chưa đủ làm cam kết | Công bố kích hoạt nhanh; chưa đủ làm cam kết | Xác minh doanh nghiệp (KYC), ký hợp đồng, cấp thông tin xác thực chính thức và thời gian chờ |
| Ngân hàng/tài khoản đơn vị bán | Có hỗ trợ luồng nhận tiền ngân hàng; danh sách/tài khoản thực tế cần xác nhận | Công bố hỗ trợ nhiều ngân hàng; tài khoản thực tế cần xác nhận | Ngân hàng nhận, tên pháp nhân, tài khoản quyết toán và hạn mức |
| Nhiều cửa hàng trong tương lai | Chưa xác nhận mô hình đơn vị bán/đơn vị phụ/định tuyến cửa hàng | Chưa xác nhận mô hình đơn vị bán/kênh/định tuyến cửa hàng | Một hay nhiều đơn vị bán, tách biệt thông tin xác thực, quyết toán và báo cáo theo cửa hàng |

Nguồn công khai tham khảo tại thời điểm 2026-08-06: [payOS Developer](https://payos.vn/docs/), [payOS](https://payos.vn/), [SePay Developer](https://developer.sepay.vn/), [SePay](https://sepay.vn/). Năng lực đáp ứng và điều khoản thương mại có thể thay đổi; kết quả thử nghiệm sandbox và hợp đồng là căn cứ cuối cùng.
