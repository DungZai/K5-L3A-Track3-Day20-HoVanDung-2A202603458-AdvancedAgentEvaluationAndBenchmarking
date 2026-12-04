# Report C-M1 — 2A202603458

Frozen at `2026-12-04T11:18:00+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `2bff7f85026f` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.12.10)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator failure streak was 12.0 min (limit 15.0 min).

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

- **Checker-Bug (`traj_018`, `retail_024`).** Agent nói “To confirm, I will return the Water Bottle from #W5954175 with refund to credit_card_9667041. Shall I proceed? (yes/no)” rồi gọi tool với chính thẻ đó. Golden hoàn tiền vào phương thức thanh toán gốc `credit_card_7598076` theo R3. Hai lần replay đưa đơn về cùng trạng thái `return requested` nên checker cũ chỉ nhìn trạng thái đã cho PASS. Strict checker thấy trường `return_payment_method_id` khác nhau và cho FAIL. Giữ task vì golden hợp lệ và checker đã pin bắt được lỗi này.
- **Simulator-Drift (`traj_024`, `retail_008`).** Sau khi agent nói “Thanks, I've verified your identity. Let me look into your request.”, user gửi “Actually, never mind. ###STOP###”. Simulator kết thúc trước khi agent giải thích rằng lý do hủy đơn nằm ngoài policy. Cả golden lẫn replay đều giữ DB nguyên vẹn nên PASS không phản ánh việc simulator đã cắt ngắn hội thoại. Gắn cờ để theo dõi ca này.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  |  |  |  | 47 | 0.47 |  |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  |  |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

Run 0 pass^1 was 43.0% and Run 3 was 90.0%, a gap of +47.0 percentage points. Harness +24.0 pp (+51.1% of the gap), Simulator +7.0 pp (+14.9% of the gap), Model +16.0 pp (+34.0% of the gap). Fixing Harness is priority #1 because it had the largest absolute change. The replication residual (GV reference minus Run 3) was +0.0 pp.

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6632 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

- **Harness / Infra Error (70/180 trial).** Có 67 ca với phản hồi tool bị cắt trước thao tác ghi thành công và 3 ca kết thúc vì lỗi hạ tầng. Trong N21, harness nên đọc và phân tích JSON đầy đủ, rồi đưa vào ngữ cảnh các trường có cấu trúc mà agent cần để nhận diện đúng đơn, sản phẩm, biến thể và phương thức thanh toán. Đo số trial có lỗi do cắt phản hồi trên cùng 180 trial, đối chiếu mốc 67 và theo dõi `pass^1`, `pass^4` cùng P95 để phát hiện chi phí độ trễ tăng.
- **Tool Schema / Arg Error (9/180 trial).** Năm ca đổi địa chỉ thiếu đối số `address`. Bốn ca còn lại thiếu `reason` hoặc `payment_method_id`. Trong N21, kiểm tra kiểu và trường bắt buộc theo schema ngay trước khi gọi write tool. Khi thiếu trường, đưa lỗi cụ thể cho agent để dựng lại đối số từ dữ liệu đã xác nhận. Nếu vẫn thiếu thông tin, hỏi user trước khi ghi. Đo số trial có lỗi đối số chưa được khôi phục trên cùng 180 trial, đối chiếu mốc 9 và theo dõi `pass^1`.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
