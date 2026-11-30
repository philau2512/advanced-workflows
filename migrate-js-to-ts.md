---
description: 🚀 Hyper-Precise JS to TS/TSX Batch & Module Migration Engine with Zero Logic Omission, 1:1 Scratchpad Ledger, Auto Test Migration & Verification.
argument-hint: "[target-path]"
---

# /migrate-js-to-ts - Hyper-Precise JS to TS/TSX Migration Engine

$ARGUMENTS

---

## 🎯 Purpose & Core Principles

Activates **HYPER-PRECISE JS-TO-TS MIGRATION MODE** to convert single JavaScript files or entire feature modules (`.js`, `.jsx`) into TypeScript (`.ts`, `.tsx`) with **absolute zero runtime regression, 100% logic preservation, 1-to-1 code parity, and automated test suite migration**.

> **QUY TẮC THÉP (IRON INVARIANTS):**
> 1. **BẢO TOÀN LOGIC & MÃ NGUỒN 1:1 TUYỆT ĐỐI (ZERO-OMISSION GUARANTEE):** Chuyển đổi mã nguồn 1-to-1. Tuyệt đối không làm rơi rụng dù chỉ 1 câu lệnh, 1 nhánh `else`, 1 biến nội bộ, 1 event handler, 1 điều kiện render JSX, hay 1 comment nghiệp vụ. Tuyệt đối **CẤM tiện tay refactor**, không đổi tên biến/hàm, không xóa code "tưởng là thừa".
> 2. **TỰ ĐỘNG MIGRATE TOÀN BỘ FILE TEST KÈM THEO (AUTO TEST MIGRATION MANDATE):** Bất kể migrate 1 file hay cả cụm module, BẮT BUỘC phải tự động dò quét và migrate toàn bộ file test liên quan (`*.test.js`, `*.spec.js`, `*.test.jsx`, `__tests__/*.js` -> `*.test.ts`, `*.test.tsx`). Giữ nguyên 100% test suites (`describe`, `it`, `test`), type hóa các mock (`jest.Mocked`, `vi.mock`) và đảm bảo test chạy **PASS 100%**.
> 3. **BẮT BUỘC TẠO SNAPSHOT VẬT LÝ TRƯỚC KHI CHẠM VÀO CODE:** Luôn tạo bản sao lưu an toàn (`cp <file>.js <file>.js.bak` cho file đơn lẻ, hoặc `cp -r <dir> <dir>.bak` cho cụm module). **NGHIÊM CẤM TỰ Ý XÓA FILE `.bak`** sau khi xong task. File backup phải được lưu giữ nguyên vẹn cho người dùng kiểm tra độc lập.
> 4. **BẮT BUỘC GHI SỔ CÁI TẠM XUỐNG ĐĨA (SCRATCHPAD LEDGER MANDATE):** Trước khi viết bất kỳ dòng TypeScript nào, BẮT BUỘC phải lập và ghi file Sổ Cái Tạm (`<file>.migration-ledger.tmp.md` cho file đơn lẻ, hoặc `_MIGRATION_MANIFEST.tmp.md` cho cụm module) xuống thư mục làm việc để khóa cứng danh mục kiểm kê cả code thực thi lẫn test cases.
> 5. **CHỐT ĐỐI CHIẾU NGƯỢC 1:1 (REVERSE RECONCILIATION GATE):** Sau khi tạo file TS, AI phải đọc lại Sổ Cái Tạm, so khớp từng mục và chuyển `[ ]` thành `[x]` kèm số dòng mới trong file TS. **NẾU CÒN BẤT KỲ Ô `[ ]` NÀO CHƯA TÍCH -> BÁO ĐỘNG ĐỎ: ĐÃ BỎ SÓT CODE -> VÁ NGAY LẬP TỨC VÀO FILE TS TRƯỚC KHI CHẠY VALIDATION!**
> 6. **THỨ TỰ LÀN SÓNG TỪ GỐC LÊN NGỌN (TOPOLOGICAL WAVE ORDER):** Khi migrate cụm module / thư mục, BẮT BUỘC chia theo 4 Làn sóng (Wave 1: Foundation/Constants/Utils -> Wave 2: Services/State/Hooks -> Wave 3: UI Components -> Wave 4: Containers/Barrels). Mỗi wave đi kèm file test tương ứng.
> 7. **CẤM VIẾT TẮT HAY TỈNH LƯỢC (ZERO-LAZY-OUTPUT MANDATE):** Nghiêm cấm mọi comment lười biếng: `// ... rest of code`, `// existing logic`, `// TODO`. Mọi file TS/TSX phải được viết đầy đủ 100% thân hàm từ đầu đến cuối.
> 8. **ZERO-ANY MANDATE & KIỂU DỮ LIỆU CHUẨN MỰC:** Nghiêm cấm dùng `any` bừa bãi. Sử dụng `unknown` kết hợp Type Guard (`isRecord`, `typeof`, `instanceof Error`) hoặc định nghĩa Interface / DTO chính xác.
> 9. **QUY TẮC ĐUÔI FILE & ĐỒNG BỘ CALL SITES:** File chứa JSX (`<Component />`, `<div>`) bắt buộc là `.tsx`. File thuần logic bắt buộc là `.ts`. Đồng bộ sạch sẽ mọi call sites `import ... from ".../foo.js"` thành `".../foo"`.

