# `nha-thau-tax-audit` (Nha thau_tax_audit) — Sổ Tay Nghiệp Vụ Thuế Nhà Thầu Nước Ngoài (FCT)

Kho lưu trữ chuẩn hóa kiến thức kiểm tra, rà soát thuế nhà thầu nước ngoài (FCT), đối chiếu chéo giữa **Sổ sách kế toán** (`TK 331`, `1122`, `635`, `642`, `641`, `627`, `242`, `211`, `213`) với **Tờ khai thuế nhà thầu `01/NTNN`** qua các thời kỳ, đóng gói theo chuẩn **Antigravity Skill**.

---

## Cấu trúc thư mục

```text
.
├── README.md
├── .gitignore
└── skills/
    └── nha-thau-tax-audit/
        ├── SKILL.md
        └── references/
            ├── fct-legal-framework-and-rates.md
            └── fct-ledger-audit-risk-matrix.md
```

---

## Nội dung cốt lõi

### 1. Hệ thống Pháp luật & Mốc Thông tư (Từ trước 2005 đến nay)
- **Thông tư 05/2005/TT-BTC** (01/02/2005 – 31/12/2008): Chuẩn hóa 3 phương pháp nộp thuế (Khấu trừ, Trực tiếp, Hỗn hợp).
- **Thông tư 134/2008/TT-BTC & TT 197/2009/TT-BTC** (01/01/2009 – 26/05/2012): Đồng bộ Luật Thuế TNDN 2008.
- **Thông tư 60/2012/TT-BTC** (27/05/2012 – 30/09/2014): Cơ chế quản lý theo Luật QLT 78/2006, bóc tách hợp đồng EPC.
- **Thông tư 103/2014/TT-BTC** (01/10/2014 đến nay): Văn bản gốc quy định đối tượng chịu thuế, miễn thuế, tỷ lệ % GTGT & TNDN theo ngành nghề.
- **Thông tư 156/2013/TT-BTC** (đến hết 2021) & **Thông tư 80/2021/TT-BTC + Nghị định 126/2020/NĐ-CP** (từ 2022 đến nay): Chuyển giao mẫu biểu `01/NTNN` từ 13 cột sang 15 cột, cơ chế kê khai theo lần phát sinh thay thế quyết toán hợp đồng.

### 2. Quy trình 4 bước Đối chiếu Sổ Kế toán vs Tờ khai 01/NTNN
1. **Bước 1: Quét Sổ Kế toán:** Lọc các tài khoản nhạy cảm (`TK 331`, `1122`, `635`, `642`, `242`, `211`...) và từ khóa giao dịch FCT (`Google`, `Meta`, `AWS`, `SaaS`, `Royalty`, `License`, `Interest`, `Consulting`...).
2. **Bước 2: Chuẩn hóa Tờ khai 01/NTNN:** Khử trùng thông minh, phân loại tờ khai theo tháng (`M`) vs theo lần phát sinh (`D`), tách riêng Thuế GTGT (tiểu mục `1704`) và Thuế TNDN (tiểu mục `1056`).
3. **Bước 3: So khớp chéo (Cross-check):** Phân loại các giao dịch thành 4 nhóm:
   - *Nhóm A:* Khớp đúng, an toàn.
   - *Nhóm B:* Miễn thuế hợp pháp (Điều 2 TT 103/2014 hoặc có hồ sơ miễn theo DTA).
   - *Nhóm C:* **CẢNH BÁO ĐỎ - Bỏ sót nghĩa vụ thuế nhà thầu.**
   - *Nhóm D:* Áp sai thuế suất hoặc tính thuế trên giá Net chưa quy đổi Gross up.
4. **Bước 4: Xuất Báo cáo Rủi ro:** Chỉ rõ chênh lệch thuế truy thu ước tính, điều khoản vi phạm TT 103/2014 và mức phạt chậm nộp, phạt khai sai 20% theo NĐ 125/2020/NĐ-CP.

---

## Cách cài đặt vào Antigravity (Global Skill)
Sao chép thư mục `skills/nha-thau-tax-audit` vào:
- **Windows:** `%USERPROFILE%\.gemini\config\skills\nha-thau-tax-audit\`
- **macOS / Linux:** `~/.gemini/config/skills/nha-thau-tax-audit/`
