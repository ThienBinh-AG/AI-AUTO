# Demo trình Thiên Bình — "Thiên Bình — Quản lý dự án"

Bản demo bấm thử được (29/11/2026), BOSS dặn làm trước khi nhân bản ALADS.
Không có máy chủ, không lưu dữ liệu: tải lại trang là về dữ liệu mẫu ban đầu.

**Mở:** bấm đúp `index.html` (cần mạng để tải phông Montserrat, không mạng vẫn chạy).
Đăng nhập: bấm "Gửi mã đăng nhập", gõ 6 số bất kỳ.

| Trang | Trình diễn điều gì |
|---|---|
| Tổng quan | Lãnh đạo xem cả 3 đơn vị + nhà máy, việc trễ, chờ duyệt, tóm tắt AI, hoạt động các đơn vị; lọc theo đơn vị |
| Dự án | 8 công trình mẫu, lọc theo 10 giai đoạn; chi tiết: thanh 10 giai đoạn, việc AI sinh từ quy trình thật (.mmap), nút chuyển giai đoạn, hồ sơ, nhật ký ảnh, tài chính, trao đổi |
| Việc & nhóm | Bảng Kanban, giao việc (AI gợi ý người) |
| Hàng chờ duyệt | Duyệt nhiều cấp các khoản tiền — Duyệt / Trả lại |
| Biểu mẫu | 153 biểu mẫu thật theo 10 bộ phận (.xlsx), tìm kiếm, biểu mẫu AI điền sẵn có logo, Xuất PDF. Trong mỗi biểu mẫu (thêm 29/11): **Chỉnh sửa** (sửa ô, thêm/xoá dòng, lưu thành bản 2, 3…), **Nhân bản** (cùng dự án hoặc sang dự án khác, giữ nội dung hoặc để AI điền lại), **AI quét chứng từ** (chụp/tải ảnh → xếp vào ô, ô chưa chắc tô cam, cảnh báo khi lệch dự án/loại chứng từ — demo trả kết quả mẫu), **AI hoàn thành** (điền ô trống, soạn điều khoản thanh toán theo giá trị HĐ) |
| Công trường | Giao diện điện thoại cho chỉ huy trưởng: chấm công, báo cáo bằng giọng nói → nhật ký |
| Trợ lý AI | 4 câu hỏi mẫu (trả lời soạn sẵn) |
| Cài đặt | Ngưỡng duyệt tiền (số ví dụ, Thiên Bình tự đặt), quyền của AI |

- **Dữ liệu thật:** quy trình 10 giai đoạn, danh mục biểu mẫu, ảnh công trình (từ hồ sơ năng lực), tên 4 lãnh đạo, địa chỉ, MST.
- **Dữ liệu minh hoạ:** tên dự án đang chạy, số tiền, tiến độ, nhân viên khác, câu trả lời AI.
- `du-lieu.js` sinh từ tài liệu gốc, không sửa tay.
- Logo vẽ lại tạm bằng SVG; chờ Thiên Bình gửi tệp vector gốc.

## Biểu mẫu v3 (29/11/2026 — sau góp ý BOSS)

- 13 mẫu riêng có tính toán: Bảng báo giá (R×C, m², đơn giá, thành tiền, VAT tách 10% hàng / 8% lắp đặt, bằng chữ, điều kiện thương mại), Bảng khối lượng, Hợp đồng thi công, Bảng thông tin công trình, Bản vẽ (ký hiệu đúng kiểu mở), Lệnh sản xuất, Biên bản (bàn giao mặt bằng, nghiệm thu vật liệu, chung), Phiếu nhập/xuất kho Mẫu 01/02-VT, Nhật ký thi công, Đề nghị tạm ứng (chủ đầu tư / nhân công nội bộ), Công văn đề nghị thanh toán, Phiếu đề nghị mua.
- Các biểu mẫu còn lại dùng khung chuẩn theo loại văn bản (bảng, quyết định, quy chế, công văn, chứng chỉ, hợp đồng, phiếu/đơn) — có nhãn "chờ mẫu thật".
- Căn cứ pháp lý (tra 29/11/2026, cần pháp chế Thiên Bình xác nhận): Luật Xây dựng 135/2025/QH15; NĐ 210/2026/NĐ-CP (hợp đồng XD, thay NĐ 37/2015); NĐ 207/2026/NĐ-CP + TT 32/2026/TT-BXD (chất lượng, thay NĐ 06/2021); TT 99/2025/TT-BTC (phiếu kho); NQ 204/2025/QH15 + NĐ 174/2025/NĐ-CP (VAT 8% dịch vụ đến 31/12/2026; cửa nhôm kính là hàng hoá — đa số nguồn xếp 10%).
- Giá trị hợp đồng mọi màn tính từ báo giá (`gtDung`) — đã so chéo 8/8 công trình: báo giá = hợp đồng = tạm ứng = công văn = hàng chờ duyệt.
- Đơn giá là số ví dụ theo mặt bằng thị trường, không phải giá Thiên Bình.

## Nhân sự (29/11/2026 — BOSS hỏi khai báo nhân sự, chấm công, KPI)

- Mục **Nhân sự** (menu): 4 thẻ số (đã chấm công, hồ sơ thiếu/sắp hết hạn, vượt trần làm thêm, KPI loại A) + 4 tab:
  - **Hồ sơ nhân sự**: 33 người theo 4 đơn vị × 10 bộ phận (4 lãnh đạo thật, còn lại minh hoạ), loại HĐ, công trình đang làm, tình trạng giấy tờ (CCCD, giấy khám, chứng chỉ an toàn / làm việc trên cao). Nút **Khai báo nhân sự** → AI tạo tài khoản, gán vùng chấm công GPS, bộ KPI theo bộ phận.
  - **Chấm công**: nguồn theo nơi làm (công trường GPS + ảnh, nhà máy máy khuôn mặt, văn phòng ứng dụng); ca bất thường cần duyệt; bảng công tháng 11 (X ½ P Ô KL CN, số giờ làm thêm), bấm ô để sửa, chốt công gửi kế toán; quy đổi ×1,5 / ×2; AI cảnh báo vượt trần 40 giờ/tháng.
  - **KPI**: bộ chỉ tiêu theo bộ phận (thi công, kinh doanh, kỹ thuật, sản xuất, QC, vật tư, kế toán), số thực tế lấy từ dữ liệu hệ thống (cột nguồn), điểm theo trọng số, xếp loại, AI nhận xét từng người.
  - **Sơ đồ tổ chức**: Giám đốc → 4 đơn vị → bộ phận (bấm để lọc).
- Căn cứ: BLLĐ 45/2019/QH14 + NĐ 145/2020/NĐ-CP (làm thêm ≤ 40 giờ/tháng, ≤ 200 giờ/năm; lương làm thêm ≥ 150/200/300%; làm đêm +30%).
- **Chính sách nội bộ là số ví dụ, Thiên Bình tự đặt**: công chuẩn (đang lấy mọi ngày trừ Chủ nhật = 25), trọng số KPI, ngưỡng xếp loại A ≥ 90 / B ≥ 75 / C ≥ 60.
- Đã sửa menu bị cắt ở màn 1000–1300px: ≤ 1320px chuyển sang nút Menu.

## Bảng lương (29/11/2026 — BOSS: "thêm phần tính lương từ bảng công")

- Tab **Bảng lương** trong Nhân sự: tính thẳng từ bảng công (sửa công → lương tự đổi). Cột: lương HĐ, công hưởng lương (đi làm + phép), lương thời gian, làm thêm (×150% / ×200%), phụ cấp (theo tỷ lệ công), thưởng KPI, tổng thu nhập, BH NLĐ 10,5%, thuế TNCN, tạm ứng, thực lĩnh; dòng cộng + 4 thẻ (gross, thực lĩnh, BH + KPCĐ DN đóng, tổng chi phí lương DN).
- Bấm từng người → **phiếu lương** (diễn giải từng dòng, bằng chữ, in PDF, gửi riêng cho người nhận).
- **Gửi duyệt chi lương**: chặn khi bảng công chưa chốt; đã chốt → vào Hàng chờ duyệt (kế toán trưởng ✓ → GĐ).
- Căn cứ: thuế TNCN Luật 109/2025/QH15 (5 bậc, giảm trừ 15,5 tr / 6,2 tr); BH NLĐ 10,5% / DN 21,5% + KPCĐ 2%, trần 20 × lương cơ sở 2.530.000; tối thiểu vùng I 5.310.000 (NĐ 293/2025). Thuế tiền làm thêm: mặc định chỉ miễn phần cao hơn; ô chọn "miễn toàn bộ (NĐ 253/2026)" để kế toán xác nhận — nguồn còn vênh.
- Đã kiểm tay: Tưởng Công Kết thực lĩnh 45.815.000; Trịnh Văn Sơn 23.324.375 (55 giờ làm thêm, miễn 2.475.000).
- Ví dụ — Thiên Bình tự đặt: mức lương, phụ cấp, thưởng KPI A 10% / B 5%, thử việc chưa đóng BH, ngày chi lương 05.

## Công nợ khách hàng (29/11/2026 — BOSS: "thêm phần quản lý công nợ khách hàng")

