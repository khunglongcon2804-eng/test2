# CS_Kết quả khảo sát CS - Report Documentation

Tài liệu này được dựng từ report Power BI Desktop đang mở ngày 2026-05-11. Nguồn đọc metadata: `C:\Users\S16112\Downloads\CS_Kết quả khảo sát CS.pbix` và local Analysis Services workspace của Power BI Desktop.

## 1. Report Overview

- **Report name:** CS_Kết quả khảo sát CS
- **PBIX path:** `C:\Users\S16112\Downloads\CS_Kết quả khảo sát CS.pbix`
- **Power BI Service IDs:** Workspace object id `0c1a767d-1691-4e9d-8f98-bd4f4235b799`, Report id `d77bf887-527e-4ae2-bf79-1810686e5a7d`, Dataset id `eb5949e2-9f3b-4769-8b07-7bb461cc0a15`
- **Inferred link:** `https://app.powerbi.com/groups/0c1a767d-1691-4e9d-8f98-bd4f4235b799/reports/d77bf887-527e-4ae2-bf79-1810686e5a7d`
- **Owner:** Cần xác nhận
- **Team to contact:** CS / Vận hành, cần xác nhận owner nghiệp vụ và owner kỹ thuật
- **Stakeholders:** Vận hành cửa hàng, CS, AM/RSM/SM/SUP, quản lý cửa hàng, nhóm theo dõi chất lượng phục vụ
- **Report created from:** Cloud, Power BI Desktop release metadata `2026.04`
- **Active page khi kiểm tra:** Chi tiết NPS
- **Model size hiện tại:** 81 tables, 885 columns, 92 measures, 90 relationships, 161 visuals trên 15 pages

## 2. Mục Đích Của Report

**Problem statement:** Report theo dõi kết quả khảo sát CS/NPS và các điểm liên quan tới chất lượng phục vụ tại shop/nhân viên. Báo cáo gom dữ liệu khảo sát, ticket TFEX, phản hồi, QC AI, chấm công, target và khung thưởng/phạt để trả lời ai đang đạt/chưa đạt, lỗi nằm ở đâu, và thưởng/phạt phát sinh như thế nào.

**Business questions chính:**

- NPS của shop/nhân viên theo tháng, miền, RSM, AM, cửa hàng, size shop đang đạt hay không đạt target?
- Tổng số phiếu Hài lòng, Bình thường, Không hài lòng, Nhắc nhở, Vi phạm là bao nhiêu?
- Tỷ lệ khảo sát qua SMS/ZNS, HappyCall, Autocall/QC AI như thế nào?
- Tư vấn chính sách Smember/SStudent có được thực hiện không, theo shop và theo nhân viên?
- Các ticket vi phạm/phản hồi có trạng thái, nguồn, nhãn, loại ghi nhận, phương thức và nhân sự liên quan ra sao?
- Cửa hàng/nhân viên nào được thưởng hoặc bị phạt theo logic target, xếp hạng và vi phạm?

**Glossary / viết tắt nên ghi trong report docs:**

- **NPS:** chỉ số chất lượng/hài lòng trong report; measure shop tính theo `(Hài lòng - Vi phạm) / Tổng khảo sát`.
- **TFEX:** hệ thống/tập dữ liệu ticket phản ánh, đánh giá, khiếu nại.
- **HaveTicket / NoTicket:** nhóm phiếu có/không có ticket TFEX liên quan.
- **SMember:** tư vấn chính sách Smember.
- **SStudent:** tư vấn chính sách Học sinh - Sinh viên.
- **SMS/ZNS, HappyCall, Autocall, QC AI:** nguồn/kênh khảo sát hoặc kiểm tra.
- **AM/RSM/SM/SUP:** cấp quản lý vận hành; cần xác nhận định nghĩa chính thức nội bộ.
- **Size shop:** phân loại quy mô shop dùng cho target/thưởng.
- **IsWarning:** flag cảnh báo shop trong trang Kết quả khảo sát.

## 3. Data Tables / Original Data Sources

### 3.1 Main Source Tables

