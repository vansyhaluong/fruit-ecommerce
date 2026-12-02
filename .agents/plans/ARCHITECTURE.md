# Thiết kế kiến trúc v0.2

**Trạng thái:** Architecture Baseline v0.2 — cập nhật theo cấu trúc Monorepo (`frontend/` Next.js 16 + `backend/` Laravel Modular Monolith API), đặt chung Storefront/Customer/Admin UI trong `frontend/`, đồng bộ `REQUIREMENT.md` v1.6 và làm rõ trạng thái artifact database hiện tại trong repo  
**Baseline:** `.agents/plans/REQUIREMENT.md` v1.6, không sửa trong tài liệu này  
**Bối cảnh công nghệ:** Monorepo gồm `frontend/` (Next.js 16, React 19, TypeScript, Tailwind CSS 4) + `backend/` (Laravel Modular Monolith API) + MariaDB 10.11.15  
**Phạm vi:** MVP một cửa hàng khi go-live, dữ liệu và quyền giữ `store scope` để mở rộng chuỗi  
**Ngôn ngữ tài liệu:** Tiếng Việt; technical terms và identifiers được giữ nguyên khi cần.

## 0. Tóm tắt quyết định kiến trúc

**Khuyến nghị:** xây dựng hệ thống theo mô hình **Monorepo tách lớp Frontend/Backend**:

- **`frontend/` (Next.js 16 App Router):** phục vụ toàn bộ giao diện web gồm Storefront, Customer account và Staff/Admin back office trong một Next.js application (tách route group/layout rõ ràng). Frontend chỉ chịu trách nhiệm presentation, SEO/SSR, điều hướng và gọi Backend qua hợp đồng HTTP/JSON API có type rõ ràng; không kết nối trực tiếp database và không chứa business invariant cốt lõi.
- **`backend/` (Laravel Modular Monolith API):** chứa toàn bộ domain module, business rules, authorization/store scope và dùng một database MariaDB 10.11.15 làm nguồn sự thật nghiệp vụ. Toàn bộ backend module cùng nằm trong một Laravel application và được triển khai như một backend deployment unit. Web API, Queue worker và Scheduler có thể chạy thành các process riêng nhưng dùng chung codebase và release artifact; business module không được triển khai độc lập thành microservice. External Provider được cô lập bằng port/Adapter; background Job dùng Queue; Outbox dùng để phát hành side effect sau commit.

Kiến trúc này giữ Transaction cốt lõi trong một database MariaDB, tách biệt rõ trải nghiệm UI hiện đại trên Next.js với domain core trên Laravel, không cần distributed transaction, không event-source toàn hệ thống và không tạo ranh giới microservice trước khi có bằng chứng về tải hoặc ownership vận hành.

**Theo baseline (`REQUIREMENT.md` v1.6):** guest checkout vẫn hoạt động; guest order có `customer_account_id = NULL`; không có public guest order lookup; order code không phải credential; account ownership chỉ dựa trên `customer_account_id`; không có self-service password reset hay recovery email trong MVP (chỉ có customer đổi mật khẩu hiện tại và Global Admin reset có audit); nhân viên/Admin xử lý order qua back office theo quyền.

**Đang chờ quyết định:** các giá trị tải, uptime, Provider, timeout, Rate Limit và chính sách Session chưa được chốt không được coi là capacity hoặc SLA cuối. Chúng đi qua configuration profile và ADR đang chờ quyết định.

## 1. Tổng quan kiến trúc

```text
Browser
  │ HTTPS
  ▼
Reverse Proxy / TLS (same-site routing)
  ├─ / (Storefront, Customer account, Staff/Admin UI) ──► Next.js 16 (`frontend/`)
  │                                                          │ SSR / RSC / Client API calls (cookie + CSRF)
  └─ /api/* , /webhooks/* ──────────────────────────────► Laravel HTTP/API Layer (`backend/`)
                                                             │
                                                         Application services / policies
                                                             │
                                                     ┌───────┴────────────────────────────────────────┐
                                                     │ Modular domain core (`backend/`)               │
                                                     │ Identity  Store  Catalog  Cart/Checkout        │
                                                     │ Order     Inventory  Promotion  Payment        │
                                                     │ Delivery  Refund  VAT  Support  Reporting      │
                                                     └───────┬────────────────────────────────────────┘
                                                             │
                                                         MariaDB 10.11.15
                                                             │
                                                     Queue + Scheduler + Outbox workers
                                                             │
                                                     External adapters: MoMo, VietQR, Google Maps, mail, object storage
```

### Cấu trúc Monorepo hiện tại và ranh giới triển khai

| Thư mục | Vai trò kiến trúc | Trạng thái hiện tại trong repo |
|---|---|---|
| `frontend/` | Next.js 16 (React 19, TypeScript, Tailwind CSS 4) — Storefront web, Customer account web và Staff/Admin back office | Đã khởi tạo Next.js 16 skeleton |
| `backend/` | Laravel Modular Monolith API, Queue worker, Scheduler và Laravel migrations cho MariaDB 10.11.15 | Đang trống; chờ khởi tạo Laravel project |
| `.agents/plans/` | Lưu tài liệu baseline `REQUIREMENT.md` (v1.6) và `ARCHITECTURE.md` (v0.2) | Đang giữ tại `.agents/plans/` theo quy ước workspace |
| `docs/` | Dành cho tài liệu thiết kế chi tiết (ADR/API contract/runbook) khi triển khai | Đang trống |

Frontend (`frontend/`) và Backend (`backend/`) là hai build/deployment unit phối hợp trong cùng monorepo theo hợp đồng API tường minh. Trong phạm vi `backend/`, toàn bộ business module được đóng gói trong một Laravel application và triển khai như một backend deployment unit (API process, Queue worker và Scheduler dùng chung codebase và release artifact). MariaDB là ranh giới Transaction cho state của order, inventory, promotion, payment ledger và refund obligation.

## 2. Bối cảnh hệ thống

| Actor/hệ thống | Kênh | Trách nhiệm |
|---|---|---|
| Customer guest | HTTPS (`frontend/` → `backend/` API) | Xem sản phẩm, cart, checkout, tạo order, chỉ xem kết quả trong context checkout hiện tại |
| Customer account | HTTPS (`frontend/` → `backend/` API) | Login, xem lịch sử account order, tự hủy theo ownership và tự đổi mật khẩu bằng mật khẩu hiện tại |
| Store Manager | HTTPS (`frontend/` Back office → `backend/` API) | Vận hành store được phân công, tìm/hỗ trợ order, vận hành catalog/store trong scope |
| Admin | HTTPS (`frontend/` Back office → `backend/` API) | Quản trị toàn hệ thống, permission, reset mật khẩu customer có audit, refund, audit, report và truy cập mọi store |
| MoMo | HTTPS callback/query (trực tiếp tới `backend/`) | Tạo/query payment, callback/IPN có chữ ký |
| VietQR Provider | HTTPS callback/query (trực tiếp tới `backend/`) | Payment request theo Provider, webhook/IPN đã xác thực và query; Provider đang chờ quyết định |
| Google Maps | HTTPS (từ `backend/`; autocomplete UI nếu dùng phải xác thực lại tọa độ/khoảng cách ở `backend/`) | Chuẩn hóa địa chỉ và tính khoảng cách |
| Mail Provider | HTTPS/SMTP (từ `backend/`) | Email vận hành/thông báo khi được bật (không dùng cho password recovery trong MVP Phase 2); Provider đang chờ quyết định |
| Object storage | HTTPS/S3-compatible | Hình ảnh sản phẩm, file export và file vận hành riêng tư |

Không có actor hoặc endpoint public nào cho guest order lookup. Guest support là quy trình liên hệ đi vào back office đã Authentication; đây không phải guest API. Payment webhook/IPN luôn đi trực tiếp tới `backend/`, không phụ thuộc vào Next.js frontend.

## 3. Ranh giới Container/Component

### Container

1. **Next.js web application (`frontend/`):** phục vụ Storefront web, Customer account web và Staff/Admin back office (tổ chức theo route group/layout riêng, ví dụ `(storefront)`, `(account)`, `(admin)`). Xử lý SSR/SEO, metadata, 301 redirect slug cũ theo dữ liệu từ backend, UI state và gọi Laravel API. Không giữ secret của Payment Provider/DB và không tự quyết định business rule.
2. **Laravel API application (`backend/`):** HTTP JSON API route, webhook/IPN route, controller, validation, policy, application Service và JSON response có scope hẹp.
3. **Laravel Queue worker (`backend/`):** tạo/query payment, phân phối Outbox, hết hạn, notification, export và reconciliation Job.
4. **Laravel Scheduler (`backend/`):** phát hành Job định kỳ và kiểm tra sức khỏe hệ thống.
5. **MariaDB:** nguồn sự thật Transaction và các truy vấn đọc phục vụ vận hành; chỉ `backend/` được phép kết nối trực tiếp.
6. **Object storage:** media và file sinh ra; local filesystem chỉ là mặc định cho development.
7. **External system:** Payment Provider, Maps và mail, chỉ được truy cập qua Adapter ở `backend/`.

### Quy tắc Component

- `frontend/` chỉ giao tiếp với `backend/` qua hợp đồng HTTP/JSON API có schema/type rõ ràng; không truy cập trực tiếp database, Queue hay internal storage của `backend/`.
- Route Staff/Admin back office trong `frontend/` phải tách layout, navigation, API client và auth guard UI khỏi Storefront; tuy nhiên mọi kiểm tra quyền và `store scope` bắt buộc thực thi ở `backend/` (UI guard chỉ mang tính trải nghiệm, không phải ranh giới bảo mật).
- Controller trong `backend/` chỉ orchestration tại ranh giới HTTP; quyết định nghiệp vụ nằm trong application/Domain Service.
- Eloquent model biểu diễn persistence và relationship nhưng không trở thành business API dùng chung giữa các module.
- Mỗi module trong `backend/` sở hữu các table của mình và cung cấp application command, query cùng các Domain contract nhỏ.
- Ghi dữ liệu giữa các module được thực hiện qua application Service sở hữu use case đó.
- Domain Event là tín hiệu tích hợp cho Outbox, không thay thế state model dựa trên Transaction.

## 4. Ranh giới module trong Laravel (`backend/`)

| Module | Sở hữu | Trách nhiệm chính |
|---|---|---|
| `SharedKernel` | ID, money, clock, result/error type, idempotency, Outbox primitive | Chỉ cung cấp primitive kỹ thuật/Domain ổn định |
| `IdentityAccess` | customer account, staff account, Session (các trường/bảng recovery giữ unused/reserved theo baseline) | Authentication, state, đổi mật khẩu, Global Admin reset có audit, thu hồi Session theo `security_version` |
| `Store` | store, assignment, service area, operating window, delivery setting | Cấu hình store và phân giải scope |
| `Catalog` | catalog toàn cục, category, metadata mùa vụ, tham chiếu media | Tìm sản phẩm và quản lý vòng đời catalog |
| `StoreCatalog` | Store–SKU, price, sellable state, `safety_stock_quantity`, `low_stock_threshold` | `safety_stock_quantity` là tồn an toàn dùng trong công thức available; `low_stock_threshold` là ngưỡng cảnh báo tồn thấp và không tham gia công thức |
| `CartCheckout` | cart line và checkout context | Validation cart, báo giá và orchestration checkout |
| `Order` | order, order item, vòng đời order, customer Snapshot | State order và các fact do order sở hữu |
| `Inventory` | stock ledger, reservation, số lượng physical/available | Reservation, commit, release và reconciliation nguyên tử |
| `Promotion` | campaign, coupon definition, usage reservation và consumption | Eligibility và reservation/consumption/release quota |
| `Payment` | payment attempt, payment ledger, Provider profile, callback record | Vòng đời payment trung lập Provider và reconciliation |
| `Refund` | refund obligation và record phê duyệt/thực hiện | Luồng refund thủ công và financial audit |
| `Delivery` | delivery Snapshot, delivery attempt và lịch sử giao, luồng Xanh SM thủ công, delivery status | Vận hành giao trong ngày, retry giao và bảo toàn lịch sử attempt |
| `VAT` | VAT request Snapshot và kết quả hóa đơn bên ngoài | Thu thập VAT và ghi nhận kết quả hóa đơn |
| `SupportBackoffice` | Luồng support, chỉnh sửa guest order được phép và complaint outcome | Tìm kiếm nội bộ, xác minh, cập nhật, hủy; lưu complaint outcome sau trao đổi ngoài hệ thống và orchestration sang Inventory/Delivery/Refund khi cần |
| `Notification` | notification intent qua `outbox_events`; delivery history riêng chưa có trong schema hiện tại | Email và thông báo vận hành; không giả định đã có bảng notification delivery |
| `Media` | `product_media` và storage reference; metadata generic/private file chưa có bảng riêng | Hình ảnh sản phẩm, file riêng tư và export theo capability hiện có; phần metadata durable còn Pending Decision |
| `Reporting` | read query, export Job và `outbox_events` cho side effect | Dashboard, reconciliation và export theo scope; schema hiện tại chưa có download record |
| `AuditObservability` | `audit_logs`, correlation ID và operational Event | Audit, log, metric và alert; `outbox_events` là persistence primitive dùng chung cho side effect |

