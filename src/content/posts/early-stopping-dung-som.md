---
title: 'Early stopping: dừng huấn luyện đúng lúc'
description: 'Early stopping là gì, vì sao nó là một dạng điều chuẩn, các tham số cần chọn, và cách mình dùng nó cho HeteroGNN, Federated Learning và LightGBM trong khóa luận dự đoán vỡ nợ.'
date: 2026-12-24
track: machine-learning
section: 'Chẩn đoán và cải thiện'
tags: [early-stopping, overfitting, regularization, federated-learning, lightgbm]
---

Khi train mô hình cho khóa luận, mình hay gặp câu hỏi: train bao nhiêu epoch, bao nhiêu vòng là đủ? Câu trả lời mình dùng xuyên suốt project là **early stopping**: không tự đoán con số, mà để dữ liệu kiểm định quyết định lúc nào nên dừng.

Bài này ghi lại phần lý thuyết theo kiểu giáo trình, rồi lấy ví dụ thật từ khóa luận của mình: dự đoán vỡ nợ trên bộ dữ liệu Home Credit bằng HeteroGNN và Federated Learning với 5 tổ chức tín dụng mô phỏng.

## Định nghĩa

**Early stopping (dừng sớm)** là một kỹ thuật điều chuẩn (regularization). Trong lúc huấn luyện, ta định kỳ đo chất lượng mô hình trên một **tập kiểm định (validation set)** tách riêng khỏi tập huấn luyện. Khi chất lượng trên tập này không còn cải thiện trong một khoảng đủ dài, quá trình huấn luyện dừng lại. Mô hình được giữ lại là **mô hình tại thời điểm có kết quả kiểm định tốt nhất**, không phải mô hình ở bước cuối cùng.

## Vì sao cần dừng sớm

Mục tiêu của học máy là **tổng quát hóa**: dự đoán tốt trên dữ liệu chưa từng thấy, chứ không chỉ trên dữ liệu đã học. Với các mô hình huấn luyện lặp như mạng nơ-ron, boosting hay học liên kết, quá trình thường đi qua ba giai đoạn:

1. **Thiếu khớp (underfitting).** Mô hình chưa học đủ, sai số trên tập huấn luyện và tập kiểm định đều cao, và cùng giảm nhanh.
2. **Vùng tối ưu.** Sai số kiểm định thấp nhất, hay AUC kiểm định cao nhất. Mô hình đã nắm được quy luật chung.
3. **Quá khớp (overfitting).** Sai số huấn luyện vẫn giảm, nhưng sai số kiểm định đi ngang rồi tăng dần. Mô hình bắt đầu "học thuộc" nhiễu và chi tiết riêng của tập huấn luyện.

```
 Sai số
   │╲
   │ ╲  ╲___________ kiểm định (đi ngang rồi tăng lại)
   │  ╲_____╱
   │   ╲
   │    ╲_____
   │          ╲_______ huấn luyện (tiếp tục giảm)
   └──────────┬─────────────────→ số epoch / vòng
         điểm dừng tốt nhất
```

Khoảng cách giữa hai đường gọi là **khoảng cách tổng quát hóa (generalization gap)**. Early stopping nhắm vào đúng điểm mà đường kiểm định tốt nhất, trước khi khoảng cách này nới rộng.

## Thuật toán

```
Đầu vào: mô hình θ, số bước tối đa T_max, độ kiên nhẫn p, ngưỡng cải thiện δ
best ← −∞ ; θ* ← θ ; đếm ← 0
for t = 1 … T_max:
    Huấn luyện θ thêm một bước (một epoch / một vòng / một cây)
    s ← Điểm_kiểm_định(θ)
    if s > best + δ:
        best ← s ; θ* ← bản sao của θ ; đếm ← 0     # lưu checkpoint tốt nhất
    else:
        đếm ← đếm + 1
        if đếm ≥ p: break                            # hết kiên nhẫn, dừng
return θ*                                            # trả về checkpoint tốt nhất
```

## Các thành phần cần chọn

| Thành phần | Ý nghĩa | Ghi chú |
|---|---|---|
| Chỉ số theo dõi | Đại lượng đo trên tập kiểm định | Loss, AUC, accuracy… Nên trùng với chỉ số dùng để đánh giá cuối cùng. |
| Chiều tối ưu | Lớn hơn là tốt (AUC) hay nhỏ hơn là tốt (loss) | |
| Độ kiên nhẫn p (patience) | Số bước liên tiếp không cải thiện được chấp nhận trước khi dừng | p nhỏ thì dễ dừng nhầm khi đường cong chỉ dao động tạm thời; p lớn thì tốn thêm thời gian. |
| Ngưỡng cải thiện δ (min_delta) | Mức tăng tối thiểu để được tính là cải thiện | Lọc bớt những cải thiện quá nhỏ do nhiễu. |
| Mức trần T_max | Số bước tối đa | Nên đặt rộng, để early stopping mới là cơ chế quyết định. |
| Khôi phục checkpoint tốt nhất | Trả về θ* thay vì θ ở bước cuối | Bỏ bước này thì mô hình trả về là mô hình đã "quá" p bước. |

