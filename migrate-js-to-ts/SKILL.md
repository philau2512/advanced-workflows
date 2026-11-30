---
name: migrate-js-to-ts
description: >-
  Migrate JavaScript and JSX files or whole modules to TypeScript (.ts and .tsx) along with all companion unit tests (*.test.js, *.spec.js),
  with zero runtime regressions, 100% 1-to-1 code parity, Scratchpad Ledger reconciliation, topological wave execution, and persistent snapshot retention.
  Use whenever converting files from .js or .jsx to .ts or .tsx in the CRM frontend codebase.
---

# 🛡️ Rigorous JS to TS/TSX Migration Protocol

> **LƯU Ý:** Skill này đã được đồng bộ và nâng cấp theo tiêu chuẩn của workflow toàn cục [`/migrate`](file:///c:/Users/ADMIN/.agents/advanced-workflows/migrate.md). Bạn có thể gọi trực tiếp lệnh `/migrate <target>` hoặc dùng skill này mà **không cần truyền bất kỳ flag nào**.

## 🎯 Purpose & Quality Invariants
Chuyển đổi các tệp mã nguồn JavaScript (`.js`, `.jsx`) sang TypeScript (`.ts`, `.tsx`) trong dự án `sea-turtle-crm-app` (đơn file hoặc cụm module) **kèm theo toàn bộ file test đi kèm (`*.test.js`, `*.spec.js`)**: **Bảo toàn 100% logic nghiệp vụ 1:1, không rơi rụng bất kỳ dòng code hay test case nào, và tuyệt đối không để phát sinh lỗi hồi quy runtime (zero runtime regression).**

> **QUY TẮC THÉP (IRON INVARIANTS):**
> 1. **BẢO TOÀN LOGIC & CODE 1:1 TUYỆT ĐỐI (Zero-Omission Mandate):** Chuyển đổi mã nguồn 1:1. Không làm rơi rụng dù chỉ 1 câu lệnh, 1 nhánh `else`, 1 biến, 1 handler, 1 thuộc tính JSX hay 1 comment nghiệp vụ. Tuyệt đối **CẤM tiện tay refactor**, không đổi tên biến/hàm, không bỏ code "tưởng là thừa".
> 2. **TỰ ĐỘNG MIGRATE FILE TEST LIÊN QUAN (Auto Test Migration):** Bắt buộc tự động quét và migrate toàn bộ file test liên quan (`*.test.js`, `*.spec.js`, `*.test.jsx`, `__tests__/*.js` -> `*.test.ts`, `*.test.tsx`). Giữ nguyên 100% test cases (`it`, `test`), type hóa các mock (`jest.Mocked`, `vi.mock`) và bảo đảm test chạy **PASS 100%**.
> 3. **TẠO BẢN SAO LƯU VẬT LÝ VÀ KHÔNG ĐƯỢC TỰ Ý XÓA:** Bắt buộc sao lưu `cp <target>.js <target>.js.bak` (hoặc `cp -r <dir> <dir>.bak`). **CẤM TỰ Ý XÓA FILE `.bak`** sau khi migrate. File backup phải được lưu giữ nguyên vẹn cho người dùng kiểm tra độc lập.
> 4. **BẮT BUỘC GHI SỔ CÁI TẠM XUỐNG ĐĨA (Scratchpad Ledger Mandate):** Trước khi viết code TS, bắt buộc ghi file Sổ Cái Tạm (`<file>.migration-ledger.tmp.md` hoặc `_MIGRATION_MANIFEST.tmp.md`) xuống đĩa để khóa cứng danh mục kiểm kê cả code thực thi lẫn test cases.
> 5. **CHỐT ĐỐI CHIẾU NGƯỢC 1:1 (Reverse Reconciliation Gate):** Đọc lại Sổ Cái Tạm và file TS mới, chuyển toàn bộ `[ ]` thành `[x]` kèm số dòng TS. Nếu còn bất kỳ ô `[ ]` nào chưa tích -> BÁO ĐỘNG ĐỎ -> Vá ngay lập tức vào file TS trước khi chạy test.
> 6. **THỨ TỰ LÀN SÓNG (Topological Wave Order):** Khi migrate cụm module, bắt buộc chia 4 Làn sóng kèm test tương ứng: Wave 1 (Constants/Utils + Tests) -> Wave 2 (Services/State + Service Tests) -> Wave 3 (UI Components + Component Tests) -> Wave 4 (Containers/Barrels + Integration Tests).
> 7. **CẤM VIẾT TẮT HAY TỈNH LƯỢC (Zero-Lazy-Output):** Nghiêm cấm comment lười biếng: `// ... rest of code`, `// existing logic`, `// TODO`. Mọi file TS/TSX phải được viết đầy đủ 100% thân hàm.
> 8. **ZERO-ANY MANDATE:** Nghiêm cấm dùng `any` bừa bãi. Sử dụng `unknown` kết hợp Type Guard (`isRecord`, `isAxiosError`, `typeof x === 'string'`) hoặc định nghĩa DTO chính xác trong `src/types/`.
> 9. **QUY TẮC ĐUÔI FILE & CALL SITES:** File có JSX bắt buộc là `.tsx`. File thuần logic bắt buộc là `.ts`. Đồng bộ sạch sẽ mọi call sites `import ... from ".../foo.js"` thành `".../foo"`.

---

## ⚙️ Sử Dụng Nhanh (Zero-Flag Execution)

Chỉ cần truyền đường dẫn, không cần flag:

```text
# 1. Chuyển đổi 1 file đơn lẻ (tự động kèm file test nếu có):
/migrate src/utils/formatters.js

# 2. Chuyển đổi toàn bộ cụm module (tự động kèm toàn bộ test suite):
/migrate src/features/orders/
```

---

## 📋 Quy Trình 6 Chặng Nguyên Tử (6-Stage Atomic SOP)

```
┌─────────────────────────────────┐     ┌─────────────────────────────────┐     ┌─────────────────────────────────┐
│ 1. Snapshot (.bak) Code + Tests │ ──► │ 2. Scratchpad Ledger on Disk    │ ──► │ 3. Contract & Mock Types        │
│    (cp <file>.js <file>.js.bak) │     │    (<file>.migration-ledger)    │     │    (Interface / DTO / Mocks)    │
└─────────────────────────────────┘     └─────────────────────────────────┘     └────────────────┬────────────────┘
                                                                                                 │
┌─────────────────────────────────┐     ┌─────────────────────────────────┐                      ▼
│ 6. Validation & Handover        │ ◄── │ 5. 1:1 Reverse Reconciliation   │ ◄── ┌─────────────────────────────────┐
│    (tsc + npm test 100% PASS)   │     │    (Ledger [x] Sign-off)        │     │ 4. Full-Body Code + Test Migr.  │
│    Bảo lưu .bak & Ledger        │     │    Vá ngay nếu còn [ ]          │     │    100% code, typed mocks       │
└─────────────────────────────────┘     └─────────────────────────────────┘     └─────────────────────────────────┘
```

---

### Bước 1: Tạo Bản Sao Lưu Vật Lý & Dò Quét Test Files
1. Dò quét file test đi kèm (`*.test.js`, `*.spec.js`, `__tests__/*.js`).
2. Tạo file snapshot an toàn:
   ```bash
   cp path/to/file.js path/to/file.js.bak
   cp path/to/file.test.js path/to/file.test.js.bak  # nếu có
   ```
   (Nếu là cụm thư mục: `cp -r path/to/dir path/to/dir.bak`).
3. Xác định đuôi file: JSX -> `.tsx`, logic thuần -> `.ts`.

---

### Bước 2: Lập Sổ Cái Tạm & Ghi Xuống Đĩa (Scratchpad Ledger)
Tạo file `path/to/<filename>.migration-ledger.tmp.md` ghi xuống đĩa gồm:
1. **Bảng đếm định lượng:** Tổng LOC, số Functions, số Hooks, số Nhánh rẽ (`if/switch/ternary`), số Event Handlers, số Render blocks, **số lượng Test Cases (`it(...)`)**.
2. **Danh mục kiểm kê (Inventory):** Tên từng hàm, hook, handler, và test case với trạng thái `[ ]`.
3. **Danh sách cảnh báo bẫy ngữ nghĩa & Mocks.**

---

### Bước 3: Thiết Lập Hợp Đồng Kiểu Dữ Liệu & Mock Types
- Khai báo DTOs, Interfaces, Props tường minh.
- Type hóa mocks trong test:
  ```typescript
  import { fetchOrders } from './orderService';
  jest.mock('./orderService');
  const mockedFetchOrders = fetchOrders as jest.MockedFunction<typeof fetchOrders>;
  ```

---

### Bước 4: Chuyển Đổi Mã Nguồn & Test Files 100%
1. Viết 100% code TS/TSX cho mã nguồn nghiệp vụ (CẤM VIẾT TẮT `// ...`).
2. Viết 100% code TS/TSX cho file test tương ứng (`*.test.ts`, `*.test.tsx`).
3. Cập nhật các import trong các call sites (xóa phần mở rộng `.js`).
4. **LƯU Ý:** KHÔNG XÓA file `.js.bak`.

---

### Bước 5: Chốt Đối Chiếu Ngược 1:1 (Reverse Reconciliation Gate)
1. Mở file Sổ Cái Tạm `.migration-ledger.tmp.md` và file TS mới:
   - So khớp từng hàm, từng hook, từng nhánh logic.
   - So khớp từng test case `it(...)` trong file test.
   - Chuyển `[ ]` thành `[x]` kèm số dòng mới trong file TS.
2. **Quy tắc khắc phục (Remediation Rule):**
   - Nếu còn bất kỳ ô `[ ]` nào: **DỪNG LẠI NGAY LẬP TỨC** và bổ sung code vào file TS.
   - Chỉ khi 100% các ô kiểm kê đạt `[x]` mới được sang Bước 6.
3. Rà soát 5 bẫy ngữ nghĩa (so sánh lỏng `==`, fallback `||`, default param, destructuring nulls, catch typing).

---

### Bước 6: Chốt Chặn Kiểm Thử & Bảo Lưu Snapshot
Chạy lần lượt các lệnh sau:
1. **Kiểm tra biên dịch Type:**
   ```bash
   npx tsc --noEmit
   ```
   *Yêu cầu:* Phải đạt exit code 0, không có bất kỳ lỗi TS nào.
2. **Chạy Unit Test đã migrate:**
   ```bash
   npm test -- --watchAll=false path/to/migrated.test.ts
   ```
   *Yêu cầu:* **100% tests PASS (Xanh lá)**.
3. **Kiểm tra Linter:**
   Chạy `ReadLints` trên các file vừa tạo/sửa (0 diagnostic errors).
4. **Bảo lưu file Backup & Báo cáo:**
   - Xuất Báo cáo Đối Chiếu 1:1 cho người dùng.
   - **GIỮ NGUYÊN FILE `.bak` VÀ FILE LEDGER:** Chỉ xóa khi người dùng nhắn lệnh: *"xóa file bak"*.