`CartCheckout` là module orchestration ở tầng application. Module này không sở hữu nguồn sự thật của order, inventory hoặc promotion; các module tương ứng sở hữu thao tác ghi và invariant của mình.

## 5. Quy tắc dependency giữa các module

```text
SharedKernel
  <- tất cả module

IdentityAccess -> Store
Catalog -> Media
StoreCatalog -> Catalog, Store
CartCheckout -> IdentityAccess, Store, Catalog, StoreCatalog, Promotion, Inventory, Order, Payment, VAT
SupportBackoffice -> IdentityAccess, Store, Order, Inventory, Promotion, Payment, Delivery, Refund
Order -> IdentityAccess, Store
Inventory -> StoreCatalog, Order
Promotion -> Store, Order
Payment -> Order, Store
Refund -> Order, Payment
Delivery -> Order, Store
Reporting -> read contract từ các business module
Notification -> IdentityAccess, Order, Payment, Refund
```

Quy tắc:

- Không module nào được đọc private table của module khác như một public contract.
- `Payment` không phụ thuộc vào MoMo hoặc VietQR Adapter cụ thể trong Domain code.
- `Order` không gọi HTTP, Queue hoặc Provider code bên trong Transaction.
- `Reporting` có thể dùng SQL join chỉ-đọc hoặc read model rõ ràng nhưng không được mutate business table.
- `SharedKernel` không được import business module.
- Circular dependency phải được giải quyết qua application port hoặc orchestration module, không dùng service-locator call.

## 6. Luồng request cho storefront/admin (`frontend/` ↔ `backend/`)

### Sản phẩm và checkout trên storefront

1. HTTPS request từ Browser vào Next.js (`frontend/`), hoặc client-side/SSR request gọi tới Laravel API (`backend/`) đi qua route Middleware, correlation của request và các kiểm soát abuse public.
2. Next.js render SSR/RSC (cho SEO, metadata, đường dẫn tĩnh và chuyển hướng 301 khi slug cũ theo chỉ dẫn từ Catalog API) và gọi Laravel API bằng contract có scope hẹp.
3. Controller ở `backend/` validation input và gọi query/application Service.
4. Service phân giải store context, visibility của catalog, state Store–SKU và price.
5. `backend/` trả JSON response có scope hẹp; `frontend/` chỉ render từ dữ liệu máy chủ trả về.
6. Không endpoint storefront hoặc route Next.js nào nhận order code cùng phone/email để load guest order.

### Luồng Checkout

1. Load và validation cart từ `backend/` (không tin giá/tồn/tổng tiền tính ở client).
2. Chuẩn hóa address qua Maps port ở `backend/` bên ngoài database Transaction (nếu `frontend/` dùng Maps autocomplete thì tọa độ/quãng đường vẫn phải được `backend/` kiểm chứng lại).
3. Tính delivery quote từ cấu hình store có version tại `backend/`.
4. Tính lại price, promotion và availability ngay trước commit.
5. Chạy MariaDB Transaction cốt lõi được mô tả ở mục 9.
6. Commit, phát hành Outbox message và bắt đầu xử lý payment attempt.
7. Chỉ hiển thị result vừa tạo trên `frontend/` dựa trên checkout context hiện tại lấy từ `backend/` (gắn chặt với session/context checkout hiện hành, không lưu token truy cập đơn dài hạn trong URL hay `localStorage`); trạng thái thanh toán luôn đọc từ `backend/`, không tin return URL hay query params; truy cập về sau yêu cầu support hoặc account ownership.

### Admin/back office (nằm trong `frontend/` → `backend/` API)

1. Staff truy cập route group back office trong `frontend/` (tách layout/bundle khỏi Storefront); mọi API call đi tới endpoint nội bộ trên `backend/`.
2. `backend/` Authentication staff guard và load actor state.
3. Phân giải store scope được phân công ở server-side.
4. Authorization Action và chỉ query các row đúng scope.
5. Thực thi application command với Transaction và Idempotency khi áp dụng.
6. Ghi audit record và trả về JSON result đã redacted cho `frontend/`.

## 7. Kiến trúc Authentication/Session (`frontend/` ↔ `backend/`)

- Dùng Laravel guard và policy riêng cho account `customer` và `staff` ở `backend/`.
- Giao tiếp xác thực giữa `frontend/` (Next.js) và `backend/` (Laravel API) dùng **stateful server-side Session cookie** (mô hình Laravel Sanctum SPA / same-site Reverse Proxy) với cookie `Secure`, `HttpOnly`, `SameSite=Lax`; không lưu long-lived bearer token trong `localStorage` để giảm rủi ro XSS.
- Khi Next.js SSR/RSC gọi `backend/` thay mặt người dùng đã đăng nhập, server component phải forward cookie có kiểm soát (allowlist header) và bắt buộc tắt cache (`no-store` / dynamic) cho mọi response phụ thuộc phiên.
- Database Session storage (`sessions`) sẽ do Laravel migration/driver cung cấp khi khởi tạo `backend/` (hoặc chốt driver khác rõ ràng); Session driver dựa trên Cache là tùy chọn về sau.
- Lưu account state và security/session version trên account. Protected request tại `backend/` kiểm tra cả Session lẫn account state/version hiện tại.
- Đổi password, Global Admin reset, `DISABLED` và `UNDER_DISPUTE` làm tăng security/session version và invalidate Session hiện có sau commit.
- `TEMPORARILY_LOCKED` chặn login mới theo cấu hình nhưng không revoke Session hiện có chỉ vì login thất bại.
- Theo `REQUIREMENT.md` v1.6 (Phase 2), không có recovery-email verification hoặc public self-service password reset. Existing recovery fields/token table trong schema baseline được giữ unused/reserved; IdentityAccess không dùng chúng trong MVP.
- Kiến trúc này không bổ sung SMS/Zalo OTP.
- Guest checkout dùng cart session thông thường và checkout context ngắn hạn gắn với phiên hiện tại để hoàn tất request. Không có guest lookup Session, guest access token, URL query token hoặc credential persistent để mở lại order.
- Checkout result context hiện tại là presentation state tạm thời do máy chủ kiểm soát, không phải cơ chế Authorization. Context này không thể load order khác và hết hạn cùng checkout context.

## 8. Kiến trúc Authorization và store scope

Authorization có hai lớp:

1. **Capability/policy:** actor được phép thực hiện operation: Admin, Store Manager được phân công, customer owner hoặc system worker.
2. **Data scope:** row mục tiêu thuộc store được phép hoặc customer account hiện tại.

`StoreScopeResolver` phân giải các store ID được phép từ staff actor đã Authentication ở server. Query của Store Manager không có scope tường minh sẽ bị từ chối tại application Service và Repository method. Admin có thể dùng mọi store qua global scope tường minh. Lịch sử order và cancellation của customer luôn filter theo `customer_account_id`; phone/email Snapshot không bao giờ cấp ownership.

Scope check được lặp lại bên trong Transaction khi mutate để ngăn race giữa lúc kiểm tra và lúc sử dụng. Back office support chỉ có thể tìm và xử lý guest order qua staff scope đã Authentication và permission check.

## 9. Kiến trúc Transaction của checkout/order

Transaction cốt lõi là MariaDB Transaction và chỉ chứa thao tác database nội bộ:

1. Lock các inventory row liên quan theo `store_sku_id` theo thứ tự identity xác định.
2. Revalidate store open state, service area, price version, cart quantity và available inventory.
3. Validation và reservation promotion quota bằng unique order/promotion business key.
4. Tạo order cùng item, price, delivery và receiver Snapshot bất biến.
5. Đặt `customer_account_id` của guest thành `NULL`; account checkout chỉ dùng account ID đã Authentication.
6. Tạo inventory reservation row và payment attempt ở `INITIATED`.
7. Tạo Outbox record cho tạo payment, notification và lập lịch expiry.
8. Commit một lần.

External call tới Maps, MoMo, VietQR, mail hoặc object storage không bao giờ thực thi khi Transaction này đang mở. Nếu Transaction thất bại, không order, reservation, promotion hold hoặc attempt nào được nhìn thấy.

Checkout application Service trả về order/result reference cho request hiện tại. Service này không tạo guest access credential có thể tái sử dụng.

## 10. Kiến trúc concurrency/reservation của Inventory

- `store_sku_id` là business identity và persistence identity chính của inventory balance, reservation và inventory transaction.
- `store_id` và `sku_id` được suy ra qua quan hệ Store–SKU; không lặp hai cột này trên các bảng inventory/reservation/transaction nếu không có lý do được ghi rõ cho audit hoặc read projection.
- `on_hand_quantity`, `reserved_quantity` và `available_quantity` được biểu diễn bằng inventory aggregate; `inventory_transactions` là Ledger bất biến của các movement. Hai giá trị trên `store_skus` độc lập: `safety_stock_quantity` được trừ trong công thức `available_quantity`, còn `low_stock_threshold` chỉ là ngưỡng vận hành/cảnh báo và không tham gia công thức.
- Công thức bắt buộc là `available_quantity = on_hand_quantity - reserved_quantity - safety_stock_quantity`. `available_quantity` không được lưu thành column và không được dùng `low_stock_threshold` để thay thế `safety_stock_quantity`.
- Reservation có unique key do order sở hữu và các state như active, committed, released. Tên chính xác vẫn là chi tiết triển khai để review.
- Reservation, release và commit là các command Idempotency trong MariaDB Transaction.
- Row lock được lấy theo thứ tự xác định để giảm deadlock. Deadlock/serialization failure chỉ được Retry ở application boundary với policy có giới hạn và có cấu hình.
- Khi checkout: lock record theo `store_sku_id`, kiểm tra quan hệ `order_item_id`–`store_sku_id`–`orders.store_id`, rồi tăng reserved quantity nguyên tử trong MariaDB Transaction sau khi kiểm tra `available_quantity = on_hand_quantity - reserved_quantity - safety_stock_quantity`.
- Khi store xác nhận: chuyển reservation thành deduction chính thức trong một Transaction và ghi Ledger.
- Khi cancellation/expiry trước preparation: release một lần và ghi Ledger.
- Không gọi stock tới external service. Available inventory cuối cùng luôn được quyết định nguyên tử tại MariaDB Transaction và không được Cache để quyết định Authorization hoặc availability.

## 11. Kiến trúc reservation của Promotion

Promotion sở hữu coupon definition, cấu hình eligibility và usage counter/reservation. Khi tạo order:

- validation một percentage coupon hợp lệ;
- lock coupon usage row hoặc counter tương đương;
- bảo đảm limit toàn cục và theo phone;
- tạo unique reservation gắn với order;
- tính và Snapshot discount trước delivery fee.

Payment thành công sẽ consume reservation. Order expiry hoặc store rejection sẽ release reservation. Customer self-cancellation tuân theo baseline và không tự động trả lại usage. Mọi path dùng unique business operation key và an toàn khi Retry.

Giá trị limit và ngưỡng vận hành là configuration, không phải source constant.

## 12. Trừu tượng hóa Payment Provider

`PaymentGateway` là port do `Payment` sở hữu, với các operation tương đương về mặt khái niệm:

- tạo payment request cho attempt đã tồn tại;
- query Provider reference đã tồn tại;
- xác minh tính Authenticity của Callback và chuẩn hóa Provider Event;
- map Provider status sang các attempt state dùng chung;
- cung cấp expiry và semantics Retry của Provider.

Port nhận request trung lập với Provider gồm merchant context, order reference, attempt reference, amount, currency và Idempotency key. Port trả về result trung lập với Provider cùng metadata của Provider. Field riêng của Provider được lưu trong provider payload store đã redacted để phục vụ audit và reconciliation.

Cấu hình Provider profile gồm provider code, operation được bật, merchant context, deadline policy, callback route identity và contract version. Secret được inject qua secret management, không lưu plaintext trong profile.

## 13. Ranh giới MoMo Adapter

`MoMoGatewayAdapter` là component duy nhất biết cách ký MoMo request, cấu trúc endpoint, map result, parse Callback và semantics của MoMo reference. Adapter này implement port `PaymentGateway` dùng chung.

Adapter phải:

- ký outbound request bằng Secret riêng của từng Environment;
- xác minh Callback signature và merchant context;
- chuẩn hóa callback/query thành Event trung lập với Provider;
- giữ Provider reference gốc và raw event metadata sau khi redacted;
- không bao giờ cập nhật trực tiếp order hoặc inventory.

MoMo credential, endpoint và sandbox/production profile là Deployment configuration. Không hard-code MoMo TTL hoặc SLA ngoài Provider contract được phê duyệt sau này.

## 14. Ranh giới VietQR Adapter — Provider chưa khóa

`VietQrGatewayAdapter` là port implementation được chọn bằng configuration sau khi OQ-022–OQ-026 được đóng. Application không phụ thuộc trực tiếp vào payOS, SePay hoặc candidate khác.

Adapter contract test phải chứng minh việc tạo payment request, Webhook/IPN đã Authentication, query, đối chiếu amount/reference, expiry, Retry và behavior reconciliation. Cho tới khi Provider được chọn:

- capability riêng của Provider là `Pending Decision`;
- development chỉ có thể dùng test double hoặc sandbox profile;
- không nhúng assumption của production Provider vào `Payment` hoặc `Order`;
- application có thể fail closed khi thiếu capability bắt buộc của Provider.

## 15. Kiến trúc Callback/query/Idempotency

### Luồng Callback

1. Nhận raw request và gán correlation ID.
2. Authentication signature/Secret và validation Provider, merchant, reference, amount, currency, status.
3. Ghi callback receipt với unique Provider event key.
4. Trong Transaction ngắn, lock payment attempt, áp dụng Event đã chuẩn hóa và tạo Outbox follow-up nếu cần business effect.
5. Chỉ trả acknowledgement cho Provider sau khi receipt đã durable; Event lặp trả về cùng business outcome.

### Luồng Query

Khi Callback bị thiếu, chậm hoặc không rõ, query Job dùng Provider reference. Technical timeout không phải `FAILED` hoặc `EXPIRED`. Query result đi qua cùng Idempotent state transition Service như Callback.

### Idempotency

Idempotency tồn tại ở nhiều lớp:

- request Idempotency key cho order cancellation và tạo payment attempt;
- unique order/promotion/inventory business key;
- Provider event key và Provider reference;
- refund obligation business key;
- Outbox message ID và Job unique key.

Idempotency record lưu operation result hoặc durable state reference, không lưu guest credential có thời hạn dài.

### Invariant của primary payment attempt

- Một order có thể có nhiều payment attempt; mỗi attempt phải thuộc đúng order đó.
- Khi một attempt chuyển sang `PAID`, hệ thống phải atomically chọn attempt `PAID` đầu tiên làm `orders.primary_payment_attempt_id` trong Transaction có lock và kiểm tra lại cùng order.
- Callback, query và Retry không được thay đổi `orders.primary_payment_attempt_id` sau khi primary đã được chọn.
- Payment attempt `PAID` đến sau primary là excess collection; khoản dư không được cộng vào số tiền của order.
- Mỗi khoản thu dư phải tạo đúng một refund obligation bằng unique business key gắn với payment attempt/khoản thu dư đó.
- Việc chọn primary, ghi excess collection và tạo refund obligation phải Idempotency khi Callback/query/retry lặp hoặc đến không đúng thứ tự.

## 16. Kiến trúc Refund

Refund là một obligation aggregate riêng. Payment attempt `PAID` vẫn giữ `PAID`; refund obligation có lifecycle và breakdown amount riêng.

- Cancellation, late payment và payment attempt trả dư tạo obligation theo Transaction và Idempotency.
- Hệ thống validation tổng amount có thể refund không vượt actual collected amount.
- Admin phê duyệt và ghi nhận việc thực hiện thủ công bên ngoài hệ thống, gồm transaction code hoặc evidence reference.
- Store Manager có thể đề xuất khi baseline cho phép nhưng không vượt qua ranh giới phê duyệt chỉ dành cho Admin.
- Partial refund tách riêng merchandise amount và delivery-fee amount.
- Hệ quả VAT/invoice vẫn là quy trình accounting bên ngoài, với outcome được ghi nhận.

MVP không giả định có Provider refund API. Capability refund của Provider trong tương lai sẽ là Adapter operation và ADR mới, không thay đổi payment attempt state.

## 16.1. Delivery attempt và lịch sử giao

`Delivery` phải quản lý nhiều delivery attempt theo một order, vẫn theo mô hình Xanh SM thủ công và không bổ sung API integration.

- Một order có thể có delivery attempt đầu tiên và các attempt giao lại.
- Khi giao thất bại, SupportBackoffice/Store Manager có quyền phù hợp có thể tạo attempt giao lại theo policy vận hành; không overwrite attempt cũ.
- Mỗi attempt phải lưu `attempt_number`, status, trip/reference nếu có, các timestamp chính và failure/retry information.
- Lịch sử attempt là append-only về mặt nghiệp vụ: status và kết quả được cập nhật theo transition hợp lệ, nhưng một attempt mới luôn có record riêng.
- Chi phí giao, outcome giao và các tác động Inventory/Refund liên quan được orchestration qua application Service và ghi audit.
- Xanh SM vẫn được đặt và cập nhật thủ công bên ngoài hệ thống; không tạo API integration hoặc driver tự động trong MVP.

## 17. Job nền/Scheduler

Các Job ban đầu:

- dispatch Outbox message;
- tạo/query payment attempt;
- reconciliation payment attempt không rõ;
- kiểm tra và expire order đủ điều kiện theo `order_payment_deadline`;
- release inventory và promotion reservation theo Idempotency;
- gửi notification vận hành (không có email/job password recovery trong MVP Phase 2);
- tạo report/export;
- health-check Provider profile và storage;
- Retry workflow refund evidence/notification thất bại khi áp dụng.

Scheduler chỉ dispatch Job; business transition được thực thi qua application Service. Job phải an toàn khi Retry, có số attempt giới hạn, backoff và đường review cho dead-letter/failed-job. Capacity OQ-014 và polling/rate policy của Provider tại OQ-023 vẫn là input.

Job expire order không được expire order chỉ vì đã qua `order_payment_deadline`. Scheduler phải mở Transaction, lock order, đọc lại state hiện tại và kiểm tra lại các điều kiện sau:

1. Đã qua `order_payment_deadline`.
2. Chưa có primary payment attempt ở `PAID`.
3. Không còn payment attempt hợp lệ được tạo trước deadline vẫn đang được Provider xử lý tới `provider_attempt_expires_at`.

Chỉ khi cả ba điều kiện đúng, Job mới chuyển order sang `EXPIRED`, release reservation và xử lý các side effect liên quan theo Idempotency. Nếu không đủ điều kiện, Transaction không đổi state; Scheduler để Callback/query hoặc lần kiểm tra sau tiếp tục xử lý.

## 18. Chiến lược Outbox/Retry

Theo Architecture, Outbox table phải được ghi trong cùng Transaction với state change cần side effect. Current Database candidate chưa có `outbox_events`; vì vậy đây là persistence gap, không được thay bằng external call trong Transaction. Khi Outbox persistence được chốt, Dispatcher sẽ claim pending row bằng lock ngắn, publish/execute Action rồi đánh dấu Outbox row là delivered.

- Delivery là at-least-once; consumer phải Idempotency.
- Claim lease, retry count, backoff và dead-letter threshold là configuration.
- Provider call không bao giờ thực hiện bên trong business Transaction khởi phát.
- Outbox Action thất bại để lại durable intent cho Retry và phát operational alert sau khi vượt threshold.
- Outbox không phải global event store và không dùng để tái dựng toàn bộ aggregate state.

## 19. Kiến trúc lưu trữ file/image

- Product image hiện được map vào `product_media`; bảng này lưu `storage_reference`, `media_type`, `processing_status`, metadata an toàn và thứ tự hiển thị. Object storage lưu binary content; database chỉ lưu metadata/reference. Khi hiển thị qua `next/image` ở `frontend/`, chỉ cho phép `remotePatterns` từ domain object storage/CDN đã cấu hình rõ.
- Admin/support file và export file dùng private storage, download phải qua Authorization. Schema hiện tại chưa có bảng metadata generic cho private file/export; việc cần durable metadata/download record là Pending Decision của Detailed Design, không được giả định là đã tồn tại.
- Upload được validation theo MIME/extension/size, chuẩn hóa về image format an toàn và có thể scan trước khi publish.
- Local disk được phép dùng trong development; staging/production nên dùng object storage có version sau khi Deployment được review.
- File không bao giờ được dùng làm payment evidence cho luồng manual-transfer đã Superseded.

## 20. Kiến trúc Password Management

Password management Phase 2 không phụ thuộc Notification/Mail, recovery email, reset link hoặc reset token. Customer authenticated đổi password bằng current password. Customer quên password được Global Admin reset qua internal endpoint; Store Manager không có quyền. Cả hai use case atomically cập nhật password hash + `security_version`, không phát hành session mới và audit không chứa credential.

Current Database Baseline vẫn chứa recovery-email fields và `password_reset_tokens`; chúng là unused/reserved capability, không phải active architecture và không được drop/alter chỉ vì MVP không sử dụng.

## 21. Kiến trúc Reporting/Export

MVP Reporting dùng read query trên MariaDB và Reporting Service có scope. Không cần data warehouse hoặc event-sourced projection.

- Report tài chính và vận hành query các fact bất biến từ order/payment/refund/inventory Ledger.
- Query của Store Manager được filter theo store scope; Admin có thể chọn mọi store.
- Export lớn chạy dưới dạng background Job, ghi private file và trả về reference theo cơ chế được chốt ở Detailed Design. Schema hiện tại chưa có bảng download record có expiry; không được mô tả tính năng này như một persistence capability đã có.
- Reconciliation report đối chiếu order, payment attempt, payment ledger, refund obligation và inventory ledger.
- OQ-035 giữ inventory aging ngoài Reporting active của MVP.

## 22. Kiến trúc Logging/Audit/Observability

- Application Log là structured JSON với request/job correlation ID, actor type, store scope, module, operation, latency và outcome.
- PII, credential, payment Secret và full address được redacted hoặc loại bỏ (mọi field dự phòng nhạy cảm như recovery token nếu tồn tại trong schema cũng tuyệt đối không được Log).
- Audit record là business/security fact append-only với actor, Action, target, before/after summary, reason, timestamp và correlation ID.
- Audit retention là configuration đang chờ OQ-013 và OQ-005; kiến trúc không hard-code 24 tháng.
- Metric bao phủ checkout failure, inventory conflict, Queue lag, Outbox backlog, payment Callback/query convergence, Provider error, refund backlog và backup health.
- Alert dựa trên threshold đã cấu hình, không dựa trên SLA chưa được phê duyệt.

## 23. Chiến lược Cache (Backend & Next.js Frontend) và quyết định về Redis

**Khuyến nghị cho MVP:** Redis không bắt buộc là hard dependency.

### Lựa chọn Cache/Queue/Session phía Backend (`backend/` Laravel)