---

## ⚙️ Sử Dụng Nhanh (Zero-Flag Execution)

Không cần nhớ bất kỳ flag phức tạp nào! Chỉ cần truyền đường dẫn, hệ thống tự động nhận diện phạm vi, tự kích hoạt toàn bộ cơ chế bảo vệ và tự động xử lý toàn bộ file test đi kèm:

```text
# Chuyển đổi 1 file đơn lẻ (tự động gom cả file test đi kèm nếu có):
/migrate src/utils/calculateTax.js

# Chuyển đổi toàn bộ cụm module / thư mục tính năng (kèm toàn bộ unit tests):
/migrate src/features/orders/
```

---

## 🌊 Kiến Trúc 4 Làn Sóng Kèm Test (Topological Wave Execution)

Khi nhận đầu vào là một thư mục hoặc cụm module, AI phân loại toàn bộ file mã nguồn và file test vào 4 làn sóng và thực hiện tuần tự:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│ WAVE 1: Tầng Nền Tảng & Unit Tests (Foundation Leaf)                                  │
│ - Constants, Enums, DTOs, Types, Helpers thuần túy (Utils)                             │
│ - File test đi kèm: `*.test.js`, `*.spec.js` ➔ `*.test.ts`, `*.spec.ts`                 │
│ ➔ Đích: .ts | Nền tảng kiểu dữ liệu cho toàn bộ module. Chạy test Wave 1 xanh lá.      │
└────────────────────────────────────────┬───────────────────────────────────────────────┘
                                         │
┌────────────────────────────────────────▼───────────────────────────────────────────────┐
│ WAVE 2: Tầng Dữ Liệu, Nghiệp Vụ & Service Tests (Data & Business Logic)               │
│ - API Services, Axios endpoints, Redux Slices / Zustand Stores, Custom Hooks          │
│ - File test đi kèm: `service.test.js`, `slice.test.js` ➔ `*.test.ts` (Typed Mocks)     │
│ ➔ Đích: .ts | Dùng types từ Wave 1 để type hóa request/response, state & mock APIs.   │
└────────────────────────────────────────┬───────────────────────────────────────────────┘
                                         │
┌────────────────────────────────────────▼───────────────────────────────────────────────┐
│ WAVE 3: Tầng Giao Diện Nguyên Tử & Component Tests (Atomic UI Components)             │
│ - Sub-components, Modals, Buttons, Tables, Form fields                                │
│ - File test đi kèm: `Component.test.jsx` ➔ `Component.test.tsx` (RTL / Vitest)        │
│ ➔ Đích: .tsx | Sử dụng props và hooks từ Wave 1 & Wave 2.                              │
└────────────────────────────────────────┬───────────────────────────────────────────────┘
                                         │
