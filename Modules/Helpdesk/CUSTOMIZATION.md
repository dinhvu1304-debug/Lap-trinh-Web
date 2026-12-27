# Khai báo custom Helpdesk

- **Mã thay đổi / người phụ trách:** G0 Helpdesk / Nguyễn Văn Quân (nhóm trưởng, backend lead, system integration).
- **Trạng thái:** Hồ sơ thiết kế G0 do TV1 chuẩn bị để nhóm review/nộp; baseline của sáu chủ đề policy được ghi theo xác nhận nhóm ngày 27/12/2026, trong đó phạm vi reopen còn một phần OPEN. Biên bản chính thức chưa đính kèm. ERD/API là thiết kế logic, chưa phải migration hoặc API đã triển khai.
- **FR, MF, AC liên quan:** HLP-FR-01..07, HLP-MF-01..07, HLP-AC-01..07; chi tiết tại [REQUIREMENTS.md](REQUIREMENTS.md).
- **Phần mềm tham khảo:** Odoo 18 Helpdesk, theo registry và giới hạn tại mục 11 của [REQUIREMENTS.md](REQUIREMENTS.md). Nguồn tham khảo không được dùng để tự suy ra policy còn thiếu.
- **Vai trò, permission, phạm vi doanh nghiệp/bản ghi:** Ma trận bên dưới; quyền chi tiết và phạm vi record còn cần nhóm/chủ nghiệp vụ phê duyệt.
- **Bảng dữ liệu, khóa, trạng thái, unique/index, dữ liệu gốc thuộc module nào:** ERD và Data Dictionary logic bên dưới; chưa phải schema vật lý/migration.
- **Migration mới, chuyển đổi dữ liệu cũ, phục hồi và tương thích phiên bản:** Chưa tạo. Chỉ thiết kế migration sau khi ERD, quyền và policy được duyệt.
- **Service, event/job, queue, timeout, retry, idempotency:** Hợp đồng draft bên dưới; thời hạn/retry cụ thể cần cấu hình và kiểm thử ở các gate sau.
- **Config/env mới, giá trị mặc định; không ghi secret:** Chưa chốt.
- **Module/API nội bộ phụ thuộc; hợp đồng tích hợp:** Users là danh tính dùng chung; CRM là nguồn tham chiếu customer/service; Documents là nguồn/lưu trữ tài liệu nếu được nhóm xác nhận; AI là dịch vụ gợi ý, không sở hữu trạng thái nghiệp vụ. Tích hợp chỉ được coi là sẵn sàng khi hợp đồng và quyền được bên sở hữu duyệt.
- **Kiểm tra ánh xạ từng AC, dữ liệu kiểm tra và kết quả:** Ma trận truy vết bên dưới; kết quả kiểm thử chưa có vì chưa triển khai Ticket Core.
- **Cách triển khai, smoke test và khôi phục:** Chưa áp dụng; lập runbook và kiểm tra clean-checkout ở G4.
- **Nếu có AI:** Hai task HLP-AI-01 và HLP-AI-02 có hợp đồng tại [ai_contract.json](Examples/ai_contract.json); Quân phụ trách hợp đồng tích hợp, ACL/version và job lifecycle. Model, checkpoint, baseline/ablation và kết quả do thành viên AI bàn giao; hiện chưa được triển khai.
- **Người review / Leader tích hợp / PR:** Người duyệt cụ thể cần ghi theo biên bản. Quân điều phối review và tích hợp theo [CUSTOMIZATION_GUIDE.md](../../CUSTOMIZATION_GUIDE.md). PR chưa tạo.

## 1. Phạm vi và hiện trạng

Phạm vi thiết kế gồm năm luồng nghiệp vụ Helpdesk và hai luồng AI theo các yêu cầu HLP-FR/MF/AC. Quân chịu trách nhiệm thiết kế dữ liệu/backend dùng chung, truy vết yêu cầu, bảo vệ quyền phía server, hợp đồng tích hợp và kiểm soát thay đổi. Quang sở hữu workflow/UI; Chiến sở hữu AI-01; Đỉnh sở hữu AI-02.

Hiện tại module có route và vùng ví dụ `training_*` để minh họa workflow/queue. Ví dụ đó không phải ticket thật, không thay thế migration nghiệp vụ, API contract đã duyệt hay bằng chứng nghiệm thu. Không đổi tên hoặc tái sử dụng bảng ví dụ làm dữ liệu sản phẩm.

## 2. Ma trận truy vết FR–MF–AC

