---
name: nha-thau-tax-audit
description: >-
  Sổ tay nghiệp vụ kiểm tra, rà soát thuế nhà thầu nước ngoài (FCT) và đối chiếu giữa
  Sổ kế toán (TK 331, 1122, 635, 642, 641, 627, 242, 211, 213) với Tờ khai thuế nhà thầu
  (01/NTNN qua các thời kỳ TT 156/2013 và TT 80/2021). Kích hoạt khi người dùng yêu cầu:
  kiểm tra thuế nhà thầu, đối chiếu sổ kế toán với tờ khai thuế nhà thầu, phát hiện nghiệp vụ
  phát sinh thuế nhà thầu bỏ sót chưa kê khai, hoặc cần tra cứu tỷ lệ % thuế nhà thầu và căn cứ pháp lý.
---

# Sổ Tay Nghiệp Vụ Nhà Thầu (Nha thau_tax_audit)

Kỹ năng chuyên sâu phục vụ công tác thanh tra - kiểm tra thuế, soát xét rủi ro thuế nhà thầu nước ngoài (FCT) và đối chiếu chéo giữa **Sổ sách kế toán** với **Tờ khai thuế nhà thầu `01/NTNN`**.

---

## 1. Quy Trình 4 Bước Rà Soát & Đối Chiếu Thuế Nhà Thầu

```
[Bước 1: Quét Sổ Kế Toán]   →   [Bước 2: Chuẩn Hóa Tờ Khai 01/NTNN]   →   [Bước 3: So Khớp & Nhận Diện Lệch]   →   [Bước 4: Xuất Báo Cáo Cảnh Báo]
(TK 331, 1122, 635, 642...)      (Khử trùng, bóc tách GTGT & TNDN)        (Phân loại Nhóm A/B/C/D)              (Bảng rủi ro & Điều khoản vi phạm)
```

### Bước 1: Quét và bóc tách dữ liệu Sổ Kế Toán
1. **Lọc các Tài khoản nhạy cảm:**
   - `TK 331`: Chi tiết các đối tượng công nợ là tổ chức/cá nhân nước ngoài hoặc có yếu tố nước ngoài.
   - `TK 1122`: Sổ tiền gửi ngân hàng chi ngoại tệ (USD, EUR, JPY, SGD, GBP...).
   - `TK 635`: Chi phí tài chính — đặc biệt là khoản lãi tiền vay nước ngoài (Foreign loan interest).
   - `TK 642`, `641`, `627`: Chi phí dịch vụ mua ngoài, phí phần mềm, SaaS, license, bản quyền, quảng cáo trực tuyến (Google, Meta, TikTok...), chi phí chuyên gia nước ngoài, phí thuê máy chủ/cloud (AWS, Azure, Cloudflare...).
   - `TK 242`: Chi phí trả trước phân bổ (phần mềm, quyền sử dụng nhãn hiệu/công nghệ dài hạn).
   - `TK 211`, `213`: Mua sắm máy móc thiết bị, tài sản cố định từ nước ngoài có kèm theo dịch vụ lắp đặt, chuyển giao công nghệ, chạy thử, bảo hành tại Việt Nam.
2. **Quét từ khóa nhận diện giao dịch FCT:**
   - Tên nhà cung cấp: `Google`, `Facebook`/`Meta`, `Tiktok`, `Microsoft`, `Amazon`/`AWS`, `Zoom`, `Canva`, `OpenAI`, `LinkedIn`, `Atlassian`, `Slack`, `Salesforce`, `Oracle`, `SAP`...
   - Diễn giải: `Bản quyền`, `Royalty`, `License`, `Interest`, `Lãi vay`, `Chuyên gia`, `Expert`, `Consulting`, `Tư vấn`, `Software`, `Phần mềm`, `Server`, `Cloud`, `Hosting`, `Cước quốc tế`, `Hoa hồng`, `Commission`, `Bảo hành`, `Lắp đặt`, `Incoterms DDP/DAP/DPU`.
3. Tra cứu chi tiết dấu hiệu tại: [fct-ledger-audit-risk-matrix.md](./references/fct-ledger-audit-risk-matrix.md).

### Bước 2: Chuẩn hóa dữ liệu Tờ khai thuế NTNN (`01/NTNN`)
1. **Bảo toàn cấu trúc cột theo từng Thông tư:**
   - **Giai đoạn trước 2022 (TT 156/2013):** Mẫu `01/NTNN` gồm 13 cột.
   - **Giai đoạn từ 2022 đến nay (TT 80/2021):** Mẫu `01/NTNN` gồm 15 cột (có cột `1a: MST NTNN` và `1b: Mã hợp đồng`).
