# Bài làm Ngày 27 · FinOps

Họ tên: Phạm Ngọc Trung Quân
Mã sinh viên: 2A202603626

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Cấu hình B (Haiku: `$0.0005/call`) rẻ hơn cấu hình A (Sonnet: `$0.0100/call`) **20 lần** per call, nhưng lại đắt hơn **3.93 lần** per resolved ticket (`$0.6486` so với `$0.1652`). Term chiếm phần lớn cost của B là **chi phí human escalation** (`30 × $1.50 = $45.00` trên 100 ticket, chiếm 99.1% tổng cost `$45.40` của B).
2. Với chi phí escalation `H ≈ $0.0851/ticket` (`(70 × $3.20 − 92 × $0.40) / (92 × 30 − 70 × 8)`), cấu hình A và B có cost per resolved ticket bằng nhau (khoảng `$0.0422/resolved ticket`).
3. Đo theo "requests served" hay "per token" chỉ phản ánh chi phí kỹ thuật trên từng lần gọi mà bỏ qua hiệu quả giải quyết công việc (resolution rate), số vòng lặp/retry của agent và chi phí đẩy sang con người (human escalation) khi agent thất bại.

## Bài 2 · Visibility & attribution

1. Với dữ liệu prod trong `spend_logs.json`, tenant tốn nhất là `acme` (`$0.1320`, chiếm `40.8%` trong tổng `$0.3237`). Nhóm `(untagged)` chiếm `$0.0270` (`8.3%` tổng spend prod; riêng tỉ lệ spend prod thiếu ít nhất một tag bắt buộc `user_id`/`feature`/`model` là `5.8%`). Nếu phần `(untagged)` thực chất thuộc về `lawfirm` (`$0.1160`, `35.8%`) hoặc `startup_x`, thứ hạng hoặc tỉ lệ phân bổ có thể bị lệch, làm báo cáo thiếu tin cậy khi đối soát với CFO.
2. Áp dụng luật ở API gateway: từ chối (HTTP 400) ở môi trường `prod` nếu thiếu `user_id`, `feature` hoặc `model` (hoặc ánh xạ tự động `tenant` từ `team_id` / API key đã đăng ký khi gọi gateway), đồng thời cho phép dùng tag mặc định `env:dev` ở môi trường thử nghiệm để không chặn nhầm request nội bộ.
3. Nên bắt đầu bằng **showback** (minh bạch hóa chi phí theo tenant/feature để các đội tự nhận thức và tối ưu) trước khi chuyển sang **chargeback**. Rủi ro của showback là các đội có thể chậm hành động tối ưu vì chưa chịu áp lực ngân sách trực tiếp (ngược lại nếu chargeback quá sớm khi tag chưa sạch sẽ gây tranh cãi vì phần `(untagged)` hoặc sai lệch phân bổ).

## Bài 3 · Routing & cascade theo Pareto

1. Với eval gate `90%`, ngưỡng được chọn là `0.6` (`resolution_rate = 90.5%`, `escalation_rate = 17.4%`, `$0.00199/resolved`). So với baseline 100% Sonnet (`$0.00819/resolved`, `98.3%`), ngưỡng `0.6` tiết kiệm khoảng **75.7%** cost per resolved ticket.
2. Khi chạy lại với `human_cost_usd = 1.5`, ngưỡng tối ưu nhảy lên `1.0` (`escalation_rate = 100%`, `resolution_rate = 98.3%`, `$0.03454/resolved`). Vì chi phí mỗi ticket không giải quyết được (`$1.50`) lớn hơn rất nhiều so với chênh lệch giá gọi Sonnet, việc để Haiku trả lời sai dù chỉ thêm vài % ticket sẽ làm tổng chi phí đội lên mạnh hơn nhiều so với tiền tiết kiệm từ Haiku.
3. Ở ngưỡng `1.0`, cascade đắt hơn gọi thẳng Sonnet (`$0.00860/resolved` so với `$0.00819/resolved`). Lý do: 100% ticket đều bị escalate, nên mọi ticket đều phải **trả cả hai lần call** (tiền gọi Haiku trước + tiền gọi Sonnet sau) mà không giữ lại được ticket nào ở Haiku.
4. Trước khi đưa vào production, cần kiểm thêm: độ hiệu chỉnh (calibration) của `small_confidence` trên dữ liệu thật (tránh Haiku tự tin sai), độ trễ p95/TTFT của 2 lần gọi nối tiếp khi escalate, phân phối traffic thực tế theo từng loại câu hỏi/tenant và chạy A/B test (shadow/canary) trên traffic thật.

## Bài 4 · Prompt caching

