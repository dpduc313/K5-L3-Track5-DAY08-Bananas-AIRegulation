# Lab 8: ghi chép của nhóm

**Nhóm:** Bananas   **Thành viên có mặt:** dpduc313, VOX304, thangdktd, vinhnk2753-blip

## Ba câu hỏi
1. Hệ thống nào hai luật xếp khác nhau nhiều nhất? Vì sao hai luật khác nhau ở chỗ đó?
   DriverFast: rủi ro cao ở EU nhưng rủi ro thấp ở Việt Nam. EU liệt kê tuyển dụng trong Phụ lục III điểm 4(a). Việt Nam chỉ xếp mức cao cho hệ thống nằm trong danh mục QĐ 33/2026, và danh mục này không có tuyển dụng hay quản lý người lao động. MoodCam lệch xa hơn (cấm so với thấp) nhưng chỉ dùng ở Ba Lan, nên DriverFast là ví dụ đúng hơn vì nó chạy ở cả hai thị trường.
2. CaseCo đóng vai gì với FaceCheck và Robotaxi, và điều đó đổi nghĩa vụ của CaseCo thế nào?
   CaseCo là bên triển khai của cả hai, vì dùng hệ thống do hãng khác xây. CaseCo không phải làm đánh giá sự phù hợp hay lập hồ sơ kỹ thuật. Với Robotaxi (mức cao ở Việt Nam), CaseCo vẫn phải bảo đảm giám sát của con người, xử lý sự cố, giải trình, và bồi thường trước khi có thiệt hại. Với FaceCheck, hai luật về AI không đặt nghĩa vụ bắt buộc riêng, nhưng dữ liệu khuôn mặt vẫn chịu luật bảo vệ dữ liệu cá nhân.
3. Nếu chỉ được làm một nghĩa vụ trước 2/12/2027 cho DriverFast, nhóm chọn nghĩa vụ nào, vì sao?
   Quản trị dữ liệu và xét thiên lệch (`EU-DG`, Điều 10). Ngày 7 đo được tỷ số tỷ lệ duyệt của nhóm 50+ là 0.77, dưới ngưỡng 0.8. Lỗi từ dữ liệu huấn luyện làm hại ứng viên ngay, và các nghĩa vụ sau như đánh giá sự phù hợp cũng không đạt nếu dữ liệu còn lệch.

## Câu hỏi nhóm mang sang Ngày 9
- Ai trong CaseCo nên được quyền phê duyệt đưa một hệ thống rủi ro cao vào sử dụng? Giám đốc Vận hành chủ trì một hội đồng AI, Pháp chế và Quản lý rủi ro cùng ký. Owner của hệ thống không tự duyệt hệ thống của mình.

## Nguồn gợi ý AI
- Claude Code (Claude Sonnet 5.5) gợi ý bậc, mức, căn cứ, nghĩa vụ cho E1–E6, S1–S3, N1–N8, U01–U10 và nháp hai ca biên; nhóm duyệt.
- Claude Code (Claude Opus 5.5) phản biện U02, U04, U06, U08, U09, U10, S3; nhóm duyệt các sửa đổi: thêm `VN-MB` cho U08, U09; đổi câu hỏi Pháp chế của U06; thêm giả định vai cho U08.
- Căn cứ đối chiếu với `du-lieu/eu-ai-act-tom-tat.md`, `du-lieu/luat-ai-vn-tom-tat.md` và `du-lieu/nghia-vu.csv`.
- Các ý AI đưa ra nhưng không có trong hai bản tóm tắt, `vinhnk2753-blip` đang đối chiếu với văn bản gốc:
  - Tên điểm 4 Phụ lục III có gồm "tiếp cận việc tự kinh doanh", và điểm 4(b) dùng cụm "quan hệ liên quan tới công việc" (U02, U06).
  - Chỉ thị (EU) 2024/2831 về lao động qua nền tảng có giả định tài xế nền tảng là người lao động (U02).
  - Định nghĩa deepfake ở Điều 3(60) có áp dụng cho một người không có thật (U10).
  - Phụ lục III điểm 2 chỉ gồm thành phần an toàn trong quản lý giao thông đường bộ (S3).
  - Danh mục đầy đủ 31 hệ thống giao thông của QĐ 33/2026 có điều xe của doanh nghiệp vận tải không (S3).
  - Hệ thống mức cao ở Việt Nam có phải làm nghĩa vụ minh bạch Điều 11 không (U08, U09; bản tóm tắt nói có, `nghia-vu.csv` chỉ gắn `VN-MB` cho mức trung bình).
