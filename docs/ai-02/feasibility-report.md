# AI-02 Feasibility Report (Gate G0 – Tuần 1)
- Phụ trách: Vũ Đại Đỉnh (AI Engineer 02 – Solution Retrieval)
- Phạm vi liên kết: Helpdesk MF-03 (hỗ trợ kỹ thuật viên truy xuất Top-5 tài liệu/case liên quan)

## 1. Tóm tắt kiến trúc & ranh giới an toàn
- AI-02 chỉ trả về danh sách gợi ý Top-5 kèm nguồn, phiên bản, đoạn trích (snippet) và cờ `insufficient_evidence`.
- Không tự gửi câu trả lời cho khách hàng, không tự đóng ticket.
- Chạy nội bộ (local-only), không gọi API bên thứ ba cho embedding, rerank, đánh giá hay fallback.

## 2. Rà soát nguồn dữ liệu & hạ tầng hiện có
- Nguồn ứng viên dự kiến: `Modules/Knowledge`, `Modules/Documents`, và resolved cases từ `Modules/Helpdesk`.
- Hạ tầng tham chiếu: `Modules/AI` (kiểm tra tái sử dụng `Retriever`, `VectorStore`, `Ollama`, tránh tạo bảng/service trùng).

## 3. Đối chiếu Data Floor (AI_REQUIREMENTS_STANDARD.md)
| Tiêu chí | Yêu cầu sàn | Thực tế hiện tại | Trạng thái |
| --- | --- | --- | --- |
| Contexts | 500 (test >= 100) | [Cần điền] | Pending G0 |
| Candidate objects | 2.000 | [Cần điền] | Pending G0 |
| Labeled pairs | 5.000 | [Cần điền] | Pending G0 |
| Hard negatives | >= 30% | [Cần điền] | Pending G0 |

## 4. Rủi ro & câu hỏi cần chốt với nhóm
- Hợp đồng `ai_run` / `suggestion`, version freshness và ACL filter (chốt với Quân).
- Cách hiển thị Top-5, lý do reject/override và cờ `insufficient_evidence` trên UI (chốt với Quang).
- Phương án xử lý nếu thiếu dữ liệu đạt floor (xin ngoại lệ trước train theo Gate G0).
