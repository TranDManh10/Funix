---
title: "Dạng 01 – Tường cừ không neo cắm vào đất rời"
tags: [ho-dao-sau, tuong-cu, on-thi, dat-roi]
---

# Dạng 01. Tường cừ không neo cắm vào đất rời

```mermaid
flowchart TD
    A["DẠNG 01 – KHÔNG NEO, ĐẤT RỜI"]
    A --> B["Trường hợp 1.1<br/>Không có phụ tải (q = 0)"]
    A --> C["Trường hợp 1.2<br/>Có phụ tải phân bố đều (q > 0)"]
    B --> D["Trình tự tính toán<br/>Ví dụ minh họa"]
    C --> E["Trình tự tính toán<br/>Ví dụ minh họa"]
    D --> F["Các yêu cầu thiết kế áp dụng cho cả hai trường hợp"]
    E --> F
    F --> G["Thiết kế chiều sâu chôn cừ D"]
    F --> H["Thiết kế tiết diện cừ thép hoặc BTCT"]
    F --> I["Kiểm tra HSAT chịu uốn"]
    F --> J["Tìm D theo HSAT chống lật<br/>Sơ đồ đơn giản"]
    classDef mono fill:#fff,stroke:#222,color:#111,stroke-width:1px;
    class A,B,C,D,E,F,G,H,I,J mono;
    linkStyle default stroke:#444,stroke-width:1px;
```

**Sơ đồ 1.1.** *Phân loại trường hợp tính toán và các yêu cầu thiết kế.*

## Mục lục

