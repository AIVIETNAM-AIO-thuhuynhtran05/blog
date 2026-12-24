---
title: 'Dừng sớm (Early Stopping)'
description: 'Dừng sớm là một kỹ thuật điều chuẩn (regularization) trong học máy.'
date: 2026-12-24
track: machine-learning
section: 'Chẩn đoán và cải thiện'
tags: [early-stopping, overfitting, regularization, federated-learning, lightgbm]
---

## 1. Định nghĩa

**Dừng sớm** là một kỹ thuật điều chuẩn (regularization) trong học máy. Trong lúc huấn luyện, ta định kỳ đo chất lượng mô hình trên một tập kiểm định (validation set) tách riêng khỏi tập huấn luyện. Khi chất lượng trên tập này không còn cải thiện trong một khoảng đủ dài, quá trình huấn luyện dừng lại. Mô hình được giữ lại là mô hình tại thời điểm có kết quả kiểm định tốt nhất, không phải mô hình ở bước cuối cùng.

Nói ngắn gọn, ta không hỏi "train bao lâu thì xong" mà để dữ liệu kiểm định quyết định lúc nào nên dừng.

## 2. Bối cảnh: vì sao cần dừng sớm

Mục tiêu của học máy là tổng quát hóa: dự đoán tốt trên dữ liệu chưa từng thấy, chứ không chỉ trên dữ liệu đã học. Với các mô hình huấn luyện lặp như mạng nơ-ron, boosting hay học liên kết, quá trình thường đi qua ba giai đoạn:

1. **Thiếu khớp (underfitting).** Mô hình chưa học đủ, sai số trên tập huấn luyện và tập kiểm định đều cao, và cùng giảm nhanh.
2. **Vùng tối ưu.** Sai số kiểm định đạt mức thấp nhất (hoặc AUC kiểm định đạt cao nhất). Mô hình đã nắm được quy luật chung.
3. **Quá khớp (overfitting).** Sai số huấn luyện vẫn tiếp tục giảm, nhưng sai số kiểm định đi ngang rồi tăng dần. Lúc này mô hình bắt đầu "học thuộc" nhiễu và chi tiết riêng của tập huấn luyện.

![Đường sai số huấn luyện giảm liên tục, còn đường sai số kiểm định giảm rồi tăng lại. Điểm dừng tốt nhất nằm ở đáy đường kiểm định, chia quá trình thành ba vùng: thiếu khớp, vùng tối ưu và quá khớp.](/images/early-stopping/duong-cong-dung-som.png)

Khoảng cách giữa hai đường gọi là khoảng cách tổng quát hóa (generalization gap). Dừng sớm nhắm vào đúng điểm mà đường kiểm định tốt nhất, trước khi khoảng cách này nới rộng.

## 3. Thuật toán

![Sơ đồ thuật toán dừng sớm. Khởi tạo best = −∞, θ* = θ, đếm = 0. Mỗi bước huấn luyện θ rồi tính điểm kiểm định s. Nếu s > best + δ thì lưu checkpoint tốt nhất và đặt đếm về 0, ngược lại tăng đếm thêm 1. Dừng khi đếm ≥ p hoặc đã đủ T_max bước, rồi trả về checkpoint tốt nhất θ*.](/images/early-stopping/thuat-toan-dung-som.png)

## 4. Các thành phần cần chọn

| Thành phần | Ý nghĩa | Ghi chú |
|---|---|---|
| Chỉ số theo dõi | Đại lượng đo trên tập kiểm định | Loss, AUC, accuracy… Nên trùng với chỉ số dùng để đánh giá cuối cùng. |
| Chiều tối ưu | Lớn hơn là tốt (AUC) hay nhỏ hơn là tốt (loss) | |
| Độ kiên nhẫn p (patience) | Số bước liên tiếp không cải thiện được chấp nhận trước khi dừng | p nhỏ thì dễ dừng nhầm khi đường cong chỉ dao động tạm thời. p lớn thì tốn thêm thời gian tính toán. |
| Ngưỡng cải thiện δ (min_delta) | Mức tăng tối thiểu để được tính là cải thiện | Lọc bớt những cải thiện quá nhỏ do nhiễu. |
| Mức trần T_max | Số bước tối đa | Nên đặt rộng, để dừng sớm mới là cơ chế quyết định. |
| Khôi phục checkpoint tốt nhất | Trả về θ* thay vì θ ở bước cuối | Nếu bỏ bước này, mô hình trả về là mô hình đã "quá" p bước. |

## 5. Góc nhìn lý thuyết: dừng sớm là một dạng điều chuẩn

