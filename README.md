# THH-ODIN-CORE-001
<img width="487" height="666" alt="image" src="https://github.com/user-attachments/assets/ef988832-1fa1-4045-b2be-9299edd04049" />

---

<img width="188" height="32" alt="image" src="https://github.com/user-attachments/assets/b47cb07b-b037-4700-9f40-d9ea347956e7" />

---

[THH-CORE-EXTRACT-001_v1.1.0.md](https://github.com/user-attachments/files/35661537/THH-CORE-EXTRACT-001_v1.1.0.md)
# THH-CORE-EXTRACT-001

> **TTH BLUEPRINTED · CORE EXTRACTION ENGINE**  
> **REMOVE THE FORM. PRESERVE THE MECHANISM. REBUILD THE SYSTEM.**

| Metadata | Value |
|---|---|
| Document ID | `THH-CORE-EXTRACT-001` |
| Version | `v1.1.0` |
| Status | Proposed method / Operational specification |
| Namespace | `thh` |
| Signature | `THH-Signal-v1` |
| Author | Trần Thế Hảo |
| Engine | Designed for Trần Thế Hảo |
| Parent system | TTH Blueprinted |
| Pipeline position | Pre-processing, before TTH-IR and Mechanism Abstraction |
| Supersedes | `v1.0.0` |

---

## 0. Executive definition

**THH-CORE-EXTRACT-001** là kỹ thuật phân rã một đối tượng thành các thành phần có ý nghĩa vận hành, loại bỏ phần trình bày không cần thiết, sau đó tìm tập thành phần nhỏ nhất vẫn đủ để giải thích, tái dựng và kiểm chứng cơ chế của đối tượng trong một phạm vi xác định.

Đầu ra không phải là bản tóm tắt ngắn hơn. Đầu ra là **mô hình lõi có thể tái sử dụng**.

```text
OBJECT
  → DECOMPOSE
  → CLASSIFY
  → MODEL CAUSAL RELATIONS
  → SELECT ESSENTIAL PARTS
  → COMPRESS
  → RECONSTRUCT
  → VERIFY
  → CORE MODEL
```

### Nguyên tắc nền tảng

1. **Không đồng nhất hình thức với cơ chế.** Tên, hình ảnh và cách trình bày không tự động là thành phần vận hành.
2. **Không xóa điều kiện và giới hạn.** Một cơ chế chỉ đúng trong những điều kiện nhất định.
3. **Không nén bằng cách cắt tùy ý.** Chỉ loại bỏ khi có bằng chứng rằng phần bị bỏ không làm mất chức năng, quan hệ nhân quả hoặc phạm vi hiệu lực cần giữ.
4. **Không mặc định tỷ lệ 20/80.** 80/20 là nguyên tắc ưu tiên tìm phần đóng góp lớn, không phải định luật về số lượng thành phần.
5. **Lõi phụ thuộc mục tiêu và cấp độ phân tích.** Cùng một đối tượng có thể có nhiều mô hình lõi hợp lệ cho các câu hỏi khác nhau.

---

# 1. Objective — Mục tiêu và phạm vi

## 1.1 Mục tiêu

Với một đối tượng đầu vào `O` và một mục tiêu phân tích `Q`, kỹ thuật phải tạo được một mô hình `CORE(O | Q)` đáp ứng đồng thời:

- Giải thích được đầu vào, đầu ra và quá trình chuyển đổi chính.
- Giữ lại các thành phần, quan hệ, điều kiện và giới hạn có tính quyết định.
- Loại bỏ hoặc nén được các chi tiết không làm thay đổi kết luận trong phạm vi đã xác định.
- Tái dựng được một mô hình hoạt động từ phần lõi.
- Kiểm chứng được mô hình bằng trường hợp ban đầu và ít nhất một trường hợp độc lập hoặc biến thể phù hợp.

## 1.2 Đối tượng áp dụng

| Nhóm đối tượng | Ví dụ | Trọng tâm bóc tách |
|---|---|---|
| Nhân vật / năng lực hư cấu | Kamen Rider Odin | Quyền điều khiển, điều kiện kích hoạt, chuỗi hành động, giới hạn năng lực |
| Thuật toán | Dijkstra, PageRank, Matrix Factorization | Input, state, phép biến đổi, quy tắc chọn, output, điều kiện đúng |
| Công nghệ | API, hệ điều hành, cơ sở dữ liệu | Thành phần, giao thức, luồng dữ liệu, trạng thái, ràng buộc |
| Tổ chức | Doanh nghiệp, cơ quan, nhóm nghiên cứu | Vai trò, quyền hạn, quy trình, luồng quyết định, cơ chế kiểm soát |
| Hệ thống chính trị | Cơ quan lập pháp, hành pháp, tư pháp | Thẩm quyền, quan hệ kiểm soát, quy trình, điều kiện pháp lý |
| Mô hình kinh doanh | Marketplace, SaaS, nền tảng | Giá trị, người tham gia, dòng tiền, chi phí, động lực và vòng phản hồi |
| Khái niệm / lý thuyết | Cung cầu, entropy, xác suất | Biến số, quy luật, điều kiện áp dụng, giới hạn diễn giải |

## 1.3 Không phải mục tiêu

Kỹ thuật này **không** nhằm:

- Tóm tắt toàn bộ nội dung theo thứ tự xuất hiện.
- Giữ lại mọi chi tiết lịch sử hoặc mọi thuộc tính mô tả.
- Tìm một mô hình lõi duy nhất cho mọi mục đích.
- Chứng minh một giả thuyết chỉ bằng cách diễn đạt nó dưới dạng công thức.
- Ép mọi đối tượng vào cùng một chuỗi hành động tuyến tính.
- Thay thế kiểm chứng thực nghiệm, kiểm chứng nguồn hoặc phân tích chuyên ngành.

---

# 2. Formal object model — Mô hình hóa đối tượng

## 2.1 Không dùng phép cộng như một phân rã toán học

Biểu thức cũ `O = F + M + C + K` hữu ích để nhớ bốn nhóm khái niệm, nhưng không phải phân rã toán học và còn thiếu đầu vào, trạng thái, đầu ra và bằng chứng. Vì vậy, bản chuẩn không dùng phép cộng; nó dùng tuple cấu trúc ở dưới.

Để dùng trong quy trình, biểu diễn đối tượng dưới dạng một cấu trúc:

\[
O = \langle F, X, S, M, Cond, K, Y, E \rangle
\]

| Ký hiệu | Thành phần | Câu hỏi cần trả lời |
|---|---|---|
| `F` | Form — hình thức | Đối tượng được trình bày hoặc nhận diện như thế nào? |
| `X` | Inputs — đầu vào | Hệ thống nhận dữ liệu, tín hiệu, nguồn lực hoặc tác nhân nào? |
| `S` | State / Components — trạng thái và thành phần | Những thực thể hoặc trạng thái nào tham gia? |
| `M` | Mechanism — cơ chế | Thành phần tác động lên nhau theo quy tắc nào? |
| `Cond` | Conditions — điều kiện | Cơ chế chỉ hoạt động khi điều kiện nào được đáp ứng? |
| `K` | Constraints — giới hạn | Điều gì bị cấm, giới hạn, đánh đổi hoặc không thể thực hiện? |
| `Y` | Outputs — đầu ra | Kết quả nào được tạo ra hoặc quan sát được? |
| `E` | Evidence — bằng chứng | Ta dựa vào dữ liệu, văn bản, quan sát hay giả định nào? |

**Lưu ý:** `E` không phải chi tiết trang trí. Nó là lớp truy xuất nguồn gốc để phân biệt điều đã quan sát, điều suy luận và điều chưa biết.

## 2.2 Biểu diễn cơ chế

Với hệ thống có trạng thái thay đổi theo thời gian, có thể mô hình hóa:

\[
S_{t+1}=T(S_t,X_t;Cond,K)
\]

\[
Y_t=H(S_t,X_t;Cond,K)
\]

Trong đó:

- `T`: quy tắc chuyển trạng thái.
- `H`: quy tắc tạo hoặc quan sát đầu ra.
- `C`: điều kiện vận hành.
- `K`: ràng buộc hoặc giới hạn.

Với hệ thống tĩnh hoặc đơn giản hơn:

\[
Y=f(X;Cond,K)
\]

Không được ép một đối tượng tĩnh vào mô hình trạng thái động nếu không có lý do. Ngược lại, không được làm phẳng một hệ thống có vòng lặp, bộ nhớ hoặc phản hồi thành một hàm một bước nếu điều đó làm mất cơ chế.

## 2.3 Đồ thị cơ chế

Khi có nhiều thành phần và quan hệ, biểu diễn đối tượng bằng đồ thị có hướng, có nhãn:

\[
G=(V,E_c,E_d,E_f)
\]

- `V`: tập thành phần hoặc biến trạng thái.
- `E_c`: cạnh nhân quả — thành phần nào tạo ảnh hưởng lên thành phần nào.
- `E_d`: cạnh phụ thuộc — thành phần nào cần thành phần nào để hoạt động.
- `E_f`: cạnh phản hồi — đầu ra quay lại tác động lên trạng thái hoặc đầu vào nào.

Mỗi nút `v_i` nên có tối thiểu các trường:

```text
id
role                 # vai trò chức năng
input                # đầu vào liên quan
operation            # thao tác / quy tắc
output               # đầu ra hoặc trạng thái thay đổi
dependencies         # điều kiện phụ thuộc
constraints          # giới hạn liên quan
evidence             # nguồn chứng cứ
confidence           # độ tin cậy
```

Mỗi cạnh nên có nhãn cụ thể: `causes`, `requires`, `transforms`, `selects`, `blocks`, `updates`, `feeds_back` hoặc nhãn phù hợp với lĩnh vực.

## 2.4 Lõi phụ thuộc mục tiêu

Không tồn tại một lõi tối ưu trong mọi tình huống. Cần xác định:

\[
CORE = CORE(O\mid Q,g)\]

Trong đó:

- `Q`: câu hỏi hoặc nhiệm vụ cần giải quyết.
- `g`: cấp độ phân tích — tổng quan, chức năng, vận hành, triển khai hoặc định lượng.

Ví dụ: lõi của Dijkstra để hiểu trực giác khác với lõi để chứng minh tính đúng đắn; lõi để triển khai còn cần cấu trúc dữ liệu, điều kiện trọng số và xử lý trường hợp biên.

---

# 3. Core extraction — Năm phép bóc tách

Quy trình gốc gồm năm phép: `STRIP → ISOLATE → ABSTRACT → COMPRESS → RECONSTRUCT`. Mỗi phép có đầu vào, thao tác, đầu ra và điều kiện hoàn tất.

## 3.1 STRIP — Tách lớp hình thức

**Mục đích:** Phân biệt cách đối tượng được trình bày với những gì thực sự tham gia vào hoạt động.

**Có thể đưa vào lớp hình thức `F`:**

- Tên riêng, biệt danh, slogan, màu sắc, trang trí.
- Hình dáng, giao diện, hiệu ứng và cách kể chuyện.
- Ví dụ minh họa lặp lại cùng một chức năng.
- Thứ tự trình bày không phản ánh thứ tự nhân quả.
- Chi tiết không liên quan đến câu hỏi `Q`.

**Không được tự động loại bỏ:**

- Tên biến hoặc ký hiệu nếu chúng đang mang ý nghĩa phân biệt quan trọng.
- Lịch sử nếu nó quyết định trạng thái hiện tại.
- Giao diện nếu giao diện là kênh điều khiển bắt buộc.
- Chi tiết ngoại lệ nếu nó thay đổi điều kiện hoạt động.
- Bằng chứng, nguồn trích dẫn và mức độ bất định.

**Phép thử loại bỏ:**

> Nếu thay hoặc xóa chi tiết này, trong cùng phạm vi `Q`, các đầu vào, đầu ra, quan hệ nhân quả, điều kiện và giới hạn có còn được giải thích đầy đủ không?

Đầu ra: `F_removed` và danh sách `F_retained_as_relevant` — các chi tiết tưởng như hình thức nhưng thực tế có chức năng.

## 3.2 ISOLATE — Cô lập thành phần

**Mục đích:** Chuyển nội dung thành các thành phần có vai trò xác định.

Tối thiểu phải tìm:

1. Chủ thể hoặc tác nhân.
2. Đầu vào / tín hiệu kích hoạt.
3. Thành phần xử lý hoặc bộ điều khiển.
4. Trạng thái hoặc tài nguyên bị tác động.
5. Quy tắc quyết định / phép biến đổi.
6. Bộ phận hoặc kênh thực thi.
7. Đầu ra / trạng thái mới.
8. Điều kiện, giới hạn và phản hồi.

Không phải hệ thống nào cũng có đủ tám loại thành phần. Ghi `N/A` hoặc `Unknown` khi không có bằng chứng; không tự điền cho đủ bảng.

Đầu ra: danh mục thành phần `V` và sơ đồ quan hệ ban đầu.

## 3.3 ABSTRACT — Trích xuất cơ chế

**Mục đích:** Thay tên riêng và mô tả bề mặt bằng vai trò chức năng, đồng thời giữ nguyên quan hệ nhân quả.

Ví dụ chuyển đổi:

| Mô tả cụ thể | Vai trò trừu tượng |
|---|---|
| Tên một nhân vật | Agent / Actor |
| Một thiết bị điều khiển | Controller |
| Một vật phẩm kích hoạt | Trigger / Input token |
| Một kỹ năng cụ thể | Operation / Transformation |
| Một mục tiêu bị tác động | Target / State |
| Một hiệu ứng được quan sát | Output / State transition |

Cấu trúc cơ chế cơ bản:

\[
Input \rightarrow Decision/Rule \rightarrow Transformation \rightarrow Output
\]

Nếu có trạng thái hoặc phản hồi:

\[
(S_t,X_t)\rightarrow T\rightarrow S_{t+1}\rightarrow Y_t\rightarrow Feedback
\]

**Phép thử nhân quả:** Giải thích được vì sao `Y` xuất hiện, thành phần nào tạo ra nó và điều kiện nào khiến quan hệ đó đúng.

Đầu ra: mô hình cơ chế `M` dưới dạng chuỗi, sơ đồ hoặc đồ thị — không bắt buộc tuyến tính.

## 3.4 COMPRESS — Nén cấu trúc

**Mục đích:** Giảm số thành phần và độ dài mô tả mà không làm mất những gì cần thiết để tái dựng cơ chế.

Đây là bước tối ưu hóa có ràng buộc, không phải thao tác rút ngắn văn bản đơn thuần. Chi tiết đầy đủ nằm ở Mục 5.

Đầu ra: tập lõi `C*`, nhật ký nén và những thông tin đã bị lược bỏ kèm lý do.

## 3.5 RECONSTRUCT — Tái dựng

**Mục đích:** Chứng minh phần lõi đủ sức tạo lại mô hình hoạt động trong phạm vi đã nêu.

Thực hiện:

- Dựng lại sơ đồ đầu vào → cơ chế → đầu ra từ `C*`.
- Viết lại điều kiện và giới hạn vận hành.
- Chạy lại trường hợp ban đầu.
- Chạy trường hợp biến thể hoặc trường hợp biên.
- So sánh kết quả tái dựng với đối tượng gốc theo tiêu chí đã định.

Đầu ra: `O_reconstructed`, kết quả kiểm chứng và trạng thái `PASS / CONDITIONAL / FAIL`.

---

# 4. 80/20 prioritization — Cách tìm phần đóng góp lớn

## 4.1 Định nghĩa đúng

80/20 ở đây là **heuristic ưu tiên**: thường có một số ít thành phần tạo ra phần lớn khả năng giải thích hoặc giá trị vận hành. Tỷ lệ thực tế có thể là 10/90, 35/65 hoặc bất kỳ tỷ lệ nào khác.

Không được viết kết luận “20% thành phần tạo 80% cơ chế” nếu chưa đo hoặc chưa có bằng chứng hỗ trợ.

## 4.2 Chấm điểm thành phần

Với mỗi thành phần `v_i`, đánh giá bốn chiều trên thang `0..1`:

| Biến | Ý nghĩa | Điểm cao khi |
|---|---|---|
| `I_i` | Impact — ảnh hưởng | Bỏ thành phần làm thay đổi đáng kể đầu ra hoặc trạng thái |
| `N_i` | Necessity — tính cần thiết | Thành phần nằm trên đường vận hành bắt buộc |
| `U_i` | Unreplaceability — khó thay thế | Không có thành phần khác đảm nhiệm tương đương |
| `T_i` | Transferability — khả năng chuyển giao | Vai trò có thể tái sử dụng ở nhiều đối tượng hoặc tình huống |

Điểm ưu tiên:

\[
P_i=w_I I_i+w_N N_i+w_U U_i+w_T T_i
\]

với:

\[
w_I+w_N+w_U+w_T=1,\qquad w_j\geq 0
\]

Mặc định có thể dùng trọng số cân bằng để sàng lọc ban đầu; khi mục tiêu thay đổi, phải điều chỉnh trọng số và ghi rõ lý do. `P_i` là điểm ưu tiên, **không phải xác suất** và không tự chứng minh tính cần thiết.

### Cách chấm để tránh cảm tính

- `I_i`: kiểm tra bằng ablation — tạm bỏ `v_i`, rồi so sánh đầu ra.
- `N_i`: kiểm tra xem đường nhân quả hoặc chức năng bắt buộc có bị đứt không.
- `U_i`: tìm thành phần thay thế được và so sánh điều kiện / chi phí thay thế.
- `T_i`: kiểm tra xem vai trò đó có còn đúng trong một đối tượng khác cùng lớp không.

Nếu chưa đủ dữ liệu, ghi `Unknown` hoặc mức tin cậy thấp; không biến phán đoán thành số liệu chính xác giả tạo.

## 4.3 Tính đóng góp biên, không chỉ xếp hạng độc lập

Hai thành phần có thể cùng điểm cao nhưng thực hiện cùng một chức năng. Vì vậy, sau bước sàng lọc, phải tính **đóng góp biên** của thành phần khi thêm vào tập lõi hiện tại `C`:

\[
\Delta Value(v_i;C)=Value(C\cup\{v_i\})-Value(C)
\]

Trong đó `U(C)` là mức độ bao phủ chức năng, quan hệ nhân quả, điều kiện và khả năng tái dựng của tập `C`.

Ưu tiên theo hiệu suất nén:

\[
G_i=\frac{\Delta U(v_i\mid C)}{Cost(v_i)}
\]

- `Cost(v_i)`: chi phí giữ lại / độ phức tạp mô tả của thành phần.
- `G_i`: lượng giá trị tăng thêm trên mỗi đơn vị chi phí.

Sau mỗi lần chọn một thành phần, tính lại `ΔValue`; không dùng thứ hạng ban đầu một cách máy móc.

## 4.4 Quy tắc chọn ngưỡng 80%

Nếu đã định nghĩa được các chức năng hoặc tiêu chí quan trọng `r_j` với trọng số `a_j`, có thể tính độ bao phủ:

\[
Coverage(C)=
\frac{\sum_j a_j\,\mathbf{1}[r_j\text{ được }C\text{ bao phủ}]}
{\sum_j a_j}
\]

Tập ứng viên ban đầu có thể dừng khi:

\[
Coverage(C)\geq 0.80
\]

Nhưng **không được dừng chỉ vì đạt 80%**. Còn phải thỏa:

- Đã giữ các thành phần bắt buộc.
- Các đường nhân quả thiết yếu còn liên thông.
- Điều kiện và giới hạn quan trọng còn nguyên.
- Độ trung thực tái dựng đạt ngưỡng đã định.

Tỷ lệ thực tế phải được báo cáo:

\[
RetentionRatio=\frac{|C|}{|V|},\qquad
CoverageRatio=Coverage(C)
\]

Ví dụ: `RetentionRatio = 0.28`, `CoverageRatio = 0.84` nghĩa là giữ 28% thành phần và bao phủ 84% chức năng được định nghĩa — **không được đổi thành tuyên bố 20/80**.

---

# 5. Compression engine — Cơ chế nén công thức

## 5.1 Bản chất của nén

Nén là tìm cách biểu diễn đối tượng bằng ít thông tin hơn, trong khi vẫn bảo toàn những thuộc tính cần thiết cho mục tiêu phân tích.

Ta cần tối ưu hai đại lượng đối nghịch:

- `Complexity(C)`: độ dài mô tả, số thành phần, số quan hệ hoặc chi phí hiểu / triển khai.
- `Loss(C)`: lượng thông tin quan trọng bị mất khi tái dựng từ tập lõi `C`.

Mục tiêu tổng quát:

\[
\boxed{C^*=\arg\min_{C\subseteq V}
\left[Complexity(C)+\lambda\,Loss(C)\right]}
\]

Trong đó `λ` điều chỉnh mức phạt khi mất thông tin. `λ` càng lớn, hệ thống càng ưu tiên độ trung thực hơn mức nén.

Công thức trên là mô hình tối ưu hóa khái niệm. Khi triển khai thực tế, `Complexity` và `Loss` phải được định nghĩa bằng thước đo phù hợp với loại đối tượng.

## 5.2 Loss function — Hàm mất mát tái dựng

Đề xuất phân rã:

\[
Loss(C)=
\alpha L_Y+\beta L_M+\gamma L_{Cond}+\delta L_K+\epsilon L_V
\]

với:

| Thành phần | Đo lường điều gì bị mất? |
|---|---|
| `L_Y` | Sai khác đầu ra hoặc trạng thái kết quả |
| `L_M` | Mất / sai quan hệ nhân quả hoặc thứ tự vận hành |
| `L_Cond` | Mất điều kiện kích hoạt hoặc điều kiện áp dụng |
| `L_K` | Mất giới hạn, ngoại lệ hoặc trường hợp không được phép |
| `L_V` | Mất bất biến, quy tắc hoặc thuộc tính phải luôn đúng |

Các trọng số không âm và tổng bằng 1:

\[
\alpha+\beta+\gamma+\delta+\epsilon=1
\]

Nếu một loại mất mát không áp dụng, phải ghi rõ và chuẩn hóa lại trọng số. Với hệ thống mà giới hạn an toàn hoặc pháp lý là trọng yếu, `L_K` không nên bị làm nhẹ chỉ để tăng tỷ lệ nén.

## 5.3 Hard constraints — Ràng buộc không được đánh đổi

Một số thông tin phải được giữ bằng ràng buộc cứng, không chỉ đưa vào hàm điểm:

\[
R\subseteq C
\]

Trong đó `R` là tập thành phần bắt buộc, ví dụ:

- Đầu vào và đầu ra cần thiết để xác định chức năng.
- Các nút nằm trên đường nhân quả cốt yếu.
- Điều kiện kích hoạt quyết định cơ chế có hoạt động hay không.
- Giới hạn làm thay đổi phạm vi hiệu lực.
- Biến trạng thái cần để giải thích chuyển đổi.
- Bằng chứng nguồn đối với kết luận quan trọng.

Ngoài ra, nếu chọn một thành phần thì phải giữ các phụ thuộc bắt buộc của nó:

\[
v_i\in C\Rightarrow Dependencies(v_i)\subseteq C
\]

Đây là **dependency closure** — đóng phụ thuộc. Nó ngăn việc giữ một thao tác nhưng xóa mất điều kiện khiến thao tác đó có thể chạy.

## 5.4 Bài toán chọn tập lõi có ràng buộc

Phiên bản đầy đủ hơn:

\[
\boxed{
C^*=\arg\min_{C\subseteq V}
\left[Complexity(C)+\lambda Loss(C)\right]
}
\]

với các điều kiện:

\[
R\subseteq C
\]

\[
DependencyClosure(C)=True
\]

\[
Coverage(C)\geq\tau_{cov}
\]

\[
Fidelity(C)\geq\tau_{fid}
\]

Trong đó:

- `τ_cov`: ngưỡng bao phủ chức năng.
- `τ_fid`: ngưỡng trung thực tái dựng.
- `Fidelity(C)=1-Loss(C)` nếu các thành phần mất mát đã được chuẩn hóa về `[0,1]`.

Đây là công thức đặc thù của **THH Core Extraction**: tối thiểu hóa độ phức tạp nhưng phải bảo toàn chức năng, quan hệ nhân quả, điều kiện và giới hạn.

## 5.5 Sáu phép biến đổi nén

| Phép nén | Thao tác | Chỉ được thực hiện khi |
|---|---|---|
| `ABSTRACT LABEL` | Đổi tên riêng thành vai trò chung | Tên riêng không mang chức năng phân biệt cần giữ |
| `DEDUPLICATE` | Gộp thành phần trùng chức năng | Cùng vai trò, điều kiện, đầu ra và quan hệ liên quan |
| `FACTOR` | Tách phần chung giữa nhiều nhánh | Phần chung thực sự giống nhau và khác biệt vẫn được biểu diễn |
| `COLLAPSE` | Gộp chuỗi thao tác thành một phép cấp cao | Giữ được thứ tự, tiền điều kiện và hậu điều kiện |
| `PRUNE` | Xóa nhánh không liên quan | Ablation chứng minh nhánh không ảnh hưởng mục tiêu `Q` |
| `ENCODE` | Viết bằng công thức, quy tắc hoặc sơ đồ ngắn | Ký hiệu có định nghĩa rõ và không làm mất ý nghĩa |

### Quy tắc gộp chuỗi

Có thể gộp:

\[
A\rightarrow B\rightarrow C
\]

thành:

\[
Macro(A,B,C)
\]

chỉ khi mô tả macro vẫn giữ được:

- Tiền điều kiện `Pre`.
- Hành vi chuyển đổi `T`.
- Hậu điều kiện `Post`.
- Lỗi / ngoại lệ quan trọng `Err`.

Có thể ghi:

\[
Macro=\langle Pre,T,Post,Err\rangle
\]

Nếu bỏ các điều kiện này, ta chỉ rút ngắn sơ đồ chứ chưa nén đúng cơ chế.

## 5.6 Thước đo chất lượng nén

Không dùng một chỉ số duy nhất. Báo cáo tối thiểu bốn chỉ số:

**A. Component retention**

\[
R_c=\frac{|C|}{|V|}
\]

Tỷ lệ thành phần còn giữ.

**B. Description compression**

\[
CR=1-\frac{L(C)}{L(O)}
\]

`L` là độ dài mô tả theo cùng một quy ước đo: số nút/cạnh, số token, số bit hoặc đơn vị độ phức tạp đã chọn. Không trộn các đơn vị trong cùng phép so sánh.

**C. Reconstruction fidelity**

\[
RF=1-Loss(C)
\]

Độ trung thực tái dựng theo các loại mất mát đã định.

**D. Functional coverage**

\[
FC=Coverage(C)
\]

Mức độ bao phủ các chức năng trọng yếu.

**Quy tắc đọc:** `CR` cao không đồng nghĩa nén tốt. Một bản nén chỉ được xem là tốt khi giảm độ phức tạp đồng thời vẫn vượt ngưỡng `RF`, `FC` và các ràng buộc cứng.

## 5.7 Compression decision rule

```text
IF a component is cosmetic and has no functional effect:
    STRIP it.
ELSE IF two components are functionally equivalent:
    DEDUPLICATE them, preserving their conditions.
ELSE IF a repeated substructure exists:
    FACTOR the shared structure.
ELSE IF a sequence can be represented by a macro with Pre/T/Post/Err:
    COLLAPSE the sequence.
ELSE IF ablation shows no relevant effect under Q:
    PRUNE the component.
ELSE:
    KEEP the component or mark it unresolved.

AFTER every compression operation:
    restore dependency closure;
    re-check causal paths;
    re-check conditions and constraints;
    evaluate reconstruction fidelity.
```

---

# 6. End-to-end algorithm — Thuật toán tổng thể

## 6.1 Pipeline

```text
INPUT: Object O, Objective Q, Granularity g

1. SCOPE
   Define the question, boundary and required output.

2. DECOMPOSE
   Parse O into form, inputs, states, mechanism,
   conditions, constraints, outputs and evidence.

3. GRAPH
   Build components V and causal / dependency / feedback edges.

4. CLASSIFY
   Label every item as essential, conditional, descriptive,
   redundant, unknown or out-of-scope.

5. SCORE
   Estimate impact, necessity, unreplaceability and transferability.

6. SELECT
   Select mandatory components first, then add components
   by marginal utility per cost.

7. COMPRESS
   Abstract, deduplicate, factor, collapse and prune safely.

8. CLOSE
   Restore all mandatory dependencies and critical paths.

9. RECONSTRUCT
   Rebuild the model using only the compressed representation.

10. VERIFY
    Test normal, variant, boundary and failure cases.

11. REPORT
    Publish core, removed form, compression log, metrics,
    evidence, uncertainty and verdict.
```

## 6.2 Pseudocode

```python
def thh_core_extract(object_data, objective, granularity, config):
    """Extract a minimal, testable mechanism for a defined objective."""

    # 1. Scope: the core is relative to a question and abstraction level.
    scope = define_scope(object_data, objective, granularity)

    # 2. Decompose the object; do not assume every field is present.
    model = decompose_object(
        object_data,
        fields=[
            "form", "inputs", "states", "components",
            "mechanism", "conditions", "constraints",
            "outputs", "evidence"
        ],
        scope=scope,
    )

    # 3. Build a labeled graph of causal, dependency and feedback links.
    graph = build_mechanism_graph(model)

    # 4. Classify each node and preserve provenance / uncertainty.
    graph = classify_nodes_and_edges(graph, scope=scope)

    # 5. Identify hard requirements before applying any score.
    required = identify_mandatory_nodes(
        graph,
        required_inputs=True,
        required_outputs=True,
        critical_causal_paths=True,
        operating_conditions=True,
        critical_constraints=True,
    )

    # 6. Estimate importance. Scores are heuristics, not probabilities.
    scores = score_components(
        graph,
        dimensions=[
            "impact", "necessity",
            "unreplaceability", "transferability"
        ],
        weights=config.weights,
    )

    # 7. Greedy selection using marginal value per description cost.
    core = set(required)
    while not meets_targets(core, graph, config):
        candidates = eligible_candidates(graph, core)
        if not candidates:
            break

        candidate = max(
            candidates,
            key=lambda node: (
                marginal_utility(node, core, graph, scores, config)
                / max(description_cost(node), config.min_cost)
            ),
        )
        core.add(candidate)
        core = dependency_closure(core, graph)

    # 8. Apply safe compression operators and log every transformation.
    compressed_core, compression_log = compress_graph(
        graph,
        selected_nodes=core,
        operators=[
            "abstract_label", "deduplicate", "factor",
            "collapse", "prune", "encode"
        ],
        preserve=[
            "causal_order", "preconditions", "postconditions",
            "constraints", "invariants", "evidence"
        ],
    )

    # 9. Re-apply closure after transformations.
    compressed_core = restore_dependency_closure(
        compressed_core, graph
    )

    # 10. Reconstruct independently from the compressed representation.
    reconstructed = reconstruct_from_core(
        compressed_core,
        objective=objective,
        granularity=granularity,
    )

    # 11. Verify against predefined test cases and boundary conditions.
    verification = verify_reconstruction(
        original=model,
        reconstructed=reconstructed,
        test_cases=build_test_cases(model, scope),
        thresholds=config.thresholds,
    )

    # 12. Return both the compressed model and an auditable explanation.
    return {
        "scope": scope,
        "removed_form": model.get("form", []),
        "core": compressed_core,
        "reconstruction": reconstructed,
        "compression_log": compression_log,
        "metrics": calculate_metrics(model, compressed_core, verification),
        "evidence": model.get("evidence", []),
        "verification": verification,
        "verdict": determine_verdict(verification),
    }
```

**Implementation note:** Các hàm như `decompose_object`, `build_mechanism_graph`, `marginal_utility` và `verify_reconstruction` là các module cần triển khai theo miền dữ liệu. Pseudocode mô tả logic điều phối, không tuyên bố rằng các hàm đó đã tồn tại hoặc có thể tự động suy ra cơ chế từ mọi loại văn bản.

## 6.3 Greedy selection — Quy tắc chọn thực dụng

Bài toán tối ưu tập lõi chính xác có thể khó giải khi đồ thị lớn hoặc hàm mất mát phức tạp. Phiên bản triển khai ban đầu có thể dùng greedy:

1. Thêm các thành phần bắt buộc `R`.
2. Tính đóng góp biên của từng ứng viên.
3. Chọn ứng viên có `ΔValue / Cost` cao nhất.
4. Thêm các phụ thuộc bắt buộc của ứng viên.
5. Tính lại độ bao phủ và độ trung thực.
6. Dừng khi tất cả ngưỡng và ràng buộc đều đạt.
7. Nếu không còn ứng viên mà chưa đạt, kết luận `CONDITIONAL` hoặc `FAIL`; không ép nén thêm.

Greedy là giải pháp gần đúng để vận hành, không đảm bảo tìm được tập lõi tối ưu toàn cục.

---

# 7. Verification engine — Cơ chế kiểm chứng

## 7.1 Bốn lớp kiểm chứng

| Lớp | Kiểm tra | Câu hỏi PASS |
|---|---|---|
| Structural | Đủ thành phần, input, output và phụ thuộc | Mô hình có đủ cấu trúc để chạy hoặc giải thích không? |
| Causal | Quan hệ nhân quả và thứ tự tác động | Mỗi đầu ra quan trọng có cơ chế tạo ra rõ ràng không? |
| Boundary | Điều kiện, giới hạn, ngoại lệ, bất biến | Mô hình có ngăn được kết luận sai ngoài phạm vi không? |
| Transfer | Đối tượng thứ hai / biến thể | Phần lõi có giải thích được trường hợp mới mà không cần phụ thuộc hình thức cũ không? |

## 7.2 Ablation test — Thử bỏ thành phần

Với mỗi thành phần không bắt buộc `v_i`:

1. Tạo mô hình gốc `G`.
2. Tạo mô hình sau khi bỏ `v_i`: `G\v_i`.
3. Chạy cùng một bộ tình huống.
4. So sánh đầu ra, đường nhân quả và điều kiện hợp lệ.
5. Nếu mất chức năng trọng yếu hoặc thay đổi kết luận, `v_i` phải được giữ hoặc thay bằng một biểu diễn tương đương.

Khi không thể chạy thực nghiệm, dùng phân tích phản thực có lập luận và đánh dấu mức tin cậy thấp hơn.

## 7.3 Bộ test tối thiểu

- `T1 — Normal case`: trường hợp hoạt động bình thường.
- `T2 — Variant case`: thay đổi một đầu vào hoặc thành phần.
- `T3 — Boundary case`: sát giới hạn áp dụng.
- `T4 — Failure case`: điều kiện kích hoạt không được đáp ứng hoặc một phụ thuộc bị thiếu.
- `T5 — Transfer case`: áp dụng cùng cơ chế vào một đối tượng khác cùng lớp.

Không phải mọi miền đều có thể tạo đủ năm test. Nếu thiếu, phải ghi lý do và giảm mức kết luận.

## 7.4 Quality Gate — 10 tiêu chí

| # | Tiêu chí PASS/FAIL | Điều kiện PASS |
|---:|---|---|
| 1 | Scope rõ | Có câu hỏi `Q` và cấp độ `g` |
| 2 | Tách hình thức | Đã phân biệt `F` với chức năng thực |
| 3 | Input / Output | Xác định được đầu vào và đầu ra cần thiết |
| 4 | Cấu trúc thành phần | Thành phần có vai trò, không chỉ có tên |
| 5 | Quan hệ nhân quả | Có thể giải thích vì sao đầu ra xuất hiện |
| 6 | Điều kiện / giới hạn | Đã giữ điều kiện, ngoại lệ và ràng buộc quan trọng |
| 7 | Nén có nhật ký | Mọi thao tác xóa, gộp hoặc trừu tượng hóa đều có lý do |
| 8 | Dependency closure | Không còn thành phần phụ thuộc bị bỏ sót |
| 9 | Tái dựng | Có thể tái tạo mô hình từ phần lõi |
| 10 | Chuyển giao | Đã kiểm tra bằng biến thể hoặc đối tượng thứ hai |

### Trạng thái cuối

- `PASS`: tất cả tiêu chí bắt buộc đạt; không có mất mát trọng yếu.
- `CONDITIONAL`: mô hình hữu ích nhưng còn giả định, thiếu dữ liệu hoặc thiếu test.
- `FAIL`: mất quan hệ nhân quả, điều kiện thiết yếu hoặc không thể tái dựng.

---

# 8. Evidence and uncertainty — Bằng chứng và độ bất định

Mỗi kết luận quan trọng phải được gắn một nhãn:

| Nhãn | Ý nghĩa |
|---|---|
| `OBSERVED` | Quan sát trực tiếp hoặc có dữ liệu nguồn |
| `DOCUMENTED` | Được văn bản / tài liệu đáng tin cậy xác nhận |
| `INFERRED` | Suy luận từ các quan hệ đã biết |
| `HYPOTHESIS` | Giả thuyết cần kiểm tra |
| `UNKNOWN` | Chưa có đủ thông tin |

Mức tin cậy có thể ghi `HIGH / MEDIUM / LOW`, nhưng phải có lý do. Không dùng điểm số để tạo cảm giác chính xác nếu không có phương pháp đo.

**Quy tắc:** nén văn bản được phép; nén mất dấu nguồn hoặc biến giả thuyết thành sự thật thì không được phép.

---

# 9. Standard output — Định dạng đầu ra bắt buộc

Mỗi lần chạy THH Core Extraction nên trả về theo cấu trúc sau:

```markdown
# CORE EXTRACTION REPORT

## A. Scope
- Object:
- Objective (Q):
- Granularity (g):
- Boundary:

## B. Original decomposition
- Form (F):
- Inputs (X):
- States / Components (S):
- Mechanism (M):
- Conditions (Cond):
- Constraints (K):
- Outputs (Y):
- Evidence (E):

## C. Mechanism graph
- Nodes:
- Causal edges:
- Dependency edges:
- Feedback edges:

## D. Extracted core
- Essential components:
- Essential relations:
- Operating conditions:
- Constraints / invariants:
- Input → transformation → output:

## E. Compression log
| Operation | Original item | New representation | Reason | Risk |
|---|---|---|---|---|

## F. Reconstruction
- Reconstructed model:
- Normal test:
- Variant test:
- Boundary / failure test:
- Transfer test:

## G. Metrics
- Component retention (Rc):
- Description compression (CR):
- Reconstruction fidelity (RF):
- Functional coverage (FC):
- Dependency closure:

## H. Evidence and uncertainty
- Observed / documented:
- Inferred:
- Hypotheses:
- Unknowns:

## I. Verdict
- PASS / CONDITIONAL / FAIL:
- Reason:
- What must be restored or tested next:
```

### Nguyên tắc báo cáo

- Luôn phân biệt `removed` với `not examined`.
- Không ghi `0` khi dữ liệu thực tế là `unknown`.
- Không báo `CR` nếu chưa xác định quy ước đo `L`.
- Không báo `RF` nếu chưa có bộ tiêu chí hoặc test tái dựng.
- Luôn kèm nhật ký nén để người khác có thể đảo ngược quyết định.

---

# 10. Demonstration — Áp dụng ở mức khái niệm vào Kamen Rider Odin

> **Phạm vi ví dụ:** Đây là minh họa cho cách trừu tượng hóa dựa trên mô tả được nêu trong tài liệu đầu vào. Các chi tiết về lore, giới hạn năng lực hoặc quan hệ chính thức trong tác phẩm cần được kiểm chứng riêng nếu dùng làm dữ liệu canon.

## 10.1 Original object

Các tên và yếu tố được đưa vào mô tả ban đầu gồm: Kamen Rider Odin, Goldphoenix, Advent Cards, Goldvisor, Time Vent, Final Vent và Rider War.

Ở giai đoạn này, chưa được xem mọi yếu tố là cơ chế. Chúng chỉ là các thực thể / nhãn cần phân loại.

## 10.2 Strip

Loại khỏi mô hình cơ chế ở cấp tổng quan:

- Màu sắc, thiết kế giáp và hiệu ứng thị giác.
- Tên riêng nếu chỉ đóng vai trò nhận diện.
- Chi tiết trình bày không làm thay đổi quy tắc vận hành.

Giữ lại các yếu tố khi chúng có chức năng thực: vật phẩm kích hoạt, bộ điều khiển, phương tiện thực thi, mục tiêu, quy tắc tác động và điều kiện sử dụng.

## 10.3 Isolate and abstract

| Thành phần cụ thể trong mô tả | Vai trò trừu tượng cần kiểm tra |
|---|---|
| Rider / người sử dụng | `AGENT` |
| Advent Card | `COMMAND / CAPABILITY TOKEN` |
| Goldvisor | `INTERFACE / EXECUTION CHANNEL` |
| Năng lực hoặc hiệu ứng được gọi tên | `OPERATION` |
| Đối tượng / trạng thái bị tác động | `TARGET / STATE` |
| Điều kiện sử dụng | `PRECONDITION` |
| Giới hạn của năng lực | `CONSTRAINT` |

Bảng này là ánh xạ chức năng giả định để phân tích, không khẳng định mọi chi tiết đã được xác minh.

## 10.4 Core candidate

```text
CONTROL / AUTHORITY
        ↓
SELECT CAPABILITY
        ↓
CHECK PRECONDITION
        ↓
EXECUTE OPERATION
        ↓
CHANGE TARGET STATE
        ↓
PERSIST / UPDATE RESULT
```

Mô hình tổng quát:

\[
Y=T(S,X;Cond,K)
\]

Trong đó `X` là lệnh hoặc tín hiệu kích hoạt; `S` là trạng thái hiện tại; `C` là điều kiện hợp lệ; `K` là giới hạn; `T` là phép tác động; `Y` là kết quả.

## 10.5 Cần kiểm chứng trước khi kết luận

- Ai hoặc cái gì thực sự có quyền điều khiển?
- Lựa chọn năng lực được thực hiện bằng quy tắc nào?
- Điều kiện kích hoạt có bắt buộc không?
- Kênh thực thi có vai trò riêng hay chỉ là giao diện?
- Tác động lên mục tiêu hoặc thời gian theo cơ chế nào?
- Kết quả có được duy trì, đảo ngược hoặc giới hạn không?

Nếu không có bằng chứng trả lời các câu hỏi này, giữ chúng ở trạng thái `UNKNOWN` thay vì tự điền chi tiết.

## 10.6 Mô hình lõi tạm thời

\[
\boxed{CONTROL\rightarrow SELECT\rightarrow VALIDATE\rightarrow EXECUTE\rightarrow UPDATE}
\]

Đây là **mô hình cấp cao để nắm cấu trúc**, chưa phải mô tả canon hoàn chỉnh về Kamen Rider Odin. Muốn nâng lên mức vận hành, phải xác minh từng điều kiện, quy tắc và giới hạn từ nguồn phù hợp.

---

# 11. Failure modes — Các lỗi dễ làm hỏng phép nén

| Lỗi | Biểu hiện | Cách sửa |
|---|---|---|
| Surface deletion | Xóa chi tiết vì nhìn có vẻ trang trí | Kiểm tra vai trò chức năng trước khi xóa |
| Over-abstraction | Chỉ còn các từ chung như control / execute | Gắn mỗi từ với input, rule, state và output cụ thể |
| Linearization | Ép hệ thống có vòng lặp thành chuỗi thẳng | Giữ feedback edges và trạng thái |
| Condition loss | Xóa tiền điều kiện hoặc ngoại lệ | Đưa điều kiện vào hard constraints hoặc macro preconditions |
| Dependency break | Giữ thao tác nhưng xóa thành phần nó cần | Chạy dependency closure |
| False 80/20 | Tuyên bố 20% tạo 80% mà không đo | Báo retention và coverage thực tế |
| Score worship | Chọn điểm cao mà bỏ qua thành phần bắt buộc | Dùng hard constraints trước scoring |
| Compression without tests | Nén xong nhưng không tái dựng | Bắt buộc reconstruction và test cases |
| Evidence erasure | Xóa nguồn và biến suy luận thành dữ kiện | Giữ evidence tags và compression log |
| Wrong abstraction level | Dùng mô hình tổng quan để triển khai kỹ thuật | Xác định `Q` và `g` trước khi tách |

---

# 12. Integration — Vị trí trong TTH Blueprinted

THH Core Extraction là lớp tiền xử lý, không thay thế các bước phân tích chuyên sâu phía sau.

```text
RAW OBJECT / SOURCE
        ↓
THH-CORE-EXTRACT-001
STRIP → ISOLATE → ABSTRACT → COMPRESS → RECONSTRUCT
        ↓
TTH-IR
        ↓
MECHANISM ABSTRACTION
        ↓
EXECUTION / APPLICATION
        ↓
COMPRESSION / KNOWLEDGE OUTPUT
        ↓
VERIFICATION
```

### Quan hệ giữa các lớp

| Lớp | Trách nhiệm | Câu hỏi chính |
|---|---|---|
| Core Extraction | Loại nhiễu, tìm thành phần và quan hệ thiết yếu | Phần tối thiểu nào cần giữ? |
| TTH-IR | Chuẩn hóa biểu diễn trung gian | Có thể biểu diễn đối tượng bằng cấu trúc thống nhất nào? |
| Mechanism Abstraction | Mô tả quy tắc vận hành tổng quát | Cơ chế tạo ra kết quả như thế nào? |
| Execution / Application | Dùng mô hình để giải bài toán | Áp dụng cơ chế vào đâu và bằng cách nào? |
| Verification | Kiểm tra độ đúng và phạm vi hiệu lực | Mô hình có đứng vững trước test không? |

**Quy tắc phân tầng:** Core Extraction xác định cái gì cần được giữ; TTH-IR chuẩn hóa cách biểu diễn; Mechanism Abstraction giải thích cơ chế; Execution sử dụng cơ chế; Verification kiểm tra tất cả.

---

# 13. Operational checklist — Checklist vận hành nhanh

```text
[ ] Đã xác định Object, Objective (Q) và Granularity (g).
[ ] Đã tách Form khỏi chức năng thực.
[ ] Đã nhận diện Inputs, States, Mechanism và Outputs.
[ ] Đã xác định Conditions, Constraints và Feedback nếu có.
[ ] Đã dựng quan hệ nhân quả và phụ thuộc.
[ ] Đã đánh dấu thành phần bắt buộc trước khi chấm điểm.
[ ] Đã dùng ablation / marginal contribution để đánh giá.
[ ] Đã nén bằng phép biến đổi có lý do và có nhật ký.
[ ] Đã khôi phục dependency closure.
[ ] Đã tái dựng từ phần lõi mà không dựa vào bản gốc.
[ ] Đã kiểm tra normal, variant, boundary hoặc failure case.
[ ] Đã báo cáo retention, compression, fidelity và coverage.
[ ] Đã phân biệt evidence, inference, hypothesis và unknown.
[ ] Đã đưa ra PASS / CONDITIONAL / FAIL.
```

---

# 14. TTH Signature — Bản nén cuối cùng

# **THH // 80·20 CORE EXTRACTION ENGINE**

## **STRIP → ISOLATE → ABSTRACT → COMPRESS → RECONSTRUCT**

\[
\boxed{
CORE(O\mid Q,g)=
\arg\min_{C\subseteq V}
\left[Complexity(C)+\lambda Loss(C)\right]
}
\]

**Subject to:**

\[
R\subseteq C,\quad DependencyClosure(C)=True
\]

\[
Coverage(C)\geq\tau_{cov},\quad Fidelity(C)\geq\tau_{fid}
\]

## **REMOVE THE FORM.**

## **PRESERVE THE CAUSE.**

## **COMPRESS THE STRUCTURE.**

## **REBUILD AND VERIFY.**

`THH-CORE-EXTRACT-001 · v1.1.0`  
`THH-Signal-v1 · Designed for Trần Thế Hảo`

---

## Appendix A — One-line operating rule

> **Chỉ loại bỏ một thành phần khi chứng minh được rằng, trong phạm vi mục tiêu đã xác định, việc loại bỏ nó không làm mất chức năng trọng yếu, quan hệ nhân quả, điều kiện, giới hạn hoặc khả năng tái dựng.**

## Appendix B — Compact formula sheet

| Mục đích | Công thức |
|---|---|
| Mô hình đối tượng | `O = ⟨F, X, S, M, Cond, K, Y, E⟩` |
| Chuyển trạng thái | `S(t+1) = T(S(t), X(t); Cond, K)` |
| Đầu ra | `Y(t) = H(S(t), X(t); Cond, K)` |
| Điểm ưu tiên | `Pᵢ = wI·Iᵢ + wN·Nᵢ + wU·Uᵢ + wT·Tᵢ` |
| Đóng góp biên | `ΔValue(vᵢ; C) = Value(C ∪ {vᵢ}) − Value(C)` |
| Hiệu suất chọn | `Gᵢ = ΔValue(vᵢ; C) / Cost(vᵢ)` |
| Bao phủ chức năng | `Coverage(C) = weighted covered requirements / total weights` |
| Bài toán nén | `C* = argmin[Complexity(C) + λ·Loss(C)]` |
| Đóng phụ thuộc | `vᵢ ∈ C ⇒ Dependencies(vᵢ) ⊆ C` |
| Trung thực tái dựng | `Fidelity(C) = 1 − Loss(C)` |
| Tỷ lệ giữ thành phần | `Rc = |C| / |V|` |
| Mức nén mô tả | `CR = 1 − L(C) / L(O)` |

`ΔValue(vᵢ; C)` trong bảng có nghĩa là mức tăng giá trị khi thêm `vᵢ` vào tập hiện có `C`. Dấu `;` ở đây có nghĩa là “khi đã có tập lõi C”.