| Table | Source | Grain | Loaded rows | Data window / logic chính |
|---|---|---:|---:|---|
| `FACT_NPS_TICKET` | BigQuery `cellphones-data-platform.cps_organization_datamart.fact_nps_ticket` | 1 phiếu khảo sát / hóa đơn / ticket survey | 2,366,062 | `ngay_tao_phieu` từ 2025-10-01 đến 2026-05-10; loại trừ nguồn `Tại Cửa Hàng`; map nhiều cột khảo sát KH/NV, trạng thái, nguồn, phương thức |
| `FACT_TFEX_TICKET` | BigQuery `cellphones-data-platform.cps_data_hrw_dwh.fact_tfex_ticket` + `hrw_tfex_ticket_activities` | 1 ticket TFEX | 20,069 | `Tạo lúc` từ 2025-12-01 đến 2026-05-10; chỉ lấy nhãn liên quan Shop/XLKN/Cần QLCH gọi/Khen thưởng; chuẩn hóa một số mã cửa hàng |
| `FACT_TFEX_FEEDBACK` | BigQuery `cellphones-data-platform.cps_data_hrw_dwh.hrw_tfex_feedback` | 1 phản hồi mới nhất / ticket | 1,934 | Lấy feedback 1 tháng gần nhất, `QUALIFY ROW_NUMBER()` theo ticket mới nhất |
| `FACT_QC_AI` | BigQuery call logs + sales transaction + sheet line-shop info | 1 cuộc gọi/order/tiêu chí QC AI | 18,613 | Dữ liệu 2 tháng gần nhất, join theo số điện thoại/line/shop, dùng cho Smember và QC AI |
| `FACT_SALES_TICKET` | BigQuery sales transaction + audit order changes | order đã tiếp nhận/tư vấn | 0 hiện tại | Lọc audit từ 2025-05-01, `MethodID = 58`, data hiện đang không có row trong model loaded |
| `FACT_Công_ChiTiet` | BigQuery `cellphones-data-platform.cps_organization_datamart.cps_cong_chi_tiet` | 1 nhân viên / ngày / ca | 148,277 | 2 tháng gần nhất, nhân viên mã `S*`, công đã duyệt, CPS non-PG; dùng làm nền shop/nhân viên |
| `FACT_GSheet_Target_NPS` | Google Sheet published xlsx | target theo miền/đối tượng/ngày | - | Unpivot target theo tháng, bung mỗi StartDate thành daily rows |
| `FACT_GSheet_KhungThuong` | Google Sheet published xlsx | khung thưởng theo miền/size shop/tháng áp dụng | - | Tạo `EndDate` bằng next start date hoặc cuối tháng hiện tại |
| `DIM_Danh mục_Phòng ban` | BigQuery `cps_DA_General_Transform.dim_department` | 1 phòng ban/cửa hàng | - | Dimension chính cho miền/RSM/AM/cửa hàng/size/type |
| `DIM_Danh mục_Nhân viên` | BigQuery HR/ERP tables | 1 nhân viên | - | Mapping mã nhân viên, Hara/Harawork, chức danh, phòng ban |
| `DIM_Phân quyền_User`, `DIM_Phân quyền_Vận hành` | BigQuery + calculated table | user/store permission | - | Dùng cho RLS vận hành |

Google Sheets dependencies:

- `DIM_Shop_Warning`: `https://docs.google.com/spreadsheets/d/e/2PACX-1vSSbNcFj3JCJGxEIjAS7hkWoOi3K60B3y-5Gth1VrVKD8PZ5F50ZaDb7JyLDl8ZuHyG1061RPvbD99K/pub?output=xlsx`
- `FACT_GSheet_Target_NPS`: `https://docs.google.com/spreadsheets/d/e/2PACX-1vTA7nc01TSbED-PsVXqrupk9MvtxCEDnt_NPRfYrr_0Kz0ltAXpMRr-hYmc7F1UaugPp-kKsF_wad_e/pub?output=xlsx`
- `DIM_Danh mục_Shop_SMKN`: `https://docs.google.com/spreadsheets/d/e/2PACX-1vTwHaFyF_TWXVJLFL98imtp7wkwVkkQR_LnmBiN0h2P6uNXh7HTWHJ_tfEf12O55RbvAmth1hD1fbkS/pub?output=xlsx`
- `FACT_GSheet_KhungThuong_Source`: `https://docs.google.com/spreadsheets/d/e/2PACX-1vRVSEDMypA1p38DmyidhNyi9dPcGsTDLJi64g5wOBbVAPWl3ucQgBh6sRxE4kzm7GAKAFopVmObTQOv/pub?output=xlsx`

