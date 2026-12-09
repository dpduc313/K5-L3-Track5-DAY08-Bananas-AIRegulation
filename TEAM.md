# TEAM · Track 5 · Day 08

- **Tên nhóm:** Bananas
- **Lớp:** K5 · L3A
- **Nhóm đọc chéo ma trận nghĩa vụ của chúng tôi:** Chưa được phân

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 8 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | dpduc313 | Đậu Phúc Đức | 2A202603580 | Ba chu trình, ma trận nghĩa vụ, hai ca biên, ghi chép Lab 8, demo; dựng danh mục và bảng xếp loại capstone |
| 2 | thangdktd | Nguyễn Hồng Thắng | 2A202603829 | Duyệt bảng xếp loại rủi ro `capstone/khung-ai/xep-loai-rui-ro.csv` |
| 3 | VOX304 | Võ Công Minh | 2A202603520 | Mục "Tuân thủ pháp luật về AI" và các mục chép lại của Charter |
| 4 | vinhnk2753-blip | Nguyễn Khánh Vinh | 2A202603390 | Đối chiếu căn cứ trong ma trận, ca biên và bảng xếp loại với văn bản gốc |

## Vai trong ba chu trình và Lab 8

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to thẻ tình huống, đối chiếu tóm tắt luật, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-08/lab-8.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · EU AI Act | @dpduc313 | @thangdktd | @VOX304 |
| Chu trình 2 · Luật AI Việt Nam | @VOX304 | @vinhnk2753-blip | @dpduc313 |
| Chu trình 3 · NIST AI RMF | @thangdktd | @VOX304 | @vinhnk2753-blip |
| Lab 8 | @dpduc313 | @vinhnk2753-blip | @thangdktd |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @dpduc313

- Việc đã làm: Làm ba chu trình và ma trận nghĩa vụ cho 10 hệ thống (vai, bậc EU, mức Việt Nam, nghĩa vụ, quyết định), viết hai ca biên SafeScore và phát hiện gian lận, chép danh mục AI Ngày 7 và thêm FaceCheck thành 11 hệ thống để xếp loại theo hai luật, rồi chạy `python -m labkit --capstone` tới khi không còn lỗi.
- Điều học được: Cùng một hệ thống có thể lệch hai bậc giữa hai luật. DriverFast là rủi ro cao ở EU vì Phụ lục III xếp theo mục đích (tuyển dụng), nhưng chỉ là rủi ro thấp ở Việt Nam vì Luật 134/2025 xếp mức cao theo danh mục QĐ 33/2026, mà danh mục này chưa có tuyển dụng. Mức thấp ở Việt Nam không có nghĩa là hệ thống ít gây hại.

### @thangdktd

- Việc đã làm: Duyệt bảng xếp loại rủi ro 11 hệ thống AI trong `capstone/khung-ai/xep-loai-rui-ro.csv`, đối chiếu bậc EU và mức Việt Nam của từng dòng với ma trận Lab 8.
- Điều học được: Owner tuân thủ phải là chức danh nghiệp vụ. Trợ lý lập trình không giao cho Giám đốc Công nghệ, vì IT chỉ là bên vận hành kỹ thuật.

### @VOX304

- Việc đã làm: Phụ trách mục "Tuân thủ pháp luật về AI" của Charter và ghép các mục Ngày 2–7 từ fork các ngày trước.
- Điều học được: Hạn nghĩa vụ phụ thuộc luật và bậc. Điều 50 về minh bạch đã áp dụng từ 2/8/2026, còn hệ thống thuộc Phụ lục III có tới 2/12/2027.

### @vinhnk2753-blip

- Việc đã làm: Đối chiếu căn cứ trong ma trận, hai ca biên và bảng xếp loại; duyệt kết quả đối chiếu sáu căn cứ do trợ lý AI đưa ra mà hai bản tóm tắt luật không có, với văn bản gốc (ghi ở `ngay-08/lab-8.md`).
- Điều học được: Bản tóm tắt luật chỉ nêu ví dụ, nên một kết luận như "dự báo nhu cầu không thuộc danh mục QĐ 33/2026" vẫn là suy luận cho tới khi đọc đủ danh mục gốc.