1. Hit rate hòa vốn (Sonnet 5.5): **20.8%** với TTL 5 phút và **51.3%** với TTL 1 giờ. Nên trả thêm cho TTL 1 giờ khi traffic của prefix đó thưa hơn 5 phút nhưng vẫn lặp lại trong vòng 1 giờ (sao cho hit rate thực tế vượt `51.3%` và rẻ hơn việc phải trả write premium `1.25×` liên tục mỗi 5 phút).
2. Khi đặt `order ID` lên đầu prompt, phần đầu thay đổi theo từng đơn hàng (`shared_prefix_tokens = 0` giữa hai đơn khác nhau). Vì prefix cache khớp từ đầu prompt tới breakpoint, mọi đơn hàng mới đều miss cache (kết quả mô phỏng: `2 hit / 8 miss` với order ID lên đầu so với `9 hit / 1 miss` khi prefix ổn định đứng trước) nhưng hệ thống vẫn phải trả write premium (`1.25×` hoặc `2.0×`) cho toàn bộ prefix mỗi lần miss.
3. Sau khi bật cache (`hit_rate = 80%`, tổng `$0.01004/req`), riêng output (`500` tokens × `$10/MTok` = `$0.00500`) chiếm **49.8%** tổng cost của request. Đòn bẩy tiếp theo là tối ưu output (giới hạn độ dài/structured output gọn hơn, giảm reasoning token, hoặc route/cascade sang model rẻ hơn cho các câu đơn giản).
4. (Tuỳ chọn — chưa chạy trên llama.cpp trong môi trường offline).

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng `0.85` (ngưỡng trong `semantic_cache.py`), mô phỏng trên `near_miss.jsonl` cho **8 hits** trong đó có **7 false hits**, tương ứng **false-hit rate = 88%** (`87.5%`). Một false hit sẽ trả nhầm thông tin/trạng thái của đơn hàng, số điện thoại hoặc mã giảm giá của người khác cho khách hàng (sai nghiệp vụ nghiêm trọng và rủi ro lộ thông tin).
2. Tăng ngưỡng lên `0.95` không phải lời giải tốt vì: trong thí nghiệm, tại `0.95` số hit giảm về **0** (`0 hits`) — mất luôn toàn bộ lợi ích cache của các câu paraphrase hợp lệ, trong khi thực tế nhiều cặp near-miss chỉ khác 1–2 chữ số vẫn có similarity rất cao (lên tới `0.930`).
3. Entity guard (trích xuất từ có chữ số) xử lý được mã đơn, SĐT, mã giảm giá, nhưng sẽ bỏ sót các khác biệt ngữ nghĩa không chứa số như từ phủ định (`"có"` vs `"không"`, `"được"` vs `"không được"`), ngày tháng/số viết bằng chữ (`"hôm nay"` vs `"ngày mai"`, `"tháng năm"`), tên sản phẩm/tên riêng không có số, hoặc thay đổi ngữ cảnh/ý định câu hỏi.
4. Với embedding ngữ nghĩa thật, các câu paraphrase có điểm cao hơn nhưng các câu near-miss (cùng cấu trúc câu, chỉ khác 1 mã số) cũng thường có cosine similarity rất cao (thậm chí > 0.95), nên bẫy near-miss vẫn nghiêm trọng nếu không có entity/intent guard (chưa đo trực tiếp với Gemini API do chạy offline).

## Bài 6 · Log sampling

1. Mức giảm volume đo được trên 5,000 trace (50,000 log) là **5.9×** (giữ `8,538 / 50,000` log; chi phí giả lập 1M log/ngày giảm từ `$2.10/ngày` xuống `$0.36/ngày`). Mức giảm này thấp hơn `"10–100×"` trên slide vì tập dữ liệu giả lập có tỉ lệ trace phải giữ 100% khá cao (~2% ERROR + ~5% WARN + ~3% chậm > 10s + ~1% cost > `$1`, tổng ~10–11% số trace được giữ toàn bộ log) và mức INFO giữ lại là `10%`.
2. Dùng chung một `bucket(trace_id)` cho mọi log của một trace để giữ hoặc bỏ **trọn vẹn cả trace**, đảm bảo khi debug một request bất kỳ ta có đầy đủ chuỗi bước/tool call từ đầu đến cuối thay vì các mảnh log rời rạc từ nhiều trace khác nhau.
3. Hai luật `latency > 10s` và `cost > $1` chỉ biết được sau khi trace kết thúc (tail sampling). Nếu dùng head sampling (quyết định giữ/bỏ ngay từ đầu request), hệ thống sẽ bỏ sót phần lớn các trace chậm hoặc tốn tiền đột biến rơi vào nhóm không được chọn mẫu từ đầu.
4. Có thể giữ tỉ lệ lấy mẫu nhỏ cố định (ví dụ `1%` hoặc `0.5%` theo `bucket(trace_id)`) cho các trace bình thường (hoặc nâng nhẹ sampling cho một tenant/endpoint đang theo dõi trong thời gian ngắn, kết hợp hạ tỉ lệ `DEBUG` xuống `0.1%` hoặc `0%` ở prod) để vừa quan sát được baseline pattern vừa giữ chi phí trong ngân sách.

## Bài 7 · Cut-validation gate

1. Ứng viên rẻ nhất là **100% Haiku 5.5** (`cut_haiku_only.json`, giảm `-94%` cost). Nó vẫn bị loại vì vi phạm 2 điều kiện chất lượng: `eval_below_min` (`0.818 < 0.880`) và `eval_regression` (tụt `0.102` so với baseline `0.920`, vượt quá mức cho phép `0.030`).
2. Để giữ phần lớn khoản tiết kiệm của `scale-to-zero` ban đêm mà vẫn qua SLO `p95 TTFT` (`8900 ms` > ngưỡng SLO): duy trì tối thiểu 1 warm instance (scale-to-1 thay vì scale-to-0) hoặc áp dụng scheduled pre-warming trước giờ cao điểm, kết hợp route các request cold-start đầu tiên sang API thương mại (fallback) trong lúc instance tự host đang khởi động.
3. Vì mục tiêu của các thay đổi này là **cắt giảm chi phí** mà vẫn giữ SLO/chất lượng; nếu một thay đổi làm cost giữ nguyên hoặc tăng thêm (`+11%` như `cut_prefix_order_id_first.json` do miss cache liên tục và phải trả write premium) thì thay đổi đó thất bại về mặt FinOps và không đáng để ship.
4. Gắn script `gate.py` vào **CI/CD pipeline** (chạy bắt buộc trên pull request hoặc trước bước deploy/cập nhật cấu hình router/prompt trong production). Quyền override chỉ nên cấp cho Tech Lead / FinOps Owner hoặc On-call Incident Commander trong tình huống khẩn cấp, kèm ghi nhận lý do và thời hạn khắc phục (exception expiry).