### 3.2 Calculated / Derived Tables

| Table | Derived from | Purpose / grain |
|---|---|---|
| `FACT_NPS_Survey` | `FACT_NPS_TICKET` | Survey detail cho phương thức Bán lẻ / Đơn đến cửa hàng / Đơn giao hàng |
| `FACT_NPS_Survey_SMember` | `FACT_NPS_TICKET` union `FACT_QC_AI` | Phiếu tư vấn Smember, gồm nguồn khảo sát truyền thống và QC AI |
| `FACT_NPS_SURVEY_SStudent` | `FACT_NPS_TICKET` | Phiếu tư vấn Học sinh - Sinh viên từ 2026-01-01 |
| `FACT_NPS_SHOP` | `FACT_Công_ChiTiet` | Shop/month base cho NPS shop, lọc trưởng/trợ lý cửa hàng và shop đủ ngày công |
| `FACT_NPS_NV` | `FACT_Công_ChiTiet` | Employee/month base cho NPS nhân viên |
| `FACT_TFEX_SHOP` | `FACT_TFEX_TICKET` | Vi phạm shop, split/unpivot nhãn để phân loại lỗi |
| `NPS_Detail_Evaluation` | `FACT_TFEX_TICKET` union `FACT_NPS_TICKET` | Detail phiếu/ticket cho trang Chi tiết NPS |
| `Rank_Survey_SMember`, `Rank_Survey_SStudent` | Survey facts | Bảng rank theo shop/month cho tư vấn chính sách |
| `Parameter*` tables | Field parameters | Cho phép đổi axis/metric như Miền/AM/Cửa hàng/Size, Ngày/Tuần/Tháng, metric NPS |

### 3.3 Refresh Frequency

Table `Ghi chú` trong model ghi cho report này:

- **Bắt đầu cập nhật lúc:** 5h30, 13h, 16h, 19h và 21h
- **Dữ liệu gần nhất ghi nhận lúc:** `[Bắt đầu cập nhật lúc] - 1 giờ`

Lưu ý: metadata trên là dữ liệu đang loaded trong PBIX tại thời điểm kiểm tra, không phải refresh mới từ nguồn.

### 3.4 Data Lineage / Pipeline Flow

```text
BigQuery fact_nps_ticket
  -> FACT_NPS_TICKET
  -> FACT_NPS_Survey
  -> FACT_NPS_Survey_SMember
  -> FACT_NPS_SURVEY_SStudent
  -> NPS_Detail_Evaluation

BigQuery fact_tfex_ticket + hrw_tfex_ticket_activities
  -> FACT_TFEX_TICKET
  -> FACT_TFEX_SHOP
  -> NPS_Detail_Evaluation

BigQuery hrw_tfex_feedback
  -> FACT_TFEX_FEEDBACK

BigQuery sales/order/call logs + Google Sheet line-shop info
  -> FACT_QC_AI
  -> FACT_NPS_Survey_SMember

BigQuery cps_cong_chi_tiet
  -> FACT_Công_ChiTiet
  -> FACT_NPS_SHOP
  -> FACT_NPS_NV

Google Sheets target/khung thưởng/warning
  -> FACT_GSheet_Target_NPS
  -> FACT_GSheet_KhungThuong
  -> DIM_Shop_Warning
  -> reward/target measures and visuals
```

### 3.5 Relationships / Model Notes