- Menu **Công nợ**: 11 khách (7 hợp đồng dự án — số tiền lấy đúng từ giá trị HĐ × tỷ lệ đợt thanh toán; 4 đại lý phân phối DINOSTAR/keo/phụ kiện/cửa ABS — minh hoạ).
- 4 thẻ: tổng phải thu, quá hạn (%), đến hạn 14 ngày tới, đã thu tháng 11; **phân tích tuổi nợ** (chưa đến hạn / 1–30 / 31–60 / 61–90 / 91–180 / >180); khung AI ưu tiên thu nợ + dự báo thu 4 tuần (đề xuất, không tự chặn đơn).
- 3 tab: theo khách hàng (rủi ro, hạn mức), theo hoá đơn/đợt, dự phòng nợ khó đòi (TT 48/2019 sửa đổi TT 24/2022: 30/50/70/100%).
- Sổ chi tiết công nợ từng khách (phát sinh – đã thu – số dư luỹ kế, lãi chậm trả tạm tính, lịch sử nhắc nợ); **AI soạn thư nhắc nợ** theo số lần nhắc (lần 3 giọng cứng rắn) → gửi kế toán trưởng duyệt; **ghi nhận thu tiền** phân bổ khoản cũ trước (FIFO); **biên bản đối chiếu công nợ** (đầu kỳ, tăng, giảm, cuối kỳ, bằng chữ); gửi đối chiếu cuối năm hàng loạt.
- Đồng bộ chéo: tab Tài chính của dự án, thẻ "Công nợ phải thu" ở Tổng quan, câu hỏi trợ lý AI "Khách nào đang nợ quá hạn?" đều đọc chung dữ liệu công nợ.
- Căn cứ: hoá đơn xây lắp lập khi nghiệm thu bàn giao (NĐ 70/2025 — kiểm NĐ 254/2026 từ 01/7/2026); lãi chậm trả theo HĐ, không thoả thuận thì 10%/năm (BLDS 2015 Đ.357, 468) — pháp chế xác nhận.
- Ví dụ — Thiên Bình tự đặt: hạn mức tín dụng, kỳ hạn 30/45 ngày, ngưỡng rủi ro (quá hạn > 60 ngày hoặc vượt hạn mức = cao).
- Menu: "Cài đặt" chuyển thành nút bánh răng, rút gọn "Việc", "Chờ duyệt" để menu không bị cắt ở 1366–1440px.

## Công nợ nhà cung cấp (30/11/2026 — BOSS: "thêm phần quản lý công nợ nhà cung cấp")

- Trang Công nợ có nút chuyển **Phải thu khách hàng / Phải trả nhà cung cấp** (không thêm mục menu).
- 7 NCC minh hoạ (nhôm DINOSTAR, kính, phụ kiện Kinlong, keo, đội khoán nhân công, thuê gondola/cẩu, vận tải) — tên NCC là minh hoạ, không gắn công ty thật.
- 4 thẻ: tổng phải trả 1.386.850.000; quá hạn 413.600.000; đến hạn 14 ngày; hoá đơn chưa khớp 3 bên. Tuổi nợ phải trả. AI đề xuất lịch trả (chiết khấu trả sớm 1% = 2.860.000, ưu tiên NCC có rủi ro ngừng cấp hàng, tạm giữ 8,8 tr kính lệch 8 m², cảnh báo hoá đơn ≥ 5 tr trả tiền mặt không được khấu trừ VAT).
- 3 tab: theo NCC; hoá đơn đầu vào · **khớp 3 bên** (đơn đặt hàng – phiếu nhập/biên bản giao nhận – hoá đơn); **dòng tiền 4 tuần** (thu dự kiến từ công nợ khách + chi NCC + lương 05/12 + bảo hiểm, số dư đầu 1,2 tỷ là ví dụ).
- Sổ chi tiết phải trả (tạm ứng hiện "trả trước"), biên bản đối chiếu công nợ NCC (kèm ghi chú lệch), **đề nghị thanh toán NCC**: AI chọn sẵn hoá đơn khớp 3 bên, đến hạn ≤ 7 ngày; khoá hoá đơn lệch / thiếu chứng từ / **đội khoán đang có đề nghị tạm ứng chờ duyệt (chống trả trùng)** → Hàng chờ duyệt → Giám đốc duyệt mới ghi đã trả.
- Duyệt khoản tạm ứng đội khoán 185 tr ở Hàng chờ duyệt → tự ghi vào sổ phải trả của đội (còn 12 tr).
- Trợ lý AI: "Tuần tới phải trả nhà cung cấp bao nhiêu?" (tính lại mỗi lần hỏi).
- Căn cứ: hoá đơn ≥ 5 tr phải thanh toán không dùng tiền mặt để khấu trừ VAT (Luật Thuế GTGT 2024, NĐ 181/2025, từ 01/7/2025).

## Kho vật tư (30/11/2026 — BOSS: "thêm phần quản lý kho vật tư")

- Menu **Kho**, chuyển giữa Kho nhà máy (Hà Nội) và Kho CN Thái Bình (phân phối). 15 mã (nhôm thanh, kính, keo/vật tư phụ, phụ kiện, thành phẩm).
- Tồn kho có **giữ cho lệnh sản xuất → khả dụng**, đang về, giá bình quân, giá trị; cảnh báo: thiếu cho LSX, dưới tồn tối thiểu, chậm luân chuyển > 90 ngày, phiếu nhập lệch hoá đơn; đã đặt mua thì chỉ ghi "đang về".
- **Thẻ kho Mẫu S12-DN (TT 99/2025)** từng mã, giá xuất bình quân gia quyền liên hoàn. Phát sinh nối đúng chứng từ màn khác: PX-1128 (Lê Quý Đôn), PN-1109 (kính lệch 8 m²), PN-1122 (HĐ nhôm 0001402), PN-1102 (keo trả tiền mặt), thành phẩm lô 1 Đồ Sơn 46 bộ.
- **Định mức – hao hụt** theo LSX (Đồ Sơn vượt 10,3% → AI cảnh báo) + **AI tối ưu cắt** thật (First-Fit Decreasing, thanh 6.000 mm, mạch 5 mm): 46 cửa sổ S1 → 54 thanh, 24 đoạn tận dụng, phế liệu 5,42%, sơ đồ cắt.
- **Kiểm kê** (sửa số đếm thực tế → chênh lệch theo giá BQ) → lập biên bản.
- AI: đề nghị mua các mã thiếu → Hàng chờ duyệt → duyệt thì cập nhật "đang về"; duyệt đề nghị kính Low-E 312 m² cũng cập nhật kho; nhắc thu hồi vật tư thừa Quốc Oai (đã nghiệm thu) → giao việc chỉ huy trưởng; trợ lý AI "Vật tư nào sắp phải đặt thêm?" đọc tồn thật.
- Kiểm tay: ND55-K tồn 186 cây, giá BQ 410.954, giá trị 76.437.490.
- Ví dụ — Thiên Bình tự đặt: tồn tối thiểu, định mức hao hụt 3%, đoạn tận dụng ≥ 800 mm, chiều dài thanh (kiểm catalogue NCC).

## Sản xuất & QC (30/11/2026 — BOSS: "thêm phần quản lý sản xuất và QC")

- Menu **Sản xuất**: 7 lệnh sản xuất gắn công trình/đại lý, 7 công đoạn (cắt — máy cắt hai đầu; phay — máy phay lỗ khoá 2 chiều; ép góc — máy ép góc; lắp phụ kiện; lắp kính, gioăng; QC & tem; nhập kho) — máy lấy theo hồ sơ năng lực Thiên Bình.
- Lệnh **bị chặn** có lý do và tự mở khi gỡ: chờ kính Low-E (duyệt mua → "đã đặt, chờ hàng về"), chờ bản vẽ góc vát, chờ duyệt báo giá phát sinh, chờ khách tạm ứng (ghi nhận thu ở Công nợ → hết chặn).
- Báo cáo sản lượng theo công đoạn (không vượt số đã qua công đoạn trước); nhập kho → tự tạo phiếu nhập thành phẩm trong Kho. Tab công đoạn & công suất (tải máy tuần; công suất là ví dụ).
- **QC**: tiêu chí theo TCVN 9366-2:2012 (±2 mm kích thước; hiệu số chéo ≤ 2 / ≤ 4 mm — đối chiếu Bảng 1 bản chính thức) + TCVN 7455:2013 kính + chỉ tiêu nội bộ ví dụ (vênh ≤ 2 mm, ép góc). Phiếu đo 6 mẫu — nhập số đo tự chấm Đạt/Không; mẫu trượt → **lập NCR** tự giao tổ ép góc/lắp ráp; còn mẫu trượt thì **không cho dán tem**; QC kiểm lại đạt → in tem (mã truy xuất).
- NCR theo nguồn: sản xuất, kho–vận chuyển, lắp đặt tại công trình (NCR-1124 Lê Quý Đôn khớp KPI chỉ huy trưởng Trịnh Văn Sơn).
- Trợ lý AI: "Lệnh sản xuất nào đang bị chặn?".
- Menu: Trợ lý AI thành nút ✦, giãn menu hẹp lại; thêm **tự kiểm menu** — không vừa (phông thay thế khi mất mạng, màn hẹp) thì tự chuyển sang nút Menu.

## Thi công lắp dựng công trường (30/11/2026 — BOSS: "thêm phần quản lý thi công lắp dựng công trường")

- Menu **Công trường** thay bằng màn **Thi công lắp dựng**: 5 công trình (Lê Quý Đôn chi tiết đầy đủ; các công trình khác lấy hạng mục từ báo giá).
- **Tiến độ theo tầng**: mỗi hạng mục × tầng (đã lắp / kế hoạch) + trạng thái mặt bằng từng tầng (tầng 4 sai lệch ô chờ — khớp biên bản bàn giao mặt bằng). Đủ khối lượng một tầng → tự lập phiếu yêu cầu nghiệm thu.
- **Báo cáo ngày** của chỉ huy trưởng → dòng nhật ký (Phụ lục II NĐ 207/2026); chặn ghi khi mặt bằng chưa giao; chặn lắp vượt số thành phẩm có tại công trình (theo PX-1128).
- **Nhật ký & nhân lực**: nhật ký, nhân sự gán công trình + chấm công GPS (khớp mục Nhân sự), dự báo thời tiết (minh hoạ), giao diện điện thoại chỉ huy trưởng.
- **Vật tư công trường**: nhận theo PX-1128 – đã dùng – hư hỏng – còn lại; kính vỡ 4,32 m² → biên bản hiện trường + đề nghị đặt bù (vào Hàng chờ duyệt, không tạo trùng); vật tư thừa Quốc Oai chưa về.
- **An toàn & thiết bị**: kiểm tra đầu ca (QCVN 18:2021/BXD), chứng chỉ/hồ sơ theo nhân sự (Kiều Văn Thắng hết hạn làm việc trên cao 05/12; Lò Văn Hưng thiếu CCCD) → giao việc bổ sung; gondola/tời/cẩu với hạn kiểm định (QTKĐ 03-2016/BXD sửa đổi TT 42/2026/TT-BXD).
- **Nghiệm thu & phát sinh**: các đợt nghiệm thu, NCR lắp đặt (NCR-1124), phát sinh Yên Thủy 14 m² → báo giá phát sinh → khi duyệt thì LSX-2611-02 mở.
- Đồng bộ lại số liệu cũ: nhật ký mẫu (S1 tầng 3 = 6/8 bộ, trước ghi nhầm 12/20), câu "chậm 2 ngày" ở Tổng quan và Trợ lý AI nay nêu đúng lý do (ô chờ tầng 4, kính Low-E).

