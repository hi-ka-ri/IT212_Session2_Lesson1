# BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

## Đáp án lựa chọn

**Chọn: Phương án C**

## Phân tích

Phương án C là lựa chọn tối ưu nhất vì sử dụng đúng công cụ cho đúng loại công việc, giúp tận dụng tối đa khả năng quản lý ngữ cảnh (Context Window) và giảm thiểu việc chuyển đổi ngữ cảnh (Context Switching).

* Đối với việc viết tài liệu API Guide, Web Chat có thế mạnh về xử lý ngôn ngữ tự nhiên, tổng hợp thông tin và tạo tài liệu Markdown rõ ràng, dễ đọc.
* Đối với việc refactor lớp Book trên nhiều tệp tin liên quan (Book.java, BookService.java, BookController.java, BookRepository.java), Trợ lý lập trình cấp cao (Agentic/Repository-wide Assistant) có khả năng phân tích toàn bộ mã nguồn của dự án, hiểu mối quan hệ giữa các tệp và cập nhật đồng bộ các thay đổi. Điều này giúp hạn chế lỗi phát sinh do bỏ sót file hoặc sửa không nhất quán.
* Đối với lỗi cú pháp nhỏ như thiếu dấu ";" hoặc khai báo sai kiểu dữ liệu, Inline Code Assistant trong IDE có thể phát hiện và sửa nhanh ngay tại vị trí lỗi mà không cần rời khỏi môi trường phát triển.

Nhờ sử dụng công cụ phù hợp cho từng nhiệm vụ, phương án C giảm đáng kể thời gian sao chép dữ liệu, hạn chế mất ngữ cảnh dự án và nâng cao năng suất lập trình.

## Nhược điểm của phương án A

Phương án A sử dụng Web Chat cho mọi công việc nên lập trình viên phải liên tục sao chép mã nguồn từ IDE sang cửa sổ chat rồi sao chép ngược lại. Việc này gây ra Context Switching liên tục, làm mất thời gian và tăng nguy cơ bỏ sót thông tin.

Ngoài ra, Web Chat chỉ nhìn thấy những gì người dùng cung cấp nên khó nắm được toàn bộ mối quan hệ giữa các tệp trong dự án lớn. Khi refactor nhiều file liên quan, AI có thể đưa ra kết quả không đồng bộ hoặc bỏ sót các vị trí cần sửa.

## Nhược điểm của phương án B

Phương án B sử dụng Inline Code Assistant cho tất cả nhiệm vụ nhưng công cụ này chủ yếu hoạt động trên phạm vi tệp hoặc đoạn mã hiện tại. Nó rất hiệu quả với gợi ý mã và sửa lỗi nhanh, nhưng không phải lựa chọn tốt nhất để viết tài liệu nghiệp vụ dài hoặc phân tích toàn bộ cấu trúc dự án.

Đối với tác vụ refactor nhiều tệp phụ thuộc lẫn nhau, Inline Assistant thường có phạm vi ngữ cảnh hạn chế hơn Agentic Assistant nên dễ bỏ sót các thay đổi liên quan. Vì vậy năng suất và độ chính xác sẽ thấp hơn phương án C.

## Kết luận

**Phương án C là lựa chọn tối ưu nhất** vì tận dụng đúng thế mạnh của từng loại công cụ AI, giảm thiểu chuyển đổi ngữ cảnh, khai thác hiệu quả phạm vi hiểu ngữ cảnh của AI và đảm bảo năng suất cao khi phát triển phần mềm.
