# Helpdesk Tuần 1 (G0) – Võ Vinh Quang

Prototype theo phân công Tuần 1 của phân hệ Helpdesk, đối chiếu mục 5, 6 và 12 của [yêu cầu Helpdesk](../../../Modules/Helpdesk/REQUIREMENTS.md).

| Luồng | Yêu cầu và tiêu chí | Nội dung đã làm |
| --- | --- | --- |
| HLP-MF-03 | HLP-FR-03, HLP-AC-03 | Danh sách, chi tiết ticket, timeline, gửi phản hồi công khai và ghi chú nội bộ. Vai trò khách hàng A chỉ xem ticket A và nội dung công khai trong demo. |
| HLP-MF-04 | HLP-FR-04, HLP-AC-04 | Hiển thị hai đồng hồ SLA giả lập. Gửi yêu cầu bổ sung chuyển ticket sang Chờ khách. Phản hồi của khách đưa ticket về Đang xử lý. |
| HLP-MF-05 | HLP-FR-05, HLP-AC-05 | Giải quyết, đóng, phản hồi chưa đạt và mở lại. Yêu cầu nhập kết quả hoặc lý do, giữ mã ticket và timeline trong phiên demo. |

## Cách chạy và trình bày

1. Mở [index.html](index.html) bằng trình duyệt. Có thể chỉnh sửa file trong VS Code. Không cần cài gói hoặc chạy máy chủ.
2. Chọn **HD-001** dưới vai trò **Nhân viên**, gửi một ghi chú nội bộ rồi chuyển sang **Khách hàng A** để đối chiếu timeline.
3. Chuyển lại **Nhân viên**, gửi **Yêu cầu khách bổ sung** và xem SLA giải quyết ở trạng thái tạm dừng. Chuyển sang **Khách hàng A** và gửi phản hồi để đưa ticket về **Đang xử lý**.
4. Dùng vai trò **Nhân viên** để nhập kết quả giải quyết, sau đó nhập lý do đóng. Mở lại cùng ticket và kiểm tra lịch sử dưới vai trò nhân viên.
5. Tải lại trang để khôi phục dữ liệu demo.

## Kiểm tra và nội dung chờ xác nhận

- Đã kiểm tra logic JavaScript cho lọc ticket, phân biệt nội dung công khai/nội bộ, yêu cầu bổ sung, quay lại xử lý và chuỗi giải quyết, đóng, mở lại.
- Bản G0 chạy trên trình duyệt với dữ liệu giả lập. Quyền theo vai trò chỉ dùng để minh họa giao diện. Hệ thống thật cần API, lưu trữ và kiểm tra quyền phía máy chủ.
<<<<<<< Updated upstream
- Các mốc SLA trên màn hình là dữ liệu minh họa. Lịch làm việc, điều kiện pause/resume, escalation, quyền đóng và cửa sổ mở lại cần được nhóm xác nhận trước khi đưa vào nghiệp vụ.
=======
- Các mốc SLA trên màn hình là dữ liệu minh họa, chưa được tính từ baseline nhóm ghi trong [CUSTOMIZATION.md](../../../Modules/Helpdesk/CUSTOMIZATION.md). Baseline giờ làm việc, targets, pause/escalation và cửa sổ reopen đã được ghi nhận tại tài liệu G0; các chi tiết còn mở vẫn cần chốt trước khi triển khai nghiệp vụ thật.
>>>>>>> Stashed changes
