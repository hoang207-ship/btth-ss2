# BÁO CÁO KIỂM TOÁN & HOÀN THIỆN TASK 1 – DATA HEALTH SCORECARD FPT SHOP (FINAL SYNCHRONIZED)
**Học phần:** DA301 – Kỹ năng phân tích dữ liệu cùng AI Agent (Session 02)  
**Phạm vi kiểm toán:** Chỉ thực hiện **TASK 1 (Data Profiling & 5-Axis Data Quality Audit)** — chế độ **CHỈ ĐỌC (Read-Only)** trên dữ liệu gốc; tuyệt đối không làm sạch, không cách ly, không ghi đè nguồn, không thực thi Task 2/3/4.  
**Trạng thái Final Check:** **`PASS`** *(Đã kiểm chứng phép hợp `Source_Row_ID` cho cả Duplicate Excess Scope A và Duplicate Group Affected Scope B, tách riêng Validity Group A vs. Group B và đồng bộ toàn bộ báo cáo — xem `task1_final_validation.md`, `task1_final_validation.csv`, `task1_revision_log.md`).*  
**Nguồn dữ liệu xác minh:**
- `datasets/fpt_shop_raw_sales.csv`: **365 bản ghi × 11 cột** (`SHA256` không đổi trước/sau kiểm toán)
- `datasets/fpt_shop_store_master.csv`: **30 cửa hàng × 8 cột** (`FPT_001`–`FPT_030`)
- `datasets/DATA_DICTIONARY.md`: Căn cứ quy tắc nghiệp vụ chính thức  
**Quy ước định danh dòng:** `Source_Row_ID` là số thứ tự bản ghi dữ liệu tính từ `1` đến `365` (`Source_Row_ID = Pandas_Index + 1 = CSV_Line_Number - 1`).

---

## 1. TỔNG HỢP SAI LỆCH PHÁT HIỆN TRONG BÁO CÁO CŨ & NỘI DUNG KHẮC PHỤC

| STT | Hạng mục kiểm toán | Số liệu / Phương pháp ở báo cáo cũ | Phát hiện kiểm toán độc lập (Đã hiệu chỉnh) | Hành động khắc phục |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **Consistency (Ưu tiên cao nhất)** | Chỉ dùng lỗi khoảng trắng `Product_Name` (`360/365 = 98.63%`), ẩn `216` biến thể `Product_Category` vào chú thích. | **`Product_Category Canonical Conformity Rate` thực tế chỉ đạt `149/365 = 40.82%`** (`216/365 = 59.18%` là `Known Category Variant` chưa đúng tên chuẩn). | Tách thành **6 chỉ số Consistency độc lập** (không gộp tùy tiện thành 1 điểm). |
| 2 | **Uniqueness** | Chỉ báo cáo `5` bản ghi trùng (`360/365 = 98.63%`), không tách bạch nhóm trùng và tổng số dòng bị ảnh hưởng. | `Exact Duplicate Excess = 5/365 (1.37%)`, `Duplicate Affected Rows = 10/365 (2.74%)`, `Duplicate Groups = 5`, `Distinct Order_ID = 360/365 (98.63%)`, **`Unique Non-Duplicate Records = 355/365 (97.26%)`**. | Giữ nguyên đồng thời cả hai chỉ số `Duplicate Excess = 5` và `Duplicate Affected = 10` trong Scorecard và `task1_duplicate_groups.csv`. |
| 3 | **Validity (Final Check)** | Gộp chung 8 bản ghi (gồm cả 2 đơn `Discount_Pct=85%`) thành một tỷ lệ "lỗi hợp lệ" duy nhất (`97.81%`). | Tách thành **Group A — Confirmed DQ Exceptions: `6/365 (1.64%)`** (`3` `Quantity=-1` + `3` orphan `Store_ID`) và **Group B — Business Review Alerts: `2/365 (0.55%)`** (`2` `Discount_Pct=85%` được `DATA_DICTIONARY.md` L33/L48 gọi là *"cảnh báo ngoại lai"*). | Tách rõ 3 chỉ số trong Scorecard: `Confirmed Exception-Free (98.36%)`, `Business Review Alert (0.55%)`, và `Combined Exception- & Alert-Free (97.81%)`. |
| 4 | **Completeness** | Chỉ nêu 1 tỷ lệ cấp bản ghi (`358/365 = 98.08%`), thiếu thống kê tách bạch Null/NaN/Empty/Whitespace từng cột và thiếu tỷ lệ cấp ô bắt buộc. | Cấp bản ghi: `Complete Record Rate = 358/365 (98.08%)`; Cấp ô bắt buộc (4 trường Mandatory × 365 = 1,460 ô): **`1,453/1,460 = 99.52%`**; Toàn bộ ô (4,015 ô): `4,008/4,015 = 99.83%`. | Xuất bảng 11 cột đầy đủ tại `task1_completeness_audit.csv`, trích dẫn căn cứ Mandatory từ `DATA_DICTIONARY.md`. |
| 5 | **Timeliness / Date Format** | Báo cáo `359 ISO, 4 DD/MM/YYYY, 2 MM-DD-YYYY` nhưng không cảnh báo tính mơ hồ cú pháp của `10-09-2024` và `08/10/2024`. | **2 giá trị mơ hồ về cú pháp** khi đứng độc lập: `ORD_10095` (`10-09-2024`) và `ORD_10112` (`08/10/2024`). Chỉ giải đoán được sang tháng 10/2024 dựa trên `DATA_DICTIONARY.md` L44 + bản ghi `10-29-2024` + chuỗi 359 ngày tháng 10/2024. | Báo cáo tách bạch `ISO Conformity = 98.36%`, `Unambiguous Parse = 99.45%`, `Dict-Rule Parse = 100.00%` tại `task1_date_quality_audit.csv`. |
| 6 | **Unique Affected & Overlap (Final Check)** | Chỉ cộng 31 lỗi lõi hoặc chỉ tính theo Duplicate Excess Scope (5), chưa kiểm chứng phép hợp tập hợp `Source_Row_ID` cho cả Duplicate Group Affected Scope (10). | Kiểm chứng bằng Python set union:<br>• **Full Scope:** **A1 (Excess=5)** = `247 occ / 228 unique / 19 overlaps / 137 clean`; **B1 (Affected=10)** = `252 occ / 228 unique / 24 overlaps / 137 clean` *(do cả 5 dòng gốc trùng đều có biến thể `Product_Category`)*.<br>• **Core Scope (+Biz Alerts):** **A2** = `31/31/0/334`; **B2** = `36/36/0/329`.<br>• **Confirmed Core Only:** **A3** = `29/29/0/336`; **B3** = `34/34/0/331`. | Xuất đầy đủ 6 phạm vi set-union tại `task1_final_validation.csv` và đồng bộ trong Mục 4 bên dưới. |

