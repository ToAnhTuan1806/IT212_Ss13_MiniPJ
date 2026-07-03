# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

## Hệ thống Quản lý Chuỗi Phòng hát Karaoke (Karaoke Booking & POS)

---

### 1. GIỚI THIỆU CHUNG (INTRODUCTION)

#### 1.1 Mục đích (Purpose)

Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này nhằm định nghĩa chi tiết các yêu cầu chức năng, phi chức năng, và kiến trúc hệ thống cho dự án "Hệ thống Quản lý Chuỗi Phòng hát Karaoke (Karaoke Booking & POS)". Tài liệu đóng vai trò là kim chỉ nam cho đội ngũ phát triển, kiểm thử viên và các bên liên quan (Stakeholders) trong suốt quá trình xây dựng hệ thống.

#### 1.2 Phạm vi dự án (Scope)

Hệ thống được thiết kế để áp dụng cho mô hình chuỗi Karaoke (nhiều chi nhánh), giúp số hóa và tự động hóa toàn bộ quy trình vận hành. Các module cốt lõi bao gồm:

1. **Module Lễ tân & Đặt phòng (Booking & Reception):** Quản lý sơ đồ phòng trực quan thời gian thực, xử lý đặt phòng trước (Pre-booking), check-in, check-out và tự động tính tiền giờ.
2. **Module POS & Phục vụ (F&B Point of Sale):** Quản lý thực đơn, nhận order từ máy tính bảng của nhân viên phục vụ, tự động đồng bộ bill vào phòng hát.
3. **Module Quản trị & Kho (Admin & Inventory):** Quản lý danh mục phòng, nhân sự, khách hàng, quản lý kho hàng (nhập/xuất) và báo cáo doanh thu đa chiều.

#### 1.3 Thuật ngữ (Glossary)

- **POS:** Point of Sale (Điểm bán hàng).
- **F&B:** Food and Beverage (Đồ ăn và Thức uống).
- **Pre-booking:** Đặt phòng trước ngày/giờ đến.

---

### 2. YÊU CẦU NGƯỜI DÙNG & USER STORIES

Hệ thống có sự tham gia của 3 đối tượng người dùng (Actors) chính: Lễ tân, Nhân viên phục vụ, và Quản lý.

#### 2.1 Lễ tân (Receptionist)

- *Là Lễ tân*, tôi muốn xem sơ đồ trạng thái phòng trực quan (Trống, Đang hát, Đã đặt trước, Cần dọn) để điều phối khách nhanh chóng.
- *Là Lễ tân*, tôi muốn nhập thông tin đặt phòng trước (Tên khách, SĐT, Giờ đến, Loại phòng) để giữ chỗ cho khách.
- *Là Lễ tân*, tôi muốn thực hiện thao tác "Check-in" để hệ thống tự động bắt đầu tính giờ hát.
- *Là Lễ tân*, tôi muốn thực hiện "Check-out", xem tổng bill (tiền giờ + tiền dịch vụ F&B), áp dụng mã giảm giá (nếu có) và in hóa đơn thanh toán.

#### 2.2 Nhân viên phục vụ (Waitstaff)

- *Là Nhân viên phục vụ*, tôi muốn dùng Tablet để chọn phòng đang hát và thêm các món ăn/đồ uống khách gọi vào hóa đơn phòng đó mà không cần ghi giấy.
- *Là Nhân viên phục vụ*, tôi muốn xem danh sách các món khách vừa gọi để đi lấy đồ từ quầy bar/bếp một cách chính xác.
- *Là Nhân viên phục vụ*, tôi muốn cập nhật trạng thái phòng thành "Đã dọn dẹp xong" để Lễ tân biết phòng đã sẵn sàng đón khách mới.

#### 2.3 Quản lý (Manager)

- *Là Quản lý*, tôi muốn xem dashboard báo cáo tổng quan (doanh thu, tỷ lệ lấp đầy phòng) theo ngày/tuần/tháng để đưa ra quyết định kinh doanh.
- *Là Quản lý*, tôi muốn quản lý danh mục phòng (thêm mới, đổi giá tiền giờ linh hoạt theo khung giờ/ngày lễ).
- *Là Quản lý*, tôi muốn theo dõi tồn kho F&B thực tế (tự động trừ khi có order) để lên kế hoạch nhập hàng kịp thời.

---

### 3. YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS)

- **Hiệu năng (Performance):** Hệ thống phải phản hồi các thao tác đặt phòng, order món dưới 2 giây. Sơ đồ phòng phải được cập nhật real-time để tránh xung đột đặt phòng.
- **Tính sẵn sàng (Availability):** Hoạt động ổn định 24/7 với thời gian uptime đạt 99.9%. Có khả năng hoạt động offline tạm thời phần POS trong trường hợp mất mạng.
- **Bảo mật (Security):** Phân quyền truy cập chặt chẽ (Role-Based Access Control). Mật khẩu người dùng được mã hóa bảo mật. Có lưu lại lịch sử thao tác (Audit log) các thao tác giảm giá, hủy order để chống gian lận.