- Khởi tạo thường cho tham số giá trị nhỏ, và mỗi bước gradient đưa tham số đi xa thêm một chút. Giới hạn số bước tương đương giới hạn vùng không gian tham số mà mô hình được phép khám phá, từ đó giới hạn độ phức tạp hiệu dụng của mô hình.
- Goodfellow và cộng sự (2016, mục 7.8) chỉ ra rằng với mô hình tuyến tính, hàm mất mát bậc hai và gradient descent, dừng sớm tương đương điều chuẩn L2 (weight decay). Tích số bước × learning rate đóng vai trò gần như nghịch đảo của hệ số điều chuẩn.
- Khác với L2, dừng sớm tự chọn mức điều chuẩn theo dữ liệu kiểm định chỉ trong một lần huấn luyện, không cần thử nhiều giá trị hệ số.

## 6. Ưu và nhược điểm

**Ưu điểm**

- Hạn chế quá khớp, cải thiện khả năng tổng quát hóa.
- Thay cho việc dò tay siêu tham số "số epoch".
- Tiết kiệm tài nguyên tính toán, vì không chạy hết mức trần.
- Gần như không phải sửa mô hình hay hàm mất mát.

**Nhược điểm**

- Cần tách riêng một tập kiểm định, nên bớt dữ liệu dành cho huấn luyện.
- Đường cong kiểm định có nhiễu, nên có thể dừng nhầm khi chọn p quá nhỏ.
- Checkpoint được chọn theo đúng tập kiểm định, nên điểm kiểm định của nó lạc quan hơn thực tế. Vì vậy hiệu năng thật phải đo trên một tập kiểm tra (test set) độc lập.
- Tốn bộ nhớ để lưu bản sao checkpoint tốt nhất.

## 7. Dạng cụ thể trong các họ mô hình

<ul class="step-cards">
<li>
<p class="step-cards-name"><strong>Mạng nơ-ron</strong> <span>(kể cả GNN)</span></p>
<p class="step-cards-step"><span>Một “bước” là</span> <strong>Một epoch</strong></p>
<p class="step-cards-note">Dạng kinh điển nhất.</p>
</li>
<li>
<p class="step-cards-name"><strong>Gradient boosting</strong> <span>(LightGBM, XGBoost)</span></p>
<p class="step-cards-step"><span>Một “bước” là</span> <strong>Thêm một cây</strong></p>
<p class="step-cards-note">Dừng khi thêm cây không còn cải thiện chỉ số kiểm định.</p>
</li>
<li>
<p class="step-cards-name"><strong>Học liên kết</strong> <span>(Federated Learning)</span></p>
<p class="step-cards-step"><span>Một “bước” là</span> <strong>Một vòng giao tiếp</strong></p>
<p class="step-cards-note">Chỉ số kiểm định là trung bình có trọng số của các bên tham gia. Dừng sớm còn giảm số lần trao đổi trọng số qua mạng.</p>
</li>
</ul>

## 8. Ví dụ từ project

Project dùng dừng sớm ở cả ba dạng trên, đều theo dõi ROC-AUC trên tập Validation với δ = 0. Nghĩa là chỉ cần cao hơn mức tốt nhất trước đó, dù rất ít, là được tính là cải thiện (`val_auc > best_auc` trong `src/federated/server.py:85`). Sau khi dừng, project luôn khôi phục checkpoint tốt nhất.

### 8.1. HeteroGNN tự train ở từng tổ chức (Local-only): mạng nơ-ron, một bước là một epoch

Cấu hình: `max_epochs = 30`, `patience = 4` (`configs/model.yaml`).

| Tổ chức | Quy mô | Epoch tốt nhất | AUC Val tốt nhất | Dừng ở epoch | AUC Val ở epoch cuối |
|---|---|---|---|---|---|
| C0 | 11.3% | 8 | 0.7635 | 12 | 0.7242 |
| C1 | 8.4% | 8 | 0.7568 | 12 | 0.7324 |
| C2 | 3.2% | 13 | 0.7265 | 17 | 0.7157 |
| C3 | 29.6% | 6 | 0.7641 | 10 | 0.7509 |
| C4 | 47.4% | 5 | 0.7826 | 9 | 0.7814 |

![AUC Validation theo epoch của 5 tổ chức khi tự train. C4 đạt đỉnh ở epoch 5, C3 ở epoch 6, C0 và C1 ở epoch 8, C2 ở epoch 13; mỗi tổ chức dừng sau đỉnh 4 epoch. C0 tụt từ 0,7635 xuống 0,7242.](/images/early-stopping/local-only-theo-epoch.png)

Bảng này minh họa ba ý trong lý thuyết:

- **Hiện tượng quá khớp:** ở C0, AUC Val tăng đều tới epoch 8 rồi tụt về 0.724 ở epoch 12. Nếu không khôi phục checkpoint, mô hình của C0 mất khoảng 0.04 AUC Val.
- **Điểm dừng phụ thuộc dữ liệu:** tổ chức lớn (C4) đạt đỉnh sớm, ở epoch 5. Tổ chức nhỏ nhất (C2) cần tới epoch 13. Không có một số epoch cố định nào hợp cho cả 5 tổ chức.
- **Quy tắc dừng:** mọi tổ chức đều dừng đúng ở epoch tốt nhất + 4, tức đúng bằng patience.

### 8.2. Học liên kết: một bước là một vòng giao tiếp

Cấu hình: tối đa `rounds = 40`, `patience = 6` (`configs/federated.yaml`). Chỉ số theo dõi là AUC Val của 5 tổ chức, lấy trung bình có trọng số theo kích thước tập Validation của từng tổ chức.

| Phương pháp | Vòng tốt nhất | AUC Val tốt nhất | Dừng ở vòng | AUC Val ở vòng cuối | Số vòng tiết kiệm so với mức trần |
|---|---|---|---|---|---|
| FedAvg | 15 | 0.7836 | 21 | 0.7818 | 19/40 |
| Ditto | 15 | 0.7840 | 21 | 0.7830 | 19/40 |
| FedPer | 17 | 0.7838 | 23 | 0.7819 | 17/40 |
| FedProx | 30 | 0.7759 | 36 | 0.7752 | 4/40 |

![AUC Validation có trọng số theo vòng giao tiếp. FedAvg và Ditto đạt đỉnh ở vòng 15 và dừng ở vòng 21, FedPer đạt đỉnh ở vòng 17 và dừng ở vòng 23, FedProx đạt đỉnh thấp hơn ở vòng 30 và dừng ở vòng 36, đều trước mức trần 40 vòng.](/images/early-stopping/federated-theo-vong.png)

Đặc thù của dạng này trong học liên kết:

- **Một tiêu chí chung cho nhiều bên:** quyết định dừng dựa trên AUC gộp của cả 5 tổ chức, nên tổ chức lớn có ảnh hưởng nhiều hơn tới thời điểm dừng.
- **Checkpoint gồm nhiều phần:** với Ditto, tại vòng tốt nhất project lưu cả mô hình chung lẫn 5 mô hình riêng của từng tổ chức (`best["global"]` và `best["personal"]`). Khi khôi phục, cả hai phần được lấy từ cùng vòng 15.
- **Phản ánh tốc độ hội tụ:** FedProx có số hạng phạt kéo cập nhật cục bộ về gần mô hình chung, nên học chậm hơn. Nó cần tới vòng 30 mới đạt đỉnh, và đỉnh đó vẫn thấp hơn FedAvg.

### 8.3. LightGBM gom dữ liệu: boosting, một bước là thêm một cây

Cấu hình: `n_estimators = 10000` (mức trần), `early_stopping_rounds = 200` (patience), `learning_rate = 0.02`. Mô hình đạt AUC Val tốt nhất ở cây thứ 1488. Do đó quá trình huấn luyện dừng sau khoảng 1688 cây, và chỉ dùng chưa tới 17% mức trần. Patience ở đây lớn (200) vì mỗi cây chỉ thay đổi dự đoán rất ít (learning rate nhỏ), nên đường cong kiểm định đi lên rất chậm và cần một khoảng chờ dài mới kết luận được là đã bão hòa.

### 8.4. Lưu ý về đánh giá trong project

Đúng như nhược điểm ở mục 6, AUC Val tại checkpoint tốt nhất là con số lạc quan. Vì vậy mọi kết quả báo cáo trong khóa luận đều tính trên tập Test chung gồm 46,127 khách hàng, và tập này chỉ dùng một lần sau khi đã chọn xong mô hình. Phần hạn chế của project cũng ghi nhận rằng tập Validation của từng tổ chức đang được dùng lại cho nhiều việc: dừng sớm, chọn trọng số trộn Hybrid và chọn ngưỡng phân loại.

## 9. Ý nghĩa với business

### 9.1. Tổ chức tín dụng

**1. Mô hình dự đoán đúng hơn trên khách hàng mới.** Ngân hàng không cần mô hình nhớ khách hàng cũ, mà cần nó chấm điểm đúng cho khách hàng sắp nộp hồ sơ. Mô hình bị overfit thường gây hai loại sai:

- duyệt cho khách hàng thực ra sẽ vỡ nợ, dẫn đến mất vốn;
- từ chối khách hàng tốt, dẫn đến mất doanh thu và mất khách.

