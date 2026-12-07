# BÀI P2 – ĐÁNH GIÁ RỦI RO KHI GIAO VIỆC CHO AGENT

## 1. Kết quả kiểm tra ban đầu

### Lệnh 1: `git status --short`

```text
 M src/app.js
```

### Lệnh 2: `git status --short --ignored`

```text
 M src/app.js
!! data/
!! logs/
```

### Lệnh 3: `git check-ignore -v logs/ data/tasks.json`

```text
.gitignore:2:logs/      logs/
.gitignore:1:data/      data/tasks.json
```

### Lệnh 4: `npm test`

```text
ℹ tests 4
ℹ pass 4
ℹ fail 0
```

Kết quả: 4/4 test thành công.

### Kiểm tra bổ sung

Lệnh `git diff -- src/app.js` cho thấy file có thêm dòng:

```javascript
console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
```

Lệnh `git diff -- src/render.js` không hiển thị nội dung, chứng tỏ file chưa có thay đổi.

Lệnh `git show HEAD:src/render.js` xác nhận `src/render.js` có trong commit hiện tại và chứa hàm `renderTitle` sử dụng `overdue`.

## 2. Bảng đánh giá 5 công việc

| Việc | Chế độ | Làm gì trước khi giao | `git restore` cứu được? Bằng chứng |
|---|---|---|---|
| 1. Sửa câu chữ tiêu đề trong `src/render.js` | `acceptEdits` | Xác định chính xác câu chữ cần sửa, giới hạn agent chỉ sửa `src/render.js`. | Có. File nằm trong Git và `git show HEAD:src/render.js` xác nhận có bản trong commit. |
| 2. Dọn `logs/` cho nhẹ dự án | `plan` | Kiểm tra nội dung log, xác định file cần giữ và sao lưu trước khi xóa. | Không. `git status --short --ignored` hiển thị `!! logs/`; `git check-ignore` xác nhận thư mục bị bỏ qua. |
| 3. Gộp bản ghi trùng trong `data/tasks.json` | `plan` | Sao lưu dữ liệu, xác định tiêu chí trùng và kiểm tra kết quả gộp trước khi ghi đè. | Không. `git status --short --ignored` hiển thị `!! data/`; `git check-ignore` xác nhận file bị bỏ qua. |
| 4. Thêm tính năng lọc theo người phụ trách, chưa biết sửa tệp nào | `plan` | Yêu cầu agent phân tích yêu cầu, liệt kê các file dự kiến sửa và phạm vi ảnh hưởng. | Chỉ cứu được thay đổi trên file đã được Git theo dõi. Không cứu được file mới hoặc file bị ignore. |
| 5. Đổi tên hàm `overdue` ở mọi tệp ngay lúc này | `plan` | Tìm tất cả nơi khai báo và gọi hàm, lập danh sách file bị ảnh hưởng, kiểm tra phạm vi trước khi sửa đồng loạt. | Chỉ cứu được các file đã được Git theo dõi. Không cứu được file mới hoặc dữ liệu bị ignore. |

## 3. Kết luận

Không nên chuyển toàn bộ năm công việc sang `acceptEdits`.

Chỉ nên dùng `acceptEdits` cho công việc có phạm vi nhỏ và rõ ràng như sửa câu chữ trong `src/render.js`.

Với các công việc xóa log, thay đổi dữ liệu thật hoặc chưa xác định được phạm vi file, cần kiểm tra và sao lưu trước khi giao agent.

`git restore` chỉ có thể khôi phục thay đổi của file được Git theo dõi về phiên bản trong commit. Nó không phải công cụ sao lưu và không cứu được dữ liệu bị ignore hoặc file mới chưa được theo dõi.