2. **Khử trùng thông minh và bóc tách sắc thuế:**
   - Với tờ khai theo tháng (`kieuKy = M`): Chỉ lấy bản bổ sung mới nhất thay thế bản chính thức.
   - Với tờ khai theo lần phát sinh (`kieuKy = D`): Giữ nguyên và cộng dồn các lần phát sinh thanh toán độc lập trong cùng ngày.
   - Bóc tách độc lập: **Thuế GTGT nhà thầu (Tiểu mục 1704)** và **Thuế TNDN nhà thầu (Tiểu mục 1056)**.

### Bước 3: So khớp chéo (Cross-check) & Phân loại rủi ro
So sánh từng khoản chi/thanh toán trên Sổ Kế toán với Tờ khai `01/NTNN` theo bộ khóa: `[Tên đối tác + Số hợp đồng/Hóa đơn + Ngày thanh toán + Số tiền]`. Phân loại kết quả thành 4 nhóm:
* **Nhóm A (An toàn - Đã kê khai đủ):** Giao dịch trên sổ có tờ khai `01/NTNN` tương ứng, áp đúng tỷ lệ % thuế.
* **Nhóm B (Miễn thuế hợp pháp):**
  - Hàng hóa giao tại cửa khẩu nước ngoài (Incoterms E, F, C: EXW, FOB, CIF, CFR...) không kèm dịch vụ tại VN (Khoản 1 Điều 2 TT 103/2014).
  - Dịch vụ thực hiện và tiêu dùng hoàn toàn ngoài VN (Khoản 2 Điều 2 TT 103/2014).
  - Có hồ sơ thông báo miễn giảm theo Hiệp định tránh đánh thuế hai lần (DTA) hợp lệ gửi cơ quan thuế (Cột 11 tờ khai).
* **Nhóm C (CẢNH BÁO ĐỎ - BỎ SÓT NGHĨA VỤ THUẾ):**
  - Có ghi nhận chi phí/công nợ/tiền chuyển ra nước ngoài trên sổ nhưng **hoàn toàn không có tờ khai `01/NTNN`** và không thuộc diện miễn trừ tại Điều 2 TT 103/2014.
  - Các nhà cung cấp nước ngoài (Google, Meta...) nếu chưa đăng ký nộp thuế qua Cổng NCCNN và bên VN không khấu trừ nộp thay.
* **Nhóm D (Kê khai sai thuế suất / sai phương pháp):**
  - Kê khai thiếu một trong hai sắc thuế (VD: dịch vụ phần mềm không chịu GTGT nhưng chịu 10% TNDN bản quyền mà bỏ quên TNDN).
  - Áp sai tỷ lệ: Dịch vụ kỹ thuật chịu 5% GTGT + 5% TNDN nhưng lại áp 1% TNDN thương mại.
  - Hợp đồng thỏa thuận giá NET (bên VN chịu thuế) nhưng doanh nghiệp tính thuế trên giá Net thay vì quy đổi ra giá Gross theo Điều 12, Điều 13 TT 103/2014.

### Bước 4: Lập Bảng Cảnh Báo Rủi Ro & Chế Tài Vi Phạm
Xuất bảng tổng hợp cảnh báo chi tiết theo form chuẩn:
1. `Ngày chứng từ` | `Số hiệu CT` | `TK Nợ/Có` | `Đối tượng đối tác` | `Diễn giải trên sổ`
2. `Số tiền thanh toán (Nguyên tệ / VND)`
3. `Hợp đồng Net hay Gross`
4. `Tỷ lệ % thuế chuẩn quy định`: % GTGT và % TNDN
5. `Số thuế nghi vấn bỏ sót (Truy thu ước tính)`: Tách riêng GTGT và TNDN
6. `Căn cứ pháp lý vi phạm`: Điều, Khoản cụ thể tại Thông tư 103/2014/TT-BTC
7. `Chế tài cảnh báo`:
   - Phạt khai sai 20% trên số thuế khai thiếu (Điều 16 Nghị định 125/2020/NĐ-CP).
   - Tiền chậm nộp tính ở mức **0,03%/ngày** trên số tiền thuế chậm nộp (Điều 59 Luật Quản lý thuế số 38/2019/QH14).
   - Rủi ro bị loại toàn bộ chi phí hợp lý khi tính thuế TNDN của bên Việt Nam nếu không có chứng từ khấu trừ/nộp thuế nhà thầu theo quy định.

---

## 2. Tài Liệu Tham Chiếu Nghiệp Vụ
- [fct-legal-framework-and-rates.md](./references/fct-legal-framework-and-rates.md): Hệ thống văn bản pháp luật, bảng tỷ lệ % thuế GTGT & TNDN theo ngành nghề, công thức quy đổi Net sang Gross.
- [fct-ledger-audit-risk-matrix.md](./references/fct-ledger-audit-risk-matrix.md): Ma trận nhận diện rủi ro theo tài khoản kế toán và từ khóa nhạy cảm.