---

## 2. BẢNG DATA HEALTH SCORECARD ĐÃ KIỂM TOÁN & ĐỒNG BỘ (KHÔNG GỘP ĐIỂM 100/100)

| Quality Dimension | Metric | Numerator | Denominator | Actual Result | Status | Evidence |
| :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| **Completeness** | Complete Record Rate (Mandatory fields) | 358 | 365 | **98.08%** | Needs Remediation | 7 dòng thiếu `Customer_ID` (`Source_Row_ID`: 12, 45, 88, 142, 210, 275, 330); `DATA_DICTIONARY.md` L27 xác nhận bắt buộc (`cấm rỗng/null`) |
| **Completeness** | Mandatory Cell Completeness Rate (4 cols) | 1,453 | 1,460 | **99.52%** | Needs Remediation | 4 trường Mandatory (`Order_ID`, `Order_Date`, `Store_ID`, `Customer_ID`) × 365 = 1,460 ô; thiếu 7 ô chuỗi rỗng (`""`) |
| **Completeness** | Overall Cell Completeness Rate (11 cols) | 4,008 | 4,015 | **99.83%** | Informational | 10 cột còn lại đạt 100.00% (0 Null, 0 NaN, 0 Empty, 0 Whitespace-only) |
| **Uniqueness** | Exact Duplicate Excess Rate (`keep='first'`) | 5 | 365 | **1.37%** | Fail (`Order_ID` cấm trùng) | **5 bản sao thừa** (`Source_Row_ID`: 361–365); `DATA_DICTIONARY.md` L24 cấm trùng `Order_ID` |
| **Uniqueness** | Duplicate Affected Record Rate (`keep=False`) | 10 | 365 | **2.74%** | Fail | **10 dòng bị ảnh hưởng** thuộc 5 nhóm trùng (`Source_Row_ID`: 16, 61, 121, 201, 311 & 361–365) |
| **Uniqueness** | Distinct `Order_ID` Rate | 360 | 365 | **98.63%** | Informational | 360 mã đơn phân biệt / 365 dòng (không đồng nhất với tỷ lệ bản ghi đơn nhất) |
| **Uniqueness** | Unique Non-Duplicate Record Rate | 355 | 365 | **97.26%** | Needs Remediation | 355/365 dòng hoàn toàn không thuộc nhóm trùng nào |
| **Validity — Group A** | **Confirmed Validity Exception-Free Rate** | 359 | 365 | **98.36%** | Needs Remediation | **6 Confirmed DQ Exceptions (`1.64%`)**: 3 `Quantity=-1` (L31, L46) + 3 orphan `Store_ID` (L26, L47); không gồm Business Review Alerts |
| **Validity — Group A** | `Quantity > 0` Conformity Rate | 362 | 365 | **99.18%** | Confirmed Exception (Returns) | 3 dòng `Quantity = -1` (`Source_Row_ID`: 50, 160, 290; `DATA_DICTIONARY.md` L31, L46: trả hàng phải cách ly) |
| **Validity — Group A** | `Store_ID` Foreign Key Reference Rate | 362 | 365 | **99.18%** | Confirmed Exception (Orphan FK) | 3 dòng không khớp Master 30 CH: `FPT_992` (row 77), `FPT_990` (rows 185, 315) — *ghi nhận lệch tài liệu L47 ghi `FPT_991/993`* |
| **Validity — Group A** | `Unit_Price_VND > 0` & Numeric Validity | 365 | 365 | **100.00%** | Pass | Min = `350,000`, Max = `31,990,000`, 0 non-numeric, 0 `<= 0` |
| **Validity — Group A** | `Net_Amount_VND` Arithmetic Formula Rate | 365 | 365 | **100.00%** | Pass | 365/365 khớp tuyệt đối `Quantity * Unit_Price_VND * (1 - Discount_Pct/100)` |
| **Validity — Group B** | **Business Review Alert Rate (`Discount_Pct > 50%`)** | 2 | 365 | **0.55%** | Business Review Required | 2 dòng `85%` (`Source_Row_ID`: 105 `ORD_10105`, 240 `ORD_10240`); căn cứ `DATA_DICTIONARY.md` L33 & L48 (*"cảnh báo ngoại lai > 50%"*, không kết luận lỗi kỹ thuật chắc chắn; Alert-Free = `363/365 = 99.45%`) |
| **Validity — Combined** | **Combined Validity Exception- & Alert-Free Rate** | 357 | 365 | **97.81%** | Summary Only | 6 Confirmed Exceptions + 2 Business Review Alerts = 8 dòng gắn cờ (`2.19%`, 0 trùng chéo giữa A và B) |
| **Consistency** | `Product_Category` Canonical Conformity Rate | 149 | 365 | **40.82%** | Critical Remediation | Chỉ `Laptop` (81) & `Tablet` (68) đúng tên chuẩn; **216/365 (59.18%)** là `Known Category Variant` (`Phu kien`: 82, `Gia dung thong minh`: 71, `Dien thoai`: 63) |
| **Consistency** | Known Category Mapping Coverage | 365 | 365 | **100.00%** | Pass (Mappable) | 149 Canonical + 216 Known Variants = 365/365; **`Unknown Category Rate = 0/365 (0.00%)`** |
| **Consistency** | Text Whitespace Conformity Rate (All Text Cols) | 360 | 365 | **98.63%** | Needs Remediation | 5 dòng khoảng trắng đầu/cuối trong `Product_Name` (`Source_Row_ID`: 23, 67, 134, 198, 289); 0 lỗi ở 6 cột text khác |
| **Consistency** | `Sales_Channel` Domain Conformity Rate | 365 | 365 | **100.00%** | Pass | 4 giá trị khớp 100% `DATA_DICTIONARY.md` L30 (`Telesales`: 96, `POS_Store`: 95, `Shopee_Mall`: 91, `Online_Web`: 83) |
| **Consistency** | `Store_ID` Syntax Format Rate (`FPT_\d{3}`) | 365 | 365 | **100.00%** | Pass (Syntax Only) | 365/365 đúng cú pháp `FPT_NNN` (kể cả 3 mã mồ côi `FPT_990/992`) |
| **Timeliness** | `Order_Date` ISO 8601 Conformity Rate | 359 | 365 | **98.36%** | Needs Remediation | 6 dòng ngoài chuẩn ISO: 4 `DD/MM/YYYY`, 2 `MM-DD-YYYY` |
| **Timeliness** | Unambiguous Date Parse Success Rate | 363 | 365 | **99.45%** | Caution (2 Ambiguous) | `ORD_10095` (`10-09-2024`) và `ORD_10112` (`08/10/2024`) mơ hồ cú pháp nếu thiếu quy ước nguồn |
| **Timeliness** | Date Parse Success Rate (Under Dict Convention) | 365 | 365 | **100.00%** | Pass (With Evidence) | Dải ngày tạm tính: `2024-10-01` đến `2024-10-31` khi áp dụng `DATA_DICTIONARY.md` L44 (`DD/MM/YYYY` & `MM-DD-YYYY`) + bằng chứng `10-29-2024` |