## Bảo hành công trình (30/11/2026 — BOSS: "thêm phần quản lý bảo hành công trình")

- Menu **Bảo hành** (menu rút gọn: "Thi công", "Duyệt"). Theo quy trình bước 9–10 của Thiên Bình: tiếp nhận → khảo sát → dự trù vật tư, phân công → sửa chữa → QC xác nhận → chủ đầu tư xác nhận; hết hạn → nghiệm thu sau bảo hành → thu tiền giữ lại → thanh lý.
- 6 công trình theo dõi (Quốc Oai thật trong demo + 5 công trình cũ **minh hoạ**, không dùng tên công trình thật trong hồ sơ năng lực). Hạn bảo hành tính từ ngày nghiệm thu theo hạng mục (khung, kính 24 tháng; phụ kiện 12 tháng — theo hợp đồng mẫu, ví dụ).
- Phiếu bảo hành: kiểm còn/hết hạn theo hạng mục, AI xếp khẩn (vỡ, thấm, tràn…), giao chỉ huy trưởng theo đơn vị, cảnh báo quá hạn cam kết (thời hạn phản hồi là ví dụ); phân loại lỗi (sản xuất / lắp đặt / nhà cung cấp / khách quan) bắt buộc trước khi phân công; lỗi sản xuất/lắp đặt tự lập NCR; ngoài phạm vi → báo giá có phí + chào hợp đồng bảo trì định kỳ.
- Công trình & thời hạn: chứng thư bảo hành in được; Văn phòng Kim Mã hết hạn → "Nghiệm thu sau BH & thu 5%" → khoản 92,5 tr vào mục Công nợ (chặn ghi trùng). Quốc Oai: giữ lại 5% khớp đợt 4 trong Công nợ.
- Chi phí & dự phòng: chi phí theo phiếu và bên chịu (Thiên Bình / NCC / khách), dự phòng TK 3522 (tỷ lệ 1% doanh thu là ví dụ), thống kê theo loại lỗi, lỗi lặp lại → đề xuất đào tạo lại.
- Trợ lý AI: "Phiếu bảo hành nào đang quá hạn xử lý?".
- Căn cứ: NĐ 207/2026/NĐ-CP Điều 32 (thời hạn từ nghiệm thu; vốn nhà nước ≥ 24/12 tháng; thiết bị ≥ nhà sản xuất); TK 352 theo TT 99/2025. Mức tiền bảo hành 3%/5% các nguồn còn vênh — đối chiếu văn bản.

## Hồ sơ thầu & báo giá (30/11/2026 — BOSS: "thêm phần quản lý hồ sơ thầu và báo giá")

- Trong mục **Dự án**, nút chuyển "Dự án đang chạy / Thầu & báo giá" (không thêm mục menu). Theo quy trình bước 1 — Chào thầu.
- 6 cơ hội (Nhà xưởng KCN Đình Vũ nối dự án TB-2620; còn lại **minh hoạ**): tiếp cận → xin hồ sơ kỹ thuật → bóc tách, tính giá → đã nộp/gửi báo giá → đàm phán → trúng/trượt. Thẻ: cơ hội đang theo, sắp hết hạn nộp, tỷ lệ thắng (1 trúng/1 trượt = 50%), giá chào dưới ngưỡng biên.
- **Bảng tính giá**: giá vốn (vật tư + nhân công theo định mức, đơn giá tháng 12) + chi phí chung 8% + lợi nhuận mục tiêu (sửa được) + VAT tách 10% hàng / 8% lắp đặt → giá chào. Với lợi nhuận 12%, giá chào Đình Vũ **khớp đúng bảng báo giá 602.329.344 đ**. Biên < 10% → bắt buộc gửi Giám đốc duyệt (Hàng chờ duyệt) mới được gửi.
- **Hồ sơ thầu** theo mmap (hồ sơ năng lực, báo giá, bản vẽ, tiến độ dự kiến, dự thảo hợp đồng) + đấu thầu công (bảo đảm dự thầu 1–1,5% gói ≤ 20 tỷ theo Luật Đấu thầu 2023 Đ.14, BCTC 3 năm, hợp đồng tương tự); thiếu hồ sơ thì khoá nút nộp; AI soạn nháp từng mục.
- **Đơn giá vật tư tháng** (10–11–12), AI nhắc khi tăng (ND55 +1,46%, Low-E +2,86%, phụ kiện +2,17%).
- **Trúng thầu → Chuyển thành dự án**: tạo dự án mới ở giai đoạn 2 (Ký hợp đồng) với báo giá bằng đúng giá trúng thầu, sinh việc ký hợp đồng; hiện ở Dự án và Tổng quan; chặn tạo trùng.
- Trợ lý AI: "Cơ hội thầu nào cần làm tuần này?". Thêm biểu tượng tab (logo) — hết lỗi 404 favicon.
- Ví dụ — Thiên Bình đặt: chi phí chung 8%, ngưỡng biên 10%, lợi nhuận mục tiêu, hiệu lực báo giá 30 ngày.

## Hợp đồng & quyết toán (30/11/2026)

Vào **Dự án › Hợp đồng & quyết toán** (nút chuyển thứ ba, không thêm mục menu).

- Danh sách hợp đồng: số HĐ, ngày ký, thời hạn thực hiện, hạn, đã thu (lấy từ Công nợ), phụ lục, cảnh báo quá hạn; HĐ ký trước 01/7/2026 ghi rõ áp dụng quy định cũ (NĐ 210/2026).
- Chi tiết HĐ: các đợt tạm ứng/thanh toán, phụ lục (phát sinh Yên Thủy 14 m² nối với hàng chờ Duyệt), mở hợp đồng/báo giá/bảng khối lượng.
- Quyết toán (Quốc Oai, nghiệm thu 13/11 → hạn 12/01/2027, tối đa 60 ngày): khối lượng HĐ so với thực tế, giá trị quyết toán, đã thanh toán, giữ lại bảo hành 5%, còn phải thanh toán, bằng chữ; trình Giám đốc duyệt → gửi chủ đầu tư → Công nợ đợt 3/đợt 4 tự điều chỉnh theo quyết toán.
- Quyết toán đội khoán theo cùng khối lượng thực tế (đơn giá khoán, tạm ứng, giữ lại) → duyệt chi.
- Thanh lý (bước 10): sau khi hết bảo hành và thu đủ tiền giữ lại → lập biên bản thanh lý.
- Trợ lý: "Hợp đồng nào sắp đến hạn quyết toán?".
- Ví dụ — Thiên Bình tự đặt: thời hạn từng HĐ, giữ lại 5%, đơn giá khoán 185.000 đ/m², giữ lại 5% với đội.

## Máy móc & thiết bị (30/11/2026)

Vào **Sản xuất › Máy móc & thiết bị** (tab thứ năm).

- Danh mục chung cho máy nhà xưởng, thiết bị nâng hạ/áp lực phải kiểm định, xe, thiết bị thuê (gondola từ NCC06) và công cụ dụng cụ; lọc theo nhóm.
- Bảo trì theo giờ máy / km; cảnh báo kiểm định, đăng kiểm, bảo hiểm còn ≤ 30 ngày (máy nén khí: bình chịu áp lực hạn 05/12/2026).
- Lý lịch từng máy: nguyên giá, khấu hao, luỹ kế, còn lại, lịch sử bảo trì/sửa chữa/kiểm định, lệnh sản xuất đang chờ máy.
- Báo hỏng → phiếu sửa chữa → trình duyệt chi (Hàng chờ duyệt) → sửa xong, chạy thử đạt; máy hỏng hiện cảnh báo ở tab Công đoạn & công suất.
- Đặt lịch kiểm định → ghi kết quả Đạt; ghi bảo trì xong; điều chuyển xe/thiết bị sang công trình (tự chọn chỉ huy trưởng) kèm biên bản bàn giao.
- Bảng tính khấu hao tháng 11/2026 (đường thẳng, TT 45/2013/TT-BTC); công cụ dụng cụ cấp phát theo công trình, lập biên bản hỏng.
- Trợ lý: "Thiết bị nào sắp hết hạn kiểm định?".
- Ví dụ — Thiên Bình tự đặt: chu kỳ bảo trì, thời gian khấu hao từng máy, mốc nhắc 30 ngày; model và nguyên giá là minh hoạ.

## Chất lượng ISO & hồ sơ năng lực (30/11/2026)

Vào **Dự án › ISO & năng lực** (nút chuyển thứ tư; trên điện thoại vuốt ngang).

- Hồ sơ năng lực thật của Thiên Bình không ghi có chứng nhận ISO → demo trình bày **lộ trình xây dựng HTQLCL theo ISO 9001:2026** (ban hành 16/09/2026; chứng nhận bản 2015 chuyển đổi đến 30/09/2029), không tự nhận "đạt ISO".
- Điều khoản 4–10 → bằng chứng lấy tự động từ dữ liệu vận hành (LSX, QC, NCR, bảo hành, hợp đồng, nhân sự, thiết bị); ban hành tài liệu thì điều khoản tự chuyển "Có".
- Mục tiêu chất lượng đo tự động (đạt QC lần đầu, NCR lắp đặt, bảo hành đúng cam kết, hợp đồng đúng tiến độ); kế hoạch đánh giá nội bộ, phiếu đánh giá có AI gợi ý bằng chứng → phiếu CAR → báo làm xong → xác minh hiệu lực, đóng.
- Kiểm soát tài liệu: mã, điều khoản, người soạn, dự thảo → Giám đốc ký ban hành; AI soạn dự thảo; dự thảo chính sách chất lượng.
- Hồ sơ năng lực từ "Profile Thien Binh 26": pháp lý, lĩnh vực, máy móc, công trình đã thực hiện (thêm giá trị hợp đồng còn thiếu); nhân sự tự cập nhật. Ghi chú NĐ 212/2026: bỏ chứng chỉ năng lực tổ chức, tổ chức tự công khai thông tin năng lực.
- Soạn hồ sơ năng lực theo gói thầu (chọn công trình tương tự theo loại) → gắn vào hồ sơ thầu.
- Trợ lý: "Hệ thống ISO đang đến đâu?".
- Ví dụ — Thiên Bình tự đặt: phạm vi chứng nhận, mốc lộ trình, ngưỡng mục tiêu, lịch đánh giá nội bộ, hạn CAR 15 ngày.