## Early stopping là một dạng điều chuẩn

Khởi tạo thường cho tham số giá trị nhỏ, và mỗi bước gradient đưa tham số đi xa thêm một chút. Giới hạn số bước tương đương giới hạn **vùng không gian tham số mà mô hình được phép khám phá**, từ đó giới hạn độ phức tạp hiệu dụng của mô hình.

Goodfellow và cộng sự (2016, mục 7.8) chỉ ra rằng với mô hình tuyến tính, hàm mất mát bậc hai và gradient descent, early stopping **tương đương điều chuẩn L2 (weight decay)**. Nếu train $\tau$ bước với learning rate $\varepsilon$ thì tích $\tau\varepsilon$ đóng vai trò gần như nghịch đảo của hệ số điều chuẩn $\alpha$:

$$
\tau \approx \frac{1}{\varepsilon\,\alpha}
$$

Khác với L2, early stopping **tự chọn mức điều chuẩn** theo dữ liệu kiểm định chỉ trong một lần huấn luyện, không cần thử nhiều giá trị $\alpha$.

## Ưu và nhược điểm

**Ưu điểm**

- Hạn chế quá khớp, cải thiện khả năng tổng quát hóa.
- Thay cho việc dò tay siêu tham số "số epoch".
- Tiết kiệm tài nguyên tính toán, vì không chạy hết mức trần.
- Gần như không phải sửa mô hình hay hàm mất mát.

**Nhược điểm**

- Cần tách riêng một tập kiểm định, nên bớt dữ liệu cho huấn luyện.
- Đường cong kiểm định có nhiễu, có thể dừng nhầm nếu chọn p quá nhỏ.
- Checkpoint được chọn *theo đúng tập kiểm định*, nên điểm kiểm định của nó **lạc quan hơn thực tế**. Hiệu năng thật phải đo trên một **tập test độc lập**.
- Tốn bộ nhớ để lưu bản sao checkpoint tốt nhất.

## Dạng cụ thể trong các họ mô hình

| Bối cảnh | Một "bước" là | Ghi chú |
|---|---|---|
| Mạng nơ-ron (kể cả GNN) | Một epoch | Dạng kinh điển nhất. |
| Gradient boosting (LightGBM, XGBoost) | Thêm một cây | Dừng khi thêm cây không còn cải thiện chỉ số kiểm định. |
| Học liên kết (Federated Learning) | Một vòng giao tiếp | Chỉ số kiểm định là trung bình có trọng số của các bên tham gia. Dừng sớm còn giảm số lần trao đổi trọng số qua mạng. |

## Ví dụ từ khóa luận của mình

Trong khóa luận, mình dùng early stopping ở cả ba dạng trên. Chỉ số theo dõi luôn là **ROC-AUC trên tập Validation**, với δ = 0: chỉ cần cao hơn mức tốt nhất trước đó, dù rất ít, là được tính là cải thiện. Sau khi dừng, mình luôn khôi phục checkpoint tốt nhất.

### HeteroGNN tự train ở từng tổ chức: một bước là một epoch

Mỗi tổ chức tự train mô hình trên dữ liệu của mình (Local-only), với `max_epochs = 30` và `patience = 4`.

| Tổ chức | Quy mô | Epoch tốt nhất | AUC Val tốt nhất | Dừng ở epoch | AUC Val ở epoch cuối |
|---|---|---|---|---|---|
| C0 | 11.3% | 8 | 0.7635 | 12 | 0.7242 |
| C1 | 8.4% | 8 | 0.7568 | 12 | 0.7324 |
| C2 | 3.2% | 13 | 0.7265 | 17 | 0.7157 |
| C3 | 29.6% | 6 | 0.7641 | 10 | 0.7509 |
| C4 | 47.4% | 5 | 0.7826 | 9 | 0.7814 |

Bảng này minh họa đúng ba ý ở phần lý thuyết:

- **Quá khớp là có thật.** Ở C0, AUC Val tăng đều tới epoch 8 rồi tụt về 0.724 ở epoch 12. Nếu không khôi phục checkpoint, mô hình của C0 mất khoảng 0.04 AUC.
- **Điểm dừng phụ thuộc dữ liệu.** Tổ chức lớn nhất (C4) đạt đỉnh ở epoch 5, tổ chức nhỏ nhất (C2) phải tới epoch 13. Không có một số epoch cố định nào hợp cho cả 5 tổ chức.
- **Quy tắc dừng.** Tổ chức nào cũng dừng đúng ở epoch tốt nhất + 4, tức đúng bằng patience.

