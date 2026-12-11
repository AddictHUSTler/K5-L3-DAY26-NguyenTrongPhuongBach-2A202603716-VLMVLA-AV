# Báo cáo Day 26 · Lái xe hai hệ có người giám sát · Nhánh AV

- Họ tên: Nguyen Trong Phuong Bach
- MSSV: 2A202603716
- Repo: https://github.com/AddictHUSTler/K5-L3-DAY26-NguyenTrongPhuongBach-2A202603716-VLMVLA-AV

Lấy số đo từ `src/av/results.json` và `src/av/results/*.csv`. Mọi kết quả là mô phỏng trên AI20K-AV-SIM (ToyVLM tiêm lỗi, người lái expert, giao thông kịch bản). Seed tuning: 1243518013, 1223302362, 1693295933, 1496980754, 1492501876. Seed eval: 21856906, 596923215, 290612483, 400840600, 1412058423.

Lần chạy lại: `guard` chạy 2 lần. Lần 2 là `guard --fallback` để thêm bonus B+, cùng `solution.py`, cùng seed; bảng tuning, guard được chọn và số eval giống hệt lần 1. Các thí nghiệm khác chạy 1 lần.

## 0. Dự đoán so với kết quả

| TN | Dự đoán (chép từ `results.json`) | Kết quả đo | Đúng / sai | Vì sao |
|---|---|---|---|---|
| A | Hạ tau từ vô cùng xuống 0,2 sẽ tăng takeover/lần vì cổng từ chối thêm đề xuất có K mẫu bất đồng; va chạm giảm ít vì lỗi confident có K mẫu đồng thuận nên cổng tau không thấy, AUROC unsure cao còn confident gần 0,5. | Tuning, guard mặc định: takeover/lần 7,8 (τ ∞) → 8,0 (0,4) → 9,2 (0,2); va chạm 0/5 ở mọi τ. AUROC unsure 0,86, confident 0,34 | Đúng một phần | Takeover tăng và AUROC unsure cao đúng như đoán. Va chạm không giảm vì guard mặc định đã đưa va chạm về 0 ngay cả khi τ = ∞. AUROC confident thấp hơn hẳn 0,5 chứ không gần 0,5: lỗi confident có u = 0, còn đề xuất sạch đôi khi có 1 mẫu lệch (u = 0,2), nên lỗi confident trông "chắc chắn hơn" đề xuất đúng |
| B | Với cổng tau tắt, không guard sẽ có va chạm vì đề xuất đổi làn sai hay không có làn vẫn được chạy; guard làn giảm va chạm, thêm TTC bắt được lỗi confident KEEP khi xe trước chậm nhưng TTC 4,5 s làm takeover/lần tăng. | Tuning, τ = ∞: none 2/5 va chạm, lane 0/5, takeover/lần lane 7,6 → lane_ttc4.5 7,8 | Đúng phần lớn | Va chạm của none và lane đúng như đoán. TTC chỉ thêm 0,6 lý do `ttc`/lần ở 4,5 s và không giảm số đề xuất lỗi đã chạy (3,2 → 3,4/lần): khi guard làn đã có, lỗi còn lại ít khi là KEEP vào xe chậm |
| C | Ở độ trễ 0,25 và 0,5 s cổng tuổi gần như không đổi kết quả; ở 2 s mọi đề xuất đã cũ hơn STALE_S 1,5 s nên cổng bật làm takeover_frac gần 100% và thời gian tới đích dài hơn, còn cổng tắt có thể va chạm nhiều hơn. | 0,25 và 0,5 s: bật/tắt giống hệt. 2 s: `takeover_frac` 0,96 khi bật, 0,27/0,23 khi tắt; tắt có 1/5 va chạm ở cả hai tập | Đúng, nhưng thiếu mốc 1 s | Không đoán được 1 s mới là chỗ cổng tuổi đắt nhất: 16,4 takeover/lần (tuning) vì kế hoạch đang chạy hết hạn trước khi đề xuất kế tiếp về (xem mục 2) |
| E | Sau takeover ép 2 s lúc bận, resume chạy lại kế hoạch cũ đã lỗi thời nên guard từ chối ngay, reject sau hand-back và takeover/lần cao hơn replan; lúc vắng hai cách gần như bằng nhau so với đối chứng không ép. | Eval, bận: resume 11,6 takeover/lần, 7,0 reject sau hand-back; replan 6,6 và 1,6. Vắng: resume 11,0 và 6,4; replan 8,8 và 2,8 | Lúc bận đúng, lúc vắng sai | Kế hoạch cũ bị coi là cũ (`stale`) vì đã chờ hết hold 2 s, không phụ thuộc giao thông đông hay vắng. Nên resume gây takeover lặp ở cả hai lúc |