| FR | Main flow / AC | Ràng buộc và tình huống nghiệm thu cần bao phủ | Phối hợp |
| --- | --- | --- | --- |
| HLP-FR-01 | HLP-MF-01 / HLP-AC-01 | Ticket có mã và thời điểm nhận; kiểm tra dữ liệu bắt buộc, customer/service reference, file và trùng nguồn. Người yêu cầu chỉ đọc ticket thuộc phạm vi được phép; file không hợp lệ không làm mất phần nội dung hợp lệ. | Quân + Quang; Chiến cung cấp phân loại dạng đề xuất, không tự áp dụng policy. |
| HLP-FR-02 | HLP-MF-02 / HLP-AC-02 | Assignment phải có lịch sử người đổi/thời điểm; kiểm tra quyền, tải/khả dụng và hai thao tác phân công đồng thời. Manual override có lý do; lỗi AI không được làm mất queue. | Quân + Quang; Chiến chỉ đề xuất queue. |
| HLP-FR-03 | HLP-MF-03 / HLP-AC-03 | Lưu trao đổi và attachment theo ACL; kiểm tra private note không xuất hiện trong response, email, export hoặc job dành cho khách; nguồn tri thức phải còn quyền đọc. | Quân + Quang; Đỉnh cung cấp tham chiếu lời giải, không gửi thay nhân viên. |
| HLP-FR-04 | HLP-MF-04 / HLP-AC-04 | Lưu SLA/policy version, các mốc tính và lịch sử pause/resume/escalation. Kiểm thử qua giờ làm việc/ngày nghỉ và retry không phát cảnh báo trùng theo policy đã duyệt. | Quân + Quang; baseline lịch, target và escalation được nhóm xác nhận; chi tiết vận hành còn lại theo mục 3. |
| HLP-FR-05 | HLP-MF-05 / HLP-AC-05 | Ghi resolution, close/reopen reason và lịch sử; mở lại giữ nguyên lịch sử giải pháp/SLA. Kiểm thử phản hồi không đồng ý và yêu cầu mới không liên quan. | Quân + Quang; cửa sổ reopen 5 ngày làm việc được xác nhận; actor/trạng thái/SLA cycle cần hoàn thiện theo mục 3. |
| HLP-FR-06 | HLP-MF-06 / HLP-AC-06 | AI-01 chỉ tạo đề xuất có input snapshot/version; người có quyền xác nhận. Kiểm tra accept/reject/abstain, stale result, ACL, timeout/retry và model down. | Quân tích hợp; Chiến bàn giao model/API/evidence. |
| HLP-FR-07 | HLP-MF-07 / HLP-AC-07 | AI-02 chỉ tìm trong candidate đã lọc ACL/phiên bản; trả Top-5 cùng nguồn/phiên bản/snippet hoặc insufficient evidence. Không tự gửi câu trả lời hoặc đóng ticket. | Quân tích hợp; Đỉnh bàn giao model/API/evidence. |

Các luồng AI dùng hợp đồng dữ liệu và tiêu chí riêng tại mục 13 của `REQUIREMENTS.md` và `Examples/ai_contract.json`; bảng này không thay thế test matrix AI.

## 3. Quyết định G0 được nhóm xác nhận

TV1 xác nhận nhóm đã duyệt baseline dưới đây ngày 27/12/2026. Biên bản họp/tên từng người duyệt chưa được đính kèm; lưu lại biên bản chính thức để làm bằng chứng khi nộp. Nội dung ghi là đã duyệt chỉ bao gồm các giá trị được nêu rõ; phần chưa nêu vẫn là open issue, không tự suy diễn.

| Quyết định | Baseline nghiệp vụ | Ảnh hưởng thiết kế | Trạng thái / bằng chứng |
| --- | --- | --- | --- |
| Ticket Taxonomy | Versioned, multi-label; queue riêng; nhãn và quy tắc AI ở mục 3.1. | Category/label records, validation, lịch sử nhãn và schema AI-01. | APPROVED theo xác nhận TV1 ngày 2026-12-27; biên bản chính thức chưa đính kèm |
| SLA Calendar | Calendar và response/resolution targets P1–P4 tại mục 3.1. | Cách tính deadline, lưu policy version và test ranh giới thời gian. | APPROVED theo xác nhận TV1 ngày 2026-12-27; biên bản chính thức chưa đính kèm |
| Pause & Escalation | `Waiting for requester` pause/resume và mốc 50/80/100 tại mục 3.1. | SLA event history, job schedule, chống gửi trùng và quyền xử lý. | APPROVED theo xác nhận TV1 ngày 2026-12-27; biên bản chính thức chưa đính kèm |
| Priority | Definitions P1–P4, nhân viên đặt, team lead override; AI chỉ đề xuất (mục 3.1). | Trường priority, quyền cập nhật, queue và policy SLA. AI không tự quyết định. | APPROVED theo xác nhận TV1 ngày 2026-12-27; biên bản chính thức chưa đính kèm |
| Private Note | Requester bị cấm; support/team lead cùng phạm vi đọc/ghi; hạn chế channel theo mục 3.1. | ACL backend, API serialization, email, file/export và background jobs. | APPROVED theo xác nhận TV1 ngày 2026-12-27; biên bản chính thức chưa đính kèm |
| Reopen Policy | Cùng ticket trong 5 ngày làm việc, có lý do; phần phạm vi còn lại ghi ở mục 3.1. | State transition, reason, lịch sử và SLA instance mới/tiếp tục. | APPROVED một phần theo xác nhận TV1 ngày 2026-12-27; phần còn lại OPEN |

Các quyết định trên được ghi từ xác nhận của TV1 về kết quả nhóm, không thay thế biên bản chính thức. Trước khi tuyên bố G0 được nhóm nghiệm thu, đính kèm biên bản và danh sách người duyệt. Nguồn tham khảo phần mềm không tự phê duyệt thay nhóm.

### 3.1. Baseline nhóm đã xác nhận

