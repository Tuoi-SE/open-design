# EDGE CASES & ERROR HANDLING — COMPREHENSIVE CATALOG
> **Mục đích**: Toàn bộ tình huống bất thường (edge cases) + error states + recovery flows.
> **Triết lý**: Mỗi error phải có (1) clear message, (2) clear action, (3) recovery path.
> **Không bao giờ**: Hiển thị raw error từ server, hoặc để user "mắc kẹt" không biết làm gì.

---

## 1. PHÂN LOẠI ERROR (Error Taxonomy)

### 1.1. Theo nguồn gốc

| Loại | Mô tả | UI Pattern | Severity |
|---|---|---|---|
| **Network** | Mất mạng, timeout, DNS fail | Toast + retry | High |
| **Validation** | Form input sai (client-side) | Inline error + shake | Low |
| **Business logic** | Tag conflict, order already closed | Toast + explanation | Medium |
| **Permission** | Không đủ quyền (403) | Block screen hoặc toast | High |
| **Auth** | Token expired, locked account | Auto-logout + redirect | Critical |
| **Not found** | Resource không tồn tại (404) | Status page hoặc empty state | Low |
| **Server** | 500, 502, 503 | Status page + retry | Critical |
| **Rate limit** | 429 quá nhiều request | Toast + countdown | Medium |
| **Conflict** | Optimistic update failed | Toast + rollback | Medium |
| **Hardware** | BLE disconnected, camera denied | BottomSheet + action | High |
| **Race condition** | 2 user cùng edit | Toast + refresh | Medium |

### 1.2. Theo UI container

| Container | Use case | Example |
|---|---|---|
| **Toast** | Quick feedback, không block | "Đã lưu", "Lỗi kết nối" |
| **Inline form error** | Form validation | "Email không hợp lệ" |
| **Modal/Dialog** | Confirm action, prevent mistake | "Bạn có chắc muốn xóa?" |
| **Inline page error** | Page-level error block | "Không tải được danh sách" |
| **Status page** | Full-page error | 404, 500, 503 |
| **Block screen** | Permission denied | "Bạn không có quyền" |
| **Bottom sheet** | Mobile-specific | "Chưa kết nối đầu đọc" |
| **Empty state** | No data (not really error) | "Chưa có sản phẩm" |

---

## 2. NETWORK ERRORS (Chi tiết)

### 2.1. Mất kết nối (Offline)

#### Web
- **Detection**: `navigator.onLine` + axios `Network Error`
- **UI**:
  - Toast ở góc trên-phải: "Mất kết nối mạng" (amber, có icon WifiOff)
  - Auto-dismiss: KHÔNG (persistent cho đến khi online)
  - Khi online trở lại: toast "Đã kết nối lại" (green, 3s)
- **Behavior**:
  - Mutations queue lại (nếu có optimistic UI)
  - Background refetch pause
  - Banner sticky ở top: "Đang offline - một số tính năng bị giới hạn"

#### Mobile
- **Detection**: `NetInfo` API + axios interceptor
- **UI**:
  - Red banner sticky dưới header: "Bạn đang offline - X chờ gửi"
  - Banner có X icon để close
- **Behavior**:
  - Scan session vẫn hoạt động (local buffer)
  - Submit queue vào outbox
  - Khi online: auto-flush outbox (background)

### 2.2. Timeout (Request quá lâu)

- **Threshold**: 30s (axios default)
- **UI**: Toast "Yêu cầu quá thời gian - vui lòng thử lại" (amber, có icon Clock)
- **Action button trong toast**: "Thử lại" (primary, nhỏ)
- **Behavior**:
  - Cancel request
  - Clear loading state
  - Không retry tự động (để user quyết định)

### 2.3. 5xx Server Error

- **UI (web)**: Redirect đến `/status/500` (full page)
  - Layout: Center icon ServerCrash 120px + heading "Lỗi máy chủ" + subtext + button "Thử lại" + "Về dashboard"
- **UI (mobile)**: Full-screen error view
  - Same icon + message + button "Thử lại" + "Về trang chính"
- **Behavior**:
  - Log error to telemetry
  - Không auto-retry (5xx có thể persistent)
  - User phải manual retry

### 2.4. 502/503/504 Gateway

- **UI**: Same as 500 nhưng message khác:
  - 502: "Bad Gateway - Server tạm thời không phản hồi"
  - 503: "Dịch vụ không khả dụng - Vui lòng thử lại sau vài phút"
  - 504: "Gateway Timeout - Phản hồi quá chậm"
- **Behavior**:
  - Có thể retry sau 30s với exponential backoff
  - Nếu là critical action: hiện banner "Hệ thống đang bảo trì"

### 2.5. 429 Rate Limit

- **UI**: Toast "Quá nhiều yêu cầu - Vui lòng thử lại sau X giây" (amber, có icon AlertTriangle)
- **Behavior**:
  - Nếu có Retry-After header: hiện countdown
  - Auto-retry sau countdown (chỉ cho GET request)
  - Mutations: user phải manual retry

### 2.6. Socket.IO Disconnect (Web only)

- **UI**:
  - Toast persistent: "Mất kết nối real-time" (amber)
  - Notification dot ở header chuyển từ green → red
- **Behavior**:
  - Auto-reconnect với exponential backoff (1s, 2s, 4s, 8s, max 30s)
  - Khi reconnect: refetch all queries để sync data
  - Hiển thị "Đang đồng bộ dữ liệu..." (loading skeleton refresh)

