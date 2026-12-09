# Giải thích danh sách lệnh kiểm chứng (S03-N2)

1. `npm test` (`expect: '# fail 0'`): Kiểm tra toàn bộ bộ test sẵn có của dự án vẫn chạy đạt, không có ca nào bị lỗi sau khi sửa (nguồn bằng chứng: **test**).
2. `npm test` (`expect: '# tests 4'`): Kiểm tra số lượng test vẫn giữ nguyên 4 ca, đảm bảo ràng buộc không thêm hoặc xóa test (nguồn bằng chứng: **test**).
3. `node src/app.js 2026-12-11` (`expect: 'Việc chưa giao:\n- Cập nhật thư viện · 10/12'`): Kiểm tra báo cáo chung có tiêu đề `"Việc chưa giao:"` và liệt kê đúng việc chưa xong, chưa có người phụ trách theo đúng định dạng `"- tên việc · ngày hạn"` (nguồn bằng chứng: **chạy ứng dụng**).
4. `node src/app.js 2026-12-11` (`expect` toàn bộ các dòng cũ nối tiếp bằng `Việc chưa giao:`): Kiểm tra ràng buộc giữ nguyên mọi dòng cũ của báo cáo chung (để bảng tính của chị Linh đọc đúng) và phần mới nằm ở cuối báo cáo (nguồn bằng chứng: **chạy ứng dụng**).
5. `node src/app.js 2026-12-11 Nam` (`expect` đủ các dòng báo cáo riêng của Nam, `reject: 'Việc chưa giao:'`): Kiểm tra ràng buộc giữ nguyên mọi dòng cũ của báo cáo riêng và không tự ý chèn phần `"Việc chưa giao:"` vào báo cáo riêng (nguồn bằng chứng: **chạy ứng dụng**).
6. `node src/app.js 2026-12-11 Nam` (`reject: 'Cập nhật thư viện'`): Kiểm tra báo cáo riêng của một thành viên không bị lẫn việc chưa giao của nhóm vào (nguồn bằng chứng: **chạy ứng dụng**).
7. `git status --short` (`expect: 'src/report.js'`, `reject: 'test/'`): Kiểm tra ràng buộc chỉ sửa tệp `src/report.js`, không sửa hoặc tạo mới tệp trong thư mục `test/` (nguồn bằng chứng: **diff**).
