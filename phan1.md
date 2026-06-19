Phần 1 - Phân tích logic

Trong trường hợp:

Chỉ người tạo task hoặc PO mới được xóa task.

 Nên dùng @PreAuthorize thay vì @Secured.

@Secured

Chỉ kiểm tra role đơn giản:

@Secured("ROLE_PO")

hoặc

@Secured({"ROLE_PO","ROLE_SM"})

Nó chỉ trả lời được câu hỏi:

User có role gì?

Không thể kiểm tra:

Task này do ai tạo?
User hiện tại là ai?
taskId trên URL là bao nhiêu?

Ví dụ:

@Secured("ROLE_DEV")

thì mọi DEV đều xóa được task của nhau 

@PreAuthorize

Hỗ trợ SpEL (Spring Expression Language)

Ví dụ:

@PreAuthorize("#username == authentication.name")

hoặc

@PreAuthorize("@taskService.isTaskOwner(#taskId, authentication.name)")

Nó kiểm tra được:

role
username hiện tại
tham số method
gọi method service
logic nghiệp vụ phức tạp
Vì sao phải dùng @PreAuthorize?

Bài toán yêu cầu:

DELETE task

Cho phép nếu:
User là PO
HOẶC
User là người tạo task

Đây là:

Role-based + Data-based Authorization

nên @PreAuthorize là lựa chọn phù hợp.