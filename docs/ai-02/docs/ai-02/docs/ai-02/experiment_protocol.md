# Experiment Protocol – AI-02 (Draft)
- Mục tiêu: Đánh giá công bằng, tái lập được cho bài toán truy xuất & xếp hạng lời giải.

## 1. Split & chống leakage
- Chia train/val/test theo nhóm query/context/entity và mốc thời gian (cutoff) nếu có.
- Không chia ngẫu nhiên theo cặp để tránh rò rỉ ngữ cảnh.

## 2. Baseline bắt buộc (cùng split & candidate pool)
- Baseline 1: BM25.
- Baseline 2: Frozen embeddings.

## 3. Mô hình đề xuất & tái lập
- Fine-tune retrieval/reranker cục bộ; lưu code, config, seed, checkpoint/adapter và SHA-256 checksum.

## 4. Metric & slices
- Metric chính: NDCG@5, Recall@5, MRR, no-match precision/recall (kèm CI phù hợp).
- Slices bắt buộc: tài liệu cũ, nguồn mâu thuẫn, dữ liệu khách khác (ACL), không có nguồn (no-match).

## 5. Ablation
- Thực hiện tối thiểu 02 ablation thực chất (ví dụ: bỏ hard negatives, bỏ ràng buộc version/metadata).
