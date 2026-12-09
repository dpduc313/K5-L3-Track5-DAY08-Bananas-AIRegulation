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
- Các ý AI đưa ra mà hai bản tóm tắt không có. Claude Code (Claude Opus 5.5) đã đối chiếu với văn bản gốc ngày 9/12/2026, `vinhnk2753-blip` duyệt:
  1. **Đúng.** Tên điểm 4 Phụ lục III là "Employment, workers' management and access to self-employment". Điểm 4(b) nói tới "work-related relationships" và "persons in such relationships", không chỉ hợp đồng lao động. U02, U06 giữ mức CAO. Nguồn: [artificialintelligenceact.eu/annex/3](https://artificialintelligenceact.eu/annex/3/).
  2. **Đúng một phần.** Điều 5 Chỉ thị (EU) 2024/2831 đặt giả định có quan hệ lao động. Giả định này chỉ áp dụng khi có dữ kiện cho thấy nền tảng kiểm soát và điều hành người làm việc, và nền tảng có thể chứng minh ngược lại. Hạn chuyển vào luật quốc gia là 2/12/2026. Chưa kiểm được Ba Lan đã chuyển chưa. Chỉ kiểm qua nguồn thứ cấp vì không tải được trang EUR-Lex.
  3. **Sai.** Điều 3(60) chỉ gọi là deepfake khi nội dung "resembles existing persons, objects, places, entities or events". "Tài xế ảo" không giống người thật nào. Video chỉ là deepfake nếu câu chuyện trong đó được coi là một sự kiện trông như thật. U10 giữ MINH_BACH; câu hỏi cho Pháp chế: video kể chuyện của một tài xế không có thật có phải deepfake theo Điều 3(60) không? Ở Việt Nam, Điều 11 khoản 3 Luật 134/2025 đã bao trường hợp này: nội dung AI tạo có thể gây nhầm lẫn về tính xác thực của con người hoặc sự kiện. Nguồn: [artificialintelligenceact.eu/article/3](https://artificialintelligenceact.eu/article/3/).
  4. **Sai câu chữ, kết luận không đổi.** Điểm 2 không chỉ gồm giao thông đường bộ. Nó gồm thành phần an toàn trong quản lý và vận hành hạ tầng số trọng yếu, giao thông đường bộ, cấp nước, khí, nhiệt, điện. S3 chỉ gợi ý tài xế, không phải thành phần an toàn, nên vẫn nằm ngoài điểm 2.
  5. **Chưa kiểm đủ.** Ba bài báo tháng 7/2026 (VOV, lsvn.vn, thitruongtaichinhtiente.vn) chỉ nêu 3 trong 31 hệ thống giao thông: tự hành cấp độ cao; điều khiển tín hiệu và điều độ giao thông đường bộ, đường sắt; điều hành công trình giao thông và hạ tầng trọng yếu. Không bài nào nhắc điều phối xe công nghệ. S3 giữ mức THAP; câu hỏi cho Pháp chế: phụ lục gốc QĐ 33/2026 có hệ thống điều phối xe của doanh nghiệp vận tải không?
  6. **Đúng.** Điều 14 Luật 134/2025, khoản 1 điểm đ (nhà cung cấp) và khoản 2 điểm d (bên triển khai), buộc hệ thống rủi ro cao làm nghĩa vụ minh bạch theo Điều 11. `nghia-vu.csv` thiếu chỗ này, nên giữ `VN-MB` cho U08, U09. Bản đọc lấy từ hethongphapluat.com, chưa đối chiếu Công báo.