- Model có 90 relationships, trong đó 46 relationships core không tính auto local date tables.
- Fact tables chủ yếu nối về `Dim_Date`, `DIM_Danh mục_Phòng ban`, `DIM_Danh mục_Nhân viên`, `DIM_Danh mục_Miền`, `DIM_Nguồn khảo sát`.
- Các quan hệ quan trọng:
  - `FACT_NPS_TICKET[Cửa hàng]` -> `DIM_Danh mục_Phòng ban[HaraID]`
  - `FACT_NPS_TICKET[Ngày tạo]` -> `Dim_Date[date]`
  - `FACT_NPS_Survey*` -> `DIM_Danh mục_Phòng ban[HaraID]`, `DIM_Phân quyền_Vận hành[HaraID]`, `DIM_Nguồn khảo sát[Nguồn]`
  - `FACT_NPS_Survey_SMember[Nhân viên bán]` -> `DIM_Danh mục_Nhân viên[Mã nhân viên Harawork]`
  - `FACT_TFEX_TICKET[Cửa hàng]` -> `DIM_Danh mục_Phòng ban[Bộ phận]`
  - `FACT_TFEX_FEEDBACK[Mã Ticket]` -> `FACT_TFEX_TICKET[Mã ticket]`
  - `FACT_NPS_SHOP[StartDate]` -> `Dim_Date[date]`
  - `FACT_NPS_NV[Mã nhân viên]` -> `DIM_Danh mục_Nhân viên[Mã nhân viên]`
- Report-level filters:
  - `Dim_Date[IsActive] = 1`
  - `DIM_Danh mục_Phòng ban[Type] = "Cửa Hàng"`
  - `DIM_Danh mục_Phòng ban[Cửa hàng gộp]` không chứa `B2B`
- RLS roles phát hiện trong model: `Vận hành_Cửa hàng`, `Vận hành_OP`, `Vận hành_AM`. Các role filter trên `DIM_Phân quyền_Vận hành` dựa vào `USERPRINCIPALNAME()` và mapping trong `DIM_Phân quyền_User`.

## 4. Measures

Model có 92 measures, tập trung trong bảng `_Measure`. File inventory đầy đủ đã được export ở `C:\Users\S16112\.codex\tmp\cs_kqs_inspection\measures_inventory.csv`.

| Measure | Definition / logic | Used for |
|---|---|---|
| `NPS_Shop` | `DIVIDE([Số phiếu Hài lòng] - [Số phiếu Vi phạm_HaveTicket], [Tổng khảo sát], BLANK())` | NPS shop, target, đánh giá đạt/không đạt |
| `Tổng khảo sát` | `[Số phiếu Hài lòng] + [Số phiếu Bình thường] + [Số phiếu Không hài lòng] + [Số phiếu Vi phạm_HaveTicket] + [Số phiếu Nhắc nhở_HaveTicket]` | mẫu số NPS và tổng phiếu |
| `Số phiếu Hài lòng` | `[Số phiếu Hài lòng_NoTicket] + [Số phiếu Hài lòng_HaveTicket]` | NPS, card, matrix |
| `Số phiếu Vi phạm_HaveTicket` | distinct count `FACT_TFEX_TICKET[Mã ticket]` với `Kết luận = "Có vi phạm"` | NPS, vi phạm, thưởng/phạt |
| `Target NPS` | average `FACT_GSheet_Target_NPS[Target]` với `Đối tượng = "NPS"` | target theo miền/date |
| `%Target NPS` | `ROUND(DIVIDE([NPS_Shop], [Target NPS]), 4)` | đánh giá đạt target |
| `Đánh giá` | `IF([%Target NPS] >= 0.999999, "Đạt", "Không đạt")` | status đạt/không đạt |
| `NPS_NV` | Nếu nhân viên thuộc SMKN thì dùng average `FACT_NPS_NV[NPS]`; ngược lại tính `(Hài lòng - Vi phạm) / Tổng khảo sát` từ `FACT_NPS_NV` | NPS nhân viên |
| `Tỷ lệ khảo sát` | `[Số lượng đơn hàng đã khảo sát] / [Số lượng đơn hàng]` | trang Kết quả khảo sát |
| `Tỷ lệ có tư vấn` | `[Số lượng phiếu có tư vấn] / [Số lượng phiếu tư vấn]` | Smember |
| `Tỷ lệ không tư vấn` | `[Số lượng phiếu không tư vấn] / [Số lượng phiếu tư vấn]` | Smember |
| `Tỷ lệ có tư vấn/phiếu bán` | `[Số lượng phiếu có tư vấn] / [Số lượng đơn hàng]` | Smember trên đơn hàng |
| `Tỷ lệ có tư vấn SStudent` | `[Số lượng phiếu có tư vấn SStudent] / [Số lượng phiếu tư vấn SStudent]` | SStudent |
| `Phạt tư vấn_NV` | phạt theo số lượng không tư vấn, hard-code rule riêng cho `2025/07`, sau đó dùng ngưỡng khác | thưởng/phạt nhân viên Smember |
| `Ngày cập nhật` | `MAX('Update'[Ngày khảo sát gần nhất])` | card ngày cập nhật |

