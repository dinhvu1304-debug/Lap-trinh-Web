# Data Manifest Draft – AI-02
- Phiên bản manifest: v0.1-draft (G0)
- Chính sách bảo mật: Không chứa PII, tài liệu khách hàng, secret, dump DB.

## 1. Danh mục nguồn (Candidate Inventory)
- `knowledge_articles`: [nguồn/đường dẫn], license/quyền, trường `version`, `effective_from`, `effective_to`, `acl_scope`.
- `resolved_cases`: [nguồn/đường dẫn], quy tắc ẩn danh/lọc quyền, trạng thái hiệu lực.

## 2. Quy tắc lọc trước khi truy xuất (ACL & Version)
- Chỉ lấy bản ghi còn hiệu lực và thỏa mãn quyền đọc của người dùng tại thời điểm truy vấn/áp dụng.
- Ghi nhận checksum (SHA-256) của bản chụp dữ liệu khi khóa snapshot cho G1.

## 3. Dữ liệu loại trừ (Exclusions)
- Tài liệu hết hiệu lực/bị thu hồi nếu không nằm trong slice kiểm thử `stale_doc`.
- Bản ghi thiếu quyền đọc hoặc vi phạm phạm vi tenant/khách hàng.