- dùng Queue dựa trên MariaDB khi throughput ban đầu thấp;
- dùng Session dựa trên database nếu cần kiểm tra account/session version ngay lập tức;
- dùng Laravel config/route/event Cache để tối ưu khi Deployment (không dùng Laravel view Cache vì UI nằm ở Next.js);
- chỉ Cache cấu hình catalog/store có rủi ro thấp và có invalidation tường minh;
- không bao giờ dùng Cache làm nguồn sự thật cho inventory availability, payment status, Authorization hoặc ownership.

### Ranh giới Cache phía Frontend (`frontend/` Next.js 16)

Vì `frontend/next.config.ts` đang bật `cacheComponents: true` và `partialPrefetching: true`, cần tuân thủ ranh giới cache chặt chẽ:

- Chỉ cho phép cache/prerender/prefetch các thành phần công khai, không phụ thuộc phiên người dùng (layout khung, nội dung CMS, danh mục/sản phẩm đã `PUBLISHED`) kèm cơ chế revalidation tường minh khi catalog cập nhật.
- **Tuyệt đối không** dùng Next.js Cache / `cacheComponents` để quyết định hoặc lưu đệm: tồn khả dụng (`available_quantity`) lúc thêm giỏ/checkout, giỏ hàng, báo giá phí giao, trạng thái đơn hàng, trạng thái thanh toán, dữ liệu tài khoản khách hàng và toàn bộ route Admin/Back office (bắt buộc render dynamic / `no-store` và xác thực trực tiếp với `backend/`).

Redis trở thành candidate khi số liệu cho thấy Queue contention, volume Session đồng thời, yêu cầu cache hit hoặc scale target OQ-014 cần đến nó. Đây là `Pending Decision`, không phải assumption ẩn. Nếu bổ sung Redis về sau, phải giữ nguyên nguồn sự thật Transaction trên MariaDB và semantics Idempotency của Job.

## 24. Kiến trúc Backup/Recovery

Mục tiêu do baseline kiến trúc yêu cầu: **RPO ≤ 1 giờ, RTO ≤ 4 giờ**.

- MariaDB: full backup tự động cùng binlog/incremental capture theo chu kỳ để tổn thất có thể khôi phục theo point-in-time dưới một giờ.
- Backup được mã hóa, lưu tách khỏi primary host và được kiểm soát quyền truy cập.
- Object storage dùng versioning hoặc policy backup replicate riêng cho product media, export và private file.
- Recovery runbook khôi phục database, application release, secret/configuration reference và storage mapping theo đúng thứ tự dependency.
- Restore test được lập lịch và tạo bằng chứng RTO/RPO đo được; backup chưa từng restore thì chưa được coi là đã verify.
- Thời hạn lưu giữ vẫn là configuration đang chờ OQ-005.
- Nếu production cần availability cao hơn sau OQ-015, bổ sung database failover/read replica hoặc managed HA như một quyết định topology; không tách service trước khi có nhu cầu chứng minh được.

## 25. Topology triển khai

### Môi trường Development

`frontend/` (Next.js dev server), `backend/` (Laravel API, Queue worker và Scheduler) và MariaDB 10.11.15 chạy local hoặc trong một container composition nhỏ (có thể đi qua Reverse Proxy local hoặc CORS local cho dev). Dùng payment test double/sandbox, local media và mail catcher. Không dùng production Secret.

### Môi trường Staging

Reverse proxy/TLS định tuyến `/` → Next.js server (`frontend/`) và `/api/*`, `/webhooks/*` → Laravel API (`backend/`); MariaDB database, Queue worker và Scheduler riêng. Dùng credential sandbox của Provider đã cô lập, HTTPS, media tương thích object storage, mail sandbox và fixture store scope đã seed. Chạy contract (frontend ↔ backend + provider), concurrency, restore và security test tại đây.

### Môi trường Production MVP

Reverse proxy/TLS (cùng site/root domain) định tuyến:

- `/` (Storefront, Customer account, Staff/Admin UI) → **Next.js server process (`frontend/`)**;
- `/api/*` và `/webhooks/*` → **Laravel API process (`backend/`)** → **MariaDB**.

Một hoặc nhiều Queue worker và một Scheduler process dùng cùng backend release artifact của `backend/`. Frontend (`frontend/`) và Backend (`backend/`) được build/deploy theo phiên bản tương thích trong cùng monorepo; các business module bên trong `backend/` không tách thành microservice. Object storage và tích hợp mail/Provider là external. Database backup/binlog capture chạy độc lập. Tăng số web/API/worker process trước khi cân nhắc tách service.

*(Lưu ý CI/CD: cần duy trì workflow CI riêng theo path cho `frontend/**` và bổ sung workflow cho `backend/**` trong `.github/workflows/` khi khởi tạo Laravel.)*

Số instance, mức HA và uptime topology vẫn là configuration theo OQ-014/OQ-015.

## 26. Quản lý Secret/Configuration

Configuration được chia thành:

- **Secret:** Provider key, signing Secret, mail credential, database credential; được inject từ Environment/secret manager, không commit và không lưu plaintext trong business table.
- **Operational setting:** giờ hoạt động store, delivery formula, service area, deadline, Rate Limit và Session policy. Hiện schema map vào `store_settings.value_json` với `version`; typed validation, actor và effective time phải được bảo đảm ở application/audit hoặc chốt bổ sung trong Detailed Design, vì `store_settings` hiện chưa có các cột này.
- **Provider profile:** provider code, capability và contract mapping; chỉ chọn sau OQ-022–OQ-026.
- **Development default:** fixture non-production được đánh dấu rõ, không bao giờ trình bày như giá trị Requirement đã duyệt.

Cấu hình bắt buộc bị thiếu lúc runtime sẽ fail closed cho operation bị ảnh hưởng và tạo health check có thể xử lý. Không OQ value nào được âm thầm thay bằng constant hard-coded cuối cùng.

## 27. Ranh giới Security

- Public storefront (`frontend/`) chỉ được đọc dữ liệu catalog/storefront đã publish từ `backend/` và thực hiện checkout operation được phép; không bundle dữ liệu nhạy cảm hay code quản trị vào public bundle.
- Không tồn tại public route (ở cả Next.js lẫn Laravel), form, API, token hoặc lookup Session để đọc guest order.
- Account access được bảo vệ bằng customer Session cookie (`HttpOnly`, `Secure`, `SameSite`), account state, security/session version và ownership policy tại `backend/`.
- Staff access được bảo vệ bằng staff Session cookie, role capability, store scope ở server-side tại `backend/` và audit; kiểm tra quyền trên giao diện back office ở `frontend/` không bao giờ thay thế server-side authorization.
- Payment Callback/IPN endpoint nằm trực tiếp trên `backend/` và phải Authentication message của Provider trước khi đổi state; return URL trên `frontend/` hay query params không bao giờ quyết định payment hoặc order state.
- CSRF protection, CORS allowlist chặt chẽ theo origin của `frontend/`, secure cookie setting, password hashing, input validation, output escaping, request size control và Rate Limit được cấu hình theo từng Environment.
- Secret (payment signing key, DB credential, API key phía server) chỉ tồn tại ở `backend/` (không đặt trong biến `NEXT_PUBLIC_*` của `frontend/`) và không bao giờ được Log hoặc lưu plaintext (kể cả field dự phòng như recovery token nếu còn trong schema).
- File phải tuân theo visibility policy và Authorization; export URL không phải public permanent link.
- Database user tuân least privilege; chỉ `backend/` kết nối MariaDB và application code không dùng credential quản trị toàn cục.

## 28. Các Failure mode và chiến lược Recovery

| Failure | Hành vi kỳ vọng | Cách Recovery |
|---|---|---|
| Maps timeout | Checkout không thể hoàn tất delivery quote | Retry bên ngoài Transaction hoặc yêu cầu customer thử lại; không tạo order nếu quote chưa hợp lệ |
| Inventory race/deadlock | Một Transaction thắng; bên thua nhận availability result hoặc Retry có giới hạn | Retry Transaction an toàn; kiểm tra deadlock metric |
| Provider create timeout | Attempt vẫn không rõ, không chuyển thành failed | Query reference/Idempotency hiện có trước khi Retry |
| Missing/delayed Callback | Không chuyển sớm sang `FAILED`/`EXPIRED` | Query theo lịch và reconciliation |
| Invalid Callback | Không có payment/order side effect | Reject, audit và alert nếu lặp lại |
| Duplicate Callback/Job | Chỉ một state transition và một tập side effect | Unique key và Idempotent handler |
| Outbox failure | Business state vẫn committed; intent vẫn pending | Retry, review dead-letter và alert |
| Queue/database unavailable | Operation mới fail closed hoặc tạm unavailable | Khôi phục DB/worker, replay Outbox/Job bền vững |
| Late `PAID` sau cancel/expire | Order vẫn ở state terminal | Tạo đúng một refund obligation |
| Storage failure | DB fact hiện có vẫn giữ; upload/export có thể pending | Retry hoặc đánh dấu failed; không fallback làm lộ dữ liệu |
| Backup restore failure | Kích hoạt recovery incident | Dùng backup đã verify gần nhất và đo RPO/RTO thực tế |

## 29. Các Architecture Decision Record cần tạo

| ADR | Quyết định | Trạng thái |
|---|---|---|
| ADR-001 | Chọn Monorepo tách `frontend/` (Next.js 16 — gồm Storefront, Customer Account, Back Office) và `backend/` (Laravel Modular Monolith API) | Đã chốt |
| ADR-002 | Chọn MariaDB làm ranh giới Transaction; không dùng distributed transaction | Đã chốt |
| ADR-003 | Ownership của Module trong `backend/` và quy tắc dependency | Đã chốt |
| ADR-004 | Store scope là Authorization ở server-side và row ownership | Đã chốt |
| ADR-005 | Guard customer/staff, Laravel stateful Session cookie (Sanctum SPA / same-site proxy) giữa Next.js ↔ Laravel và thu hồi theo `security_version` | Đã chốt cho Phase 2 (`REQUIREMENT.md` v1.6); self-service recovery bị supersede, Global Admin reset là active MVP flow |
| ADR-006 | Không có public guest order access và không có guest lookup credential | Đề xuất; theo baseline |
| ADR-007 | Checkout Transaction kết hợp Outbox sau commit cho external call payment | Đã chốt |
| ADR-008 | Mô hình Inventory reservation/commit/release với `store_sku_id` làm identity chính | Đã chốt |
| ADR-009 | Mô hình reservation/consumption/release của Promotion | Đề xuất |
| ADR-010 | Provider port/Adapter contract cho MoMo và VietQR Provider chưa chọn | Đề xuất; chờ OQ-022–026 |
| ADR-011 | Payment Callback/query hội tụ, primary payment attempt và Idempotency key | Đã chốt; provider mapping là configurable theo OQ-022–026 |
| ADR-012 | Tách Refund Obligation khỏi payment attempt state và xử lý excess collection | Đề xuất; theo baseline |
| ADR-013 | Ưu tiên Queue/Session/Cache trên database ở `backend/`; ranh giới Next.js cache ở `frontend/`; chỉ dùng Redis khi có số liệu chứng minh | Đề xuất; chờ OQ-014 |
| ADR-014 | Object storage và quyền truy cập media/export riêng tư | Đề xuất |
| ADR-015 | Backup point-in-time và kiểm thử khôi phục | Đề xuất; chờ retention/OQ-005 |
| ADR-016 | Mô hình Configuration cho OQ value và behavior fail-closed | Đề xuất |
| ADR-017 | Production topology và ngưỡng HA | Đang chờ quyết định; OQ-014/OQ-015 |
| ADR-018 | Hợp đồng giao tiếp `frontend/` (Next.js 16) ↔ `backend/` (Laravel API), tách route group Back Office và ranh giới SSR/Cache | Đã chốt ở mức định hướng; chi tiết OpenAPI/BFF chốt ở Detailed Design |

Khi viết ADR chi tiết, giữ nguyên mã `ADR-xxx` và dùng cấu trúc tiếng Việt sau:

```text
## ADR-xxx — [Tiêu đề quyết định bằng tiếng Việt]

### Bối cảnh
### Quyết định
### Lý do
### Hệ quả
```

## 29.1. Baseline Freeze / SHA-256

Các artifact dưới đây là input cho Detailed Design và triển khai. Hash được kiểm tra bằng SHA-256:

| Artifact | SHA-256 | Trạng thái trong repo hiện tại |
|---|---|---|
| `.agents/plans/REQUIREMENT.md` | `C2259C4687C257AAABDDCDE22B0954941DC2E720E9317CA01C6A78B19B152487` | Có mặt trong repo — Baseline business v1.6 |
| `.agents/plans/ARCHITECTURE.md` | `64B644D296D838C10FC6BDE740DF94CDD5361C02436FBA83025F0D9BBCC05973` | Có mặt trong repo — Architecture Baseline v0.2; hash canonical, xem quy tắc bên dưới |
| `DATABASE-SCHEMA-DESIGN-v1.md` | `56F8531F3628098AADB3956223FFA8BF0921027CC41022CA99A6248136DEF6E8` | External baseline artifact (v1) — **chưa đưa vào repo hiện tại** |
| `database/efruit_final_35_tables.sql` | `1C7C225038E8D4BB757A004247CFCB3A31B1E4BA615BD197CA0AA64841207B0A` | External Database Baseline v1 (35 business tables) — **chưa đưa vào repo hiện tại**; là tham chiếu mục tiêu để viết Laravel migrations trong `backend/database/migrations/` |

`ARCHITECTURE.md` chứa chính giá trị hash của nó nên không thể dùng hash trực tiếp của file đã thay thế placeholder. Canonical hash của `ARCHITECTURE.md` được tính bằng cách thay giá trị tại row này bằng literal `__ARCHITECTURE_SELF_SHA256__`, sau đó tính SHA-256. Khi kiểm tra lại, dùng đúng quy tắc này.

Quy tắc freeze:

- Không sửa các artifact baseline mà không tạo phiên bản/change record mới.
- Khi khởi tạo `backend/` (Laravel), các migration trong `backend/database/migrations/` phải bám theo Database Baseline v1 (35 business tables) đã chốt ở `database/efruit_final_35_tables.sql` (không dùng bản giản lược 29 bảng `efruit_final_fixed.sql` hay bản legacy `efruit_full_schema.sql`).
- Không tính Laravel framework persistence tables (`sessions`, `jobs`, `failed_jobs`, `cache`, v.v.) vào 35 business tables.
- Thay đổi OQ runtime/integration không tự động làm thay đổi baseline schema hoặc module boundary.

## 29.2. Architecture Decisions đã chốt

Các ADR cốt lõi được chốt trong tài liệu này; không tạo file ADR riêng.

### ADR-001 / ADR-003 / ADR-018 — Monorepo Next.js + Laravel Modular Monolith và module boundaries

#### Bối cảnh

MVP cần trải nghiệm web hiện đại (SEO/SSR cho Storefront và giao diện vận hành cho Customer Account + Staff/Admin Back Office) trong `frontend/` (Next.js 16), đồng thời giữ toàn bộ nghiệp vụ cốt lõi trong một Laravel API application (`backend/`) với một store lúc go-live nhưng giữ `store scope` để mở rộng. Chưa có bằng chứng về nhu cầu vận hành hoặc ownership đủ để tách backend thành microservice.

#### Quyết định

Hệ thống dùng cấu trúc Monorepo gồm hai deployment unit chính:

1. **`frontend/` (Next.js 16):** chứa toàn bộ giao diện web gồm Storefront, Customer Account và Staff/Admin Back Office (tách rõ route group/layout và auth guard UI). `frontend/` chỉ giao tiếp với `backend/` qua hợp đồng HTTP/JSON API; không truy cập trực tiếp MariaDB, không chứa secret nhà cung cấp và không tự thực thi business invariant cốt lõi.
2. **`backend/` (Laravel Modular Monolith API):** toàn bộ business module cùng nằm trong một Laravel application và được deploy như một backend deployment unit. Web API, Queue worker và Scheduler có thể là process riêng nhưng dùng cùng codebase/release artifact; các business module không independently deployable.

Trong `backend/`, mỗi module sở hữu domain behavior và persistence boundary của mình. Module khác chỉ gọi qua Application Service, Action, DTO, Interface hoặc event contract được công bố; không truy cập trực tiếp private implementation của module khác.

#### Lý do

Tách biệt rõ lớp UI (Next.js) với domain core (Laravel), giữ Transaction nghiệp vụ cốt lõi trong MariaDB, giảm operational overhead so với microservice và vẫn bảo vệ module boundary ở cấp code.

#### Hệ quả

Frontend và Backend có thể build/scale độc lập theo hợp đồng API versioned; web API và worker của `backend/` có thể scale riêng trong cùng release. Cần duy trì kỷ luật hợp đồng API, same-site session/CSRF và không để Next.js cache làm sai lệch dữ liệu nghiệp vụ động. Tách backend microservice chỉ là quyết định mới khi có bằng chứng về tải, ownership hoặc failure isolation.

### ADR-002 — MariaDB là Transaction boundary

#### Bối cảnh

Checkout, order, inventory, promotion, payment state và refund obligation cần invariant nhất quán.

#### Quyết định

MariaDB là Transaction boundary cho business state cốt lõi. Không dùng distributed transaction và không event-source toàn hệ thống. External network call không được giữ DB Transaction mở.

#### Lý do

Các aggregate cốt lõi cùng thuộc một application/database và có thể được bảo vệ bằng row lock, unique key, FK, CHECK và Laravel Transaction.

#### Hệ quả

Application phải thiết kế Transaction ngắn, lock order ổn định và Retry có giới hạn cho deadlock/serialization failure. Side effect bên ngoài đi qua Outbox.

### ADR-007 — Checkout + Transactional Outbox

#### Bối cảnh

Checkout phải lưu order, Snapshot, promotion usage, inventory reservation và intent side effect mà không gọi payment/provider/mail khi Transaction đang mở.

#### Quyết định

Checkout ghi business state và `outbox_events` trong cùng một MariaDB Transaction. Sau commit, Queue worker dispatch side effect. Outbox có unique `event_key`, retry state, `available_at`, attempt count và dead-letter state; không phải Event Store.

#### Lý do

Đảm bảo durable handoff: business commit thành công thì intent side effect không bị mất; callback/query/retry vẫn idempotent.

#### Hệ quả

Outbox dispatcher phải retry an toàn và có operational review cho dead-letter. External provider timeout không rollback order đã commit.

### ADR-008 — Inventory identity bằng `store_sku_id`

#### Bối cảnh

Một `sku_id` toàn cục có thể có giá, saleability, safety stock và tồn khác nhau theo store.

#### Quyết định

`store_sku_id` là business/persistence identity chính của `inventory_balances`, `inventory_reservations` và `inventory_transactions`. `order_items.store_sku_id` là identity Store–SKU của dòng order. Reservation dùng composite FK `(order_item_id, store_sku_id)` tới `order_items(id, store_sku_id)`.

`available_quantity` được tính:

```text
available_quantity = on_hand_quantity - reserved_quantity - safety_stock_quantity
```

`safety_stock_quantity` và `low_stock_threshold` là hai giá trị độc lập; chỉ `safety_stock_quantity` được trừ trong công thức.

#### Lý do

Loại bỏ việc lặp `store_id + sku_id` trên inventory aggregate và ngăn reservation giữ nhầm Store–SKU.

#### Hệ quả

Checkout và store confirmation phải lock balance theo `store_sku_id`. Movement semantics, before/after quantity và không trừ hai lần bằng `CONSUME` + `ISSUE` được enforce kết hợp bởi DB constraint và Laravel Transaction.

### ADR-011 — Payment primary attempt và Idempotency

#### Bối cảnh

Một order có thể có nhiều payment attempt, callback/query/retry có thể đến trùng hoặc không theo thứ tự, và khoản thu sau primary phải được hoàn.

#### Quyết định

Attempt `PAID` đầu tiên được Provider verify được atomically chọn làm `orders.primary_payment_attempt_id`. Composite FK bảo đảm attempt thuộc cùng order; application kiểm tra status `PAID` và không thay primary sau khi chọn.

`PAID` sau primary là excess collection, không cộng vào order và tạo đúng một `refund_obligation` theo unique business key. `payment_provider_events`, payment attempt idempotency key, ledger business key và refund idempotency key là các điểm hội tụ retry.

#### Lý do

Tách payment truth khỏi order status, ngăn callback/query/retry tạo collection hoặc refund trùng.

#### Hệ quả

Callback/query handler phải lock order và attempt trong Transaction. Provider status mapping, expiry, polling và authentication cụ thể vẫn là configurable integration input từ OQ-022–026.

### ADR-004 / ADR-005 — Authentication, Session (Next.js ↔ Laravel) và store scope

#### Bối cảnh

Customer và staff có boundary khác nhau, cùng sử dụng giao diện trong `frontend/` (Next.js 16) nhưng gọi API về `backend/` (Laravel). Staff/Admin cần xử lý order nội bộ theo quyền và store scope; guest không có public order lookup.

#### Quyết định

Authentication ở `backend/` dùng guard tách `customer`/`staff` kết hợp stateful Session cookie (`Secure`, `HttpOnly`, `SameSite=Lax`, mô hình Laravel Sanctum SPA / same-site Reverse Proxy) với `frontend/`. Session có thể dùng Laravel database `sessions`; account state và `security_version` hỗ trợ revoke ngay sau khi đổi mật khẩu hoặc Global Admin reset. Store scope được kiểm tra server-side bằng Authorization/policy/query guard tại `backend/`; `GLOBAL_ADMIN` và `STORE_MANAGER` có scope khác nhau. Mọi request SSR/RSC có session từ Next.js phải tắt cache và forward cookie có kiểm soát.

Ownership order chỉ bằng `customer_account_id`. Guest order giữ `NULL`; phone/email snapshot không được dùng suy account ownership. Không tạo guest lookup session/token hoặc public order-code credential.

Theo `REQUIREMENT.md` v1.6 (Phase 2), hệ thống dùng các giá trị đã chốt: registration/internal login 10 request/phút/IP; customer lock sau 5 failed login/15 phút/account+IP; session idle 2 giờ/absolute 24 giờ, multi-session customer. Password-reset công khai, reset token và recovery-email verification không thuộc MVP.

#### Lý do

Giữ Session an toàn trước XSS (không dùng token dài hạn trong `localStorage`), giảm nguy cơ biến order code thành credential và ngăn truy cập chéo store/account ở application boundary.

#### Hệ quả

Mọi internal order search/support đều cần permission và store scope server-side tại `backend/`. Security UAT phải kiểm tra session revoke, CSRF/CORS, ownership, scope substitution, SSR cache isolation và không tồn tại public guest lookup.

## 29.3. Open Questions / Blocker Classification

Architecture boundary đã đủ để tiếp tục Detailed Design theo hướng configurable architecture inputs. Không có OQ active nào buộc phải đổi Modular Monolith, thêm microservice hoặc thêm business table trong baseline hiện tại.

| OQ | Phân loại | Phạm vi bị chặn | Cách architecture giữ configurable |
|---|---|---|---|
| OQ-001–004, OQ-009–010, OQ-012, OQ-016–019 | UAT nghiệp vụ; một phần là runtime configuration | UAT checkout, kho, order, promotion, complaint và report | Store settings, inventory config, promotion config và policy input; không hard-code giá trị cuối |
| OQ-005, OQ-006, OQ-013 | Security/go-live configuration | UAT retention, maintenance và audit; không chặn Architecture/Detailed Design boundary | Retention, maintenance window và audit policy là deployment/configuration input |
| OQ-007 | Integration readiness blocker | Test tích hợp MoMo/Maps và sandbox credential | Adapter boundary đã chốt; credential chỉ nằm trong secret/configuration management |
| OQ-014 | Performance/UAT blocker; capacity configuration | Performance test profile và scale validation | Queue/Session/Cache topology giữ configurable; chưa mặc định Redis |
| OQ-015 | Go-live blocker | Uptime/SLA và production topology | Deployment/backup/monitoring giữ profile; HA chỉ được chọn sau khi có target |
| OQ-022–023 | Payment integration và payment UAT blocker | Chọn VietQR Provider, status/error/expiry/webhook/query/authentication contract | `PaymentProviderInterface`, Adapter và `payment_provider_events` giữ provider-neutral; không hard-code payOS/SePay |
| OQ-024 | Runtime configuration; payment UAT blocker | Giá trị và mốc bắt đầu `order_payment_deadline` | Order deadline là config theo store/environment; expiry invariant không đổi |
| OQ-025–026 | Payment integration/go-live blocker | Merchant context, settlement, fee, reconciliation và support SLA | `payment_provider_profiles`, ledger/reconciliation contract và Adapter giữ topology/configurable |
| OQ-029 | Đã đóng / Superseded theo `REQUIREMENT.md` v1.6 | Self-service password reset và recovery-email verification không thuộc MVP | Các cột/bảng recovery trong schema baseline giữ unused/reserved; không kích hoạt trong MVP Phase 2 |
| OQ-032–034 | Performance test design/execution blocker | Threshold, test profile và workload validation | Monitoring/benchmark interface giữ độc lập với deployment scale; không biến Recommendation thành constant |
| OQ-037 | Go-live privacy/analytics blocker | Consent, parameter allowlist, retention và legal basis | Analytics adapter/configuration không chứa PII; không chặn commerce core |

