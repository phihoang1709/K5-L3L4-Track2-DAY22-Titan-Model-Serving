# LAB 22 · Báo cáo: engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

Nhóm: phihoang1709 · Máy: Intel Core i7-12700H (14 nhân / 20 luồng), 39,7 GB RAM, GPU tích hợp Intel Iris Xe (không có GPU rời, chỉ chạy CPU) · Engine + phiên bản: llama.cpp b12977 (llama-server 1.1.1-dev, commit 1579b0254, bản Windows CPU x64)
Model: Qwen3-8B (Q4_K_M và Q8_0 từ Qwen/Qwen3-8B-GGUF; BF16 từ unsloth/Qwen3-8B-GGUF) · Ngày đo: 08/12/2026

## Khuyến nghị

Chưa có cấu hình được đo nào đáp ứng SLO, nên chưa khuyến nghị triển khai và chưa xác định được số slot hay knee. Với llama.cpp b12977 trên CPU, Qwen3-8B-Q4_K_M qua gate và nhanh hơn Q8 ở decode, là ứng viên để tiếp tục tối ưu; tại mức tải thấp nhất đã thử 0,055 request/s, goodput dưới SLO bằng 0 cho cả ba cấu hình. Cần đo các mức thấp hơn và cải thiện độ trễ trước khi chọn cấu hình phục vụ.

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | Qwen3-8B-Q4_K_M.gguf (ứng viên thử tiếp, qua gate) | `results/quant.json` |
| Số slot (-np) | Chưa chọn: 1, 2, 4 đều chưa đạt SLO | `results/sweep.json` |
| Knee dưới SLO (req/s) | Chưa xác định trong các mức đã đo | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ 2 s · ITL ≤ 100 ms | |

## 1 · KV calculator

bytes/token = 2 (K và V) × layers × kv_heads × head_dim × 2 byte (f16). Qwen3-0.6B và 1.7B: 114.688 B (28 × 8 × 128 × 4); Qwen3-4B và 8B: 147.456 B (36 × 8 × 128 × 4); Qwen3-14B: 163.840 B (40 × 8 × 128 × 4). Ở `-c 4096` với Qwen3-8B-Q4_K_M: f16 tính 576,00 MiB, llama-server báo 576,0 MiB (lệch 0,00 %); KV q8_0 (`-ctk q8_0 -ctv q8_0 -fa on`) tính 306,00 MiB, server báo 306,0 MiB (lệch 0,00 %), vì mỗi phần tử q8_0 chiếm 34/32 byte thay vì 2 byte. Lệch 0 %: Qwen3 dùng attention chuẩn (GQA, 8 KV head, head_dim 128), không có sliding window hay layer tuyến tính, nên công thức đúng nguyên. Với 8B, KV f16 ở 32k token là 4.608 MiB.

## 2 · Thứ tự prompt

Dự đoán (viết trước khi chạy steps/2, chưa nhìn số đo trên máy này): prefix cache khớp từ đầu chuỗi, nên A chỉ tính lại phần cuối (~40-60 token mỗi lượt) — TTFT trung vị cỡ 1-2 s, cache_n ≈ 2.990. B phải tính lại gần cả 3.032 token mỗi lượt: với tốc độ prefill đo riêng trước đó bằng llama-bench (36,4 token/s), TTFT trung vị của B ≈ 3.032 / 36,4 ≈ 83 s, chậm hơn A khoảng 40-50 lần. `--cache-reuse 256` không cứu được B: trong b12977, vòng reuse chỉ bỏ qua phần thừa nằm trong cache, không bỏ qua token mới của prompt, nên một token giờ đã đổi ở đầu chặn mọi khớp phía sau — TTFT của B (reuse 256) ≈ B (reuse 0). Cơ sở của dự đoán là cơ chế prefix cache như README/guide mô tả, chưa phải số đo trên máy này.

Đo 10 lượt mỗi biến thể sau warm-up. TTFT trung vị: A/reuse 0 **2,945 s** (2945 ms), B/reuse 0 **88,418 s** (88418 ms), B/reuse 256 **87,279 s** (87279 ms). Trung vị `cache_n` lần lượt là 2.990, 14 và 14 token; `prompt_n` là 42, 3.018 và 3.018 token. A nhanh hơn B/reuse 0 khoảng 30 lần. Kết quả xác nhận hướng dự đoán: thời gian thay đổi ở đầu phá khớp prefix, và reuse 256 không khôi phục được cache; mức tăng tốc thấp hơn dự đoán 40–50 lần. Chỉ đo 10 thay vì 20 lượt vì CPU chậm; `verify.py` vẫn yêu cầu 20 lượt.

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