### Federated Learning: một bước là một vòng giao tiếp

Mỗi vòng giao tiếp gồm 4 bước: server gửi mô hình chung xuống, mỗi tổ chức train 1 epoch trên dữ liệu của mình, gửi trọng số cập nhật lên, rồi server lấy trung bình có trọng số. Mình đặt tối đa 40 vòng, `patience = 6`. Chỉ số theo dõi là AUC Val của 5 tổ chức, lấy trung bình có trọng số theo kích thước tập Validation của từng tổ chức.

| Phương pháp | Vòng tốt nhất | AUC Val tốt nhất | Dừng ở vòng | AUC Val ở vòng cuối |
|---|---|---|---|---|
| FedAvg | 15 | 0.7836 | 21 | 0.7818 |
| Ditto | 15 | 0.7840 | 21 | 0.7830 |
| FedPer | 17 | 0.7838 | 23 | 0.7819 |
| FedProx | 30 | 0.7759 | 36 | 0.7752 |

Có ba điểm riêng của dạng này:

- **Một tiêu chí chung cho nhiều bên.** Quyết định dừng dựa trên AUC gộp của cả 5 tổ chức, nên tổ chức lớn có ảnh hưởng nhiều hơn tới thời điểm dừng.
- **Checkpoint gồm nhiều phần.** Ditto cho mỗi tổ chức một mô hình riêng bên cạnh mô hình chung. Tại vòng tốt nhất, mình lưu cả mô hình chung lẫn 5 mô hình riêng, và khi khôi phục thì cả hai phần đều lấy từ cùng vòng 15.
- **Phản ánh tốc độ hội tụ.** FedProx có số hạng phạt kéo cập nhật cục bộ về gần mô hình chung, nên học chậm hơn: tới vòng 30 mới đạt đỉnh, và đỉnh đó vẫn thấp hơn FedAvg.

### LightGBM: một bước là thêm một cây

Với LightGBM train trên dữ liệu gom chung, mình đặt mức trần `n_estimators = 10000`, `early_stopping_rounds = 200` (chính là patience) và `learning_rate = 0.02`. Mô hình đạt AUC Val tốt nhất ở **cây thứ 1488**, nên quá trình huấn luyện dừng sau khoảng 1688 cây, chưa tới 17% mức trần.

Patience ở đây lớn hơn nhiều so với HeteroGNN, vì mỗi cây chỉ thay đổi dự đoán một chút (learning rate nhỏ). Đường cong kiểm định đi lên rất chậm, nên cần một khoảng chờ dài mới kết luận được là đã bão hòa.

### Một lưu ý khi báo cáo kết quả

Đúng như nhược điểm ở trên, AUC Val tại checkpoint tốt nhất là con số lạc quan. Vì vậy mọi kết quả mình báo cáo đều tính trên **tập Test chung gồm 46,127 khách hàng**, và tập này chỉ dùng một lần sau khi đã chọn xong mô hình. Mình cũng ghi nhận một hạn chế: tập Validation của từng tổ chức đang được dùng lại cho nhiều việc (dừng sớm, chọn trọng số trộn, chọn ngưỡng phân loại), nên con số trên Validation càng không nên dùng để báo cáo.

## Ý nghĩa trong bài toán tín dụng

- **Chất lượng chấm điểm.** Ngân hàng không cần mô hình nhớ khách hàng cũ, mà cần nó chấm đúng cho hồ sơ sắp nộp. Mô hình tổng quát hóa tốt hơn giảm cả hai loại sai: duyệt nhầm khách hàng sẽ vỡ nợ (mất vốn) và từ chối nhầm khách hàng tốt (mất doanh thu).
- **Chi phí phối hợp trong học liên kết.** Mỗi vòng giao tiếp là một lần các tổ chức gửi trọng số và chờ nhau. FedAvg dừng ở vòng 21 thay vì 40, giảm khoảng một nửa số lần trao đổi, và số lần cập nhật trọng số phải gửi ra ngoài tổ chức cũng ít đi.
- **Quản trị mô hình.** Quy tắc "giữ checkpoint có AUC Val cao nhất, dừng sau p bước không cải thiện" khách quan, ghi lại được và tái lập được. Điều này cần thiết khi mô hình rủi ro tín dụng phải được kiểm định và giải trình.

## Tài liệu tham khảo

- Prechelt, L. (1998). *Early Stopping — But When?* In *Neural Networks: Tricks of the Trade*, Springer.
- Goodfellow, I., Bengio, Y., & Courville, A. (2016). *Deep Learning*, mục 7.8 "Early Stopping". MIT Press.
- Bishop, C. M. (2006). *Pattern Recognition and Machine Learning*, mục 5.5.2. Springer.