## An toàn lao động & đào tạo (30/11/2026)

Vào **Nhân sự › An toàn & đào tạo** (tab thứ năm).

- Huấn luyện ATVSLĐ theo nhóm (NĐ 44/2016, sửa đổi NĐ 140/2018): tự phân nhóm theo chức danh (1 quản lý, 2 cán bộ an toàn, 3 làm việc trên cao/sàn treo/xe nâng — thẻ an toàn, 4 lao động khác, 6 an toàn vệ sinh viên); hiệu lực 2 năm; cảnh báo chưa huấn luyện lần đầu, hết hạn, sắp hết (60 ngày). Khớp hồ sơ nhân sự: Lê Văn Nam hết hạn 15/12, Kiều Văn Thắng 05/12, Lò Văn Hưng (thử việc ở Lê Quý Đôn) chưa huấn luyện.
- Lập lớp nhóm 3 → trình duyệt chi (Hàng chờ duyệt) → ghi kết quả, cấp thẻ → hồ sơ nhân sự và mục Thi công tự cập nhật.
- Sự cố, tai nạn: báo từ điện thoại (kể cả suýt xảy ra), AI phân tích nguyên nhân từ nhật ký + kiểm tra đầu ca, duyệt biện pháp, đóng; tai nạn nặng → nhắc khai báo ngay. Tổng hợp báo cáo tình hình TNLĐ năm 2026 (hạn trước 10/01/2027).
- Đào tạo nghề nội bộ gắn lỗi thật (bảo hành cửa lùa, NCR ô chờ) và việc sắp làm (mặt dựng CW65, nhận thức ISO); ghi đã học → bằng chứng ISO 9001 điều 7.2.
- Mục Thi công › An toàn & thiết bị hiện thêm hạn huấn luyện an toàn của người đang ở công trình.
- Trợ lý: "Ai sắp hết hạn huấn luyện an toàn?".
- Ví dụ — Thiên Bình tự đặt: nhắc 60 ngày, học phí 450.000 đ/người, đơn vị huấn luyện, phân tích sự cố trong 24 giờ, chương trình đào tạo nghề.

## Văn thư & lưu trữ hồ sơ (30/11/2026)

Vào **Biểu mẫu › Văn thư & lưu trữ** (nút chuyển thứ hai).

- Sổ văn bản đến: số đến liên tục, quét văn bản giấy → AI đọc nơi gửi, số ký hiệu, trích yếu, gợi ý người xử lý và hạn; giao xử lý → báo đã xử lý (kết quả lưu). Không đăng ký trùng.
- Sổ văn bản đi: ký số & phát hành; chặn phát hành khi báo giá phát sinh / đề nghị thanh toán của công trình còn chờ ở mục Duyệt; gửi quyết toán tự vào sổ đi. AI đề xuất thống nhất cách đánh số (số/năm/loại-TB theo NĐ 30/2020) — chờ Thiên Bình chốt.
- Hồ sơ hoàn thành công trình (NĐ 207/2026 Điều 28): trạng thái lấy từ Hợp đồng, Thi công, Bảo hành; Quốc Oai thiếu bản vẽ hoàn công + quyết toán; tải lên, mở quyết toán.
- Kho lưu trữ: thời hạn bảo quản (bắt buộc: chứng từ, sổ, báo cáo tài chính kế toán tối thiểu 10 năm; còn lại là ví dụ), hộp hồ sơ giấy theo tủ, mượn/trả, quá hạn trả; hết hạn chỉ lập danh mục đề nghị huỷ chờ hội đồng + Giám đốc, không tự huỷ.
- Tìm kiếm chung văn bản đến, đi, hộp lưu trữ. ISO 7.5 nhận thêm bằng chứng.
- Trợ lý: "Văn bản nào đang chờ xử lý?".
- Ví dụ — Thiên Bình tự đặt: cách đánh số, hạn xử lý, thời hạn bảo quản ngoài kế toán, hạn mượn.

## Xe & điều phối vận chuyển (30/11/2026)

Vào **Kho › Xe & vận chuyển** (tab thứ tư).

- Yêu cầu vận chuyển sinh từ dữ liệu thật của demo: 6 bộ S1 còn trong kho sau PX-1128, kính bù sự cố SC-1129, nhôm cho đại lý Minh Tâm, vật tư thừa Quốc Oai về nhà máy, kính mái sảnh Cầu Giấy cần cẩu.
- AI xếp chuyến: gộp theo ngày, tuyến, tải trọng (3 yêu cầu Thái Bình → 1 chuyến XE-01, 1.720/3.500 kg); hàng cần cẩu → thuê ngoài NCC07; kiểm quá tải, giờ lái (Điều 64 Luật TTATGTĐB 2024: ≤ 4 giờ liên tục, ≤ 10 giờ/ngày, ≤ 48 giờ/tuần), đăng kiểm.
- Chuyến có kính phải tích đủ danh mục xếp kính mới xuất bến (ví dụ — sau sự cố SC-1129); giao xong → biên bản có ảnh, chữ ký; cộng km vào xe (bảo dưỡng tự tính lại), cộng giờ lái.
- Xe, lái xe: XE-01, XE-02 lấy từ Máy móc & thiết bị; thêm 2 lái xe vào Nhân sự (TB034 hạng C1, TB035 hạng B) — có lương, chấm công, huấn luyện.
- Chi phí: thuê ngoài theo hoá đơn NCC07 (Công nợ), chuyến xe nhà theo nhiên liệu + phí cầu đường (ví dụ).
- Trợ lý: "Ngày mai xe chạy những chuyến nào?".
- Ví dụ — Thiên Bình tự đặt: định mức nhiên liệu, giá dầu, khoảng cách tuyến (nhập vị trí nhà máy thật), đơn giá thuê cẩu, danh mục xếp kính bắt buộc.

## Chi phí & lãi lỗ từng công trình (30/11/2026)

Vào **Dự án › Chi phí & lãi lỗ** (nút chuyển thứ tư); trong từng dự án: tab Tài chính › nút "Chi phí & lãi lỗ".

- Dự toán chi phí = đơn giá báo giá × hệ số giá vốn của Thầu & báo giá (chi phí chung 8%, lợi nhuận 12% → biên kế hoạch 10,7%), tách 4 nhóm: vật tư, sản xuất nhà máy, nhân công lắp đặt, vận chuyển/thiết bị.
- Chi phí thực tế lấy từ dữ liệu các mục khác: đội khoán NCC05 (Lan can), quyết toán đội Quốc Oai, thuê gondola NCC06 (Lê Quý Đôn), kính vỡ SC-1129, chuyến xe đã giao (phân bổ theo kg); còn lại ước theo tiến độ từng nhóm.
- Dự báo khi hoàn thành, chênh lệch từng nhóm; doanh thu, lợi nhuận ghi nhận theo tiến độ (VAS 15) — dự báo lỗ thì ghi nhận lỗ ngay; công trình đã gửi quyết toán lấy theo khối lượng quyết toán.
- Cảnh báo dưới ngưỡng biên BIEN_DUYET (10%, cùng ngưỡng của Thầu): Lan can dự báo lỗ do HĐ giao khoán 620 tr lớn hơn nhiều phần nhân công trong báo giá → đối chiếu trước khi duyệt tạm ứng đợt 3; Lê Quý Đôn hụt biên vì gondola thuê thêm khi chờ kính.
- Trợ lý: "Công trình nào đang lãi, lỗ?".
- Ví dụ — Thiên Bình tự đặt: tỷ lệ tách vật tư/sản xuất 78/22, hệ số thực tế minh hoạ; bản thật lấy chi phí từ phiếu xuất kho, bảng lương, hoá đơn đầu vào gắn mã công trình.

## Khách hàng & chăm sóc sau bán (30/11/2026)

Vào **Bảo hành › Khách hàng & CSKH** (nút chuyển thứ hai).

- Danh sách khách dựng từ dữ liệu sẵn có: chủ đầu tư các dự án, công trình đang/đã hết bảo hành, đại lý, cơ hội thầu (cá nhân · doanh nghiệp · đại lý · tiềm năng); hồ sơ 360: giá trị, công nợ, hạn bảo hành, phiếu bảo hành, liên hệ, khảo sát, đồng ý nhận tin.
- Lịch chăm sóc tự sinh từ ngày nghiệm thu và hạn bảo hành (ví dụ: gọi sau 7 ngày + khảo sát, kiểm tra định kỳ 6 tháng, trước hết bảo hành phụ kiện 30 ngày, trước hết bảo hành 60 ngày chào hợp đồng bảo trì → tạo cơ hội ở Thầu & báo giá, chặn trùng).
- Khảo sát hài lòng, NPS (% 9–10 trừ % 0–6); khách chấm thấp kèm phiếu bảo hành đang mở → AI đề xuất Giám đốc chi nhánh gọi; bằng chứng ISO 9001 điều 9.1.2 (tự chuyển "Có").
- Đồng ý nhận tin theo Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15: ghi kênh, thời điểm, nội dung; gửi yêu cầu đồng ý; khách rút lại → ngừng tin ưu đãi, lưu lịch sử. Khách chưa đồng ý chỉ nhận thông tin phục vụ hợp đồng, bảo hành.
- Trợ lý: "Khách nào cần chăm sóc tuần này?".
- Ví dụ — Thiên Bình tự đặt: các mốc chăm sóc, nội dung khảo sát, nội dung xin đồng ý; điểm khảo sát, lần liên hệ là minh hoạ.

## Bán hàng đại lý phân phối (30/11/2026)

Vào **Công nợ › Đại lý phân phối** (4 tab: Đại lý · Đơn đặt hàng · Doanh số & thưởng · Bảng giá & hợp đồng).