Early stopping chọn đúng phiên bản tổng quát hóa tốt nhất, nên giảm cả hai loại sai.

**2. Trong Federated Learning: ít vòng hơn thì chi phí phối hợp thấp hơn.** Mỗi vòng là một lần các ngân hàng gửi trọng số qua mạng và chờ nhau. FedAvg dừng ở vòng 21 thay vì 40, nên giảm khoảng một nửa số lần trao đổi. Dừng sớm giúp:

- giảm băng thông và thời gian phối hợp giữa các tổ chức, vốn là chi phí lớn nhất của FL ngoài thực tế;
- giảm số lần lộ cập nhật trọng số. Trọng số tuy không phải dữ liệu thô, nhưng về lý thuyết vẫn có thể bị khai thác để suy ngược thông tin. Gửi ít lần hơn thì bề mặt rủi ro về quyền riêng tư nhỏ hơn.

**3. Chi phí vận hành và retrain.** Mô hình tín dụng phải train lại định kỳ khi hành vi khách hàng thay đổi. Mỗi lần train ngắn hơn và tự dừng đúng lúc thì việc retrain rẻ hơn, nhanh hơn và dễ tự động hóa.

**4. Quản trị mô hình (model governance).** Ngành tín dụng bị kiểm soát chặt về mô hình rủi ro. Early stopping cho một quy tắc khách quan, ghi lại được và tái lập được: chọn checkpoint có AUC Validation cao nhất, dừng sau 6 vòng không cải thiện. Đây không phải lựa chọn chủ quan "thấy được thì dừng", nên dễ giải trình với bộ phận kiểm định hoặc cơ quan quản lý.

### 9.2. Ví dụ ở các ngành khác

Các tình huống dưới đây là ví dụ minh họa, không phải kết quả từ project.

**Bán lẻ, thương mại điện tử: dự báo nhu cầu để nhập hàng.** Mô hình overfit có thể học thuộc một đợt sale bất thường của năm trước rồi dự báo nó lặp lại. Dự báo thừa thì tồn kho và phải xả hàng, dự báo thiếu thì hết hàng và mất đơn. Ở đây tập kiểm định nên là những tuần gần nhất, nằm sau giai đoạn huấn luyện, để điểm dừng được chọn theo khả năng dự báo tương lai.

**Viễn thông, dịch vụ thuê bao: dự đoán khách sắp rời bỏ.** Đội chăm sóc khách hàng chỉ có ngân sách để giữ chân một số người. Mô hình overfit xếp sai thứ tự ưu tiên, nên ưu đãi rơi vào người vốn không định rời đi, còn người sắp đi lại bị bỏ sót. Mô hình loại này thường được train lại định kỳ, nên việc tự dừng đúng lúc còn giúp khỏi phải chỉnh tay số epoch hay số cây ở mỗi lần.

**Y tế: nhiều bệnh viện cùng train mô hình đọc ảnh chụp.** Mô hình overfit có thể học theo đặc điểm máy chụp của một bệnh viện thay vì dấu hiệu bệnh, rồi đọc sai ở nơi khác. Hậu quả là bỏ sót người bệnh hoặc bắt người khỏe làm thêm xét nghiệm. Nếu các bệnh viện dùng Federated Learning vì không thể chia sẻ hồ sơ, dừng sớm cũng giảm số vòng trao đổi trọng số giống như với các ngân hàng.

**Sản xuất: phát hiện sản phẩm lỗi trên dây chuyền.** Ảnh sản phẩm lỗi thường rất ít, nên mô hình dễ học thuộc vài mẫu lỗi đã thấy. Bỏ lọt lỗi thì tốn chi phí bảo hành, thu hồi; báo lỗi nhầm thì loại bỏ hàng tốt hoặc dừng máy vô ích. Vì tập kiểm định cũng có ít mẫu lỗi, điểm kiểm định dao động mạnh, nên cần patience lớn hơn để không dừng nhầm.

Điểm chung là dự đoán sai trên dữ liệu mới luôn có giá phải trả, chỉ khác ở loại chi phí. Vì vậy, khi áp dụng dừng sớm cho một bài toán cụ thể, nên chọn chỉ số theo dõi và tập kiểm định sao cho sát với chi phí đó.

## Tài liệu tham khảo

- Prechelt, L. (1998). Early Stopping — But When? In Neural Networks: Tricks of the Trade, Springer.
- Goodfellow, I., Bengio, Y., & Courville, A. (2016). Deep Learning, mục 7.8 "Early Stopping". MIT Press.
- Bishop, C. M. (2006). Pattern Recognition and Machine Learning, mục 5.5.2. Springer.
