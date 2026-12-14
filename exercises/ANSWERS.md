# Bài làm Ngày 27 · FinOps

Họ tên: Nguyễn Đức Khương Lam

Mã sinh viên: 2A202604020

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. [Kết quả chạy](cost_ledger.txt): Haiku rẻ hơn Sonnet 20 lần mỗi lượt gọi. Nhưng B tốn 0,6486 USD/ticket giải quyết được, cao gấp 3,93 lần A (0,1652 USD). Chi phí chuyển người xử lý của B là 45 USD trong tổng 45,4 USD.
2. Gọi chi phí chuyển người là x USD/ticket. Với 100 ticket, A tốn 3,2 + 8x và giải quyết được 92 ticket; B tốn 0,4 + 30x và giải quyết được 70 ticket. Từ (3,2 + 8x)/92 = (0,4 + 30x)/70, hai cấu hình hòa vốn tại x ≈ 0,0851 USD, cùng tốn khoảng 0,04218 USD/ticket giải quyết được.
3. Giá token và số request chưa tính đến kết quả xử lý. Model rẻ nhưng gọi nhiều lần hoặc chuyển nhiều ticket sang người có thể tốn hơn. Cần tính tổng chi phí trên số ticket agent giải quyết được.

## Bài 2 · Visibility & attribution

1. [Showback](showback.md) ghi acme cao nhất trong phần đã phân bổ: 0,1320 USD (40,8%). Nhóm chưa có tenant là 0,0270 USD (8,3%); nếu khoản này thuộc lawfirm thì lawfirm sẽ vượt acme. Spend thiếu tag bắt buộc là 5,8%, khác với phần thiếu tenant vì tenant không phải tag bắt buộc.
2. Gateway lấy user từ danh tính đã xác thực, model từ cấu hình định tuyến và feature từ endpoint đã đăng ký, rồi kiểm đủ ba giá trị trước khi gọi provider. Request tự động dùng danh tính dịch vụ. Chỉ từ chối khi thiếu giá trị bắt buộc, không chặn vì thiếu tenant.
3. Bắt đầu bằng showback để các tenant kiểm tra chi phí và làm rõ khoản chưa phân bổ trước khi thu tiền. Rủi ro là các nhóm ít chủ động tiết kiệm vì chưa phải trả trực tiếp; cần theo dõi ngân sách với người phụ trách.

## Bài 3 · Routing & cascade theo Pareto

1. Với gate 90%, ngưỡng được chọn là 0,6: giải quyết 90,5%, tốn khoảng 0,00199 USD/ticket giải quyết được. So với Sonnet trực tiếp (0,00819 USD), mức tiết kiệm là 75,6%. [Bảng quét ngưỡng](pareto.csv).
2. Khi chi phí chuyển người là 1,5 USD/ticket, ngưỡng tốt nhất trong cascade tăng từ 0,6 lên 1,0. Giảm số ticket sai giúp giảm chi phí chuyển người. Tuy vậy, cascade tốn 0,03454 USD/ticket giải quyết được, vẫn cao hơn gọi Sonnet trực tiếp (0,03413 USD) khoảng 1,2%; trong trường hợp này nên chọn Sonnet trực tiếp.
3. Khi chưa tính chi phí người xử lý, ngưỡng 1,0 đắt hơn Sonnet trực tiếp: 0,00860 so với 0,00819 USD/ticket giải quyết được. Mọi ticket đều gọi Haiku rồi gọi thêm Sonnet, nên trả tiền cả hai mà có cùng tỷ lệ giải quyết. Khi tính 1,5 USD chuyển người, mọi ngưỡng đã quét đều đắt hơn Sonnet trực tiếp.
4. Cần đánh giá trên ticket thực tế, có đủ nhóm dễ, khó và từng tenant. Kiểm tra confidence có phù hợp với độ đúng, tỷ lệ giải quyết, chi phí retry/tool/người xử lý và độ trễ. Thử trên một phần lưu lượng trước, theo dõi kết quả và có cách quay về cấu hình cũ.

## Bài 4 · Prompt caching

1. Với Sonnet, hit rate hòa vốn là 20,8% cho TTL 5 phút và 51,3% cho TTL 1 giờ. Chọn TTL 1 giờ khi nhiều request dùng lại prefix sau 5 phút và phần tiết kiệm tăng thêm đủ bù giá ghi cao hơn. Cần so chi phí theo hit rate thực tế của hai TTL.
2. Đặt order ID đầu prompt làm phần đầu thay đổi theo đơn, nên khó dùng lại cache. Lần miss vẫn phải ghi prefix với giá cao hơn input thường. Trong 10 request mẫu, prefix ổn định trước có 9 hit/1 miss; order ID trước có 2 hit/8 miss do chỉ trùng lại hai mã đơn.
3. Cache hit 80% giảm chi phí từ 0,02140 xuống 0,01004 USD/request, tương ứng 64.200 xuống 30.120 USD/tháng ở tải của đề. Output tốn 0,005 USD, chiếm khoảng 49,8% chi phí sau cache. Bước tiếp theo là rút ngắn câu trả lời và giới hạn output vừa đủ, đồng thời kiểm tra chất lượng.
4. Không thực hiện thí nghiệm llama.cpp tùy chọn.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0,85 có 8 hit, trong đó 7 hit sai: false-hit rate là 87,5%. Khách có thể nhận thông tin của đơn hàng hoặc số điện thoại khác. Thêm entity guard còn 1 hit đúng và không có hit sai trên bộ dữ liệu này.
2. Tăng lên 0,95 làm cả hit đúng lẫn hit sai về 0 trong tập mẫu. Cache không còn giúp tiết kiệm. Cần kiểm tra thông tin quyết định đáp án, không chỉ tăng ngưỡng giống nhau.
3. Guard chỉ lấy các từ có chữ số, nên bỏ sót khác biệt như “có” và “không”, tên người hoặc ngày tháng viết bằng chữ. Hai câu không có chữ số vẫn có thể qua guard dù cần đáp án khác nhau.
4. Không chạy embedding thật. Embedding tốt hơn giúp nhận ra câu diễn đạt lại, nhưng không tự giảm bẫy near-miss. Bẫy có thể nặng hơn nếu câu khác mã đơn cũng được chấm rất giống nhau. Vẫn cần entity guard và đo cả hit đúng lẫn hit sai.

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