Các giá trị dưới đây được ghi theo xác nhận của TV1 rằng nhóm đã duyệt chúng ngày 27/12/2026. Biên bản chính thức chưa đính kèm. Baseline giờ/ngưỡng này chỉ phục vụ đồ án, không phải cam kết dịch vụ thực tế. Phần ghi OPEN là chi tiết triển khai chưa được quyết định; không tự suy diễn thành policy.

| Quyết định | Baseline đã xác nhận | Chi tiết còn OPEN | Ca kiểm thử nghiệm thu tối thiểu |
| --- | --- | --- | --- |
| Ticket Taxonomy | Taxonomy có version và hỗ trợ nhiều nhãn; queue là trường riêng. Nhãn: `Access & permissions`, `Incident/bug`, `Data issue`, `Configuration/service request`, `How-to`, `Other/unknown`. AI chỉ đề xuất; người có quyền xác nhận. | Định nghĩa chi tiết/ranh giới giữa nhãn; owner được quyền phát hành version; mapping nhãn sang queue. | Lưu nhãn đúng version; từ chối nhãn ngoài taxonomy; `Other/unknown` tạo review; kết quả AI theo taxonomy version cũ bị chặn hoặc yêu cầu đánh giá lại. |
| SLA Calendar | Múi giờ `Asia/Ho_Chi_Minh`; thứ Hai–thứ Sáu, 08:00–12:00 và 13:00–17:00; cuối tuần/ngày lễ không tính giờ SLA. Ticket ngoài giờ bắt đầu tính ở phiên làm việc kế tiếp. Mục tiêu theo giờ làm việc, theo thứ tự phản hồi/giải quyết: P1 1h/8h; P2 4h/16h; P3 8h/40h; P4 16h/80h. Không có trực 24/7. | Nguồn và owner cập nhật ngày lễ; sự kiện chính xác start/stop response và resolution clock; hiệu lực policy mới với ticket đang mở. | Kiểm thử giờ mở cửa, nghỉ trưa, cuối tuần/ngày lễ và ticket ngoài giờ; kiểm tra ranh giới targets P1–P4; xác nhận tính giờ theo lịch chứ không theo elapsed time. |
| Pause & Escalation | Pause tại `Waiting for requester` sau public request; resume khi requester public reply. Không pause vì xử lý nội bộ hoặc ngoài giờ; thời gian ngoài lịch đã bị loại khỏi business-hours clock. Cảnh báo ở 50% cho assignee, 80% cho team lead, 100% ghi breach và báo team lead; không tự reassignment; retry không gửi trùng. | Có pause khi chờ bên thứ ba không; recipient/fallback cụ thể; xử lý nhiều yêu cầu thông tin liên tiếp và SLA khi reopen. | Chờ requester pause; private note/internal wait không pause; public reply resume; kiểm tra đúng 50/80/100%; retry không gửi trùng; breach không tự đổi assignee. |
| Priority | P1 Critical: luồng trọng yếu ngừng, ảnh hưởng nhiều người, không có workaround. P2 High: chức năng quan trọng lỗi, tác động đáng kể, workaround hạn chế. P3 Normal: tác động giới hạn, có workaround. P4 Low: hỏi đáp/yêu cầu nhỏ, không chặn công việc. Nhân viên hỗ trợ đặt; team lead override có lý do; AI chỉ đề xuất. SLA dùng targets P1–P4 ở hàng SLA Calendar. | Quy tắc tie-break impact/urgency; queue mapping; SLA behavior khi priority đổi trên ticket đang mở. | Kiểm thử ca đại diện từng mức; từ chối mức ngoài danh sách; requester/AI không tự ghi priority; override lưu actor/lý do; xác minh SLA/version không mất lịch sử. |
| Private Note | Requester không đọc/ghi. Support agent thuộc team/queue của ticket và team lead cùng phạm vi đọc/ghi. Attachment kế thừa visibility. Không xuất qua customer response, email hoặc export; AI chỉ được đọc nếu ACL và mục đích cụ thể được duyệt. | Quy tắc sửa/xóa và retention; chi tiết xác định team scope; AI-specific approval. | Thử giao diện, URL/API, attachment, email/export/job; requester và agent ngoài phạm vi không thấy note; thu hồi ACL trước job thì không trả kết quả có note. |
| Reopen Policy | Cùng vấn đề reopen trên ticket cũ trong 5 ngày làm việc, bắt buộc lý do. | Actor/trạng thái được reopen; mốc bắt đầu tính 5 ngày; SLA sau reopen; xử lý yêu cầu quá cửa sổ. | Reopen trong biên 5 ngày giữ ticket/history; thiếu lý do bị từ chối; test đúng ranh giới 5 ngày; không ghi đè SLA/resolution cũ. |

**Quy tắc baseline:** các giá trị được nhóm xác nhận nằm ở mục 3.1. Chi tiết tại cột OPEN chưa được quyết định và không được suy ra từ baseline; chốt chúng trước khi khóa phần ERD/API có liên quan. Bổ sung biên bản chính thức, người duyệt và test ID trước nghiệm thu.