┌────────────────────────────────────────▼───────────────────────────────────────────────┐
│ WAVE 4: Tầng Tích Hợp & Barrel (Page Containers, Index & Integration Tests)           │
│ - Màn hình chính (Pages/Containers), Routing configs, file `index.ts` re-export        │
│ - Integration / E2E test files đi kèm module                                          │
│ ➔ Dọn sạch toàn bộ import call-sites ngoài module trỏ vào.                            │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🛡️ Quy Trình 6 Chặng Nguyên Tử (The 6-Stage Parity Pipeline)

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ Stage 1: Pre-Flight Discovery & Snapshot (Code + Test Files)                 │
│ - Tạo backup an toàn: cp <file>.js <file>.js.bak (hoặc cp -r <dir> <dir>.bak) │
│ - Dò quét toàn bộ file mã nguồn VÀ toàn bộ file test liên quan (*.test.js)   │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼───────────────────────────────────────┐
│ Stage 2: Structural Scratchpad Ledger (Sổ Cái Kiểm Kê Đa Năng)                │
│ - Tạo <file>.migration-ledger.tmp.md hoặc _MIGRATION_MANIFEST.tmp.md         │
│ - Kiểm đếm 100%: Hàm, Hooks, Branches, Handlers, JSX VÀ các Test Cases (it)  │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼───────────────────────────────────────┐
│ Stage 3: Type Contract Blueprint                                             │
│ - Định nghĩa Interfaces, Props, DTOs, Union types, Mock Types trước          │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼───────────────────────────────────────┐
│ Stage 4: Full-Body In-Place Migration (Code Thực Thi & Test Suite)           │
│ - Viết 100% code TS/TSX cho cả file code và file test (Cấm viết tắt // ...)  │
│ - Type hóa mock calls (jest.mock, vi.fn, axios mock)                          │
│ - Đổi import call-sites                                                      │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼───────────────────────────────────────┐
│ Stage 5: 1:1 Reverse Reconciliation & Remediation                            │
│ - Đọc lại Sổ Cái, tích [x] từng hàm, từng test case kèm số dòng TS           │
│ - Bất kỳ ô [ ] nào còn sót -> Vá ngay trước khi chạy kiểm thử                │
│ - Quét 5 bẫy ngữ nghĩa (Semantic Traps)                                      │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       │
┌──────────────────────────────────────▼───────────────────────────────────────┐
│ Stage 6: Multi-Layer Validation Gate & Handover                              │
│ - npx tsc --noEmit (0 lỗi compile)                                           │
│ - npm test -- <test-files> (100% test cases PASS xanh lá)                    │
│ - ReadLints (0 lỗi linter)                                                   │
│ - 🛡️ BẢO LƯU FILE .bak VÀ LEDGER (Không tự ý xóa khi user chưa yêu cầu)      │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 📝 Chi Tiết Từng Chặng Thực Thi

### Chặng 1: Pre-Flight Discovery & Snapshot (Code + Companion Test Files)
1. Xác định phạm vi đầu vào (Đơn file hay Thư mục/Module).
2. **Dò quét file test đi kèm:**
   - Tìm file test cùng thư mục: `<name>.test.js`, `<name>.spec.js`, `<name>.test.jsx`.
   - Tìm file trong thư mục con: `__tests__/<name>.test.js`.
3. Tạo snapshot vật lý ngay lập tức bằng shell:
   - File đơn lẻ (bao gồm cả test nếu có): 
     ```bash
     cp path/to/file.js path/to/file.js.bak
     cp path/to/file.test.js path/to/file.test.js.bak  # nếu có
     ```
   - Cụm thư mục: 
     ```bash
     cp -r path/to/dir path/to/dir.bak
     ```
4. Quét toàn bộ các import đang trỏ vào các file này để chuẩn bị danh sách call sites cần cập nhật.

---

### Chặng 2: Structural Scratchpad Ledger (Ghi Sổ Cái Tạm Xuống Đĩa)
Trước khi viết code TS, AI bắt buộc phải tạo file sổ cái tạm trên đĩa:
- Đối với file đơn lẻ: Tạo `path/to/<filename>.migration-ledger.tmp.md`.
- Đối với cụm thư mục: Tạo `path/to/dir/_MIGRATION_MANIFEST.tmp.md`.

#### Nội dung bắt buộc của Sổ Cái:
1. **Bảng đếm định lượng (Quantified Baseline):**
   - Tổng LOC (Code thực thi + Test files).
   - Số lượng Functions / Methods nội bộ & xuất khẩu.
   - Số lượng React State & Hooks (`useState`, `useEffect`, `useCallback`, `useMemo`, `useRef`).
   - Số lượng nhánh rẽ điều kiện (`if/else`, `switch case`, toán tử 3 ngôi `? :`).
   - Số lượng Event Handlers (`onClick`, `onChange`, `onSubmit`).
   - Số lượng Render Branches & Props trong JSX.
   - **Số lượng Test Suites & Test Cases (`describe`, `it`, `test`) trong file test.**
2. **Danh mục kiểm kê chi tiết (Detailed Inventory Checklist):**
   - Tên từng hàm, từng hook kèm số dòng ban đầu (trạng thái `[ ]`).
   - Danh sách toàn bộ các câu lệnh `it('should...')` trong file test (trạng thái `[ ]`).
3. **Danh sách cảnh báo bẫy ngữ nghĩa & mock types:**
   - Cảnh báo các dòng code `==`, `||`, default destructing.
   - Cảnh báo các hàm mock cần được định nghĩa kiểu (`jest.mock`, `spyOn`).

---

### Chặng 3: Type Contract Blueprint (Interface, DTO & Test Mocks)
1. Khai báo tường minh các DTO, Interfaces, Type Aliases:
   - UI Component: `export interface [ComponentName]Props { ... }`
   - API Service: Định nghĩa Request params & Response DTO.
   - Form Data: Định nghĩa kiểu dữ liệu form cho React Hook Form / Formik.
   - Constants: Dùng `as const` và export union type.
2. Định nghĩa kiểu cho Mock trong file test:
   ```typescript
   import { fetchOrders } from './orderService';
   jest.mock('./orderService');
   const mockedFetchOrders = fetchOrders as jest.MockedFunction<typeof fetchOrders>;
   ```

---

### Chặng 4: Full-Body In-Place Migration (Code Nghiệp Vụ & Test Files)
1. **Migrate mã nguồn chính:**
   - Tạo file `.ts` hoặc `.tsx` tương ứng với 100% mã nguồn (CẤM VIẾT TẮT `// ...`).
   - Giữ nguyên toàn bộ logic xử lý lỗi, logging và comment nghiệp vụ.
2. **Migrate file test liên quan:**
   - Chuyển `<name>.test.js` -> `<name>.test.ts` (hoặc `.test.tsx` nếu test React Component).
   - Đảm bảo 100% test cases (`it`, `test`) được chuyển sang và type hóa chính xác.
3. Cập nhật call sites: Sửa các câu lệnh import từ `from './foo.js'` thành `from './foo'`.

---

### Chặng 5: 1:1 Reverse Reconciliation & Remediation (Chốt Đối Chiếu)
1. Mở file Sổ Cái Tạm (`.migration-ledger.tmp.md`) và các file TS vừa tạo:
   - Đối chiếu từng hàm, từng hook, từng nhánh `if`: Tìm thấy -> Tích `[x]` kèm số dòng mới.
   - **Đối chiếu từng test case trong file test:** Đảm bảo 100% `it(...)` đều có mặt -> Tích `[x]`.
2. **Quy tắc xử lý lỗ hổng (Remediation Rule):**
   - Nếu phát hiện bất kỳ mục nào (hàm, branch hoặc test case) còn ô `[ ]`: **DỪNG LẠI NGAY LẬP TỨC!**
   - Bổ sung ngay đoạn code hoặc test case bị thiếu.
   - Chỉ khi 100% các ô kiểm kê đạt `[x]` mới được thông qua chặng này.
3. Rà soát 5 bẫy ngữ nghĩa JS->TS.

---

### Chặng 6: Multi-Layer Validation Gate & Handover
1. **Kiểm tra biên dịch Type:**
   ```bash
   npx tsc --noEmit
   ```
   *Yêu cầu:* 0 diagnostic errors.
2. **Chạy Unit Test đã migrate:**
   ```bash
   npm test -- --watchAll=false path/to/migrated.test.ts
   ```
   *Yêu cầu:* **100% test cases PASS (Xanh lá)**.
3. **Kiểm tra Linter:**
   Chạy `ReadLints` trên các file vừa tạo/chỉnh sửa.
4. **Bảo lưu Snapshot & Bàn giao:**
   - Xuất Báo cáo Đối Chiếu 1:1.
   - **LƯU GIỮ TOÀN BỘ FILE `.bak` VÀ FILE LEDGER TẠM TRÊN ĐĨA:**
     Thông báo cho người dùng biết các file backup vẫn còn để họ tự kiểm tra độc lập.
     Chỉ xóa file backup khi người dùng ra lệnh: *"xóa file bak"*.

---

## ⚠️ Bảng 5 Bẫy Ngữ Nghĩa Cấm Kỵ (The 5 Semantic Traps of JS->TS)

| Bẫy Ngữ Nghĩa | Hiện tượng trong JS | Lỗi sai khi AI migrate | Cách chuyển đổi chuẩn 1:1 |
| :--- | :--- | :--- | :--- |
| **1. So sánh lỏng (`==`)** | `item.id == id` (number vs string vẫn khớp) | Đổi thẳng thành `item.id === id` làm logic rớt | Ép kiểu rõ ràng: `String(item.id) === String(id)` |
| **2. Fallback logic (`||`)** | `val || defaultVal` (bắt cả `""`, `0`, `false`) | Tự ý đổi sang `val ?? defaultVal` làm lọt `""` hoặc `0` | Giữ nguyên `val || defaultVal` trừ khi có chủ đích rõ |
| **3. Optional Params** | Hàm JS gọi thiếu arg nhận `undefined` | TS khai báo cứng bắt buộc truyền đủ arg | Đánh dấu `param?: Type` hoặc gán default value |
| **4. Destructuring Defaults**| `const { a = 1 } = obj;` (nếu `obj.a === null` thì `a` vẫn là `null`) | Tưởng `a` luôn là number -> khai báo `number` | Khai báo `number \| null` hoặc dùng fallback an toàn |
| **5. Error Handling** | `catch (err) { alert(err.message); }` | Ép kiểu mù quáng `catch (err: any)` hoặc để vỡ TS | `catch (err: unknown) { const msg = err instanceof Error ? err.message : 'Unknown error'; }` |

---

## 📋 Mẫu Báo Cáo Nghiệm Thu 1:1 (Parity Reconciliation Report)

Khi hoàn tất, xuất báo cáo cho người dùng theo chuẩn:

```markdown
## 🚀 JS-to-TS Parity Migration Report: [Target Module / File]

### 1. Phạm vi & Trạng thái Snapshot
- **Mục tiêu:** `[path/to/target]`
- **Bản sao lưu an toàn:** `[path/to/target].bak` (ĐANG ĐƯỢC BẢO LƯU NGUYÊN VẸN TRÊN ĐĨA)
- **Sổ cái kiểm toán:** `[path/to/ledger.tmp.md]` (100% mục đã được đối chiếu)
- **File Test đi kèm:** Đã migrate thành công `[path/to/target.test.ts]`

---

### 2. Bảng Đối Chiếu Số Lượng 1:1 (Quantified Parity Matrix)
| Chỉ số kiểm kê | File Gốc (JS + Test) | File Mới (TS + Test) | Đánh giá |
| :--- | :---: | :---: | :---: |
| **Tổng số Functions / Methods** | 6 | 6 | [x] Khớp 100% |
| **Tổng số React Hooks & State** | 5 | 5 | [x] Khớp 100% |
| **Tổng số Nhánh rẽ (if/switch/ternary)**| 14 | 14 | [x] Khớp 100% |
| **Tổng số Event Handlers** | 4 | 4 | [x] Khớp 100% |
| **Tổng số Props / JSX Elements** | 8 | 8 | [x] Khớp 100% |
| **Tổng số Test Cases (it / test)** | 12 | 12 | [x] Khớp 100% |

---

### 3. Chi Tiết Lỗ Hổng Đã Phát Hiện & Khắc Phục (Remediation Log)
- *Lỗ hổng phát hiện khi rà soát Sổ Cái:* [Ví dụ: "Hàm handleCancelOrder ban đầu bị thiếu nhánh else xử lý timeout -> Đã bổ sung đầy đủ khớp 100% với dòng 45-52 của file .bak"].
- *Bẫy ngữ nghĩa đã xử lý:* [Ví dụ: "So sánh lỏng ở dòng 62 đã được bọc ép kiểu String(...) an toàn"].
- *Mocks trong test đã type hóa:* [Ví dụ: "Type hóa jest.MockedFunction<typeof fetchOrders>"].

---

### 4. Kết Quả Chốt Chặn Kiểm Thử (Validation Gate)
- [x] `npx tsc --noEmit` -> **0 ERRORS** (Biên dịch type hoàn toàn sạch).
- [x] `npm test -- <test-file>` -> **100% TESTS PASSED** (Xanh lá).
- [x] Linter Diagnostic -> **0 WARNINGS**.
- [x] Call-sites -> **100% ĐÃ CẬP NHẬT ĐƯỜNG DẪN IMPORT**.

---

### 5. 🛡️ Hướng Dẫn Dọn Dẹp File Snapshot
> [!NOTE]
> File backup `[path/to/target].bak` và file Sổ Cái tạm vẫn được lưu giữ an toàn để bạn kiểm tra độc lập bằng công cụ diff.
> - Khi bạn đã nghiệm thu xong và muốn dọn dẹp, vui lòng nhắn: **"xóa file bak"** (Agent sẽ tiến hành xóa).
> - Nếu muốn khôi phục lại mã nguồn cũ: **"rollback"** (Agent sẽ phục hồi từ file backup).
```