- 4 đại lý minh hoạ (3 CN Thái Bình: nhôm DINOSTAR, keo, phụ kiện; 1 VP Hải Phòng: cửa ABS YoungLim). Công nợ lấy thẳng từ sổ phải thu, tồn kho từ thẻ kho CN Thái Bình — không nhập lại.
- **Đơn đặt hàng tự kiểm 3 điều kiện**: hạn mức tín dụng, nợ quá hạn (quá 30 ngày — ví dụ), tồn kho khả dụng. Đạt → Xác nhận đơn & xuất kho (sinh phiếu xuất, hoá đơn 0000509, công nợ hạn theo kỳ hạn đại lý). Bị chặn → Trình Giám đốc duyệt bán tiếp (vào Hàng chờ duyệt) hoặc Từ chối.
- Tình huống demo: Minh Tâm vượt hạn mức (149 tr / 120 tr) nhưng **yêu cầu xe YC-1203 đã tạo trước khi qua kiểm tín dụng** → nút Giữ yêu cầu xe; gợi ý gộp chuyến ở mục Xe tự cập nhật. Hưng Phát có hoá đơn quá hạn 202 ngày → chặn đơn keo, phụ kiện. Đức Anh đạt đủ → xác nhận được ngay.
- **Doanh số & thưởng quý**: bậc ví dụ ≥ 80/150/300 tr → 1/2/3%, điều kiện không nợ quá hạn > 30 ngày khi chốt; chi thưởng bằng hoá đơn điều chỉnh giảm (NĐ 123/2020 Điều 19 sửa bởi NĐ 70/2025; từ 01/7/2026 đối chiếu NĐ 254/2026).
- **Bảng giá theo cấp** (cấp 1 −5%, cấp 2 −3% — ví dụ) kèm giá vốn bình quân và biên; hợp đồng đại lý hết hạn 31/12/2026; so sánh 2 hình thức mua đứt bán đoạn / đại lý hưởng hoa hồng (Luật Thương mại 2005 Điều 166–177).
- Đăng ký đại lý mới: thẩm định 4 mục, mở đại lý cấp 2, đơn trả trước (thu đủ trước khi xuất kho).
- Thêm 3 chính sách chờ duyệt DL1–DL3 (bảng chính sách nay 31 điểm); trợ lý có câu "Đại lý nào đang vượt hạn mức?"; tóm tắt sáng thứ Hai nhắc đơn Minh Tâm.
- Kế toán, pháp chế Thiên Bình xác nhận căn cứ thuế, hoá đơn trước khi áp dụng thật.

## Mua hàng & đánh giá nhà cung cấp (30/11/2026)

Vào **Kho › Mua hàng & nhà cung cấp** (tab thứ năm; 4 nút: Đề nghị mua & báo giá · Đơn đặt hàng · Đánh giá nhà cung cấp · Danh sách được duyệt).

- **So sánh báo giá**: mỗi đề nghị mua có 3 báo giá (đơn giá, ngày giao so với ngày cần, chứng từ, kỳ hạn thanh toán). Chọn nhà cung cấp không phải giá thấp nhất bắt buộc ghi lý do; nhà cung cấp chưa trong danh sách duyệt không chọn được. Trình duyệt → Hàng chờ duyệt → duyệt thì tự sinh đơn đặt hàng (ĐĐH-119, 120…) và số "đang về" ở thẻ kho.
- Tình huống demo: kính Low-E 312 m² Lê Quý Đôn chọn Phương Bắc dù Hải Long rẻ hơn 9,36 tr (Hải Long giao 12/12, công trình cần 05/12, chưa có chứng nhận hợp quy kính). Nhôm ND55 200 cây: đại lý rẻ nhất không có CO/CQ, trả ngay → chọn DINOSTAR (nợ 45 ngày, giảm 1% khi trả trong 10 ngày).
- **Sửa số liệu cũ**: đề nghị mua kính trong mục Duyệt trước ghi 640 tr, không khớp 312 m² × 1.050.000 đ; nay 360 tr (gồm VAT 10%).
- **Nhận hàng**: lập phiếu nhập kho, kiểm ngoại quan + CO/CQ; thiếu hàng tự lập biên bản lệch, ghi vào đánh giá nhà cung cấp, công nợ ghi "chờ hoá đơn" để đối chiếu 3 bên.
- **Đánh giá nhà cung cấp** (ISO 9001 điều 8.4): điểm tự tính từ dữ liệu thật — giao hàng (hẹn/thực giao 9 đơn đã có), chất lượng (lệch kính PN-1109/CAR-01, nổ kính BH-1118 chờ giám định), hồ sơ (đối chiếu 3 bên); điểm giá do vật tư chấm. Trọng số 40/30/20/10, xếp loại A/B/C/D — ví dụ. Lập phiếu đánh giá năm → bằng chứng 8.4 ở mục ISO cập nhật.
- **Danh sách được duyệt**: chứng chỉ, hợp đồng nguyên tắc; cảnh báo chứng nhận hợp quy kính Phương Bắc hết hạn 20/12/2026 (QCVN 16:2023/BXD). Đánh giá ban đầu nhà cung cấp mới (4 mục) trước khi đưa vào danh sách.
- Thêm 3 chính sách chờ duyệt MH1–MH3 (bảng chính sách nay 34 điểm); trợ lý có câu "Nhà cung cấp nào đang có vấn đề?"; tóm tắt sáng nhắc chứng nhận hợp quy sắp hết hạn.
- Thanh nhôm định hình có thuộc danh mục hợp quy hay không: pháp chế đối chiếu danh mục QCVN 16:2023/BXD hiện hành.

## Kỹ thuật & quản lý bản vẽ (30/11/2026)

Vào **Dự án › Kỹ thuật & bản vẽ** (5 nút: Danh mục bản vẽ · Chờ duyệt & RFI · Phát hành & thu hồi · Đo ô chờ · Hoàn công).

- **Danh mục bản vẽ**: 14 bản vẽ / 7 công trình, 4 loại (thiết kế chủ đầu tư cấp, bản vẽ thi công chi tiết, bản vẽ gia công, hoàn công). Mỗi lần sửa bắt buộc ghi lý do (chủ đầu tư yêu cầu, sai sót nội bộ, theo kích thước thực tế, đổi vật tư); bản cũ hiện "Hết hiệu lực". Lần sửa do sai sót tự cập nhật KPI phòng kỹ thuật (Trần Minh Đức 1, Lương Thị Mai 2 — khớp bảng KPI tháng 11).
- **Luồng chính — góc vát trục C Đồ Sơn**: KT-2609-07 rev.03 chờ chủ đầu tư (hạn 02/12) đang chặn LSX-2609-02. Bấm "Chủ đầu tư đã ký duyệt" → phát hành rev.03, việc của anh Đức xong, bản gia công KT-2609-08 cập nhật theo và chuyển kiểm nội bộ → "Kiểm nội bộ đạt" → phát hành nhà máy → lệnh sản xuất hết bị chặn.
- **Tải lên phiên bản mới**: chọn lý do + nội dung; nếu tăng khối lượng chọn hạng mục và số m² → AI soạn báo giá phát sinh theo đơn giá hợp đồng (gồm VAT) vào Hàng chờ duyệt.
- **RFI**: 3 yêu cầu làm rõ có hạn trả lời; RFI-2609-03 trả lời trễ 7 ngày → căn cứ phụ lục gia hạn PL-01; RFI quá hạn có nút soạn công văn nhắc (vào Văn thư chờ ký).
- **Phát hành & thu hồi**: ma trận nhà máy / công trường / QC đang giữ bản nào; công trường Yên Thủy còn giữ KT-2611-02 rev.01 → "Thu hồi, giao bản mới", ghi sổ phát hành.
- **Đo ô chờ**: so thiết kế với thực tế, dung sai ±5 mm (ví dụ); Lê Quý Đôn tầng 4 (−8/+10) bị chặn lắp → nhập số đo lại đạt thì đóng RFI-2604-02 và việc nhận lại mặt bằng.
- **Hoàn công** (NĐ 207/2026/NĐ-CP, Phụ lục IIb): AI dựng bản nháp từ bản vẽ thi công rev cuối + số đo nghiệm thu (cửa lùa Quốc Oai 67,18 m² thay vì 68,04 m²) → tải bản ký → hồ sơ hoàn thành ở Văn thư cập nhật.
- ISO thêm dòng 8.3 (thiết kế) và bằng chứng 7.5 (phát hành/thu hồi bản vẽ). Thêm 3 chính sách KT1–KT3 (bảng nay 37 điểm); trợ lý có câu "Bản vẽ nào đang chờ chủ đầu tư duyệt?"; tóm tắt sáng nhắc RFI quá hạn và nơi giữ bản cũ.
- Căn cứ: Luật Xây dựng 135/2025/QH15 (chủ đầu tư quyết định điều chỉnh thiết kế; cấm tự ý thay đổi thiết kế đã duyệt), NĐ 207/2026/NĐ-CP. Hạn phản hồi 5/7 ngày, dung sai, cách đánh số là ví dụ — Thiên Bình tự đặt.

## Báo cáo quản trị & dòng tiền (30/11/2026)

Vào **Tổng quan** → nút chuyển dưới ảnh đầu trang: Điều hành hôm nay · **Báo cáo quản trị** · **Dòng tiền 13 tuần**.