| Test ID dự kiến | Policy | Kiểm chứng chính | Trạng thái |
|---|---|---|---|
| G0-POL-01 | Taxonomy | Multi-label đúng version; queue độc lập; AI không tự xác nhận nhãn. | Chưa chạy |
| G0-POL-02 | SLA Calendar | Tính business-hours qua giờ mở cửa/nghỉ trưa/cuối tuần/ngày lễ theo policy version. | Chưa chạy |
| G0-POL-03 | Pause/Escalation | Pause/resume đúng trigger; mốc 50/80/100 đúng recipient; retry không gửi trùng. | Chưa chạy |
| G0-POL-04 | Priority | P1–P4 validation; chỉ actor được phép đặt/override; AI không tự đổi. | Chưa chạy |
| G0-POL-05 | Private Note | Requester không đọc được qua API/URL/attachment/email/export; ACL recheck trước job. | Chưa chạy |
| G0-POL-06 | Reopen | Reopen trong cửa sổ 5 ngày có lý do, giữ lịch sử cũ; các chi tiết OPEN được test sau khi chốt. | Chưa chạy |

### 3.2. Nội dung đã xác định từ yêu cầu hiện có

Bảng này trích các ràng buộc đã có trong [REQUIREMENTS.md](REQUIREMENTS.md) và hợp đồng Helpdesk hiện tại. Đây là căn cứ để giữ nhất quán; không thay cho các lựa chọn nghiệp vụ cụ thể mà nhóm phải ghi ở mục 3.

| Quyết định | Ràng buộc đã có | Nhóm vẫn cần ghi rõ |
| --- | --- | --- |
| Ticket Taxonomy | HLP-AI-01 đa nhãn, taxonomy có version, queue riêng và người có quyền xác nhận; nhãn baseline tại mục 3.1. | Định nghĩa/ranh giới nhãn, taxonomy owner và quy trình phát hành version. |
| SLA Calendar | Lịch `Asia/Ho_Chi_Minh`, giờ làm việc và P1–P4 targets tại mục 3.1; cuối tuần/ngày lễ không tính giờ. | Holiday source/owner, chính xác start/stop từng clock, policy update trên ticket đang mở. |
| Pause & Escalation | Pause ở `Waiting for requester` sau public request; resume khi requester public reply; 50/80/100 theo mục 3.1; retry không gửi trùng. | Pause khi chờ bên thứ ba, fallback recipient, trạng thái SLA khi reopen. |
| Priority | Definitions P1–P4, nhân viên đặt, team lead override có lý do; AI chỉ đề xuất. | Tie-break impact/urgency, queue mapping, xử lý khi priority đổi trên ticket đang mở. |
| Private Note | Requester bị cấm; support/team lead cùng phạm vi được đọc/ghi; attachment kế thừa quyền; không xuất qua customer channels. | Sửa/xóa/retention, chi tiết team scope và quyền AI nội bộ cụ thể. |
| Reopen Policy | Cùng vấn đề reopen ticket cũ trong 5 ngày làm việc, có reason; lịch sử SLA/solution được giữ theo HLP-AC-05. | Actor/trạng thái, mốc tính cửa sổ, SLA cycle sau reopen, xử lý yêu cầu ngoài cửa sổ. |

## 4. Ma trận permission draft

Quy tắc bắt buộc là kiểm tra ở server và theo từng bản ghi; ẩn nút hoặc menu không phải cơ chế phân quyền. Quyền chi tiết/phạm vi record ở các ô cần xác nhận phải được chủ nghiệp vụ chốt trước khi code.

| Tác nhân | Ticket / trao đổi | Assignment / trạng thái | Private note | SLA / escalation |
| --- | --- | --- | --- | --- |
| Người yêu cầu | Tạo ticket; đọc và phản hồi ticket của chính mình theo policy đã duyệt. | Không tự phân công; hành động khác theo policy mở. | Không được đọc hoặc gửi private note. | Không sửa policy; chỉ thấy thông tin được phép công khai. |
| Nhân viên hỗ trợ | Đọc/xử lý ticket trong queue hoặc phạm vi được cấp; gửi public reply. | Nhận/xử lý assignment theo quyền; thay đổi trạng thái qua validator. | Đọc/ghi note thuộc ticket trong team/queue được cấp; requester không bao giờ được xem. | Xem hạn được phép; không tự sửa policy. |
| Trưởng nhóm | Đọc ticket trong phạm vi team được cấp; điều phối. | Phân công/escalate/duyệt đóng đặc biệt theo quyền đã duyệt; mọi thay đổi có audit. | Đọc/ghi note trong cùng phạm vi team; requester không bao giờ được xem. | Theo dõi và xử lý escalation theo policy đã duyệt. |
| Job/service nội bộ | Chỉ đọc dữ liệu cần thiết theo service identity; không mở rộng quyền người gọi. | Thực hiện tác vụ idempotent; ghi trạng thái/lỗi và actor hệ thống. | Không được đưa nội dung private vào payload hướng khách hàng. | Chỉ tính/gửi theo policy version còn hiệu lực; retry không tạo tác dụng trùng. |

Mọi endpoint, tải file, export và job phải áp dụng cùng phạm vi bản ghi. Khi thu hồi quyền hoặc thay đổi version/ACL, kết quả chờ xử lý phải được kiểm tra lại trước khi trả về hoặc áp dụng.

## 5. ERD logic draft