## 1. Độ bất định và thiết kế guard (TN A, B)

Seed tuning. Mỗi ô: tới đích / va chạm (trên 5), takeover/lần.

| τ | ∞ (tắt) | 0,6 | 0,4 | 0,2 |
|---|---|---|---|---|
| TN A | 5 / 0, 7,8 | 5 / 0, 7,8 | 5 / 0, 8,0 | 5 / 0, 9,2 |

| Guard | none | contract | lane | lane_ttc1.5 | lane_ttc3 | lane_ttc4.5 |
|---|---|---|---|---|---|---|
| TN B | 3 / 2, 0,0 | 2 / 3, 2,0 | 5 / 0, 7,6 | 5 / 0, 7,6 | 5 / 0, 7,8 | 5 / 0, 7,8 |

- τ được chọn: 0,6 (hoà với ∞ trên cả ba tiêu chí, `choose` lấy giá trị nhỏ hơn). Trên 5 seed eval: tới đích 4/5, va chạm 1/5, takeover/lần 5,2.
- Guard được chọn: lane (hoà với lane_ttc1.5, `choose` lấy tên nhỏ hơn). Trên 5 seed eval: tới đích 4/5, va chạm 1/5, takeover/lần 4,2.
- Va chạm eval của cả hai cấu hình đều ở seed 1412058423 (tiến độ 0,69 quãng đường). Ở seed này τ 0,6 vẫn để 7 đề xuất lỗi chạy, guard lane để 5.
- AUROC của độ bất đồng K mẫu (`tau.info`, τ = ∞, 431 đề xuất, 26 % lỗi): chung 0,58, lỗi `unsure` 0,86 (41 đề xuất), lỗi `confident` 0,34 (52 đề xuất). Cổng τ chỉ đo độ bất đồng giữa K mẫu. Lỗi `unsure` có K mẫu tản ra nên u cao, cổng thấy. Lỗi `confident` có 5 mẫu cùng một hành động sai nên u = 0, thấp hơn cả đề xuất sạch, vì vậy hạ τ không bao giờ chặn được nó. Đó cũng là lý do hạ τ từ ∞ xuống 0,2 chỉ tăng takeover/lần (7,8 → 9,2) mà số đề xuất lỗi đã chạy chỉ giảm từ 3,2 xuống 2,6/lần.
- Guard nào bắt được lỗi `confident`: guard kiểm lời đề xuất trên giao thông nhận thức được (lane, lane_ttc*). Nó không cần biết K mẫu có đồng thuận không, chỉ hỏi "làn đích có tồn tại không, có xe không, TTC có đủ không". Với τ = ∞ trên seed tuning, số đề xuất lỗi đã chạy giảm từ 15,8/lần (none) và 9,8/lần (contract) xuống 3,2/lần (lane), va chạm từ 2/5 và 3/5 về 0/5. Chỉ kiểm hợp đồng thì không đủ vì lỗi `confident` có định dạng đúng.

## 2. Độ trễ và cổng tuổi quan sát (TN C)