---

## 3. AUTH ERRORS

### 3.1. Login failed

#### Sai username/password
- **UI**: Inline form error (red banner trên đầu form)
- **Message**: "Tên đăng nhập hoặc mật khẩu không đúng"
- **Action**: Không có button, user sửa và submit lại
- **Animation**: Form shake 1 lần (300ms)

#### Account locked (5 failed attempts)
- **UI**: Banner kèm icon Lock
- **Message**: "Tài khoản tạm thời bị khóa do nhập sai nhiều lần. Vui lòng thử lại sau 15 phút."
- **Action**: Hiển thị countdown "Thử lại sau 14:32"
- **Animation**: Form shake mạnh hơn (500ms)

#### Email not verified
- **UI**: Modal
- **Message**: "Email chưa được xác thực. Vui lòng kiểm tra hộp thư."
- **Action buttons**:
  - "Gửi lại email" (primary)
  - "Đóng" (secondary)

#### mustChangePassword = true
- **UI**: Sau login success, redirect → `/change-password`
- **Pre-filled**: Mật khẩu hiện tại (nếu admin đặt temp password)

### 3.2. Token expired (401 mid-session)

- **Detection**: Axios interceptor bắt 401 → call `/auth/refresh` → nếu fail → logout
- **UI**:
  - Toast: "Phiên đăng nhập hết hạn" (red)
  - Auto redirect → `/login` (web) hoặc LoginScreen (mobile)
  - Preserve returnUrl (sau login → về trang cũ)
- **Behavior**:
  - Clear local storage (tokens, user data)
  - Pause all queries
  - Modal "Phiên hết hạn" trước khi redirect (optional, cho user thấy thông báo)

### 3.3. PIN verify failed (Mobile first-time)

- **UI**: Toast "Mã PIN không đúng" (red, có icon XCircle)
- **Animation**: OTP slots shake (300ms)
- **Auto-clear**: Clear OTP fields sau 500ms
- **Counter**: "Bạn còn 4 lần thử" (nếu backend giới hạn)
- **Locked**: Sau 5 lần → block tạm thời

### 3.4. Refresh token rotation fail

- **UI**: Same as Token expired
- **Behavior**:
  - Logout all devices
  - Toast: "Không thể làm mới phiên. Vui lòng đăng nhập lại."

---

## 4. VALIDATION ERRORS (Form-level)

### 4.1. Inline field errors

#### Required field empty
- **Visual**:
  - Border đổi red-500 (200ms)
  - Background subtle: bg-red-50/30
  - Error message slide-down 4px + fade (200ms) bên dưới
  - Icon AlertCircle bên trái input (fade in 200ms)
- **Message** (Vietnamese):
  - Text: "Trường này là bắt buộc"
  - Email: "Vui lòng nhập email"
  - Password: "Vui lòng nhập mật khẩu"
  - Select: "Vui lòng chọn"
  - Number: "Vui lòng nhập số"
- **Behavior**:
  - Show error khi blur (không show khi đang type)
  - Hide error khi user sửa (validation lại real-time)
  - Scroll into view nếu ngoài viewport (smooth)

#### Invalid format
- **Visual**: Same as above
- **Messages**:
  - Email sai format: "Email không hợp lệ. Ví dụ: name@example.com"
  - Password yếu: "Mật khẩu phải có ít nhất 8 ký tự, bao gồm chữ hoa, thường, số và ký tự đặc biệt"
  - Phone VN sai: "Số điện thoại không hợp lệ. Vui lòng nhập số Việt Nam (10 số, bắt đầu bằng 0)"
  - EPC sai: "EPC phải là chuỗi hex viết hoa, tối đa 100 ký tự"
  - Quantity âm: "Số lượng phải ≥ 1"
  - SKU trùng: "SKU đã tồn tại. Vui lòng chọn SKU khác"

#### Server validation
- **Visual**: Same as above
- **Behavior**: Server trả về 400 với `details` field chứa errors per field
- **Mapping**: Map server field errors → UI inline errors

### 4.2. Form-level errors

#### Submit với errors
- **Visual**:
  - Focus first invalid field
  - Scroll into view (smooth)
  - Shake field (300ms)
  - Toast: "Vui lòng kiểm tra lại các trường được đánh dấu" (amber)
- **Behavior**: Không call API nếu có validation errors

#### Duplicate submission prevention
- **Visual**: Button disabled, spinner inside
- **Behavior**: Nếu user double-click, request thứ 2 bị block

### 4.3. Async validation (username/email check)

- **Trigger**: 500ms sau khi user ngừng typing
- **Visual**:
  - Spinner nhỏ bên phải input
  - Kết quả: check xanh (✓ Available) hoặc X đỏ (✗ Taken)
  - Border color update theo kết quả
- **Messages**:
  - "Tên đăng nhập có thể sử dụng" (green)
  - "Tên đăng nhập đã tồn tại" (red)
  - "Email có thể sử dụng" (green)
  - "Email đã được sử dụng" (red)

---

## 5. BUSINESS LOGIC ERRORS

### 5.1. Tag-related errors

#### TAG_IN_PENDING_TRANSFER
- **Context**: User cố assign tag đang trong transfer
- **UI**: Toast error (red) với detail
- **Message**: "Không thể thao tác: 5 thẻ đang trong lệnh điều chuyển. Vui lòng hủy hoặc hoàn tất lệnh trước."
- **Action**: "Xem lệnh đang mở" (link → /transfers)