- [[#I. Trường hợp 1.1 – Không có phụ tải]]
- [[#II. Trường hợp 1.2 – Có phụ tải phân bố đều]]
- [[#III. Thiết kế và kiểm tra theo hệ số an toàn]]

> [!note] Quy ước
> Tính trên dải tường rộng 1 m. MNN: mực nước ngầm; ĐĐM: đáy hố đào. $p>0$ hướng vào hố đào. Dùng Rankine, đất rời đồng nhất, $c=0$, mặt đất ngang và áp lực nước hai bên cân bằng. $z$ đo từ mặt đất hướng xuống, $x$ đo từ ĐĐM hướng xuống. Giữ đủ chữ số trong máy tính; số hiển thị được làm tròn. Quy ước hình vẽ: nét gạch chéo biểu thị áp lực dương, nét gạch ngang biểu thị áp lực âm; nét đứt biểu thị đường ngoại suy hoặc đường dóng. DDM trên hình là đáy hố đào (ĐĐM).

## I. Trường hợp 1.1 – Không có phụ tải

$$q=0$$

### 1. Sơ đồ tính toán

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!9] (0,0)--(2.3,0)--(2.30000,7.06003)--(-1.75000,7.06003)--(-1.75,3)--(0,3)--cycle;
\draw[edge] (-1.75000,3.00000)--(0.00000,3.00000);
\draw[edge] (0.00000,0.00000)--(2.30000,0.00000);
\draw[black,line width=2.5pt] (0.00000,0.00000)--(0.00000,6.76003);
\foreach \x in {.15,.4,...,2.15}{\draw[thin] (\x,0)--({\x-.12},.15);}
\foreach \x in {-1.6,-1.35,...,-.1}{\draw[thin] (\x,3)--({\x-.12},3.15);}
\draw[black,dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.75000,1.00000)--(2.30000,1.00000);
\draw (2,1)--(1.87,.82)--(2.13,.82)--cycle;
\node[above,fill=white,inner sep=1pt] at (-0.90000,1.00000) {MNN};
\node[above] at (-0.90000,3.00000) {DDM};
\node[font=\small] at (1.18000,0.47000) {$\gamma,\varphi'$};
\node[] at (1.20000,1.70000) {$\gamma_{sat},\varphi'$};
\node[] at (1.20000,2.25000) {$c=0$};
\draw[dim] (-2.05000,0.00000)--(-2.05000,3.00000) node[midway,left,fill=white,inner sep=1pt] {$H$};
\draw[dim] (-2.05000,3.00000)--(-2.05000,6.76003) node[midway,left,fill=white,inner sep=1pt] {$D_{lt}$};
\draw[dim] (2.60000,0.00000)--(2.60000,1.00000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (2.60000,1.00000)--(2.60000,3.00000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (2.60000,3.00000)--(2.60000,3.50000) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\draw[dim] (2.60000,3.50000)--(2.60000,6.76003) node[midway,right,fill=white,inner sep=1pt] {$L_4$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below] at (0.00000,6.76003) {$B$};
\begin{scope}
\clip (5.45000,0.00000)--(5.45000,0.00000)--(5.57800,1.00000)--(5.70600,3.00000)--(5.94664,6.76003)--(5.45000,6.76003)--cycle;
\foreach \h in {-1.6100,-1.4400,...,6.2466}{\draw[thin,black!75] (\h,0.0000)--({\h+6.7600},6.7600);}
\end{scope}
\draw[edge] (5.45000,0.00000)--(5.45000,0.00000)--(5.57800,1.00000)--(5.70600,3.00000)--(5.94664,6.76003)--(5.45000,6.76003)--cycle;
\begin{scope}
\clip (5.45000,3.00000)--(3.28423,6.76003)--(5.45000,6.76003)--cycle;
\foreach \h in {3.0900,3.2500,...,6.7300}{\draw[thin,black!75] (3.1842,\h)--(5.5500,\h);}
\end{scope}
\draw[edge] (5.45000,3.00000)--(3.28423,6.76003)--(5.45000,6.76003)--cycle;
\draw[black,line width=1.1pt] (5.45000,0.00000)--(5.45000,6.76003);
\node[font=\large] at (5.45000,-0.65000) {$p'_a,\ p'_p$};
\node[right,fill=white,inner sep=1pt] at (5.81000,2.10000) {$p'_a$};
\node[left,fill=white,inner sep=1pt] at (4.80000,6.26003) {$p'_p$};
\draw[guide] (2.85000,0.00000)--(12.30000,0.00000);
\draw[guide] (2.85000,1.00000)--(12.30000,1.00000);
\draw[guide] (2.85000,3.00000)--(12.30000,3.00000);
\draw[guide] (2.85000,3.50000)--(12.30000,3.50000);
\draw[guide] (2.85000,6.01109)--(12.30000,6.01109);
\draw[guide] (2.85000,6.76003)--(12.30000,6.76003);
\begin{scope}
\clip (9.15000,0.00000)--(9.15000,0.00000)--(9.22147,1.00000)--(9.29293,3.00000)--(9.15000,3.50000)--cycle;
\foreach \h in {5.3500,5.5200,...,9.5929}{\draw[thin,black!75] (\h,0.0000)--({\h+3.5000},3.5000);}
\end{scope}
\draw[edge] (9.15000,0.00000)--(9.15000,0.00000)--(9.22147,1.00000)--(9.29293,3.00000)--(9.15000,3.50000)--cycle;
\begin{scope}
\clip (9.15000,3.50000)--(8.43216,6.01109)--(9.15000,6.18569)--cycle;
\foreach \h in {3.5900,3.7500,...,6.1557}{\draw[thin,black!75] (8.3322,\h)--(9.2500,\h);}
\end{scope}
\draw[edge] (9.15000,3.50000)--(8.43216,6.01109)--(9.15000,6.18569)--cycle;
\begin{scope}
\clip (9.15000,6.18569)--(11.51127,6.76003)--(9.15000,6.76003)--cycle;
\foreach \h in {8.2757,8.4457,...,11.8113}{\draw[thin,black!75] (\h,6.1857)--({\h+0.5743},6.7600);}
\end{scope}
\draw[edge] (9.15000,6.18569)--(11.51127,6.76003)--(9.15000,6.76003)--cycle;
\draw[dashed] (8.43216,6.01109)--(8.21807,6.76003);
\draw[dashed] (8.21807,6.76003)--(9.15000,6.76003);
\draw[black,line width=1.1pt] (9.15000,0.00000)--(9.15000,6.76003);
\node[font=\large] at (9.15000,-0.65000) {$p'_{net}$};
\node[above left] at (9.15000,0.00000) {$A$};
\node[right,fill=white,inner sep=1pt] at (9.15000,3.50000) {$E$};
\node[left] at (8.43216,6.01109) {$F$};
\node[below] at (9.15000,6.76003) {$B$};
\node[right,fill=white,inner sep=1pt] at (9.22147,1.00000) {$\sigma'_1$};
\node[right,fill=white,inner sep=1pt] at (9.29293,3.00000) {$\sigma'_2$};
\node[below] at (8.21807,6.76003) {$-\sigma'_3$};
\node[below] at (11.51127,6.76003) {$\sigma'_4$};
\draw[->,line width=1.5pt] (11.05000,2.06250)--(9.15000,2.06250);
\node[above] at (10.45000,2.06250) {$P$};
\draw[dim] (11.45000,2.06250)--(11.45000,3.50000) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\draw[dim] (12.25000,6.01109)--(12.25000,6.76003) node[midway,right,fill=white,inner sep=1pt] {$L_5$};
\node[fill=white,inner sep=1pt] at (9.43000,2.70000) {$+$};
\node[fill=white,inner sep=1pt] at (8.91000,4.75555) {$-$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.1.** *Sơ đồ tính toán tường cừ không có phụ tải. Từ trái sang phải: sơ đồ hình học và kích thước; biểu đồ áp lực chủ động $p'_a$ và bị động $p'_p$ trước khi xét đảo chiều ở chân cừ; biểu đồ áp lực ròng $p'_{net}$ sau hiệu chỉnh. Điểm B là mũi cừ lý thuyết.*

**Bảng 1.1.** *Ký hiệu và ý nghĩa các đại lượng.*

| Ký hiệu | Ý nghĩa |
|---|---|
| $H=L_1+L_2$ | Chiều sâu hố đào |
| $L_1$ | Mặt đất – MNN |
| $L_2$ | MNN – ĐĐM |
| $L_3$ | ĐĐM – E (áp lực ròng bằng 0) |
| $L_4$ | E – mũi cừ B |
| $L_5$ | Vùng hiệu chỉnh, từ F đến cao độ B |
| $D_{lt}=L_3+L_4$ | Chiều sâu chôn cừ lý thuyết |
| $P$ | Hợp lực phần áp lực dương phía trên E |
| $\bar z$ | Cánh tay đòn từ P đến E |
| $z'$ | Khoảng cách E – S, tại S có $Q=0$ |
| $\sigma'_3,\sigma'_4$ | Trị tuyệt đối áp lực ngoại suy bị động và áp lực đảo chiều tại B |
| $\gamma,\gamma_{sat},\gamma_w,\gamma'$ | Dung trọng tự nhiên, bão hòa, nước, đẩy nổi (kN/m³) |
| $p,P,Q,M$ | Áp lực (kPa), hợp lực và lực cắt (kN/m), mômen (kNm/m) |

### 2. Trình tự tính toán

#### Bước 1. Tính ứng suất và áp lực ngang

$$
\boxed{\begin{aligned}
\gamma'&=\gamma_{sat}-\gamma_w\\
K_a&=\tan^2(45^\circ-\varphi'/2)\\
K_p&=\tan^2(45^\circ+\varphi'/2)
\end{aligned}}
$$

**Chú thích HSAT áp lực bị động:**

$$
\boxed{K_p^*=\frac{K_p}{HSAT}}
$$

- Không cho HSAT chiết giảm, hoặc HSAT = 1: dùng $K_p$ nguyên bản.
- Nếu HSAT khác 1 dùng để chiết giảm áp lực bị động: tính $K_p^*$, thay $K_p$ bằng $K_p^*$ trong các công thức tiếp theo của Dạng 01; không giảm $K_a$.
- Nếu đề chỉ ghi HSAT mà không nói rõ mục đích, ghi rõ giả thiết chiết giảm bị động khi chọn cách này. Không tự dùng cùng HSAT để nhân thêm $D$ hoặc mômen.

$$
\boxed{\begin{aligned}
\sigma'_1&=K_a\gamma L_1\\
\sigma'_2&=K_a(\gamma L_1+\gamma' L_2)
\end{aligned}}
$$

Dưới ĐĐM, trước vùng đảo chiều (tọa độ $x$ đo từ ĐĐM):

$$
\boxed{\begin{aligned}
p'_a(x)&=\sigma'_2+K_a\gamma' x\\
p'_p(x)&=K_p\gamma' x\\
p'_{net}(x)&=\sigma'_2+\gamma'x(K_a-K_p)
\end{aligned}}
$$

#### Bước 2. Tính $L_3$, hợp lực $P$ và cánh tay đòn $\bar z$

$$
\boxed{L_3=\frac{\sigma'_2}{\gamma'(K_p-K_a)}}
$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!6] (0.00000,0.00000)--(1.06667,1.40000)--(0.00000,1.40000)--cycle;
\draw[edge] (0.00000,0.00000)--(1.06667,1.40000)--(0.00000,1.40000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.35556,0.82333) {$P_1$};
\fill[black!16] (0.00000,1.40000)--(1.06667,1.40000)--(1.06667,4.20000)--(0.00000,4.20000)--cycle;
\draw[edge] (0.00000,1.40000)--(1.06667,1.40000)--(1.06667,4.20000)--(0.00000,4.20000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.53333,2.69000) {$P_2$};
\fill[black!6] (1.06667,1.40000)--(2.13333,4.20000)--(1.06667,4.20000)--cycle;
\draw[edge] (1.06667,1.40000)--(2.13333,4.20000)--(1.06667,4.20000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (1.42222,3.15667) {$P_3$};
\fill[black!16] (0.00000,4.20000)--(2.13333,4.20000)--(0.00000,4.90000)--cycle;
\draw[edge] (0.00000,4.20000)--(2.13333,4.20000)--(0.00000,4.90000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.71111,4.32333) {$P_4$};
\draw[guide] (-1.50000,0.00000)--(9.40000,0.00000);
\draw[guide] (-1.50000,1.40000)--(9.40000,1.40000);
\draw[guide] (-1.50000,4.20000)--(9.40000,4.20000);
\draw[guide] (-1.50000,4.90000)--(9.40000,4.90000);
\draw[black,line width=1.2pt] (0.00000,0.00000)--(0.00000,4.90000);
\draw[black,line width=1.2pt] (4.00000,0.00000)--(4.00000,4.90000);
\draw[dim] (-0.90000,0.00000)--(-0.90000,1.40000) node[midway,left,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.90000,1.40000)--(-0.90000,4.20000) node[midway,left,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (-0.90000,4.20000)--(-0.90000,4.90000) node[midway,left,fill=white,inner sep=1pt] {$L_3$};
\node[right,fill=white,inner sep=1pt] at (1.06667,1.40000) {$\sigma'_1$};
\node[right,fill=white,inner sep=1pt] at (2.13333,4.20000) {$\sigma'_2$};
\node[below] at (0.00000,4.90000) {$E$};
\node[below] at (4.00000,4.90000) {$E$};
\draw[->,line width=1.1pt] (5.25000,0.93333)--(4.00000,0.93333);
\node[above,font=\small] at (4.60000,0.93333) {$P_1$};
\draw[dim] (5.55000,0.93333)--(5.55000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\draw[->,line width=1.1pt] (5.25000,2.80000)--(4.00000,2.80000);
\node[above,font=\small] at (4.60000,2.80000) {$P_2$};
\draw[dim] (6.27000,2.80000)--(6.27000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\draw[->,line width=1.1pt] (5.25000,3.26667)--(4.00000,3.26667);
\node[above,font=\small] at (4.60000,3.26667) {$P_3$};
\draw[dim] (6.99000,3.26667)--(6.99000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\draw[->,line width=1.1pt] (5.25000,4.43333)--(4.00000,4.43333);
\node[above,font=\small] at (4.60000,4.43333) {$P_4$};
\draw[dim] (7.71000,4.43333)--(7.71000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$a_4$};
\draw[black,line width=1.2pt] (10.10000,0.00000)--(10.10000,4.90000);
\draw[->,line width=1.6pt] (11.50000,2.88750)--(10.10000,2.88750);
\node[above] at (10.80000,2.88750) {$P$};
\draw[dim] (11.80000,2.88750)--(11.80000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\node[below] at (10.10000,4.90000) {$E$};
\node[] at (1.20000,-0.45000) {$p'_{net}$};
\node[] at (4.70000,-0.45000) {$P_i,\ a_i$};
\node[] at (10.80000,-0.45000) {$P,\ \bar z$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.2.** *Quy đổi biểu đồ áp lực thành hợp lực. Từ trái sang phải: phân chia diện tích áp lực dương thành 4 thành phần; các lực $P_i$ và cánh tay đòn $a_i$ đến E; hợp lực $P$ và cánh tay đòn $\bar z$.*

**Bảng 1.2.** *Hợp lực thành phần và cánh tay đòn.*

| Hình | Hợp lực $P_i$ | Cánh tay đòn $a_i$ |
|---|---|---|
| 1. Tam giác | $\frac{\sigma'_1L_1}{2}$ | $\frac{L_1}{3}+L_2+L_3$ |
| 2. Chữ nhật | $\sigma'_1L_2$ | $\frac{L_2}{2}+L_3$ |
| 3. Tam giác | $\frac{(\sigma'_2-\sigma'_1)L_2}{2}$ | $\frac{L_2}{3}+L_3$ |
| 4. Tam giác | $\frac{\sigma'_2L_3}{2}$ | $\frac{2L_3}{3}$ |

$$
\boxed{\begin{aligned}
P&=\sum_{i=1}^{4}P_i\\
M_E&=\sum_{i=1}^{4}P_i a_i\\
\bar z&=M_E/P
\end{aligned}}
$$

#### Bước 3. Giải phương trình bậc bốn tìm $L_4$

$$
\boxed{\sigma'_5=(\gamma L_1+\gamma' L_2)K_p+\gamma'L_3(K_p-K_a)}
$$

$$
\boxed{\begin{aligned}
A_1&=\frac{\sigma'_5}{\gamma'(K_p-K_a)}\\
A_2&=\frac{8P}{\gamma'(K_p-K_a)}\\
A_3&=\frac{6P[2\gamma'\bar z(K_p-K_a)+\sigma'_5]}{(\gamma')^2(K_p-K_a)^2}\\
A_4&=\frac{P(6\bar z\sigma'_5+4P)}{(\gamma')^2(K_p-K_a)^2}
\end{aligned}}
$$

$$
\boxed{L_4^4+A_1L_4^3-A_2L_4^2-A_3L_4-A_4=0}
$$

Chọn nghiệm thực dương phù hợp với sơ đồ áp lực. Không cần dẫn xuất phương trình cân bằng khi đề không yêu cầu.

#### Bước 4. Thiết kế chiều sâu chôn cừ và hoàn thiện biểu đồ áp lực

$$
\boxed{\begin{aligned}
D_{lt}&=L_3+L_4\\
D_{tk}&=FS_DD_{lt}\\
L_{\mathrm{cu}}&=H+D_{tk}
\end{aligned}}
$$

Hệ số gia tăng chiều sâu $FS_D$ lấy theo đề; thường dùng 1.2–1.4. Không phải HSAT chống lật.

$$
\boxed{\begin{aligned}
\sigma'_3&=\gamma'L_4(K_p-K_a)\\
\sigma'_4&=\sigma'_5+\sigma'_3\\
L_5&=\frac{\sigma'_3L_4-2P}{\sigma'_3+\sigma'_4}
\end{aligned}}
$$

$$
\boxed{0<L_5<L_4}
$$

#### Bước 5. Tính nội lực và mômen lớn nhất

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\begin{scope}
\clip (0.00000,0.00000)--(0.00000,0.00000)--(0.65000,1.00000)--(1.20000,3.00000)--(0.00000,3.50000)--cycle;
\foreach \h in {-3.8000,-3.6300,...,1.5000}{\draw[thin,black!75] (\h,0.0000)--({\h+3.5000},3.5000);}
\end{scope}
\draw[edge] (0.00000,0.00000)--(0.00000,0.00000)--(0.65000,1.00000)--(1.20000,3.00000)--(0.00000,3.50000)--cycle;
\begin{scope}
\clip (0.00000,3.50000)--(-1.70000,5.20000)--(0.00000,5.20000)--cycle;
\foreach \h in {3.5900,3.7500,...,5.1700}{\draw[thin,black!75] (-1.8000,\h)--(0.1000,\h);}
\end{scope}
\draw[edge] (0.00000,3.50000)--(-1.70000,5.20000)--(0.00000,5.20000)--cycle;
\draw[black,line width=1.4pt] (0.00000,0.00000)--(0.00000,5.20000);
\draw[->,line width=1.5pt] (2.30000,1.77201)--(0.00000,1.77201);
\node[above] at (1.60000,1.77201) {$P$};
\draw[->,line width=1.5pt] (-2.10000,4.63333)--(0.00000,4.63333);
\node[above] at (-1.50000,4.63333) {$P_x$};
\draw[guide] (-2.55000,1.77201)--(4.00000,1.77201);
\draw[guide] (-2.55000,3.50000)--(4.00000,3.50000);
\draw[guide] (-2.55000,4.63333)--(4.00000,4.63333);
\draw[guide] (-2.55000,5.20000)--(4.00000,5.20000);
\draw[dim] (2.55000,1.77201)--(2.55000,3.50000) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\draw[dim] (2.55000,3.50000)--(2.55000,5.20000) node[midway,right,fill=white,inner sep=1pt] {$z'$};
\draw[dim] (3.65000,1.77201)--(3.65000,5.20000) node[midway,right,fill=white,inner sep=1pt] {$\bar z+z'$};
\draw[dim] (-2.45000,4.63333)--(-2.45000,5.20000) node[midway,left,fill=white,inner sep=1pt] {$z'/3$};
\node[right,fill=white,inner sep=1pt] at (0.00000,3.50000) {$E$};
\node[below] at (0.00000,5.20000) {$S$};
\node[below] at (-1.70000,5.20000) {$\gamma'(K_p-K_a)z'$};
\node[below] at (0.65000,5.20000) {$Q=0$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.3.** *Sơ đồ xác định mômen cực đại tại mặt cắt S. Hợp lực $P$ của vùng áp lực dương và hợp lực $P_x$ của tam giác áp lực âm tác dụng trái chiều; các cánh tay đòn được đo đến S, tại đó $Q=0$.*

$$
\boxed{\begin{aligned}
z'&=\sqrt{\frac{2P}{\gamma'(K_p-K_a)}}\\
z_S&=H+L_3+z'
\end{aligned}}
$$

$$
\boxed{M_{\max}=P(\bar z+z')-\frac{\gamma'(K_p-K_a)(z')^3}{6}}
$$

$$
\boxed{M_{\max}=P\left(\bar z+\frac23z'\right)}
$$

Điều kiện sử dụng: $z'\le L_4-L_5$. Nếu không thỏa, dùng biểu đồ nội lực từng đoạn và xét các điểm $Q=0$.

**Biểu đồ nội lực (nếu đề yêu cầu):** $t$ là tọa độ cục bộ từ đầu đoạn, $m$ là độ dốc áp lực. Quy ước $dQ/dz=p$, $dM/dz=Q$.

$$
\boxed{\begin{aligned}
p(t)&=p_i+mt\\
Q(t)&=Q_i+p_it+\frac{mt^2}{2}\\
M(t)&=M_i+Q_it+\frac{p_it^2}{2}+\frac{mt^3}{6}
\end{aligned}}
$$

**Bảng 1.3.** *Thông số áp lực dùng để xác định nội lực từng đoạn.*

| Đoạn | $p_i$ | $m$ | Chiều dài |
|---|---|---|---|
| MĐ – MNN | $0$ | $K_a\gamma$ | $L_1$ |
| MNN – ĐĐM | $\sigma'_1$ | $K_a\gamma'$ | $L_2$ |
| ĐĐM – E | $\sigma'_2$ | $-\gamma'(K_p-K_a)$ | $L_3$ |
| E – F | $0$ | $-\gamma'(K_p-K_a)$ | $L_4-L_5$ |
| F – B | $-\gamma'(K_p-K_a)(L_4-L_5)$ | $\dfrac{\sigma'_3+\sigma'_4}{L_5}-\gamma'(K_p-K_a)$ | $L_5$ |

$$
\boxed{Q_A=M_A=0,\quad Q_B=M_B=0}
$$

Nội lực đầu đoạn lấy từ cuối đoạn trước. Biểu đồ cân bằng dùng $D_{lt}$, không tự kéo dài biểu đồ đến $D_{tk}$.

#### Bước 6. Thiết kế tiết diện

**a) Cừ thép Larssen**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\draw[black,line width=2pt] (0,0)--(.55,0)--(1.05,1.1)--(2,1.1)--(2.5,0)--(3.05,0)--(3.55,1.1)--(4.5,1.1)--(5,0)--(5.5,0);
\draw[guide] (-.15,.55)--(5.65,.55);
\node[above] at (2.75,-.3) {$W$};
\draw[dim] (0,1.45)--(2.5,1.45) node[midway,below] {$b$};
\node at (2.75,2.15) {Larssen};
\begin{scope}[shift={(7,0)}]
\fill[black!8] (0,0) rectangle (3,2.2);
\fill[black!25] (0,0) rectangle (3,.45);
\draw[edge] (0,0) rectangle (3,2.2);
\foreach \x in {.25,.75,...,2.75}{\fill (\x,1.95) circle[radius=.06];}
\draw[dim] (-.35,0)--(-.35,1.95) node[midway,left] {$h_0$};
\draw[dim] (3.25,0)--(3.25,.45) node[midway,right] {$x$};
\draw[dim] (0,2.5)--(3,2.5) node[midway,below] {$b=1000\,\mathrm{mm}$};
\node[above] at (1.5,1.92) {$A_s$};
\draw[->] (3.65,.225)--(5,.225) node[midway,above] {$R_bbx$};
\draw[->] (5,1.95)--(3.65,1.95) node[midway,below] {$R_sA_s$};
\draw[dim] (5.25,.225)--(5.25,1.95) node[midway,right] {$z_i$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.4.** *Tiết diện tường cừ chịu uốn. Bên trái: tiết diện cừ thép Larssen, mômen kháng uốn $W$ và bề rộng $b$. Bên phải: tiết diện bê tông cốt thép, vùng nén, cốt thép chịu kéo $A_s$ và cặp nội lực chịu uốn.*

$$
\boxed{\begin{aligned}
W_{yc}&=\frac{1000|M_{\max}|}{[\sigma]}\\
W_{\mathrm{chon}}&\ge W_{yc}\\
\sigma_{\mathrm{thuc}}&=\frac{1000|M_{\max}|}{W_{\mathrm{chon}}}\le[\sigma]
\end{aligned}}
$$

$W$ (cm³/m), $M$ (kNm/m), ứng suất (MPa). Tra catalogue theo mômen kháng uốn trên 1 m tường.

**b) ★ Thiết kế hoặc kiểm tra theo HSAT chịu uốn**

$$
\boxed{\begin{aligned}
M_{tk}&=\frac{W_{\mathrm{chon}}[\sigma]}{1000}\\
FS_M&=\frac{M_{tk}}{|M_{\max}|}\\
W_{yc}&=\frac{1000FS_{M,yc}|M_{\max}|}{[\sigma]}\\
FS_{M,\mathrm{thuc}}&\ge FS_{M,yc}
\end{aligned}}
$$

Chỉ dùng tỷ số này nếu đề định nghĩa $M_{tk}$ là khả năng chịu uốn và yêu cầu hệ số dự trữ bổ sung. Không nhầm với hệ số Rowe của tường có neo hoặc nhân lặp hệ số đã nằm trong ứng suất cho phép.

**c) ★ Tường BTCT (chịu uốn đơn)**

$$
\boxed{\begin{aligned}
h_0&=h-a\\
\alpha_m&=\frac{|M|}{R_bbh_0^2}\\
\xi&=1-\sqrt{1-2\alpha_m}\\
x&=\xi h_0\\
A_s&=\frac{\xi R_bbh_0}{R_s}\\
s_{\max}&=\frac{1000\pi\phi^2}{4A_s}
\end{aligned}}
$$

$$
\boxed{A_s\approx\frac{|M|}{0.9R_sh_0}}
$$

$M$ dùng Nmm trên dải rộng $b=1000$ mm; $1\,\mathrm{kNm}=10^6\,\mathrm{Nmm}$. $R_b,R_s$ tính bằng MPa. Kiểm tra $\alpha_m\le\alpha_R$, bố trí thép, chịu cắt và cấu tạo theo đề. Nếu đề cho mômen thiết kế riêng, dùng mômen đó.

### 3. Ví dụ 1.1 – Không có phụ tải



**Bảng 1.4.** *Thông số đầu vào của bài toán.*

| Thông số | Giá trị |
|---|---:|
| $H$ | 6 m |
| $L_1,L_2$ | 2 m, 4 m |
| $\gamma,\gamma_{sat},\gamma_w$ | 16, 18, 10 kN/m³ |
| $\varphi',c$ | 30°, 0 kPa |
| $q$ | 0 kPa |
| $FS_D$ | 1.2 |
| $[\sigma]$ | 210 MPa |

Yêu cầu: tính áp lực, chiều sâu chôn cừ, mômen lớn nhất và thiết kế tiết diện. Không chiết giảm thêm $K_p$.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!9] (0,0)--(4.4,0)--(4.4,4.8)--(-2,4.8)--(-2,3)--(0,3)--cycle;
\draw[edge] (-2,3)--(0,3) (0,0)--(4.4,0);
\draw[black,line width=2.5pt] (0,0)--(0,4.5);
\draw[dashed] (-2,1)--(4.4,1);
\draw (4,1)--(3.86,.82)--(4.14,.82)--cycle;
\node[above] at (-1,1) {MNN};
\node[above] at (-1,3) {DDM};
\node at (2.2,.48) {$\gamma=16,\ \varphi'=30^\circ$};
\node at (2.2,1.7) {$\gamma_{sat}=18,\ \gamma_w=10$};
\node at (2.2,2.3) {$c=0,\ \varphi'=30^\circ$};
\draw[dim] (-2.3,0)--(-2.3,3) node[midway,left] {$6\,\mathrm{m}$};
\draw[dim] (-2.3,3)--(-2.3,4.5) node[midway,left] {$D=?$};
\draw[dim] (4.65,0)--(4.65,1) node[midway,right] {$2\,\mathrm{m}$};
\draw[dim] (4.65,1)--(4.65,3) node[midway,right] {$4\,\mathrm{m}$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.5.** *Sơ đồ hình học và thông số của bài toán không có phụ tải. Chiều sâu hố đào, vị trí mực nước ngầm và các chỉ tiêu cơ lý của đất; chiều sâu chôn cừ chưa xác định. Dung trọng tính bằng kN/m³.*

#### Bước 1. Tính ứng suất và áp lực ngang

$$
\boxed{\gamma'=\gamma_{sat}-\gamma_w}
$$

$$
\gamma'=18-10=\boxed{8\,\mathrm{kN/m^3}}
$$

$$
\boxed{\begin{aligned}
K_a&=\tan^2(45^\circ-\varphi'/2)\\
K_p&=\tan^2(45^\circ+\varphi'/2)
\end{aligned}}
$$

$$
\begin{aligned}
K_a&=\tan^2(45^\circ-15^\circ)=\boxed{1/3}\\
K_p&=\tan^2(45^\circ+15^\circ)=\boxed{3}
\end{aligned}
$$

$$
\boxed{\begin{aligned}
\sigma'_1&=K_a\gamma L_1\\
\sigma'_2&=K_a(\gamma L_1+\gamma' L_2)
\end{aligned}}
$$

$$
\begin{aligned}
\sigma'_1&=16\times2/3=\boxed{10.667}\\
\sigma'_2&=(16\times2+8\times4)/3=\boxed{21.333}
\end{aligned}
$$

Áp lực tính bằng kPa.

$$
\boxed{\begin{aligned}
p'_a(x)&=\sigma'_2+K_a\gamma' x\\
p'_p(x)&=K_p\gamma' x\\
p'_{net}(x)&=p'_a-p'_p
\end{aligned}}
$$

$$
\begin{aligned}
p'_a(x)&=21.333+2.667x\\
p'_p(x)&=24x\\
p'_{net}(x)&=21.333-21.333x
\end{aligned}
$$

#### Bước 2. Tính $L_3$, $P$ và $\bar z$

$$
\boxed{L_3=\frac{\sigma'_2}{\gamma'(K_p-K_a)}}
$$

$$
L_3=\frac{21.333}{8(3-1/3)}=\boxed{1\,\mathrm m}
$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!6] (0.00000,0.00000)--(1.06667,1.40000)--(0.00000,1.40000)--cycle;
\draw[edge] (0.00000,0.00000)--(1.06667,1.40000)--(0.00000,1.40000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.35556,0.82333) {$P_1$};
\fill[black!16] (0.00000,1.40000)--(1.06667,1.40000)--(1.06667,4.20000)--(0.00000,4.20000)--cycle;
\draw[edge] (0.00000,1.40000)--(1.06667,1.40000)--(1.06667,4.20000)--(0.00000,4.20000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.53333,2.69000) {$P_2$};
\fill[black!6] (1.06667,1.40000)--(2.13333,4.20000)--(1.06667,4.20000)--cycle;
\draw[edge] (1.06667,1.40000)--(2.13333,4.20000)--(1.06667,4.20000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (1.42222,3.15667) {$P_3$};
\fill[black!16] (0.00000,4.20000)--(2.13333,4.20000)--(0.00000,4.90000)--cycle;
\draw[edge] (0.00000,4.20000)--(2.13333,4.20000)--(0.00000,4.90000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.71111,4.32333) {$P_4$};
\draw[guide] (-1.50000,0.00000)--(9.40000,0.00000);
\draw[guide] (-1.50000,1.40000)--(9.40000,1.40000);
\draw[guide] (-1.50000,4.20000)--(9.40000,4.20000);
\draw[guide] (-1.50000,4.90000)--(9.40000,4.90000);
\draw[black,line width=1.2pt] (0.00000,0.00000)--(0.00000,4.90000);
\draw[black,line width=1.2pt] (4.00000,0.00000)--(4.00000,4.90000);
\draw[dim] (-0.90000,0.00000)--(-0.90000,1.40000) node[midway,left,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.90000,1.40000)--(-0.90000,4.20000) node[midway,left,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (-0.90000,4.20000)--(-0.90000,4.90000) node[midway,left,fill=white,inner sep=1pt] {$L_3$};
\node[right,fill=white,inner sep=1pt] at (1.06667,1.40000) {$10.667$};
\node[right,fill=white,inner sep=1pt] at (2.13333,4.20000) {$21.333$};
\node[below] at (0.00000,4.90000) {$E$};
\node[below] at (4.00000,4.90000) {$E$};
\draw[->,line width=1.1pt] (5.25000,0.93333)--(4.00000,0.93333);
\node[above,font=\small] at (4.60000,0.93333) {$P_1$};
\draw[dim] (5.55000,0.93333)--(5.55000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\draw[->,line width=1.1pt] (5.25000,2.80000)--(4.00000,2.80000);
\node[above,font=\small] at (4.60000,2.80000) {$P_2$};
\draw[dim] (6.27000,2.80000)--(6.27000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\draw[->,line width=1.1pt] (5.25000,3.26667)--(4.00000,3.26667);
\node[above,font=\small] at (4.60000,3.26667) {$P_3$};
\draw[dim] (6.99000,3.26667)--(6.99000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\draw[->,line width=1.1pt] (5.25000,4.43333)--(4.00000,4.43333);
\node[above,font=\small] at (4.60000,4.43333) {$P_4$};
\draw[dim] (7.71000,4.43333)--(7.71000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$a_4$};
\draw[black,line width=1.2pt] (10.10000,0.00000)--(10.10000,4.90000);
\draw[->,line width=1.6pt] (11.50000,2.88750)--(10.10000,2.88750);
\node[above] at (10.80000,2.88750) {$P$};
\draw[dim] (11.80000,2.88750)--(11.80000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\node[below] at (10.10000,4.90000) {$E$};
\node[] at (1.20000,-0.45000) {$p'_{net}$};
\node[] at (4.70000,-0.45000) {$P_i,\ a_i$};
\node[] at (10.80000,-0.45000) {$P,\ \bar z$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.6.** *Phân chia biểu đồ áp lực trong ví dụ. Từ trái sang phải: biểu đồ áp lực (kPa) được chia thành 4 phần; vị trí các lực $P_i$ và cánh tay đòn $a_i$; hợp lực $P$ và vị trí đặt lực đối với E.*

$$
\boxed{\begin{aligned}
P_1&=\frac{\sigma'_1L_1}{2}\\
P_2&=\sigma'_1L_2\\
P_3&=\frac{(\sigma'_2-\sigma'_1)L_2}{2}\\
P_4&=\frac{\sigma'_2L_3}{2}
\end{aligned}}
$$

$$
\begin{aligned}
P_1&=10.667\times2/2=10.667\\
P_2&=10.667\times4=42.667\\
P_3&=(21.333-10.667)\times4/2=21.333\\
P_4&=21.333\times1/2=10.667
\end{aligned}
$$

Đơn vị: kN/m.

$$
\boxed{\begin{aligned}
a_1&=\frac{L_1}{3}+L_2+L_3\\
a_2&=\frac{L_2}{2}+L_3\\
a_3&=\frac{L_2}{3}+L_3\\
a_4&=\frac{2L_3}{3}
\end{aligned}}
$$

$$
\begin{aligned}
a_1&=2/3+4+1=5.667\\
a_2&=4/2+1=3\\
a_3&=4/3+1=2.333\\
a_4&=2\times1/3=0.667
\end{aligned}
$$

Đơn vị: m.

**Bảng 1.5.** *Tính hợp lực và mômen của các thành phần.*

| Hình | $P_i$ (kN/m) | $a_i$ (m) | $P_i a_i$ (kNm/m) |
|---|---:|---:|---:|
| 1 | 10.667 | 5.667 | 60.444 |
| 2 | 42.667 | 3 | 128 |
| 3 | 21.333 | 2.333 | 49.778 |
| 4 | 10.667 | 0.667 | 7.111 |
| **Tổng** | **85.333** | | **245.333** |

$$
\boxed{\begin{aligned}
P&=\sum P_i\\
\bar z&=\frac{\sum P_i a_i}{P}
\end{aligned}}
$$

$$
P=10.667+42.667+21.333+10.667=\boxed{85.333\,\mathrm{kN/m}}
$$

$$
\bar z=\frac{245.333}{85.333}=\boxed{2.875\,\mathrm m}
$$

#### Bước 3. Giải phương trình tìm $L_4$

$$
\boxed{\sigma'_5=(\gamma L_1+\gamma' L_2)K_p+\gamma'L_3(K_p-K_a)}
$$

$$
\sigma'_5=(16\times2+8\times4)\times3+8\times1(3-1/3)=\boxed{213.333\,\mathrm{kPa}}
$$

$$
\boxed{\begin{aligned}
A_1&=\frac{\sigma'_5}{\gamma'(K_p-K_a)}\\
A_2&=\frac{8P}{\gamma'(K_p-K_a)}\\
A_3&=\frac{6P[2\gamma'\bar z(K_p-K_a)+\sigma'_5]}{(\gamma')^2(K_p-K_a)^2}\\
A_4&=\frac{P(6\bar z\sigma'_5+4P)}{(\gamma')^2(K_p-K_a)^2}
\end{aligned}}
$$

$$
\begin{aligned}
A_1&=\frac{213.333}{8(3-1/3)}=\boxed{10}\\
A_2&=\frac{8\times85.333}{8(3-1/3)}=\boxed{32}
\end{aligned}
$$

$$
A_3=\frac{6(85.333)[2\times8\times2.875(3-1/3)+213.333]}{8^2(3-1/3)^2}\approx\boxed{378}
$$

$$
A_4=\frac{85.333[6(2.875)(213.333)+4(85.333)]}{8^2(3-1/3)^2}\approx\boxed{754}
$$

$$
\boxed{L_4^4+A_1L_4^3-A_2L_4^2-A_3L_4-A_4=0}
$$

$$
L_4^4+10L_4^3-32L_4^2-378L_4-754=0
$$

Giải phương trình, lấy nghiệm thực dương:

$$
\boxed{L_4=6.52\,\mathrm m}
$$

#### Bước 4. Thiết kế chiều sâu chôn cừ

$$
\boxed{\begin{aligned}
D_{lt}&=L_3+L_4\\
D_{tk}&=FS_DD_{lt}\\
L_{\mathrm{cu}}&=H+D_{tk}
\end{aligned}}
$$

$$
\begin{aligned}
D_{lt}&=1+6.52=\boxed{7.52\,\mathrm m}\\
D_{tk}&=1.2\times7.520051=\boxed{9.024\,\mathrm m}\\
L_{\mathrm{cu}}&=6+9.024=\boxed{15.024\,\mathrm m}
\end{aligned}
$$

$$
\boxed{\begin{aligned}
\sigma'_3&=\gamma'L_4(K_p-K_a)\\
\sigma'_4&=\sigma'_5+\sigma'_3\\
L_5&=\frac{\sigma'_3L_4-2P}{\sigma'_3+\sigma'_4}
\end{aligned}}
$$

$$
\begin{aligned}
\sigma'_3&=8(3-1/3)\times6.520051=\boxed{139.094\,\mathrm{kPa}}\\
\sigma'_4&=213.333+139.094=\boxed{352.428\,\mathrm{kPa}}
\end{aligned}
$$

$$
L_5=\frac{139.094\times6.520051-2\times85.333}{139.094+352.428}\approx\boxed{1.498\,\mathrm m}
$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!9] (0,0)--(2.3,0)--(2.30000,7.06003)--(-1.75000,7.06003)--(-1.75,3)--(0,3)--cycle;
\draw[edge] (-1.75000,3.00000)--(0.00000,3.00000);
\draw[edge] (0.00000,0.00000)--(2.30000,0.00000);
\draw[black,line width=2.5pt] (0.00000,0.00000)--(0.00000,6.76003);
\foreach \x in {.15,.4,...,2.15}{\draw[thin] (\x,0)--({\x-.12},.15);}
\foreach \x in {-1.6,-1.35,...,-.1}{\draw[thin] (\x,3)--({\x-.12},3.15);}
\draw[black,dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.75000,1.00000)--(2.30000,1.00000);
\draw (2,1)--(1.87,.82)--(2.13,.82)--cycle;
\node[above,fill=white,inner sep=1pt] at (-0.90000,1.00000) {MNN};
\node[above] at (-0.90000,3.00000) {DDM};
\node[font=\small] at (1.18000,0.47000) {$\gamma=16,\ \varphi'=30^\circ$};
\node[] at (1.20000,1.70000) {$\gamma_{sat}=18$};
\node[] at (1.20000,2.25000) {$c=0$};
\draw[dim] (-2.05000,0.00000)--(-2.05000,3.00000) node[midway,left,fill=white,inner sep=1pt] {$6$};
\draw[dim] (-2.05000,3.00000)--(-2.05000,6.76003) node[midway,left,fill=white,inner sep=1pt] {$7.52$};
\draw[dim] (2.60000,0.00000)--(2.60000,1.00000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (2.60000,1.00000)--(2.60000,3.00000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (2.60000,3.00000)--(2.60000,3.50000) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\draw[dim] (2.60000,3.50000)--(2.60000,6.76003) node[midway,right,fill=white,inner sep=1pt] {$L_4$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below] at (0.00000,6.76003) {$B$};
\begin{scope}
\clip (5.45000,0.00000)--(5.45000,0.00000)--(5.57800,1.00000)--(5.70600,3.00000)--(5.94664,6.76003)--(5.45000,6.76003)--cycle;
\foreach \h in {-1.6100,-1.4400,...,6.2466}{\draw[thin,black!75] (\h,0.0000)--({\h+6.7600},6.7600);}
\end{scope}
\draw[edge] (5.45000,0.00000)--(5.45000,0.00000)--(5.57800,1.00000)--(5.70600,3.00000)--(5.94664,6.76003)--(5.45000,6.76003)--cycle;
\begin{scope}
\clip (5.45000,3.00000)--(3.28423,6.76003)--(5.45000,6.76003)--cycle;
\foreach \h in {3.0900,3.2500,...,6.7300}{\draw[thin,black!75] (3.1842,\h)--(5.5500,\h);}
\end{scope}
\draw[edge] (5.45000,3.00000)--(3.28423,6.76003)--(5.45000,6.76003)--cycle;
\draw[black,line width=1.1pt] (5.45000,0.00000)--(5.45000,6.76003);
\node[font=\large] at (5.45000,-0.65000) {$p'_a,\ p'_p$};
\node[right,fill=white,inner sep=1pt] at (5.81000,2.10000) {$p'_a$};
\node[left,fill=white,inner sep=1pt] at (4.80000,6.26003) {$p'_p$};
\draw[guide] (2.85000,0.00000)--(12.30000,0.00000);
\draw[guide] (2.85000,1.00000)--(12.30000,1.00000);
\draw[guide] (2.85000,3.00000)--(12.30000,3.00000);
\draw[guide] (2.85000,3.50000)--(12.30000,3.50000);
\draw[guide] (2.85000,6.01109)--(12.30000,6.01109);
\draw[guide] (2.85000,6.76003)--(12.30000,6.76003);
\begin{scope}
\clip (9.15000,0.00000)--(9.15000,0.00000)--(9.22147,1.00000)--(9.29293,3.00000)--(9.15000,3.50000)--cycle;
\foreach \h in {5.3500,5.5200,...,9.5929}{\draw[thin,black!75] (\h,0.0000)--({\h+3.5000},3.5000);}
\end{scope}
\draw[edge] (9.15000,0.00000)--(9.15000,0.00000)--(9.22147,1.00000)--(9.29293,3.00000)--(9.15000,3.50000)--cycle;
\begin{scope}
\clip (9.15000,3.50000)--(8.43216,6.01109)--(9.15000,6.18569)--cycle;
\foreach \h in {3.5900,3.7500,...,6.1557}{\draw[thin,black!75] (8.3322,\h)--(9.2500,\h);}
\end{scope}
\draw[edge] (9.15000,3.50000)--(8.43216,6.01109)--(9.15000,6.18569)--cycle;
\begin{scope}
\clip (9.15000,6.18569)--(11.51127,6.76003)--(9.15000,6.76003)--cycle;
\foreach \h in {8.2757,8.4457,...,11.8113}{\draw[thin,black!75] (\h,6.1857)--({\h+0.5743},6.7600);}
\end{scope}
\draw[edge] (9.15000,6.18569)--(11.51127,6.76003)--(9.15000,6.76003)--cycle;
\draw[dashed] (8.43216,6.01109)--(8.21807,6.76003);
\draw[dashed] (8.21807,6.76003)--(9.15000,6.76003);
\draw[black,line width=1.1pt] (9.15000,0.00000)--(9.15000,6.76003);
\node[font=\large] at (9.15000,-0.65000) {$p'_{net}$};
\node[above left] at (9.15000,0.00000) {$A$};
\node[right,fill=white,inner sep=1pt] at (9.15000,3.50000) {$E$};
\node[left] at (8.43216,6.01109) {$F$};
\node[below] at (9.15000,6.76003) {$B$};
\node[right,fill=white,inner sep=1pt] at (9.22147,1.00000) {$10.667$};
\node[right,fill=white,inner sep=1pt] at (9.29293,3.00000) {$21.333$};
\node[below] at (8.21807,6.76003) {$-139.094$};
\node[below] at (11.51127,6.76003) {$352.428$};
\draw[->,line width=1.5pt] (11.05000,2.06250)--(9.15000,2.06250);
\node[above] at (10.45000,2.06250) {$P$};
\draw[dim] (11.45000,2.06250)--(11.45000,3.50000) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\draw[dim] (12.25000,6.01109)--(12.25000,6.76003) node[midway,right,fill=white,inner sep=1pt] {$L_5$};
\node[fill=white,inner sep=1pt] at (9.43000,2.70000) {$+$};
\node[fill=white,inner sep=1pt] at (8.91000,4.75555) {$-$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.7.** *Biểu đồ áp lực tại chiều sâu chôn cừ lý thuyết. Từ trái sang phải: sơ đồ hình học; áp lực chủ động và bị động; áp lực ròng đã xét vùng hiệu chỉnh tại mũi cừ. Kích thước tính bằng m, áp lực bằng kPa; không bao gồm phần gia tăng chiều sâu thiết kế.*

#### Bước 5. Tính mômen lớn nhất

$$
\boxed{\begin{aligned}
z'&=\sqrt{\frac{2P}{\gamma'(K_p-K_a)}}\\
z_S&=H+L_3+z'
\end{aligned}}
$$

$$
\begin{aligned}
z'&=\sqrt{\frac{2\times85.333}{8(3-1/3)}}=\boxed{2.828\,\mathrm m}\\
z_S&=6+1+2.828=\boxed{9.828\,\mathrm m}
\end{aligned}
$$

$$
2.828<L_4-L_5=5.022\,\mathrm m
$$

$$
\boxed{M_{\max}=P\left(\bar z+\frac23z'\right)}
$$

$$
M_{\max}=85.333\left(2.875+\frac23\times2.828427\right)\approx\boxed{406.239\,\mathrm{kNm/m}}
$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\draw[guide] (-0.10000,0.00000)--(12.00000,0.00000);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,0.00000) {$0$};
\draw[guide] (-0.10000,1.06508)--(12.00000,1.06508);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,1.06508) {$2$};
\draw[guide] (-0.10000,3.19525)--(12.00000,3.19525);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,3.19525) {$6$};
\draw[guide] (-0.10000,3.72780)--(12.00000,3.72780);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,3.72780) {$7$};
\draw[guide] (-0.10000,5.23405)--(12.00000,5.23405);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,5.23405) {$9.828$};
\draw[guide] (-0.10000,6.58829)--(12.00000,6.58829);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,6.58829) {$12.371$};
\draw[guide] (-0.10000,7.20000)--(12.00000,7.20000);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,7.20000) {$13.52$};
\node[left,font=\small] at (-0.15000,-0.45000) {$z$ (m)};
\draw[black,line width=1pt] (1.50000,0.00000)--(1.50000,7.20000);
\node[] at (1.50000,-0.50000) {$p'_{net}$ (kPa)};
\fill[black!9] (1.50000,0.00000)--(1.50000,0.00000)--(1.50273,0.04800)--(1.50546,0.09600)--(1.50818,0.14400)--(1.51091,0.19200)--(1.51364,0.24000)--(1.51637,0.28800)--(1.51910,0.33600)--(1.52182,0.38400)--(1.52455,0.43200)--(1.52728,0.48000)--(1.53001,0.52800)--(1.53274,0.57600)--(1.53546,0.62400)--(1.53819,0.67200)--(1.54092,0.72000)--(1.54365,0.76800)--(1.54638,0.81600)--(1.54910,0.86400)--(1.55183,0.91200)--(1.55456,0.96000)--(1.55729,1.00800)--(1.56002,1.05600)--(1.56053,1.06508)--(1.56164,1.10400)--(1.56300,1.15200)--(1.56437,1.20000)--(1.56573,1.24800)--(1.56709,1.29600)--(1.56846,1.34400)--(1.56982,1.39200)--(1.57119,1.44000)--(1.57255,1.48800)--(1.57391,1.53600)--(1.57528,1.58400)--(1.57664,1.63200)--(1.57801,1.68000)--(1.57937,1.72800)--(1.58073,1.77600)--(1.58210,1.82400)--(1.58346,1.87200)--(1.58483,1.92000)--(1.58619,1.96800)--(1.58755,2.01600)--(1.58892,2.06400)--(1.59028,2.11200)--(1.59165,2.16000)--(1.59301,2.20800)--(1.59437,2.25600)--(1.59574,2.30400)--(1.59710,2.35200)--(1.59847,2.40000)--(1.59983,2.44800)--(1.60119,2.49600)--(1.60256,2.54400)--(1.60392,2.59200)--(1.60529,2.64000)--(1.60665,2.68800)--(1.60801,2.73600)--(1.60938,2.78400)--(1.61074,2.83200)--(1.61211,2.88000)--(1.61347,2.92800)--(1.61483,2.97600)--(1.61620,3.02400)--(1.61756,3.07200)--(1.61893,3.12000)--(1.62029,3.16800)--(1.62107,3.19525)--(1.61635,3.21600)--(1.60544,3.26400)--(1.59452,3.31200)--(1.58361,3.36000)--(1.57270,3.40800)--(1.56179,3.45600)--(1.55088,3.50400)--(1.53996,3.55200)--(1.52905,3.60000)--(1.51814,3.64800)--(1.50723,3.69600)--(1.50000,3.72780)--(1.49632,3.74400)--(1.48540,3.79200)--(1.47449,3.84000)--(1.46358,3.88800)--(1.45267,3.93600)--(1.44176,3.98400)--(1.43084,4.03200)--(1.41993,4.08000)--(1.40902,4.12800)--(1.39811,4.17600)--(1.38720,4.22400)--(1.37628,4.27200)--(1.36537,4.32000)--(1.35446,4.36800)--(1.34355,4.41600)--(1.33264,4.46400)--(1.32172,4.51200)--(1.31081,4.56000)--(1.29990,4.60800)--(1.28899,4.65600)--(1.27808,4.70400)--(1.26716,4.75200)--(1.25625,4.80000)--(1.24534,4.84800)--(1.23443,4.89600)--(1.22352,4.94400)--(1.21260,4.99200)--(1.20169,5.04000)--(1.19078,5.08800)--(1.17987,5.13600)--(1.16896,5.18400)--(1.15804,5.23200)--(1.15758,5.23405)--(1.14713,5.28000)--(1.13622,5.32800)--(1.12531,5.37600)--(1.11440,5.42400)--(1.10348,5.47200)--(1.09257,5.52000)--(1.08166,5.56800)--(1.07075,5.61600)--(1.05984,5.66400)--(1.04892,5.71200)--(1.03801,5.76000)--(1.02710,5.80800)--(1.01619,5.85600)--(1.00527,5.90400)--(0.99436,5.95200)--(0.98345,6.00000)--(0.97254,6.04800)--(0.96163,6.09600)--(0.95071,6.14400)--(0.93980,6.19200)--(0.92889,6.24000)--(0.91798,6.28800)--(0.90707,6.33600)--(0.89615,6.38400)--(0.89199,6.40232)--(0.98902,6.43200)--(1.14596,6.48000)--(1.30290,6.52800)--(1.45983,6.57600)--(1.50000,6.58829)--(1.61677,6.62400)--(1.77370,6.67200)--(1.93064,6.72000)--(2.08758,6.76800)--(2.24451,6.81600)--(2.40145,6.86400)--(2.55838,6.91200)--(2.71532,6.96000)--(2.87226,7.00800)--(3.02919,7.05600)--(3.18613,7.10400)--(3.34306,7.15200)--(3.50000,7.20000)--(1.50000,7.20000)--cycle;
\draw[edge] (1.50000,0.00000)--(1.50273,0.04800)--(1.50546,0.09600)--(1.50818,0.14400)--(1.51091,0.19200)--(1.51364,0.24000)--(1.51637,0.28800)--(1.51910,0.33600)--(1.52182,0.38400)--(1.52455,0.43200)--(1.52728,0.48000)--(1.53001,0.52800)--(1.53274,0.57600)--(1.53546,0.62400)--(1.53819,0.67200)--(1.54092,0.72000)--(1.54365,0.76800)--(1.54638,0.81600)--(1.54910,0.86400)--(1.55183,0.91200)--(1.55456,0.96000)--(1.55729,1.00800)--(1.56002,1.05600)--(1.56053,1.06508)--(1.56164,1.10400)--(1.56300,1.15200)--(1.56437,1.20000)--(1.56573,1.24800)--(1.56709,1.29600)--(1.56846,1.34400)--(1.56982,1.39200)--(1.57119,1.44000)--(1.57255,1.48800)--(1.57391,1.53600)--(1.57528,1.58400)--(1.57664,1.63200)--(1.57801,1.68000)--(1.57937,1.72800)--(1.58073,1.77600)--(1.58210,1.82400)--(1.58346,1.87200)--(1.58483,1.92000)--(1.58619,1.96800)--(1.58755,2.01600)--(1.58892,2.06400)--(1.59028,2.11200)--(1.59165,2.16000)--(1.59301,2.20800)--(1.59437,2.25600)--(1.59574,2.30400)--(1.59710,2.35200)--(1.59847,2.40000)--(1.59983,2.44800)--(1.60119,2.49600)--(1.60256,2.54400)--(1.60392,2.59200)--(1.60529,2.64000)--(1.60665,2.68800)--(1.60801,2.73600)--(1.60938,2.78400)--(1.61074,2.83200)--(1.61211,2.88000)--(1.61347,2.92800)--(1.61483,2.97600)--(1.61620,3.02400)--(1.61756,3.07200)--(1.61893,3.12000)--(1.62029,3.16800)--(1.62107,3.19525)--(1.61635,3.21600)--(1.60544,3.26400)--(1.59452,3.31200)--(1.58361,3.36000)--(1.57270,3.40800)--(1.56179,3.45600)--(1.55088,3.50400)--(1.53996,3.55200)--(1.52905,3.60000)--(1.51814,3.64800)--(1.50723,3.69600)--(1.50000,3.72780)--(1.49632,3.74400)--(1.48540,3.79200)--(1.47449,3.84000)--(1.46358,3.88800)--(1.45267,3.93600)--(1.44176,3.98400)--(1.43084,4.03200)--(1.41993,4.08000)--(1.40902,4.12800)--(1.39811,4.17600)--(1.38720,4.22400)--(1.37628,4.27200)--(1.36537,4.32000)--(1.35446,4.36800)--(1.34355,4.41600)--(1.33264,4.46400)--(1.32172,4.51200)--(1.31081,4.56000)--(1.29990,4.60800)--(1.28899,4.65600)--(1.27808,4.70400)--(1.26716,4.75200)--(1.25625,4.80000)--(1.24534,4.84800)--(1.23443,4.89600)--(1.22352,4.94400)--(1.21260,4.99200)--(1.20169,5.04000)--(1.19078,5.08800)--(1.17987,5.13600)--(1.16896,5.18400)--(1.15804,5.23200)--(1.15758,5.23405)--(1.14713,5.28000)--(1.13622,5.32800)--(1.12531,5.37600)--(1.11440,5.42400)--(1.10348,5.47200)--(1.09257,5.52000)--(1.08166,5.56800)--(1.07075,5.61600)--(1.05984,5.66400)--(1.04892,5.71200)--(1.03801,5.76000)--(1.02710,5.80800)--(1.01619,5.85600)--(1.00527,5.90400)--(0.99436,5.95200)--(0.98345,6.00000)--(0.97254,6.04800)--(0.96163,6.09600)--(0.95071,6.14400)--(0.93980,6.19200)--(0.92889,6.24000)--(0.91798,6.28800)--(0.90707,6.33600)--(0.89615,6.38400)--(0.89199,6.40232)--(0.98902,6.43200)--(1.14596,6.48000)--(1.30290,6.52800)--(1.45983,6.57600)--(1.50000,6.58829)--(1.61677,6.62400)--(1.77370,6.67200)--(1.93064,6.72000)--(2.08758,6.76800)--(2.24451,6.81600)--(2.40145,6.86400)--(2.55838,6.91200)--(2.71532,6.96000)--(2.87226,7.00800)--(3.02919,7.05600)--(3.18613,7.10400)--(3.34306,7.15200)--(3.50000,7.20000);
\fill[black] (1.56053,1.06508) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (1.56053,1.06508) {$10.67$};
\fill[black] (1.62107,3.19525) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (1.62107,3.19525) {$21.33$};
\fill[black] (0.89199,6.40232) circle[radius=1.3pt];
\node[left,fill=white,inner sep=1pt,font=\scriptsize] at (0.89199,6.40232) {$-107.14$};
\fill[black] (3.50000,7.20000) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (3.50000,7.20000) {$352.43$};
\draw[dashed] (1.50000,3.72780)--(0.71065,7.20000);
\draw[black,line width=1pt] (5.90000,0.00000)--(5.90000,7.20000);
\node[] at (5.90000,-0.50000) {$Q$ (kN/m)};
\fill[black!9] (5.90000,0.00000)--(5.90000,0.00000)--(5.90017,0.04800)--(5.90066,0.09600)--(5.90149,0.14400)--(5.90265,0.19200)--(5.90415,0.24000)--(5.90597,0.28800)--(5.90813,0.33600)--(5.91062,0.38400)--(5.91344,0.43200)--(5.91659,0.48000)--(5.92007,0.52800)--(5.92389,0.57600)--(5.92804,0.62400)--(5.93252,0.67200)--(5.93733,0.72000)--(5.94247,0.76800)--(5.94794,0.81600)--(5.95375,0.86400)--(5.95989,0.91200)--(5.96636,0.96000)--(5.97316,1.00800)--(5.98029,1.05600)--(5.98168,1.06508)--(5.98771,1.10400)--(5.99528,1.15200)--(6.00303,1.20000)--(6.01094,1.24800)--(6.01902,1.29600)--(6.02726,1.34400)--(6.03567,1.39200)--(6.04425,1.44000)--(6.05299,1.48800)--(6.06190,1.53600)--(6.07097,1.58400)--(6.08021,1.63200)--(6.08961,1.68000)--(6.09918,1.72800)--(6.10892,1.77600)--(6.11882,1.82400)--(6.12889,1.87200)--(6.13912,1.92000)--(6.14952,1.96800)--(6.16009,2.01600)--(6.17082,2.06400)--(6.18172,2.11200)--(6.19278,2.16000)--(6.20401,2.20800)--(6.21541,2.25600)--(6.22697,2.30400)--(6.23870,2.35200)--(6.25059,2.40000)--(6.26265,2.44800)--(6.27487,2.49600)--(6.28726,2.54400)--(6.29982,2.59200)--(6.31254,2.64000)--(6.32543,2.68800)--(6.33848,2.73600)--(6.35170,2.78400)--(6.36509,2.83200)--(6.37864,2.88000)--(6.39236,2.92800)--(6.40624,2.97600)--(6.42029,3.02400)--(6.43451,3.07200)--(6.44889,3.12000)--(6.46344,3.16800)--(6.47177,3.19525)--(6.47801,3.21600)--(6.49150,3.26400)--(6.50366,3.31200)--(6.51449,3.36000)--(6.52400,3.40800)--(6.53218,3.45600)--(6.53903,3.50400)--(6.54455,3.55200)--(6.54875,3.60000)--(6.55162,3.64800)--(6.55316,3.69600)--(6.55346,3.72780)--(6.55338,3.74400)--(6.55227,3.79200)--(6.54983,3.84000)--(6.54606,3.88800)--(6.54097,3.93600)--(6.53455,3.98400)--(6.52680,4.03200)--(6.51773,4.08000)--(6.50733,4.12800)--(6.49560,4.17600)--(6.48254,4.22400)--(6.46816,4.27200)--(6.45245,4.32000)--(6.43541,4.36800)--(6.41704,4.41600)--(6.39735,4.46400)--(6.37633,4.51200)--(6.35399,4.56000)--(6.33031,4.60800)--(6.30531,4.65600)--(6.27898,4.70400)--(6.25133,4.75200)--(6.22235,4.80000)--(6.19204,4.84800)--(6.16040,4.89600)--(6.12744,4.94400)--(6.09314,4.99200)--(6.05753,5.04000)--(6.02058,5.08800)--(5.98231,5.13600)--(5.94271,5.18400)--(5.90178,5.23200)--(5.90000,5.23405)--(5.85953,5.28000)--(5.81595,5.32800)--(5.77104,5.37600)--(5.72480,5.42400)--(5.67724,5.47200)--(5.62835,5.52000)--(5.57813,5.56800)--(5.52659,5.61600)--(5.47371,5.66400)--(5.41952,5.71200)--(5.36399,5.76000)--(5.30714,5.80800)--(5.24896,5.85600)--(5.18945,5.90400)--(5.12861,5.95200)--(5.06645,6.00000)--(5.00296,6.04800)--(4.93815,6.09600)--(4.87200,6.14400)--(4.80453,6.19200)--(4.73574,6.24000)--(4.66561,6.28800)--(4.59416,6.33600)--(4.52138,6.38400)--(4.49325,6.40232)--(4.45117,6.43200)--(4.39857,6.48000)--(4.36505,6.52800)--(4.35063,6.57600)--(4.35000,6.58829)--(4.35528,6.62400)--(4.37903,6.67200)--(4.42186,6.72000)--(4.48378,6.76800)--(4.56479,6.81600)--(4.66489,6.86400)--(4.78407,6.91200)--(4.92234,6.96000)--(5.07970,7.00800)--(5.25614,7.05600)--(5.45167,7.10400)--(5.66629,7.15200)--(5.90000,7.20000)--(5.90000,7.20000)--cycle;
\draw[edge] (5.90000,0.00000)--(5.90017,0.04800)--(5.90066,0.09600)--(5.90149,0.14400)--(5.90265,0.19200)--(5.90415,0.24000)--(5.90597,0.28800)--(5.90813,0.33600)--(5.91062,0.38400)--(5.91344,0.43200)--(5.91659,0.48000)--(5.92007,0.52800)--(5.92389,0.57600)--(5.92804,0.62400)--(5.93252,0.67200)--(5.93733,0.72000)--(5.94247,0.76800)--(5.94794,0.81600)--(5.95375,0.86400)--(5.95989,0.91200)--(5.96636,0.96000)--(5.97316,1.00800)--(5.98029,1.05600)--(5.98168,1.06508)--(5.98771,1.10400)--(5.99528,1.15200)--(6.00303,1.20000)--(6.01094,1.24800)--(6.01902,1.29600)--(6.02726,1.34400)--(6.03567,1.39200)--(6.04425,1.44000)--(6.05299,1.48800)--(6.06190,1.53600)--(6.07097,1.58400)--(6.08021,1.63200)--(6.08961,1.68000)--(6.09918,1.72800)--(6.10892,1.77600)--(6.11882,1.82400)--(6.12889,1.87200)--(6.13912,1.92000)--(6.14952,1.96800)--(6.16009,2.01600)--(6.17082,2.06400)--(6.18172,2.11200)--(6.19278,2.16000)--(6.20401,2.20800)--(6.21541,2.25600)--(6.22697,2.30400)--(6.23870,2.35200)--(6.25059,2.40000)--(6.26265,2.44800)--(6.27487,2.49600)--(6.28726,2.54400)--(6.29982,2.59200)--(6.31254,2.64000)--(6.32543,2.68800)--(6.33848,2.73600)--(6.35170,2.78400)--(6.36509,2.83200)--(6.37864,2.88000)--(6.39236,2.92800)--(6.40624,2.97600)--(6.42029,3.02400)--(6.43451,3.07200)--(6.44889,3.12000)--(6.46344,3.16800)--(6.47177,3.19525)--(6.47801,3.21600)--(6.49150,3.26400)--(6.50366,3.31200)--(6.51449,3.36000)--(6.52400,3.40800)--(6.53218,3.45600)--(6.53903,3.50400)--(6.54455,3.55200)--(6.54875,3.60000)--(6.55162,3.64800)--(6.55316,3.69600)--(6.55346,3.72780)--(6.55338,3.74400)--(6.55227,3.79200)--(6.54983,3.84000)--(6.54606,3.88800)--(6.54097,3.93600)--(6.53455,3.98400)--(6.52680,4.03200)--(6.51773,4.08000)--(6.50733,4.12800)--(6.49560,4.17600)--(6.48254,4.22400)--(6.46816,4.27200)--(6.45245,4.32000)--(6.43541,4.36800)--(6.41704,4.41600)--(6.39735,4.46400)--(6.37633,4.51200)--(6.35399,4.56000)--(6.33031,4.60800)--(6.30531,4.65600)--(6.27898,4.70400)--(6.25133,4.75200)--(6.22235,4.80000)--(6.19204,4.84800)--(6.16040,4.89600)--(6.12744,4.94400)--(6.09314,4.99200)--(6.05753,5.04000)--(6.02058,5.08800)--(5.98231,5.13600)--(5.94271,5.18400)--(5.90178,5.23200)--(5.90000,5.23405)--(5.85953,5.28000)--(5.81595,5.32800)--(5.77104,5.37600)--(5.72480,5.42400)--(5.67724,5.47200)--(5.62835,5.52000)--(5.57813,5.56800)--(5.52659,5.61600)--(5.47371,5.66400)--(5.41952,5.71200)--(5.36399,5.76000)--(5.30714,5.80800)--(5.24896,5.85600)--(5.18945,5.90400)--(5.12861,5.95200)--(5.06645,6.00000)--(5.00296,6.04800)--(4.93815,6.09600)--(4.87200,6.14400)--(4.80453,6.19200)--(4.73574,6.24000)--(4.66561,6.28800)--(4.59416,6.33600)--(4.52138,6.38400)--(4.49325,6.40232)--(4.45117,6.43200)--(4.39857,6.48000)--(4.36505,6.52800)--(4.35063,6.57600)--(4.35000,6.58829)--(4.35528,6.62400)--(4.37903,6.67200)--(4.42186,6.72000)--(4.48378,6.76800)--(4.56479,6.81600)--(4.66489,6.86400)--(4.78407,6.91200)--(4.92234,6.96000)--(5.07970,7.00800)--(5.25614,7.05600)--(5.45167,7.10400)--(5.66629,7.15200)--(5.90000,7.20000);
\fill[black] (6.55346,3.72780) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (6.55346,3.72780) {$85.33$};
\fill[black] (5.90000,5.23405) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (5.90000,5.23405) {$0$};
\fill[black] (4.35000,6.58829) circle[radius=1.3pt];
\node[left,fill=white,inner sep=1pt,font=\scriptsize] at (4.35000,6.58829) {$-202.41$};
\fill[black] (5.90000,7.20000) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (5.90000,7.20000) {$0$};
\draw[black,line width=1pt] (9.65000,0.00000)--(9.65000,7.20000);
\node[] at (9.65000,-0.50000) {$M$ (kNm/m)};
\fill[black!9] (9.65000,0.00000)--(9.65000,0.00000)--(9.65000,0.04800)--(9.65003,0.09600)--(9.65009,0.14400)--(9.65021,0.19200)--(9.65041,0.24000)--(9.65071,0.28800)--(9.65113,0.33600)--(9.65168,0.38400)--(9.65239,0.43200)--(9.65328,0.48000)--(9.65437,0.52800)--(9.65568,0.57600)--(9.65722,0.62400)--(9.65901,0.67200)--(9.66109,0.72000)--(9.66345,0.76800)--(9.66614,0.81600)--(9.66916,0.86400)--(9.67253,0.91200)--(9.67628,0.96000)--(9.68042,1.00800)--(9.68497,1.05600)--(9.68588,1.06508)--(9.68996,1.10400)--(9.69540,1.15200)--(9.70129,1.20000)--(9.70764,1.24800)--(9.71447,1.29600)--(9.72178,1.34400)--(9.72959,1.39200)--(9.73790,1.44000)--(9.74673,1.48800)--(9.75608,1.53600)--(9.76596,1.58400)--(9.77639,1.63200)--(9.78737,1.68000)--(9.79892,1.72800)--(9.81104,1.77600)--(9.82374,1.82400)--(9.83704,1.87200)--(9.85093,1.92000)--(9.86545,1.96800)--(9.88058,2.01600)--(9.89635,2.06400)--(9.91275,2.11200)--(9.92982,2.16000)--(9.94754,2.20800)--(9.96593,2.25600)--(9.98501,2.30400)--(10.00478,2.35200)--(10.02525,2.40000)--(10.04643,2.44800)--(10.06833,2.49600)--(10.09096,2.54400)--(10.11434,2.59200)--(10.13846,2.64000)--(10.16335,2.68800)--(10.18900,2.73600)--(10.21544,2.78400)--(10.24267,2.83200)--(10.27069,2.88000)--(10.29953,2.92800)--(10.32919,2.97600)--(10.35967,3.02400)--(10.39100,3.07200)--(10.42317,3.12000)--(10.45621,3.16800)--(10.47535,3.19525)--(10.49011,3.21600)--(10.52485,3.26400)--(10.56035,3.31200)--(10.59653,3.36000)--(10.63332,3.40800)--(10.67063,3.45600)--(10.70839,3.50400)--(10.74652,3.55200)--(10.78493,3.60000)--(10.82356,3.64800)--(10.86231,3.69600)--(10.88802,3.72780)--(10.90112,3.74400)--(10.93991,3.79200)--(10.97858,3.84000)--(11.01707,3.88800)--(11.05530,3.93600)--(11.09319,3.98400)--(11.13066,4.03200)--(11.16762,4.08000)--(11.20401,4.12800)--(11.23974,4.17600)--(11.27474,4.22400)--(11.30892,4.27200)--(11.34221,4.32000)--(11.37452,4.36800)--(11.40578,4.41600)--(11.43592,4.46400)--(11.46484,4.51200)--(11.49247,4.56000)--(11.51874,4.60800)--(11.54357,4.65600)--(11.56687,4.70400)--(11.58856,4.75200)--(11.60857,4.80000)--(11.62683,4.84800)--(11.64324,4.89600)--(11.65773,4.94400)--(11.67023,4.99200)--(11.68065,5.04000)--(11.68892,5.08800)--(11.69495,5.13600)--(11.69867,5.18400)--(11.70000,5.23200)--(11.70000,5.23405)--(11.69886,5.28000)--(11.69516,5.32800)--(11.68884,5.37600)--(11.67982,5.42400)--(11.66801,5.47200)--(11.65333,5.52000)--(11.63571,5.56800)--(11.61507,5.61600)--(11.59132,5.66400)--(11.56440,5.71200)--(11.53422,5.76000)--(11.50070,5.80800)--(11.46376,5.85600)--(11.42333,5.90400)--(11.37933,5.95200)--(11.33167,6.00000)--(11.28028,6.04800)--(11.22508,6.09600)--(11.16600,6.14400)--(11.10294,6.19200)--(11.03583,6.24000)--(10.96461,6.28800)--(10.88917,6.33600)--(10.80945,6.38400)--(10.77788,6.40232)--(10.72542,6.43200)--(10.63771,6.48000)--(10.54744,6.52800)--(10.45575,6.57600)--(10.43219,6.58829)--(10.36376,6.62400)--(10.27262,6.67200)--(10.18346,6.72000)--(10.09741,6.76800)--(10.01560,6.81600)--(9.93917,6.86400)--(9.86925,6.91200)--(9.80698,6.96000)--(9.75349,7.00800)--(9.70992,7.05600)--(9.67738,7.10400)--(9.65704,7.15200)--(9.65000,7.20000)--(9.65000,7.20000)--cycle;
\draw[edge] (9.65000,0.00000)--(9.65000,0.04800)--(9.65003,0.09600)--(9.65009,0.14400)--(9.65021,0.19200)--(9.65041,0.24000)--(9.65071,0.28800)--(9.65113,0.33600)--(9.65168,0.38400)--(9.65239,0.43200)--(9.65328,0.48000)--(9.65437,0.52800)--(9.65568,0.57600)--(9.65722,0.62400)--(9.65901,0.67200)--(9.66109,0.72000)--(9.66345,0.76800)--(9.66614,0.81600)--(9.66916,0.86400)--(9.67253,0.91200)--(9.67628,0.96000)--(9.68042,1.00800)--(9.68497,1.05600)--(9.68588,1.06508)--(9.68996,1.10400)--(9.69540,1.15200)--(9.70129,1.20000)--(9.70764,1.24800)--(9.71447,1.29600)--(9.72178,1.34400)--(9.72959,1.39200)--(9.73790,1.44000)--(9.74673,1.48800)--(9.75608,1.53600)--(9.76596,1.58400)--(9.77639,1.63200)--(9.78737,1.68000)--(9.79892,1.72800)--(9.81104,1.77600)--(9.82374,1.82400)--(9.83704,1.87200)--(9.85093,1.92000)--(9.86545,1.96800)--(9.88058,2.01600)--(9.89635,2.06400)--(9.91275,2.11200)--(9.92982,2.16000)--(9.94754,2.20800)--(9.96593,2.25600)--(9.98501,2.30400)--(10.00478,2.35200)--(10.02525,2.40000)--(10.04643,2.44800)--(10.06833,2.49600)--(10.09096,2.54400)--(10.11434,2.59200)--(10.13846,2.64000)--(10.16335,2.68800)--(10.18900,2.73600)--(10.21544,2.78400)--(10.24267,2.83200)--(10.27069,2.88000)--(10.29953,2.92800)--(10.32919,2.97600)--(10.35967,3.02400)--(10.39100,3.07200)--(10.42317,3.12000)--(10.45621,3.16800)--(10.47535,3.19525)--(10.49011,3.21600)--(10.52485,3.26400)--(10.56035,3.31200)--(10.59653,3.36000)--(10.63332,3.40800)--(10.67063,3.45600)--(10.70839,3.50400)--(10.74652,3.55200)--(10.78493,3.60000)--(10.82356,3.64800)--(10.86231,3.69600)--(10.88802,3.72780)--(10.90112,3.74400)--(10.93991,3.79200)--(10.97858,3.84000)--(11.01707,3.88800)--(11.05530,3.93600)--(11.09319,3.98400)--(11.13066,4.03200)--(11.16762,4.08000)--(11.20401,4.12800)--(11.23974,4.17600)--(11.27474,4.22400)--(11.30892,4.27200)--(11.34221,4.32000)--(11.37452,4.36800)--(11.40578,4.41600)--(11.43592,4.46400)--(11.46484,4.51200)--(11.49247,4.56000)--(11.51874,4.60800)--(11.54357,4.65600)--(11.56687,4.70400)--(11.58856,4.75200)--(11.60857,4.80000)--(11.62683,4.84800)--(11.64324,4.89600)--(11.65773,4.94400)--(11.67023,4.99200)--(11.68065,5.04000)--(11.68892,5.08800)--(11.69495,5.13600)--(11.69867,5.18400)--(11.70000,5.23200)--(11.70000,5.23405)--(11.69886,5.28000)--(11.69516,5.32800)--(11.68884,5.37600)--(11.67982,5.42400)--(11.66801,5.47200)--(11.65333,5.52000)--(11.63571,5.56800)--(11.61507,5.61600)--(11.59132,5.66400)--(11.56440,5.71200)--(11.53422,5.76000)--(11.50070,5.80800)--(11.46376,5.85600)--(11.42333,5.90400)--(11.37933,5.95200)--(11.33167,6.00000)--(11.28028,6.04800)--(11.22508,6.09600)--(11.16600,6.14400)--(11.10294,6.19200)--(11.03583,6.24000)--(10.96461,6.28800)--(10.88917,6.33600)--(10.80945,6.38400)--(10.77788,6.40232)--(10.72542,6.43200)--(10.63771,6.48000)--(10.54744,6.52800)--(10.45575,6.57600)--(10.43219,6.58829)--(10.36376,6.62400)--(10.27262,6.67200)--(10.18346,6.72000)--(10.09741,6.76800)--(10.01560,6.81600)--(9.93917,6.86400)--(9.86925,6.91200)--(9.80698,6.96000)--(9.75349,7.00800)--(9.70992,7.05600)--(9.67738,7.10400)--(9.65704,7.15200)--(9.65000,7.20000);
\fill[black] (10.88802,3.72780) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (10.88802,3.72780) {$245.33$};
\fill[black] (11.70000,5.23405) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (11.70000,5.23405) {$406.24$};
\fill[black] (9.65000,7.20000) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.65000,7.20000) {$0$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.8.** *Biểu đồ áp lực và nội lực của tường cừ. Từ trái sang phải: áp lực ròng $p'_{net}$ (kPa); lực cắt $Q$ (kN/m); mômen uốn $M$ (kNm/m). Các biểu đồ dùng chung trục chiều sâu $z$ (m); $Q=0$ tại vị trí mômen cực đại, $Q=M=0$ tại mũi cừ lý thuyết.*

#### Bước 6. Thiết kế tiết diện cừ thép

$$
\boxed{W_{yc}=\frac{1000|M_{\max}|}{[\sigma]}}
$$

$$
W_{yc}=\frac{1000\times406.239}{210}=\boxed{1934.47\,\mathrm{cm^3/m}}
$$

$$
\boxed{W_{\mathrm{chon}}\ge W_{yc}}
$$

Giả sử chọn tiết diện có $W_{\mathrm{chon}}=2050\,\mathrm{cm^3/m}$.

$$
\boxed{\sigma_{\mathrm{thuc}}=\frac{1000|M_{\max}|}{W_{\mathrm{chon}}}}
$$

$$
\sigma_{\mathrm{thuc}}=\frac{1000\times406.239}{2050}=\boxed{198.17\,\mathrm{MPa}<210\,\mathrm{MPa}}
$$

Thỏa điều kiện chịu uốn theo ứng suất cho phép.

**Nếu đề yêu cầu HSAT chịu uốn:**

$$
\boxed{\begin{aligned}
M_{tk}&=\frac{W_{\mathrm{chon}}[\sigma]}{1000}\\
FS_M&=\frac{M_{tk}}{|M_{\max}|}
\end{aligned}}
$$

$$
\begin{aligned}
M_{tk}&=2050\times210/1000=430.5\,\mathrm{kNm/m}\\
FS_M&=430.5/406.239=\boxed{1.060}
\end{aligned}
$$

**Nếu đề yêu cầu thêm $FS_{M,yc}=1.25$:**

$$
\boxed{W_{yc}=\frac{1000FS_{M,yc}|M_{\max}|}{[\sigma]}}
$$

$$
W_{yc}=\frac{1000\times1.25\times406.239}{210}=\boxed{2418.09\,\mathrm{cm^3/m}}
$$

Chọn tiết diện đáp ứng giá trị này. Tiết diện 2050 cm³/m không đạt mức dự trữ 1.25.

---

## II. Trường hợp 1.2 – Có phụ tải phân bố đều

$$q>0$$

### 1. Sơ đồ tính toán

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!9] (0,0)--(2.3,0)--(2.30000,7.80897)--(-1.75000,7.80897)--(-1.75,3)--(0,3)--cycle;
\draw[edge] (-1.75000,3.00000)--(0.00000,3.00000);
\draw[edge] (0.00000,0.00000)--(2.30000,0.00000);
\draw[black,line width=2.5pt] (0.00000,0.00000)--(0.00000,7.50897);
\foreach \x in {.15,.4,...,2.15}{\draw[thin] (\x,0)--({\x-.12},.15);}
\foreach \x in {-1.6,-1.35,...,-.1}{\draw[thin] (\x,3)--({\x-.12},3.15);}
\draw[black,dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.75000,1.00000)--(2.30000,1.00000);
\draw (2,1)--(1.87,.82)--(2.13,.82)--cycle;
\node[above,fill=white,inner sep=1pt] at (-0.90000,1.00000) {MNN};
\node[above] at (-0.90000,3.00000) {DDM};
\node[font=\small] at (1.18000,0.47000) {$\gamma,\varphi'$};
\node[] at (1.20000,1.70000) {$\gamma_{sat},\varphi'$};
\node[] at (1.20000,2.25000) {$c=0$};
\draw[edge] (0.16000,-0.55000)--(2.25000,-0.55000);
\draw[->] (0.16000,-0.55000)--(0.16000,-0.04000);
\draw[->] (0.45857,-0.55000)--(0.45857,-0.04000);
\draw[->] (0.75714,-0.55000)--(0.75714,-0.04000);
\draw[->] (1.05571,-0.55000)--(1.05571,-0.04000);
\draw[->] (1.35429,-0.55000)--(1.35429,-0.04000);
\draw[->] (1.65286,-0.55000)--(1.65286,-0.04000);
\draw[->] (1.95143,-0.55000)--(1.95143,-0.04000);
\draw[->] (2.25000,-0.55000)--(2.25000,-0.04000);
\node[above] at (1.20000,-0.55000) {$q$};
\draw[dim] (-2.05000,0.00000)--(-2.05000,3.00000) node[midway,left,fill=white,inner sep=1pt] {$H$};
\draw[dim] (-2.05000,3.00000)--(-2.05000,7.50897) node[midway,left,fill=white,inner sep=1pt] {$D_{lt}$};
\draw[dim] (2.60000,0.00000)--(2.60000,1.00000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (2.60000,1.00000)--(2.60000,3.00000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (2.60000,3.00000)--(2.60000,3.62500) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\draw[dim] (2.60000,3.62500)--(2.60000,7.50897) node[midway,right,fill=white,inner sep=1pt] {$L_4$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below] at (0.00000,7.50897) {$B$};
\begin{scope}
\clip (5.45000,0.00000)--(5.51400,0.00000)--(5.64200,1.00000)--(5.77000,3.00000)--(6.05857,7.50897)--(5.45000,7.50897)--cycle;
\foreach \h in {-2.3590,-2.1890,...,6.3586}{\draw[thin,black!75] (\h,0.0000)--({\h+7.5090},7.5090);}
\end{scope}
\draw[edge] (5.45000,0.00000)--(5.51400,0.00000)--(5.64200,1.00000)--(5.77000,3.00000)--(6.05857,7.50897)--(5.45000,7.50897)--cycle;
\begin{scope}
\clip (5.45000,3.00000)--(2.85283,7.50897)--(5.45000,7.50897)--cycle;
\foreach \h in {3.0900,3.2500,...,7.4790}{\draw[thin,black!75] (2.7528,\h)--(5.5500,\h);}
\end{scope}
\draw[edge] (5.45000,3.00000)--(2.85283,7.50897)--(5.45000,7.50897)--cycle;
\draw[black,line width=1.1pt] (5.45000,0.00000)--(5.45000,7.50897);
\node[font=\large] at (5.45000,-0.65000) {$p'_a,\ p'_p$};
\node[right,fill=white,inner sep=1pt] at (5.81000,2.10000) {$p'_a$};
\node[left,fill=white,inner sep=1pt] at (4.80000,7.00897) {$p'_p$};
\draw[guide] (2.85000,0.00000)--(12.30000,0.00000);
\draw[guide] (2.85000,1.00000)--(12.30000,1.00000);
\draw[guide] (2.85000,3.00000)--(12.30000,3.00000);
\draw[guide] (2.85000,3.62500)--(12.30000,3.62500);
\draw[guide] (2.85000,6.63904)--(12.30000,6.63904);
\draw[guide] (2.85000,7.50897)--(12.30000,7.50897);
\begin{scope}
\clip (9.15000,0.00000)--(9.18573,0.00000)--(9.25720,1.00000)--(9.32867,3.00000)--(9.15000,3.62500)--cycle;
\foreach \h in {5.2250,5.3950,...,9.6287}{\draw[thin,black!75] (\h,0.0000)--({\h+3.6250},3.6250);}
\end{scope}
\draw[edge] (9.15000,0.00000)--(9.18573,0.00000)--(9.25720,1.00000)--(9.32867,3.00000)--(9.15000,3.62500)--cycle;
\begin{scope}
\clip (9.15000,3.62500)--(8.28839,6.63904)--(9.15000,6.83846)--cycle;
\foreach \h in {3.7150,3.8750,...,6.8085}{\draw[thin,black!75] (8.1884,\h)--(9.2500,\h);}
\end{scope}
\draw[edge] (9.15000,3.62500)--(8.28839,6.63904)--(9.15000,6.83846)--cycle;
\begin{scope}
\clip (9.15000,6.83846)--(12.04696,7.50897)--(9.15000,7.50897)--cycle;
\foreach \h in {8.1795,8.3495,...,12.3470}{\draw[thin,black!75] (\h,6.8385)--({\h+0.6705},7.5090);}
\end{scope}
\draw[edge] (9.15000,6.83846)--(12.04696,7.50897)--(9.15000,7.50897)--cycle;
\draw[dashed] (8.28839,6.63904)--(8.03970,7.50897);
\draw[dashed] (8.03970,7.50897)--(9.15000,7.50897);
\draw[black,line width=1.1pt] (9.15000,0.00000)--(9.15000,7.50897);
\node[font=\large] at (9.15000,-0.65000) {$p'_{net}$};
\node[above left] at (9.15000,0.00000) {$A$};
\node[right,fill=white,inner sep=1pt] at (9.15000,3.62500) {$E$};
\node[left] at (8.28839,6.63904) {$F$};
\node[below] at (9.15000,7.50897) {$B$};
\node[right,fill=white,inner sep=1pt] at (9.18573,0.00000) {$\sigma'_0$};
\node[right,fill=white,inner sep=1pt] at (9.25720,1.00000) {$\sigma'_1$};
\node[right,fill=white,inner sep=1pt] at (9.32867,3.00000) {$\sigma'_2$};
\node[below] at (8.03970,7.50897) {$-\sigma'_3$};
\node[below] at (12.04696,7.50897) {$\sigma'_4$};
\draw[->,line width=1.5pt] (11.05000,1.97590)--(9.15000,1.97590);
\node[above] at (10.45000,1.97590) {$P$};
\draw[dim] (11.45000,1.97590)--(11.45000,3.62500) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\draw[dim] (12.25000,6.63904)--(12.25000,7.50897) node[midway,right,fill=white,inner sep=1pt] {$L_5$};
\node[fill=white,inner sep=1pt] at (9.43000,2.70000) {$+$};
\node[fill=white,inner sep=1pt] at (8.91000,5.13202) {$-$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.9.** *Sơ đồ tính toán tường cừ có phụ tải phân bố đều. Từ trái sang phải: sơ đồ hình học và kích thước; biểu đồ áp lực chủ động $p'_a$ và bị động $p'_p$ trước khi xét đảo chiều ở chân cừ; biểu đồ áp lực ròng $p'_{net}$ sau hiệu chỉnh. Điểm B là mũi cừ lý thuyết.*

**Bảng 1.6.** *Ký hiệu và ý nghĩa các đại lượng.*

| Ký hiệu | Ý nghĩa |
|---|---|
| $H=L_1+L_2$ | Chiều sâu hố đào |
| $L_1$ | Mặt đất – MNN |
| $L_2$ | MNN – ĐĐM |
| $L_3$ | ĐĐM – E (áp lực ròng bằng 0) |
| $L_4$ | E – mũi cừ B |
| $L_5$ | Vùng hiệu chỉnh, từ F đến cao độ B |
| $D_{lt}=L_3+L_4$ | Chiều sâu chôn cừ lý thuyết |
| $P$ | Hợp lực phần áp lực dương phía trên E |
| $\bar z$ | Cánh tay đòn từ P đến E |
| $z'$ | Khoảng cách E – S, tại S có $Q=0$ |
| $\sigma'_3,\sigma'_4$ | Trị tuyệt đối áp lực ngoại suy bị động và áp lực đảo chiều tại B |
| $\gamma,\gamma_{sat},\gamma_w,\gamma'$ | Dung trọng tự nhiên, bão hòa, nước, đẩy nổi (kN/m³) |
| $p,P,Q,M$ | Áp lực (kPa), hợp lực và lực cắt (kN/m), mômen (kNm/m) |

### 2. Trình tự tính toán

#### Bước 1. Tính ứng suất và áp lực ngang

$$
\boxed{\begin{aligned}
\gamma'&=\gamma_{sat}-\gamma_w\\
K_a&=\tan^2(45^\circ-\varphi'/2)\\
K_p&=\tan^2(45^\circ+\varphi'/2)
\end{aligned}}
$$

**Chú thích HSAT áp lực bị động:**

$$
\boxed{K_p^*=\frac{K_p}{HSAT}}
$$

- Không cho HSAT chiết giảm, hoặc HSAT = 1: dùng $K_p$ nguyên bản.
- Nếu HSAT khác 1 dùng để chiết giảm áp lực bị động: tính $K_p^*$, thay $K_p$ bằng $K_p^*$ trong các công thức tiếp theo của Dạng 01; không giảm $K_a$.
- Nếu đề chỉ ghi HSAT mà không nói rõ mục đích, ghi rõ giả thiết chiết giảm bị động khi chọn cách này. Không tự dùng cùng HSAT để nhân thêm $D$ hoặc mômen.

$$
\boxed{\begin{aligned}
\sigma'_0&=K_aq\\
\sigma'_1&=K_a(q+\gamma L_1)\\
\sigma'_2&=K_a(q+\gamma L_1+\gamma' L_2)
\end{aligned}}
$$

Dưới ĐĐM, trước vùng đảo chiều (tọa độ $x$ đo từ ĐĐM):

$$
\boxed{\begin{aligned}
p'_a(x)&=\sigma'_2+K_a\gamma' x\\
p'_p(x)&=K_p\gamma' x\\
p'_{net}(x)&=\sigma'_2+\gamma'x(K_a-K_p)
\end{aligned}}
$$

#### Bước 2. Tính $L_3$, hợp lực $P$ và cánh tay đòn $\bar z$

$$
\boxed{L_3=\frac{\sigma'_2}{\gamma'(K_p-K_a)}}
$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!6] (0.00000,0.00000)--(0.53333,0.00000)--(0.53333,1.40000)--(0.00000,1.40000)--cycle;
\draw[edge] (0.00000,0.00000)--(0.53333,0.00000)--(0.53333,1.40000)--(0.00000,1.40000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.26667,0.59000) {$P_1$};
\fill[black!16] (0.53333,0.00000)--(1.60000,1.40000)--(0.53333,1.40000)--cycle;
\draw[edge] (0.53333,0.00000)--(1.60000,1.40000)--(0.53333,1.40000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.88889,0.82333) {$P_2$};
\fill[black!6] (0.00000,1.40000)--(1.60000,1.40000)--(1.60000,4.20000)--(0.00000,4.20000)--cycle;
\draw[edge] (0.00000,1.40000)--(1.60000,1.40000)--(1.60000,4.20000)--(0.00000,4.20000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.80000,2.69000) {$P_3$};
\fill[black!16] (1.60000,1.40000)--(2.66667,4.20000)--(1.60000,4.20000)--cycle;
\draw[edge] (1.60000,1.40000)--(2.66667,4.20000)--(1.60000,4.20000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (1.95556,3.15667) {$P_4$};
\fill[black!6] (0.00000,4.20000)--(2.66667,4.20000)--(0.00000,5.07500)--cycle;
\draw[edge] (0.00000,4.20000)--(2.66667,4.20000)--(0.00000,5.07500)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.88889,4.38167) {$P_5$};
\draw[guide] (-1.50000,0.00000)--(9.40000,0.00000);
\draw[guide] (-1.50000,1.40000)--(9.40000,1.40000);
\draw[guide] (-1.50000,4.20000)--(9.40000,4.20000);
\draw[guide] (-1.50000,5.07500)--(9.40000,5.07500);
\draw[black,line width=1.2pt] (0.00000,0.00000)--(0.00000,5.07500);
\draw[black,line width=1.2pt] (4.00000,0.00000)--(4.00000,5.07500);
\draw[dim] (-0.90000,0.00000)--(-0.90000,1.40000) node[midway,left,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.90000,1.40000)--(-0.90000,4.20000) node[midway,left,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (-0.90000,4.20000)--(-0.90000,5.07500) node[midway,left,fill=white,inner sep=1pt] {$L_3$};
\node[right,fill=white,inner sep=1pt] at (0.53333,0.00000) {$\sigma'_0$};
\node[right,fill=white,inner sep=1pt] at (1.60000,1.40000) {$\sigma'_1$};
\node[right,fill=white,inner sep=1pt] at (2.66667,4.20000) {$\sigma'_2$};
\node[below] at (0.00000,5.07500) {$E$};
\node[below] at (4.00000,5.07500) {$E$};
\draw[->,line width=1.1pt] (5.25000,0.70000)--(4.00000,0.70000);
\node[above,font=\small] at (4.60000,0.70000) {$P_1$};
\draw[dim] (5.55000,0.70000)--(5.55000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\draw[->,line width=1.1pt] (5.25000,0.93333)--(4.00000,0.93333);
\node[above,font=\small] at (4.60000,0.93333) {$P_2$};
\draw[dim] (6.27000,0.93333)--(6.27000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\draw[->,line width=1.1pt] (5.25000,2.80000)--(4.00000,2.80000);
\node[above,font=\small] at (4.60000,2.80000) {$P_3$};
\draw[dim] (6.99000,2.80000)--(6.99000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\draw[->,line width=1.1pt] (5.25000,3.26667)--(4.00000,3.26667);
\node[above,font=\small] at (4.60000,3.26667) {$P_4$};
\draw[dim] (7.71000,3.26667)--(7.71000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$a_4$};
\draw[->,line width=1.1pt] (5.25000,4.49167)--(4.00000,4.49167);
\node[above,font=\small] at (4.60000,4.49167) {$P_5$};
\draw[dim] (8.43000,4.49167)--(8.43000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$a_5$};
\draw[black,line width=1.2pt] (10.10000,0.00000)--(10.10000,5.07500);
\draw[->,line width=1.6pt] (11.50000,2.76626)--(10.10000,2.76626);
\node[above] at (10.80000,2.76626) {$P$};
\draw[dim] (11.80000,2.76626)--(11.80000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\node[below] at (10.10000,5.07500) {$E$};
\node[] at (1.20000,-0.45000) {$p'_{net}$};
\node[] at (4.70000,-0.45000) {$P_i,\ a_i$};
\node[] at (10.80000,-0.45000) {$P,\ \bar z$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.10.** *Quy đổi biểu đồ áp lực thành hợp lực. Từ trái sang phải: phân chia diện tích áp lực dương thành 5 thành phần; các lực $P_i$ và cánh tay đòn $a_i$ đến E; hợp lực $P$ và cánh tay đòn $\bar z$.*

**Bảng 1.7.** *Hợp lực thành phần và cánh tay đòn.*

| Hình | Hợp lực $P_i$ | Cánh tay đòn $a_i$ |
|---|---|---|
| 1. Chữ nhật | $\sigma'_0 L_1$ | $\frac{L_1}{2}+L_2+L_3$ |
| 2. Tam giác | $\frac{(\sigma'_1-\sigma'_0)L_1}{2}$ | $\frac{L_1}{3}+L_2+L_3$ |
| 3. Chữ nhật | $\sigma'_1L_2$ | $\frac{L_2}{2}+L_3$ |
| 4. Tam giác | $\frac{(\sigma'_2-\sigma'_1)L_2}{2}$ | $\frac{L_2}{3}+L_3$ |
| 5. Tam giác | $\frac{\sigma'_2L_3}{2}$ | $\frac{2L_3}{3}$ |

$$
\boxed{\begin{aligned}
P&=\sum_{i=1}^{5}P_i\\
M_E&=\sum_{i=1}^{5}P_i a_i\\
\bar z&=M_E/P
\end{aligned}}
$$

#### Bước 3. Giải phương trình bậc bốn tìm $L_4$

$$
\boxed{\sigma'_5=(q+\gamma L_1+\gamma' L_2)K_p+\gamma'L_3(K_p-K_a)}
$$

Cộng $q$ vào ứng suất phủ phía đất giữ lại. Giả thiết phụ tải vẫn tác dụng khi huy động bị động ở phía đất giữ lại gần mũi cừ.

$$
\boxed{\begin{aligned}
A_1&=\frac{\sigma'_5}{\gamma'(K_p-K_a)}\\
A_2&=\frac{8P}{\gamma'(K_p-K_a)}\\
A_3&=\frac{6P[2\gamma'\bar z(K_p-K_a)+\sigma'_5]}{(\gamma')^2(K_p-K_a)^2}\\
A_4&=\frac{P(6\bar z\sigma'_5+4P)}{(\gamma')^2(K_p-K_a)^2}
\end{aligned}}
$$

$$
\boxed{L_4^4+A_1L_4^3-A_2L_4^2-A_3L_4-A_4=0}
$$

Chọn nghiệm thực dương phù hợp với sơ đồ áp lực. Không cần dẫn xuất phương trình cân bằng khi đề không yêu cầu.

#### Bước 4. Thiết kế chiều sâu chôn cừ và hoàn thiện biểu đồ áp lực

$$
\boxed{\begin{aligned}
D_{lt}&=L_3+L_4\\
D_{tk}&=FS_DD_{lt}\\
L_{\mathrm{cu}}&=H+D_{tk}
\end{aligned}}
$$

Hệ số gia tăng chiều sâu $FS_D$ lấy theo đề; thường dùng 1.2–1.4. Không phải HSAT chống lật.

$$
\boxed{\begin{aligned}
\sigma'_3&=\gamma'L_4(K_p-K_a)\\
\sigma'_4&=\sigma'_5+\sigma'_3\\
L_5&=\frac{\sigma'_3L_4-2P}{\sigma'_3+\sigma'_4}
\end{aligned}}
$$

$$
\boxed{0<L_5<L_4}
$$

#### Bước 5. Tính nội lực và mômen lớn nhất

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\begin{scope}
\clip (0.00000,0.00000)--(0.40000,0.00000)--(0.65000,1.00000)--(1.20000,3.00000)--(0.00000,3.50000)--cycle;
\foreach \h in {-3.8000,-3.6300,...,1.5000}{\draw[thin,black!75] (\h,0.0000)--({\h+3.5000},3.5000);}
\end{scope}
\draw[edge] (0.00000,0.00000)--(0.40000,0.00000)--(0.65000,1.00000)--(1.20000,3.00000)--(0.00000,3.50000)--cycle;
\begin{scope}
\clip (0.00000,3.50000)--(-1.70000,5.20000)--(0.00000,5.20000)--cycle;
\foreach \h in {3.5900,3.7500,...,5.1700}{\draw[thin,black!75] (-1.8000,\h)--(0.1000,\h);}
\end{scope}
\draw[edge] (0.00000,3.50000)--(-1.70000,5.20000)--(0.00000,5.20000)--cycle;
\draw[black,line width=1.4pt] (0.00000,0.00000)--(0.00000,5.20000);
\draw[->,line width=1.5pt] (2.30000,1.85108)--(0.00000,1.85108);
\node[above] at (1.60000,1.85108) {$P$};
\draw[->,line width=1.5pt] (-2.10000,4.63333)--(0.00000,4.63333);
\node[above] at (-1.50000,4.63333) {$P_x$};
\draw[guide] (-2.55000,1.85108)--(4.00000,1.85108);
\draw[guide] (-2.55000,3.50000)--(4.00000,3.50000);
\draw[guide] (-2.55000,4.63333)--(4.00000,4.63333);
\draw[guide] (-2.55000,5.20000)--(4.00000,5.20000);
\draw[dim] (2.55000,1.85108)--(2.55000,3.50000) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\draw[dim] (2.55000,3.50000)--(2.55000,5.20000) node[midway,right,fill=white,inner sep=1pt] {$z'$};
\draw[dim] (3.65000,1.85108)--(3.65000,5.20000) node[midway,right,fill=white,inner sep=1pt] {$\bar z+z'$};
\draw[dim] (-2.45000,4.63333)--(-2.45000,5.20000) node[midway,left,fill=white,inner sep=1pt] {$z'/3$};
\node[right,fill=white,inner sep=1pt] at (0.00000,3.50000) {$E$};
\node[below] at (0.00000,5.20000) {$S$};
\node[below] at (-1.70000,5.20000) {$\gamma'(K_p-K_a)z'$};
\node[below] at (0.65000,5.20000) {$Q=0$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.11.** *Sơ đồ xác định mômen cực đại tại mặt cắt S. Hợp lực $P$ của vùng áp lực dương và hợp lực $P_x$ của tam giác áp lực âm tác dụng trái chiều; các cánh tay đòn được đo đến S, tại đó $Q=0$.*

$$
\boxed{\begin{aligned}
z'&=\sqrt{\frac{2P}{\gamma'(K_p-K_a)}}\\
z_S&=H+L_3+z'
\end{aligned}}
$$

$$
\boxed{M_{\max}=P(\bar z+z')-\frac{\gamma'(K_p-K_a)(z')^3}{6}}
$$

$$
\boxed{M_{\max}=P\left(\bar z+\frac23z'\right)}
$$

Điều kiện sử dụng: $z'\le L_4-L_5$. Nếu không thỏa, dùng biểu đồ nội lực từng đoạn và xét các điểm $Q=0$.

**Biểu đồ nội lực (nếu đề yêu cầu):** $t$ là tọa độ cục bộ từ đầu đoạn, $m$ là độ dốc áp lực. Quy ước $dQ/dz=p$, $dM/dz=Q$.

$$
\boxed{\begin{aligned}
p(t)&=p_i+mt\\
Q(t)&=Q_i+p_it+\frac{mt^2}{2}\\
M(t)&=M_i+Q_it+\frac{p_it^2}{2}+\frac{mt^3}{6}
\end{aligned}}
$$

**Bảng 1.8.** *Thông số áp lực dùng để xác định nội lực từng đoạn.*

| Đoạn | $p_i$ | $m$ | Chiều dài |
|---|---|---|---|
| MĐ – MNN | $\sigma'_0$ | $K_a\gamma$ | $L_1$ |
| MNN – ĐĐM | $\sigma'_1$ | $K_a\gamma'$ | $L_2$ |
| ĐĐM – E | $\sigma'_2$ | $-\gamma'(K_p-K_a)$ | $L_3$ |
| E – F | $0$ | $-\gamma'(K_p-K_a)$ | $L_4-L_5$ |
| F – B | $-\gamma'(K_p-K_a)(L_4-L_5)$ | $\dfrac{\sigma'_3+\sigma'_4}{L_5}-\gamma'(K_p-K_a)$ | $L_5$ |

$$
\boxed{Q_A=M_A=0,\quad Q_B=M_B=0}
$$

Nội lực đầu đoạn lấy từ cuối đoạn trước. Biểu đồ cân bằng dùng $D_{lt}$, không tự kéo dài biểu đồ đến $D_{tk}$.

#### Bước 6. Thiết kế tiết diện

**a) Cừ thép Larssen**

$$
\boxed{\begin{aligned}
W_{yc}&=\frac{1000|M_{\max}|}{[\sigma]}\\
W_{\mathrm{chon}}&\ge W_{yc}\\
\sigma_{\mathrm{thuc}}&=\frac{1000|M_{\max}|}{W_{\mathrm{chon}}}\le[\sigma]
\end{aligned}}
$$

$W$ (cm³/m), $M$ (kNm/m), ứng suất (MPa). Tra catalogue theo mômen kháng uốn trên 1 m tường.

**b) ★ Thiết kế hoặc kiểm tra theo HSAT chịu uốn**

$$
\boxed{\begin{aligned}
M_{tk}&=\frac{W_{\mathrm{chon}}[\sigma]}{1000}\\
FS_M&=\frac{M_{tk}}{|M_{\max}|}\\
W_{yc}&=\frac{1000FS_{M,yc}|M_{\max}|}{[\sigma]}\\
FS_{M,\mathrm{thuc}}&\ge FS_{M,yc}
\end{aligned}}
$$

Chỉ dùng tỷ số này nếu đề định nghĩa $M_{tk}$ là khả năng chịu uốn và yêu cầu hệ số dự trữ bổ sung. Không nhầm với hệ số Rowe của tường có neo hoặc nhân lặp hệ số đã nằm trong ứng suất cho phép.

**c) ★ Tường BTCT (chịu uốn đơn)**

$$
\boxed{\begin{aligned}
h_0&=h-a\\
\alpha_m&=\frac{|M|}{R_bbh_0^2}\\
\xi&=1-\sqrt{1-2\alpha_m}\\
x&=\xi h_0\\
A_s&=\frac{\xi R_bbh_0}{R_s}\\
s_{\max}&=\frac{1000\pi\phi^2}{4A_s}
\end{aligned}}
$$

$$
\boxed{A_s\approx\frac{|M|}{0.9R_sh_0}}
$$

$M$ dùng Nmm trên dải rộng $b=1000$ mm; $1\,\mathrm{kNm}=10^6\,\mathrm{Nmm}$. $R_b,R_s$ tính bằng MPa. Kiểm tra $\alpha_m\le\alpha_R$, bố trí thép, chịu cắt và cấu tạo theo đề. Nếu đề cho mômen thiết kế riêng, dùng mômen đó.

### 3. Ví dụ 1.2 – Có phụ tải phân bố đều

Giữ dữ liệu của Ví dụ 1.1 và thêm phụ tải đều $q=16$ kPa.

**Bảng 1.9.** *Thông số đầu vào của bài toán.*

| Thông số | Giá trị |
|---|---:|
| $H$ | 6 m |
| $L_1,L_2$ | 2 m, 4 m |
| $\gamma,\gamma_{sat},\gamma_w$ | 16, 18, 10 kN/m³ |
| $\varphi',c$ | 30°, 0 kPa |
| $q$ | 16 kPa |
| $FS_D$ | 1.2 |
| $[\sigma]$ | 210 MPa |

Yêu cầu: tính áp lực, chiều sâu chôn cừ, mômen lớn nhất và thiết kế tiết diện. Không chiết giảm thêm $K_p$.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!9] (0,0)--(4.4,0)--(4.4,4.8)--(-2,4.8)--(-2,3)--(0,3)--cycle;
\draw[edge] (-2,3)--(0,3) (0,0)--(4.4,0);
\draw[black,line width=2.5pt] (0,0)--(0,4.5);
\draw[dashed] (-2,1)--(4.4,1);
\draw (4,1)--(3.86,.82)--(4.14,.82)--cycle;
\node[above] at (-1,1) {MNN};
\node[above] at (-1,3) {DDM};
\node at (2.2,.48) {$\gamma=16,\ \varphi'=30^\circ$};
\node at (2.2,1.7) {$\gamma_{sat}=18,\ \gamma_w=10$};
\node at (2.2,2.3) {$c=0,\ \varphi'=30^\circ$};
\draw[dim] (-2.3,0)--(-2.3,3) node[midway,left] {$6\,\mathrm{m}$};
\draw[dim] (-2.3,3)--(-2.3,4.5) node[midway,left] {$D=?$};
\draw[dim] (4.65,0)--(4.65,1) node[midway,right] {$2\,\mathrm{m}$};
\draw[dim] (4.65,1)--(4.65,3) node[midway,right] {$4\,\mathrm{m}$};
\draw (.15,-.55)--(4.2,-.55);\foreach \x in {.15,.45,...,4.2}{\draw[->] (\x,-.55)--(\x,-.04);}\node[above] at (2.2,-.55) {$q=16\,\mathrm{kPa}$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.12.** *Sơ đồ hình học và thông số của bài toán có phụ tải phân bố đều. Chiều sâu hố đào, vị trí mực nước ngầm và các chỉ tiêu cơ lý của đất; chiều sâu chôn cừ chưa xác định. Dung trọng tính bằng kN/m³.*

#### Bước 1. Tính ứng suất và áp lực ngang

$$
\boxed{\gamma'=\gamma_{sat}-\gamma_w}
$$

$$
\gamma'=18-10=\boxed{8\,\mathrm{kN/m^3}}
$$

$$
\boxed{\begin{aligned}
K_a&=\tan^2(45^\circ-\varphi'/2)\\
K_p&=\tan^2(45^\circ+\varphi'/2)
\end{aligned}}
$$

$$
\begin{aligned}
K_a&=\tan^2(45^\circ-15^\circ)=\boxed{1/3}\\
K_p&=\tan^2(45^\circ+15^\circ)=\boxed{3}
\end{aligned}
$$

$$
\boxed{\begin{aligned}
\sigma'_0&=K_aq\\
\sigma'_1&=K_a(q+\gamma L_1)\\
\sigma'_2&=K_a(q+\gamma L_1+\gamma' L_2)
\end{aligned}}
$$

$$
\begin{aligned}
\sigma'_0&=16/3=\boxed{5.333}\\
\sigma'_1&=(16+16\times2)/3=\boxed{16}\\
\sigma'_2&=(16+16\times2+8\times4)/3=\boxed{26.667}
\end{aligned}
$$

Áp lực tính bằng kPa.

$$
\boxed{\begin{aligned}
p'_a(x)&=\sigma'_2+K_a\gamma' x\\
p'_p(x)&=K_p\gamma' x\\
p'_{net}(x)&=p'_a-p'_p
\end{aligned}}
$$

$$
\begin{aligned}
p'_a(x)&=26.667+2.667x\\
p'_p(x)&=24x\\
p'_{net}(x)&=26.667-21.333x
\end{aligned}
$$

#### Bước 2. Tính $L_3$, $P$ và $\bar z$

$$
\boxed{L_3=\frac{\sigma'_2}{\gamma'(K_p-K_a)}}
$$

$$
L_3=\frac{26.667}{8(3-1/3)}=\boxed{1.25\,\mathrm m}
$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!6] (0.00000,0.00000)--(0.53333,0.00000)--(0.53333,1.40000)--(0.00000,1.40000)--cycle;
\draw[edge] (0.00000,0.00000)--(0.53333,0.00000)--(0.53333,1.40000)--(0.00000,1.40000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.26667,0.59000) {$P_1$};
\fill[black!16] (0.53333,0.00000)--(1.60000,1.40000)--(0.53333,1.40000)--cycle;
\draw[edge] (0.53333,0.00000)--(1.60000,1.40000)--(0.53333,1.40000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.88889,0.82333) {$P_2$};
\fill[black!6] (0.00000,1.40000)--(1.60000,1.40000)--(1.60000,4.20000)--(0.00000,4.20000)--cycle;
\draw[edge] (0.00000,1.40000)--(1.60000,1.40000)--(1.60000,4.20000)--(0.00000,4.20000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.80000,2.69000) {$P_3$};
\fill[black!16] (1.60000,1.40000)--(2.66667,4.20000)--(1.60000,4.20000)--cycle;
\draw[edge] (1.60000,1.40000)--(2.66667,4.20000)--(1.60000,4.20000)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (1.95556,3.15667) {$P_4$};
\fill[black!6] (0.00000,4.20000)--(2.66667,4.20000)--(0.00000,5.07500)--cycle;
\draw[edge] (0.00000,4.20000)--(2.66667,4.20000)--(0.00000,5.07500)--cycle;
\node[fill=white,inner sep=1pt,font=\small] at (0.88889,4.38167) {$P_5$};
\draw[guide] (-1.50000,0.00000)--(9.40000,0.00000);
\draw[guide] (-1.50000,1.40000)--(9.40000,1.40000);
\draw[guide] (-1.50000,4.20000)--(9.40000,4.20000);
\draw[guide] (-1.50000,5.07500)--(9.40000,5.07500);
\draw[black,line width=1.2pt] (0.00000,0.00000)--(0.00000,5.07500);
\draw[black,line width=1.2pt] (4.00000,0.00000)--(4.00000,5.07500);
\draw[dim] (-0.90000,0.00000)--(-0.90000,1.40000) node[midway,left,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.90000,1.40000)--(-0.90000,4.20000) node[midway,left,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (-0.90000,4.20000)--(-0.90000,5.07500) node[midway,left,fill=white,inner sep=1pt] {$L_3$};
\node[right,fill=white,inner sep=1pt] at (0.53333,0.00000) {$5.333$};
\node[right,fill=white,inner sep=1pt] at (1.60000,1.40000) {$16$};
\node[right,fill=white,inner sep=1pt] at (2.66667,4.20000) {$26.667$};
\node[below] at (0.00000,5.07500) {$E$};
\node[below] at (4.00000,5.07500) {$E$};
\draw[->,line width=1.1pt] (5.25000,0.70000)--(4.00000,0.70000);
\node[above,font=\small] at (4.60000,0.70000) {$P_1$};
\draw[dim] (5.55000,0.70000)--(5.55000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\draw[->,line width=1.1pt] (5.25000,0.93333)--(4.00000,0.93333);
\node[above,font=\small] at (4.60000,0.93333) {$P_2$};
\draw[dim] (6.27000,0.93333)--(6.27000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\draw[->,line width=1.1pt] (5.25000,2.80000)--(4.00000,2.80000);
\node[above,font=\small] at (4.60000,2.80000) {$P_3$};
\draw[dim] (6.99000,2.80000)--(6.99000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\draw[->,line width=1.1pt] (5.25000,3.26667)--(4.00000,3.26667);
\node[above,font=\small] at (4.60000,3.26667) {$P_4$};
\draw[dim] (7.71000,3.26667)--(7.71000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$a_4$};
\draw[->,line width=1.1pt] (5.25000,4.49167)--(4.00000,4.49167);
\node[above,font=\small] at (4.60000,4.49167) {$P_5$};
\draw[dim] (8.43000,4.49167)--(8.43000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$a_5$};
\draw[black,line width=1.2pt] (10.10000,0.00000)--(10.10000,5.07500);
\draw[->,line width=1.6pt] (11.50000,2.76626)--(10.10000,2.76626);
\node[above] at (10.80000,2.76626) {$P$};
\draw[dim] (11.80000,2.76626)--(11.80000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\node[below] at (10.10000,5.07500) {$E$};
\node[] at (1.20000,-0.45000) {$p'_{net}$};
\node[] at (4.70000,-0.45000) {$P_i,\ a_i$};
\node[] at (10.80000,-0.45000) {$P,\ \bar z$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.13.** *Phân chia biểu đồ áp lực trong ví dụ. Từ trái sang phải: biểu đồ áp lực (kPa) được chia thành 5 phần; vị trí các lực $P_i$ và cánh tay đòn $a_i$; hợp lực $P$ và vị trí đặt lực đối với E.*

$$
\boxed{\begin{aligned}
P_1&=\sigma'_0 L_1\\
P_2&=\frac{(\sigma'_1-\sigma'_0)L_1}{2}\\
P_3&=\sigma'_1L_2\\
P_4&=\frac{(\sigma'_2-\sigma'_1)L_2}{2}\\
P_5&=\frac{\sigma'_2L_3}{2}
\end{aligned}}
$$

$$
\begin{aligned}
P_1&=5.333\times2=10.667\\
P_2&=(16-5.333)\times2/2=10.667\\
P_3&=16\times4=64\\
P_4&=(26.667-16)\times4/2=21.333\\
P_5&=26.667\times1.25/2=16.667
\end{aligned}
$$

Đơn vị: kN/m.

$$
\boxed{\begin{aligned}
a_1&=\frac{L_1}{2}+L_2+L_3\\
a_2&=\frac{L_1}{3}+L_2+L_3\\
a_3&=\frac{L_2}{2}+L_3\\
a_4&=\frac{L_2}{3}+L_3\\
a_5&=\frac{2L_3}{3}
\end{aligned}}
$$

$$
\begin{aligned}
a_1&=2/2+4+1.25=6.25\\
a_2&=2/3+4+1.25=5.917\\
a_3&=4/2+1.25=3.25\\
a_4&=4/3+1.25=2.583\\
a_5&=2\times1.25/3=0.833
\end{aligned}
$$

Đơn vị: m.

**Bảng 1.10.** *Tính hợp lực và mômen của các thành phần.*

| Hình | $P_i$ (kN/m) | $a_i$ (m) | $P_i a_i$ (kNm/m) |
|---|---:|---:|---:|
| 1 | 10.667 | 6.25 | 66.667 |
| 2 | 10.667 | 5.917 | 63.111 |
| 3 | 64 | 3.25 | 208 |
| 4 | 21.333 | 2.583 | 55.111 |
| 5 | 16.667 | 0.833 | 13.889 |
| **Tổng** | **123.333** | | **406.778** |

$$
\boxed{\begin{aligned}
P&=\sum P_i\\
\bar z&=\frac{\sum P_i a_i}{P}
\end{aligned}}
$$

$$
P=10.667+10.667+64+21.333+16.667=\boxed{123.333\,\mathrm{kN/m}}
$$

$$
\bar z=\frac{406.778}{123.333}=\boxed{3.298198\,\mathrm m}
$$

#### Bước 3. Giải phương trình tìm $L_4$

$$
\boxed{\sigma'_5=(q+\gamma L_1+\gamma' L_2)K_p+\gamma'L_3(K_p-K_a)}
$$

$$
\sigma'_5=(16+16\times2+8\times4)\times3+8\times1.25(3-1/3)=\boxed{266.667\,\mathrm{kPa}}
$$

$$
\boxed{\begin{aligned}
A_1&=\frac{\sigma'_5}{\gamma'(K_p-K_a)}\\
A_2&=\frac{8P}{\gamma'(K_p-K_a)}\\
A_3&=\frac{6P[2\gamma'\bar z(K_p-K_a)+\sigma'_5]}{(\gamma')^2(K_p-K_a)^2}\\
A_4&=\frac{P(6\bar z\sigma'_5+4P)}{(\gamma')^2(K_p-K_a)^2}
\end{aligned}}
$$

$$
\begin{aligned}
A_1&=\frac{266.667}{8(3-1/3)}=\boxed{12.5}\\
A_2&=\frac{8\times123.333}{8(3-1/3)}=\boxed{46.25}
\end{aligned}
$$

$$
A_3=\frac{6(123.333)[2\times8\times3.298198(3-1/3)+266.667]}{8^2(3-1/3)^2}\approx\boxed{662.40625}
$$

$$
A_4=\frac{123.333[6(3.298198)(266.667)+4(123.333)]}{8^2(3-1/3)^2}\approx\boxed{1563.769531}
$$

$$
\boxed{L_4^4+A_1L_4^3-A_2L_4^2-A_3L_4-A_4=0}
$$

$$
L_4^4+12.5L_4^3-46.25L_4^2-662.40625L_4-1563.769531=0
$$

Giải phương trình, lấy nghiệm thực dương:

$$
\boxed{L_4=7.768\,\mathrm m}
$$

#### Bước 4. Thiết kế chiều sâu chôn cừ

$$
\boxed{\begin{aligned}
D_{lt}&=L_3+L_4\\
D_{tk}&=FS_DD_{lt}\\
L_{\mathrm{cu}}&=H+D_{tk}
\end{aligned}}
$$

$$
\begin{aligned}
D_{lt}&=1.25+7.768=\boxed{9.018\,\mathrm m}\\
D_{tk}&=1.2\times9.017936=\boxed{10.822\,\mathrm m}\\
L_{\mathrm{cu}}&=6+10.822=\boxed{16.822\,\mathrm m}
\end{aligned}
$$

$$
\boxed{\begin{aligned}
\sigma'_3&=\gamma'L_4(K_p-K_a)\\
\sigma'_4&=\sigma'_5+\sigma'_3\\
L_5&=\frac{\sigma'_3L_4-2P}{\sigma'_3+\sigma'_4}
\end{aligned}}
$$

$$
\begin{aligned}
\sigma'_3&=8(3-1/3)\times7.767936=\boxed{165.716\,\mathrm{kPa}}\\
\sigma'_4&=266.667+165.716=\boxed{432.383\,\mathrm{kPa}}
\end{aligned}
$$

$$
L_5=\frac{165.716\times7.767936-2\times123.333}{165.716+432.383}\approx\boxed{1.74\,\mathrm m}
$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!9] (0,0)--(2.3,0)--(2.30000,7.80897)--(-1.75000,7.80897)--(-1.75,3)--(0,3)--cycle;
\draw[edge] (-1.75000,3.00000)--(0.00000,3.00000);
\draw[edge] (0.00000,0.00000)--(2.30000,0.00000);
\draw[black,line width=2.5pt] (0.00000,0.00000)--(0.00000,7.50897);
\foreach \x in {.15,.4,...,2.15}{\draw[thin] (\x,0)--({\x-.12},.15);}
\foreach \x in {-1.6,-1.35,...,-.1}{\draw[thin] (\x,3)--({\x-.12},3.15);}
\draw[black,dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.75000,1.00000)--(2.30000,1.00000);
\draw (2,1)--(1.87,.82)--(2.13,.82)--cycle;
\node[above,fill=white,inner sep=1pt] at (-0.90000,1.00000) {MNN};
\node[above] at (-0.90000,3.00000) {DDM};
\node[font=\small] at (1.18000,0.47000) {$\gamma=16,\ \varphi'=30^\circ$};
\node[] at (1.20000,1.70000) {$\gamma_{sat}=18$};
\node[] at (1.20000,2.25000) {$c=0$};
\draw[edge] (0.16000,-0.55000)--(2.25000,-0.55000);
\draw[->] (0.16000,-0.55000)--(0.16000,-0.04000);
\draw[->] (0.45857,-0.55000)--(0.45857,-0.04000);
\draw[->] (0.75714,-0.55000)--(0.75714,-0.04000);
\draw[->] (1.05571,-0.55000)--(1.05571,-0.04000);
\draw[->] (1.35429,-0.55000)--(1.35429,-0.04000);
\draw[->] (1.65286,-0.55000)--(1.65286,-0.04000);
\draw[->] (1.95143,-0.55000)--(1.95143,-0.04000);
\draw[->] (2.25000,-0.55000)--(2.25000,-0.04000);
\node[above] at (1.20000,-0.55000) {$q=16$};
\draw[dim] (-2.05000,0.00000)--(-2.05000,3.00000) node[midway,left,fill=white,inner sep=1pt] {$6$};
\draw[dim] (-2.05000,3.00000)--(-2.05000,7.50897) node[midway,left,fill=white,inner sep=1pt] {$9.018$};
\draw[dim] (2.60000,0.00000)--(2.60000,1.00000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (2.60000,1.00000)--(2.60000,3.00000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (2.60000,3.00000)--(2.60000,3.62500) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\draw[dim] (2.60000,3.62500)--(2.60000,7.50897) node[midway,right,fill=white,inner sep=1pt] {$L_4$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below] at (0.00000,7.50897) {$B$};
\begin{scope}
\clip (5.45000,0.00000)--(5.51400,0.00000)--(5.64200,1.00000)--(5.77000,3.00000)--(6.05857,7.50897)--(5.45000,7.50897)--cycle;
\foreach \h in {-2.3590,-2.1890,...,6.3586}{\draw[thin,black!75] (\h,0.0000)--({\h+7.5090},7.5090);}
\end{scope}
\draw[edge] (5.45000,0.00000)--(5.51400,0.00000)--(5.64200,1.00000)--(5.77000,3.00000)--(6.05857,7.50897)--(5.45000,7.50897)--cycle;
\begin{scope}
\clip (5.45000,3.00000)--(2.85283,7.50897)--(5.45000,7.50897)--cycle;
\foreach \h in {3.0900,3.2500,...,7.4790}{\draw[thin,black!75] (2.7528,\h)--(5.5500,\h);}
\end{scope}
\draw[edge] (5.45000,3.00000)--(2.85283,7.50897)--(5.45000,7.50897)--cycle;
\draw[black,line width=1.1pt] (5.45000,0.00000)--(5.45000,7.50897);
\node[font=\large] at (5.45000,-0.65000) {$p'_a,\ p'_p$};
\node[right,fill=white,inner sep=1pt] at (5.81000,2.10000) {$p'_a$};
\node[left,fill=white,inner sep=1pt] at (4.80000,7.00897) {$p'_p$};
\draw[guide] (2.85000,0.00000)--(12.30000,0.00000);
\draw[guide] (2.85000,1.00000)--(12.30000,1.00000);
\draw[guide] (2.85000,3.00000)--(12.30000,3.00000);
\draw[guide] (2.85000,3.62500)--(12.30000,3.62500);
\draw[guide] (2.85000,6.63904)--(12.30000,6.63904);
\draw[guide] (2.85000,7.50897)--(12.30000,7.50897);
\begin{scope}
\clip (9.15000,0.00000)--(9.18573,0.00000)--(9.25720,1.00000)--(9.32867,3.00000)--(9.15000,3.62500)--cycle;
\foreach \h in {5.2250,5.3950,...,9.6287}{\draw[thin,black!75] (\h,0.0000)--({\h+3.6250},3.6250);}
\end{scope}
\draw[edge] (9.15000,0.00000)--(9.18573,0.00000)--(9.25720,1.00000)--(9.32867,3.00000)--(9.15000,3.62500)--cycle;
\begin{scope}
\clip (9.15000,3.62500)--(8.28839,6.63904)--(9.15000,6.83846)--cycle;
\foreach \h in {3.7150,3.8750,...,6.8085}{\draw[thin,black!75] (8.1884,\h)--(9.2500,\h);}
\end{scope}
\draw[edge] (9.15000,3.62500)--(8.28839,6.63904)--(9.15000,6.83846)--cycle;
\begin{scope}
\clip (9.15000,6.83846)--(12.04696,7.50897)--(9.15000,7.50897)--cycle;
\foreach \h in {8.1795,8.3495,...,12.3470}{\draw[thin,black!75] (\h,6.8385)--({\h+0.6705},7.5090);}
\end{scope}
\draw[edge] (9.15000,6.83846)--(12.04696,7.50897)--(9.15000,7.50897)--cycle;
\draw[dashed] (8.28839,6.63904)--(8.03970,7.50897);
\draw[dashed] (8.03970,7.50897)--(9.15000,7.50897);
\draw[black,line width=1.1pt] (9.15000,0.00000)--(9.15000,7.50897);
\node[font=\large] at (9.15000,-0.65000) {$p'_{net}$};
\node[above left] at (9.15000,0.00000) {$A$};
\node[right,fill=white,inner sep=1pt] at (9.15000,3.62500) {$E$};
\node[left] at (8.28839,6.63904) {$F$};
\node[below] at (9.15000,7.50897) {$B$};
\node[right,fill=white,inner sep=1pt] at (9.18573,0.00000) {$5.333$};
\node[right,fill=white,inner sep=1pt] at (9.25720,1.00000) {$16$};
\node[right,fill=white,inner sep=1pt] at (9.32867,3.00000) {$26.667$};
\node[below] at (8.03970,7.50897) {$-165.716$};
\node[below] at (12.04696,7.50897) {$432.383$};
\draw[->,line width=1.5pt] (11.05000,1.97590)--(9.15000,1.97590);
\node[above] at (10.45000,1.97590) {$P$};
\draw[dim] (11.45000,1.97590)--(11.45000,3.62500) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\draw[dim] (12.25000,6.63904)--(12.25000,7.50897) node[midway,right,fill=white,inner sep=1pt] {$L_5$};
\node[fill=white,inner sep=1pt] at (9.43000,2.70000) {$+$};
\node[fill=white,inner sep=1pt] at (8.91000,5.13202) {$-$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.14.** *Biểu đồ áp lực tại chiều sâu chôn cừ lý thuyết. Từ trái sang phải: sơ đồ hình học; áp lực chủ động và bị động; áp lực ròng đã xét vùng hiệu chỉnh tại mũi cừ. Kích thước tính bằng m, áp lực bằng kPa; không bao gồm phần gia tăng chiều sâu thiết kế.*

#### Bước 5. Tính mômen lớn nhất

$$
\boxed{\begin{aligned}
z'&=\sqrt{\frac{2P}{\gamma'(K_p-K_a)}}\\
z_S&=H+L_3+z'
\end{aligned}}
$$

$$
\begin{aligned}
z'&=\sqrt{\frac{2\times123.333}{8(3-1/3)}}=\boxed{3.4\,\mathrm m}\\
z_S&=6+1.25+3.4=\boxed{10.65\,\mathrm m}
\end{aligned}
$$

$$
3.4<L_4-L_5=6.028\,\mathrm m
$$

$$
\boxed{M_{\max}=P\left(\bar z+\frac23z'\right)}
$$

$$
M_{\max}=123.333\left(3.298198+\frac23\times3.400368\right)\approx\boxed{686.364\,\mathrm{kNm/m}}
$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\draw[guide] (-0.10000,0.00000)--(12.00000,0.00000);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,0.00000) {$0$};
\draw[guide] (-0.10000,0.95885)--(12.00000,0.95885);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,0.95885) {$2$};
\draw[guide] (-0.10000,2.87656)--(12.00000,2.87656);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,2.87656) {$6$};
\draw[guide] (-0.10000,3.47584)--(12.00000,3.47584);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,3.47584) {$7.25$};
\draw[guide] (-0.10000,5.10607)--(12.00000,5.10607);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,5.10607) {$10.65$};
\draw[guide] (-0.10000,6.55708)--(12.00000,6.55708);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,6.55708) {$13.677$};
\draw[guide] (-0.10000,7.20000)--(12.00000,7.20000);
\node[left,font=\scriptsize,fill=white,inner sep=1pt] at (-0.15000,7.20000) {$15.018$};
\node[left,font=\small] at (-0.15000,-0.45000) {$z$ (m)};
\draw[black,line width=1pt] (1.50000,0.00000)--(1.50000,7.20000);
\node[] at (1.50000,-0.50000) {$p'_{net}$ (kPa)};
\fill[black!9] (1.50000,0.00000)--(1.52467,0.00000)--(1.52714,0.04800)--(1.52961,0.09600)--(1.53208,0.14400)--(1.53455,0.19200)--(1.53702,0.24000)--(1.53949,0.28800)--(1.54196,0.33600)--(1.54443,0.38400)--(1.54690,0.43200)--(1.54937,0.48000)--(1.55184,0.52800)--(1.55431,0.57600)--(1.55678,0.62400)--(1.55925,0.67200)--(1.56172,0.72000)--(1.56419,0.76800)--(1.56666,0.81600)--(1.56913,0.86400)--(1.57160,0.91200)--(1.57401,0.95885)--(1.57404,0.96000)--(1.57527,1.00800)--(1.57651,1.05600)--(1.57774,1.10400)--(1.57898,1.15200)--(1.58021,1.20000)--(1.58145,1.24800)--(1.58268,1.29600)--(1.58392,1.34400)--(1.58515,1.39200)--(1.58639,1.44000)--(1.58762,1.48800)--(1.58886,1.53600)--(1.59009,1.58400)--(1.59133,1.63200)--(1.59256,1.68000)--(1.59380,1.72800)--(1.59503,1.77600)--(1.59627,1.82400)--(1.59750,1.87200)--(1.59874,1.92000)--(1.59997,1.96800)--(1.60121,2.01600)--(1.60244,2.06400)--(1.60368,2.11200)--(1.60491,2.16000)--(1.60615,2.20800)--(1.60738,2.25600)--(1.60862,2.30400)--(1.60985,2.35200)--(1.61109,2.40000)--(1.61232,2.44800)--(1.61356,2.49600)--(1.61479,2.54400)--(1.61603,2.59200)--(1.61726,2.64000)--(1.61850,2.68800)--(1.61973,2.73600)--(1.62097,2.78400)--(1.62220,2.83200)--(1.62335,2.87656)--(1.62264,2.88000)--(1.61276,2.92800)--(1.60288,2.97600)--(1.59300,3.02400)--(1.58312,3.07200)--(1.57324,3.12000)--(1.56336,3.16800)--(1.55348,3.21600)--(1.54360,3.26400)--(1.53372,3.31200)--(1.52384,3.36000)--(1.51396,3.40800)--(1.50408,3.45600)--(1.50000,3.47584)--(1.49420,3.50400)--(1.48433,3.55200)--(1.47445,3.60000)--(1.46457,3.64800)--(1.45469,3.69600)--(1.44481,3.74400)--(1.43493,3.79200)--(1.42505,3.84000)--(1.41517,3.88800)--(1.40529,3.93600)--(1.39541,3.98400)--(1.38553,4.03200)--(1.37565,4.08000)--(1.36577,4.12800)--(1.35589,4.17600)--(1.34601,4.22400)--(1.33613,4.27200)--(1.32625,4.32000)--(1.31637,4.36800)--(1.30649,4.41600)--(1.29661,4.46400)--(1.28673,4.51200)--(1.27685,4.56000)--(1.26697,4.60800)--(1.25709,4.65600)--(1.24721,4.70400)--(1.23734,4.75200)--(1.22746,4.80000)--(1.21758,4.84800)--(1.20770,4.89600)--(1.19782,4.94400)--(1.18794,4.99200)--(1.17806,5.04000)--(1.16818,5.08800)--(1.16446,5.10607)--(1.15830,5.13600)--(1.14842,5.18400)--(1.13854,5.23200)--(1.12866,5.28000)--(1.11878,5.32800)--(1.10890,5.37600)--(1.09902,5.42400)--(1.08914,5.47200)--(1.07926,5.52000)--(1.06938,5.56800)--(1.05950,5.61600)--(1.04962,5.66400)--(1.03974,5.71200)--(1.02986,5.76000)--(1.01998,5.80800)--(1.01010,5.85600)--(1.00022,5.90400)--(0.99035,5.95200)--(0.98047,6.00000)--(0.97059,6.04800)--(0.96071,6.09600)--(0.95083,6.14400)--(0.94095,6.19200)--(0.93107,6.24000)--(0.92119,6.28800)--(0.91131,6.33600)--(0.90516,6.36587)--(0.96157,6.38400)--(1.11089,6.43200)--(1.26021,6.48000)--(1.40953,6.52800)--(1.50000,6.55708)--(1.55885,6.57600)--(1.70817,6.62400)--(1.85749,6.67200)--(2.00680,6.72000)--(2.15612,6.76800)--(2.30544,6.81600)--(2.45476,6.86400)--(2.60408,6.91200)--(2.75340,6.96000)--(2.90272,7.00800)--(3.05204,7.05600)--(3.20136,7.10400)--(3.35068,7.15200)--(3.50000,7.20000)--(1.50000,7.20000)--cycle;
\draw[edge] (1.52467,0.00000)--(1.52714,0.04800)--(1.52961,0.09600)--(1.53208,0.14400)--(1.53455,0.19200)--(1.53702,0.24000)--(1.53949,0.28800)--(1.54196,0.33600)--(1.54443,0.38400)--(1.54690,0.43200)--(1.54937,0.48000)--(1.55184,0.52800)--(1.55431,0.57600)--(1.55678,0.62400)--(1.55925,0.67200)--(1.56172,0.72000)--(1.56419,0.76800)--(1.56666,0.81600)--(1.56913,0.86400)--(1.57160,0.91200)--(1.57401,0.95885)--(1.57404,0.96000)--(1.57527,1.00800)--(1.57651,1.05600)--(1.57774,1.10400)--(1.57898,1.15200)--(1.58021,1.20000)--(1.58145,1.24800)--(1.58268,1.29600)--(1.58392,1.34400)--(1.58515,1.39200)--(1.58639,1.44000)--(1.58762,1.48800)--(1.58886,1.53600)--(1.59009,1.58400)--(1.59133,1.63200)--(1.59256,1.68000)--(1.59380,1.72800)--(1.59503,1.77600)--(1.59627,1.82400)--(1.59750,1.87200)--(1.59874,1.92000)--(1.59997,1.96800)--(1.60121,2.01600)--(1.60244,2.06400)--(1.60368,2.11200)--(1.60491,2.16000)--(1.60615,2.20800)--(1.60738,2.25600)--(1.60862,2.30400)--(1.60985,2.35200)--(1.61109,2.40000)--(1.61232,2.44800)--(1.61356,2.49600)--(1.61479,2.54400)--(1.61603,2.59200)--(1.61726,2.64000)--(1.61850,2.68800)--(1.61973,2.73600)--(1.62097,2.78400)--(1.62220,2.83200)--(1.62335,2.87656)--(1.62264,2.88000)--(1.61276,2.92800)--(1.60288,2.97600)--(1.59300,3.02400)--(1.58312,3.07200)--(1.57324,3.12000)--(1.56336,3.16800)--(1.55348,3.21600)--(1.54360,3.26400)--(1.53372,3.31200)--(1.52384,3.36000)--(1.51396,3.40800)--(1.50408,3.45600)--(1.50000,3.47584)--(1.49420,3.50400)--(1.48433,3.55200)--(1.47445,3.60000)--(1.46457,3.64800)--(1.45469,3.69600)--(1.44481,3.74400)--(1.43493,3.79200)--(1.42505,3.84000)--(1.41517,3.88800)--(1.40529,3.93600)--(1.39541,3.98400)--(1.38553,4.03200)--(1.37565,4.08000)--(1.36577,4.12800)--(1.35589,4.17600)--(1.34601,4.22400)--(1.33613,4.27200)--(1.32625,4.32000)--(1.31637,4.36800)--(1.30649,4.41600)--(1.29661,4.46400)--(1.28673,4.51200)--(1.27685,4.56000)--(1.26697,4.60800)--(1.25709,4.65600)--(1.24721,4.70400)--(1.23734,4.75200)--(1.22746,4.80000)--(1.21758,4.84800)--(1.20770,4.89600)--(1.19782,4.94400)--(1.18794,4.99200)--(1.17806,5.04000)--(1.16818,5.08800)--(1.16446,5.10607)--(1.15830,5.13600)--(1.14842,5.18400)--(1.13854,5.23200)--(1.12866,5.28000)--(1.11878,5.32800)--(1.10890,5.37600)--(1.09902,5.42400)--(1.08914,5.47200)--(1.07926,5.52000)--(1.06938,5.56800)--(1.05950,5.61600)--(1.04962,5.66400)--(1.03974,5.71200)--(1.02986,5.76000)--(1.01998,5.80800)--(1.01010,5.85600)--(1.00022,5.90400)--(0.99035,5.95200)--(0.98047,6.00000)--(0.97059,6.04800)--(0.96071,6.09600)--(0.95083,6.14400)--(0.94095,6.19200)--(0.93107,6.24000)--(0.92119,6.28800)--(0.91131,6.33600)--(0.90516,6.36587)--(0.96157,6.38400)--(1.11089,6.43200)--(1.26021,6.48000)--(1.40953,6.52800)--(1.50000,6.55708)--(1.55885,6.57600)--(1.70817,6.62400)--(1.85749,6.67200)--(2.00680,6.72000)--(2.15612,6.76800)--(2.30544,6.81600)--(2.45476,6.86400)--(2.60408,6.91200)--(2.75340,6.96000)--(2.90272,7.00800)--(3.05204,7.05600)--(3.20136,7.10400)--(3.35068,7.15200)--(3.50000,7.20000);
\fill[black] (1.52467,0.00000) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (1.52467,0.00000) {$5.33$};
\fill[black] (1.57401,0.95885) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (1.57401,0.95885) {$16$};
\fill[black] (1.62335,2.87656) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (1.62335,2.87656) {$26.67$};
\fill[black] (0.90516,6.36587) circle[radius=1.3pt];
\node[left,fill=white,inner sep=1pt,font=\scriptsize] at (0.90516,6.36587) {$-128.6$};
\fill[black] (3.50000,7.20000) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (3.50000,7.20000) {$432.38$};
\draw[dashed] (1.50000,3.47584)--(0.73348,7.20000);
\draw[black,line width=1pt] (5.90000,0.00000)--(5.90000,7.20000);
\node[] at (5.90000,-0.50000) {$Q$ (kN/m)};
\fill[black!9] (5.90000,0.00000)--(5.90000,0.00000)--(5.90300,0.04800)--(5.90628,0.09600)--(5.90985,0.14400)--(5.91371,0.19200)--(5.91785,0.24000)--(5.92227,0.28800)--(5.92699,0.33600)--(5.93198,0.38400)--(5.93727,0.43200)--(5.94284,0.48000)--(5.94870,0.52800)--(5.95484,0.57600)--(5.96126,0.62400)--(5.96798,0.67200)--(5.97498,0.72000)--(5.98226,0.76800)--(5.98983,0.81600)--(5.99769,0.86400)--(6.00583,0.91200)--(6.01406,0.95885)--(6.01426,0.96000)--(6.02290,1.00800)--(6.03168,1.05600)--(6.04061,1.10400)--(6.04968,1.15200)--(6.05889,1.20000)--(6.06824,1.24800)--(6.07774,1.29600)--(6.08738,1.34400)--(6.09716,1.39200)--(6.10709,1.44000)--(6.11715,1.48800)--(6.12737,1.53600)--(6.13772,1.58400)--(6.14822,1.63200)--(6.15886,1.68000)--(6.16964,1.72800)--(6.18057,1.77600)--(6.19163,1.82400)--(6.20285,1.87200)--(6.21420,1.92000)--(6.22570,1.96800)--(6.23734,2.01600)--(6.24912,2.06400)--(6.26105,2.11200)--(6.27312,2.16000)--(6.28533,2.20800)--(6.29768,2.25600)--(6.31018,2.30400)--(6.32282,2.35200)--(6.33561,2.40000)--(6.34853,2.44800)--(6.36160,2.49600)--(6.37482,2.54400)--(6.38817,2.59200)--(6.40167,2.64000)--(6.41531,2.68800)--(6.42910,2.73600)--(6.44302,2.78400)--(6.45709,2.83200)--(6.47028,2.87656)--(6.47130,2.88000)--(6.48492,2.92800)--(6.49740,2.97600)--(6.50873,3.02400)--(6.51892,3.07200)--(6.52797,3.12000)--(6.53588,3.16800)--(6.54264,3.21600)--(6.54825,3.26400)--(6.55273,3.31200)--(6.55606,3.36000)--(6.55825,3.40800)--(6.55929,3.45600)--(6.55939,3.47584)--(6.55919,3.50400)--(6.55795,3.55200)--(6.55556,3.60000)--(6.55204,3.64800)--(6.54736,3.69600)--(6.54155,3.74400)--(6.53459,3.79200)--(6.52649,3.84000)--(6.51724,3.88800)--(6.50685,3.93600)--(6.49532,3.98400)--(6.48265,4.03200)--(6.46883,4.08000)--(6.45387,4.12800)--(6.43776,4.17600)--(6.42051,4.22400)--(6.40212,4.27200)--(6.38259,4.32000)--(6.36191,4.36800)--(6.34009,4.41600)--(6.31712,4.46400)--(6.29301,4.51200)--(6.26776,4.56000)--(6.24137,4.60800)--(6.21383,4.65600)--(6.18515,4.70400)--(6.15532,4.75200)--(6.12435,4.80000)--(6.09224,4.84800)--(6.05899,4.89600)--(6.02459,4.94400)--(5.98905,4.99200)--(5.95237,5.04000)--(5.91454,5.08800)--(5.90000,5.10607)--(5.87557,5.13600)--(5.83545,5.18400)--(5.79419,5.23200)--(5.75179,5.28000)--(5.70825,5.32800)--(5.66356,5.37600)--(5.61773,5.42400)--(5.57076,5.47200)--(5.52264,5.52000)--(5.47338,5.56800)--(5.42298,5.61600)--(5.37143,5.66400)--(5.31874,5.71200)--(5.26490,5.76000)--(5.20993,5.80800)--(5.15381,5.85600)--(5.09654,5.90400)--(5.03814,5.95200)--(4.97859,6.00000)--(4.91789,6.04800)--(4.85606,6.09600)--(4.79308,6.14400)--(4.72895,6.19200)--(4.66369,6.24000)--(4.59728,6.28800)--(4.52972,6.33600)--(4.48711,6.36587)--(4.46234,6.38400)--(4.40867,6.43200)--(4.37228,6.48000)--(4.35317,6.52800)--(4.35000,6.55708)--(4.35134,6.57600)--(4.36679,6.62400)--(4.39952,6.67200)--(4.44953,6.72000)--(4.51682,6.76800)--(4.60139,6.81600)--(4.70323,6.86400)--(4.82236,6.91200)--(4.95877,6.96000)--(5.11246,7.00800)--(5.28342,7.05600)--(5.47167,7.10400)--(5.67719,7.15200)--(5.90000,7.20000)--(5.90000,7.20000)--cycle;
\draw[edge] (5.90000,0.00000)--(5.90300,0.04800)--(5.90628,0.09600)--(5.90985,0.14400)--(5.91371,0.19200)--(5.91785,0.24000)--(5.92227,0.28800)--(5.92699,0.33600)--(5.93198,0.38400)--(5.93727,0.43200)--(5.94284,0.48000)--(5.94870,0.52800)--(5.95484,0.57600)--(5.96126,0.62400)--(5.96798,0.67200)--(5.97498,0.72000)--(5.98226,0.76800)--(5.98983,0.81600)--(5.99769,0.86400)--(6.00583,0.91200)--(6.01406,0.95885)--(6.01426,0.96000)--(6.02290,1.00800)--(6.03168,1.05600)--(6.04061,1.10400)--(6.04968,1.15200)--(6.05889,1.20000)--(6.06824,1.24800)--(6.07774,1.29600)--(6.08738,1.34400)--(6.09716,1.39200)--(6.10709,1.44000)--(6.11715,1.48800)--(6.12737,1.53600)--(6.13772,1.58400)--(6.14822,1.63200)--(6.15886,1.68000)--(6.16964,1.72800)--(6.18057,1.77600)--(6.19163,1.82400)--(6.20285,1.87200)--(6.21420,1.92000)--(6.22570,1.96800)--(6.23734,2.01600)--(6.24912,2.06400)--(6.26105,2.11200)--(6.27312,2.16000)--(6.28533,2.20800)--(6.29768,2.25600)--(6.31018,2.30400)--(6.32282,2.35200)--(6.33561,2.40000)--(6.34853,2.44800)--(6.36160,2.49600)--(6.37482,2.54400)--(6.38817,2.59200)--(6.40167,2.64000)--(6.41531,2.68800)--(6.42910,2.73600)--(6.44302,2.78400)--(6.45709,2.83200)--(6.47028,2.87656)--(6.47130,2.88000)--(6.48492,2.92800)--(6.49740,2.97600)--(6.50873,3.02400)--(6.51892,3.07200)--(6.52797,3.12000)--(6.53588,3.16800)--(6.54264,3.21600)--(6.54825,3.26400)--(6.55273,3.31200)--(6.55606,3.36000)--(6.55825,3.40800)--(6.55929,3.45600)--(6.55939,3.47584)--(6.55919,3.50400)--(6.55795,3.55200)--(6.55556,3.60000)--(6.55204,3.64800)--(6.54736,3.69600)--(6.54155,3.74400)--(6.53459,3.79200)--(6.52649,3.84000)--(6.51724,3.88800)--(6.50685,3.93600)--(6.49532,3.98400)--(6.48265,4.03200)--(6.46883,4.08000)--(6.45387,4.12800)--(6.43776,4.17600)--(6.42051,4.22400)--(6.40212,4.27200)--(6.38259,4.32000)--(6.36191,4.36800)--(6.34009,4.41600)--(6.31712,4.46400)--(6.29301,4.51200)--(6.26776,4.56000)--(6.24137,4.60800)--(6.21383,4.65600)--(6.18515,4.70400)--(6.15532,4.75200)--(6.12435,4.80000)--(6.09224,4.84800)--(6.05899,4.89600)--(6.02459,4.94400)--(5.98905,4.99200)--(5.95237,5.04000)--(5.91454,5.08800)--(5.90000,5.10607)--(5.87557,5.13600)--(5.83545,5.18400)--(5.79419,5.23200)--(5.75179,5.28000)--(5.70825,5.32800)--(5.66356,5.37600)--(5.61773,5.42400)--(5.57076,5.47200)--(5.52264,5.52000)--(5.47338,5.56800)--(5.42298,5.61600)--(5.37143,5.66400)--(5.31874,5.71200)--(5.26490,5.76000)--(5.20993,5.80800)--(5.15381,5.85600)--(5.09654,5.90400)--(5.03814,5.95200)--(4.97859,6.00000)--(4.91789,6.04800)--(4.85606,6.09600)--(4.79308,6.14400)--(4.72895,6.19200)--(4.66369,6.24000)--(4.59728,6.28800)--(4.52972,6.33600)--(4.48711,6.36587)--(4.46234,6.38400)--(4.40867,6.43200)--(4.37228,6.48000)--(4.35317,6.52800)--(4.35000,6.55708)--(4.35134,6.57600)--(4.36679,6.62400)--(4.39952,6.67200)--(4.44953,6.72000)--(4.51682,6.76800)--(4.60139,6.81600)--(4.70323,6.86400)--(4.82236,6.91200)--(4.95877,6.96000)--(5.11246,7.00800)--(5.28342,7.05600)--(5.47167,7.10400)--(5.67719,7.15200)--(5.90000,7.20000);
\fill[black] (6.55939,3.47584) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (6.55939,3.47584) {$123.33$};
\fill[black] (5.90000,5.10607) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (5.90000,5.10607) {$0$};
\fill[black] (4.35000,6.55708) circle[radius=1.3pt];
\node[left,fill=white,inner sep=1pt,font=\scriptsize] at (4.35000,6.55708) {$-289.91$};
\fill[black] (5.90000,7.20000) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (5.90000,7.20000) {$0$};
\draw[black,line width=1pt] (9.65000,0.00000)--(9.65000,7.20000);
\node[] at (9.65000,-0.50000) {$M$ (kNm/m)};
\fill[black!9] (9.65000,0.00000)--(9.65000,0.00000)--(9.65008,0.04800)--(9.65034,0.09600)--(9.65079,0.14400)--(9.65145,0.19200)--(9.65233,0.24000)--(9.65345,0.28800)--(9.65483,0.33600)--(9.65647,0.38400)--(9.65841,0.43200)--(9.66065,0.48000)--(9.66321,0.52800)--(9.66610,0.57600)--(9.66935,0.62400)--(9.67296,0.67200)--(9.67696,0.72000)--(9.68135,0.76800)--(9.68616,0.81600)--(9.69141,0.86400)--(9.69710,0.91200)--(9.70310,0.95885)--(9.70325,0.96000)--(9.70988,1.00800)--(9.71700,1.05600)--(9.72462,1.10400)--(9.73273,1.15200)--(9.74136,1.20000)--(9.75051,1.24800)--(9.76018,1.29600)--(9.77039,1.34400)--(9.78115,1.39200)--(9.79245,1.44000)--(9.80431,1.48800)--(9.81675,1.53600)--(9.82975,1.58400)--(9.84334,1.63200)--(9.85752,1.68000)--(9.87230,1.72800)--(9.88769,1.77600)--(9.90369,1.82400)--(9.92031,1.87200)--(9.93757,1.92000)--(9.95546,1.96800)--(9.97400,2.01600)--(9.99320,2.06400)--(10.01306,2.11200)--(10.03359,2.16000)--(10.05480,2.20800)--(10.07670,2.25600)--(10.09929,2.30400)--(10.12259,2.35200)--(10.14659,2.40000)--(10.17132,2.44800)--(10.19677,2.49600)--(10.22296,2.54400)--(10.24989,2.59200)--(10.27757,2.64000)--(10.30601,2.68800)--(10.33521,2.73600)--(10.36520,2.78400)--(10.39596,2.83200)--(10.42523,2.87656)--(10.42752,2.88000)--(10.45986,2.92800)--(10.49293,2.97600)--(10.52666,3.02400)--(10.56100,3.07200)--(10.59588,3.12000)--(10.63123,3.16800)--(10.66699,3.21600)--(10.70309,3.26400)--(10.73948,3.31200)--(10.77609,3.36000)--(10.81285,3.40800)--(10.84970,3.45600)--(10.86495,3.47584)--(10.88658,3.50400)--(10.92342,3.55200)--(10.96016,3.60000)--(10.99673,3.64800)--(11.03307,3.69600)--(11.06912,3.74400)--(11.10482,3.79200)--(11.14009,3.84000)--(11.17488,3.88800)--(11.20912,3.93600)--(11.24274,3.98400)--(11.27569,4.03200)--(11.30790,4.08000)--(11.33930,4.12800)--(11.36983,4.17600)--(11.39943,4.22400)--(11.42804,4.27200)--(11.45558,4.32000)--(11.48200,4.36800)--(11.50723,4.41600)--(11.53121,4.46400)--(11.55387,4.51200)--(11.57515,4.56000)--(11.59499,4.60800)--(11.61331,4.65600)--(11.63007,4.70400)--(11.64519,4.75200)--(11.65861,4.80000)--(11.67027,4.84800)--(11.68009,4.89600)--(11.68803,4.94400)--(11.69401,4.99200)--(11.69797,5.04000)--(11.69985,5.08800)--(11.70000,5.10607)--(11.69958,5.13600)--(11.69709,5.18400)--(11.69233,5.23200)--(11.68524,5.28000)--(11.67573,5.32800)--(11.66376,5.37600)--(11.64926,5.42400)--(11.63217,5.47200)--(11.61241,5.52000)--(11.58993,5.56800)--(11.56467,5.61600)--(11.53655,5.66400)--(11.50552,5.71200)--(11.47151,5.76000)--(11.43445,5.80800)--(11.39429,5.85600)--(11.35096,5.90400)--(11.30439,5.95200)--(11.25453,6.00000)--(11.20130,6.04800)--(11.14464,6.09600)--(11.08450,6.14400)--(11.02080,6.19200)--(10.95348,6.24000)--(10.88248,6.28800)--(10.80773,6.33600)--(10.75930,6.36587)--(10.72918,6.38400)--(10.64719,6.43200)--(10.56268,6.48000)--(10.47662,6.52800)--(10.42413,6.55708)--(10.38997,6.57600)--(10.30370,6.62400)--(10.21878,6.67200)--(10.13618,6.72000)--(10.05685,6.76800)--(9.98177,6.81600)--(9.91190,6.86400)--(9.84822,6.91200)--(9.79168,6.96000)--(9.74325,7.00800)--(9.70390,7.05600)--(9.67460,7.10400)--(9.65631,7.15200)--(9.65000,7.20000)--(9.65000,7.20000)--cycle;
\draw[edge] (9.65000,0.00000)--(9.65008,0.04800)--(9.65034,0.09600)--(9.65079,0.14400)--(9.65145,0.19200)--(9.65233,0.24000)--(9.65345,0.28800)--(9.65483,0.33600)--(9.65647,0.38400)--(9.65841,0.43200)--(9.66065,0.48000)--(9.66321,0.52800)--(9.66610,0.57600)--(9.66935,0.62400)--(9.67296,0.67200)--(9.67696,0.72000)--(9.68135,0.76800)--(9.68616,0.81600)--(9.69141,0.86400)--(9.69710,0.91200)--(9.70310,0.95885)--(9.70325,0.96000)--(9.70988,1.00800)--(9.71700,1.05600)--(9.72462,1.10400)--(9.73273,1.15200)--(9.74136,1.20000)--(9.75051,1.24800)--(9.76018,1.29600)--(9.77039,1.34400)--(9.78115,1.39200)--(9.79245,1.44000)--(9.80431,1.48800)--(9.81675,1.53600)--(9.82975,1.58400)--(9.84334,1.63200)--(9.85752,1.68000)--(9.87230,1.72800)--(9.88769,1.77600)--(9.90369,1.82400)--(9.92031,1.87200)--(9.93757,1.92000)--(9.95546,1.96800)--(9.97400,2.01600)--(9.99320,2.06400)--(10.01306,2.11200)--(10.03359,2.16000)--(10.05480,2.20800)--(10.07670,2.25600)--(10.09929,2.30400)--(10.12259,2.35200)--(10.14659,2.40000)--(10.17132,2.44800)--(10.19677,2.49600)--(10.22296,2.54400)--(10.24989,2.59200)--(10.27757,2.64000)--(10.30601,2.68800)--(10.33521,2.73600)--(10.36520,2.78400)--(10.39596,2.83200)--(10.42523,2.87656)--(10.42752,2.88000)--(10.45986,2.92800)--(10.49293,2.97600)--(10.52666,3.02400)--(10.56100,3.07200)--(10.59588,3.12000)--(10.63123,3.16800)--(10.66699,3.21600)--(10.70309,3.26400)--(10.73948,3.31200)--(10.77609,3.36000)--(10.81285,3.40800)--(10.84970,3.45600)--(10.86495,3.47584)--(10.88658,3.50400)--(10.92342,3.55200)--(10.96016,3.60000)--(10.99673,3.64800)--(11.03307,3.69600)--(11.06912,3.74400)--(11.10482,3.79200)--(11.14009,3.84000)--(11.17488,3.88800)--(11.20912,3.93600)--(11.24274,3.98400)--(11.27569,4.03200)--(11.30790,4.08000)--(11.33930,4.12800)--(11.36983,4.17600)--(11.39943,4.22400)--(11.42804,4.27200)--(11.45558,4.32000)--(11.48200,4.36800)--(11.50723,4.41600)--(11.53121,4.46400)--(11.55387,4.51200)--(11.57515,4.56000)--(11.59499,4.60800)--(11.61331,4.65600)--(11.63007,4.70400)--(11.64519,4.75200)--(11.65861,4.80000)--(11.67027,4.84800)--(11.68009,4.89600)--(11.68803,4.94400)--(11.69401,4.99200)--(11.69797,5.04000)--(11.69985,5.08800)--(11.70000,5.10607)--(11.69958,5.13600)--(11.69709,5.18400)--(11.69233,5.23200)--(11.68524,5.28000)--(11.67573,5.32800)--(11.66376,5.37600)--(11.64926,5.42400)--(11.63217,5.47200)--(11.61241,5.52000)--(11.58993,5.56800)--(11.56467,5.61600)--(11.53655,5.66400)--(11.50552,5.71200)--(11.47151,5.76000)--(11.43445,5.80800)--(11.39429,5.85600)--(11.35096,5.90400)--(11.30439,5.95200)--(11.25453,6.00000)--(11.20130,6.04800)--(11.14464,6.09600)--(11.08450,6.14400)--(11.02080,6.19200)--(10.95348,6.24000)--(10.88248,6.28800)--(10.80773,6.33600)--(10.75930,6.36587)--(10.72918,6.38400)--(10.64719,6.43200)--(10.56268,6.48000)--(10.47662,6.52800)--(10.42413,6.55708)--(10.38997,6.57600)--(10.30370,6.62400)--(10.21878,6.67200)--(10.13618,6.72000)--(10.05685,6.76800)--(9.98177,6.81600)--(9.91190,6.86400)--(9.84822,6.91200)--(9.79168,6.96000)--(9.74325,7.00800)--(9.70390,7.05600)--(9.67460,7.10400)--(9.65631,7.15200)--(9.65000,7.20000);
\fill[black] (10.86495,3.47584) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (10.86495,3.47584) {$406.78$};
\fill[black] (11.70000,5.10607) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (11.70000,5.10607) {$686.36$};
\fill[black] (9.65000,7.20000) circle[radius=1.3pt];
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.65000,7.20000) {$0$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.15.** *Biểu đồ áp lực và nội lực của tường cừ. Từ trái sang phải: áp lực ròng $p'_{net}$ (kPa); lực cắt $Q$ (kN/m); mômen uốn $M$ (kNm/m). Các biểu đồ dùng chung trục chiều sâu $z$ (m); $Q=0$ tại vị trí mômen cực đại, $Q=M=0$ tại mũi cừ lý thuyết.*

#### Bước 6. Thiết kế tiết diện cừ thép

$$
\boxed{W_{yc}=\frac{1000|M_{\max}|}{[\sigma]}}
$$

$$
W_{yc}=\frac{1000\times686.364}{210}=\boxed{3268.4\,\mathrm{cm^3/m}}
$$

Tra bảng chọn $W_{\mathrm{chon}}\ge W_{yc}$. Không giả định mã tiết diện khi chưa có catalogue.

**Nếu đề yêu cầu thêm $FS_{M,yc}=1.25$:**

$$
\boxed{W_{yc}=\frac{1000FS_{M,yc}|M_{\max}|}{[\sigma]}}
$$

$$
W_{yc}=\frac{1000\times1.25\times686.364}{210}=\boxed{4085.5\,\mathrm{cm^3/m}}
$$

Chọn tiết diện đáp ứng giá trị này.

---

## III. Thiết kế và kiểm tra theo hệ số an toàn

### 1. Phân biệt các hệ số an toàn

**Bảng 1.11.** *Các yêu cầu thiết kế và cách sử dụng hệ số an toàn.*

| Yêu cầu | Công thức |
|---|---|
| Chiết giảm sức kháng bị động | $FS_p=K_p/K_p^*$ |
| Gia tăng chiều sâu chôn cừ | $FS_D=D_{tk}/D_{lt}$ |
| Dự trữ chịu uốn (★, nếu đề yêu cầu) | $FS_M=M_{tk}/\lvert M_{\max}\rvert$ |
| Chống lật theo sơ đồ đơn giản | $FS_{CL}=M_{\mathrm{BD}}/M_{\mathrm{CD}}$ |

Các hệ số không tương đương. Chọn theo mục đích đề bài: chiết giảm bị động thì chỉ giảm $K_p$; gia tăng chiều sâu thì nhân $D_{lt}$; chống lật thì lập tỷ số mômen; chịu uốn thì kiểm tra tiết diện. Không tự động áp dụng cùng một HSAT cho tất cả.

Khi đề yêu cầu chiết giảm áp lực bị động, dùng $K_p^*=K_p/HSAT$ (thường HSAT = 1.5–2.0). Không mặc định chia $K_p$ nếu đề không cho HSAT chiết giảm.

### 2. Thiết kế hoặc kiểm tra chiều sâu chôn cừ theo hệ số gia tăng

$$
\boxed{D_{lt}=L_3+L_4,\qquad D_{tk}=FS_DD_{lt}}
$$

Nếu đã cho chiều sâu thực tế:

$$
\boxed{FS_{D,\mathrm{thuc}}=\frac{D_{\mathrm{thuc}}}{D_{lt}}}
$$

**Ví dụ:** Từ Ví dụ 1.1, $D_{lt}=7.520$ m. Cho $D_{\mathrm{thuc}}=10$ m, kiểm tra $FS_D\ge1.3$.

$$
\boxed{FS_{D,\mathrm{thuc}}=\frac{D_{\mathrm{thuc}}}{D_{lt}}}
$$

$$
FS_{D,\mathrm{thuc}}=\frac{10}{7.520}=\boxed{1.330>1.3}
$$

Đạt yêu cầu hệ số gia tăng chiều sâu.

### 3. Thiết kế chiều sâu chôn cừ theo HSAT chống lật

#### 3.1. Sơ đồ và trình tự tính toán

Sơ đồ đơn giản, đất rời đồng nhất, không phụ tải, không xét nước ngầm, lấy mômen quanh B.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!9] (0,0)--(2.4,0)--(2.4,6.2)--(-1.8,6.2)--(-1.8,2.4)--(0,2.4)--cycle;
\draw[edge] (-1.8,2.4)--(0,2.4) (0,0)--(2.4,0);
\draw[black,line width=2.5pt] (0,0)--(0,6);
\node at (1.2,1) {$\gamma,\varphi',c=0$};
\node[above] at (-.9,2.4) {DDM};
\draw[dim] (-2.15,0)--(-2.15,2.4) node[midway,left] {$H$};
\draw[dim] (-2.15,2.4)--(-2.15,6) node[midway,left] {$D$};
\begin{scope}
\clip (6.00000,0.00000)--(7.20000,6.00000)--(6.00000,6.00000)--cycle;
\foreach \h in {-0.3000,-0.1300,...,7.5000}{\draw[thin,black!75] (\h,0.0000)--({\h+6.0000},6.0000);}
\end{scope}
\draw[edge] (6.00000,0.00000)--(7.20000,6.00000)--(6.00000,6.00000)--cycle;
\begin{scope}
\clip (6.00000,2.40000)--(3.90000,6.00000)--(6.00000,6.00000)--cycle;
\foreach \h in {2.4900,2.6500,...,5.9700}{\draw[thin,black!75] (3.8000,\h)--(6.1000,\h);}
\end{scope}
\draw[edge] (6.00000,2.40000)--(3.90000,6.00000)--(6.00000,6.00000)--cycle;
\draw[black,line width=1.2pt] (6.00000,0.00000)--(6.00000,6.00000);
\draw[->,line width=1.4pt] (8.00000,4.00000)--(6.00000,4.00000);
\node[above] at (7.60000,4.00000) {$P_a$};
\draw[->,line width=1.4pt] (3.60000,4.80000)--(6.00000,4.80000);
\node[above] at (4.20000,4.80000) {$P_p$};
\draw[dim] (8.50000,4.00000)--(8.50000,6.00000) node[midway,right,fill=white,inner sep=1pt] {$(H+D)/3$};
\draw[dim] (3.35000,4.80000)--(3.35000,6.00000) node[midway,left,fill=white,inner sep=1pt] {$D/3$};
\node[below] at (7.20000,6.00000) {$K_a\gamma(H+D)$};
\node[below] at (3.90000,6.00000) {$K_p\gamma D$};
\node[below] at (6.00000,6.00000) {$B$};
\node[above] at (6.00000,0.00000) {$A$};
\draw[guide] (2.50000,0.00000)--(9.00000,0.00000);
\draw[guide] (2.50000,2.40000)--(9.00000,2.40000);
\draw[guide] (2.50000,6.00000)--(9.00000,6.00000);
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.16.** *Sơ đồ tính chiều sâu chôn cừ theo hệ số an toàn chống lật. Bên trái: hình học tường cừ với chiều sâu hố đào $H$ và chiều sâu chôn cừ $D$. Bên phải: hai tam giác áp lực chủ động và bị động, hợp lực $P_a$, $P_p$ và cánh tay đòn tương ứng khi lấy mômen quanh B.*

**Bước 1. Hệ số áp lực đất**

$$
\boxed{\begin{aligned}
K_a&=\tan^2(45^\circ-\varphi'/2)\\
K_p&=\tan^2(45^\circ+\varphi'/2)
\end{aligned}}
$$

**Bước 2. Áp lực tại mũi cừ**

$$
\boxed{\begin{aligned}
p_a&=K_a\gamma(H+D)\\
p_p&=K_p\gamma D
\end{aligned}}
$$

**Bước 3. Hợp lực**

$$
\boxed{\begin{aligned}
P_a&=\frac12K_a\gamma(H+D)^2\\
P_p&=\frac12K_p\gamma D^2
\end{aligned}}
$$

**Bước 4. Mômen tại B**

$$
\boxed{\begin{aligned}
M_{\mathrm{CD}}&=P_a(H+D)/3=\frac16K_a\gamma(H+D)^3\\
M_{\mathrm{BD}}&=P_pD/3=\frac16K_p\gamma D^3
\end{aligned}}
$$

**Bước 5. Tìm D theo HSAT**

$$
\boxed{FS_{CL}=\frac{M_{\mathrm{BD}}}{M_{\mathrm{CD}}}=\frac{K_pD^3}{K_a(H+D)^3}}
$$

$$
\boxed{\lambda=\sqrt[3]{\frac{FS_{CL}K_a}{K_p}},\qquad D=\frac{\lambda H}{1-\lambda}}
$$

★ Công thức giải nhanh, điều kiện $0<\lambda<1$. Nếu đã cho D thì tính trực tiếp tỷ số mômen để kiểm tra.

#### 3.2. Ví dụ – Tìm chiều sâu chôn cừ với HSAT = 2

Cho $H=3$ m, $\gamma=18$ kN/m³, $\varphi'=30^\circ$, $c=0$. Yêu cầu tìm D để đạt $FS_{CL}=2$.

**Bước 1. Hệ số áp lực đất**

$$
\boxed{\begin{aligned}
K_a&=\tan^2(45^\circ-\varphi'/2)\\
K_p&=\tan^2(45^\circ+\varphi'/2)
\end{aligned}}
$$

$$
\begin{aligned}
K_a&=\tan^2(45^\circ-15^\circ)=\boxed{1/3}\\
K_p&=\tan^2(45^\circ+15^\circ)=\boxed{3}
\end{aligned}
$$

**Bước 2. Áp lực tại B**

$$
\boxed{\begin{aligned}
p_a&=K_a\gamma(H+D)\\
p_p&=K_p\gamma D
\end{aligned}}
$$

$$
\begin{aligned}
p_a&=18(3+D)/3=\boxed{6(3+D)}\\
p_p&=3\times18D=\boxed{54D}
\end{aligned}
$$

**Bước 3. Hợp lực**

$$
\boxed{\begin{aligned}
P_a&=\frac12p_a(H+D)\\
P_p&=\frac12p_pD
\end{aligned}}
$$

$$
\begin{aligned}
P_a&=6(3+D)(3+D)/2=\boxed{3(3+D)^2}\\
P_p&=54D^2/2=\boxed{27D^2}
\end{aligned}
$$

**Bước 4. Mômen tại B**

$$
\boxed{\begin{aligned}
M_{\mathrm{CD}}&=P_a(H+D)/3\\
M_{\mathrm{BD}}&=P_pD/3
\end{aligned}}
$$

$$
\begin{aligned}
M_{\mathrm{CD}}&=3(3+D)^2(3+D)/3=\boxed{(3+D)^3}\\
M_{\mathrm{BD}}&=27D^2D/3=\boxed{9D^3}
\end{aligned}
$$

**Bước 5. Tìm D**

$$
\boxed{FS_{CL}=\frac{M_{\mathrm{BD}}}{M_{\mathrm{CD}}}}
$$

$$
\frac{9D^3}{(3+D)^3}=2
$$

$$
\boxed{\lambda=\sqrt[3]{\frac{FS_{CL}K_a}{K_p}},\quad D=\frac{\lambda H}{1-\lambda}}
$$

$$
\begin{aligned}
\lambda&=\sqrt[3]{2/9}=0.605707\\
D&=\frac{3\times0.605707}{1-0.605707}\approx\boxed{4.609\,\mathrm m}
\end{aligned}
$$

Phương pháp này chỉ kiểm tra tỷ số mômen theo sơ đồ đơn giản, không thay thế phương pháp bậc bốn thỏa đồng thời cân bằng lực và mômen.
