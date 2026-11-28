# Ma Trận Nhận Diện Rủi Ro Thuế Nhà Thầu Trên Sổ Kế Toán

Bảng tra cứu các cặp tài khoản kế toán, từ khóa nhạy cảm và hành vi trốn thuế/bỏ sót thuế nhà thầu thường gặp khi đối chiếu Sổ Kế toán với Tờ khai `01/NTNN`:

---

## 1. Ma Trận Đối Chiếu Theo Tài Khoản Kế Toán

| Tài khoản kế toán | Nghiệp vụ thường gặp | Từ khóa nhận diện | Tỷ lệ FCT chuẩn | Dấu hiệu bỏ sót thường gặp (Audit Flags) |
| :--- | :--- | :--- | :---: | :--- |
| **TK 635 / 3388 / 331** | Chi phí lãi tiền vay trả cho tổ chức/cá nhân nước ngoài. | `Foreign Loan`, `Interest`, `Lãi vay`, `Shareholder Loan` | **GTGT: KCT**<br>**TNDN: 5%** | Hạch toán chi phí lãi vay hàng tháng/quý nhưng khi chuyển tiền trả lãi qua ngân hàng không khấu trừ 5% TNDN; hoặc công ty mẹ nước ngoài cho vay không tính lãi (rủi ro ấn định thuế theo Điều 50 Luật QLT 38). |
| **TK 642 / 641 / 242** | Chi phí bản quyền, license phần mềm, phí sử dụng thương hiệu. | `Royalty`, `License`, `Software license`, `Trademark fee`, `Franchise` | **GTGT: KCT**<br>**TNDN: 10%** | Doanh nghiệp lầm tưởng phần mềm được miễn thuế GTGT nên không phải nộp bất kỳ loại thuế nào, bỏ quên **10% thuế TNDN bản quyền**. |
| **TK 641 / 642 / 1122** | Chi phí quảng cáo trực tuyến xuyên biên giới. | `Google Ads`, `Facebook Ads`, `Meta`, `TikTok Ads`, `YouTube`, `LinkedIn` | **GTGT: 5%**<br>**TNDN: 5%** | Nhân viên quẹt thẻ tín dụng cá nhân (Visa/Mastercard) thanh toán tiền quảng cáo, công ty thanh toán lại cho nhân viên mà không khấu trừ nộp thay thuế nhà thầu, hoặc hóa đơn chưa có thông tin thuế nhà thầu hợp lệ. |
| **TK 642 / 627 / 242** | Thuê hạ tầng Cloud, lưu trữ dữ liệu, SaaS. | `AWS`, `Amazon Web Services`, `Microsoft Azure`, `Cloudflare`, `Zoom`, `Canva`, `ChatGPT` | **GTGT: 5%**<br>**TNDN: 5%** | Dịch vụ công nghệ thông tin/thuê server nước ngoài thuộc diện dịch vụ chịu thuế FCT 5% GTGT + 5% TNDN nhưng doanh nghiệp thanh toán online không kê khai. |
| **TK 642 / 627 / 331** | Thuê chuyên gia tư vấn, dịch vụ kỹ thuật nước ngoài. | `Consulting`, `Expert fee`, `Technical support`, `Management fee`, `Dịch vụ chuyên gia` | **GTGT: 5%**<br>**TNDN: 5%** | Hợp đồng dịch vụ quản lý (Management services) với công ty mẹ/tập đoàn nước ngoài; chuyên gia sang Việt Nam làm việc nhưng không kê khai FCT hoặc kê khai thiếu số ngày lưu trú. |
| **TK 211 / 213 / 331** | Mua máy móc, dây chuyền thiết bị có kèm dịch vụ. | `Installation`, `Commissioning`, `Training`, `Warranty`, `Lắp đặt`, `Chạy thử`, `EPC` | **Máy móc: 1% TNDN**<br>**Dịch vụ: 5% GTGT + 5% TNDN** | Hợp đồng trọn gói (Lump sum) không bóc tách riêng giá trị máy móc và dịch vụ lắp đặt/bảo hành; dẫn đến cơ quan thuế ấn định toàn bộ hợp đồng chịu thuế suất dịch vụ (5% GTGT + 5% TNDN) thay vì chỉ phần dịch vụ. |
| **TK 156 / 331** | Nhập khẩu hàng hóa theo điều kiện Incoterms nhóm D. | `DDP`, `DAP`, `DPU`, `Delivered at Place`, `Giao tại kho bên mua` | **TNDN: 1%** (Thương mại) | Hợp đồng giao hàng nhóm D (người bán chịu rủi ro vào tận nội địa Việt Nam) thuộc đối tượng chịu thuế TNDN nhà thầu 1% theo Khoản 2 Điều 1 TT 103/2014 nhưng doanh nghiệp chỉ nộp thuế khâu hải quan mà quên nộp FCT. |
| **TK 641 / 331** | Hoa hồng môi giới, cước vận tải quốc tế. | `Brokerage fee`, `Commission`, `Sea freight`, `Air freight` | **Vận tải: 3% GTGT + 2% TNDN**<br>**Môi giới: 5% GTGT + 5% TNDN** | Cước vận tải chặng từ Việt Nam đi quốc tế chịu thuế FCT nhưng không kê khai; hoặc hoa hồng trả cho đại lý nước ngoài bán hàng tại Việt Nam. |