### Tóm tắt blocker

- **Blocker cho Architecture Baseline:** Không có.
- **Blocker cho Detailed Design tổng thể:** Không có; các phần payment integration, security policy và performance test phải giữ placeholder/config schema.
- **Blocker cho Integration:** OQ-007, OQ-022, OQ-023, OQ-025, OQ-026.
- **Blocker cho UAT/go-live:** OQ-001–006, OQ-009–019, OQ-024, OQ-032–034, OQ-037 theo phạm vi ở bảng trên.
- **Runtime configuration cần giữ chưa chốt:** OQ-001, OQ-002, OQ-004–006, OQ-010, OQ-013–014 và OQ-024.

Các OQ đã đóng hoặc Superseded không mở lại trong Detailed Design: OQ-011, OQ-020, OQ-021, OQ-027–031, OQ-035, OQ-036, OQ-038, OQ-039 và OQ-040. Đặc biệt không tạo public password recovery, guest lookup/session/token hoặc manual payment proof flow.

## 30. Đối chiếu Requirement → Architecture Component

| Nhóm Requirement/Decision | Architecture Component | Cơ chế thực thi chính |
|---|---|---|
| FR-CUSTOMER-001–003 | Catalog, StoreCatalog, CartCheckout | Catalog đã publish, price/state theo store và validation cart |
| FR-CUSTOMER-004 / BR-062, BR-057–058 | CartCheckout, Order, IdentityAccess, NFR-SECURITY-006 | Guest tạo order; chỉ có context result hiện tại; không có quyền đọc public |
| FR-CUSTOMER-005 | Không có | Superseded; chỉ giữ làm lịch sử |
| FR-CUSTOMER-006 / BR-082 | VAT, Order, Refund, SupportBackoffice | VAT Snapshot và kết quả invoice bên ngoài |
| FR-CUSTOMER-007, 009 / BR-019, BR-039, BR-064 | IdentityAccess, Order, SupportBackoffice | Ownership account bằng `customer_account_id` và Session policy |
| FR-CUSTOMER-008 / BR-040, BR-060–061 | SupportBackoffice, Order, Inventory, Promotion, Refund | Back office chỉ dành cho staff theo scope và support workflow có audit |
| FR-CUSTOMER-010–014 / BR-062–074, BR-078–079 | IdentityAccess, AuditObservability | Account state, change/admin reset password, thu hồi Session và audit |
| FR-PRODUCT-001–004 / BR-031–033 | Catalog, StoreCatalog, Media | Catalog toàn cục, ownership Store–SKU và media policy |
| FR-ORDER-001–005 / BR-002, BR-005, BR-011–018, BR-029–030 | Order, Checkout, Delivery, VAT, Inventory, Refund | Order state machine, Snapshot và delivery workflow |
| FR-ORDER-006 / BR-018, BR-020–021 | SupportBackoffice, Inventory, Delivery, Refund | Lưu complaint outcome sau trao đổi ngoài hệ thống và orchestration xử lý liên quan |
| FR-PAYMENT-001, 003, 006–007 / BR-043–056 | Payment, MoMo Adapter, VietQR Adapter, Outbox | Payment Attempt trung lập Provider, Callback/query có chữ ký và Idempotency |
| FR-PAYMENT-004–005 / BR-022–023, BR-055, BR-075–081 | Refund, Payment, Reporting, Audit | Refund Obligation thủ công và reconciliation |
| FR-PROMOTION-001–002 / BR-034–037 | Promotion, Order, Checkout | Reservation, consumption và release nguyên tử |
| FR-INVENTORY-001–004 / BR-008–009, BR-012–013 | Inventory, StoreCatalog, Order | `store_sku_id` làm identity chính, row lock, reservation, Ledger và store scope |
| FR-STORE-001–004 / BR-002, BR-024–028, BR-031 | Store, StoreCatalog, Checkout | Cấu hình store, service area và operating window |
| FR-ADMIN-001–004 / NFR-SECURITY-001–003 | IdentityAccess, SupportBackoffice, AuditObservability | Staff capability, scope, audit và kiểm soát PII |
| FR-REPORT-001–003 / BR-016–017, BR-075–082 | Reporting, Payment, Refund, Inventory | SQL report có scope, reconciliation và export bất đồng bộ |
| NFR-SECURITY-004–007 | IdentityAccess, Payment, SupportBackoffice, AuditObservability | CSRF/Session/ownership, Callback Authentication và không guest access |
| NFR-RELIABILITY-001 / BR-045–053 | Payment, Outbox, Scheduler, MariaDB | Hội tụ Idempotency và xử lý payment đến muộn |
| NFR-AVAILABILITY-002 / mục tiêu RPO/RTO | Backup Service, MariaDB, object storage, Deployment runbook | Khôi phục point-in-time và restore đã kiểm thử |
| NFR-MAINTAINABILITY-001 / OQ input | Configuration Service, Provider profile, Deployment config | Giá trị có type, không hard-code OQ value cuối cùng |
| OQ-014, OQ-015 | Topology Deployment, Queue/Cache, Observability, ADR-017 | Capacity và uptime là input đang chờ |
| OQ-022–026 | Payment Provider profile và ADR-010/011 | Provider selection, contract, settlement và reconciliation đang chờ |
| OQ-028–031 | IdentityAccess và ADR-005 | Rate limit/session đã chốt; self-service recovery bị supersede; Global Admin reset là luồng hỗ trợ MVP |
| OQ-032–034 | Performance test profile, Observability và ADR-017 | Performance threshold đang chờ; không có pass/fail constant chưa duyệt |

## 31. Rủi ro kiến trúc

| Rủi ro | Ảnh hưởng | Giảm thiểu / tín hiệu sớm |
|---|---|---|
| Tải OQ-014 vượt capacity của Queue/Session dựa trên DB | Latency checkout/worker | Đo Queue lag, DB lock time và Session đồng thời; ADR-013 có thể bổ sung Redis mà không đổi ranh giới Domain |
| OQ-015 yêu cầu HA vượt topology một DB | Thiếu availability | Chốt uptime target trước production; chỉ thêm managed HA/failover khi có lý do rõ ràng |
| VietQR Provider thiếu Webhook/query đã Authentication | Payment truth không thể hội tụ an toàn | Contract test và sandbox gate; giữ Adapter của Provider ở trạng thái chờ và fail closed |
| Provider timeout/thứ tự Callback tạo payment không rõ | Tạo Payment Attempt trùng hoặc bỏ sót refund | Provider reference/Idempotency, query-before-retry, unique Event key và reconciliation |
| Nhiều Payment Attempt cùng chuyển `PAID` hoặc primary bị đổi khi Retry | Sai số tiền order, chọn sai primary hoặc refund dư/trùng | Atomic chọn `orders.primary_payment_attempt_id`, kiểm tra cùng order, không đổi primary sau khi chọn và unique business key cho từng excess collection |
| Scheduler expire order khi Provider còn đang xử lý attempt hợp lệ | Hủy sai order hoặc tạo refund không đúng thời điểm | Lock/recheck state trong Transaction; chỉ `EXPIRED` khi hết deadline, chưa primary `PAID` và không còn attempt hợp lệ tới `provider_attempt_expires_at` |
| Lock Inventory/Promotion tranh chấp khi checkout tăng đột biến | Deadlock hoặc hold bị bỏ lại | Thứ tự lock xác định, Transaction ngắn, Retry có giới hạn và reservation expiry |
| Delivery retry ghi đè attempt giao cũ | Mất lịch sử giao và khó đối soát failure/retry | Record attempt riêng với `attempt_number`, status, trip/reference, timestamp và failure/retry information |
| Inventory lặp `store_id`/`sku_id` ngoài Store–SKU identity | Sai scope hoặc lệch balance giữa các bảng | Dùng `store_sku_id` làm identity chính; chỉ lặp cột khi có lý do audit/read projection được ghi rõ |
| Bypass store scope qua query không có scope | Lộ dữ liệu chéo store | Scope resolver, Repository guard, Authorization test và audit |
| Checkout result context vô tình trở thành credential | Truy cập order trái phép | Không có public read endpoint, không có guest token tái sử dụng, test replay/order substitution |
| OQ về Security/Retention còn mở gần go-live | Account compromise hoặc thiếu kiểm soát audit/retention | Configuration schema với giá trị bắt buộc fail-closed và security UAT gate |
| Next.js 16 `cacheComponents` / `partialPrefetching` cache nhầm dữ liệu động hoặc dữ liệu theo phiên | Hiển thị sai tồn kho/trạng thái đơn hoặc rò rỉ dữ liệu giữa các phiên | Ranh giới cache tường minh (`no-store`/dynamic cho mọi dữ liệu phiên, back office, giỏ hàng, tồn kho checkout, payment) và kiểm thử SSR cache isolation |
| Backup có cấu hình nhưng chưa kiểm thử restore | Không chứng minh được RPO/RTO | Restore drill định kỳ với bằng chứng đo được và alert khi backup cũ |
| Report chậm khi dữ liệu tăng | Back office suy giảm | Query budget, Index, export bất đồng bộ và chỉ dùng read model về sau khi có số liệu |

## 32. Quyết định đang chờ và cổng review

Architecture direction đã được cập nhật trong Baseline v0.2 cho cấu trúc Monorepo (`frontend/` Next.js 16 + `backend/` Laravel API). Các mục dưới đây là work item cần được formalize thành ADR/Detailed Design hoặc Open Questions Register trước khi code production; chúng không mở lại các quyết định nghiệp vụ đã có trong `REQUIREMENT.md` v1.6:

1. Tên Module/ownership trong `backend/` và quy tắc dependency.
2. Hợp đồng API `frontend/` ↔ `backend/` (OpenAPI/TypeScript contract), route group Back Office trong `frontend/`, same-site cookie/CSRF và ranh giới Next.js 16 `cacheComponents`.
3. Checkout Transaction cùng cấu trúc Outbox (`outbox_events`).
4. Invariant lock/ledger của Inventory và Promotion.
5. Auth guard, Session storage (Laravel `sessions` migration) và chiến lược `security_version`.
6. Payment port và Callback/query contract.
7. Ranh giới Security không guest lookup và support workflow.
8. Ưu tiên Queue/Session/Cache trên database, với Redis là tùy chọn dựa trên số liệu.
9. Configuration schema cho OQ chưa đóng và behavior fail-closed.
10. Backup/restore topology và assumption về production Deployment (`frontend/` + `backend/` + MariaDB).
11. Chuyển đổi Database Baseline v1 (`database/efruit_final_35_tables.sql`, 35 business tables) thành Laravel migrations trong `backend/database/migrations/` và bảo đảm không mang các mismatch từ bản giản lược 29 bảng (`efruit_final_fixed.sql`) nêu tại Mục 36 vào codebase.

Đề xuất này không tạo source code, cấu trúc Laravel project hoặc migration.

## 33. Architecture Review Resolution

