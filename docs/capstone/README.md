# Đồ án tốt nghiệp: đề xuất đề tài

**Cập nhật**: 2026-12-03 · **Trạng thái**: bản nháp, chưa đăng ký, chưa có giảng viên hướng dẫn

Thư mục này chứa đề xuất đề tài đồ án tốt nghiệp, phát triển tiếp từ MMA-TMS sau môn WDP301. Nội dung để chép vào đơn *Capstone Project Register* nằm ở [CAPSTONE-REGISTER-DRAFT.md](./CAPSTONE-REGISTER-DRAFT.md) (tiếng Anh, đúng thứ tự mục của đơn). File này dành cho nhóm: vì sao chọn hướng này, phần nào dùng lại, phần nào mới, rủi ro và việc cần làm trước khi nộp.

## Đã chốt

| Ngày | Nội dung | Người quyết |
| --- | --- | --- |
| 03/12/2026 | Hướng đề tài: **giải đấu liên CLB**. Thêm ban tổ chức giải và các vai trò ở giải (cân, bác sĩ, trọng tài, giám khảo); hồ sơ võ sĩ và đình chỉ dùng chung giữa các CLB và ban tổ chức. Fight Camp của WDP thành một module | Dan |
| 03/12/2026 | Thành viên: Dan, Ken, Fon, Khang. Hoàng Anh không tham gia (đi trước một kỳ). Vai trò của Khang chưa chốt | Dan |
| 03/12/2026 | Viết theo mẫu đơn Capstone Project Register của khoa (mẫu tham khảo: đơn FA26SE294 đã duyệt; chỉ lấy cấu trúc) | Dan |

## Vì sao chọn hướng giải đấu liên CLB

1. **Khác hẳn sản phẩm WDP.** WDP giải bài toán trong một CLB. Đồ án tốt nghiệp giải bài toán giữa nhiều tổ chức: thêm vai trò mới (ban tổ chức, quan chức giải, khán giả), dữ liệu nhiều tổ chức và hồ sơ dùng chung. Hội đồng dễ thấy phần mới.
2. **Dùng được phần nghiệp vụ đã nghiên cứu kỹ.** Ruleset theo giải, cân chính thức, hồ sơ y tế, đình chỉ sau KO và tập lại theo bậc đều đã có nguồn ([Nghiên cứu nghiệp vụ](../FIGHT-CAMP-DOMAIN-RESEARCH.md)). Phần mới dựa trên nền đó thay vì bắt đầu lại.
3. **Có điểm kỹ thuật để bảo vệ:** ghép cặp theo ràng buộc, cập nhật kết quả thời gian thực, app mobile chạy offline khi cân và chấm điểm, phân quyền theo tổ chức, quản lý sự đồng ý theo Luật Bảo vệ dữ liệu cá nhân 2025. Không phụ thuộc độ chính xác của AI.

## Phần dùng lại và phần mới

Bảng này để trả lời câu hỏi chắc chắn sẽ gặp ở hội đồng: "đề tài này đã làm ở môn trước chưa?". Mục 4 của đơn cũng nói rõ điều này.

| Phần | Ở WDP301 (dùng lại) | Ở đồ án tốt nghiệp (mới) |
| --- | --- | --- |
| Tổ chức | Một CLB, không tách dữ liệu | Nhiều CLB và nhiều ban tổ chức, tách dữ liệu theo tổ chức, duyệt tài khoản tổ chức |
| Võ sĩ | Hồ sơ trong một CLB | Một danh tính dùng chung, chuyển CLB, thẻ QR, quản lý sự đồng ý |
| Bộ luật | Preset VMMAF 2021, AIBA, "Tự nhập" cho từng trận | Thư viện ruleset có phiên bản; ban tổ chức công bố điều lệ riêng của giải |
| Trận và camp | Trận đơn, camp, cân hằng ngày, checklist hồ sơ, Cổng 1 | Trận sinh ra từ giải; camp tự tạo theo ngày cân và ngày thi của giải |
| Giải đấu | Không có (giải nhiều trận nằm ngoài phạm vi WDP) | Giải nhiều ngày, hạng mục thi đấu, đăng ký, lệ phí, kiểm tra điều kiện tự động |
| Ghép cặp | Không có | Gợi ý cặp đấu theo cân, kinh nghiệm, tuổi, khác CLB; nhánh đấu loại trực tiếp |
| Cân chính thức | HLV ghi số cân thực tế | Quan chức cân quét QR, ghi nhiều lần cân, chạy offline, xử lý trượt cân |
| Thi đấu | HLV ghi kết quả và ghi theo hiệp | Giám khảo chấm 10 điểm từng hiệp, trọng tài ghi cách kết thúc, hệ thống tính kết quả, khoá điểm |
| Y tế và đình chỉ | Đình chỉ trong một CLB, Cổng 2, tập lại theo bậc | Bác sĩ ở giải khám trước và sau trận; đình chỉ vào hồ sơ dùng chung, ban tổ chức khác thấy được |
| Kênh | Web, web cho điện thoại | App React Native/Expo (đã dựng khung, đóng băng ở WDP), cổng công khai cho khán giả |
| AI video | Worker YOLOv8-Pose, demo ở WDP | Không đưa vào phần mới. Nếu trình bày thì ghi là phần dùng lại |