Nhóm measures chính:

- **NPS/target:** `NPS_Shop`, `NPS_NV`, `Target NPS`, `%Target NPS`, `Đánh giá`, `%Hài lòng_Shop`, `%Vi phạm_Shop`
- **Ticket/survey counts:** `Tổng khảo sát`, `Số phiếu Hài lòng`, `Số phiếu Bình thường`, `Số phiếu Không hài lòng`, `Số phiếu Nhắc nhở_HaveTicket`, `Số phiếu Vi phạm_HaveTicket`
- **Survey coverage:** `Số lượng đơn hàng`, `Số lượng đơn hàng đã khảo sát`, `Tỷ lệ khảo sát`, channel variants SMS/HappyCall/Autocall
- **Counseling:** `Số lượng phiếu có tư vấn`, `Số lượng phiếu không tư vấn`, `Tỷ lệ có tư vấn`, `Tỷ lệ không tư vấn`, Smember/SStudent variants
- **Reward/penalty:** `Phạt tư vấn_NV`, shop achieve/not achieve, khung thưởng, lỗi phạt/khen thưởng
- **Detail analysis:** `SL_Bình thường_All`, `SL_Vi phạm_Trạng thái`, `Tỉ lệ % vi phạm theo trạng thái`, `Chi tiết Vi phạm`, `Tổng hợp Lỗi`

## 5. Visualizations + Filters + Parameters Per Page

### 5.1 Page Overview

| # | Page | Visuals | Purpose | Slicers / parameters |
|---:|---|---:|---|---|
| 1 | Ghi chú | 2 | Hiển thị lịch cập nhật và data freshness | none |
| 2 | NPS_SHOP | 16 | Theo dõi NPS shop, đạt/không đạt, chi tiết vi phạm | Tháng/ngày, miền, AM, cửa hàng, size, metric parameter |
| 3 | NPS_Nhân viên | 11 | Theo dõi NPS và phiếu hài lòng/vi phạm theo nhân viên | Năm/tháng, nhân viên, miền, AM, cửa hàng, size |
| 4 | Chi tiết NPS | 11 | Tra cứu chi tiết phiếu/ticket NPS | miền, nguồn, phân loại kết quả, tháng/ngày, RSM/AM/cửa hàng, phương thức, trạng thái NV |
| 5 | Chi tiết Vi Phạm | 17 | Phân tích ticket vi phạm theo trạng thái, phương thức, group lỗi | date, trạng thái NV, RSM/AM, miền, phương thức, size, cửa hàng |
| 6 | Chi tiết Phản Hồi | 12 | Theo dõi feedback ticket và trạng thái đánh giá | date, trạng thái, kết luận, tháng, nguồn, size, cửa hàng, miền |
| 7 | Thưởng_SHOP | 10 | Xếp hạng/thưởng shop theo hài lòng, vi phạm, size | miền, size, cửa hàng, tháng, AM |
| 8 | Thưởng Phạt_Nhân viên | 9 | Tổng hợp thưởng/phạt nhân viên và liên đới | cửa hàng, AM, miền, nhân viên, tháng |
| 9 | Kết quả khảo sát | 10 | Tổng quan tỷ lệ khảo sát theo kênh | date, AM, warning, cửa hàng, miền, tháng |
| 10 | Kết quả khảo sát_SStudent | 11 | Tổng quan tư vấn chính sách Học sinh - Sinh viên | miền, tháng KS, cửa hàng, date, AM, nguồn khảo sát |
| 11 | Chi tiết Nhân viên_SStudent | 10 | Tư vấn SStudent theo nhân viên và phiếu chi tiết | cửa hàng, tháng KS, date, miền, AM |
| 12 | Xếp hạng và Thưởng phạt_SStudent | 9 | Xếp hạng shop và phạt tư vấn nhân viên SStudent | AM, cửa hàng, miền, tháng |
| 13 | Kết quả khảo sát_Smember | 14 | Tổng quan tư vấn chính sách Smember | cửa hàng, tháng, date, AM, miền |
| 14 | Chi tiết Nhân viên_Smember | 10 | Tư vấn Smember theo nhân viên và phiếu chi tiết | AM, tháng, miền, date, cửa hàng |
| 15 | Xếp hạng và Thưởng phạt_Smember | 9 | Xếp hạng shop và phạt tư vấn nhân viên Smember | cửa hàng, AM, miền, tháng |

