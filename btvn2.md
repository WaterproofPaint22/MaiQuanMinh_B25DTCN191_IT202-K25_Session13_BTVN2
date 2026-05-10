1. Lệnh tái hiện lỗi:

UPDATE Appointments
SET status = 'Completed'
WHERE appointment_id = 104;

2. Giải thích nguyên nhân: Để biết một lịch khám trong quá khứ đã hoàn thành hay chưa, bạn bắt buộc phải dùng đối tượng old (cụ thể là old.status) vì nó đại diện cho dữ liệu cũ đang nằm trong cơ sở dữ liệu. việc lập trình viên cũ dùng new.status có nghĩa là đi kiểm tra cái trạng thái mới mà tiếp tân đang cố gắng nhập vào, dẫn đến việc cấm luôn cả thao tác cập nhật hợp lệ từ pending sang completed.