#### TAG_NOT_AT_SOURCE
- **Context**: Transfer confirm, có tag không ở source location
- **UI**: Toast error với counter breakdown
- **Message**: "Lỗi xác nhận: 3 thẻ không ở kho nguồn. Vui lòng kiểm tra lại."
- **Detail**: List 3 EPCs (có thể copy)

#### TAG_ALREADY_COMPLETED
- **Context**: Assign product to session có tag đã COMPLETED
- **UI**: Modal block
- **Message**: "Phiên quét có 2 thẻ đã hoàn tất. Không thể gán lại sản phẩm."
- **Action**: "Xem chi tiết phiên" (primary) / "Đóng" (secondary)

#### TAG_DUPLICATE
- **Context**: User quét cùng 1 EPC 2 lần trong session
- **Behavior**: Auto-dedupe (2s window), không show error
- **Visual**: Counter không tăng, subtle toast "Thẻ đã quét" (gray, 2s)

#### TAG_INVALID_EPC
- **Context**: EPC format sai (không phải hex, quá dài)
- **UI**: Toast "EPC không hợp lệ: ABC-..." (red)
- **Behavior**: Bỏ qua, không add vào session

### 5.2. Order-related errors

#### ORDER_ALREADY_CLOSED
- **Context**: Submit scan vào order đã COMPLETED/CANCELLED
- **UI**: Toast warning "Phiếu đã chốt" (amber)
- **Action**: "Tạo phiếu mới" (link)

#### ORDER_INSUFFICIENT_TAGS
- **Context**: Submit scan nhưng chưa đủ quantity
- **UI**: Toast warning + list missing
- **Message**: "Còn 3 mặt hàng chưa đủ: Áo thun (2), Quần jean (1)"

#### ORDER_PENDING_ITEMS
- **Context**: Cancel order có items đang IN_PROGRESS
- **UI**: ConfirmDialog
- **Message**: "Đơn hàng đang được quét. Hủy sẽ dừng phiên quét. Bạn có chắc?"
- **Variant**: danger

### 5.3. Transfer-related errors

#### TRANSFER_DESTINATION_INVALID
- **Context**: Update destination không match route constraint
- **UI**: Toast error với explanation
- **Message**: "Không thể chuyển đến kho này. Lộ trình cho phép: Kho tổng (WAREHOUSE) hoặc Khách hàng (HOTEL/RESORT/SPA/CUSTOMER)."

#### TRANSFER_TAGS_IN_OTHER_TRANSFER
- **Context**: Tạo transfer mới, có tag đang trong transfer khác
- **UI**: Validation summary trong CreateTransferModal (đã có)
- **Behavior**: Block submit, highlight conflicting tags

### 5.4. Location-related errors

#### LOCATION_HAS_TAGS
- **Context**: Soft-delete location có tags
- **UI**: Toast error
- **Message**: "Không thể xóa vị trí vì còn 45 thẻ đang ở đây. Vui lòng chuyển thẻ sang vị trí khác trước."

#### LOCATION_HAS_CHILDREN
- **Context**: Delete location có child warehouses
- **UI**: Toast error
- **Message**: "Vị trí có 2 kho con. Vui lòng xóa các kho con trước."

### 5.5. User-related errors

#### LAST_SUPER_ADMIN
- **Context**: Disable/delete user là SUPER_ADMIN cuối cùng
- **UI**: Toast error
- **Message**: "Không thể vô hiệu hóa super admin cuối cùng. Hãy tạo super admin khác trước."

#### CANNOT_DELETE_SELF
- **Context**: User cố disable chính mình
- **UI**: Button disabled với tooltip "Bạn không thể tự vô hiệu hóa"

---

## 6. PERMISSION ERRORS (403)

### 6.1. Block screen (full page)

**Khi nào**: User navigate đến route không có quyền
**UI** (full page):
- Center icon ShieldAlert 120px (slate-300)
- Heading: "Bạn không có quyền truy cập trang này" (24px font-bold)
- Subtext: "Vui lòng liên hệ quản trị viên nếu bạn cần quyền." (slate-500)
- Buttons:
  - "Về trang chính" (primary, → /(tabs) mobile hoặc /sessions web)
  - "Đăng xuất" (secondary, danger)

**Layout** (web):
```
┌────────────────────────────────────┐
│                                    │
│         [ShieldAlert icon]         │
│                                    │
│    Bạn không có quyền truy cập     │
│                                    │
│   Vui lòng liên hệ quản trị       │
│                                    │
│   [Về trang chính] [Đăng xuất]     │
│                                    │
└────────────────────────────────────┘
```

### 6.2. Action-level (toast)

**Khi nào**: User click button mà backend trả 403
**UI**: Toast "Bạn không có quyền thực hiện hành động này" (red, có icon ShieldX)
**Behavior**: Optimistic update rollback

### 6.3. Row-level (hide)

**Khi nào**: Một số rows có permission riêng (e.g., transfer user tạo)
**UI**: Row hiển thị nhưng action buttons bị ẩn
**Example**: WAREHOUSE_MANAGER chỉ thấy button "Nhận" trên transfers của kho mình

---

## 7. NOT FOUND (404)

### 7.1. Resource not found

#### Web
- **Inline**: Red border card "Không tìm thấy dữ liệu" + button "Quay lại"
- **Modal**: Nếu đang mở modal (e.g., edit tag), close modal + toast + redirect list