Đây là mô hình logic để review G0, không phải schema đã chốt. Không tạo bản sao Users/CRM/Documents; chỉ tạo khóa ngoại vật lý sang module khác nếu chủ module và cơ chế tích hợp xác nhận được tính tương thích.

```mermaid
erDiagram
    USERS ||--o{ HELPDESK_TICKETS : requests
    HELPDESK_TICKETS ||--o{ HELPDESK_ASSIGNMENTS : assignment_history
    USERS ||--o{ HELPDESK_ASSIGNMENTS : assigned_to
    HELPDESK_TICKETS ||--o{ HELPDESK_MESSAGES : contains
    USERS ||--o{ HELPDESK_MESSAGES : authors
    HELPDESK_TICKETS ||--o{ HELPDESK_ATTACHMENT_REFS : references
    HELPDESK_TICKETS ||--o{ HELPDESK_STATUS_EVENTS : records
    HELPDESK_TICKETS ||--o{ HELPDESK_SLA_EVENTS : tracks
    HELPDESK_SLA_POLICIES ||--o{ HELPDESK_SLA_EVENTS : versions
    HELPDESK_TICKETS ||--o{ HELPDESK_SLA_CYCLES : has_cycles
    HELPDESK_SLA_POLICIES ||--o{ HELPDESK_SLA_CYCLES : applied_policy
    HELPDESK_SLA_CYCLES ||--o{ HELPDESK_SLA_EVENTS : records
    HELPDESK_TAXONOMY_VERSIONS ||--o{ HELPDESK_TAXONOMY_LABELS : contains
    HELPDESK_TICKETS ||--o{ HELPDESK_TICKET_LABELS : classified_as
    HELPDESK_TAXONOMY_LABELS ||--o{ HELPDESK_TICKET_LABELS : applied_label
    HELPDESK_TICKETS ||--o{ AI_SERVICE_RUNS : requests
    AI_SERVICE_RUNS ||--o{ AI_SERVICE_SUGGESTIONS : produces
    HELPDESK_TICKETS ||--o{ HELPDESK_AI_DECISIONS : records
    AI_SERVICE_SUGGESTIONS ||--o{ HELPDESK_AI_DECISIONS : decided_for
```

`USERS` là danh tính dùng chung. Customer/service, file/document, team và queue là tham chiếu hoặc phụ thuộc cần hợp đồng module tương ứng; ERD vật lý chưa khẳng định chúng tồn tại trong schema hiện tại.

| Entity logic | Trường/quan hệ tối thiểu cần thiết kế | Bất biến cần kiểm tra |
| --- | --- | --- |
| HelpdeskTicket | `id`, `ticket_code`, `requester_user_id`, `customer_ref`, `service_ref`, `source_channel`, `source_id`, `subject`, `description`, `taxonomy_version_id`, `priority` (P1–P4), `status`, `team_ref`/queue, `assignee_user_id`, `version`, `received_at`, timestamps. | `ticket_code` duy nhất; chống trùng theo source trong phạm vi đã chốt; version tăng khi cập nhật; queue tách khỏi nhãn; actor chỉ đọc/ghi record được phép. |
| HelpdeskTaxonomyVersion | `id`, `version_code`, `status`, `approved_by`, `approved_at`, `effective_from`. | Version phát hành không bị sửa tại chỗ; taxonomy owner và quy trình publish còn cần chốt. |
| HelpdeskTaxonomyLabel | `id`, `taxonomy_version_id`, `code`, `name`, `definition`, `is_unknown`. | Unique theo version/code; chỉ dùng nhãn thuộc version của ticket; danh sách baseline tại mục 3.1. |
| HelpdeskTicketLabel | `ticket_id`, `label_id`, `assigned_by`, `confirmation_source`, `confirmed_at`. | Một nhãn không lặp trên cùng ticket; nhãn AI chỉ thành nhãn ticket sau khi người có quyền xác nhận. |
| HelpdeskAssignment | `id`, `ticket_id`, `team_ref`, `assignee_user_id`, `changed_by`, `reason`, `ownership_version`, `created_at`, `ended_at`. | Append lịch sử thay vì ghi đè; assignment đồng thời phải có một kết quả hợp lệ theo policy; đổi người truy được actor/thời điểm. |
| HelpdeskMessage | `id`, `ticket_id`, `author_user_id`, `visibility`, `body`, `created_at`, `edited_at`, `version`. | Visibility được kiểm tra phía server; private note không lọt response/export/email cho khách; sửa đổi giữ audit. |
| HelpdeskAttachmentRef | `id`, `ticket_id`, `message_id`, `document_ref` hoặc storage reference, `uploaded_by`, metadata đã kiểm tra. | Tải file luôn tái kiểm tra ACL; giới hạn loại/kích thước cần cấu hình được duyệt; không lưu file nhạy cảm trong repo. |
| HelpdeskStatusEvent | `id`, `ticket_id`, `from_status`, `to_status`, `actor_id`, `reason`, `ticket_version`, `created_at`. | Append-only; transition phải qua validator và quyền; giữ lý do đóng/mở lại; transaction cùng thay đổi trạng thái. |
| HelpdeskSlaPolicy | `id`, `policy_key`, `version`, `timezone`, `weekly_schedule`, `holiday_calendar_ref`, `targets_by_priority`, `escalation_thresholds`, `effective_from`, `effective_to`, `approved_by`. | Giá trị baseline theo mục 3.1; chỉ policy đã duyệt được áp dụng; không sửa snapshot đang được ticket tham chiếu. Cách quản lý holiday calendar còn OPEN. |
| HelpdeskSlaCycle | `id`, `ticket_id`, `policy_id`, `cycle_no`, `started_at`, `completed_at`, `status`. | Gắn một lần áp dụng policy bất biến vào một SLA cycle; reopen không ghi đè cycle cũ; quy tắc cycle khi reopen còn OPEN. |
| HelpdeskSlaEvent | `id`, `sla_cycle_id`, `clock_type` (`first_response`/`resolution`), `event_type`, `occurred_at`, `actor_id`, `idempotency_key`, metadata. | Lưu start/pause/resume/target_met/breach/escalation; unique chống phát lại cùng cycle-clock-milestone; mọi phép tính truy về policy version. |
| AI service run/suggestion | Thuộc AI service theo contract; Helpdesk chỉ tham chiếu `run_id`/suggestion ID cùng ticket/version cần thiết. | AI service sở hữu job/model/output; Helpdesk kiểm tra ticket ACL/version khi request, đọc kết quả và apply; không tạo bản sao output/source trái ownership. |
| HelpdeskAiDecision | `id`, `ticket_id`, `run_id`, `suggestion_id`, `decision`, `actor_id`, `reason`, `ticket_version`, `created_at`. | Helpdesk lưu quyết định nghiệp vụ và audit; accept chỉ sau validator + ACL/version recheck; reject/abstain không mutation ticket. |