τ = 0,4, guard mặc định, `replan`. Mỗi ô: tới đích / va chạm / timeout (trên 5), takeover/lần.

| Độ trễ | Tuning, cổng tắt | Tuning, cổng bật | Eval, cổng tắt | Eval, cổng bật |
|---|---|---|---|---|
| 0,25 s | 5 / 0 / 0, 8,6 | 5 / 0 / 0, 8,6 | 5 / 0 / 0, 6,8 | 5 / 0 / 0, 6,8 |
| 0,5 s | 5 / 0 / 0, 8,0 | 5 / 0 / 0, 8,0 | 4 / 0 / 1, 7,6 | 4 / 0 / 1, 7,6 |
| 1 s | 5 / 0 / 0, 4,4 | 4 / 0 / 1, 16,4 | 5 / 0 / 0, 3,8 | 3 / 1 / 1, 14,6 |
| 2 s | 4 / 1 / 0, 3,2 | 5 / 0 / 0, 1,0 | 4 / 1 / 0, 2,4 | 5 / 0 / 0, 1,0 |

- Cổng tuổi bắt đầu đổi kết quả ở độ trễ 1 s. Ở 0,25 và 0,5 s hai cột giống hệt (0 lý do `stale`). Ở 1 s bật cổng làm takeover/lần tăng từ 4,4 lên 16,4 (tuning) và 3,8 lên 14,6 (eval), tất cả do `stale`, và kết quả eval xấu đi (3/5 tới đích, 1 va chạm, 1 timeout so với 5/5 khi tắt). Ở 2 s cổng bật mới có lợi: va chạm 0/5 so với 1/5 khi tắt, trên cả hai tập.
- Cái giá: bật cổng ở 1 s đưa `takeover_frac` từ 0,31 lên 0,84 (tuning) và 0,27 lên 0,83 (eval), thời gian tới đích trung bình từ 50,5 s lên 58,8 s (tuning) và 49,2 s lên 56,5 s (eval). Ở 2 s `takeover_frac` 0,96 trên cả hai tập, thời gian tới đích 57,0 s và 56,7 s so với 50,7 s và 50,0 s khi tắt. Ở 2 s cổng an toàn hơn chỉ vì người lái gần như lái cả lượt: 1 takeover/lần, không đề xuất nào được chạy.
- Cơ chế: tuổi của kế hoạch đang chạy là `t - t_obs`, và nó tăng mỗi bước trong lúc chờ đề xuất kế tiếp. ToyVLM chỉ có một yêu cầu đang xử lý, nên đề xuất kế tiếp về sau khoảng latency + 0,05 s nữa. Với độ trễ 1 s, đề xuất về lúc đã 1 s tuổi, rồi phải chạy thêm khoảng 1 s nữa mới có đề xuất mới, tức tuổi lên khoảng 2 s > `STALE_S` 1,5 s. Bộ giám sát kiểm lại mỗi bước nên từ chối kế hoạch giữa chừng, gọi người lái, rồi sau hold lại nhận đề xuất mới và lặp lại. Với độ trễ 2 s, đề xuất đã 2 s tuổi ngay khi về nên bị từ chối ngay lúc nhận; với `replan` người lái giữ quyền tới khi có đề xuất qua cổng, mà không đề xuất nào qua, nên chỉ có 1 takeover kéo dài cả lượt.

## 3. Trao quyền và dữ liệu (TN E)

Seed eval. Takeover ép 2 s. τ = 0,4, guard mặc định.

| Lúc ép | `handback` | Tới đích / va chạm / timeout | Takeover/lần | Reject sau hand-back |
|---|---|---|---|---|
| không ép | replan | 4 / 0 / 1 | 7,6 | 2,6 |
| bận | replan | 5 / 0 / 0 | 6,6 | 1,6 |
| bận | resume | 5 / 0 / 0 | 11,6 | 7,0 |
| vắng | replan | 4 / 0 / 1 | 8,8 | 2,8 |
| vắng | resume | 5 / 0 / 0 | 11,0 | 6,4 |