- **Báo cáo quản trị** (báo cáo nội bộ, không thay báo cáo tài chính): doanh thu, lợi nhuận ghi nhận theo tiến độ (VAS 15, cùng số với Dự án › Chi phí & lãi lỗ), dự báo khi hoàn thành, giá trị hợp đồng còn phải làm, phải thu và quá hạn — chia Hà Nội / Thái Bình / Hải Phòng + phân phối đại lý (biên gộp ước 12%, ví dụ). Chỉ số vốn lưu động 90 ngày: thu tiền 90 ngày, trả nhà cung cấp 49 ngày, tồn kho 29 ngày → vòng quay tiền 70 ngày; nợ quá hạn 37%. AI nêu điểm cần Ban giám đốc quyết; nút **Soạn báo cáo gửi Ban giám đốc** (4 mục, gửi trong hệ thống).
- **Dòng tiền 13 tuần** (30/11/2026 – 28/02/2027, phương pháp trực tiếp chia 3 hoạt động — VAS 24): thu nợ hiện có, đợt thanh toán hợp đồng sắp tới (5 đợt), đại lý; chi hoá đơn nhà cung cấp theo hạn, đơn mua đã đặt + đề nghị mua chờ duyệt, phần khoán đội còn lại, lương ngày 05, bảo hiểm, thuế GTGT (tháng 11 tính từ hoá đơn đầu ra − đầu vào: 112,8 tr, nộp 20/12), TNCN, TNDN tạm nộp quý 4 (hạn 31/01/2027), chi định kỳ, sửa máy, lãi và gốc vay.
- 3 kịch bản (cơ sở / thận trọng / lạc quan) + biểu đồ số dư. Kịch bản cơ sở: tuần 11–17/01 trả gốc khế ước 1 tỷ → số dư 67 tr, dưới tồn quỹ tối thiểu 500 tr → AI đề xuất rút 500 tr hạn mức → **Trình Giám đốc duyệt** → Hàng chờ duyệt → duyệt thì bảng tự cộng khoản rút vốn, lãi vay tính lại, hết cảnh báo.
- Tuần 1–4 khớp Công nợ › Phải trả › Dòng tiền 4 tuần ở phần công nợ, lương, bảo hiểm; bảng 13 tuần thêm thuế, vay, chi định kỳ.
- **Lưu chuyển tiền thực tế tháng 11**: thu, chi lấy từ các dòng đã đối soát trong Công nợ, suy ra tiền đầu tháng.
- Thêm chính sách TC9–TC11 (bảng nay 40 điểm); trợ lý có câu "Dòng tiền 3 tháng tới thế nào?"; tóm tắt sáng nhắc tuần tiền xuống dưới ngưỡng.
- Ví dụ cần kế toán nhập thật: số dư 1,2 tỷ, hạn mức vay 3 tỷ / lãi 7,2% / 2 khế ước, chi định kỳ 165 tr/tháng, TNDN quý 4 ước 120 tr, tồn quỹ tối thiểu 500 tr.
- Căn cứ: VAS 15, VAS 24; TT 99/2025/TT-BTC (chế độ kế toán từ 01/01/2026); Luật Quản lý thuế 108/2025/QH15 + NĐ 252/2026 (hạn nộp GTGT, TNCN ngày 20 tháng sau; TNDN tạm nộp quý — ngày cuối tháng đầu quý sau).

## Tài sản & công cụ dụng cụ (30/11/2026)

Vào **Kho › Tài sản & công cụ** (tab thứ sáu; 4 nút: Sổ tài sản cố định · Công cụ dụng cụ · Cấp phát & điều chuyển · Kiểm kê & thanh lý).

- **Sổ tài sản cố định** toàn công ty: 10 máy, xe đã có ở Sản xuất › Máy móc (dùng chung một sổ, không nhập lại) + 5 tài sản mới (ô tô điều hành, máy chủ bản vẽ, 2 máy photocopy, phần mềm kế toán — TSCĐ vô hình). Thẻ tài sản: bộ phận dùng, người chịu trách nhiệm, nguyên giá, khấu hao đường thẳng, còn lại, bảo hiểm, lịch sử sửa chữa. Ô tô 7 chỗ 1,85 tỷ: AI tính phần khấu hao trên 250 tr vượt 1,6 tỷ không được trừ khi tính thuế TNDN.
- **Thanh lý**: máy photocopy 2018 hết khấu hao, không dùng → đề nghị thanh lý (hình thức, giá thu hồi) → Hàng chờ duyệt → duyệt thì ghi giảm tài sản, nhắc xuất hoá đơn bán tài sản.
- **Công cụ dụng cụ**: 6 loại (giàn giáo, máy khoan, máy bắn vít, giác hút kính, máy cân mực laser, súng bắn keo) phân bổ theo số tháng (ví dụ), tháng 11 phân bổ 10,1 tr; phần đang ở công trình tự vào chi phí công trình (Dự án › Chi phí & lãi lỗ, nhóm vận chuyển, thiết bị thi công).
- **Cấp phát & điều chuyển**: ai đang giữ gì, ký nhận trên điện thoại; thợ Lò Văn Hưng nghỉ việc 05/12 (minh hoạ, huỷ thử việc — xem Hợp đồng & tuyển dụng) còn giữ máy khoan → nhắc thu hồi trước kỳ lương cuối. Điều chuyển 40 bộ giàn giáo kho → Đồ Sơn tự tạo yêu cầu xe YC-1206 (1.120 kg), AI xếp chuyến được.
- **Kiểm kê**: quét tem tại Lê Quý Đôn, sổ 60 bộ giàn giáo — thực tế 57 → biên bản thiếu, giá trị còn lại theo sổ, mức bồi thường theo quy chế (ví dụ 50%), khấu trừ lương không quá 30%/tháng (BLLĐ 2019 Điều 102, 129); chốt thì sổ điều chỉnh. Lan can sắp bàn giao → kế hoạch thu hồi công cụ về kho.
- Thêm chính sách TS1–TS3 (bảng nay 43 điểm); trợ lý có câu "Tài sản, công cụ nào cần xử lý?"; tóm tắt sáng nhắc nhân viên nghỉ việc còn giữ công cụ.
- Căn cứ: TT 45/2013/TT-BTC (sửa đổi bởi TT 30/2025/TT-BTC), TT 99/2025/TT-BTC, NĐ 320/2025/NĐ-CP, Bộ luật Lao động 2019. Bộ Tài chính đang lấy ý kiến dự thảo thay TT 45/2013 (10/2026) — khi ban hành cần rà lại.

## Hợp đồng lao động & tuyển dụng (30/11/2026)

Vào **Nhân sự › Hợp đồng & tuyển dụng** (tab thứ hai; 4 nút: Hợp đồng lao động · Thử việc · Tuyển dụng · Nghỉ việc).

- **Sửa số liệu cũ**: 14 người vào làm 2017–2022 đang ghi hợp đồng "xác định thời hạn" — sai Điều 20 (chỉ ký xác định thời hạn tối đa 2 lần, mỗi lần ≤ 36 tháng). Nay ghi "không xác định thời hạn"; còn 7 người vào từ 2023 vẫn xác định thời hạn. Bảng lương không đổi (chỉ thử việc mới tính 85%).
- **Hợp đồng lao động**: số hợp đồng, loại, lần ký, từ–đến, tình trạng, cách ký ví dụ 12 + 36 tháng rồi không xác định thời hạn. AI nhắc: Vương Đức Mạnh (chỉ huy Đồ Sơn) hết hạn 19/11 vẫn làm việc → phải ký trong 30 ngày (trước 19/12), đã ký 2 lần nên bắt buộc không xác định thời hạn; Tạ Ngọc Ánh, Đỗ Văn Thịnh hết hạn 02/2027. **Soạn HĐ mới**: AI dựng đủ nội dung Điều 21 từ hồ sơ, bảng lương → **Gửi ký điện tử** (NĐ 337/2025) → **Đã ký** → bảng nhắc cập nhật.
- **Thử việc**: Phan Quốc Bảo (kỹ sư, 60 ngày đến 02/01/2027) → đánh giá đạt, soạn HĐ lần 1 từ 03/01/2027; Lò Văn Hưng (thợ, 30 ngày) xin huỷ thử việc, nghỉ 05/12 — không cần báo trước (Điều 27). Lương thử việc 85%.
- **Tuyển dụng**: TD-2611-01 — 4 thợ lắp dựng cho Đồ Sơn lô 2 (6 ứng viên minh hoạ, các bước hồ sơ → phỏng vấn → thi tay nghề → thư mời → nhận việc; ứng viên chưa có thẻ an toàn nhóm 3 thì xếp lớp trước khi vào công trình; ứng viên chưa đồng ý xử lý dữ liệu thì phải gửi phiếu đồng ý; không đạt thì báo kết quả, tự xoá hồ sơ sau 30 ngày). TD-2611-02 — 1 kỹ sư thiết kế (lý do lấy từ phần bản vẽ: 3 lần sửa do sai sót tháng 11) → **Trình Giám đốc duyệt định biên** → Hàng chờ duyệt → duyệt thì chuyển đang tuyển.
- **AI soạn tin tuyển dụng**: bản nháp bộ phận ghi "nam, dưới 35 tuổi, chưa vợ" / "ưu tiên nữ, ngoại hình" → AI bỏ (phân biệt đối xử bị cấm — Luật Việc làm 2025), thay bằng yêu cầu gắn với công việc; AI không tự đăng tin.
- **Nghỉ việc**: danh sách việc phải làm (văn bản chấm dứt, thu hồi công cụ — nối Kho › Tài sản & công cụ, thanh toán trong 14 ngày làm việc, bảo hiểm, khoá tài khoản, dữ liệu cá nhân) + bảng thời hạn báo trước Điều 35.
- Thêm chính sách LD1–LD3 (bảng nay 46 điểm); trợ lý có câu "Hợp đồng lao động nào sắp hết hạn?"; tóm tắt sáng nhắc hợp đồng đã hết hạn mà vẫn làm việc.
- Căn cứ: Bộ luật Lao động 2019 (Điều 20, 21, 25–27, 35, 48), NĐ 337/2025/NĐ-CP, Luật Việc làm 74/2025/QH15, Luật BVDLCN 91/2025/QH15 + NĐ 356/2025/NĐ-CP.

## Chất lượng công trình & nghiệm thu (30/11/2026)

Vào **Thi công › Chất lượng & nghiệm thu** (tab mới, chọn công trình ở hàng nút trên; tab cũ đổi tên **Phát sinh & biên bản**).

