# CinemaManagement-WDP301

Hệ thống quản lý rạp chiếu phim đa chi nhánh (**Cinema Management System**), hỗ trợ đặt vé trực tuyến (Online Booking) qua cổng thanh toán VNPay và bán vé tại quầy (POS) tích hợp in vé/biên lai nhiệt 80mm.

---

## 1. Mô tả Nghiệp vụ

Hệ thống phục vụ vận hành chuỗi rạp chiếu phim đa chi nhánh với **4 vai trò người dùng** (`Role` trong `backend/prisma/schema.prisma`):

| Vai trò | Mô tả nghiệp vụ chính | Phân hệ giao diện |
|---|---|---|
| **`USER`** (Khách hàng) | Duyệt phim, xem lịch chiếu theo chi nhánh, chọn ghế & combo F&B, áp mã khuyến mãi, thanh toán trực tuyến qua VNPay, theo dõi đơn hàng & vé QR điện tử. | `/`, `/movies`, `/showtimes`, `/booking`, `/profile/orders` |
| **`STAFF`** (Nhân viên quầy / `TICKET_SELLER`) | Bán vé tại quầy (POS) trong phạm vi chi nhánh được phân công (`branchId`), nhận thanh toán tiền mặt (tính tiền thối) hoặc QR động, in vé/biên lai nhiệt 80mm, quét mã QR soát vé, xem ca làm việc. | `/staff/pos`, `/staff/orders`, `/staff/tickets/scan`, `/staff/my-shifts` |
| **`MANAGER`** (Quản lý chi nhánh) | Quản lý phòng chiếu, lịch chiếu, sản phẩm F&B, nhân sự, lịch làm việc và theo dõi thống kê doanh thu tại chi nhánh phụ trách. | `/manager/dashboard`, `/manager/rooms`, `/manager/showtimes`, `/manager/products`, `/manager/staff`, `/manager/work-schedules`, `/manager/statistics` |
| **`ADMIN`** (Quản trị hệ thống) | Quản lý toàn chuỗi chi nhánh, danh mục phim, quy tắc hệ số giá vé (`price-multipliers`), chương trình khuyến mãi, tài khoản người dùng, lịch làm việc và thống kê toàn hệ thống. | `/admin/dashboard`, `/admin/branches`, `/admin/films`, `/admin/price-multipliers`, `/admin/promotions`, `/admin/orders`, `/admin/users`, `/admin/work-schedules`, `/admin/statistics` |

### Các nghiệp vụ cốt lõi
- **Đặt vé & Giữ ghế tạm thời:** Ghế chuyển từ `EMPTY` → `RESERVED` trong **10 phút** (`600,000 ms`). Nếu quá hạn chưa thanh toán, worker BullMQ tự động hủy đơn (`EXPIRED`) và giải phóng ghế về `EMPTY`.
- **Thanh toán đa kênh:**
  - **Online:** Tạo URL thanh toán VNPay (ký `HMAC-SHA512`), xử lý kết quả qua Webhook IPN (`GET /payments/vnpay/ipn`) trong database transaction nguyên tử (chốt ghế `BOOKED`, sinh `Ticket(VALID)`, trừ tồn kho F&B).
  - **POS tại quầy:** Hỗ trợ tiền mặt (`CASH` — kiểm tra `cashReceived >= totalAmount` và tính `changeAmount`) hoặc Dynamic QR (VietQR / VNPay QR với cơ chế polling trạng thái).
- **Quản lý Rạp & Suất chiếu:** Quản lý chi nhánh, phòng chiếu, ma trận ghế, quy tắc giá vé theo khung giờ/loại ghế, và lịch chiếu.
- **F&B & Khuyến mãi:** Quản lý tồn kho combo/đồ ăn theo chi nhánh và kiểm tra điều kiện/giới hạn sử dụng mã giảm giá theo người dùng.

---

## 2. Tech Stack