---

## 3. CHI TIẾT KIỂM ĐỊNH 5 TRỤC & BẰNG CHỨNG

### 3.1. Completeness (`task1_completeness_audit.csv`)
| Column_Name | Total_Records | Missing_Count | Missing_Rate | Completeness_Rate | Mandatory_Status |
|---|---:|---:|---:|---:|---|
| `Order_ID` | 365 | 0 | 0.00% | 100.00% | Mandatory |
| `Order_Date` | 365 | 0 | 0.00% | 100.00% | Mandatory |
| `Store_ID` | 365 | 0 | 0.00% | 100.00% | Mandatory |
| `Customer_ID` | 365 | **7** | **1.92%** | **98.08%** | Mandatory (`DATA_DICTIONARY.md` L27: *"cấm rỗng/null"*) |
| `Product_Category` | 365 | 0 | 0.00% | 100.00% | Important Analytical |
| `Product_Name` | 365 | 0 | 0.00% | 100.00% | Important Analytical |
| `Sales_Channel` | 365 | 0 | 0.00% | 100.00% | Important Analytical |
| `Quantity` | 365 | 0 | 0.00% | 100.00% | Important Analytical |
| `Unit_Price_VND` | 365 | 0 | 0.00% | 100.00% | Important Analytical |
| `Discount_Pct` | 365 | 0 | 0.00% | 100.00% | Important Analytical |
| `Net_Amount_VND` | 365 | 0 | 0.00% | 100.00% | Important Analytical |