### 5.2 Visual Details By Page

**Ghi chú**

- Table `Báo cáo`, `Bắt đầu cập nhật lúc`, `Dữ liệu gần nhất ghi nhận lúc`.
- Textbox page title/notes.

**NPS_SHOP**

- Multi-row card: số lượng cửa hàng, NPS, Hài lòng, Bình thường, Không hài lòng, Nhắc nhở, Vi phạm, Tổng số phiếu.
- Donut chart: số cửa hàng đạt/không đạt.
- Pivot `NPS Shop`: Tháng, Miền, RSM, AM, Cửa hàng, Size shop và field parameter metrics như NPS, target, %target, tổng phiếu, hài lòng, vi phạm.
- Pivot `NPS Shop » Chi tiết Vi phạm`: Tháng, Group_Type, Type, Miền/RSM/AM/Cửa hàng/Size, NPS, % lỗi đúng, tổng hợp lỗi.
- Card: ngày cập nhật.

**NPS_Nhân viên**

- Cards: miền, số cửa hàng, số quản lý, số nhân viên.
- Bar charts: số phiếu Vi phạm/Lỗi phạt theo nhân viên; số phiếu Hài lòng/Khen thưởng theo nhân viên.
- Table `NPS Nhân viên`: mã/tên nhân viên, cửa hàng, AM, vị trí, NPS_NV, tổng khảo sát, hài lòng/bình thường/không hài lòng/nhắc nhở/vi phạm, lỗi phạt/khen thưởng và liên đới.

**Chi tiết NPS**

- Table `Chi tiết theo phiếu`: mã phiếu khảo sát, mã ticket, nguồn, ngày tạo/khảo sát, trạng thái, phân loại kết quả, cửa hàng, nội dung phản ánh, nhân viên/vị trí liên quan, AM/RSM, quản lý liên đới, nhãn, loại ghi nhận, phương thức, trạng thái làm việc.
- Text filters: mã phiếu khảo sát, mã ticket.

**Chi tiết Vi Phạm**

- Donut charts: vi phạm theo trạng thái làm việc, kết quả khảo sát có ticket, bình thường theo phương thức.
- Pivots: đánh giá Bình thường theo phương thức; top % vi phạm; vi phạm theo trạng thái làm việc.
- Parameter visual để chuyển chiều phân tích.

**Chi tiết Phản Hồi**

- Table `Chi tiết theo phiếu`: trạng thái, mã ticket, mã phiếu khảo sát, bộ phận liên quan, nguồn, ngày tạo, trạng thái ticket, kết luận, nhãn, thời hạn phản hồi, nội dung, nhân viên/bộ phận/vị trí phản hồi.
- Donut chart: % và số lượng trạng thái đánh giá.
- Text filters: mã phiếu khảo sát, mã ticket.

**Thưởng_SHOP**

- Scatter: `%Hài lòng / %Vi phạm - Size Shop`.
- Table `Danh sách cửa hàng đạt giải`: tháng, miền, AM, cửa hàng, size, NPS, % vi phạm, % hài lòng, thưởng cửa hàng.
- Donut/column charts: đánh giá % vi phạm theo cửa hàng và size shop.
- Table `Chi tiết xếp hạng cửa hàng`: tháng, miền, AM, cửa hàng, size, % vi phạm, % vi phạm toàn miền, % hài lòng, xếp hạng hài lòng.

**Thưởng Phạt_Nhân viên**

- Table `Thưởng phạt nhân viên`: mã/tên nhân viên, vị trí, cửa hàng, số phiếu khen thưởng/lỗi phạt, tổng tiền thưởng/phạt.
- Table `Thưởng phạt nhân viên liên đới`: thêm khen thưởng/lỗi phạt liên đới.
- Card ngày cập nhật.