## Mức ưu tiên

Đơn liệt kê đủ chức năng. Khi giảng viên hướng dẫn yêu cầu thu hẹp, cắt theo thứ tự từ dưới lên.

| Mức | Chức năng |
| --- | --- |
| **Bắt buộc** | Tổ chức và phân quyền; danh tính võ sĩ và sự đồng ý; tạo giải, hạng mục, đăng ký, kiểm tra điều kiện; ghép cặp và thứ tự trận; cân chính thức; khám trước và sau trận; ghi kết quả; đình chỉ dùng chung; nối với Fight Camp |
| **Nên có** | Chấm điểm của giám khảo; app mobile cho võ sĩ và quan chức cân; cổng công khai với kết quả trực tiếp; thanh toán lệ phí; thông báo đẩy |
| **Nếu kịp** | Nhánh đấu loại trực tiếp; chạy offline có đồng bộ; chuyển CLB; xuất báo cáo PDF/Excel; giao diện tiếng Anh |

## Chia việc đề xuất

Chưa chốt. Viết ra để nhóm bàn, nhất là chỗ trống frontend sau khi Hoàng Anh rời nhóm.

| Người | Phần đề xuất |
| --- | --- |
| Dan (nhóm trưởng, backend) | WP1, WP2: kiến trúc, tổ chức, danh tính, sự đồng ý, ruleset; WP7: hồ sơ dùng chung và đình chỉ |
| Ken (backend) | WP4, WP5, WP6: giải, đăng ký, thanh toán, ghép cặp, nhánh đấu, cân, chấm điểm, kết quả thời gian thực |
| Fon (mobile) | WP8: app React Native/Expo cho võ sĩ, quan chức cân, giám khảo; đồng bộ offline |
| Khang (chưa chốt) | Nếu nhận frontend: WP3, WP9 phía web (màn ban tổ chức, cổng công khai, màn CLB) |

Nếu Khang không làm frontend, nhóm không còn ai chuyên web trong khi phần mới có nhiều màn nhất là màn ban tổ chức. Cần chốt trước khi gặp giảng viên.

## Rủi ro

| Rủi ro | Hệ quả | Cách xử lý |
| --- | --- | --- |
| Quy định về dùng lại sản phẩm của môn trước | Hội đồng có thể không duyệt nếu coi là đề tài cũ | Hỏi giảng viên hướng dẫn hoặc bộ môn **trước khi nộp**; giữ mục 4 của đơn nói rõ phần dùng lại và phần mới |
| Phạm vi lớn cho 4 người (đơn mẫu có 5 người) | Không làm xong | Bảng mức ưu tiên ở trên; chốt mức "Bắt buộc" với giảng viên ngay buổi đầu |
| Không có ban tổ chức thật để xác nhận nghiệp vụ | Luồng giải đấu dựa trên giả định | Dùng luật VMMAF 2021 đã đọc toàn văn; thử phỏng vấn ban tổ chức một giải phong trào hoặc giải sinh viên trong kỳ phân tích yêu cầu |
| Dữ liệu sức khỏe dùng chung giữa các tổ chức | Vướng Luật 91/2025/QH15 nếu dùng dữ liệu thật | Chỉ dùng dữ liệu giả; thiết kế sự đồng ý và tối thiểu hoá dữ liệu ngay từ đầu ([Nghiên cứu §8](../FIGHT-CAMP-DOMAIN-RESEARCH.md#8-bảo-vệ-dữ-liệu-cá-nhân)) |
| Chỗ trống frontend | Màn ban tổ chức và cổng công khai chậm | Chốt vai trò Khang; dùng lại khung UI và component của web hiện có |

## Việc cần làm trước khi nộp

- [ ] Chốt vai trò của Khang.
- [ ] Hỏi giảng viên dự định mời hướng dẫn (hoặc bộ môn) về việc phát triển tiếp sản phẩm của WDP301.
- [ ] Điền lớp, thời gian, họ tên đầy đủ, mã sinh viên, số điện thoại, email của 4 người, chọn nhóm trưởng.
- [x] Chép nội dung vào file mẫu của khoa: `docs/capstone/Capstone-Register-draft.docx` trên máy Dan. Repo bỏ qua file `.docx` (`.gitignore`), nên file không có trên git; gửi cho nhóm qua kênh khác. Các ô tô vàng là chỗ còn phải điền; ô lớp, mã sinh viên, điện thoại, email và giảng viên để trống. Sửa nội dung thì sửa cả bản `.md` để hai bản khớp nhau.
- [ ] Sau buổi gặp giảng viên: ghi các thay đổi phạm vi vào bảng "Đã chốt" ở trên.

## Câu hỏi cho giảng viên hướng dẫn

1. Đề tài phát triển tiếp sản phẩm của WDP301 có được chấp nhận không, và cần trình bày phần dùng lại thế nào?
2. Phạm vi hiện tại có quá lớn cho nhóm 4 người không? Nếu cần cắt, thầy/cô muốn giữ phần nào?
3. Có nên giữ app mobile trong phạm vi, hay tập trung web responsive?
4. Có yêu cầu gì về hạ tầng (CI/CD, giám sát, triển khai) như các đề tài khác của khoa không?