### Backend (`backend/`)
- **Framework & Runtime:** NestJS 11, TypeScript 5.7, Node.js
- **Database & ORM:** MongoDB với Prisma ORM (`@prisma/client` 6.19.3)
- **Queue & Cache:** Redis (`ioredis`) + BullMQ (`@nestjs/bullmq`, `bullmq`) cho delayed job hết hạn giữ ghế
- **Event & Auth:** `@nestjs/event-emitter` (Internal Event Bus), `@nestjs/jwt`, `bcryptjs`
- **Thanh toán & Tiện ích:** `vnpay`, `@aws-sdk/client-s3` (Cloudflare R2 / S3 storage), `@nestjs-modules/mailer` + `handlebars` + `nodemailer`, `exceljs`, `@nestjs/swagger`, `class-validator` / `class-transformer`
- **Testing:** Jest, Supertest

### Frontend (`frontend/`)
- **Framework:** Next.js 16.3 (App Router), React 19, TypeScript 5
- **UI & Styling:** Tailwind CSS v4, `@base-ui/react`, `lucide-react`, `class-variance-authority`, `clsx`, `tailwind-merge`
- **QR & Tiện ích POS:** `qrcode.react` (hiển thị vé QR & Dynamic QR), `html5-qrcode` (quét mã QR soát vé)
- **Testing:** Vitest, Testing Library, Playwright

### Hạ tầng & CI/CD
- **Containerization:** Docker & Docker Compose (`docker-compose.yml` — Backend port `8010`, Frontend port `3000`)
- **CI/CD:** GitHub Actions (`.github/workflows/cicd.yaml`)

---

## 3. Kiến trúc Tổng thể Dự án

Dự án được tổ chức theo mô hình **Client–Server tách biệt** (`frontend/` và `backend/`), trong đó Backend theo kiến trúc **Modular Monolith** phân tầng (**Presentation → Application → Cross-Module Contracts → Domain → Infrastructure**), kết hợp **Event-Driven** (BullMQ & Internal Event Bus) để tách biệt xử lý đồng bộ và bất đồng bộ.

```mermaid
flowchart TB
    subgraph Clients["Clients (Next.js 16 App Router - :3000)"]
        WebCustomer["Customer Web<br/>(/movies, /booking, /profile)"]
        WebStaff["POS & Staff<br/>(/staff/pos, /staff/tickets/scan)"]
        WebAdmin["Manager & Admin<br/>(/manager/*, /admin/*)"]
    end

    subgraph Backend["Backend Modular Monolith (NestJS 11 - :8010)"]
        direction TB
        subgraph Presentation["Presentation Layer (Boundary)"]
            AuthCtrl["Auth / User / Staff Controllers"]
            CatalogCtrl["Movie / Branch / Room / Product / Promotion / PriceRule"]
            ShowtimeCtrl["Showtime / ShowtimeManagement Controllers"]
            OrderCtrl["Order / PosStaff / VnpayReturn / Statistics Controllers"]
        end

        subgraph Application["Application Layer (Control & Contracts)"]
            Services["Domain Services<br/>(OrderService, PosOrderService, Showtime, Catalog, IAM...)"]
            Contracts["Cross-Module Contracts<br/>(ShowtimeBooking, Ticket, Product, Promotion, Payment)"]
            Workers["BullMQ Consumers<br/>(OrderExpirationConsumer)"]
        end

        subgraph Infra["Infrastructure Layer"]
            Prisma["PrismaService"]
            BullMQ["BullMQ / Redis"]
            EventBus["InternalEventBus"]
            ExtServices["VNPay / R2 Storage / Mailer"]
        end
    end

    subgraph DataAndExternal["Data & External Services"]
        MongoDB[("MongoDB")]
        Redis[("Redis")]
        VNPay["VNPay Gateway"]
        R2["Cloudflare R2 / S3"]
        Printer["Máy in nhiệt 80mm"]
    end

    WebCustomer -->|REST / JSON| Presentation
    WebStaff -->|REST / JSON| Presentation
    WebStaff -.->|In hóa đơn| Printer
    WebAdmin -->|REST / JSON| Presentation

    Presentation --> Services
    Services <--> Contracts
    Services --> Prisma
    Services -.-> BullMQ
    Services -.-> EventBus
    Services --> ExtServices

    BullMQ <--> Redis
    Workers <--> BullMQ
    Workers --> Prisma
    Prisma <--> MongoDB
    ExtServices <--> VNPay
    ExtServices <--> R2
```

