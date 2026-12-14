# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Đức Khương Lam

Mã sinh viên: 2A202604020

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Theo [kết quả chạy](cost_ledger.txt), Haiku tốn 0,0005 USD/lượt gọi, rẻ hơn Sonnet 20 lần. Tuy nhiên, chi phí mỗi ticket agent giải quyết được của B là 0,6486 USD, cao gấp khoảng 3,93 lần A (0,1652 USD). B tốn 45 USD chuyển sang người xử lý trong tổng 45,4 USD, nên phần này chiếm phần lớn chi phí.
2. Gọi chi phí chuyển người là x USD/ticket. Với 100 ticket, A có tổng chi phí 3,2 + 8x và giải quyết được 92 ticket; B có tổng 0,4 + 30x và giải quyết được 70 ticket. Giải phương trình (3,2 + 8x)/92 = (0,4 + 30x)/70 được x ≈ 0,0851 USD/ticket. Khi đó hai cấu hình cùng tốn khoảng 0,04218 USD/ticket giải quyết được.
3. Số request phục vụ được hay giá mỗi token không phản ánh việc ticket đã giải quyết xong hay chưa. Model rẻ nhưng phải gọi nhiều lần, dùng thêm tool hoặc chuyển nhiều ticket sang người có thể làm tổng chi phí tăng. Vì vậy cần theo dõi chi phí gắn với kết quả giải quyết ticket.

## Bài 2 · Visibility & attribution

1. Trong [showback](showback.md), acme có chi phí prod cao nhất: 0,1320 USD, chiếm 40,8%. Nhóm chưa xác định tenant chiếm 0,0270 USD (8,3%); nếu toàn bộ khoản này thuộc lawfirm thì tổng của lawfirm sẽ vượt acme. Vì vậy, acme đứng đầu trong phần đã phân bổ, còn nhóm chưa xác định tenant cần được làm rõ. Tỷ lệ spend thiếu tag bắt buộc là 5,8%, khác với tỷ lệ chưa xác định tenant vì tenant không thuộc ba tag bắt buộc.
2. Gateway lấy user từ danh tính đã xác thực, model từ cấu hình định tuyến và feature từ endpoint đã đăng ký, rồi kiểm đủ cả ba trước khi gọi provider. Request máy dùng service identity hợp lệ; chỉ từ chối khi không xác định được giá trị bắt buộc, không bắt mọi request phải có tenant hoặc là người dùng tương tác.
3. Nên bắt đầu bằng showback để các tenant kiểm tra và làm rõ phần chưa phân bổ trước khi tính tiền thật. Rủi ro là các nhóm có thể chưa chủ động giảm chi phí vì chưa phải thanh toán trực tiếp; cần có người phụ trách và theo dõi ngân sách định kỳ.

## Bài 3 · Routing & cascade theo Pareto

1. 
2. 
3. 
4. 

## Bài 4 · Prompt caching

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 5 · Semantic-cache trap

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 6 · Log sampling

1. 
2. 
3. 
4. 

## Bài 7 · Cut-validation gate

1. 
2. 
3. 
4. 