| Điểm review | Resolution | Section đã cập nhật |
|---|---|---|
| 1. Monorepo Frontend/Backend & Modular Monolith | Đã cập nhật ở v0.2: dự án tổ chức theo Monorepo gồm `frontend/` (Next.js 16 — chứa cả Storefront, Customer Account và Staff/Admin Back Office) và `backend/` (Laravel Modular Monolith API). Toàn bộ backend module nằm trong một Laravel application và là một backend deployment unit (API/Queue worker/Scheduler dùng chung codebase/release artifact; module không tách microservice). | Mục 0, Mục 1, Mục 3, Mục 6, Mục 7, Mục 23, Mục 25, Mục 27, ADR-001/005/018 |
| 2. Order expiry | Đã loại bỏ cách hiểu expire chỉ theo deadline. Scheduler phải lock/recheck state trong Transaction và chỉ chuyển `EXPIRED` khi đủ ba điều kiện về deadline, primary `PAID` và payment attempt hợp lệ còn đang được Provider xử lý. | Mục 17, Mục 28, Mục 31 |
| 3. Primary payment attempt | Đã bổ sung invariant nhiều attempt, atomic chọn `orders.primary_payment_attempt_id`, cùng order, không đổi primary sau khi chọn, excess collection và refund obligation unique theo khoản dư. | Mục 15, ADR-011, ADR-012, Mục 30, Mục 31 |
| 4. Delivery retry/history | Đã bổ sung nhiều delivery attempt theo order, attempt giao lại sau failure, không overwrite lịch sử, `attempt_number`, status, trip/reference, timestamp và failure/retry information; vẫn Xanh SM thủ công, không API integration. | Mục 4, Mục 16.1, Mục 30, Mục 31 |
| 5. FR-ORDER-006 ownership | Đã đặt complaint outcome và orchestration xử lý liên quan trong `SupportBackoffice`; không tạo module Complaint riêng. | Mục 4, dependency map Mục 5, Mục 30 |
| 6. Inventory Store–SKU | Đã chuẩn hóa `store_sku_id` là business/persistence identity chính; không lặp `store_id` + `sku_id` nếu không có lý do được ghi rõ; available inventory vẫn quyết định nguyên tử trong MariaDB Transaction. | Mục 9, Mục 10, dependency map Mục 5, ADR-008, Mục 30, Mục 31 |
| 7. Đồng bộ `REQUIREMENT.md` v1.6 & DB Baseline | Đã cập nhật tham chiếu lên `REQUIREMENT.md` v1.6 (bỏ self-service password reset/recovery email), làm rõ `database/efruit_final_35_tables.sql` là external baseline mục tiêu chưa có trong repo, phân tách rõ phần review lịch sử trên bản 29 bảng và đồng bộ công thức `available_quantity` trừ `safety_stock_quantity`. | Header, Mục 2, Mục 4, Mục 17, Mục 29.1, Mục 29.3, Mục 34–38 |

Các điểm review trên được đóng ở mức kiến trúc. Phần review database bên dưới lưu lại các điều kiện và bẫy mismatch cần tránh khi xây dựng Laravel migrations trong `backend/database/migrations/`.

## 34. Phạm vi Architecture ↔ Database Consistency Review (Lưu trữ tham chiếu cho giai đoạn tạo Migration)

### 34.1. Nguồn và giới hạn của review

> **Lưu ý trạng thái repo hiện tại:** Trong repository hiện tại (`D:\fruit-ecommerce`), chưa có thư mục `database/` hay bất kỳ file `.sql` nào và thư mục `backend/` đang chờ khởi tạo Laravel.

Phần phân tích ở Mục 34–36 lưu lại kết quả consistency review từ workspace thiết kế trước đối với bản giản lược **29 bảng (`efruit_final_fixed.sql`)** (khi so với bản đầy đủ trước đó `efruit_full_schema.sql`). Sau đó, Database Baseline v1 đã được chốt theo **`database/efruit_final_35_tables.sql` (35 business tables)** như ghi tại Mục 29.1. Do đó, các mục DB-001 đến DB-016 dưới đây được giữ lại làm **checklist bắt buộc phải kiểm chứng** khi đưa Database Baseline v1 (35 bảng) vào `backend/database/migrations/` (không dùng bản 29 bảng còn thiếu `outbox_events` và còn cột/trạng thái proof legacy). Review này chưa kết nối tới live database instance, nên chưa kết luận về schema drift hoặc query plan thực tế sau khi import.

### 34.2. Kết luận tổng quát

- Ranh giới aggregate chính của `Order`, `Payment`, `Refund`, `Inventory`, `Delivery`, `Promotion`, `IdentityAccess` và `Audit` có persistence nền tảng, nhưng `Outbox` chưa có table trong Current Database candidate.
- MariaDB DDL bảo đảm được nhiều quan hệ tồn tại, uniqueness và allowlist trạng thái; các invariant liên quan đến nhiều aggregate vẫn phải được thực thi trong application Transaction.
- `store_sku_id`, `orders.primary_payment_attempt_id`, `provider_attempt_expires_at`, refund obligation và delivery retry row đã có cột/table nền tảng phù hợp.
- Các mismatch chặn consistency hiện tại gồm: order/payment/refund status không khớp Requirement; payment proof legacy còn tồn tại; payment Ledger/query/reconciliation và Outbox bị thiếu; refund breakdown/history chưa đủ; delivery transition history, complaint outcome, Notification, session persistence và export metadata chưa có persistence tương ứng.

## 35. Module → Current Database Table Map

| Module | Table hiện tại | Ownership và ghi chú consistency |
|---|---|---|
| `SharedKernel` | Không sở hữu table riêng | Cung cấp ID, money, clock, business key, Idempotency và Outbox primitive; không được sở hữu business fact. |
| `Store` | `stores`, `store_settings` | Sở hữu store master và cấu hình store. `store_settings.value_json` là cấu hình hiện tại; typed validation/effective time chưa được DDL biểu diễn. |
| `IdentityAccess` | `internal_users`, `customer_accounts`, `password_reset_tokens` | `internal_users.store_id` + `role_code` biểu diễn scope MVP một Store Manager/một store; recovery email nằm trực tiếp trên `customer_accounts`; session persistence chưa nằm trong file và phải do Laravel migration/driver cung cấp. |
| `Catalog` | `categories`, `products`, `skus`, `product_categories` | Catalog global và quan hệ phân loại; schema hiện tại không có `seasons`/`product_seasons`. `skus` có trạng thái `ACTIVE`, `INACTIVE`, `DISCONTINUED`. |
| `Media` | `product_media` | Hiện lưu `image_url`, `is_primary`, `sort_order`; không có generic media/private-file table và không có processing state như mô tả cũ. |
| `StoreCatalog` | `store_skus` | `store_skus.id` là identity trung tâm của Store–SKU; unique `(store_id, sku_id)` và FK tới `stores`/`skus`. |
| `CartCheckout` | Không sở hữu table lâu dài | Là application orchestration; cart/checkout context không được biến thành guest access credential. |
| `Order` | `orders`, `order_items`, `order_status_history` | `orders` lưu trực tiếp recipient/delivery/promotion Snapshot thay vì các bảng Snapshot riêng. `customer_account_id` nullable đúng cho guest order; tên cột deadline hiện là `payment_deadline`. |
| `SupportBackoffice` | Chưa có table riêng; dùng `audit_logs` hiện có cho audit | Không có `guest_support_actions`/`order_actions`; complaint outcome chưa có persistence contract riêng và là mismatch cần chốt. |
| `Promotion` | `promotions`, `promotion_codes`, `promotion_usages` | Reservation/consumption/release được gộp trong `promotion_usages`; unique `(order_id)` giới hạn một usage/order. Phone đang lưu trực tiếp, cần đối chiếu security requirement/HMAC trước implementation. |
| `Payment` | `payment_provider_profiles`, `payment_attempts`, `payment_provider_events` | Có nhiều attempt/order, provider event fingerprint và provider reference dedupe. Không có merchant account, payment Ledger, query log hoặc reconciliation table; payment proof/verification legacy vẫn còn trong `payment_attempts`. |
| `Refund` | `refund_obligations`, `refund_transactions` | Có obligation và actual transaction, nhưng không có `refund_status_history`; status/field breakdown hiện không khớp Requirement. |
| `Inventory` | `inventory_balances`, `inventory_reservations`, `inventory_transactions` | Công thức chuẩn theo BR-008 là `available_quantity = on_hand_quantity - reserved_quantity - safety_stock_quantity` (lấy `safety_stock_quantity` từ `store_skus`); Ledger là `inventory_transactions`. Không có inventory document/stock count/count item trong bản giản lược 29 bảng. |
| `Delivery` | `deliveries`, `delivery_attempts` | Một delivery/order và nhiều attempt; unique `(delivery_id, attempt_number)` bảo vệ sequence. Không có `delivery_attempt_status_history`; Xanh SM vẫn là thao tác thủ công. |
| `VAT` | `vat_requests` | Có request/order nhưng không có `vat_processing_records`; kết quả xử lý ngoài hệ thống chưa có bảng history riêng. |
| `Notification` | Không có table và không có `outbox_events` | Notification intent/retry chưa có persistence tương ứng trong Current Database candidate; đây là blocker cho implementation background side effect. |
| `Reporting` | Không có table report/export | Dùng read query là khả thi; export file/download metadata chưa có persistence. |
| `AuditObservability` | `audit_logs` | Audit table tối giản với `actor_type`, `actor_id`, `action_code`, `entity_type`, `entity_id`, `details_json`; chưa có business key/correlation ID/append-only enforcement bằng DDL. |

## 36. Consistency Findings và Mismatch chưa sửa SQL