- **Source_Row_ID thiếu `Customer_ID` (đều là chuỗi rỗng `""`, 0 whitespace-only):** `12` (`ORD_10012`), `45` (`ORD_10045`), `88` (`ORD_10088`), `142` (`ORD_10142`), `210` (`ORD_10210`), `275` (`ORD_10275`), `330` (`ORD_10330`).

![Completeness Analysis](charts/completeness_analysis.png)

### 3.2. Uniqueness (`task1_uniqueness_audit.csv`, `task1_duplicate_groups.csv`)

| Order_ID | Occurrence_Count | Duplicate_Type | Source_Row_IDs | Different_Fields |
|---|---:|---|---|---|
| `ORD_10016` | 2 | Exact Duplicate | `16, 361` *(index 15, 360)* | None |
| `ORD_10061` | 2 | Exact Duplicate | `61, 362` *(index 60, 361)* | None |
| `ORD_10121` | 2 | Exact Duplicate | `121, 363` *(index 120, 362)* | None |
| `ORD_10201` | 2 | Exact Duplicate | `201, 364` *(index 200, 363)* | None |
| `ORD_10311` | 2 | Exact Duplicate | `311, 365` *(index 310, 364)* | None |

- **Căn cứ nghiệp vụ:** `DATA_DICTIONARY.md` L24 quy định `Order_ID` là *"Mã đơn hàng duy nhất | cấm trùng lặp"*. Toàn bộ 5 nhóm trùng khít 11/11 cột (`Exact Duplicate`, `0` xung đột dữ liệu). **Duplicate Excess = 5 (`1.37%`)**; **Duplicate Affected = 10 (`2.74%`)**; **Unique Non-Duplicate = 355 (`97.26%`)**.

![Uniqueness Analysis](charts/uniqueness_analysis.png)

### 3.3. Validity — Tách Group A (Confirmed Exceptions) & Group B (Business Review Alerts)

#### Nhóm A — Confirmed Data Quality Exceptions (`6/365 = 1.64%`; Exception-Free Rate = `98.36%`)