- So `resume` với `replan` (seed eval, τ 0,4): lúc bận, resume tăng takeover/lần từ 6,6 lên 11,6 và reject sau hand-back từ 1,6 lên 7,0. Lúc vắng, resume tăng từ 8,8 lên 11,0 và từ 2,8 lên 6,4. Đối chứng không ép (replan) có 7,6 takeover/lần và 2,6 reject sau hand-back, nên replan sau một lần ép gần như không thêm gánh cho người lái (6,6 và 8,8, gồm cả lần ép), còn resume thêm khoảng 3,4 đến 4,0 takeover/lần. Trên seed tuning xu hướng giống vậy: bận 15,4 so với 8,0, vắng 14,2 so với 9,8.
- Cơ chế: sau hold ít nhất 2 s, kế hoạch cũ `plan_before` có `t_obs` cũ hơn 2 s, vượt `STALE_S` 1,5 s. Resume trả lại kế hoạch đó, bước kiểm lại ngay sau đó từ chối nó vì `stale` (5,4 lý do `stale`/lần ở bận + resume, 4,8 ở vắng + resume, 0 ở mọi điều kiện replan), và người lái lại phải cầm lái thêm 2 s. Nên mỗi takeover do đề xuất mới bị từ chối gần như kéo theo một takeover thứ hai. Replan hỏi lại hệ 2 và chỉ trả quyền khi có đề xuất mới qua cả hai cổng, nên kế hoạch sau trả quyền luôn mới. Tuy vậy ít takeover hơn chưa có nghĩa an toàn hơn: replan để nhiều đề xuất lỗi chạy hơn (3,0 và 6,4 đề xuất lỗi đã chạy/lần ở bận và vắng, so với 2,4 và 1,8 khi resume), có 1/5 timeout ở vắng + replan, và chính đối chứng không ép cũng có 1/5 timeout (seed 1412058423). Không điều kiện nào va chạm trên eval, nên 5 seed không đủ để nói replan an toàn hơn; nó chỉ đỡ tốn người lái hơn.
- Dữ liệu (`frames.csv`, seed tuning 1243518013, bận + replan): 1003 khung, 306 khung takeover, 6 đoạn. Mỗi khung có `frame_index`, `timestamp`, `authority`, `is_takeover`, `segment_id`, `steer`, `accel`, tương ứng với các cột theo khung của một episode LeRobot cộng thêm cột nhãn quyền. Có thể dùng nhãn này để tách khung người lái làm dữ liệu sửa lỗi (kiểu HG-DAgger), lọc hoặc giảm trọng số khung policy, và dùng `segment_id` để cắt từng đoạn can thiệp thành episode con. Rủi ro: các khung người lái tập trung ở lúc khó và không phải lúc nào cũng do policy sai (một đoạn là takeover ép, nhiều đoạn khác do `stale` hoặc hợp đồng), nên học thẳng từ chúng sẽ lệch phân bố và có thể dạy model rằng tình huống bình thường cần can thiệp.

## 4. Giới hạn