- **Kế hoạch nghiệm thu từng công trình** (5 công trình, 26 điểm): vật liệu đầu vào → mẫu → nhận mặt bằng → công việc → thử nghiệm hiện trường → giai đoạn → hoàn thành. Mỗi điểm có tiêu chí, căn cứ (hồ sơ thiết kế, TCVN 9366-2, TCVN 13331:2025 hệ vách kính, TCVN 7505), ký hiệu điểm dừng **H** (phải có giám sát chủ đầu tư) / chứng kiến **W**. Đầu tab: tỷ lệ đạt ngay lần đầu toàn công ty (94%) và lịch nghiệm thu.
- **Điều kiện tự kiểm trước khi mời**: S1 tầng 3 Lê Quý Đôn mới lắp 6/8 bộ → chưa mời được; thử kín nước chờ công việc trước đạt; kính Low-E chờ về kho; nhận mặt bằng tầng 4 không đạt do ô chờ → nối với phần đo ô chờ của Kỹ thuật.
- **Mời nghiệm thu** (báo trước 24 giờ — ví dụ) → **Ghi kết quả**: Đạt thì ký biên bản, số tự cấp, ghi vào tab Phát sinh & biên bản; Không đạt thì tự lập phiếu khắc phục giao chỉ huy trưởng, hạn 3 ngày → **Đã khắc phục** → mời nghiệm thu lại lần 2 (không tính đạt lần đầu).
- Tình huống có sẵn: mái kính TTTM thử kín nước 25/11 không đạt (rò 2 mối keo spider) → KP-2615-01 → nghiệm thu lại; Yên Thủy cửa sổ tầng 2 đã mời, lịch 01/12.
- **Nghiệm thu hoàn thành, bàn giao** (Điều 24 NĐ 207/2026) — Lan can kính: 5 tồn tại trước bàn giao, danh sách điều kiện (mọi điểm đạt, tồn tại đóng hết, không còn phiếu khắc phục, bản vẽ hoàn công đã ký, CO/CQ). Đủ mới bấm được → ký biên bản → Công nợ tự sinh đợt 3 (25%, hạn 10 ngày) + đợt 4 giữ lại bảo hành; dòng tiền 13 tuần bỏ dòng dự kiến tương ứng; bảo hành tính từ ngày bàn giao.
- Thêm chính sách CL1–CL3 (bảng nay 49 điểm); trợ lý có câu "Nghiệm thu nào sắp tới, cái nào không đạt?"; tóm tắt sáng nhắc phiếu khắc phục và lịch nghiệm thu 2 ngày tới.
- Căn cứ: NĐ 207/2026/NĐ-CP (Điều 22, 24, 26–27, Phụ lục II), Luật Xây dựng 135/2025/QH15, TCVN 13331:2025, TCVN 7505:2005, TCVN 9366-2:2012. Sai số, số mẫu thử, hạn khắc phục: lấy theo hồ sơ thiết kế, hợp đồng — số trong demo là ví dụ.

## Bảo trì công trình sau bàn giao (30/11/2026)

Vào **Bảo hành › Bảo trì sau bàn giao** (nút giữa; 3 nút con: Hợp đồng & lịch bảo trì · Hướng dẫn bảo trì · Lịch sử & báo giá sửa chữa).

- Tách rõ: **bảo hành** = lỗi do Thiên Bình, miễn phí, trong thời hạn; **bảo trì** = hao mòn do sử dụng, làm định kỳ theo hợp đồng dịch vụ có phí.
- **Hợp đồng & lịch**: 2 hợp đồng bảo trì (Văn phòng Kim Mã 2 lần/năm 18,5 tr, nhà phố Cầu Giấy 1 lần/năm 4,68 tr — minh hoạ), lượt tới, người làm, ghi chú thuê gondola. Cơ hội: công trình sắp/đã hết bảo hành khung chưa có hợp đồng (Văn phòng Tây Hồ, gói ví dụ 38,6 tr/năm) → **Chào hợp đồng** tạo cơ hội ở Dự án › Thầu & báo giá.
- **Phiếu bảo trì**: danh mục kiểm tra theo phạm vi hợp đồng (cửa, mặt dựng, lan can), từng mục Đạt / Cần xử lý + ghi chú, khách ký trên điện thoại. Mục cần xử lý → AI soạn báo giá sửa chữa ngoài gói (vật tư + nhân công, gồm VAT; ví dụ Kim Mã 2,53 tr) → kinh doanh duyệt, gửi khách → khách đồng ý thì xếp lịch sửa.
- **Hướng dẫn bảo trì**: chủ đầu tư lập, phê duyệt quy trình bảo trì công trình (Luật Xây dựng 2025 Điều 65; NĐ 207/2026 Điều 34); Thiên Bình bàn giao hướng dẫn bảo trì phần cửa, vách nhôm kính (9 hạng mục, chu kỳ 6/12/24 tháng — ví dụ). AI lập theo hạng mục thực tế của công trình. Hồ sơ hoàn thành công trình ở Văn thư có thêm dòng này (Quốc Oai đang thiếu).
- **Lịch sử bảo trì**: lưu kết quả từng lượt, gửi PDF cho chủ sở hữu làm hồ sơ bảo trì.
- Thêm chính sách BT1–BT3 (bảng nay 52 điểm); trợ lý có câu "Lịch bảo trì công trình sắp tới?"; tóm tắt sáng nhắc lượt bảo trì 10 ngày tới.
- Căn cứ: Luật Xây dựng 135/2025/QH15 (Điều 65), NĐ 207/2026/NĐ-CP (Điều 34, 36, 39), TT 40/2026/TT-BXD (chi phí bảo trì).

## Hồ sơ pháp lý & giấy phép (30/11/2026)

Vào **Biểu mẫu › Pháp lý & giấy phép** (nút thứ ba; 4 nút con: Giấy phép doanh nghiệp · Lịch báo cáo bắt buộc · Chứng chỉ cá nhân, xe · Pháp lý công trình).

- **Giấy phép doanh nghiệp** (9 loại, minh hoạ): đăng ký doanh nghiệp, thông tin năng lực công khai (thay chứng chỉ năng lực tổ chức đã bỏ từ 01/07/2026), hồ sơ PCCC + phương án chữa cháy, bảo hiểm cháy nổ bắt buộc (hết 31/12 → trình phí tái tục qua Hàng chờ duyệt), đăng ký môi trường, hợp đồng chuyển giao chất thải nguy hại, nội quy lao động, nhãn hiệu (chưa đăng ký → AI soạn tờ khai), hợp đồng thuê nhà xưởng.
- **Lịch báo cáo bắt buộc**: báo cáo tình hình thay đổi lao động năm — **hạn 05/12/2026** (AI lập số liệu từ Nhân sự, người phụ trách ký số nộp); tờ khai GTGT, TNCN 20/12; báo cáo an toàn vệ sinh lao động 10/01; báo cáo bảo vệ môi trường 15/01 (nếu thuộc diện); tạm nộp TNDN quý 4 31/01; quyết toán thuế, báo cáo tài chính 31/03.
- **Chứng chỉ cá nhân, xe**: chứng chỉ hành nghề (thiết kế, giám sát — hết 20/02/2027, định giá — chưa có), điều kiện chỉ huy trưởng, giấy phép lái xe; xe: đăng kiểm (XE-01 còn 18 ngày), bảo hiểm trách nhiệm dân sự bắt buộc.
- **Pháp lý công trình**: 6 giấy tờ phải đủ trước khi đưa người vào công trường (hợp đồng, bản sao giấy phép/ miễn phép, thông báo khởi công, bàn giao mặt bằng, bảo hiểm người lao động thi công, bảo hiểm trách nhiệm bên thứ ba). Đồ Sơn thiếu bảo hiểm người lao động trong khi 4 thợ mới sắp vào (nối Tuyển dụng) → **Trình mua bảo hiểm** → duyệt thì đủ; Mái kính TTTM thiếu bảo hiểm bên thứ ba.
- Thêm chính sách PL1–PL3 (bảng nay 55 điểm); trợ lý có câu "Giấy phép, báo cáo nào sắp đến hạn?"; tóm tắt sáng nhắc báo cáo hạn trong 7 ngày và công trình thiếu bảo hiểm.
- Căn cứ: Luật Xây dựng 135/2025/QH15 (Điều 10, 90), NĐ 212/2026, NĐ 67/2023 sửa bởi NĐ 220/2026, Luật PCCC&CNCH 2024 + NĐ 105/2025, 106/2025, 347/2026, Luật BVMT 2020, Bộ luật Lao động 2019. Việc nhà máy có thuộc danh mục bảo hiểm cháy nổ bắt buộc, có thuộc diện báo cáo môi trường: pháp chế xác nhận.

## Đợt 1 phần còn thiếu (30/11/2026): bảo lãnh · thuế & hoá đơn · tiền & ngân hàng · thầu phụ

- **Công nợ › Bảo lãnh**: 9 bảo lãnh tính từ hợp đồng (thực hiện 10%, tạm ứng chỉ khi tạm ứng ≥ 1 tỷ theo NĐ 210/2026, dự thầu gói THCS 1%) — hạn mức, ký quỹ bị giữ, tình trạng. Lan can, Đồ Sơn còn dưới 30 ngày mà chưa xong việc → **Đề nghị gia hạn** (phí qua Hàng chờ duyệt → lệnh chi); Đồ Sơn bảo lãnh tạm ứng đã hết hạn 19/11; Quốc Oai đã bàn giao → **Phát hành bảo lãnh bảo hành** 5% để đòi tiền giữ lại.
- **Công nợ › Thuế & hoá đơn**: GTGT tháng 10, 11 (đầu ra − đầu vào), TNCN, danh sách hoá đơn đầu ra; khoản "Chờ lập hoá đơn" (sinh khi nghiệm thu hoàn thành) → **Lập hoá đơn điện tử** (NĐ 254/2026: lập khi nghiệm thu, bàn giao, không chờ thu tiền); rủi ro thuế: đầu vào chưa khớp 3 bên, trả tiền mặt ≥ 5 tr, ô tô vượt 1,6 tỷ.
- **Công nợ › Tiền & ngân hàng**: 2 tài khoản + 2 quỹ cộng đúng 1,2 tỷ (số dư đầu dòng tiền), ký quỹ bảo lãnh; đối soát sao kê hôm nay (AI gợi ý khớp hoá đơn → **Xác nhận khớp** → công nợ, dòng tiền tính lại; dòng không rõ người nộp treo chờ); lệnh chi tự sinh khi duyệt tạm ứng, phí bảo lãnh, bảo hiểm, sửa máy.
- **Dự án › Thầu phụ & tổ đội**: 4 thầu phụ (giá khoán so với nhân công trong báo giá, % nghiệm thu, người có thẻ an toàn, điểm chất lượng/tiến độ/an toàn); Lan can khoán cao hơn báo giá → nguyên nhân lỗ; đội mới Đồ Sơn → **Soạn hợp đồng khoán** (AI đề xuất ≤ 95% nhân công báo giá) → Hàng chờ duyệt. Lưu ý BHXH với tổ đội làm thường xuyên.
- Chính sách TC12–TC14, TP1 (bảng nay 59 điểm); trợ lý có câu "Bảo lãnh, hoá đơn, tiền về hôm nay?".

## Đợt 2 phần còn thiếu (30/11/2026): tiến độ tổng thể · kế hoạch sản xuất · danh mục & bảng giá · phân quyền & nhật ký