---

## 2. Bốn Tình Huống Sai Phạm Điển Hình Khi Thanh Tra Thuế Nhà Thầu

### Tình huống 1: Lỗi thỏa thuận Hợp đồng NET nhưng tính thuế trên giá NET
* **Mô tả:** Doanh nghiệp ký hợp đồng với nhà thầu nước ngoài thỏa thuận thanh toán Net 100.000 USD (bên VN chịu mọi loại thuế). Kế toán lấy thẳng 100.000 USD nhân với tỷ lệ thuế 5% GTGT và 5% TNDN.
* **Sai phạm:** Vi phạm Điều 12 và Điều 13 TT 103/2014. Doanh nghiệp bắt buộc phải quy đổi (Gross up) theo công thức:
  $$\text{Doanh thu tính TNDN} = \frac{100.000}{1 - 5\%} = 105.263,16 \text{ USD}$$
  $$\text{Doanh thu tính GTGT} = \frac{105.263,16}{1 - 5\%} = 110.803,32 \text{ USD}$$
* **Hậu quả:** Thiếu số thuế phải nộp, bị truy thu thuế và phạt 20% trên số thuế thiếu + tiền chậm nộp 0,03%/ngày.

### Tình huống 2: Tự động miễn thuế theo Hiệp định DTA mà không nộp hồ sơ
* **Mô tả:** Nhà thầu thuộc quốc gia đã ký Hiệp định tránh đánh thuế hai lần với Việt Nam (như Singapore, Nhật Bản, Hàn Quốc...). Doanh nghiệp không khấu trừ thuế TNDN vì cho rằng nhà thầu không có Cơ sở thường trú tại Việt Nam.
* **Sai phạm:** Hiệp định DTA không được áp dụng tự động. Theo quy định tại Thông tư 80/2021/TT-BTC (trước đây là TT 205/2013 và TT 156/2013), **nhà thầu/bên VN bắt buộc phải gửi Hồ sơ thông báo miễn giảm theo Hiệp định** (kèm Giấy chứng nhận cư trú - Tax Residency Certificate được hợp pháp hóa lãnh sự) trước thời hạn thanh toán/kết thúc hợp đồng.
* **Hậu quả:** Cơ quan thuế bác bỏ quyền miễn thuế, truy thu 100% số thuế TNDN và tính tiền chậm nộp.

### Tình huống 3: Hợp đồng mua bản quyền/phần mềm không kê khai thuế TNDN
* **Mô tả:** Mua bản quyền phần mềm nước ngoài (License / SaaS). Vì phần mềm không chịu thuế GTGT nên kế toán không nộp bất kỳ tờ khai nào.
* **Sai phạm:** Theo Điểm a Khoản 2 Điều 13 TT 103/2014, khoản tiền chi trả cho quyền sở hữu trí tuệ, bản quyền phần mềm chịu thuế TNDN nhà thầu với tỷ lệ **10%**.
* **Hậu quả:** Bị truy thu 10% trên toàn bộ số tiền bản quyền thanh toán qua các năm.

### Tình huống 4: Chi trả qua thẻ tín dụng cá nhân cho Google, Meta, SaaS
* **Mô tả:** Công ty để nhân viên thanh toán tiền quảng cáo Google Ads / Facebook Ads hoặc mua tài khoản Zoom / Canva / ChatGPT bằng thẻ cá nhân, sau đó công ty hoàn ứng qua bảng kê chi tiền.
* **Sai phạm:**
  1. Không có hóa đơn hợp lệ theo quy định Nghị định 123/2020/NĐ-CP.
  2. Bỏ sót nghĩa vụ khấu trừ thuế nhà thầu (5% GTGT + 5% TNDN).
  3. Bị loại toàn bộ chi phí được trừ khi tính thuế TNDN và truy thu thuế nhà thầu tương ứng.