Ngưỡng (đã ghi trong `submission/gate.json` và commit trước khi đo): mean KLD ≤ 0,05; tỉ lệ trùng token đầu ≥ 90 %; tụt điểm tiếng Việt ≤ 5 điểm % so với bản lớn nhất. Lý do: trợ lý trả lời những dữ kiện tra được (biển số, giờ, khối lượng) nên một token đổi là một câu sai — chấp nhận lệch phân phối nhỏ và tối đa 1/10 vị trí đổi token đứng đầu; 30 câu chỉ phát hiện được mức chênh vượt nhiễu ±1-2 câu nên cửa 3 cho phép tối đa 5 điểm %.

Base logits được tự tính từ Qwen3-8B BF16, 8 chunk × 512 token; mỗi benchmark lặp 3 lần. Điểm Việt so với Q8_0, bản lớn nhất trong hai bản quant.

| Model | GiB | tg128 token/s | pp512 token/s | Mean KLD | Same-top | Tiếng Việt | Gate |
|---|---:|---:|---:|---:|---:|---:|---|
| Qwen3-8B-Q4_K_M | 4,68 | 5,15 ± 0,72 | 26,73 ± 18,54 | 0,015166 | 90,294% | 24/30 (80%) | Qua |
| Qwen3-8B-Q8_0 | 8,11 | 3,71 ± 0,09 | 22,51 ± 0,15 | 0,000587 | 97,157% | 24/30 (80%) | Qua |

Q4 decode nhanh hơn Q8 khoảng 39%; Q4 cũng có trung bình prefill cao hơn, nhưng độ lệch chuẩn rất lớn (18,54 token/s), nên chưa đủ tin cậy để kết luận prefill được tăng tốc. Q4 qua cửa phân phối sát ngưỡng same-top 90%; cả hai cùng điểm trên 30 câu. Cửa context dài chưa đo.

![Quant ladder](../results/quant.svg)

## 4 · Knee

SLO ghi trước khi đo: TTFT p95 ≤ 2 s, ITL ≤ 100 ms. Dự đoán trước khi đo: máy chỉ có CPU, decode bị chặn bởi băng thông bộ nhớ nên decode theo lô gần như miễn phí — knee của `-np 2` cao hơn hẳn `-np 1`; `-np 4` không cao hơn `-np 2` (hoặc chỉ nhỉnh hơn chút) nhưng ITL xấu đi theo số slot.

Tải open-loop Poisson, cùng seed 22, prefix dùng chung, 20 request/mức, 32 token đầu ra; warm-up từng slot, context 4096 token/slot, timeout 120 s. Script dừng mỗi đường ngay tại mức đầu vì p95 vượt 2,5 lần SLO.

| Slot | Rate đề nghị (req/s) | TTFT p95 (s) | ITL p50 (ms) | Hoàn thành (req/s) | Goodput (req/s) | Knee đã đo |
|---:|---:|---:|---:|---:|---:|---|
| 1 | 0,055 | 14,68 | 205 | 0,0536 | 0 | Chưa tìm thấy |
| 2 | 0,055 | 13,65 | 296 | 0,0535 | 0 | Chưa tìm thấy |
| 4 | 0,055 | 7,10 | 354 | 0,0535 | 0 | Chưa tìm thấy |

Cả 60 request hoàn tất; các điểm được đánh dấu ổn định theo phép đo của script nhưng đều vượt TTFT p95 2 s và ITL trung vị cũng vượt 100 ms. Thêm slot làm p95 tại mức này giảm nhưng ITL tăng; không thể xác nhận dự đoán về knee. Không đo các mức thấp hơn 0,055 nên không thể kết luận không tồn tại knee ở mức thấp hơn.

![Knee](../results/sweep.svg)

## Giới hạn

Máy dùng CPU và có thể chịu ảnh hưởng ứng dụng khác, nhiệt độ và bộ nhớ; tốc độ lặp ba lần, riêng prefill Q4 biến động lớn. Prompt chỉ đo 10 lượt mỗi biến thể thay vì 20; `verify.py` báo thiếu lượt dù README cho phép khi máy chậm. KLD chỉ dùng 8 chunk; 30 câu tiếng Việt không đại diện toàn bộ nghiệp vụ và không chứng minh an toàn khi triển khai. Chưa kiểm tra context dài. Sweep chỉ đo một mức tải mỗi số slot do dừng sớm khi vượt SLO, vì vậy `verify.py` báo thiếu mức tải và không xác định được knee; cần đo thêm mức thấp hơn và lặp lại trên tải thực tế.