Taxonomy/priority baseline đã được nhóm xác nhận tại mục 3; physical schema, taxonomy/version governance, state transitions, CRM contract và SLA behavior sau reopen vẫn cần hoàn thiện/review trước migration. Lưu nhãn dưới dạng quan hệ nhiều-nhiều theo taxonomy version, không dùng một `category_ref` đơn cho taxonomy đa nhãn. Không dùng database `ENUM` cho giá trị nghiệp vụ cần mở rộng; chọn kiểu/cấu trúc phù hợp chuẩn đa hệ quản trị của dự án.

### 5.1. State và SLA clock contract

- Trạng thái nghiệp vụ nền: `new`, `assigned`, `in_progress`, `waiting_for_requester`, `resolved`, `closed`. Mọi chuyển trạng thái phải qua transition service; danh sách transition hợp lệ được TV1/TV2 kiểm tra cùng MF trước migration.
- SLA lưu riêng hai clock: `first_response` và `resolution`, cả hai đo theo business calendar/policy version. Targets P1–P4 lấy từ mục 3.1.
- `waiting_for_requester` chỉ pause theo điều kiện đã duyệt: đã có public request; resume khi requester gửi public reply. Đổi assignee, private note và thời gian ngoài lịch không tự tạo pause.
- Event cùng hiệu ứng dùng idempotency key/unique constraint. Job retry không được gửi cùng milestone lần hai.
- Các mốc bắt đầu/dừng chính xác của clock và chu kỳ SLA sau reopen vẫn là open issue; không viết migration/công thức deadline dựa trên giả định chưa chốt.

## 6. API contract draft

Các URI dưới đây là đề xuất cho review, chưa được coi là route hiện có. Quy ước response/error và cách version phải đối chiếu chuẩn API lõi trước khi chốt.

| Operation | Mục đích | Quyền/kiểm tra bắt buộc |
| --- | --- | --- |
| `POST /api/helpdesk/v1/tickets` | Tiếp nhận ticket; nhận idempotency key khi nguồn có thể gửi lại. | Xác thực actor/kênh; validate server-side; kiểm tra source duplicate và quyền customer/service. |
| `GET /api/helpdesk/v1/tickets` | Danh sách ticket theo bộ lọc được cho phép. | Luôn giới hạn theo ACL trước khi phân trang/tính tổng; không tin ID phạm vi do client gửi. |
| `GET /api/helpdesk/v1/tickets/{ticket}` | Xem chi tiết và nội dung được phép. | Kiểm tra record-level ACL; private note chỉ trả cho actor được G0 cho phép. |
| `POST /api/helpdesk/v1/tickets/{ticket}/assignments` | Tạo assignment/override có lý do. | Permission điều phối; kiểm tra team/agent/availability và `expected_version`; transaction + audit. |
| `POST /api/helpdesk/v1/tickets/{ticket}/messages` | Tạo public reply hoặc private note. | Validate visibility theo quyền; idempotency khi retry; tách serializer và notification theo visibility. |
| `POST /api/helpdesk/v1/tickets/{ticket}/transitions` | Yêu cầu state transition, bao gồm resolve/close/reopen. | Validator theo state/policy; lý do bắt buộc khi policy yêu cầu; optimistic version check + audit. |
| `GET /api/helpdesk/v1/tickets/{ticket}/sla` | Đọc hạn và trạng thái SLA được phép hiển thị. | Dùng policy version gắn với ticket; không tính từ cấu hình mới nếu cần giữ snapshot cũ. |
| `POST /api/internal/helpdesk/v1/ai-runs` | Tạo job gợi ý AI-01/AI-02 theo hợp đồng AI được nhóm duyệt. | Service-to-service auth; task allowlist; snapshot/version/ACL; idempotency; không gửi dữ liệu ra API bên thứ ba. |
| `GET /api/internal/helpdesk/v1/ai-runs/{run}` | Theo dõi trạng thái và kết quả job. | Kiểm tra actor/service và ACL/version lại trước khi trả kết quả. |
| `POST /api/internal/helpdesk/v1/ai-runs/{run}/decision` | Chấp nhận/từ chối đề xuất. | Chỉ người có quyền; chấp nhận phải kiểm tra version, validator và ghi actor/reason/audit; model không tự áp dụng. |