**Kết quả khảo sát**

- Pivot `Tổng quan khảo sát`: AM, tổng % khảo sát, SMS/ZNS đã khảo sát, SMS/ZNS % khảo sát, HappyCall đã khảo sát, HappyCall % khảo sát, tổng phiếu bán, đã khảo sát/chưa khảo sát.
- Table `Chi tiết phiếu khảo sát`: nguồn, mã phiếu, trạng thái, ngày khảo sát gần nhất, đã khảo sát, cửa hàng, hóa đơn, ngày mua, phương thức, SĐT, thời gian khảo sát.
- Advanced slicer parameter.

**Kết quả khảo sát_SStudent**

- Pivot tổng quan tư vấn chính sách Học sinh - Sinh viên: miền/AM, có tư vấn, không tư vấn, tổng phiếu khảo sát, tỷ lệ có/không tư vấn, split SMS/HappyCall, tổng phiếu bán, tỷ lệ trên phiếu bán.
- Table chi tiết phiếu khảo sát SStudent: nguồn khảo sát, mã phiếu, trạng thái, ngày khảo sát, kết quả khảo sát, cửa hàng, hóa đơn, ngày mua, phương thức, SĐT, thời gian.

**Chi tiết Nhân viên_SStudent**

- Pivot tổng quan theo nhân viên: mã - tên nhân viên, có tư vấn, không tư vấn, tổng phiếu khảo sát, tỷ lệ có/không tư vấn.
- Table chi tiết theo nhân viên: nguồn khảo sát, mã phiếu, trạng thái, ngày tạo, kết quả khảo sát SStudent, cửa hàng, nhân viên, hóa đơn, ngày mua, phương thức, SĐT, thời gian khảo sát.

**Xếp hạng và Thưởng phạt_SStudent**

- Table `Chi tiết xếp hạng cửa hàng`: tháng, miền, AM, cửa hàng, size, tổng phiếu khảo sát, tổng phiếu có tư vấn, % có tư vấn, target %, đánh giá, xếp hạng, thưởng/phạt.
- Table `Phạt tư vấn Nhân viên`: AM, cửa hàng, mã/tên nhân viên, không tư vấn, phạt tư vấn_NV.

**Kết quả khảo sát_Smember**

- Table tổng quan tư vấn Smember: miền/cửa hàng, có tư vấn, không tư vấn, tổng phiếu tư vấn, tỷ lệ có/không tư vấn, split SMS/HappyCall/QC AI, số đơn hàng, tỷ lệ trên phiếu bán.
- Table chi tiết phiếu khảo sát Smember: nguồn, mã phiếu, trạng thái, ngày khảo sát, kết quả khảo sát, cửa hàng, hóa đơn, ngày mua, phương thức, SĐT, thời gian khảo sát.

**Chi tiết Nhân viên_Smember**

- Pivot tổng quan theo nhân viên: mã - tên nhân viên, có tư vấn, không tư vấn, tổng phiếu khảo sát, tỷ lệ có/không tư vấn.
- Table chi tiết theo nhân viên: nguồn, mã phiếu, trạng thái, ngày khảo sát, kết quả khảo sát, cửa hàng, nhân viên, hóa đơn, ngày mua, phương thức, SĐT, thời gian khảo sát.

**Xếp hạng và Thưởng phạt_Smember**

- Table `Chi tiết xếp hạng cửa hàng`: tháng, miền, AM, cửa hàng, size, tổng phiếu khảo sát, tổng phiếu có tư vấn, % có tư vấn, target %, đánh giá, xếp hạng, thưởng/phạt.
- Table `Phạt tư vấn Nhân viên`: AM, cửa hàng, mã/tên nhân viên, không tư vấn, phạt tư vấn_NV.

### 5.3 Filters + Parameters

**Field parameters in model:**

- `Parameter`: Miền, AM, Cửa hàng, Size shop.
- `Parameter_new`: Miền, RSM, AM, Cửa hàng, Size shop.
- `Parameter_Thời gian`: Ngày, Tuần, Tháng.
- `Parameter_Metrics_NPSShop`: SM/SUP, Size shop, NPS, %Target NPS, Target, Đánh giá, Tổng số phiếu, Hài lòng, Bình thường, Không hài lòng, Nhắc nhở, Vi phạm, %Vi phạm, Chi tiết Vi phạm.
- `Parameter_SMB`: số lượng phiếu có/không tư vấn theo SMS và HappyCall.