- **Dự án › Tiến độ tổng thể**: biểu đồ 6 tháng, mỗi công trình 4 giai đoạn — kế hoạch theo hợp đồng (nhạt) so với dự báo từ dữ liệu thật (đậm), đỏ là đường găng. Đồ Sơn dự báo trễ 64 ngày (bản vẽ góc vát → lô 2 → lắp), Lê Quý Đôn trễ 14 ngày nếu kính chưa duyệt (giảm khi duyệt mua kính), Lan can 7 ngày. **Báo cáo tuần gửi chủ đầu tư** AI soạn từ nhật ký, có mục đề nghị chủ đầu tư hỗ trợ → Văn thư chờ ký.
- **Sản xuất › Kế hoạch sản xuất**: lịch nhà máy 4 tuần theo hạn xuất xưởng, lệnh bị chặn đỏ, cảnh báo máy cắt phụ hỏng; nhu cầu vật tư = định mức (ví dụ) × khối lượng còn lại − tồn − đang về. Kính Low-E thiếu 319 m² (đề nghị mua 312 m² đang chờ duyệt; duyệt xong còn 7 m² hao hụt) → **Giao lấy báo giá** tạo việc cho vật tư.
- **Kho › Danh mục & bảng giá**: 5 sản phẩm chính, định mức vật tư/m², giá vốn từ giá bình quân thẻ kho + gia công, giá niêm yết = giá vốn × 1,25 (ví dụ). **Áp thông báo tăng giá nhôm +3%** → bảng tự tính lại, AI cảnh báo báo giá đang chào.
- **Cài đặt › Phân quyền theo vai trò** (9 vai trò × 7 nhóm chức năng, Xem/Sửa/Duyệt, bấm ô để đổi; lương chỉ Kế toán + GĐ) và **Nhật ký thao tác** — mọi thao tác trong demo được ghi thật (ai, giờ, làm gì).
- Chính sách SX3, KD1, HT1 (bảng nay 62 điểm); trợ lý có câu "Công trình nào trễ so với hợp đồng?".

## Đợt 3 phần còn thiếu (30/11/2026): cổng khách hàng · họp & giao ban · môi trường & phế liệu · kết nối phần mềm

- **Bảo hành › Cổng khách hàng**: xem trước đúng màn chủ đầu tư thấy trên điện thoại (chọn công trình) — tiến độ, ngày dự kiến xong, bản vẽ chờ ký (**Ký duyệt** trên cổng chạy đúng luồng Kỹ thuật → mở lệnh sản xuất), lịch nghiệm thu, các đợt thanh toán, gửi yêu cầu bảo hành (tạo phiếu ở Bảo hành). Không hiện giá vốn, lãi lỗ, trao đổi nội bộ.
- **Việc › Họp & giao ban**: lịch họp (giao ban tuần, họp công trường Đồ Sơn với chủ đầu tư, họp an toàn nhà máy), biên bản tuần 48 + việc chưa xong; giao ban tuần 49 → **Lập biên bản, giao việc**: AI đề xuất kết luận từ số liệu (gia hạn tiến độ, báo cáo lao động, bảo lãnh, rút hạn mức, giá khoán) → chốt thì việc vào bảng Việc.
- **Sản xuất › Môi trường & phế liệu**: sổ phế liệu nhôm, kính, bao bì, chất thải nguy hại (dầu thải, giẻ dính dầu, vỏ keo); cảnh báo thời gian lưu; **Lập phiếu bán** (xuất hoá đơn, chung dãy số hoá đơn) và **Lập chứng từ chuyển giao** chất thải nguy hại.
- **Cài đặt › Kết nối phần mềm đang dùng**: 7 kết nối cần làm khi triển khai (kế toán, hoá đơn điện tử, ngân hàng, cổng thuế/dịch vụ công/BHXH, Zalo OA + email, bản vẽ, máy chấm công) — dữ liệu trao đổi, tần suất, điều cần Thiên Bình cho biết.
- Sửa lỗi phát hiện khi chạy thử: việc không gắn công trình (từ giao ban, kế hoạch sản xuất) làm màn Việc đứng; số hoá đơn phế liệu và đại lý có thể trùng — nay một dãy số chung.
- Chính sách HO1, MT1, KH4 (bảng nay 65 điểm); trợ lý có câu "Tuần này họp những gì?" (tổng 29 câu).

## Chỉnh giao diện theo góp ý BOSS (30/11/2026)

- **Tài khoản**: bấm ảnh đại diện (góc phải; trên điện thoại ở dòng đầu menu) → hộp nhỏ: đổi ảnh đại diện (cắt vuông, lưu trên máy), thông tin tài khoản (họ tên, chức danh, email, điện thoại — đổi email phải xác nhận mã), đổi mật khẩu (ô có nút hiện/ẩn, kiểm độ mạnh, ≥ 8 ký tự có chữ và số), đăng nhập & bảo mật (xác thực 2 lớp, thiết bị đang đăng nhập), đăng xuất.
- **Thông báo**: chuông hiện số chưa đọc; bấm → hộp thả xuống liệt kê việc cần làm lấy từ dữ liệu thật (chờ duyệt, báo cáo bắt buộc sắp hạn, bảo lãnh, bản vẽ chờ chủ đầu tư, lệnh bị chặn, phiếu khắc phục, thiếu bảo hiểm, hợp đồng lao động hết hạn, sao kê, họp, bảo trì) → bấm một dòng là nhảy đúng màn, đúng tab; có "Đánh dấu đã đọc".
- **Menu** (màn hẹp): đổi từ trang phủ kín, không cuộn được → cửa sổ nhỏ thả xuống dưới nút Menu, 2 cột, tự cuộn nếu dài, bấm ra ngoài là đóng.
- **Nhãn trạng thái** (Đã có biên bản, Sắp tới…): không còn bị kéo cao, chữ nằm giữa khung.

## Phần còn thiếu — rà toàn bộ 30/11/2026

**Cập nhật 30/11/2026: đã làm xong cả 12 phần trong 3 đợt ở các mục trên.** Bảng gốc giữ lại để đối chiếu. Rà theo toàn bộ hoạt động của một công ty nhôm kính (kinh doanh → kỹ thuật → mua → sản xuất → thi công → bàn giao → bảo hành, bảo trì; tài chính; nhân sự; pháp lý; hệ thống), còn thiếu:

| # | Phần | Vì sao cần | Ưu tiên |
|---|---|---|---|
| 1 | **Bảo lãnh ngân hàng** (dự thầu, thực hiện hợp đồng, tạm ứng, bảo hành) | Mỗi hợp đồng có 2–4 bảo lãnh, quá hạn không gia hạn là mất tiền ký quỹ, chủ đầu tư giữ tiền | Cao |
| 2 | **Thuế & hoá đơn điện tử** (lịch kê khai, hoá đơn đầu ra theo đợt, đối chiếu đầu vào) | Hiện chỉ có số ước trong dòng tiền; hoá đơn đợt nghiệm thu đang ghi "chờ lập" | Cao |
| 3 | **Tiền & ngân hàng** (sổ quỹ, tài khoản, đối soát sao kê, uỷ nhiệm chi sau duyệt) | Số dư 1,2 tỷ đang là số ví dụ; duyệt chi chưa ra lệnh chi | Cao |
| 4 | **Thầu phụ, tổ đội khoán** (hồ sơ, hợp đồng khoán, đánh giá, an toàn, quyết toán khoán) | Đội khoán quyết định lãi lỗ (ví dụ Lan can), hiện chỉ là một dòng công nợ | Cao |
| 5 | **Tiến độ tổng thể** (Gantt, đường găng, báo cáo tuần gửi chủ đầu tư) | Hiện có tiến độ theo tầng, chưa thấy việc nào kéo trễ cả công trình | Trung bình |
| 6 | **Kế hoạch sản xuất nhà máy** (lịch máy theo tuần, nhu cầu vật tư từ lệnh) | Có công suất từng công đoạn nhưng chưa xếp lịch, chưa tự tính vật tư cần mua | Trung bình |
| 7 | **Danh mục sản phẩm & bảng giá niêm yết** (hệ nhôm, kính, phụ kiện; giá nhà cung cấp đổi → báo giá đổi) | Báo giá đang lấy đơn giá cố định | Trung bình |
| 8 | **Phân quyền chi tiết & nhật ký thao tác** (ai xem, sửa, duyệt gì) | Bắt buộc khi dùng thật; dữ liệu cá nhân, tiền | Trung bình |
| 9 | **Cổng chủ đầu tư, khách hàng** (xem tiến độ, ký nghiệm thu, gửi yêu cầu bảo hành) | Giảm gọi điện, ký biên bản nhanh hơn | Thấp |
| 10 | **Họp & giao ban** (lịch họp, biên bản, việc giao từ cuộc họp) | Có bản tóm tắt giao ban AI, chưa có biên bản, theo dõi việc | Thấp |
| 11 | **Môi trường vận hành** (sổ chất thải, bán phế liệu nhôm, chứng từ chuyển giao) | Phần giấy phép đã có; phần ghi chép hằng tháng chưa có | Thấp |
| 12 | **Kết nối phần mềm ngoài** (kế toán, hoá đơn, ngân hàng, Zalo) | Cần biết Thiên Bình đang dùng phần mềm nào | Làm khi triển khai thật |

## Chuẩn bị trình bày (30/11/2026)

- **Tổng quan** có thêm "Bức tranh điều hành" (8 ô bấm tới đúng chỗ: lợi nhuận dự báo, quyết toán, lệnh bị chặn, kiểm định/đăng kiểm, an toàn, chăm sóc khách, văn bản quá hạn, chính sách chờ duyệt) và tóm tắt sáng bổ sung cảnh báo từ các phần mới.
- **Cài đặt › Chính sách, điều kiện chờ Thiên Bình duyệt**: 28 điểm đang là số ví dụ, gom theo nhóm, nút Duyệt / Sửa, in danh sách.
- "Hôm nay" của demo chuyển sang thứ Hai 30/11/2026 (tuần 49) cho khớp ngày thao tác; giờ lái xe tính lại theo tuần 49.
- Rà chéo: 380 màn (mọi mục × tab × 5 đơn vị × từng dự án) + 17 câu hỏi trợ lý không lỗi, không tràn ngang; 30 phép đối chiếu số liệu giữa các phần đều khớp.
- Kịch bản trình bày 20 phút: `KICH-BAN-TRINH-BAY.md` (cùng thư mục).