### Payload và xử lý đồng thời

- Tạo ticket gửi dữ liệu nghiệp vụ tối thiểu theo HLP-RQ-CORE-01; server tự gán `ticket_code`, actor và timestamp, không nhận các trường này như giá trị tin cậy từ client.
- Assignment/transition gửi `expected_version`; mismatch trả conflict (`409`) kèm version hiện tại hoặc thông tin reload an toàn.
- Các lệnh có thể retry nhận `Idempotency-Key`; cùng key/cùng payload trả lại kết quả cùng operation, cùng key/khác payload bị từ chối. Phạm vi lưu key và thời hạn giữ cần thống nhất trước implementation.
- Mọi response chỉ serialize trường actor có quyền xem. Ghi chú nội bộ, attachment và AI source phải lọc ACL cả ở lúc tạo job lẫn lúc trả kết quả.
- Lỗi validation, unauthorized, forbidden/not found, conflict và dependency unavailable cần response nhất quán theo chuẩn lõi; không trả lỗi giả thành công. Chính sách ẩn record ngoài phạm vi bằng `404` hay trả `403` cần thống nhất.
- AI suggestion có `run_id`, task, ticket/version snapshot, model/schema version, trạng thái, output có nguồn và quyết định accept/reject. Shape chi tiết dùng hợp đồng chung của AI; payload không được làm thay đổi status/assignment/SLA trước khi người có quyền xác nhận.

#### Hợp đồng tích hợp AI dùng chung

Helpdesk là nguồn dữ liệu ticket và quyết định nghiệp vụ; AI là producer của gợi ý. Contract dưới đây là ranh giới tích hợp draft để TV1/TV3/TV4 review, không thay thế schema task-specific trong `Examples/ai_contract.json`.

| Pha | Trường bắt buộc |
|---|---|
| Tạo run | `task` (`HLP-AI-01`/`HLP-AI-02`), `ticket_id`, `expected_ticket_version`, `requester_actor`, `idempotency_key`. Backend tự dựng input snapshot sau khi kiểm tra record ACL; client không gửi ACL thay server. |
| Snapshot | `input_hash`, `ticket_version`, `acl_version`, `taxonomy_version` (AI-01), candidate/source version (AI-02), `schema_version`, `requested_by`, `created_at`. Chỉ chuyển field được phép; không đưa private note hoặc attachment vào mặc định. |
| Trạng thái run | `queued`, `running`, `succeeded`, `failed`, `cancelled`, `stale`. Timeout/retry được giới hạn; worker không giữ nguyên payload nhạy cảm trong queue/log. |
| Kết quả | AI-01: nhãn đa nhãn + queue candidates + confidence/abstention. AI-02: Top-5 candidate refs + source/version/snippet + insufficient-evidence. Cả hai có `model_version`, `schema_version`, input hash và provenance. |
| Quyết định | `accept`/`reject` cùng `actor_id`, `reason`, `expected_ticket_version`. Accept tái kiểm tra ACL/version và gọi nghiệp vụ validator; reject/abstain không mutation ticket. |

Run/result không còn fresh khi ticket, taxonomy/candidate version hoặc ACL thay đổi theo contract của chủ nguồn. Khi đó đánh dấu `stale`, không áp dụng; trước khi trả snippet vẫn lọc ACL lần nữa. Chi tiết cách biểu diễn `acl_version`, snapshot storage, retention và response envelope phải được TV1/TV3/TV4 chốt trong review contract.

## 7. Giao diện tích hợp và phụ thuộc

| Module | Dữ liệu thuộc module nào | Hợp đồng cần xác nhận |
| --- | --- | --- |
| Users | Danh tính/tài khoản thuộc Users; Helpdesk chỉ lưu reference actor/requester. | ID, trạng thái tài khoản, cách xác định customer/requester và quyền service identity. |
| CRM | Customer/service là nguồn CRM nếu module cung cấp entity tương ứng. Helpdesk không tự nhân bản hồ sơ CRM. | Reference ID, trạng thái hợp lệ, quyền đọc, xử lý khi CRM tắt/lỗi và version freshness. |
| Documents | Nội dung/file thuộc Documents hoặc storage được nhóm chọn; Helpdesk chỉ lưu liên kết/metadata cần thiết. | Upload/download ACL, giới hạn file, version và thu hồi quyền. |
| AI | Model/run thuộc AI service; ticket và quyết định nghiệp vụ thuộc Helpdesk. | Schema `ai_run`/`suggestion`, snapshot/hash, model/schema version, ACL freshness, lifecycle job và accept/reject. |