#### Mobile
- **Full-screen**: Center icon FileX 80px + "Không tìm thấy" + button "Về trang chính"
- **Inline**: Empty state component

### 7.2. Page not found

- Redirect to `/status/404` (web) hoặc show full-screen 404 view (mobile)
- Layout: Icon 120px + heading "Không tìm thấy trang" + subtext "Trang bạn tìm không tồn tại hoặc đã bị xóa" + button "Về dashboard"

---

## 8. CONFLICT & RACE CONDITIONS

### 8.1. Concurrent edit (2 users edit cùng order)

- **Detection**: Backend trả 409 Conflict + lastModified timestamp
- **UI**:
  - Modal "Có người khác vừa chỉnh sửa"
  - 2 options:
    - "Xem phiên bản mới nhất" (refresh, mất unsaved changes)
    - "Ghi đè" (force save, có confirm)
  - Highlight conflicting fields (nếu backend trả diff)
- **Conflict visualization**:
  ```
  Trường "Location":
  - Bản của bạn: Xưởng A
  - Bản mới nhất: Xưởng B
  ```

### 8.2. Tag assigned bởi user khác (mid-session)

- **Detection**: Socket event `tagsUpdated` với assigned status
- **UI**:
  - Row trong session flash amber (1s)
  - Toast "Thẻ X vừa được gán sản phẩm bởi user khác"
  - Auto-refresh session detail
  - User cần refresh hoặc auto-reload (optional)

### 8.3. Session expired khi đang edit

- **Detection**: 401 mid-mutation
- **UI**:
  - Toast "Phiên hết hạn - Đang lưu nháp..."
  - Auto-save form vào localStorage (web) hoặc MMKV (mobile)
  - Khi user login lại: hỏi "Khôi phục bản nháp?"
    - "Khôi phục" (primary)
    - "Bỏ qua" (secondary)

---

## 9. HARDWARE ERRORS (Mobile)

### 9.1. BLE not connected

#### First-time
- **UI**: BottomSheet nhỏ (200px) từ dưới lên
- **Content**:
  - Icon Bluetooth-off 48px (slate-400)
  - "Chưa kết nối đầu đọc"
  - Subtext "Vui lòng kết nối thiết bị để bắt đầu quét"
  - Button "Đi đến cài đặt" (primary, full width)
  - Checkbox "Không hiển thị lại" (lưu vào MMKV)

#### Mid-scan (BLE disconnect)
- **UI**:
  - Toast: "Mất kết nối đầu đọc" (red, persistent)
  - Counter stop pulse
  - Action bar disabled
  - Banner: "Đang cố gắng kết nối lại..." (amber, có spinner)
- **Auto-retry**: 3 lần (1s, 2s, 4s)
- **After 3 fails**:
  - Banner persistent "Không thể kết nối lại"
  - Button "Kết nối thủ công" → /connect

### 9.2. BLE permission denied

- **UI**: Inline error trong /connect screen
- **Message**: "Cần cấp quyền Bluetooth để quét thiết bị"
- **Action**:
  - "Mở cài đặt" (primary, → system settings)
  - "Thử lại" (secondary, gọi lại request)

### 9.3. Camera permission denied (Web QR scan)

- **UI**: Inline error trong QR scanner modal
- **Message**: "Cần cấp quyền camera để quét mã QR"
- **Action**:
  - "Mở cài đặt" (primary)
  - "Nhập thủ công" (secondary, switch to text input)

### 9.4. Location permission denied (Android BLE)

- **UI**: BottomSheet tương tự BLE permission
- **Message**: "Cần cấp quyền vị trí để quét thiết bị Bluetooth (yêu cầu của Android)"
- **Action**:
  - "Mở cài đặt"
  - "Thử lại"

### 9.5. Reader error (malfunction)

- **UI**:
  - Toast: "Lỗi đầu đọc: Mất kết nối" (red)
  - Status badge chuyển red
  - Action bar disabled
- **Recovery**:
  - Auto-reconnect 3 lần
  - Nếu fail: button "Khởi động lại đầu đọc" → ConfirmDialog → reboot
  - Nếu reboot fail: "Liên hệ hỗ trợ kỹ thuật"

### 9.6. Out of memory (Mobile)

- **Detection**: App nhận memory warning
- **UI**:
  - Toast: "Bộ nhớ thấp - Một số tính năng có thể bị giới hạn"
  - Auto-clear scan buffer cũ
  - Auto-save session
- **Behavior**:
  - Limit số tags hiển thị (max 500)
  - Lazy load ảnh
  - Tắt animation (auto reduced motion)

### 9.7. Low battery

- **UI**:
  - Banner ở /connect: "Pin yếu (15%) - Vui lòng sạc"
  - Reader status: thêm icon battery
- **Behavior**:
  - Giảm scan frequency (chỉ áp dụng nếu user set)
  - Tắt haptic (optional)

---

## 10. EDGE CASES — UNUSUAL SCENARIOS

### 10.1. Empty results