---

### 4. SƠ ĐỒ USE CASE (USE CASE DIAGRAM)

Sơ đồ thể hiện tương tác của các Actors với các tính năng của hệ thống, bao gồm các quan hệ `<<include>>` (bắt buộc) và `<<extend>>` (mở rộng).

```mermaid
flowchart LR
    %% Actors
    Receptionist(("Lễ tân"))
    Waitstaff(("Phục vụ"))
    Manager(("Quản lý"))

    %% System Boundary
    subgraph System["Hệ thống Quản lý Karaoke"]
        direction TB

        Login([Đăng nhập hệ thống])

        RoomMap([Quản lý sơ đồ phòng])
        PreBooking([Đặt phòng trước])
        CheckIn([Check-in])
        CheckOut([Check-out])
        Payment([Thanh toán hóa đơn])
        Discount([Áp dụng khuyến mãi])

        Order([Gọi món - Order F&B])
        Clean([Cập nhật dọn phòng])

        ManageRoom([Quản lý phòng & Giá])
        ManageInventory([Quản lý Kho hàng])
        Report([Xem báo cáo thống kê])

        %% Use Case Relationships
        CheckOut -.->|<<include>>| Payment
        Payment -.->|<<extend>>| Discount
    end

    %% Receptionist
    Receptionist --> Login
    Receptionist --> RoomMap
    Receptionist --> PreBooking
    Receptionist --> CheckIn
    Receptionist --> CheckOut

    %% Waitstaff
    Waitstaff --> Login
    Waitstaff --> RoomMap
    Waitstaff --> Order
    Waitstaff --> Clean

    %% Manager
    Manager --> Login
    Manager --> RoomMap
    Manager --> ManageRoom
    Manager --> ManageInventory
    Manager --> Report
```

---

### 5. SƠ ĐỒ HOẠT ĐỘNG (ACTIVITY DIAGRAM)

Luồng nghiệp vụ cốt lõi: Phục vụ khách hàng từ khi tiếp nhận đến khi thanh toán.

```mermaid
flowchart TD
    Start(["Khách đến Karaoke"]) --> A{"Khách đã đặt trước?"}
    A -- "Có" --> B["Lễ tân tìm thông tin Booking"]
    A -- "Không" --> C["Lễ tân kiểm tra sơ đồ phòng trống"]
    C --> D{"Còn phòng trống?"}
    D -- "Không" --> E(["Báo hết phòng / Kết thúc"])
    D -- "Có" --> F["Lễ tân chọn phòng phù hợp"]
    B --> F
    F --> G["Lễ tân thao tác Check-in"]
    G --> H["Hệ thống tự động bắt đầu tính giờ"]
    H --> I["Khách vào phòng hát"]
    
    I --> J{"Khách có gọi thêm món?"}
    J -- "Có" --> K["Phục vụ nhận Order qua thiết bị Tablet"]
    K --> L["Hệ thống lưu món vào Bill phòng và Trừ kho F&B"]
    L --> M["Bếp / Bar chuẩn bị đồ và Phục vụ mang lên phòng"]
    M --> J
    J -- "Không" --> N["Khách báo tính tiền"]
    
    N --> O["Lễ tân thao tác Check-out trên phần mềm"]
    O --> P["Hệ thống chốt giờ hát và Tính tổng tiền"]
    P --> Q{"Khách có mã giảm giá?"}
    Q -- "Có" --> R["Áp dụng Discount"]
    Q -- "Không" --> S["Khách tiến hành thanh toán"]
    R --> S
    S --> T["Lễ tân Đóng Bill, Hệ thống đổi trạng thái phòng thành 'Cần dọn dẹp'"]
    T --> U["Phục vụ dọn phòng xong và Cập nhật trạng thái thành 'Trống'"]
    U --> End(["Kết thúc"])
```

---

### 6. THIẾT KẾ CƠ SỞ DỮ LIỆU (DATABASE DESIGN)

#### 6.1 Sơ đồ Thực thể Liên kết (ERD)