| Source_Row_ID | Column_Name | Raw_Value | Validation_Rule | Validation_Status | Evidence |
|---:|---|---|---|---|---|
| 50 | `Quantity` | `-1` | `Quantity > 0`; `<= 0` trả hàng phải cách ly (`DATA_DICTIONARY.md` L31, L46) | `CONFIRMED_EXCEPTION_RETURN` | `ORD_10050`, `Net_Amount_VND = -2,990,000` |
| 77 | `Store_ID` | `FPT_992` | Bắt buộc tồn tại trong Store Master (`DATA_DICTIONARY.md` L26, L47) | `CONFIRMED_EXCEPTION_ORPHAN_FK` | `ORD_10077`; ngoài `FPT_001..FPT_030` |
| 160 | `Quantity` | `-1` | `Quantity > 0`; `<= 0` trả hàng phải cách ly (L31, L46) | `CONFIRMED_EXCEPTION_RETURN` | `ORD_10160`, `Net_Amount_VND = -6,490,000` |
| 185 | `Store_ID` | `FPT_990` | Bắt buộc tồn tại trong Store Master (L26, L47) | `CONFIRMED_EXCEPTION_ORPHAN_FK` | `ORD_10185`; ngoài `FPT_001..FPT_030` |
| 290 | `Quantity` | `-1` | `Quantity > 0`; `<= 0` trả hàng phải cách ly (L31, L46) | `CONFIRMED_EXCEPTION_RETURN` | `ORD_10290`, `Net_Amount_VND = -23,740,500` |
| 315 | `Store_ID` | `FPT_990` | Bắt buộc tồn tại trong Store Master (L26, L47) | `CONFIRMED_EXCEPTION_ORPHAN_FK` | `ORD_10315`; ngoài `FPT_001..FPT_030` |

#### Nhóm B — Business Review Alerts (`2/365 = 0.55%`; Alert-Free Rate = `99.45%`)

| Source_Row_ID | Column_Name | Raw_Value | Validation_Rule | Validation_Status | Evidence |
|---:|---|---|---|---|---|
| 105 | `Discount_Pct` | `85` | `0% <= Discount_Pct <= 50%`; `>50%` **cảnh báo ngoại lai** (`DATA_DICTIONARY.md` L33, L48) | `BUSINESS_REVIEW_ALERT` | `ORD_10105`, Dell Inspiron 15, `Net = 2,398,500` (cần xác minh chương trình khuyến mãi, không tự kết luận lỗi dữ liệu chắc chắn) |
| 240 | `Discount_Pct` | `85` | `0% <= Discount_Pct <= 50%`; `>50%` **cảnh báo ngoại lai** (L33, L48) | `BUSINESS_REVIEW_ALERT` | `ORD_10240`, AirPods Pro 2, `Net = 853,500` (cần xác minh nghiệp vụ) |

- **Thống kê `Quantity` (365 dòng):** Missing = `0`, Non-numeric = `0`, `= 0`: `0`, `< 0`: `3`, `> 0`: `362`, Min = `-1`, Max = `5`, Mean = `1.47`, Median = `1.0`.
- **Thống kê `Unit_Price_VND` (365 dòng):** Missing = `0`, Non-numeric = `0`, `<= 0`: `0`, `> 0`: `365`, Min = `350,000`, Max = `31,990,000`, Mean = `11,751,205.48`, Median = `9,490,000`.

![Validity Analysis](charts/validity_analysis.png)

### 3.4. Consistency (`task1_category_consistency.csv`, `task1_text_consistency.csv`, `task1_categorical_frequency.csv`)

| Raw_Category | Frequency | Percentage | Canonical_Category | Mapping_Status | Evidence_Basis |
|---|---:|---:|---|---|---|
| `Phu kien` | 82 | 22.47% | `Phụ kiện` | **Known Category Variant** | Bảng mapping đề bài (không dấu tiếng Việt) |
| `Laptop` | 81 | 22.19% | `Laptop` | **Canonical Category** | Khớp trực tiếp chuẩn từ điển |
| `Gia dung thong minh` | 71 | 19.45% | `Gia dụng` | **Known Category Variant** | `DATA_DICTIONARY.md` L28 công nhận nhóm thứ 5 hợp lệ (`Gia dụng`) — biến thể tên dài không dấu |
| `Tablet` | 68 | 18.63% | `Tablet` | **Canonical Category** | Khớp trực tiếp chuẩn từ điển |
| `Dien thoai` | 63 | 17.26% | `Smartphone` | **Known Category Variant** | Bảng mapping đề bài (`DATA_DICTIONARY.md` L28: `Điện thoại`) |

- **Kết luận Consistency:** `Canonical = 149/365 (40.82%)`, `Known Variants = 216/365 (59.18%)`, `Unknown = 0/365 (0.00%)`. Văn bản toàn bộ 7 cột text chỉ có **5 dòng dính khoảng trắng đầu/cuối ở `Product_Name`** (`Source_Row_ID`: 23, 67, 134, 198, 289; `Whitespace Conformity = 98.63%`), 0 cặp lệch hoa/thường.

![Category & Text Consistency Analysis](charts/category_consistency_analysis.png)

### 3.5. Timeliness / Date Format (`task1_date_quality_audit.csv`, `task1_date_format_distribution.csv`)