### Cấu trúc thư mục chính

```text
CinemaManagement-WDP301/
├── backend/
│   ├── prisma/              # Prisma schema (MongoDB) & cấu hình database
│   └── src/modules/         # Các module nghiệp vụ: admin, auth, branch, infra,
│                            # movie, order, payment, pricerule, product,
│                            # promotion, room, showtime, showtime-management,
│                            # staff, statistics, user, work
├── frontend/
│   ├── app/                 # Next.js App Router (routes theo vai trò)
│   ├── components/          # UI components (orders, staff, admin, statistics, ui...)
│   └── lib/                 # API clients, hooks, types, constants, utils
├── docs/
│   ├── ticket-booking/      # Tài liệu & sơ đồ UML/BCE phân hệ đặt vé
│   └── plans/               # Tài liệu thiết kế DB (ERD), kế hoạch & báo cáo kiểm thử
└── docker-compose.yml       # Khởi chạy container backend (:8010) & frontend (:3000)
```

---

## 4. Kiến trúc & Sơ đồ Phân hệ Đặt vé (`docs/ticket-booking/`)

Phân hệ đặt vé là luồng nghiệp vụ trọng tâm của hệ thống, được chuẩn hóa theo **UML 2.x**, **BCE Architecture Pattern (Boundary – Control – Entity)** và **Event-Driven**. Chi tiết xem tại [`docs/ticket-booking/overview.md`](./docs/ticket-booking/overview.md).

### Đối soát 2 luồng đặt vé

| Tiêu chí | Đặt vé Trực tuyến (Online - `USER`) | Bán vé tại Quầy (POS - `STAFF`) |
|---|---|---|
| **Controller (Boundary)** | `OrderController`, `VnpayReturnController` | `PosStaffController` |
| **Service (Control)** | `OrderService` | `PosOrderService` |
| **Phạm vi dữ liệu** | Toàn hệ thống (khách tự chọn chi nhánh) | Ràng buộc theo `staffContext.branchId` |
| **Thanh toán** | Cổng thanh toán VNPay (IPN Webhook) | Tiền mặt (`CASH` + tính tiền thối) / Dynamic QR |
| **Cơ chế giữ chỗ** | 10 phút (`BullMQ` delayed job tự nhả ghế khi hết hạn) | Giữ ghế theo chi nhánh, hoàn tất tức thời hoặc hủy tại quầy |
| **Cấp phát vé** | Vé số `Ticket(VALID)` + mã QR trên Web/App | Vé `Ticket(VALID)` + cấu trúc in biên lai nhiệt 80mm |

### Luồng tương tác tổng quan (Online & POS)

```mermaid
flowchart LR
    subgraph Online["Luồng Đặt vé Online (USER)"]
        O1["1. Chọn suất, ghế, F&B<br/>POST /orders/booking"] --> O2["2. Giữ ghế RESERVED (10p)<br/>+ BullMQ order-expiration"]
        O2 --> O3["3. Tạo URL VNPay<br/>POST /orders/:id/vnpay"]
        O3 --> O4{"4. Kết quả<br/>IPN / Timeout"}
        O4 -->|IPN 00| O5["Transaction: Order PAID,<br/>Ghế BOOKED, Ticket VALID,<br/>Trừ kho F&B"]
        O4 -->|Hết 10p| O6["Worker: Order EXPIRED,<br/>Nhả ghế EMPTY"]
    end

    subgraph POS["Luồng Bán vé tại Quầy (STAFF)"]
        P1["1. Chọn suất theo branchId<br/>POST /staff/pos/orders"] --> P2["2. Tạo đơn PENDING<br/>& giữ ghế chi nhánh"]
        P2 --> P3{"3. Thanh toán<br/>tại quầy"}
        P3 -->|CASH| P4["Kiểm tra tiền nhận<br/>& tính tiền thối"]
        P3 -->|QR| P5["Sinh Dynamic QR<br/>& poll trạng thái"]
        P4 --> P6["Transaction: Ghế BOOKED,<br/>Ticket VALID, Trừ kho"]
        P5 --> P6
        P6 --> P7["In vé & biên lai nhiệt 80mm"]
    end
```

