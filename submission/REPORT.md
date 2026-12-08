# LAB 22 · Báo cáo: engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

Nhóm: phihoang1709 · Máy: Intel Core i7-12700H (14 nhân / 20 luồng), 39,7 GB RAM, GPU tích hợp Intel Iris Xe (không có GPU rời, chỉ chạy CPU) · Engine + phiên bản: llama.cpp b12977 (llama-server 1.1.1-dev, commit 1579b0254, bản Windows CPU x64)
Model: Qwen3-8B (Q4_K_M và Q8_0 từ Qwen/Qwen3-8B-GGUF; BF16 từ unsloth/Qwen3-8B-GGUF) · Ngày đo: 08/12/2026

## Khuyến nghị

[điền 2–3 câu: dùng engine nào, bản quant nào, mấy slot (-np); throughput hoặc goodput tại knee dưới SLO; bản đó qua gate hay không.]

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | [điền tên file] | `results/quant.json` |
| Số slot (-np) | [điền] | `results/sweep.json` |
| Knee dưới SLO (req/s) | [điền] | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ 2 s · ITL ≤ 100 ms | |

## 1 · KV calculator

[điền: bytes/token của ba config, công thức đã dùng, và so sánh với số llama-server báo ở cùng -c. Lệch bao nhiêu, vì sao.]

## 2 · Thứ tự prompt

Dự đoán (viết trước khi chạy steps/2, chưa nhìn số đo trên máy này): prefix cache khớp từ đầu chuỗi, nên A chỉ tính lại phần cuối (~40-60 token mỗi lượt) — TTFT trung vị cỡ 1-2 s, cache_n ≈ 2.990. B phải tính lại gần cả 3.032 token mỗi lượt: với tốc độ prefill đo riêng trước đó bằng llama-bench (36,4 token/s), TTFT trung vị của B ≈ 3.032 / 36,4 ≈ 83 s, chậm hơn A khoảng 40-50 lần. `--cache-reuse 256` không cứu được B: trong b12977, vòng reuse chỉ bỏ qua phần thừa nằm trong cache, không bỏ qua token mới của prompt, nên một token giờ đã đổi ở đầu chặn mọi khớp phía sau — TTFT của B (reuse 256) ≈ B (reuse 0). Cơ sở của dự đoán là cơ chế prefix cache như README/guide mô tả, chưa phải số đo trên máy này.

[điền kết quả: TTFT trung vị của A, B (reuse 0), B (reuse 256) và cache_n; kết quả có khác dự đoán không, vì sao.]

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

Ngưỡng (đã ghi trong `submission/gate.json` và commit trước khi đo): mean KLD ≤ 0,05; tỉ lệ trùng token đầu ≥ 90 %; tụt điểm tiếng Việt ≤ 5 điểm % so với bản lớn nhất. Lý do: trợ lý trả lời những dữ kiện tra được (biển số, giờ, khối lượng) nên một token đổi là một câu sai — chấp nhận lệch phân phối nhỏ và tối đa 1/10 vị trí đổi token đứng đầu; 30 câu chỉ phát hiện được mức chênh vượt nhiễu ±1-2 câu nên cửa 3 cho phép tối đa 5 điểm %.

[điền: bảng kích thước, tg t/s ± độ lệch, pp t/s, mean KLD, same-top %, điểm tiếng Việt, qua/trượt gate. Quant tăng tốc pha nào, không tăng tốc pha nào?]

![Quant ladder](../results/quant.svg)

## 4 · Knee

SLO ghi trước khi đo: TTFT p95 ≤ 2 s, ITL ≤ 100 ms. Dự đoán trước khi đo: máy chỉ có CPU, decode bị chặn bởi băng thông bộ nhớ nên decode theo lô gần như miễn phí — knee của `-np 2` cao hơn hẳn `-np 1`; `-np 4` không cao hơn `-np 2` (hoặc chỉ nhỉnh hơn chút) nhưng ITL xấu đi theo số slot.

[điền kết quả: p95 TTFT theo rate cho từng -np, knee của từng đường, đổi lại ITL thế nào khi thêm slot.]

![Knee](../results/sweep.svg)

## Giới hạn

[điền: điều gì có thể làm số của bạn sai hoặc không áp dụng được ở nơi khác: máy đang chạy app khác, số lần lặp, model nhỏ hơn đề, tập văn bản KLD nhỏ, task tiếng Việt chỉ 30 câu…]
