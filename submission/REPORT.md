# LAB 21 · Báo cáo thực nghiệm

Hình thức cá nhân: Phạm Văn Nam · MSSV: 2A202603681 · Lớp: L3A (theo tên repo) · Track LogiX · Model: `Qwen/Qwen3-0.6B`.
Repo: https://github.com/NamPham1012/K5-L3A-Track3-Day21-PhamVanNam-2A202603681-LoRASFT · Đã nộp link LMS theo xác nhận của người dùng.
Công cụ AI đã dùng: Codex, hỗ trợ thực nghiệm và báo cáo.

Artifact trên Google Drive (bất kỳ ai có liên kết đều có quyền xem): [thư mục](https://drive.google.com/drive/folders/1AxKIsZ50W3ApFNS4SQHmtShPiyP9m0Aq), [adapter LoRA ZIP](https://drive.google.com/file/d/1RttRBs7gbD_btPxWfvzt2M9P1ny7K1D4/view), [GGUF F16](https://drive.google.com/file/d/1Qy1Jsrqdp31ZXJfOG5QpPiyz25wbhG9q/view), [GGUF Q8_0](https://drive.google.com/file/d/15CQJ-20QRgqFPwgwMiJhs9q5AE64vhDZ/view), [GGUF Q4_K_M](https://drive.google.com/file/d/1bFrJj5NaQkLbvmX5scnyUgCGJ-NY6IEG/view).

## 1 · Mask audit

Chạy `steps/1_mask_audit.py` với tokenizer Qwen3: mẫu A-0002, quyết định 3/4, 37/1.194 token (3,1%) mang loss; tool result không mang loss và prompt suy luận là tiền tố của dòng train. Chế độ `all-assistant` và `everything` lần lượt có 106 và 1.194 token theo bộ đếm của audit; chỉ 1/4 lượt khớp tiền tố nếu render nguyên trajectory. Nhận xét nằm trong `submission/mask_audit.md` và cần được thành viên đọc, hiểu.

## 2 · Dữ liệu và train

Dữ liệu có 840 task (360 train và 60 dev cho mỗi contract), pool 1.058 trajectory, còn 782 sau lọc verdict và 727 sau khử trùng; 1.040 dòng quyết định tool, không có task dev trong tập train. Train LoRA r=16, α=32, all-linear, learning rate 2e-4, 1 epoch, batch 1, effective batch 8, bf16; 10.092.544 tham số train được, 130 bước. Smoke 32 dòng hoàn tất trong 48 giây; train đầy đủ ghi nhận 1.797 giây (bao gồm thời gian gián đoạn theo dõi). Adapter và metadata ở `adapters/n21-lora/`.

Máy Windows dùng RTX 4050 Laptop 6 GiB, driver 560.92 và PyTorch 2.6.0+cu124 trong `.venv-lab21`. Tensor CUDA chạy thành công. Smoke offline đầu tiên thiếu kernel cache; chạy online gặp `ModuleNotFoundError: No module named 'triton'` trong kernel tùy chọn của Transformers. Đặt `USE_HUB_KERNELS=0` và chạy offline đã hoàn tất smoke và train.

## 3 · So sánh và regression

Đánh giá live trên cùng 20 dev task đầu tiên của mỗi contract, k=3, temperature 0,7, batch 1. Xem `results/summary.md`, `results/compare.json` và các file trial để kiểm tra chi tiết.

| Phép đo | pass¹ | pass³ | token / lượt giải được |
|---|---:|---:|---:|
| Base tool zero | 0,17 | 0,15 | 10.432 |
| Base tool few | 0,37 | 0,35 | 11.186 |
| Adapted tool zero | 1,00 | 1,00 | 3.052 |
| Base SQL few | 0,33 | 0,15 | 1.518 |
| Adapted SQL few | 0,38 | 0,25 | 1.332 |

Baseline mạnh nhất là base few: adapter tăng pass³ từ 0.35 lên 1.00 trên lát tool này. SQL là contract không train: pass³ tăng 0,10 trên lát SQL này, không quan sát thấy regression theo phép đo đó. Mẫu nhỏ và kết quả lấy mẫu không bảo đảm các chênh lệch sẽ giữ trên toàn bộ dev.

## 4 · Export

Đã merge adapter và chuyển thành GGUF bằng llama.cpp b12977; đánh giá lại live trên cùng 20 task tool, k=3 qua llama-server Vulkan, có gửi `enable_thinking=false`. Cả ba GGUF đều chứa chat template. `results/export.json` tổng hợp từ các file đánh giá `results/export-*.json`; do Windows không được script tự tải binary hỗ trợ, dùng binary Windows b12977 và gọi các hàm export/evaluate của dự án trực tiếp.

| Model | Kích thước MB | pass¹ | pass³ |
|---|---:|---:|---:|
| Adapter HF | — | 1,00 | 1,00 |
| GGUF F16 | 1.198,2 | 0,9833 | 0,95 |
| GGUF Q8_0 | 639,4 | 0,9833 | 0,95 |
| GGUF Q4_K_M | 396,7 | 1,00 | 1,00 |

F16 và Q8 giảm 0,05 pass³ so với HF trong lượt thử này; Q4 bằng HF. Đây là so sánh các lượt lấy mẫu trên slice nhỏ, không chứng minh riêng lượng tử hóa gây chênh lệch. File gốc ở `out/`; các link Drive nằm ở đầu báo cáo.

## 5 · Kiểm chứng và giới hạn

`pytest -q -p no:cacheprovider tests`: 43 passed trong môi trường biệt lập. Cần đọc và hiểu nhận xét mask, xác nhận tỷ lệ đóng góp nếu cần trước khi nộp.
