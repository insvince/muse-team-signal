# muse-team-signal

Bảng tín hiệu công khai của team Muse của Hong. File `signal.json` chỉ chứa
mã việc, loại sự kiện và thời gian — không chứa nội dung việc. Nội dung thật
nằm trong kho riêng tư `insvince/muse-team-office`.

Cách chạy: Trùm giao việc thì tăng `version` ở mục của Worker nhận việc;
Worker nộp kết quả xong thì tăng `version` ở mục `trum`. Hook trong máy mỗi
thành viên kiểm tra file này mỗi 60 giây, thấy version của mình tăng thì
đánh thức agent dậy xử lý. Tín hiệu chỉ là chuông báo; agent luôn đối chiếu
kho riêng tư trước khi hành động.