- **Phân bổ định dạng:** `ISO YYYY-MM-DD`: `359` (`98.36%`), `DD/MM/YYYY`: `4` (`1.10%`), `MM-DD-YYYY`: `2` (`0.55%`), Empty/Null: `0`, Invalid Calendar: `0`.
- **Kiểm định tính mơ hồ:** `Source_Row_ID 95` (`ORD_10095`: `'10-09-2024'`) và `Source_Row_ID 112` (`ORD_10112`: `'08/10/2024'`) đều có cả hai số `<= 12` nên **mơ hồ về cú pháp độc lập**; chỉ giải đoán tạm thời sang `2024-10-09` và `2024-10-08` dựa trên 3 bằng chứng hội tụ (`DATA_DICTIONARY.md` L44 quy định `DD/MM/YYYY` & `MM-DD-YYYY`, bản ghi `ORD_10230: 10-29-2024`, và dải 359 ngày tháng 10/2024 `2024-10-01`..`2024-10-31`) — không ghi đè nguồn.

![Date Format Analysis](charts/date_format_analysis.png)

---

## 4. PHÂN TÍCH CHỒNG LẤN LỖI & UNIQUE AFFECTED RECORDS (SCOPE A VS. SCOPE B — PYTHON SET UNION)

Toàn bộ các con số dưới đây được tính bằng phép hợp tập hợp `Source_Row_ID` độc lập trong Python (`task1_final_validation.csv`), tuyệt đối không cộng cơ học các nhóm lỗi:

| Phạm vi kiểm định (Profiling Only — Không phải Clean/Quarantine) | Total Error Occurrences | Unique Affected Records | Overlap Records (`>=2`) | Clean Profile Records | Clean Profile (%) |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **A1 — Duplicate Excess Scope (5) + Full 5 trục (gồm 216 Category Variants & 2 Biz Alerts)** | **247** | **228** *(62.47%)* | **19** | **137** | **37.53%** |
| **B1 — Duplicate Group Affected Scope (10) + Full 5 trục (gồm 216 Category Variants & 2 Biz Alerts)** | **252** | **228** *(62.47%)* | **24** | **137** | **37.53%** |
| **A2 — Duplicate Excess Scope (5) + Core Only (trừ 216 Variants, gồm 2 Biz Alerts)** | **31** | **31** *(8.49%)* | **0** | **334** | **91.51%** |
| **B2 — Duplicate Group Affected Scope (10) + Core Only (trừ 216 Variants, gồm 2 Biz Alerts)** | **36** | **36** *(9.86%)* | **0** | **329** | **90.14%** |
| **A3 — Duplicate Excess Scope (5) + Confirmed Core Only (trừ 216 Variants & trừ 2 Biz Alerts)** | **29** | **29** *(7.95%)* | **0** | **336** | **92.05%** |
| **B3 — Duplicate Group Affected Scope (10) + Confirmed Core Only (trừ 216 Variants & trừ 2 Biz Alerts)** | **34** | **34** *(9.32%)* | **0** | **331** | **90.68%** |

- **Giải thích toán học:** Ở Full Scope (**A1 vs. B1**), `Unique Affected Records` giữ nguyên **`228`** vì cả 5 bản ghi gốc của 5 nhóm trùng (`Source_Row_ID: 16, 61, 121, 201, 311`) đều đã nằm sẵn trong tập 216 biến thể `Product_Category`, khiến `Overlap Records` tăng từ **`19` → `24`** (`+5`). Ngược lại, ở Core Scope không tính biến thể danh mục (**A2 vs. B2** và **A3 vs. B3**), 5 bản ghi gốc này không dính lỗi lõi nào khác nên `Unique Affected Records` tăng đúng `+5` (`31 → 36` và `29 → 34`).

![Data Quality Overview](charts/data_quality_overview.png)

---

## 5. BUSINESS INSIGHTS TỪ KIỂM TOÁN TASK 1 (6 PHÁT HIỆN CÓ BẰNG CHỨNG)

1. **Khuyết thiếu `Customer_ID` trên 7 giao dịch (Completeness — Ưu tiên: HIGH)**
   - *Số liệu thực tế:* `7/365` dòng (`1.92%`, tổng `Net_Amount_VND` của 7 dòng là `173,781,500 VNĐ`, trong đó `ORD_10142`: `74.95M` và `ORD_10275`: `53.96M`).
   - *Tác động nghiệp vụ:* Làm gián đoạn phân tích khách hàng (RFM, CLV, tỷ lệ mua lại) và đối chiếu bảo hành. *(Giả thuyết nguyên nhân cần xác minh thực địa: bỏ qua nhập SĐT khách vãng lai hoặc lỗi đồng bộ CRM).*
   - *Đề xuất Task tiếp theo:* Xử lý theo quy tắc trường bắt buộc ở Task 3 và gửi đội vận hành đối chiếu hóa đơn gốc.