1. Hệ 2 (ToyVLM tiêm lỗi): lỗi được tiêm với tỉ lệ cố định 25 % theo cụm, và lỗi `confident` có đúng u = 0. Một VLM thật có lỗi phụ thuộc cảnh và độ bất đồng K mẫu không tách sạch như vậy, nên AUROC 0,86/0,34 và τ được chọn chỉ đúng cho mô hình lỗi này.
2. Người lái (expert script): `Expert` phản ứng ngay ở bước takeover, không trễ, không sai, và lái theo cùng danh sách xe nhận thức được. Vì vậy chi phí của takeover trong bài chỉ là `takeover_frac`, còn với người thật mỗi lần đổi quyền (nhất là takeover lặp khi resume) còn có trễ phản xạ và nguy cơ sai, nên kết luận resume so với replan có thể còn chênh hơn.
3. Cảm biến và giao thông kịch bản: cảm biến là danh sách vật thể có nhiễu và rớt 3 %, không phải camera hay LiDAR; xe khác chạy theo kịch bản và không nhường. Guard lane đạt 0/5 va chạm trên tuning nhờ danh sách xe khá chính xác; với nhận thức thật lỗi phát hiện sẽ làm `lane_occupied` và `ttc` sai nhiều hơn. Chỉ 5 seed mỗi tập trên một đường `drive_course`, nên 1 va chạm eval (seed 1412058423) là khác biệt của một lượt.
4. Độ trễ đặt sẵn: `latency` là hằng số cho cả lượt. Kết luận "cổng tuổi tốn kém ở 1 s, có lợi ở 2 s" phụ thuộc vào ngưỡng `STALE_S` 1,5 s và việc chỉ có một yêu cầu đang xử lý; với trễ thật dao động quanh 1,5 s, cổng sẽ bật tắt thất thường hơn.

## 5. Bonus

- Giảm tốc thay cho takeover (`guard --fallback`, seed tuning, τ = ∞). Mỗi ô so không fallback → có fallback. contract: 2/5 tới đích, 3/5 va chạm ở cả hai, takeover/lần 2,0 → 0, fallback/lần 2,4. lane: 5/0/0 ở cả hai, takeover/lần 7,6 → 0, fallback/lần 11,0. lane_ttc1.5: như lane, fallback/lần 11,0. lane_ttc3: 5/0/0 → 4/0/1 (1 timeout), takeover/lần 7,8 → 0, fallback/lần 15,6. lane_ttc4.5: 5/0/0 ở cả hai, takeover/lần 7,8 → 0, fallback/lần 11,8. none không đổi (3/5, 2 va chạm). Fallback bỏ hết gánh người lái mà không thêm va chạm với các guard làn, nhưng số đề xuất lỗi đã chạy tăng (lane 3,2 → 5,8/lần) và khe hở nhỏ nhất giảm (1,39 → 0,95 m), vì sau khi giảm tốc xe nhận ngay đề xuất kế tiếp thay vì chờ người lái giữ quyền 2 s.
- D · cửa sổ nhãn (seed tuning, τ 0,4): precision/recall 0,15/0,53 (W 0,5 s), 0,11/0,64 (1 s), 0,06/0,66 (2 s), 0,05/0,70 (3 s). Tăng W thêm recall chậm nhưng precision giảm mạnh. Nhãn "W giây trước takeover" là nhãn nhiễu vì gần như mọi takeover xảy ra ngay lúc một đề xuất mới về và bị từ chối trước khi chạy (đo thêm ngoài lưới: 39/40 takeover trên 5 seed tuning, τ 0,4, guard mặc định, bằng cách so bước của `triggers` với bước có đề xuất về trong `log`); các khung trước đó đang chạy một kế hoạch đã qua guard. Ngược lại, đề xuất lỗi đã lọt qua có thể chạy lâu mà không gây takeover nào.
- F · jerk (seed tuning, τ 0,4, trung bình jerk lớn nhất mỗi lượt): không `blend_switch` 138,33 m/s³ tại chỗ đổi quyền so với 11,26 ở phần còn lại, `n_switch` 78. Với `blend_switch` 0,5 s: 13,85 so với 10,70, `n_switch` 80. Va chạm 0 ở cả hai. Jerk lớn tại chỗ đổi quyền đến từ việc lệnh lái và ga nhảy bậc giữa Executor và Expert; trộn tuyến tính 10 bước đưa nó về gần mức của phần còn lại.

## Ghi nhận hỗ trợ

Có dùng công cụ AI hỗ trợ viết code và soạn báo cáo. Số liệu lấy từ các lần chạy trong repo.