| Screen | Empty message | Subtext | CTA |
|---|---|---|---|
| Categories | "Chưa có danh mục nào" | "Tạo danh mục đầu tiên để bắt đầu" | "Tạo danh mục" |
| Products | "Chưa có sản phẩm nào" | "Tạo sản phẩm và gán danh mục" | "Tạo sản phẩm" |
| Tags | "Chưa có thẻ RFID nào" | "Tạo thẻ trắng hoặc import từ Excel" | "Tạo thẻ" + "Import" |
| Tags (filtered) | "Không tìm thấy thẻ nào" | "Thử thay đổi bộ lọc hoặc từ khoá" | "Xóa bộ lọc" |
| Orders | "Chưa có đơn hàng nào" | "Tạo đơn nhập/xuất kho" | "Tạo đơn" |
| Sessions | "Chưa có phiên quét" | "Bắt đầu quét từ mobile hoặc tạo phiếu" | "Tạo phiếu" |
| Locations | "Chưa có vị trí" | "Tạo vị trí kho đầu tiên" | "Tạo vị trí" |
| Transfers | "Chưa có lệnh điều chuyển" | "Tạo lệnh từ phiên quét" | "Xem phiên" |
| Deliveries | "Chưa có đơn giao hàng" | "Tạo đơn từ lệnh điều chuyển đã hoàn tất" | — |
| Returns | "Chưa có phiếu hoàn" | "Tạo phiếu hoàn từ delivery đã giao" | "Tạo hoàn" |
| Users | "Chưa có người dùng" | "Tạo tài khoản đầu tiên" | "Tạo người dùng" |
| Inventory | "Chưa có dữ liệu tồn kho" | "Bắt đầu nhập kho để xem thống kê" | "Tạo đơn nhập" |
| Activity logs | "Chưa có hoạt động" | "Hoạt động sẽ được ghi lại tự động" | — |
| Find tag (search) | "Không tìm thấy sản phẩm" | "Thử từ khoá khác" | — |
| Live scan (idle) | "Đang chờ quét thẻ mới..." | "Kết nối mobile để bắt đầu" | — |
| Connect reader | "Chưa có thiết bị" | "Nhấn QUÉT THIẾT BỊ" | (button) |
| Permissions matrix | "Không có rule phù hợp" | "Thay đổi bộ lọc" | "Xóa bộ lọc" |

### 10.2. Long lists (>100 items)

- **Web**: Pagination (10/25/50/100 per page) — đã có
- **Mobile**:
  - FlashList virtualization (đã có)
  - Infinite scroll (load more on bottom)
  - "Tải thêm..." button ở bottom

### 10.3. Long text overflow

- **Truncate**: 1 line với ellipsis (Tên sản phẩm dài)
- **Wrap**: 2-3 lines max (Description)
- **Tooltip on hover**: Full text
- **Modal expansion**: Click row mở detail modal (cho descriptions dài)

### 10.4. Multiple files (Upload)

- **Limit**: Max 5 files, mỗi file 5MB
- **UI**:
  - Drag-drop zone (dashed border, hover scale 1.02)
  - File list dưới zone với progress bar mỗi file
  - Remove button (X) trên mỗi file
- **Errors**:
  - File too large: "File X vượt quá 5MB"
  - Wrong type: "Chỉ chấp nhận JPEG, PNG, WebP, GIF"
  - Too many: "Tối đa 5 files"

### 10.5. Date/Time edge cases

- **Past dates**: Cho phép chọn (cho orders, sessions)
- **Future dates**: Cho phép cho scheduled orders (nếu có feature)
- **Today**: Highlight màu primary ở date picker
- **Time zone**: Lưu UTC, hiển thị theo local time (Asia/Ho_Chi_Minh)
- **Relative time**: "2 phút trước", "1 giờ trước", "Hôm qua", "3 ngày trước"
  - Update mỗi 30s
  - > 7 ngày: Hiển thị date tuyệt đối (10/06/2026)

### 10.6. Currency/Number formatting (nếu có)

- **Locale**: vi-VN
- **Number**: 1.234.567 (dấu chấm phân cách hàng nghìn)
- **Decimal**: 1.234,56 (dấu phẩy cho phần thập phân)
- **Currency**: ₫ (VND) hoặc 1.234.567 ₫

### 10.7. Search with no results

- **UI**: Empty state với icon Search
- **Message**: "Không tìm thấy kết quả cho '{query}'"
- **Action**: "Thử từ khoá khác" (clear search)
- **Suggestions**: Có thể show top 5 phổ biến (nếu backend hỗ trợ)

### 10.8. Search typo tolerance

- **Backend**: Có thể hỗ trợ fuzzy search
- **UI**: "Ý bạn là '{corrected}'?" link

---

## 11. RECOVERY PATTERNS

### 11.1. Auto-retry với exponential backoff

| Error type | Retry? | Backoff | Max attempts |
|---|---|---|---|
| Network timeout | ✓ | 1s, 2s, 4s, 8s | 4 |
| 5xx | ✗ (user manual) | — | 0 |
| 429 | ✓ | Retry-After header | 1 |
| Socket disconnect | ✓ | 1s, 2s, 4s, 8s, 16s, 30s | ∞ (background) |
| BLE disconnect | ✓ | 1s, 2s, 4s | 3 |

### 11.2. Undo pattern (destructive actions)

Cho delete/restore:
- Toast với "Hoàn tác" button (5s window)
- Click "Hoàn tác" → restore
- Sau 5s → permanently deleted (hoặc soft delete persisted)

```typescript
const deleteTag = (id) => {
  // Optimistic remove
  removeFromList(id);
  
  // Show undo toast
  toast.success('Đã xóa thẻ', {
    action: { label: 'Hoàn tác', onClick: () => restoreTag(id) },
    duration: 5000,
  });
  
  // After 5s, actually delete on server
  setTimeout(() => api.deleteTag(id), 5000);
};
```