**Bookmarks phát hiện:** `Bookmark NPS`, `Bookmark Lỗi`.

**Custom visuals phát hiện:** `advanceCard`, custom bar chart, ChicletSlicer, Datepicker, htmlContent, massFilter, PowerSlicer, textFilter, TornadoChart.

## 6. Matrix / Pivot Notes

Report dùng nhiều `pivotTable`, nên measure phụ thuộc mạnh vào filter context và cấp hierarchy. Cần lưu ý:

- Pivot `NPS Shop` đổi metric bằng field parameter, nên cùng một matrix có thể hiển thị NPS, target, tổng phiếu hoặc chi tiết vi phạm.
- Các tỷ lệ như `NPS_Shop`, `%Target NPS`, `%Vi phạm_Shop`, `Tỷ lệ có tư vấn` thay đổi theo cấp Miền/RSM/AM/Cửa hàng/Size và theo date context.
- Rank/thưởng phạt dùng bảng derived theo tháng/shop; khi filter tháng hoặc shop thiếu context, kết quả có thể khác kỳ vọng.
- Các trang chi tiết SMember/SStudent có một số measure tương tự tên nhau nhưng khác fact table (`SMember` vs `SStudent`), cần tránh dùng nhầm trong visual mới.

## 7. Known Issues / Limitations

- **Owner/link chính thức chưa xác nhận:** PBIX có service IDs nên link ở trên là inferred; cần người có quyền workspace xác nhận URL final hoặc app link.
- **Data windows khác nhau:** NPS ticket lấy 7 tháng, TFEX ticket 5 tháng, feedback 1 tháng, attendance/sales/QC AI 2 tháng. So sánh chéo dài kỳ cần hiểu rõ mỗi fact đang bị rolling window khác nhau.
- **`FACT_SALES_TICKET` đang 0 row trong model loaded:** cần kiểm tra có phải do filter `MethodID = 58`, audit changes, hoặc kỳ dữ liệu hiện tại không có phát sinh.
- **Google Sheet published xlsx là dependency nhạy:** nếu sheet đổi header/sheet name/cấu trúc, refresh có thể lỗi hoặc sai mapping.
- **Có hard-code mã cửa hàng và exclusions:** ví dụ replace `CPS-HNO-DDA-384XD` -> `CPS-HNO-DDA-360XD`, `CPS-QNI-HL-126KL` -> `CPS-QNI-HGA-19THD`, exclude một số shop/B2B/online/PG. Cần ghi rationale trong tài liệu vận hành.
- **RLS phụ thuộc mapping user:** các role dùng `USERPRINCIPALNAME()` và lookup trong `DIM_Phân quyền_User`; missing/incorrect mail/path/title có thể làm user thấy sai phạm vi.
- **Auto local date tables đang tồn tại nhiều:** model có nhiều `LocalDateTable_*`, có thể tăng size/model noise nếu Auto date/time vẫn bật.
- **Measure `Phạt tư vấn_NV` có rule hard-code theo tháng `2025/07`:** cần owner nghiệp vụ xác nhận rule sau tháng này có còn đúng không.
- **QC AI grain có thể phức tạp:** query unnest passed/failed metrics và join theo phone/line/date; cần validate duplicate logic trước khi dùng làm nguồn phạt/thưởng chính thức.
- **Các trang dùng field parameter nhiều:** khi thêm visual mới, cần dùng đúng parameter table và đúng measure variant để tránh sai context.

## Appendix

Các file inspection được export để kiểm tra sâu hơn:

- `C:\Users\S16112\.codex\tmp\cs_kqs_inspection\model_metadata.json`
- `C:\Users\S16112\.codex\tmp\cs_kqs_inspection\pages_summary.csv`
- `C:\Users\S16112\.codex\tmp\cs_kqs_inspection\visuals_summary.csv`
- `C:\Users\S16112\.codex\tmp\cs_kqs_inspection\measures_inventory.csv`

