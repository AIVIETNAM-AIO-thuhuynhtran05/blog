---
title: 'SHAP: giải thích từng dự đoán của mô hình'
description: 'SHAP chia một dự đoán thành phần đóng góp của từng đặc trưng như thế nào: từ giá trị Shapley, Kernel SHAP đến một ví dụ tính tay kiểm chứng bằng Python.'
date: 2026-12-24
track: machine-learning
section: 'Chẩn đoán và cải thiện'
tags: [shap, xai, explainability, credit-scoring, python]
---

Mô hình từ chối một hồ sơ vay. Khách hỏi vì sao, và "vì mô hình nói vậy" không phải là câu trả lời. **SHAP** (SHapley Additive exPlanations) giúp trả lời câu đó: nó chia dự đoán thành phần đóng góp của từng đặc trưng.

> **Nguồn.** Đây là ghi chú của mình khi học bài đọc *Giới thiệu về thuật toán SHAP* của Nguyễn Phúc Thịnh, Dương Trường Bình và Nguyễn Đình Vinh, khóa AIO2026 của AI VIET NAM ([đọc bản PDF](https://drive.google.com/file/d/16FexEYqrCa4tEzBnPNC46OXr_t3P4-p7/view)). Nhóm tác giả cũng có bài trên web: [Step by step XAI](https://aivietnam.edu.vn/blog/step-by-step-XAI). Phần diễn đạt, ví dụ chấm điểm rủi ro, hình và code trong bài này là của mình.

## 1. Ba khái niệm cần phân biệt

- **Khả năng diễn giải (interpretability):** nhìn thẳng vào mô hình là hiểu. Ví dụ là cây quyết định nhỏ hoặc hồi quy tuyến tính.
- **Khả năng giải thích (explainability):** mô hình quá phức tạp để nhìn trực tiếp, nên cần một phương pháp chạy sau khi train để giải thích. SHAP và LIME thuộc nhóm này.
- **Tính trung thực (fidelity):** lời giải thích có đúng với cách mô hình thật sự ra quyết định không. Một lời giải thích nghe hợp lý vẫn có thể sai.

Tính trung thực dễ bị bỏ quên nhất. Nếu mô hình nhận ra chó sói nhờ nền tuyết, lời giải thích trung thực phải chỉ vào tuyết, dù ta mong nó chỉ vào con vật.

## 2. Ý tưởng: chia công cho cả nhóm

SHAP mượn một bài toán của lý thuyết trò chơi: một nhóm cùng làm ra kết quả, vậy chia công cho từng người thế nào cho công bằng?

Cách trực tiếp là xem kết quả tăng bao nhiêu khi một người tham gia. Mức tăng này gọi là **đóng góp cận biên**:

$$
\Delta_i(S) = v(S \cup \{i\}) - v(S)
$$

Trong đó $S$ là nhóm đã có mặt (gọi là một **liên minh**), còn $v(S)$ là kết quả nhóm đó tạo ra.

Vấn đề là đóng góp cận biên phụ thuộc vào việc ai đã có mặt trước. Lloyd Shapley (1953) giải quyết bằng cách lấy trung bình trên **mọi thứ tự tham gia** có thể có:

$$
\varphi_i = \sum_{S \subseteq N \setminus \{i\}} \frac{|S|!\,(M-|S|-1)!}{M!}\,\bigl[v(S \cup \{i\}) - v(S)\bigr]
$$

$N$ là tập tất cả người chơi, $M$ là số người chơi. Phân số phía trước là tỷ lệ các thứ tự mà nhóm $S$ đến trước $i$, những người còn lại đến sau.

## 3. Từ trò chơi sang mô hình

| Trong trò chơi | Trong SHAP |
|---|---|
| Người chơi | Đặc trưng |
| Liên minh | Tập đặc trưng được xem là "đã biết" |
| Kết quả của liên minh | Dự đoán trung bình khi chỉ biết các đặc trưng đó |
| Phần công của mỗi người | Giá trị SHAP của mỗi đặc trưng |

Mô hình thường không chạy được khi thiếu đặc trưng. Vì vậy, đặc trưng "vắng mặt" được thay bằng giá trị lấy từ một **tập dữ liệu nền** $B$, rồi lấy trung bình dự đoán trên cả tập nền.

Khi chưa biết đặc trưng nào, ta có **giá trị cơ sở** $\varphi_0$, tức dự đoán trung bình trên tập nền. Khi biết hết, ta có đúng dự đoán $f(x)$. Các giá trị SHAP lấp đầy khoảng chênh giữa hai số này:

$$
f(x) = \varphi_0 + \sum_{i=1}^{M} \varphi_i
$$

Đây là tính chất **chính xác cục bộ (local accuracy)**. SHAP còn có hai tính chất nữa: đặc trưng vắng mặt thì không nhận đóng góp (missingness), và nếu mô hình thay đổi để một đặc trưng có ảnh hưởng cận biên lớn hơn hoặc giữ nguyên trong mọi liên minh, giá trị SHAP của nó không giảm (consistency).

## 4. Ví dụ tính tay

Giả sử có một mô hình chấm điểm rủi ro, điểm càng cao thì càng rủi ro:

$$
f(T, N, L) = 10 + 5T + 3N + 2TN - L
$$

- $T$: số lần trả trễ
- $N$: mức nợ so với thu nhập, theo thang điểm
- $L$: số năm đi làm

Số hạng $2TN$ là **tương tác**: vừa trả trễ vừa nợ nhiều thì rủi ro cộng thêm. Công thức này mình tự đặt để dễ kiểm tra, không phải mô hình thật.

| | T | N | L | Điểm |
|---|---|---|---|---|
| Khách cần giải thích | 2 | 4 | 1 | 47 |
| Mẫu nền 1 | 0 | 2 | 5 | 11 |
| Mẫu nền 2 | 1 | 1 | 3 | 17 |

**Bước 1. Giá trị cơ sở** là trung bình điểm của hai mẫu nền: $\varphi_0 = (11 + 17)/2 = 14$. Khách này được 47 điểm, vậy cần giải thích 33 điểm chênh lệch.

**Bước 2. Tính giá trị của từng liên minh.** Ví dụ khi chỉ biết $T = 2$, ta giữ $T$ của khách, còn $N$ và $L$ lấy từ từng mẫu nền:

$$
v(\{T\}) = \frac{f(2,2,5) + f(2,1,3)}{2} = \frac{29 + 24}{2} = 26{,}5
$$

Làm tương tự cho cả 8 liên minh:

| Đã biết | Giá trị |
|---|---|
| Không gì cả | 14 |
| T | 26,5 |
| N | 24,5 |
| L | 17 |
| T, N | 44 |
| T, L | 29,5 |
| N, L | 27,5 |
| T, N, L | 47 |

**Bước 3. Lấy trung bình có trọng số các đóng góp cận biên.** Với $T$:

| T tham gia khi đã có | Mức tăng | Trọng số |
|---|---|---|
| Không gì cả | 26,5 − 14 = 12,5 | 1/3 |
| N | 44 − 24,5 = 19,5 | 1/6 |
| L | 29,5 − 17 = 12,5 | 1/6 |
| N, L | 47 − 27,5 = 19,5 | 1/3 |

Kết quả là $\varphi_T = 16$. $T$ đóng góp nhiều hơn khi đã biết $N$, vì hai đặc trưng có tương tác. Giá trị Shapley chia phần tương tác đó cho cả hai bên. Tính tương tự, $\varphi_N = 14$ và $\varphi_L = 3$.

**Bước 4. Kiểm tra tổng:** $14 + 16 + 14 + 3 = 47$, đúng bằng dự đoán.

![Biểu đồ thác nước: bắt đầu từ giá trị cơ sở 14, số lần trả trễ cộng 16, mức nợ so với thu nhập cộng 14, số năm đi làm cộng 3, tổng là dự đoán 47 điểm.](/images/shap/thac-nuoc-vi-du.png)

Chú ý $L$: hệ số trong mô hình là số âm, nhưng giá trị SHAP lại dương. Khách mới đi làm 1 năm, thấp hơn mức trung bình 4 năm của tập nền, nên điểm bị trừ ít hơn 3 điểm. **SHAP luôn so với mốc tham chiếu**, không đọc trực tiếp từ hệ số.

Đoạn code này tính lại toàn bộ ví dụ:

```python
from itertools import combinations
from math import factorial
import numpy as np

def f(X):
    T, N, L = np.asarray(X, dtype=float).T
    return 10 + 5*T + 3*N + 2*T*N - L

x = np.array([2, 4, 1])
B = np.array([[0, 2, 5], [1, 1, 3]])
M = len(x)

def v(S):
    Z = B.copy()
    Z[:, list(S)] = x[list(S)]
    return f(Z).mean()

def shapley(i):
    rest = [j for j in range(M) if j != i]
    return sum(
        factorial(k) * factorial(M - k - 1) / factorial(M) * (v(S + (i,)) - v(S))
        for k in range(M) for S in combinations(rest, k)
    )

phi = [shapley(i) for i in range(M)]
print(v(()), [round(float(p), 2) for p in phi], f([x])[0])
# 14.0 [16.0, 14.0, 3.0] 47.0
```

## 5. Kernel SHAP: khi có nhiều đặc trưng

Với 3 đặc trưng chỉ có 8 liên minh. Với 30 đặc trưng thì có hơn 1 tỷ, không thể tính hết. **Kernel SHAP** chỉ lấy mẫu một phần liên minh, rồi ước lượng các $\varphi_i$ bằng hồi quy tuyến tính có trọng số:

1. Tính giá trị cơ sở trên tập nền.
2. Lấy mẫu các liên minh. Với mỗi liên minh, thay đặc trưng vắng mặt bằng giá trị nền và lấy trung bình dự đoán.
3. Gán trọng số cho từng liên minh:

$$
w(S) = \frac{M-1}{\binom{M}{|S|}\,|S|\,(M-|S|)}
$$

4. Khớp mô hình tuyến tính trên các liên minh đó, với ràng buộc tổng các hệ số bằng $f(x) - \varphi_0$. Hệ số thu được là giá trị SHAP.

Liên minh rất nhỏ hoặc rất lớn có trọng số cao, vì chúng cho thấy rõ nhất ảnh hưởng của một đặc trưng khi đứng riêng, hoặc khi thêm vào sau cùng.

Kernel SHAP chỉ cần đầu vào và đầu ra, nên dùng được cho mọi loại mô hình, đổi lại là chậm. Với mô hình dạng cây như LightGBM hay XGBoost, nên dùng **TreeSHAP** (`shap.TreeExplainer`), nhanh hơn nhiều nhờ tận dụng cấu trúc cây.

## 6. Những điều dễ hiểu sai

- **SHAP giải thích mô hình, không giải thích thế giới.** Đặc trưng có SHAP cao nghĩa là mô hình dựa vào nó nhiều, không có nghĩa nó gây ra vỡ nợ.
- **Đổi tập nền thì kết quả đổi theo.** So với khách trung bình khác với so với nhóm khách đã được duyệt. Nên ghi rõ đã dùng tập nền nào.
- **Kiểm tra đơn vị trước khi đọc.** Với bài toán phân loại, giá trị SHAP có thể tính trên log-odds chứ không phải xác suất. Khi đó +0,5 không có nghĩa là tăng 50 điểm phần trăm.
- **Cẩn thận với đặc trưng tương quan mạnh.** Thay từng đặc trưng bằng giá trị nền có thể tạo ra khách hàng không tồn tại, ví dụ 22 tuổi mà đi làm 20 năm.
- **Thứ tự các thanh trên biểu đồ chỉ để trình bày.** Đó không phải thứ tự suy luận của mô hình.

## 7. Dùng vào việc gì trong thực tế

- **Tín dụng:** nêu những yếu tố đẩy điểm rủi ro của một hồ sơ lên cao, để chuyên viên xem lại và giải thích cho khách.
- **Giữ chân khách hàng:** hai khách cùng có nguy cơ rời bỏ cao nhưng vì lý do khác nhau, nên cần cách chăm sóc khác nhau.
- **Gỡ lỗi mô hình:** nếu một đặc trưng không liên quan lại có SHAP rất lớn, nên kiểm tra data leakage trước khi mừng vì AUC cao.

Nói gọn, một con số dự đoán cho biết *bao nhiêu*, còn SHAP cho biết mô hình dựa vào *đâu* để ra con số đó.

## Tài liệu tham khảo

- Nguyễn Phúc Thịnh, Dương Trường Bình, Nguyễn Đình Vinh (2026). *Giới thiệu về thuật toán SHAP*. AI VIET NAM, AIO2026. [PDF](https://drive.google.com/file/d/16FexEYqrCa4tEzBnPNC46OXr_t3P4-p7/view)
- Shapley, L. S. (1953). *A Value for n-Person Games*. Contributions to the Theory of Games II, Princeton University Press.
- Lundberg, S. M., & Lee, S.-I. (2017). *A Unified Approach to Interpreting Model Predictions*. NeurIPS.