### 11.3. Draft auto-save (Form)

Khi user điền form dài:
- Auto-save vào localStorage (web) hoặc MMKV (mobile) mỗi 5s
- Toast subtle "Đã lưu nháp" (gray, 2s)
- Khi mở lại: "Bạn có bản nháp chưa hoàn tất. Khôi phục?"
  - "Khôi phục" (primary)
  - "Bắt đầu lại" (secondary)

### 11.4. Crash recovery

- App crash mid-session:
  - Mobile: MMKV persist scan session → recover on relaunch
  - Web: localStorage persist form data → recover on next load
- Toast subtle "Khôi phục phiên trước?" (green, 5s, có "Xem" button)

### 11.5. Back button safety

- Web: Browser back = instant navigate (no confirm)
- Mobile:
  - Nếu có unsaved changes: ConfirmDialog "Có thay đổi chưa lưu. Thoát?"
  - Nếu trong scanner: "Dừng quét và thoát?" (vì đang scan)

---

## 12. ERROR UI TOKENS

### 12.1. Error colors
- **Critical**: red-600 bg, white text (e.g., 500, auth fail)
- **Error**: red-500 bg, white text
- **Warning**: amber-500 bg, white text
- **Info**: blue-500 bg, white text
- **Subtle**: red-50 bg, red-700 text (inline form)

### 12.2. Error icons
- **Critical**: ServerCrash, ShieldOff
- **Error**: AlertCircle, XCircle
- **Warning**: AlertTriangle, Clock
- **Info**: Info, HelpCircle
- **Offline**: WifiOff
- **Permission**: ShieldAlert, Lock
- **Not found**: FileX, SearchX

### 12.3. Error animation

- **Enter**: Fade + slide-down 4px (200ms ease-decelerate)
- **Exit**: Fade + slide-up 4px (200ms ease-accelerate)
- **Attention**: Shake (1 lần, 300ms) cho form errors
- **Persistent**: Pulse subtle (2s loop) cho offline banner

---

## 13. EDGE CASES CHO TỪNG FEATURE CHI TIẾT

### 13.1. Inventory scan

| Edge case | Behavior |
|---|---|
| Quét 0 thẻ → submit | Toast "Chưa có thẻ nào để lưu" (amber) |
| Quét 1 thẻ → submit | OK, thẻ đó lưu vào session |
| Quét 100+ thẻ trong 1s | Buffer mode, flush mỗi 300ms, không crash |
| Cùng 1 thẻ 10 lần trong 1s | Dedup 2s, chỉ count 1 |
| BLE disconnect giữa scan | Toast "Mất kết nối" + counter pause + auto-retry |
| Submit khi BLE disconnected | BottomSheet warning "Cần kết nối đầu đọc" |
| Background app 5 phút → return | Scan session restore từ MMKV |
| Background app 30 phút → return | "Phiên đã hết hạn. Tạo phiên mới?" |
| Battery <10% | Banner "Pin yếu - sạc để tiếp tục" |
| Memory warning (iOS) | Clear buffer cũ, giữ tối đa 500 thẻ |

### 13.2. Order create

| Edge case | Behavior |
|---|---|
| Tạo order với 0 items | Validation: "Vui lòng thêm ít nhất 1 sản phẩm" |
| Tạo order với quantity 0 | Validation: "Số lượng phải ≥ 1" |
| Tạo order với duplicate product | Validation: "Sản phẩm đã được thêm" |
| Tạo order không có location (khi type yêu cầu) | Validation: "Vui lòng chọn vị trí" |
| Tạo order INBOUND với location = CUSTOMER | Validation: "Loại vị trí không hợp lệ" |
| Submit khi mất mạng | Outbox queue + toast "Đã lưu, sẽ gửi khi có mạng" |
| Sau khi restore mạng | Auto-submit + toast "Đã tạo đơn" |

### 13.3. Transfer create

| Edge case | Behavior |
|---|---|
| Chọn cùng source = destination | Validation: "Nguồn và đích phải khác nhau" |
| Chọn location sai type | Validation summary: "Source phải là WORKSHOP_WAREHOUSE, đã chọn ADMIN" |
| Có tag đang trong pending transfer | Counter: "5 thẻ đang trong lệnh điều chuyển khác" |
| Có tag ở sai source | Counter: "3 thẻ không ở kho nguồn" |
| Có EPC duplicate trong tagIds | Counter: "2 EPC trùng lặp" |
| Tất cả tags conflict | Submit button disabled, "Không có thẻ hợp lệ" |
| Submit khi mất mạng | Outbox queue |

### 13.4. Session assign product

| Edge case | Behavior |
|---|---|
| Tất cả tags UNASSIGNED | Strategy auto = UNASSIGNED_ONLY |
| Tất cả tags đã assigned cùng SP | Strategy auto = (no change needed), success toast "Không có thay đổi" |
| Tất cả tags đã assigned khác SP | Modal yêu cầu OVERWRITE_ALL + warning |
| Mixed (assigned + unassigned) | Strategy required, warning banner |
| Có tag COMPLETED | Modal block: "Phiên có thẻ đã hoàn tất" |
| SUPER_ADMIN re-assign | OK (override check) |
| Không phải SUPER_ADMIN | Toast "Bạn không thể thay đổi thẻ đã gán" |

### 13.5. User management