### Danh mục sơ đồ chi tiết trong `docs/ticket-booking/`

| Loại sơ đồ | Tập tin | Mô tả |
|---|---|---|
| **Tổng quan kỹ thuật** | [`overview.md`](./docs/ticket-booking/overview.md) | Quy chuẩn UML/BCE, kiến trúc 2 luồng và ma trận đối soát |
| **Class Diagram** | [`class-diagram.mmd`](./docs/ticket-booking/class-diagram.mmd) | Mô hình lớp hiện thực (Controllers, Services, Contracts, Entities, Events, Enums) |
| **Package Diagram** | [`backend-package-diagram.mmd`](./docs/ticket-booking/backend-package-diagram.mmd) | Cấu trúc phân tầng Backend NestJS (Presentation, Application, Contracts, Domain, Infra) |
| **Package Diagram** | [`frontend-package-diagram.mmd`](./docs/ticket-booking/frontend-package-diagram.mmd) | Cấu trúc phân tầng Frontend Next.js (App Router, Components, Data Access, Core/Types) |
| **Online Sequence (Tổng thể)** | [`online/online-booking-sequence.mmd`](./docs/ticket-booking/online/online-booking-sequence.mmd) | Toàn bộ luồng đặt vé Online từ giữ chỗ đến IPN & hết hạn |
| **Online Stage 1–5** | [`stage1-reservation.mmd`](./docs/ticket-booking/online/stage1-reservation.mmd) · [`stage2-payment-url.mmd`](./docs/ticket-booking/online/stage2-payment-url.mmd) · [`stage3-ipn-webhook.mmd`](./docs/ticket-booking/online/stage3-ipn-webhook.mmd) · [`stage3-ipn-and-return.mmd`](./docs/ticket-booking/online/stage3-ipn-and-return.mmd) · [`stage4-client-return.mmd`](./docs/ticket-booking/online/stage4-client-return.mmd) · [`stage5-hold-expiration.mmd`](./docs/ticket-booking/online/stage5-hold-expiration.mmd) | Chi tiết từng giai đoạn: giữ ghế 10p, tạo URL VNPay, xử lý IPN, return client và worker hết hạn |
| **POS Sequence (Tổng thể)** | [`pos/pos-booking-sequence.mmd`](./docs/ticket-booking/pos/pos-booking-sequence.mmd) | Toàn bộ luồng bán vé tại quầy theo chi nhánh |
| **POS Stage 1–3** | [`stage1-order-creation.mmd`](./docs/ticket-booking/pos/stage1-order-creation.mmd) · [`stage2-counter-payment.mmd`](./docs/ticket-booking/pos/stage2-counter-payment.mmd) · [`stage3-receipt-printing.mmd`](./docs/ticket-booking/pos/stage3-receipt-printing.mmd) | Chi tiết tạo đơn POS, thanh toán tiền mặt / Dynamic QR và in hóa đơn nhiệt 80mm |

---

## 5. Tài liệu Liên quan khác

- **Thiết kế Cơ sở dữ liệu:** [`docs/plans/database/conceptual-erd.md`](./docs/plans/database/conceptual-erd.md), [`docs/plans/database/database-design.md`](./docs/plans/database/database-design.md)
- **Báo cáo Kiểm thử:** [`docs/plans/system-test/SYSTEM_TEST_REPORT.md`](./docs/plans/system-test/SYSTEM_TEST_REPORT.md), [`docs/plans/system-test/UNIT_TEST_REPORT.md`](./docs/plans/system-test/UNIT_TEST_REPORT.md)

---

## 6. Tài khoản Test theo Vai trò

| Vai trò | Phạm vi | Email | Mật khẩu |
|---|---|---|---|
| **Customer (`USER`)** | Toàn hệ thống | `customer1@cinema.local` | `12345678` |
| **Admin (`ADMIN`)** | Toàn hệ thống | `admin@cinema.local` | `12345678` |
| **Manager (`MANAGER`)** | Chi nhánh Nam Sài Gòn | `manager.namsaigon@cinema.local` | `12345678` |
| **Staff (`STAFF`)** | Chi nhánh Nam Sài Gòn | `staff.namsaigon@cinema.local` | `12345678` |