2. **5 nhóm đơn hàng trùng lặp ảnh hưởng 10 dòng dữ liệu (Uniqueness — Ưu tiên: CRITICAL)**
   - *Số liệu thực tế:* `5` bản sao thừa (`Excess = 1.37%`, `Source_Row_ID 361–365`, tổng `Net_Amount_VND = 141,407,500 VNĐ`, riêng `ORD_10311` chiếm `95,970,000 VNĐ`), ảnh hưởng tổng cộng `10/365` dòng (`Affected = 2.74%`).
   - *Tác động nghiệp vụ:* Thổi phồng số lượng đơn hàng (`+1.39%` trên 360 đơn phân biệt) và sai lệch doanh thu nếu tổng hợp trực tiếp. *(Giả thuyết nguyên nhân: chạy lặp tác vụ đồng bộ lô cuối kỳ mà không có khóa idempotency).*
   - *Đề xuất Task tiếp theo:* Giữ bản gốc đầu tiên, cách ly 5 bản sao thừa ở Task 3.
3. **6 Confirmed Validity Exceptions (`Quantity = -1` & Orphan `Store_ID`) và 2 Business Review Alerts (`Discount_Pct = 85%`) (Validity — Ưu tiên: HIGH)**
   - *Số liệu thực tế:* Group A gồm `3` đơn trả hàng `Quantity = -1` (tổng `Net_Amount_VND = -33,220,500 VNĐ`, kéo `Min(Net_Amount_VND) = -23,740,500 VNĐ`) và `3` đơn `Store_ID` không có trong Store Master (`FPT_992` x1, `FPT_990` x2, tổng `30,386,500 VNĐ`); Group B gồm `2` đơn `Discount_Pct = 85%` (`ORD_10105`, `ORD_10240`, `Net = 3,252,000 VNĐ` trên giá niêm yết `21,680,000 VNĐ`).
   - *Tác động nghiệp vụ:* Trộn đơn trả hàng làm méo AOV và sản lượng bán; đơn `Store_ID` mồ côi bị mất khi `INNER JOIN` báo cáo chi nhánh; riêng 2 đơn `Discount_Pct = 85%` là **cảnh báo nghiệp vụ (Business Review Alert)** cần bộ phận Kinh doanh/Kiểm toán xác minh là khuyến mãi xả kho hợp lệ hay lỗi cấu hình trước khi kết luận sai sót.
   - *Đề xuất Task tiếp theo:* Cách ly Group A theo quy tắc cứng ở Task 3; chuyển Group B vào luồng xác minh nghiệp vụ (HITL).
4. **59.18% bản ghi `Product_Category` chưa đồng nhất tên chuẩn (Consistency — Ưu tiên: HIGH)**
   - *Số liệu thực tế:* `216/365` dòng mang tên biến thể không dấu/chưa chuẩn (`Phu kien`: 82, `Gia dung thong minh`: 71, `Dien thoai`: 63), cùng `5` dòng `Product_Name` dính khoảng trắng thừa.
   - *Tác động nghiệp vụ:* Gây phân mảnh nhóm ngành hàng và tên SKU khi tích hợp đa nguồn hoặc chạy `GROUP BY` trên BI.
   - *Đề xuất Task tiếp theo:* Chuẩn hóa từ điển danh mục và `strip()` văn bản ở Task 2.
5. **6 bản ghi `Order_Date` lệch chuẩn ISO 8601, gồm 2 ngày mơ hồ cú pháp (Timeliness — Ưu tiên: MEDIUM)**
   - *Số liệu thực tế:* `6/365` dòng (`1.64%`) dùng `DD/MM/YYYY` (4) và `MM-DD-YYYY` (2), trong đó `10-09-2024` (`ORD_10095`) và `08/10/2024` (`ORD_10112`) mơ hồ cú pháp khi đứng độc lập.
   - *Tác động nghiệp vụ:* Dễ gây nhảy kỳ báo cáo sang tháng 8 hoặc tháng 9 nếu phần mềm BI tự suy diễn định dạng ngày.
   - *Đề xuất Task tiếp theo:* Parse tường minh theo từng regex nguồn sau khi xác nhận quy ước `DATA_DICTIONARY.md` L44 ở Task 2.
