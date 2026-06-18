# BÀI 1: Phân tích & Lựa chọn

## Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh

## Đáp án lựa chọn

**Phương án C**

## Phân tích

Phương án C là tối ưu nhất vì biết phân bổ đúng công cụ cho từng loại công việc. Với tài liệu API, Web Chat phù hợp vì có khả năng diễn giải, trình bày văn bản Markdown và mô tả nghiệp vụ rõ ràng. Với việc refactor lớp `Book` trên nhiều tệp liên quan như `Book.java`, `BookService.java`, `BookController.java` và `BookRepository.java`, cần dùng trợ lý lập trình cấp cao có khả năng đọc ngữ cảnh toàn bộ repository để cập nhật đồng bộ, tránh sửa thiếu hoặc làm lệch logic giữa các file. Còn với lỗi cú pháp nhỏ tại một dòng cụ thể, Inline Code Assistant trong IDE là lựa chọn nhanh nhất vì có thể sửa ngay tại chỗ mà không cần rời khỏi môi trường lập trình.

Phương án này giúp giảm **chuyển đổi ngữ cảnh** vì lập trình viên không phải liên tục sao chép mã nguồn qua lại giữa IDE và trình duyệt. Đồng thời, nó tận dụng đúng phạm vi hiểu ngữ cảnh của từng công cụ: Web Chat mạnh về giải thích và soạn thảo tài liệu, Agentic/Repository-wide Assistant mạnh về xử lý nhiều file phụ thuộc nhau, còn Inline completion mạnh ở các sửa đổi nhỏ, nhanh và cục bộ.

## Nhược điểm của các phương án còn lại

**Phương án A** chưa tốt vì sử dụng Web Chat cho cả 3 tác vụ sẽ gây mất thời gian do phải copy/paste liên tục giữa IDE và trình duyệt. Ngoài ra, Web Chat khó nắm đầy đủ quan hệ phụ thuộc giữa nhiều file trong dự án, nên khi refactor `Book` có thể bỏ sót thay đổi hoặc tạo ra mã không đồng bộ.

**Phương án B** cũng chưa tối ưu vì Inline Code Assistant chủ yếu phù hợp với gợi ý hoặc sửa code nhỏ trong phạm vi gần vị trí đang mở. Công cụ này không phải lựa chọn tốt nhất để viết tài liệu API dài bằng Markdown hoặc refactor đồng bộ nhiều tệp trong toàn bộ repository, vì phạm vi ngữ cảnh thường hạn chế hơn so với trợ lý cấp cao.