Thiết kế bao quát hơn, theo dõi chi tiết từ hạng phòng, khách hàng thân thiết, đến các giao dịch thanh toán.

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : "managed by"
    USERS {
        int UserID PK
        string Username
        string PasswordHash
        string Role
    }

    CUSTOMERS ||--o{ BOOKINGS : "makes"
    CUSTOMERS {
        int CustomerID PK
        string FullName
        string Phone
        int RewardPoints
    }

    ROOM_CATEGORIES ||--o{ ROOMS : "categorizes"
    ROOM_CATEGORIES {
        int CategoryID PK
        string Name
        float BasePricePerHour
    }

    ROOMS ||--o{ BOOKINGS : "hosted in"
    ROOMS {
        int RoomID PK
        int CategoryID FK
        string RoomNumber
        int Capacity
        string Status
    }

    BOOKINGS ||--|| INVOICES : "generates"
    BOOKINGS {
        int BookingID PK
        int RoomID FK
        int CustomerID FK
        int UserID FK
        datetime BookingTime
        datetime CheckInTime
        datetime CheckOutTime
        string Status
    }

    INVOICES ||--o{ ORDER_ITEMS : "contains"
    INVOICES ||--o{ PAYMENTS : "paid via"
    INVOICES {
        int InvoiceID PK
        int BookingID FK
        float RoomTotalAmount
        float ServiceTotalAmount
        string DiscountCode
        float FinalAmount
        string PaymentStatus
    }

    PAYMENTS {
        int PaymentID PK
        int InvoiceID FK
        float Amount
        string PaymentMethod
        datetime PaymentTime
    }

    PRODUCTS ||--o{ ORDER_ITEMS : "ordered as"
    PRODUCTS {
        int ProductID PK
        string ProductName
        string Category
        float Price
        int StockQuantity
    }

    ORDER_ITEMS {
        int OrderItemID PK
        int InvoiceID FK
        int ProductID FK
        int Quantity
        float SubTotal
        datetime OrderTime
    }
```

#### 6.2 Từ điển dữ liệu (Data Dictionary)

Bảng mô tả các trường thông tin cốt lõi đảm bảo tính toàn vẹn và logic của hệ thống:

**1. Bảng BOOKINGS (Quản lý luồng khách hát)**

| Trường dữ liệu | Kiểu dữ liệu | Ràng buộc (Constraint) | Mô tả chi tiết & Logic nghiệp vụ |
| :--- | :--- | :--- | :--- |
| `BookingID` | INT | PK, Auto Increment | Khóa chính, tự động tăng định danh cho mỗi lượt khách. |
| `RoomID` | INT | FK, Not Null | Tham chiếu đến phòng. Phải validate phòng đang 'Trống' trước khi insert. |
| `CheckInTime` | DATETIME | Nullable | Ghi nhận mốc bắt đầu hát. Kích hoạt cron job hoặc tính toán tự động khi CheckOut. |
| `CheckOutTime`| DATETIME | Nullable | Ghi nhận lúc khách trả phòng. Tiền giờ = (CheckOut - CheckIn) x BasePricePerHour. |
| `Status` | VARCHAR(30) | Default 'Pending' | Các trạng thái: `Pending` (Đã đặt trước, chưa đến), `Checked-In` (Khách đang hát), `Completed` (Đã thanh toán xong), `Cancelled` (Đã hủy). |

**2. Bảng INVOICES (Quản lý thu chi)**

| Trường dữ liệu | Kiểu dữ liệu | Ràng buộc (Constraint) | Mô tả chi tiết & Logic nghiệp vụ |
| :--- | :--- | :--- | :--- |
| `InvoiceID` | INT | PK, Auto Increment | Khóa chính hóa đơn. |
| `RoomTotalAmount`| FLOAT | Not Null, Default 0 | Tổng tiền giờ (được phần mềm tự động tính từ Booking khi CheckOut). |
| `ServiceTotalAmount`| FLOAT| Not Null, Default 0 | Tổng tiền dịch vụ ăn uống, tự động tính bằng SUM(OrderItems.SubTotal). |
| `DiscountCode` | VARCHAR(50) | Nullable | Lưu mã giảm giá khách hàng cung cấp. |
| `FinalAmount` | FLOAT | Not Null, Default 0 | Thực thu = (RoomTotalAmount + ServiceTotalAmount) - Số tiền giảm từ DiscountCode. |
| `PaymentStatus`| VARCHAR(20) | Default 'Unpaid' | Trạng thái: `Unpaid` (Chưa thanh toán), `Paid` (Đã thanh toán). |

**3. Bảng PRODUCTS (Quản lý F&B và Tồn kho)**

| Trường dữ liệu | Kiểu dữ liệu | Ràng buộc (Constraint) | Mô tả chi tiết & Logic nghiệp vụ |
| :--- | :--- | :--- | :--- |
| `ProductID` | INT | PK, Auto Increment | Khóa chính. |
| `ProductName` | VARCHAR(255)| Not Null | Tên hiển thị trên menu Tablet của phục vụ. |
| `StockQuantity`| INT | Not Null, Default 0 | Số lượng tồn kho. Khi Phục vụ chốt Order, số lượng sẽ tự động trừ. Nếu <= 0, món đó tự động làm mờ (Disable) trên Menu để tránh order lố. |

---