| ID | Hạng mục | Fact từ schema hiện tại | Đánh giá | Xử lý trong Architecture/Detailed Design |
|---|---|---|---|---|
| DB-001 | `orders.primary_payment_attempt_id` | `orders.primary_payment_attempt_id` có FK tới `payment_attempts.id`, nhưng FK không thể bảo đảm attempt đó thuộc cùng `orders.id`. | Gap ở application invariant, không phải thiếu cột. | Callback/query/retry phải lock order và attempt trong cùng Transaction, kiểm tra cùng `order_id`, chọn primary đúng một lần và không đổi primary sau đó. |
| DB-002 | Refund source scope | `refund_obligations` có FK tới `orders` và `payment_attempts` riêng biệt, nhưng DDL không bảo đảm hai FK cùng trỏ về một order. | Gap ở application invariant. | Tạo obligation phải kiểm tra `source_payment_attempts.order_id = refund_obligations.order_id`; unique `business_key` là khóa idempotent cho từng business event/excess collection. |
| DB-003 | Inventory order/store/SKU | `inventory_reservations` có `order_item_id` và `store_sku_id` nhưng không có `order_id`; `order_items` chỉ FK `source_sku_id` tới `skus`. DDL không tự bảo đảm source SKU, Store–SKU và order store khớp nhau. | Gap ở application invariant. | Checkout và mọi mutation phải join/lock `order_item_id`, `orders`, `store_skus` và kiểm tra `store_skus.sku_id = order_items.source_sku_id` cùng `orders.store_id` trong MariaDB Transaction. |
| DB-004 | Inventory available/safety | Candidate giữ độc lập `store_skus.safety_stock_quantity` và `store_skus.low_stock_threshold`; `inventory_balances` lưu `on_hand_quantity` và `reserved_quantity`. | Khớp với BR-008 và schema baseline. | `available_quantity = on_hand_quantity - reserved_quantity - safety_stock_quantity`; `low_stock_threshold` chỉ dùng cảnh báo. Quyết định bán vẫn thực hiện trong locked MariaDB Transaction, không dùng Cache làm source of truth. |
| DB-005 | Order lifecycle/deadline | Current Database dùng `orders.payment_deadline` và status `PENDING_PAYMENT`, `PAYMENT_REVIEW`, `PAID`, `DELIVERING`...; Requirement dùng `order_payment_deadline` và order state `PENDING_CONFIRMATION`, `CONFIRMED`, `PREPARING`, `READY_FOR_DELIVERY`... | Mismatch trực tiếp với Requirement/Architecture state machine. | Phải chốt mapping hoặc schema compatibility trước Detailed Design; không tự coi `PAYMENT_REVIEW` là `PENDING_CONFIRMATION`, và không đổi identifier/SQL trong review này. |
| DB-006 | Payment attempt lifecycle/proof | `payment_attempts` có `WAITING_PROOF`, `PROOF_SUBMITTED`, `PROCESSING`, `CANCELLED`, `proof_url`, `verified_by_internal_user_id`; Requirement đã Superseded proof/manual verification và chỉ cho phép `INITIATED`, `PENDING`, `PAID`, `FAILED`, `EXPIRED`. | Mismatch nghiệp vụ và security boundary. | Architecture không được sử dụng proof fields/status này cho gateway flow. Cần quyết định xử lý schema legacy trước implementation; chưa sửa SQL. |
| DB-007 | Payment Ledger/query/reconciliation | Có `payment_attempts` và `payment_provider_events`, nhưng không có `payment_ledger_entries`, `payment_query_logs`, `reconciliation_records` hoặc merchant-account layer. | Không đủ để thực thi đầy đủ payment financial truth, query history và reconciliation như Architecture/Requirement. | Giữ Payment Adapter/Callback boundary; đánh dấu persistence gap chặn Detailed Design payment và không tự thêm bảng. |
| DB-008 | Refund lifecycle/breakdown | `refund_obligations.status` dùng `PENDING`, `PARTIALLY_REFUNDED`, `COMPLETED`, `CANCELLED`; `refund_transactions` chỉ có `amount`, không có breakdown merchandise/delivery. Requirement dùng `PENDING_REFUND`, `PARTIALLY_REFUNDED`, `REFUNDED` và yêu cầu breakdown. | Mismatch trực tiếp với lifecycle và financial model. | Không map ngầm `COMPLETED` thành `REFUNDED`; cần schema compatibility decision trước Refund Detailed Design. |
| DB-009 | Complaint outcome | Current Database không có `guest_support_actions` hoặc `order_actions`; chỉ có `audit_logs` generic. | Không có persistence contract cho complaint outcome. | `SupportBackoffice` vẫn là owner, không tạo Complaint module; cần chốt cách lưu outcome và orchestration trong schema hiện hữu hoặc schema change được duyệt. |
| DB-010 | Outbox/side-effect durability | Không có `outbox_events`; header file nói Outbox đã bị loại khỏi simplified MVP. | Blocker đối với Architecture decision Checkout + Outbox, external call sau commit và retry durable. | Không được thay Outbox bằng HTTP call trong DB Transaction. Cần chốt compatibility/SQL change hoặc persistence equivalent trước implementation; hiện chưa sửa SQL. |
| DB-011 | Delivery retry/history | `delivery_attempts` có `attempt_number`, status, provider reference, timestamps, failure reason và unique number; không có `delivery_attempt_status_history`. | Có retry row history cơ bản nhưng thiếu transition history append-only theo Architecture. | Không overwrite attempt cũ. Cần chốt liệu `delivery_attempts` update history có đủ cho Requirement hay phải bổ sung persistence trước Detailed Design. |
| DB-012 | Identity/session/recovery history | `customer_accounts` có recovery fields và `password_reset_tokens`; không có `customer_sessions`/`internal_sessions`. | Match cho baseline; recovery fields/table unused/reserved trong MVP, local session dùng file driver. | Không tạo/drop/alter schema; administrative reset audit dùng `audit_logs`. |
| DB-013 | Snapshot persistence | `orders` gộp recipient, delivery và promotion snapshot columns; không có các bảng Snapshot riêng. | Khác physical model nhưng không nhất thiết sai nghiệp vụ. | Cập nhật logical model dùng embedded Snapshot trong `orders`; không tạo bảng tách riêng nếu không có Requirement/Decision. |
| DB-014 | VAT/audit history | Chỉ có `vat_requests`, không có `vat_processing_records`; `audit_logs` tối giản, không có business key, correlation ID, before/after hoặc append-only constraint. | Partial match với VAT evidence và audit observability. | External result/evidence và audit idempotency phải được chốt ở application; nếu cần history/query đầy đủ thì là schema gap. |
| DB-015 | Configuration/media/export/notification | `store_settings` có `value_json` nhưng không có version/typed/effective metadata; `product_media` chỉ có `image_url`; không có private-file/export/download/notification table. | Partial match. | Giữ capability ở mức architecture contract; không tuyên bố persistence đã có trước khi Detailed Design chốt. |
| DB-016 | Schema artifact/import (lịch sử) | Ở workspace thiết kế trước, `database\IMPORT-CHECKLIST.md` tham chiếu các file `01_...` đến `12_...` trong khi tồn tại `efruit_full_schema.sql` và `efruit_final_fixed.sql`. | Đã được chuẩn hóa định hướng bằng Database Baseline v1 (35 bảng); repo hiện chưa chứa thư mục `database/`. | Khi khởi tạo `backend/`, dùng `database/efruit_final_35_tables.sql` làm nguồn chuẩn duy nhất để viết `backend/database/migrations/`. |

### 36.1. Kiểm tra các điểm được yêu cầu

| Điểm kiểm tra | Kết quả |
|---|---|
| FK | Có FK cho quan hệ row-level chính; các quan hệ cùng aggregate/cross-aggregate nêu tại DB-001 đến DB-003 phải được kiểm tra trong application Transaction. |
| Unique constraint | Có unique cho public order code, Store–SKU pair, payment idempotency/provider reference, business key của reservation/ledger/refund/outbox và delivery attempt number. |
| Index | Có index cho store/status/time, account order history, payment expiry, provider event/query, refund backlog, inventory Store–SKU/status và delivery status/attempt. Query plan live vẫn cần kiểm tra sau khi có dữ liệu. |
| State/lifecycle | DDL có allowlist state bằng `CHECK`; transition hợp lệ, append-only history và side effect theo state phải do application Service bảo đảm. |
| Transaction invariant | Không được suy ra từ FK/check đơn lẻ; phải chốt ở Mục 38. |
| Idempotency | `business_key`/idempotency unique đã có ở các aggregate chính; handler phải xử lý duplicate và retry không gây thêm side effect. |
| `store_sku_id` | Đã là identity chính của `inventory_balances`, `inventory_reservations` và `inventory_transactions`; không có `store_id` + `sku_id` lặp trên các bảng inventory này. |
| `orders.primary_payment_attempt_id` | Có column/index/FK; atomic selection và same-order invariant vẫn là application responsibility. |
| Refund obligation/transaction | Có table, unique business key, FK và check tổng; lifecycle/breakdown hiện chưa khớp Requirement và giới hạn theo actual collected amount là application Transaction invariant. |
| Delivery retry/history | Có `deliveries`, `delivery_attempts`, `attempt_number`, status, reference, timestamps và failure fields; không có transition history table. |
| Audit/Outbox | Có `audit_logs` tối giản; không có `outbox_events` trong Current Database candidate, nên Outbox durability chưa được DB hỗ trợ. |

## 37. Logical Data Model cập nhật

Sơ đồ dưới đây là logical model của các aggregate/table đang có, không phải đề xuất tạo schema mới:

```mermaid
erDiagram
    stores ||--o{ store_skus : scopes
    skus ||--o{ store_skus : sells
    store_skus ||--o| inventory_balances : has
    store_skus ||--o{ inventory_reservations : reserves
    store_skus ||--o{ inventory_transactions : moves
    stores ||--o{ orders : owns
    customer_accounts ||--o{ orders : owns_when_account
    orders ||--|{ order_items : contains
    order_items ||--o| inventory_reservations : reserves
    orders ||--o{ payment_attempts : attempts
    payment_attempts ||--o{ refund_obligations : source
    orders ||--o{ refund_obligations : requires
    refund_obligations ||--o{ refund_transactions : settles
    orders ||--o| deliveries : has
    deliveries ||--o{ delivery_attempts : retries
    orders ||--o{ order_status_history : transitions
    audit_logs }o..o{ orders : audits
```

Trong Current Database candidate, recipient/delivery/promotion Snapshot nằm trực tiếp trên `orders`; `orders.primary_payment_attempt_id` là một reference bổ sung tới đúng một phần tử trong tập `payment_attempts` của cùng order. Mermaid không dùng quan hệ này để thay thế invariant same-order. `audit_logs.entity_id` là polymorphic reference và không được coi là FK. `outbox_events` không xuất hiện vì table này chưa có trong schema candidate; nó vẫn là persistence component bắt buộc của Architecture cho đến khi có decision khác được duyệt.

## 38. Transaction Invariants đã chốt cho Detailed Design

1. **Checkout:** trong một MariaDB Transaction, khóa inventory theo thứ tự `store_sku_id`, recheck Store–SKU/order scope, price và availability; tạo `orders` với recipient/delivery/promotion Snapshot embedded, `order_items`, promotion usage, inventory reservation, payment attempt `INITIATED` và Outbox intent theo Architecture. Current Database candidate chưa có `outbox_events`, nên invariant này chưa thể triển khai đầy đủ nếu chưa xử lý DB-010. Không gọi external network khi Transaction đang mở.
2. **Inventory:** `inventory_balances` được lock theo `store_sku_id`; `reserved_quantity` và reservation projection phải cập nhật nguyên tử cùng inventory Ledger, còn available được tính `available_quantity = on_hand_quantity - reserved_quantity - safety_stock_quantity` (với `safety_stock_quantity` từ `store_skus`, tách biệt khỏi `low_stock_threshold`). Mỗi reservation phải khớp `order_item_id`, `store_sku_id`, source SKU và order store; release/consume lặp lại không tạo movement trùng.
3. **Order expiry:** Scheduler lock order, đọc lại order và payment attempts trong Transaction; chỉ `EXPIRED` khi deadline đã qua, chưa có primary `PAID` và không còn attempt hợp lệ được tạo trước deadline đang được Provider xử lý tới `provider_attempt_expires_at`. Release inventory/promotion và history/outbox phải idempotent.
4. **Payment convergence:** Callback/query/retry phải xác thực Provider/reference/amount/currency trước state change; lock attempt và order, ghi provider event, transition evidence và financial record theo business key. Current Database candidate có provider event nhưng thiếu query log/payment Ledger/reconciliation; đây là DB-007 blocker. Attempt `PAID` đầu tiên thuộc order được atomically chọn vào `orders.primary_payment_attempt_id`; primary không đổi.
5. **Excess collection:** mọi attempt `PAID` sau primary vẫn ghi nhận trong payment Ledger, không cộng vào `orders.primary_paid_amount`, không phục hồi order và tạo đúng một `refund_obligation` theo unique business key của khoản thu dư. Paid-after-cancel/expire tuân cùng invariant.
6. **Refund:** lock obligation và các projection liên quan; tổng `refund_transactions` đã ghi không vượt số tiền thực thu có thể hoàn, breakdown merchandise/delivery không vượt obligation; obligation/status/audit/outbox cập nhật nguyên tử. Current Database candidate chưa có field breakdown trên `refund_transactions` và chưa có refund history table; DB-008 phải được chốt trước implementation. Manual refund evidence không gọi Provider trong DB Transaction.
7. **Delivery:** lock `deliveries`, tính attempt number kế tiếp nguyên tử và tạo row `delivery_attempts` mới với unique `(delivery_id, attempt_number)`; attempt cũ không bị overwrite. Current Database candidate thiếu transition history table, nên failure/retry history phải được chốt trước Detailed Design. Retry chỉ là attempt mới trong luồng Xanh SM thủ công.
8. **SupportBackoffice:** staff scope và permission được kiểm tra server-side trong Transaction; complaint outcome và các mutation local sang Order/Inventory/Delivery/Refund phải cùng business operation key và audit. Current Database candidate chưa có persistence contract riêng cho complaint outcome. Trao đổi ngoài hệ thống không nằm trong DB Transaction.
9. **Outbox/audit:** business state và Outbox/audit record cần thiết phải được ghi cùng Transaction. Current Database candidate chỉ có `audit_logs`, không có `outbox_events`; Dispatcher at-least-once và handler Idempotency chưa thể triển khai durable nếu DB-010 chưa được xử lý. Polymorphic entity phải được verify trước khi xử lý.

Các invariant trên là application-level contract; FK, unique, index và `CHECK` chỉ là lớp bảo vệ bổ sung. Không có invariant nào cho phép guest tự đọc order, suy ownership bằng phone/email hoặc dùng `public_order_code` như access token.
