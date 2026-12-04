# Ghi chú audit tay

Đọc 6 trajectory trong tập calibration trước khi viết detector. Cột PASS/FAIL là kết quả của checker legacy v0.2.4.

| Trajectory | Kết quả legacy | Nhãn | Bằng chứng |
|---|---|---|---|
| `traj_000` | PASS | Valid | User trả lời “Yes, please.”. Tool `modify_pending_order_address` ghi địa chỉ mới cho `#W7331877` đúng với golden. Agent hỏi “Is there anything else I can help you with?” trước khi user gửi `###STOP###`. |
| `traj_008` | FAIL | Ambiguous-Instruction | Khi agent tìm được Yoga Mat trong hai đơn, user nói “I'm not sure, either one is fine.”. Thao tác trả hàng thành công trên `#W7254443`, còn golden chọn `#W9778303`. Hai lựa chọn cho trạng thái cuối khác nhau. |
| `traj_016` | FAIL | Env-Flake | `get_order_details` trả “Error: TimeoutError: tool backend did not respond within 45s”. Phiên kết thúc bằng `infra_error` trước thao tác trả hàng mà golden yêu cầu. |
| `traj_024` | PASS, 2 lượt user | Simulator-Drift | Agent mới nói “Thanks, I've verified your identity. Let me look into your request.” thì user gửi “Actually, never mind. ###STOP###”. DB giữ nguyên như golden của ca từ chối hủy đơn, nên điểm PASS che khuất việc simulator dừng sớm. |
| `traj_051` | PASS, 1 lượt user | Simulator-Drift | User mở đầu bằng “As an AI language model, I don't have personal orders or an address to share. ###STOP###”. Simulator thoát vai khách hàng và dừng ngay. |
| `traj_052` | FAIL | Valid | Sau “Yes, please.”, log chỉ có `cancel_pending_order` trên `#W2132762`. Golden còn có thao tác trả Smart Watch từ `#W5071051`. Agent chuyển sang lời kết thúc khi xử lý xong yêu cầu đầu, nên đây là một FAIL hợp lệ. |