6. **Sai lệch tài liệu mô tả (`Metadata Drift`) tại `DATA_DICTIONARY.md` (Governance — Ưu tiên: MEDIUM)**
   - *Số liệu thực tế:* `DATA_DICTIONARY.md` L47 liệt kê 3 mã chi nhánh lỗi là `FPT_990, FPT_991, FPT_993`, trong khi dữ liệu gốc thực tế chứa `FPT_990` (2 dòng) và `FPT_992` (1 dòng).
   - *Tác động nghiệp vụ:* Gây nhầm lẫn nếu kỹ sư viết luật lọc cứng theo danh sách ví dụ trong tài liệu thay vì đối chiếu động (`anti-join`) với `fpt_shop_store_master.csv`.
   - *Đề xuất:* Luôn kiểm tra khóa ngoại động bằng `store_master` và cập nhật lại `DATA_DICTIONARY.md`.

---

## 6. KẾT QUẢ PYTHON SANITY CHECK (`task1_sanity_check.csv` & `task1_final_validation.csv`)

| Check_ID | Check_Name | Expected_Result | Actual_Result | Status |
|---|---|---|---|---|
| `SC-01` | Raw Row Count | 365 | 365 | **PASS** |
| `SC-02` | Raw Column Count | 11 | 11 | **PASS** |
| `SC-03` | Missing Cells (Null/Empty/WS) | 7 in `Customer_ID`; 0 in other 10 cols | 7 empty strings in `Customer_ID`; 0 WS-only | **PASS** |
| `SC-04` | Duplicate Full Rows (Excess vs Affected) | Tách bạch Excess=5 và Affected=10 | Excess=5 (1.37%), Affected=10 (2.74%), Groups=5, NonDup=355 | **REMEDIATED_PASS** |
| `SC-05` | Duplicate `Order_ID` | 5 excess Exact Duplicates, 0 conflicting | Distinct=360, Excess=5, Affected=10, Conflicting=0 | **PASS** |
| `SC-06` | `Quantity <= 0` (Validity Group A) | 3 confirmed return exceptions (L31, L46) | 3 records (Min=-1, Max=5, Mean=1.47, Median=1.0) | **PASS** |
| `SC-07` | `Unit_Price_VND <= 0` & Non-numeric | 0 | 0 (Min=350,000, Max=31,990,000) | **PASS** |
| `SC-08` | `Discount_Pct > 50%` (Validity Group B Alert) | 2 Business Review Alerts (85%, L33 & L48) | 2 alerts = 85% (`ORD_10105`, `ORD_10240`); tách khỏi Group A (6) | **REMEDIATED_PASS** |
| `SC-09` | `Store_ID` FK vs Store Master (Validity Group A) | 3 confirmed orphan FK (*note L47 drift*) | Matched=362, Orphan=3 (`FPT_992` x1, `FPT_990` x2) | **PASS_WITH_DICT_DRIFT_NOTE** |
| `SC-10` | `Product_Category` Canonical Conformity | Tách Canonical vs Known Variants | Canonical=149 (40.82%), Variants=216 (59.18%), Unknown=0 | **REMEDIATED_PASS** |
| `SC-11` | Text Whitespace (All text cols) | 5 rows in `Product_Name` | 5 rows (`Source_Row_ID`: 23, 67, 134, 198, 289) | **PASS** |
| `SC-12` | Date Format & Ambiguity Check | 359 ISO, 4 `DD/MM`, 2 `MM-DD`, 2 ambiguous | ISO=359 (98.36%), Ambiguous=2 (`10-09-2024`, `08/10/2024`) | **REMEDIATED_PASS** |
| `SC-13` | Unique Affected & Overlap (Scope A vs Scope B) | Phép hợp tập hợp `Source_Row_ID` độc lập | Full: **A1**=247/228/19, **B1**=252/228/24; Core(+Alerts): **A2**=31/31/0, **B2**=36/36/0; Confirmed Core: **A3**=29/29/0, **B3**=34/34/0 | **REMEDIATED_PASS** |
| `SC-14` | Raw File Immutability (SHA256) | 100% unchanged | `Unchanged=True` | **PASS** |

---

## 7. TRẠNG THÁI NGHIỆM THU CUỐI CÙNG TASK 1

- **TRẠNG THÁI NGHIỆM THU: `PASS`** — Đã hoàn tất Final Check bằng thực thi Python độc lập, đồng bộ 100% số liệu giữa tất cả các mục báo cáo, giữ nguyên tệp gốc (`SHA256` không đổi) và dừng đúng tại Task 1.