Không đánh dấu dependency là hoàn tất bằng mock. Mock chỉ dùng kiểm thử contract; end-to-end phải chạy trên module/dịch vụ thật có quyền hoặc ghi rõ blocker.

## 8. G0 gate và việc tiếp theo của Quân

### 8.1. Phần TV1 đã chuẩn bị

| Đầu ra TV1 | Trạng thái | Giới hạn/bằng chứng |
|---|---|---|
| FR–MF–AC traceability cho HLP-FR-01..07 | Draft sẵn sàng review | Cần Quang và nhóm xác nhận workflow/test coverage. |
| Baseline policy và danh sách chi tiết còn mở | Đã ghi theo xác nhận của TV1 về quyết định nhóm ngày 2026-12-27 | Biên bản và approver names chưa đính kèm; không giả lập tên người duyệt. |
| ERD logic và Data Dictionary | Draft sẵn sàng review | Chưa physical schema; các open decisions/dependency contracts dưới đây ảnh hưởng phần tương ứng. |
| API/AI integration contract | Draft sẵn sàng review | Chưa được TV2/TV3/TV4 xác nhận; URI là đề xuất, chưa phải route hiện có. |
| ACL, version, audit, idempotency/concurrency constraints | Đã nêu ở mức thiết kế | Chưa có Ticket Core implementation hoặc test result. |

### 8.2. Open items, owner và ảnh hưởng tới G1

| ID | Open item | Owner phối hợp | Ảnh hưởng / điều kiện đóng |
|---|---|---|---|
| G0-OPEN-01 | Đính kèm biên bản, approver names và ngày duyệt của baseline | Quân/nhóm | Bắt buộc để chứng minh approval khi nghiệm thu; không cản việc commit tài liệu draft. |
| G0-OPEN-02 | Chốt taxonomy definitions, owner/publish và label→queue mapping | Quân + Quang + Chiến | Chặn migration/seeder taxonomy và AI-01 label mapping; giữ nhãn/version relation ở mức thiết kế. |
| G0-OPEN-03 | Chốt holiday source/owner, exact start/stop response/resolution clocks, policy change cho ticket đang mở | Quân + Quang | Chặn triển khai công thức SLA/calendar; không chặn Ticket CRUD/identity foundation độc lập. |
| G0-OPEN-04 | Pause khi chờ bên thứ ba, escalation fallback recipient, lặp yêu cầu và reopen interaction | Quân + Quang | Chặn hoàn thiện scheduler/escalation behavior; baseline 50/80/100 và pause requester giữ nguyên. |
| G0-OPEN-05 | Priority tie-break, queue mapping và target khi priority đổi trên ticket đang mở | Quân + Quang | Chặn tự động hóa priority/queue và recalculation policy; lưu priority/audit foundation vẫn khả thi. |
| G0-OPEN-06 | Private note edit/delete/retention, team scope resolver, AI read purpose/ACL | Quân + Quang + chủ dữ liệu | Chặn các hành vi mở rộng; requester-deny, server-side ACL, no customer-channel leakage là invariant. |
| G0-OPEN-07 | Reopen actors/states, mốc tính 5 ngày, SLA cycle sau reopen, xử lý ngoài cửa sổ | Quân + Quang | Chặn transition/reopen implementation hoàn chỉnh; không ghi đè history là invariant. |
| G0-OPEN-08 | Users/CRM/Documents ownership và integration contracts | Quân + owner module tương ứng | Chặn foreign keys/end-to-end tích hợp; dùng reference boundary trong thiết kế, không tự tạo bản sao. |
| G0-OPEN-09 | API/schema AI chung và task-specific fields | Quân + Chiến + Đỉnh; Quang review UI needs | Chặn tích hợp AI; không chặn core ticket backend độc lập. |
| G0-OPEN-10 | Data floor/manifest/protocol feasibility cho AI-01 và AI-02 | Chiến (AI-01), Đỉnh (AI-02) | Chặn train/claim feasibility nếu thiếu dữ liệu hợp lệ; không chặn submit hồ sơ G0 với blocker trung thực. |

### 8.3. Trạng thái gate và handoff

- **G0 design package:** TV1 đã chuẩn bị để nhóm review/commit; chưa tuyên bố nhóm đã review ERD/API hoặc G0 được nghiệm thu hoàn toàn.
- **Có thể commit/nộp ngay:** hồ sơ thiết kế với open-item register và trạng thái draft rõ ràng; kèm prototype thành viên chỉ khi đã review đúng phạm vi và ghi rõ mock/demo.
- **Chưa được tuyên bố:** Ticket Core đã triển khai; API routes tồn tại; AI data floor đạt; model đã train; test matrix PASS; G0/G1 đã nghiệm thu.
- **G1 handoff:** có thể bắt đầu phần nền không phụ thuộc open decisions (repo/module scaffolding, test harness, reference contracts). Chỉ xây taxonomy/SLA/reopen integration sau khi các open item liên quan được đóng và review.

G0 chỉ chuyển **DONE** khi nhóm review/approve traceability, permission matrix, ERD, Data Dictionary, API contract và xử lý/ghi nhận ngoại lệ cho blocker; lưu bằng chứng review. Tài liệu này không chứng minh runtime hoặc kiểm thử đã hoàn thành.