| Edge case | Behavior |
|---|---|
| Tạo user với email trùng | Inline: "Email đã được sử dụng" |
| Tạo user với username trùng | Inline: "Tên đăng nhập đã tồn tại" |
| Tạo user với password yếu | Inline: "Mật khẩu chưa đủ mạnh" + checklist |
| Tạo user mà role = WAREHOUSE_MANAGER nhưng không có location | Validation: "Vui lòng chọn kho trực thuộc" |
| Edit user → không đổi gì | Submit button disabled |
| Disable user cuối cùng là SUPER_ADMIN | Toast error "Không thể vô hiệu hóa super admin cuối cùng" |
| Disable chính mình | Button disabled với tooltip |

### 13.6. Location management

| Edge case | Behavior |
|---|---|
| Tạo location với code trùng | Inline: "Mã vị trí đã tồn tại" |
| Tạo WORKSHOP → tự động tạo WORKSHOP_WAREHOUSE | Toast: "Đã tạo kho xưởng tự động" |
| Upload image quá 5MB | Toast: "File vượt quá 5MB" |
| Upload image sai type | Toast: "Chỉ chấp nhận JPEG, PNG, WebP, GIF" |
| Delete location có tags | Toast: "Vị trí còn 45 thẻ, không thể xóa" |
| Delete location có children | Toast: "Vị trí có 2 kho con" |
| Sync warehouses | Toast: "Đã đồng bộ X kho xưởng, khôi phục Y thẻ" |

### 13.7. Authentication

| Edge case | Behavior |
|---|---|
| Login 5 lần sai liên tiếp | Account locked 15 phút, countdown |
| Login khi đã login ở thiết bị khác (same deviceType) | Auto-revoke old token, login success |
| Login khi đã login ở device khác (diff deviceType) | OK, parallel sessions allowed |
| Forgot password email không tồn tại | Toast: "Email không tồn tại trong hệ thống" (security: chung chung) |
| Forgot password OTP sai 5 lần | OTP hết hiệu lực, phải gửi lại |
| Forgot password OTP hết hạn (15 phút) | Toast: "Mã OTP đã hết hạn. Vui lòng gửi lại" |
| Đổi MK với MK mới trùng MK cũ | Validation: "Mật khẩu mới phải khác mật khẩu hiện tại" |
| Token expired khi đang scan (mobile) | Auto-save scan, force re-login, recover scan |

---

## 14. STATUS PAGES (Web)

| Code | Icon | Heading | Subtext | CTAs |
|---|---|---|---|---|
| 400 | AlertCircle | "Yêu cầu không hợp lệ" | "Yêu cầu của bạn không hợp lệ. Vui lòng thử lại." | [Về dashboard] |
| 401 | Lock | "Phiên đăng nhập hết hạn" | "Vui lòng đăng nhập lại để tiếp tục." | [Đăng nhập] |
| 403 | ShieldOff | "Bạn không có quyền truy cập" | "Trang này yêu cầu quyền cao hơn." | [Về dashboard] [Đăng xuất] |
| 404 | SearchX | "Không tìm thấy trang" | "Trang bạn tìm không tồn tại hoặc đã bị xóa." | [Về dashboard] |
| 408 | Clock | "Yêu cầu quá thời gian" | "Phản hồi quá chậm. Vui lòng thử lại." | [Thử lại] |
| 429 | TrendingDown | "Quá nhiều yêu cầu" | "Vui lòng thử lại sau {countdown} giây." | [Tự động thử lại] |
| 500 | ServerCrash | "Lỗi máy chủ" | "Đã có lỗi xảy ra. Chúng tôi đang khắc phục." | [Thử lại] [Về dashboard] |
| 502 | ServerOff | "Bad Gateway" | "Server tạm thời không phản hồi." | [Thử lại] |
| 503 | Construction | "Dịch vụ không khả dụng" | "Hệ thống đang bảo trì. Vui lòng quay lại sau." | [Thử lại] [Trạng thái hệ thống] |
| 504 | Clock | "Gateway Timeout" | "Phản hồi quá chậm từ server." | [Thử lại] |

**Layout chung** (web status page):
```
┌────────────────────────────────────┐
│                                    │
│        [Icon 120px slate-300]      │
│                                    │
│        Heading (32px bold)         │
│                                    │
│        Subtext (slate-500)         │
│                                    │
│      [Primary Button] [Secondary]  │
│                                    │
│      Error code: {code}            │
│      Time: {timestamp}             │
│                                    │
└────────────────────────────────────┘
```

**Mobile** (full-screen):
- Same layout nhưng tối ưu cho 1 tay
- Buttons full-width stacked
- Logo ở top

---

## 15. ERROR REPORTING & DEBUGGING

### 15.1. User-facing report

- Settings → "Báo lỗi" → Modal form
- Fields: Loại lỗi (dropdown), Mô tả (textarea), Screenshot (auto-attach), Email liên hệ
- Submit → API call → Toast "Đã gửi báo cáo"

### 15.2. Auto-capture (telemetry)

- Auto log:
  - User ID
  - Timestamp
  - Route
  - Action
  - Error message
  - Stack trace (dev mode only)
  - Device info (mobile)
  - Browser info (web)
- Send to backend `/api/telemetry/errors`
- Admin xem trong /activity-logs (filter theo action = 'ERROR')

### 15.3. Debug mode (dev/staging only)

- Web: Floating button bottom-right
- Click → Expand panel:
  - Current user
  - Current route
  - Network requests (last 20)
  - Socket connection status
  - Redux/Zustand state snapshot
  - "Copy to clipboard" button
- Mobile: Shake device to open (dev builds only)

---

## 16. EMPTY STATE BEST PRACTICES

### 16.1. 3-tier empty state

| Tier | When | UI |
|---|---|---|
| **Tier 1: First-time** | User mới, chưa tạo gì | Icon + Title + Description + CTA prominent |
| **Tier 2: No results** | User filter/search, không khớp | Icon + Title + "Thử X" CTA |
| **Tier 3: All deleted** | User đã xoá hết | Icon + Title + "Khôi phục" CTA (nếu soft delete) |

### 16.2. Visual variety

- Mỗi empty state có illustration riêng (nếu có thể):
  - Tags: illustration thẻ RFID
  - Products: illustration hộp hàng
  - Sessions: illustration máy quét
  - Users: illustration team
- Hoặc dùng icon đơn giản (64-80px trong circle 96-112px slate-100)

### 16.3. Encouraging tone (Vietnamese)

- ✓ "Bắt đầu tạo sản phẩm đầu tiên"
- ✓ "Chưa có gì ở đây - hãy thêm thẻ RFID"
- ✗ "Không có dữ liệu" (lạnh lùng)
- ✗ "Error: Empty array" (technical, đừng bao giờ)

---

## 17. OFFLINE / SYNC CONFLICTS (Mobile)

### 17.1. Outbox pattern

```typescript
// Action queue
interface OutboxAction {
  id: string;
  type: 'CREATE_ORDER' | 'SUBMIT_SESSION' | 'CONFIRM_TRANSFER';
  payload: any;
  status: 'PENDING' | 'SENT' | 'FAILED';
  retryCount: number;
  createdAt: Date;
}

// When offline
queueAction({ type: 'CREATE_ORDER', payload: orderData });
toast.warning('Đã lưu, sẽ gửi khi có mạng');

// When online
processOutbox();  // Send all pending actions
```

### 17.2. Conflict resolution

Khi user tạo order offline, online, nhưng server đã có data khác (vd: location đã bị xoá):
- Toast error: "Không thể tạo: Vị trí đã bị xoá"
- Action vẫn trong outbox nhưng status = FAILED
- User phải manual resolve (xem chi tiết, sửa, retry, hoặc xoá)

### 17.3. Last-write-wins vs manual

- Default: **Last-write-wins** (đơn giản, không tốn UX)
- Critical actions: **Manual conflict resolution** (e.g., order update, transfer confirm)

---

## 18. CHECKLIST CHO DESIGNER

Khi design mỗi screen, **luôn** xét các edge cases sau:

### Inputs
- [ ] Empty (no input)
- [ ] Max length (paste nội dung dài)
- [ ] Special characters (emoji, ký tự đặc biệt)
- [ ] Whitespace only
- [ ] SQL injection attempt (sanitize ở backend)
- [ ] XSS attempt (sanitize ở frontend)

### Numbers
- [ ] 0
- [ ] Negative
- [ ] Max (e.g., 999999)
- [ ] Decimal (e.g., 1.5)
- [ ] Very large (e.g., 1e20)

### Dates
- [ ] Past
- [ ] Future
- [ ] Today
- [ ] Invalid (e.g., 31/02)
- [ ] Time zone (giờ VN vs giờ quốc tế)

### Files
- [ ] No file
- [ ] Too large
- [ ] Wrong type
- [ ] Corrupted
- [ ] Network slow (timeout mid-upload)

### Lists
- [ ] Empty (0 items)
- [ ] 1 item
- [ ] 100 items
- [ ] 10000 items (pagination/infinite scroll)
- [ ] All selected
- [ ] Some selected

### Network
- [ ] Offline from start
- [ ] Offline mid-action
- [ ] Slow connection
- [ ] Timeout
- [ ] 5xx error
- [ ] 4xx error (validation)
- [ ] Concurrent requests

### Permissions
- [ ] No role
- [ ] Wrong role
- [ ] Role changed mid-session
- [ ] Token expired

### Devices (mobile)
- [ ] No BLE
- [ ] BLE off
- [ ] BLE permission denied
- [ ] Low battery
- [ ] No storage
- [ ] No network
- [ ] Backgrounded
- [ ] Killed by OS

### Accessibility
- [ ] Screen reader (VoiceOver/TalkBack)
- [ ] Keyboard only navigation
- [ ] High contrast mode
- [ ] Reduced motion
- [ ] Large font (200%)
- [ ] Color blind (protanopia, deuteranopia)

---

## 19. TIPS FOR OPEN DESIGN / STITCH

Khi generate mockup, kèm context:

```
Error handling design principles:
- Every action has 3 states: idle, loading, success/error
- Every form has inline validation (red border + error message + shake 1 lần)
- Every destructive action has ConfirmDialog with clear consequence
- Every empty state has CTA (Tier 1) hoặc recovery hint (Tier 2/3)
- Network errors: Toast + retry button, never silent
- 5xx errors: Full-page status với retry + back to dashboard
- 403: Block screen với contact admin
- Toast position: top-right (web), top (mobile)
- All errors in Vietnamese, friendly tone
- Optimistic UI cho delete với Undo button (5s window)
```

→ Stitch sẽ generate error states nhất quán và recovery flows hợp lý.

## Provenance

Formalized by Open Design from candidate d478560b-16cc-4a2e-886b-90e938b83a6d.
