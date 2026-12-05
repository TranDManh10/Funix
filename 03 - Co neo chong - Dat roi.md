---
title: "Dạng 03 – Tường cừ có neo/chống cắm vào đất rời"
tags: [ho-dao-sau, tuong-cu, on-thi, co-neo]
---

# Dạng 03. Tường cừ có neo/chống cắm vào đất rời

```mermaid
flowchart TD
    A["DẠNG 03 – CÓ NEO/CHỐNG, ĐẤT RỜI"]
    A --> B["Trường hợp 3.1<br/>Không có phụ tải (q = 0)"]
    A --> C["Trường hợp 3.2<br/>Có phụ tải phân bố đều (q > 0)"]
    B --> D["Trình tự tính toán<br/>Ví dụ minh họa"]
    C --> E["Trình tự tính toán<br/>Ví dụ minh họa"]
    D --> F["Thiết kế và kiểm tra"]
    E --> F
    F --> G["Chiều sâu chôn cừ D"]
    F --> H["Phản lực F và lực dọc thanh N"]
    F --> I["Nội lực và tiết diện thép hoặc BTCT"]
    F --> J["HSAT và phương pháp Rowe"]
    classDef mono fill:#fff,stroke:#222,color:#111,stroke-width:1px;
    class A,B,C,D,E,F,G,H,I,J mono;
    linkStyle default stroke:#444,stroke-width:1px;
```

**Sơ đồ 3.1.** *Phân loại trường hợp tính toán và các yêu cầu thiết kế.*

## Mục lục

- [[#Sơ đồ làm việc của hệ neo và hệ chống]]
- [[#I. Trường hợp 3.1 – Không có phụ tải]]
- [[#II. Trường hợp 3.2 – Có phụ tải phân bố đều]]
- [[#III. Thiết kế và kiểm tra theo hệ số an toàn]]
- [[#IV. Phương pháp Rowe – Xét độ mềm của tường cừ]]

**Phạm vi:** Phương pháp gối đỡ đất tự do, một tầng neo/chống ngang, mặt đất ngang, áp lực nước hai bên cân bằng, tính trên 1 m dài tường. Đất cát đồng nhất ở chân cừ. $p>0$ hướng vào hố đào; $F$ hướng ngược lại. Quy ước hình vẽ: nét gạch chéo biểu thị áp lực dương, nét gạch ngang biểu thị áp lực âm; hình chia lực có đường biên từng thành phần. Không áp dụng các công thức của phương pháp gối đỡ đất cố định, Blum hoặc Terzaghi trong sơ đồ này.


## Sơ đồ làm việc của hệ neo và hệ chống

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},edge/.style={black,line width=1.05pt}}
% (a) Anchor in retained soil
\begin{scope}
\fill[black!9] (0,0)--(3.0,0)--(3.0,4.7)--(-2.0,4.7)--(-2.0,2.8)--(0,2.8)--cycle;
\draw[edge] (0,0)--(3,0) (-2,2.8)--(0,2.8);
\draw[line width=2.5pt] (0,0)--(0,4.4);
\draw[line width=1.4pt] (0,1.05)--(2.55,1.05);
\draw[line width=2pt] (2.55,.79)--(2.55,1.31);
\draw[->,line width=1.5pt] (0,1.05)--(1.35,1.05) node[midway,above,fill=white,inner sep=1pt] {$F$};
\draw[->,line width=1.4pt] (1.7,2.15)--(.05,2.15) node[midway,above] {$P$};
\node at (-1.05,1.7) {$\mathrm{I}$};
\node at (1.8,3.5) {$\mathrm{II}$};
\node[above] at (0,0) {$A$};
\node[below] at (0,4.4) {$B$};
\node at (.5,5.03) {\textbf{(a)}};
\end{scope}
% (b) Compression strut within excavation
\begin{scope}[shift={(7.6,0)}]
\fill[black!9] (0,0)--(2.3,0)--(2.3,4.7)--(-3.0,4.7)--(-3.0,2.8)--(0,2.8)--cycle;
\draw[edge] (0,0)--(2.3,0) (-3,2.8)--(0,2.8);
\draw[line width=2.5pt] (0,0)--(0,4.4);
\fill[black!9] (-3.0,.94) rectangle (0,1.16);
\draw[edge] (-3,.94)--(0,.94) (-3,1.16)--(0,1.16);
\draw[white,line width=3pt] (-2.85,.88)--(-2.95,1.05)--(-2.85,1.22);
\draw[thin] (-2.85,.88)--(-2.95,1.05)--(-2.85,1.22);
\draw[->,line width=1.5pt] (0,1.05)--(1.35,1.05) node[midway,above,fill=white,inner sep=1pt] {$F$};
\draw[->,line width=1.4pt] (1.7,2.15)--(.05,2.15) node[midway,above] {$P$};
\node[above] at (-1.5,.94) {$N$};
\node at (-1.5,1.7) {$\mathrm{I}$};
\node at (1.15,3.5) {$\mathrm{II}$};
\node[above] at (0,0) {$A$};
\node[below] at (0,4.4) {$B$};
\node at (-.35,5.03) {\textbf{(b)}};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.1.** *Hai sơ đồ chống đỡ tường cừ tại cùng một cao độ: (a) thanh neo chịu kéo nằm trong đất giữ lại; (b) thanh chống chịu nén nằm trong lòng hố đào và tiếp tục đến gối đỡ đối diện. I – hố đào; II – đất giữ lại; $P$ – hợp lực áp lực đất hướng vào hố đào; $F$ – phản lực ngang của hệ neo/chống tác dụng lên tường; $N$ – lực dọc trong một thanh chống. Phản lực $F$ cùng chiều và cùng cao độ trong hai sơ đồ.*

## I. Trường hợp 3.1 – Không có phụ tải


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
\fill[black!8] (0,0)--(2.5,0)--(2.5,4.199999999999999)--(0,4.199999999999999)--cycle;
\fill[black!8] (-1.8,4.199999999999999) rectangle (2.5,6.540962629682393);
\draw[edge] (0.00000,0.00000)--(2.50000,0.00000);
\draw[edge] (-1.80000,4.20000)--(2.50000,4.20000);
\draw[line width=2.5pt] (0.00000,0.00000)--(0.00000,6.14096);
\draw[dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,1.40000)--(2.50000,1.40000);
\draw[line width=1.5pt] (0.00000,1.05000)--(2.15000,1.05000);
\draw[line width=2pt] (2.15000,0.87000)--(2.15000,1.23000);
\node[above,fill=white,inner sep=1pt] at (1.10000,1.05000) {$F$};
\node[above] at (-0.85000,1.40000) {MNN};
\node[above] at (-0.85000,4.20000) {DDM};
\node[] at (1.25000,0.37000) {$\gamma$};
\node[] at (1.25000,2.10000) {$\gamma_{sat}$};
\node[] at (1.25000,2.65000) {$\varphi$};
\node[] at (1.25000,4.58000) {$c=0$};
\draw[dim] (-2.15000,0.00000)--(-2.15000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$H$};
\draw[dim] (-2.15000,4.20000)--(-2.15000,6.14096) node[midway,right,fill=white,inner sep=1pt] {$D$};
\draw[dim] (2.75000,0.00000)--(2.75000,1.40000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (2.75000,1.40000)--(2.75000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (-1.35000,0.00000)--(-1.35000,1.05000) node[midway,right,fill=white,inner sep=1pt] {$\ell_1$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,6.14096) {$B$};
\draw[guide] (3.40000,0.00000)--(11.40000,0.00000);
\draw[guide] (3.40000,1.05000)--(11.40000,1.05000);
\draw[guide] (3.40000,1.40000)--(11.40000,1.40000);
\draw[guide] (3.40000,4.20000)--(11.40000,4.20000);
\draw[guide] (3.40000,4.90000)--(11.40000,4.90000);
\draw[guide] (3.40000,6.14096)--(11.40000,6.14096);
\begin{scope}
\clip (7.60000,0.00000)--(7.60000,0.00000)--(8.45000,1.40000)--(9.30000,4.20000)--(7.60000,4.90000)--(7.60000,4.90000)--cycle;
\foreach \j in {2.70000,2.86000,...,9.46000}{\draw[thin,black!75] (\j,0.00000)--({\j+4.90000},4.90000);}
\end{scope}
\draw[edge] (7.60000,0.00000)--(7.60000,0.00000)--(8.45000,1.40000)--(9.30000,4.20000)--(7.60000,4.90000)--(7.60000,4.90000)--cycle;
\begin{scope}
\clip (7.60000,4.90000)--(4.58623,6.14096)--(7.60000,6.14096)--cycle;
\foreach \j in {4.90000,5.05000,...,6.29096}{\draw[thin,black!75] (4.58623,\j)--(7.60000,\j);}
\end{scope}
\draw[edge] (7.60000,4.90000)--(4.58623,6.14096)--(7.60000,6.14096)--cycle;
\draw[line width=1.2pt] (7.60000,0.00000)--(7.60000,6.14096);
\draw[->,line width=1.4pt] (7.60000,1.05000)--(10.40000,1.05000);
\node[above,fill=white,inner sep=1pt] at (9.00000,1.05000) {$F$};
\draw[->,line width=1.4pt] (10.15000,2.88750)--(7.60000,2.88750);
\node[above,fill=white,inner sep=1pt] at (8.87500,2.88750) {$P$};
\draw[->,line width=1.4pt] (5.10000,5.72731)--(7.60000,5.72731);
\node[above,fill=white,inner sep=1pt] at (6.35000,5.72731) {$P_p$};
\draw[dim] (11.00000,2.88750)--(11.00000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\node[above] at (7.60000,0.00000) {$p_{net}$};
\node[right,fill=white,inner sep=1pt] at (8.45000,1.40000) {$\sigma'_1$};
\node[right,fill=white,inner sep=1pt] at (9.30000,4.20000) {$\sigma'_2$};
\node[below] at (4.58623,6.14096) {$-\sigma'_8$};
\node[below] at (7.60000,6.14096) {$B$};
\node[left,fill=white,inner sep=1pt] at (7.60000,1.05000) {$O'$};
\draw[dim] (10.30000,4.20000)--(10.30000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\draw[dim] (10.30000,4.90000)--(10.30000,6.14096) node[midway,right,fill=white,inner sep=1pt] {$L_4$};
\node[right] at (7.60000,4.90000) {$E$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.2.** *Sơ đồ tính toán tường cừ có một tầng neo/chống, không có phụ tải. Bên trái: hình học tường cừ, các kích thước và vị trí thanh neo chịu kéo. Bên phải: áp lực ròng, phản lực ngang $F$, hợp lực $P$ với cánh tay đòn $\bar z$ và tam giác sức kháng ròng dưới E. Sơ đồ theo phương pháp gối đỡ đất tự do; hình không theo tỷ lệ chung.*

**Bảng 3.1.** *Ký hiệu và ý nghĩa các đại lượng.*

| Ký hiệu | Ý nghĩa |
|---|---|
| $H=L_1+L_2$ | Chiều sâu hố đào |
| $L_1,L_2$ | Mặt đất–MNN; MNN–ĐĐM |
| $\ell_1$ | Độ sâu đặt neo/chống tính từ mặt đất |
| $D$ | Chiều sâu chôn cừ |
| $F$ | Phản lực ngang neo/chống trên mỗi mét dài tường |
| $P_p$ | Hợp lực sức kháng ròng phía dưới E |
| $L_3,L_4$ | ĐĐM–E; E–B |
| $P,\bar z$ | Hợp lực ACDE và cánh tay đòn tới E |
| $\sigma'_8$ | Độ lớn áp lực ròng tại mũi cừ |

### 2. Trình tự tính toán

#### Bước 1. Tính ứng suất và áp lực ngang


$$\boxed{\gamma'=\gamma_{sat}-\gamma_w}$$


$$\boxed{\begin{aligned}K_a&=\tan^2(45^\circ-\varphi/2)\\K_p&=\tan^2(45^\circ+\varphi/2)=1/K_a\end{aligned}}$$

**HSAT:** Nếu đề cho HSAT để chiết giảm áp lực bị động, tính hệ số thiết kế trước rồi dùng $K_p^*$ thay $K_p$ trong toàn bộ quá trình tính toán. Nếu không cho HSAT này hoặc HSAT = 1, dùng $K_p$ nguyên bản.

$$\boxed{K_p^*=\frac{K_p}{HSAT}}$$


$$\boxed{\begin{aligned}\sigma'_1&=K_a(\gamma L_1)\\\sigma'_2&=K_a(\gamma L_1+\gamma'L_2)\end{aligned}}$$

Với $x$ là độ sâu tính từ ĐĐM xuống:

$$\boxed{\begin{aligned}p'_a(x)&=\sigma'_2+K_a\gamma'x\\p'_p(x)&=K_p\gamma'x\\p'_{net}(x)&=\sigma'_2-\gamma'(K_p-K_a)x\end{aligned}}$$

#### Bước 2. Quy đổi biểu đồ áp lực thành hợp lực


$$\boxed{L_3=\frac{\sigma'_2}{\gamma'(K_p-K_a)}}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\begin{scope}
\clip (0.00000,0.00000)--(1.40000,1.60000)--(0.00000,1.60000)--cycle;
\foreach \j in {-1.60000,-1.44000,...,1.56000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.60000},1.60000);}
\end{scope}
\draw[edge] (0.00000,0.00000)--(1.40000,1.60000)--(0.00000,1.60000)--cycle;
\node[fill=white,inner sep=1pt] at (0.46667,0.93667) {$P_{1}$};
\draw[->,line width=1.4pt] (5.00000,1.06667)--(3.70000,1.06667);
\node[above,fill=white,inner sep=1pt] at (4.35000,1.06667) {$P_{1}$};
\draw[dim] (5.50000,1.06667)--(5.50000,5.60000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\begin{scope}
\clip (0.00000,1.60000)--(1.40000,1.60000)--(1.40000,4.80000)--(0.00000,4.80000)--cycle;
\foreach \j in {-3.20000,-3.04000,...,1.56000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (0.00000,1.60000)--(1.40000,1.60000)--(1.40000,4.80000)--(0.00000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.70000,3.07000) {$P_{2}$};
\draw[->,line width=1.4pt] (5.00000,3.20000)--(3.70000,3.20000);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.20000) {$P_{2}$};
\draw[dim] (6.30000,3.20000)--(6.30000,5.60000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\begin{scope}
\clip (1.40000,1.60000)--(2.80000,4.80000)--(1.40000,4.80000)--cycle;
\foreach \j in {-1.80000,-1.64000,...,2.96000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (1.40000,1.60000)--(2.80000,4.80000)--(1.40000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (1.86667,3.60333) {$P_{3}$};
\draw[->,line width=1.4pt] (5.00000,3.73333)--(3.70000,3.73333);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.73333) {$P_{3}$};
\draw[dim] (7.10000,3.73333)--(7.10000,5.60000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\begin{scope}
\clip (0.00000,4.80000)--(2.80000,4.80000)--(0.00000,5.60000)--cycle;
\foreach \j in {-0.80000,-0.64000,...,2.96000}{\draw[thin,black!75] (\j,4.80000)--({\j+0.80000},5.60000);}
\end{scope}
\draw[edge] (0.00000,4.80000)--(2.80000,4.80000)--(0.00000,5.60000)--cycle;
\node[fill=white,inner sep=1pt] at (0.93333,4.93667) {$P_{4}$};
\draw[->,line width=1.4pt] (5.00000,5.06667)--(3.70000,5.06667);
\node[above,fill=white,inner sep=1pt] at (4.35000,5.06667) {$P_{4}$};
\draw[dim] (7.90000,5.06667)--(7.90000,5.60000) node[midway,right,fill=white,inner sep=1pt] {$a_4$};
\draw[line width=1.2pt] (0.00000,0.00000)--(0.00000,5.60000);
\draw[line width=1.2pt] (3.70000,0.00000)--(3.70000,5.60000);
\draw[guide] (-0.65000,0.00000)--(9.70000,0.00000);
\draw[guide] (-0.65000,1.60000)--(9.70000,1.60000);
\draw[guide] (-0.65000,4.80000)--(9.70000,4.80000);
\draw[guide] (-0.65000,5.60000)--(9.70000,5.60000);
\node[right,fill=white,inner sep=1pt] at (1.40000,1.60000) {$\sigma'_1$};
\node[right,fill=white,inner sep=1pt] at (2.80000,4.80000) {$\sigma'_2$};
\draw[dim] (-0.90000,0.00000)--(-0.90000,1.60000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.90000,1.60000)--(-0.90000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (-0.90000,4.80000)--(-0.90000,5.60000) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\node[below] at (0.00000,5.60000) {$E$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.3.** *Quy đổi biểu đồ áp lực thành hợp lực. Bên trái: phân chia diện tích áp lực dương thành 4 thành phần. Bên phải: các lực $P_i$ và cánh tay đòn $a_i$ đo đến điểm E.*

**Bảng 3.2.** *Hợp lực thành phần và cánh tay đòn.*

| Hình | Hợp lực thành phần | Cánh tay đòn |
|---|---|---|
| Tam giác 1 | $P_1=\frac{\sigma'_1L_1}{2}$ | $a_1=L_1/3+L_2+L_3$ |
| Chữ nhật 2 | $P_2=\sigma'_1 L_2$ | $a_2=L_2/2+L_3$ |
| Tam giác 3 | $P_3=\frac{(\sigma'_2-\sigma'_1)L_2}{2}$ | $a_3=L_2/3+L_3$ |
| Tam giác 4 | $P_4=\frac{\sigma'_2 L_3}{2}$ | $a_4=2L_3/3$ |


$$\boxed{\begin{aligned}P&=\sum_iP_i\\\bar z&=\frac{\sum_iP_i a_i}{P}\end{aligned}}$$

#### Bước 3. Giải phương trình tìm $L_4$

Khi neo ở trên MNN, $\ell_2=L_1-\ell_1$.


$$\boxed{\begin{aligned}L_4^3+1.5L_4^2(L_1+L_2+L_3-\ell_1)&\\-\frac{3P[L_1+L_2+L_3-(\bar z+\ell_1)]}{\gamma'(K_p-K_a)}&=0\end{aligned}}$$

Chọn nghiệm thực dương phù hợp.

#### Bước 4. Thiết kế chiều sâu chôn cừ


$$\boxed{\begin{aligned}D_{lt}&=L_3+L_4\\D_{tk}&=HSAT_D D_{lt}\\L_{cu}&=L_1+L_2+D_{tk}\end{aligned}}$$

Hệ số gia tăng lấy theo đề (thường 1.3–1.4).


$$\boxed{\sigma'_8=\gamma'(K_p-K_a)L_4}$$

#### Bước 5. Tính phản lực ngang và lực dọc thanh neo/chống


$$\boxed{P_p=\frac12\gamma'(K_p-K_a)L_4^2}$$


$$\boxed{F=P-P_p}$$


$$\boxed{N=Fs,\qquad N_{tk}=HSAT_N Fs}$$

$F$ (kN/m) là phản lực ngang trên mỗi mét dài tường; $s$ (m) là khoảng cách giữa các thanh neo hoặc thanh chống dọc theo tường; $N$ (kN) là lực dọc trong một thanh. Với thanh ngang, $N=Fs$: thanh neo chịu kéo, thanh chống chịu nén.

Nếu thanh neo nghiêng góc $\alpha$ so với phương ngang và $F$ vẫn là thành phần phản lực ngang yêu cầu:

$$\boxed{N=\frac{Fs}{\cos\alpha},\qquad N_{tk}=HSAT_N\frac{Fs}{\cos\alpha}}$$

Công thức trên chỉ quy đổi thành phần ngang sang lực dọc thanh neo. Thành phần đứng $N\sin\alpha$ và ảnh hưởng của nó đến tường, liên kết, nền đất cần được xét riêng nếu đề yêu cầu. Trình tự tính tường cừ trong tài liệu này giả thiết hệ neo/chống ngang.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!15] (0,0) rectangle (8,.4);
\fill[black!15] (0,3) rectangle (8,3.4);
\foreach \x in {1,4,7}{\draw[line width=3pt] (\x,.4)--(\x,3);\draw[->] (\x,.7)--(\x,1.45);\draw[->] (\x,2.7)--(\x,1.95);}
\draw[dim] (1,-.35)--(4,-.35) node[midway,above] {$s$};
\draw[dim] (4,-.35)--(7,-.35) node[midway,above] {$s$};
\node[right] at (4,1.7) {$N$};
\node at (4,3.8) {PLAN};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.4.** *Mặt bằng bố trí hệ thanh chống ngang. Các thanh chống nối hai tường cừ đối diện, bố trí cách nhau một khoảng $s$; $N$ là lực dọc trong một thanh chống.*

#### Bước 6. Tính nội lực và mômen lớn nhất

**Tìm vị trí $Q=0$.** Chọn chiều sâu $z$ tính từ mặt đất. Với mặt cắt dưới cao độ neo/chống: 

$$\boxed{Q(z)=\sum_i P_i(z)-F}$$


$$\boxed{M(z)=\sum_i P_i(z)a_i(z)-F(z-\ell_1)}$$

Các hợp lực lấy phần biểu đồ phía trên mặt cắt, mang dấu áp lực tương ứng. Trên cao độ neo/chống bỏ số hạng $F$.

**Trường hợp mặt cắt nằm giữa MNN và ĐĐM, dưới cao độ neo/chống** ($L_1\le z\le L_1+L_2$, $z\ge\ell_1$):

$$\boxed{\begin{aligned}Q(z)&=\frac{\sigma'_1L_1}{2}\\&+\sigma'_1(z-L_1)+\frac{K_a\gamma'(z-L_1)^2}{2}-F=0\end{aligned}}$$


$$\boxed{\begin{aligned}M(z)&=\frac{\sigma'_1L_1}{2}(z-2L_1/3)\\&+\frac{\sigma'_1(z-L_1)^2}{2}+\frac{K_a\gamma'(z-L_1)^3}{6}\\&-F(z-\ell_1)\end{aligned}}$$

**Vẽ biểu đồ nội lực từng đoạn** (nếu đề yêu cầu): với $t$ tính từ đầu đoạn, $p(t)=p_i+mt$.

$$\boxed{\begin{aligned}Q(t)&=Q_i+p_it+mt^2/2\\M(t)&=M_i+Q_it+p_it^2/2+mt^3/6\end{aligned}}$$

Tách đoạn tại vị trí neo/chống: $Q(\ell_1^+)=Q(\ell_1^-)-F$, $M$ liên tục. Tại đỉnh tự do $Q=M=0$.

**Bảng 3.3.** *Thông số áp lực dùng để xác định nội lực từng đoạn.*

| Đoạn | $p_i$ | $m$ | Chiều dài |
|---|---|---|---|
| MĐ – MNN | $0$ | $K_a\gamma$ | $L_1$ |
| MNN – ĐĐM | $\sigma'_1$ | $K_a\gamma'$ | $L_2$ |
| ĐĐM – E | $\sigma'_2$ | $-\gamma'(K_p-K_a)$ | $L_3$ |
| E – B | $0$ | $-\gamma'(K_p-K_a)$ | $L_4$ |

Nếu neo/chống nằm trong một đoạn, tách đoạn đó tại cao độ neo/chống, cập nhật $p_i$ tại điểm tách. Lấy $Q_i,M_i$ từ cuối đoạn trước. So sánh trị tuyệt đối $M$ tại các nghiệm $Q=0$, tại cao độ neo/chống và các điểm biên để chọn $|M_{max}|$.

#### Bước 7. Thiết kế tiết diện

**Cừ thép Larssen** (tính trên 1 m dài tường):

$$\boxed{W_{yc}=\frac{1000|M_{max}|}{[\sigma]}}$$


$$\boxed{W_{chon}\ge W_{yc}}$$


$$\boxed{\sigma_{thuc}=\frac{1000|M_{max}|}{W_{chon}}\le[\sigma]}$$

$M$ tính bằng kNm/m, $W$ bằng cm³/m, ứng suất bằng MPa.

**Tường BTCT**:


$$\boxed{\begin{aligned}h_0&=h-a\\\alpha_m&=\frac{|M|}{R_bbh_0^2}\\\xi&=1-\sqrt{1-2\alpha_m}\\A_s&=\frac{\xi R_bbh_0}{R_s}\end{aligned}}$$


$$\boxed{A_s\approx\frac{|M|}{0.9R_sh_0}}$$


$$\boxed{s\le\frac{1000\pi\phi^2}{4A_s}}$$

Dùng N–mm–MPa, $b=1000$ mm; $a$ là khoảng cách từ mép chịu kéo đến trọng tâm thép. Kiểm tra điều kiện chịu uốn đơn và cấu tạo theo đề.

### 3. Ví dụ 3.1 – Không có phụ tải

Cho tường cừ có một tầng chống ngang ở độ sâu 1.5 m. Tính trên 1 m dài tường; áp lực nước hai bên cân bằng.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0)--(2.5,0)--(2.5,4.199999999999999)--(0,4.199999999999999)--cycle;
\fill[black!8] (-1.8,4.199999999999999) rectangle (2.5,6.540962629682393);
\draw[edge] (0.00000,0.00000)--(2.50000,0.00000);
\draw[edge] (-1.80000,4.20000)--(2.50000,4.20000);
\draw[line width=2.5pt] (0.00000,0.00000)--(0.00000,6.14096);
\draw[dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,1.40000)--(2.50000,1.40000);
% Compression strut in excavation; broken end indicates continuation.
\fill[black!12] (-1.18,.96) rectangle (0,1.14);
\draw[edge] (-1.18,.96)--(0,.96) (-1.18,1.14)--(0,1.14);
\draw[white,line width=2.5pt] (-1.10,.92)--(-1.17,1.05)--(-1.10,1.18);
\draw[thin] (-1.10,.92)--(-1.17,1.05)--(-1.10,1.18);
\node[above,fill=white,inner sep=1pt] at (-.55,.96) {$N$};
\node[below] at (-0.85000,1.40000) {MNN};
\node[above] at (-0.85000,4.20000) {DDM};
\node[] at (1.25000,0.37000) {$\gamma=16$};
\node[] at (1.25000,2.10000) {$\gamma_{sat}=18$};
\node[] at (1.25000,2.65000) {$\varphi=30^\circ$};
\node[] at (1.25000,4.58000) {$c=0$};
\draw[dim] (-2.15000,0.00000)--(-2.15000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$H=6$};
\draw[dim] (-2.15000,4.20000)--(-2.15000,6.14096) node[midway,right,fill=white,inner sep=1pt] {$D=?$};
\draw[dim] (2.75000,0.00000)--(2.75000,1.40000) node[midway,right,fill=white,inner sep=1pt] {$L_1=2$};
\draw[dim] (2.75000,1.40000)--(2.75000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$L_2=4$};
\draw[dim] (-1.35000,0.00000)--(-1.35000,1.05000) node[midway,right,fill=white,inner sep=1pt] {$\ell_1=1.5$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,6.14096) {$B$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.5.** *Sơ đồ hình học và thông số của bài toán không có phụ tải. Các kích thước hố đào, cao độ thanh chống, mực nước ngầm và chỉ tiêu cơ lý của đất. Thanh chống chịu nén nằm bên trái tường, nét gãy biểu thị phần tiếp tục đến gối đỡ đối diện. Chiều sâu chôn cừ cần xác định; dung trọng tính bằng kN/m³, các đại lượng ứng suất tính bằng kPa.*

**Bảng 3.4.** *Thông số đầu vào của bài toán.*

| Thông số | Giá trị |
|---|---|
| $L_1,L_2,H$ | 2; 4; 6 m |
| $\ell_1$ | 1.5 m |
| $\gamma,\gamma_{sat},\gamma_w$ | 16; 18; 10 kN/m³ |
| $\varphi$ của cát | 30° |
| $q$ | 0 kPa |
| HSAT chiết giảm bị động | 1 |
| $HSAT_D$ (giả định) | 1.3 |
| $s,HSAT_N$ | 3 m; 1.25 |
| $[\sigma]$ | 210 MPa |

Yêu cầu: tìm chiều sâu chôn cừ, phản lực ngang $F$, lực một thanh chống, mômen lớn nhất và chọn tiết diện thép.

#### Bài giải

#### Bước 1. Tính ứng suất và áp lực ngang


$$\boxed{\gamma'=\gamma_{sat}-\gamma_w}$$


$$\gamma'=18-10=\boxed{8\,\mathrm{kN/m^3}}$$


$$\boxed{\begin{aligned}K_a&=\tan^2(45^\circ-\varphi/2)\\K_p&=1/K_a\end{aligned}}$$


$$\begin{aligned}K_a&=\tan^2(45^\circ-30^\circ/2)=\boxed{0.3333}\\K_p&=1/0.3333\approx\boxed{3}\end{aligned}$$


$$\boxed{\begin{aligned}\sigma'_1&=K_a(\gamma L_1)\\\sigma'_2&=K_a(\gamma L_1+\gamma'L_2)\end{aligned}}$$


$$\begin{aligned}\sigma'_1&=0.3333(16\times2)=\boxed{10.6667}\\\sigma'_2&=0.3333(16\times2+8\times4)=\boxed{21.3333}\end{aligned}$$

Đơn vị áp lực: kPa. Các phép tính sử dụng số chưa làm tròn.

#### Bước 2. Tính hợp lực và cánh tay đòn


$$\boxed{L_3=\frac{\sigma'_2}{\gamma'(K_p-K_a)}}$$


$$L_3=\frac{21.3333}{8(3-0.3333)}=\boxed{1\,\mathrm m}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\begin{scope}
\clip (0.00000,0.00000)--(1.40000,1.60000)--(0.00000,1.60000)--cycle;
\foreach \j in {-1.60000,-1.44000,...,1.56000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.60000},1.60000);}
\end{scope}
\draw[edge] (0.00000,0.00000)--(1.40000,1.60000)--(0.00000,1.60000)--cycle;
\node[fill=white,inner sep=1pt] at (0.46667,0.93667) {$P_{1}$};
\draw[->,line width=1.4pt] (5.00000,1.06667)--(3.70000,1.06667);
\node[above,fill=white,inner sep=1pt] at (4.35000,1.06667) {$P_{1}$};
\draw[dim] (5.50000,1.06667)--(5.50000,5.60000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\begin{scope}
\clip (0.00000,1.60000)--(1.40000,1.60000)--(1.40000,4.80000)--(0.00000,4.80000)--cycle;
\foreach \j in {-3.20000,-3.04000,...,1.56000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (0.00000,1.60000)--(1.40000,1.60000)--(1.40000,4.80000)--(0.00000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.70000,3.07000) {$P_{2}$};
\draw[->,line width=1.4pt] (5.00000,3.20000)--(3.70000,3.20000);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.20000) {$P_{2}$};
\draw[dim] (6.30000,3.20000)--(6.30000,5.60000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\begin{scope}
\clip (1.40000,1.60000)--(2.80000,4.80000)--(1.40000,4.80000)--cycle;
\foreach \j in {-1.80000,-1.64000,...,2.96000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (1.40000,1.60000)--(2.80000,4.80000)--(1.40000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (1.86667,3.60333) {$P_{3}$};
\draw[->,line width=1.4pt] (5.00000,3.73333)--(3.70000,3.73333);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.73333) {$P_{3}$};
\draw[dim] (7.10000,3.73333)--(7.10000,5.60000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\begin{scope}
\clip (0.00000,4.80000)--(2.80000,4.80000)--(0.00000,5.60000)--cycle;
\foreach \j in {-0.80000,-0.64000,...,2.96000}{\draw[thin,black!75] (\j,4.80000)--({\j+0.80000},5.60000);}
\end{scope}
\draw[edge] (0.00000,4.80000)--(2.80000,4.80000)--(0.00000,5.60000)--cycle;
\node[fill=white,inner sep=1pt] at (0.93333,4.93667) {$P_{4}$};
\draw[->,line width=1.4pt] (5.00000,5.06667)--(3.70000,5.06667);
\node[above,fill=white,inner sep=1pt] at (4.35000,5.06667) {$P_{4}$};
\draw[dim] (7.90000,5.06667)--(7.90000,5.60000) node[midway,right,fill=white,inner sep=1pt] {$a_4$};
\draw[line width=1.2pt] (0.00000,0.00000)--(0.00000,5.60000);
\draw[line width=1.2pt] (3.70000,0.00000)--(3.70000,5.60000);
\draw[guide] (-0.65000,0.00000)--(9.70000,0.00000);
\draw[guide] (-0.65000,1.60000)--(9.70000,1.60000);
\draw[guide] (-0.65000,4.80000)--(9.70000,4.80000);
\draw[guide] (-0.65000,5.60000)--(9.70000,5.60000);
\node[right,fill=white,inner sep=1pt] at (1.40000,1.60000) {$10.6667$};
\node[right,fill=white,inner sep=1pt] at (2.80000,4.80000) {$21.3333$};
\draw[dim] (-0.90000,0.00000)--(-0.90000,1.60000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.90000,1.60000)--(-0.90000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (-0.90000,4.80000)--(-0.90000,5.60000) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\node[below] at (0.00000,5.60000) {$E$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.6.** *Phân chia biểu đồ áp lực trong ví dụ. Bên trái: biểu đồ áp lực (kPa) được chia thành 4 phần. Bên phải: các hợp lực $P_i$ và cánh tay đòn tương ứng đến điểm E.*

$$\boxed{\begin{aligned}P_1&=\frac{\sigma'_1L_1}{2}\\P_2&=\sigma'_1 L_2\\P_3&=\frac{(\sigma'_2-\sigma'_1)L_2}{2}\\P_4&=\frac{\sigma'_2 L_3}{2}\end{aligned}}$$


$$\boxed{\begin{aligned}a_1&=L_1/3+L_2+L_3\\a_2&=L_2/2+L_3\\a_3&=L_2/3+L_3\\a_4&=2L_3/3\end{aligned}}$$


$$\begin{aligned}P_1&=10.6667\times2/2=10.6667\\P_2&=10.6667\times4=42.6667\\P_3&=(21.3333-10.6667)\times4/2=21.3333\\P_4&=21.3333\times1/2=10.6667\end{aligned}$$


$$\begin{aligned}a_1&=2/3+4+1=5.6667\\a_2&=4/2+1=3\\a_3&=4/3+1=2.3333\\a_4&=2\times1/3=0.6667\end{aligned}$$

**Bảng 3.5.** *Tính hợp lực và mômen của các thành phần.*

| Hình | $P_i$ (kN/m) | $a_i$ (m) | $P_ia_i$ (kNm/m) |
|---|---:|---:|---:|
| 1 | 10.6667 | 5.6667 | 60.4444 |
| 2 | 42.6667 | 3 | 128 |
| 3 | 21.3333 | 2.3333 | 49.7778 |
| 4 | 10.6667 | 0.6667 | 7.1111 |
| **Tổng** | **85.3333** | — | **245.3333** |


$$\boxed{P=\sum_iP_i,\qquad \bar z=\frac{\sum_iP_i a_i}{P}}$$


$$\begin{aligned}P&=10.6667+42.6667+21.3333+10.6667\approx\boxed{85.3333\,\mathrm{kN/m}}\\\bar z&=\frac{245.3333}{85.3333}=\boxed{2.875\,\mathrm m}\end{aligned}$$

#### Bước 3. Giải phương trình tìm chiều sâu


$$\boxed{\begin{aligned}L_4^3+1.5L_4^2(L_1+L_2+L_3-\ell_1)&\\-\frac{3P[L_1+L_2+L_3-(\bar z+\ell_1)]}{\gamma'(K_p-K_a)}&=0\end{aligned}}$$


$$\begin{aligned}L_4^3+1.5L_4^2(6+1-1.5)&\\-\frac{3(85.3333)[6+1-(2.875+1.5)]}{8(3-0.3333)}&=0\end{aligned}$$


$$L_4^3+8.25L_4^2-31.5=0$$


$$\boxed{L_4=1.7728\,\mathrm m}$$

#### Bước 4. Thiết kế chiều sâu chôn cừ


$$\boxed{\begin{aligned}D_{lt}&=L_3+L_4\\D_{tk}&=HSAT_D\,D_{lt}\\L_{cu}&=H+D_{tk}\end{aligned}}$$


$$\begin{aligned}D_{lt}&=1+1.7728=\boxed{2.7728}\\D_{tk}&=1.3\times2.7728=\boxed{3.6046}\\L_{cu}&=6+3.6046=\boxed{9.6046}\end{aligned}$$

Đơn vị: m.


$$\boxed{\sigma'_8=\gamma'(K_p-K_a)L_4}$$


$$\sigma'_8=8(3-0.3333)\times1.7728=\boxed{37.8198\,\mathrm{kPa}}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0)--(2.5,0)--(2.5,4.199999999999999)--(0,4.199999999999999)--cycle;
\fill[black!8] (-1.8,4.199999999999999) rectangle (2.5,6.540962629682393);
\draw[edge] (0.00000,0.00000)--(2.50000,0.00000);
\draw[edge] (-1.80000,4.20000)--(2.50000,4.20000);
\draw[line width=2.5pt] (0.00000,0.00000)--(0.00000,6.14096);
\draw[dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,1.40000)--(2.50000,1.40000);
% Compression strut in excavation; broken end indicates continuation.
\fill[black!12] (-1.18,.96) rectangle (0,1.14);
\draw[edge] (-1.18,.96)--(0,.96) (-1.18,1.14)--(0,1.14);
\draw[white,line width=2.5pt] (-1.10,.92)--(-1.17,1.05)--(-1.10,1.18);
\draw[thin] (-1.10,.92)--(-1.17,1.05)--(-1.10,1.18);
\node[above,fill=white,inner sep=1pt] at (-.55,.96) {$N$};
\node[below] at (-0.85000,1.40000) {MNN};
\node[above] at (-0.85000,4.20000) {DDM};
\node[] at (1.25000,0.37000) {$\gamma=16$};
\node[] at (1.25000,2.10000) {$\gamma_{sat}=18$};
\node[] at (1.25000,2.65000) {$\varphi=30^\circ$};
\node[] at (1.25000,4.58000) {$c=0$};
\draw[dim] (-2.15000,0.00000)--(-2.15000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$H=6$};
\draw[dim] (-2.15000,4.20000)--(-2.15000,6.14096) node[midway,right,fill=white,inner sep=1pt] {$D=2.7728$};
\draw[dim] (2.75000,0.00000)--(2.75000,1.40000) node[midway,right,fill=white,inner sep=1pt] {$L_1=2$};
\draw[dim] (2.75000,1.40000)--(2.75000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$L_2=4$};
\draw[dim] (-1.35000,0.00000)--(-1.35000,1.05000) node[midway,right,fill=white,inner sep=1pt] {$\ell_1=1.5$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,6.14096) {$B$};
\draw[guide] (3.40000,0.00000)--(11.40000,0.00000);
\draw[guide] (3.40000,1.05000)--(11.40000,1.05000);
\draw[guide] (3.40000,1.40000)--(11.40000,1.40000);
\draw[guide] (3.40000,4.20000)--(11.40000,4.20000);
\draw[guide] (3.40000,4.90000)--(11.40000,4.90000);
\draw[guide] (3.40000,6.14096)--(11.40000,6.14096);
\begin{scope}
\clip (7.60000,0.00000)--(7.60000,0.00000)--(8.45000,1.40000)--(9.30000,4.20000)--(7.60000,4.90000)--(7.60000,4.90000)--cycle;
\foreach \j in {2.70000,2.86000,...,9.46000}{\draw[thin,black!75] (\j,0.00000)--({\j+4.90000},4.90000);}
\end{scope}
\draw[edge] (7.60000,0.00000)--(7.60000,0.00000)--(8.45000,1.40000)--(9.30000,4.20000)--(7.60000,4.90000)--(7.60000,4.90000)--cycle;
\begin{scope}
\clip (7.60000,4.90000)--(4.58623,6.14096)--(7.60000,6.14096)--cycle;
\foreach \j in {4.90000,5.05000,...,6.29096}{\draw[thin,black!75] (4.58623,\j)--(7.60000,\j);}
\end{scope}
\draw[edge] (7.60000,4.90000)--(4.58623,6.14096)--(7.60000,6.14096)--cycle;
\draw[line width=1.2pt] (7.60000,0.00000)--(7.60000,6.14096);
\draw[->,line width=1.4pt] (7.60000,1.05000)--(10.40000,1.05000);
\node[above,fill=white,inner sep=1pt] at (9.00000,1.05000) {$F$};
\draw[->,line width=1.4pt] (10.15000,2.88750)--(7.60000,2.88750);
\node[above,fill=white,inner sep=1pt] at (8.87500,2.88750) {$P$};
\draw[->,line width=1.4pt] (5.10000,5.72731)--(7.60000,5.72731);
\node[above,fill=white,inner sep=1pt] at (6.35000,5.72731) {$P_p$};
\draw[dim] (11.00000,2.88750)--(11.00000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\node[above] at (7.60000,0.00000) {$p_{net}$};
\node[right,fill=white,inner sep=1pt] at (8.45000,1.40000) {$10.6667$};
\node[right,fill=white,inner sep=1pt] at (9.30000,4.20000) {$21.3333$};
\node[below] at (4.58623,6.14096) {$-37.8198$};
\node[below] at (7.60000,6.14096) {$B$};
\node[left,fill=white,inner sep=1pt] at (7.60000,1.05000) {$O'$};
\draw[dim] (10.30000,4.20000)--(10.30000,4.90000) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\draw[dim] (10.30000,4.90000)--(10.30000,6.14096) node[midway,right,fill=white,inner sep=1pt] {$L_4$};
\node[right] at (7.60000,4.90000) {$E$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.7.** *Biểu đồ áp lực tại chiều sâu chôn cừ lý thuyết. Bên trái: sơ đồ tường cừ có thanh chống nằm trong hố đào. Bên phải: áp lực ròng (kPa), phản lực ngang $F$, hợp lực $P$ và tam giác sức kháng ròng dưới E. Chiều sâu trên hình không bao gồm phần gia tăng thiết kế; đoạn ngàm có thể được phóng đại để dễ đọc.*

#### Bước 5. Tính phản lực ngang và lực dọc thanh neo/chống


$$\boxed{P_p=\frac12\gamma'(K_p-K_a)L_4^2}$$


$$P_p=\frac12\times8(3-0.3333)1.7728^2=\boxed{33.5236\,\mathrm{kN/m}}$$


$$\boxed{F=P-P_p}$$


$$F=85.3333-33.5236=\boxed{51.8098\,\mathrm{kN/m}}$$


$$\boxed{N=Fs,\qquad N_{tk}=HSAT_N\,Fs}$$


$$\begin{aligned}N&=51.8098\times3=\boxed{155.4293\,\mathrm{kN}}\\N_{tk}&=1.25\times51.8098\times3=\boxed{194.2867\,\mathrm{kN}}\end{aligned}$$

#### Bước 6. Tính mômen lớn nhất

**Tìm mặt cắt $Q=0$:** thử mặt cắt dưới MNN, trên ĐĐM và dưới cao độ neo/chống.

$$\boxed{\begin{aligned}Q(z)&=\frac{\sigma'_1L_1}{2}\\&+\sigma'_1(z-L_1)+\frac{K_a\gamma'(z-L_1)^2}{2}-F=0\end{aligned}}$$


$$\begin{aligned}0&=10.6667+10.6667(z-2)\\&+1.3333(z-2)^2-51.8098\end{aligned}$$


$$\boxed{z=4.8452\,\mathrm m}$$

Nghiệm nằm trong đoạn MNN–ĐĐM, dưới cao độ neo/chống.


$$\boxed{\begin{aligned}M(z)&=\frac{\sigma'_1L_1}{2}(z-2L_1/3)\\&+\frac{\sigma'_1(z-L_1)^2}{2}+\frac{K_a\gamma'(z-L_1)^3}{6}\\&-F(z-\ell_1)\end{aligned}}$$


$$\begin{aligned}M(4.8452)&=10.6667\times2/2(4.8452-4/3)\\&+\frac{10.6667(4.8452-2)^2}{2}\\&+\frac{0.3333\times8(4.8452-2)^3}{6}\\&-51.8098(4.8452-1.5)\\&=\boxed{-82.4434\,\mathrm{kNm/m}}\end{aligned}$$

Mômen tại neo (liên tục, lấy phần tải phía trên neo):

$$\boxed{M(\ell_1)=K_a\gamma\ell_1^3/6}$$


$$M(1.5)=0.3333\times16\times1.5^3/6=\boxed{3\,\mathrm{kNm/m}}$$

Mômen tại đỉnh và mũi cừ lý thuyết bằng 0. So sánh trị tuyệt đối:

$$\boxed{|M_{max}|=\max(|M(z)|,|M(\ell_1)|)}$$


$$|M_{max}|=\max(82.4434,3)=\boxed{82.4434\,\mathrm{kNm/m}}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\node[above] at (1.80000,-0.20000) {$p\ (\mathrm{kPa})$};
\draw[line width=1.1pt] (1.80000,0.00000)--(1.80000,7.45688);
\fill[black!9] (1.80000,0.00000)--(1.80000,0.00000)--(1.81198,0.04661)--(1.82397,0.09321)--(1.83595,0.13982)--(1.84794,0.18642)--(1.85992,0.23303)--(1.87191,0.27963)--(1.88389,0.32624)--(1.89588,0.37284)--(1.90786,0.41945)--(1.91985,0.46606)--(1.93183,0.51266)--(1.94382,0.55927)--(1.95580,0.60587)--(1.96779,0.65248)--(1.97977,0.69908)--(1.99176,0.74569)--(2.00374,0.79229)--(2.01573,0.83890)--(2.02771,0.88550)--(2.03970,0.93211)--(2.05168,0.97872)--(2.06366,1.02532)--(2.07565,1.07193)--(2.08763,1.11853)--(2.09962,1.16514)--(2.11160,1.21174)--(2.12359,1.25835)--(2.12787,1.27500)--(2.13557,1.30495)--(2.14756,1.35156)--(2.15954,1.39817)--(2.17153,1.44477)--(2.18351,1.49138)--(2.19550,1.53798)--(2.20748,1.58459)--(2.21947,1.63119)--(2.23145,1.67780)--(2.23716,1.70000)--(2.24030,1.72440)--(2.24629,1.77101)--(2.25228,1.81762)--(2.25828,1.86422)--(2.26427,1.91083)--(2.27026,1.95743)--(2.27625,2.00404)--(2.28225,2.05064)--(2.28824,2.09725)--(2.29423,2.14385)--(2.30022,2.19046)--(2.30621,2.23706)--(2.31221,2.28367)--(2.31820,2.33028)--(2.32419,2.37688)--(2.33018,2.42349)--(2.33618,2.47009)--(2.34217,2.51670)--(2.34816,2.56330)--(2.35415,2.60991)--(2.36015,2.65651)--(2.36614,2.70312)--(2.37213,2.74973)--(2.37812,2.79633)--(2.38412,2.84294)--(2.39011,2.88954)--(2.39610,2.93615)--(2.40209,2.98275)--(2.40809,3.02936)--(2.41408,3.07596)--(2.42007,3.12257)--(2.42606,3.16918)--(2.43205,3.21578)--(2.43805,3.26239)--(2.44404,3.30899)--(2.45003,3.35560)--(2.45602,3.40220)--(2.46202,3.44881)--(2.46801,3.49541)--(2.47400,3.54202)--(2.47999,3.58863)--(2.48599,3.63523)--(2.49198,3.68184)--(2.49797,3.72844)--(2.50396,3.77505)--(2.50996,3.82165)--(2.51595,3.86826)--(2.52194,3.91486)--(2.52793,3.96147)--(2.53393,4.00807)--(2.53992,4.05468)--(2.54591,4.10129)--(2.54812,4.11846)--(2.55190,4.14789)--(2.55789,4.19450)--(2.56389,4.24110)--(2.56988,4.28771)--(2.57587,4.33431)--(2.58186,4.38092)--(2.58786,4.42752)--(2.59385,4.47413)--(2.59984,4.52074)--(2.60583,4.56734)--(2.61183,4.61395)--(2.61782,4.66055)--(2.62381,4.70716)--(2.62980,4.75376)--(2.63580,4.80037)--(2.64179,4.84697)--(2.64778,4.89358)--(2.65377,4.94019)--(2.65977,4.98679)--(2.66576,5.03340)--(2.67175,5.08000)--(2.67432,5.10000)--(2.64695,5.12661)--(2.59901,5.17321)--(2.55107,5.21982)--(2.50314,5.26642)--(2.45520,5.31303)--(2.40726,5.35963)--(2.35932,5.40624)--(2.31138,5.45285)--(2.26344,5.49945)--(2.21550,5.54606)--(2.16756,5.59266)--(2.11962,5.63927)--(2.07168,5.68587)--(2.02375,5.73248)--(1.97581,5.77908)--(1.92787,5.82569)--(1.87993,5.87230)--(1.83199,5.91890)--(1.80000,5.95000)--(1.78405,5.96551)--(1.73611,6.01211)--(1.68817,6.05872)--(1.64023,6.10532)--(1.59229,6.15193)--(1.54435,6.19853)--(1.49642,6.24514)--(1.44848,6.29175)--(1.40054,6.33835)--(1.35260,6.38496)--(1.30466,6.43156)--(1.25672,6.47817)--(1.20878,6.52477)--(1.16084,6.57138)--(1.11290,6.61798)--(1.06496,6.66459)--(1.01702,6.71119)--(0.96909,6.75780)--(0.92115,6.80441)--(0.87321,6.85101)--(0.82527,6.89762)--(0.77733,6.94422)--(0.72939,6.99083)--(0.68145,7.03743)--(0.63351,7.08404)--(0.58557,7.13064)--(0.53763,7.17725)--(0.48970,7.22386)--(0.44176,7.27046)--(0.39382,7.31707)--(0.34588,7.36367)--(0.29794,7.41028)--(0.25000,7.45688)--(1.80000,7.45688)--cycle;
\draw[edge] (1.80000,0.00000)--(1.81198,0.04661)--(1.82397,0.09321)--(1.83595,0.13982)--(1.84794,0.18642)--(1.85992,0.23303)--(1.87191,0.27963)--(1.88389,0.32624)--(1.89588,0.37284)--(1.90786,0.41945)--(1.91985,0.46606)--(1.93183,0.51266)--(1.94382,0.55927)--(1.95580,0.60587)--(1.96779,0.65248)--(1.97977,0.69908)--(1.99176,0.74569)--(2.00374,0.79229)--(2.01573,0.83890)--(2.02771,0.88550)--(2.03970,0.93211)--(2.05168,0.97872)--(2.06366,1.02532)--(2.07565,1.07193)--(2.08763,1.11853)--(2.09962,1.16514)--(2.11160,1.21174)--(2.12359,1.25835)--(2.12787,1.27500)--(2.13557,1.30495)--(2.14756,1.35156)--(2.15954,1.39817)--(2.17153,1.44477)--(2.18351,1.49138)--(2.19550,1.53798)--(2.20748,1.58459)--(2.21947,1.63119)--(2.23145,1.67780)--(2.23716,1.70000)--(2.24030,1.72440)--(2.24629,1.77101)--(2.25228,1.81762)--(2.25828,1.86422)--(2.26427,1.91083)--(2.27026,1.95743)--(2.27625,2.00404)--(2.28225,2.05064)--(2.28824,2.09725)--(2.29423,2.14385)--(2.30022,2.19046)--(2.30621,2.23706)--(2.31221,2.28367)--(2.31820,2.33028)--(2.32419,2.37688)--(2.33018,2.42349)--(2.33618,2.47009)--(2.34217,2.51670)--(2.34816,2.56330)--(2.35415,2.60991)--(2.36015,2.65651)--(2.36614,2.70312)--(2.37213,2.74973)--(2.37812,2.79633)--(2.38412,2.84294)--(2.39011,2.88954)--(2.39610,2.93615)--(2.40209,2.98275)--(2.40809,3.02936)--(2.41408,3.07596)--(2.42007,3.12257)--(2.42606,3.16918)--(2.43205,3.21578)--(2.43805,3.26239)--(2.44404,3.30899)--(2.45003,3.35560)--(2.45602,3.40220)--(2.46202,3.44881)--(2.46801,3.49541)--(2.47400,3.54202)--(2.47999,3.58863)--(2.48599,3.63523)--(2.49198,3.68184)--(2.49797,3.72844)--(2.50396,3.77505)--(2.50996,3.82165)--(2.51595,3.86826)--(2.52194,3.91486)--(2.52793,3.96147)--(2.53393,4.00807)--(2.53992,4.05468)--(2.54591,4.10129)--(2.54812,4.11846)--(2.55190,4.14789)--(2.55789,4.19450)--(2.56389,4.24110)--(2.56988,4.28771)--(2.57587,4.33431)--(2.58186,4.38092)--(2.58786,4.42752)--(2.59385,4.47413)--(2.59984,4.52074)--(2.60583,4.56734)--(2.61183,4.61395)--(2.61782,4.66055)--(2.62381,4.70716)--(2.62980,4.75376)--(2.63580,4.80037)--(2.64179,4.84697)--(2.64778,4.89358)--(2.65377,4.94019)--(2.65977,4.98679)--(2.66576,5.03340)--(2.67175,5.08000)--(2.67432,5.10000)--(2.64695,5.12661)--(2.59901,5.17321)--(2.55107,5.21982)--(2.50314,5.26642)--(2.45520,5.31303)--(2.40726,5.35963)--(2.35932,5.40624)--(2.31138,5.45285)--(2.26344,5.49945)--(2.21550,5.54606)--(2.16756,5.59266)--(2.11962,5.63927)--(2.07168,5.68587)--(2.02375,5.73248)--(1.97581,5.77908)--(1.92787,5.82569)--(1.87993,5.87230)--(1.83199,5.91890)--(1.80000,5.95000)--(1.78405,5.96551)--(1.73611,6.01211)--(1.68817,6.05872)--(1.64023,6.10532)--(1.59229,6.15193)--(1.54435,6.19853)--(1.49642,6.24514)--(1.44848,6.29175)--(1.40054,6.33835)--(1.35260,6.38496)--(1.30466,6.43156)--(1.25672,6.47817)--(1.20878,6.52477)--(1.16084,6.57138)--(1.11290,6.61798)--(1.06496,6.66459)--(1.01702,6.71119)--(0.96909,6.75780)--(0.92115,6.80441)--(0.87321,6.85101)--(0.82527,6.89762)--(0.77733,6.94422)--(0.72939,6.99083)--(0.68145,7.03743)--(0.63351,7.08404)--(0.58557,7.13064)--(0.53763,7.17725)--(0.48970,7.22386)--(0.44176,7.27046)--(0.39382,7.31707)--(0.34588,7.36367)--(0.29794,7.41028)--(0.25000,7.45688);
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (1.80000,0.00000) {$0$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (2.23716,1.70000) {$10.6667$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (2.67432,5.10000) {$21.3333$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (0.25000,7.45688) {$-37.8198$};
\node[above] at (5.70000,-0.20000) {$Q\ (\mathrm{kN/m})$};
\draw[line width=1.1pt] (5.70000,0.00000)--(5.70000,7.45688);
\fill[black!9] (5.70000,0.00000)--(5.70000,0.00000)--(5.70027,0.04661)--(5.70109,0.09321)--(5.70244,0.13982)--(5.70434,0.18642)--(5.70678,0.23303)--(5.70977,0.27963)--(5.71329,0.32624)--(5.71736,0.37284)--(5.72197,0.41945)--(5.72713,0.46606)--(5.73282,0.51266)--(5.73906,0.55927)--(5.74584,0.60587)--(5.75317,0.65248)--(5.76103,0.69908)--(5.76944,0.74569)--(5.77839,0.79229)--(5.78789,0.83890)--(5.79792,0.88550)--(5.80850,0.93211)--(5.81962,0.97872)--(5.83129,1.02532)--(5.84349,1.07193)--(5.85624,1.11853)--(5.86953,1.16514)--(5.88337,1.21174)--(5.89775,1.25835)--(5.90301,1.27500)--(4.15000,1.27500)--(4.15965,1.30495)--(4.17511,1.35156)--(4.19112,1.39817)--(4.20766,1.44477)--(4.22475,1.49138)--(4.24238,1.53798)--(4.26056,1.58459)--(4.27927,1.63119)--(4.29853,1.67780)--(4.30790,1.70000)--(4.31830,1.72440)--(4.33837,1.77101)--(4.35870,1.81762)--(4.37931,1.86422)--(4.40019,1.91083)--(4.42134,1.95743)--(4.44277,2.00404)--(4.46446,2.05064)--(4.48643,2.09725)--(4.50866,2.14385)--(4.53117,2.19046)--(4.55395,2.23706)--(4.57700,2.28367)--(4.60032,2.33028)--(4.62391,2.37688)--(4.64778,2.42349)--(4.67191,2.47009)--(4.69632,2.51670)--(4.72100,2.56330)--(4.74595,2.60991)--(4.77117,2.65651)--(4.79666,2.70312)--(4.82242,2.74973)--(4.84846,2.79633)--(4.87476,2.84294)--(4.90134,2.88954)--(4.92819,2.93615)--(4.95531,2.98275)--(4.98270,3.02936)--(5.01036,3.07596)--(5.03829,3.12257)--(5.06649,3.16918)--(5.09497,3.21578)--(5.12372,3.26239)--(5.15273,3.30899)--(5.18202,3.35560)--(5.21158,3.40220)--(5.24142,3.44881)--(5.27152,3.49541)--(5.30189,3.54202)--(5.33254,3.58863)--(5.36346,3.63523)--(5.39464,3.68184)--(5.42610,3.72844)--(5.45783,3.77505)--(5.48984,3.82165)--(5.52211,3.86826)--(5.55465,3.91486)--(5.58747,3.96147)--(5.62056,4.00807)--(5.65391,4.05468)--(5.68754,4.10129)--(5.70000,4.11846)--(5.72144,4.14789)--(5.75561,4.19450)--(5.79006,4.24110)--(5.82477,4.28771)--(5.85976,4.33431)--(5.89501,4.38092)--(5.93054,4.42752)--(5.96634,4.47413)--(6.00241,4.52074)--(6.03875,4.56734)--(6.07537,4.61395)--(6.11225,4.66055)--(6.14941,4.70716)--(6.18683,4.75376)--(6.22453,4.80037)--(6.26250,4.84697)--(6.30074,4.89358)--(6.33925,4.94019)--(6.37804,4.98679)--(6.41709,5.03340)--(6.45642,5.08000)--(6.47338,5.10000)--(6.49562,5.12661)--(6.53287,5.17321)--(6.56795,5.21982)--(6.60087,5.26642)--(6.63161,5.31303)--(6.66019,5.35963)--(6.68659,5.40624)--(6.71082,5.45285)--(6.73289,5.49945)--(6.75278,5.54606)--(6.77050,5.59266)--(6.78606,5.63927)--(6.79944,5.68587)--(6.81065,5.73248)--(6.81970,5.77908)--(6.82657,5.82569)--(6.83127,5.87230)--(6.83381,5.91890)--(6.83429,5.95000)--(6.83417,5.96551)--(6.83236,6.01211)--(6.82838,6.05872)--(6.82224,6.10532)--(6.81392,6.15193)--(6.80343,6.19853)--(6.79078,6.24514)--(6.77595,6.29175)--(6.75895,6.33835)--(6.73978,6.38496)--(6.71845,6.43156)--(6.69494,6.47817)--(6.66926,6.52477)--(6.64141,6.57138)--(6.61140,6.61798)--(6.57921,6.66459)--(6.54485,6.71119)--(6.50832,6.75780)--(6.46962,6.80441)--(6.42876,6.85101)--(6.38572,6.89762)--(6.34051,6.94422)--(6.29313,6.99083)--(6.24358,7.03743)--(6.19187,7.08404)--(6.13798,7.13064)--(6.08192,7.17725)--(6.02369,7.22386)--(5.96329,7.27046)--(5.90073,7.31707)--(5.83599,7.36367)--(5.76908,7.41028)--(5.70000,7.45688)--(5.70000,7.45688)--cycle;
\draw[edge] (5.70000,0.00000)--(5.70027,0.04661)--(5.70109,0.09321)--(5.70244,0.13982)--(5.70434,0.18642)--(5.70678,0.23303)--(5.70977,0.27963)--(5.71329,0.32624)--(5.71736,0.37284)--(5.72197,0.41945)--(5.72713,0.46606)--(5.73282,0.51266)--(5.73906,0.55927)--(5.74584,0.60587)--(5.75317,0.65248)--(5.76103,0.69908)--(5.76944,0.74569)--(5.77839,0.79229)--(5.78789,0.83890)--(5.79792,0.88550)--(5.80850,0.93211)--(5.81962,0.97872)--(5.83129,1.02532)--(5.84349,1.07193)--(5.85624,1.11853)--(5.86953,1.16514)--(5.88337,1.21174)--(5.89775,1.25835)--(5.90301,1.27500)--(4.15000,1.27500)--(4.15965,1.30495)--(4.17511,1.35156)--(4.19112,1.39817)--(4.20766,1.44477)--(4.22475,1.49138)--(4.24238,1.53798)--(4.26056,1.58459)--(4.27927,1.63119)--(4.29853,1.67780)--(4.30790,1.70000)--(4.31830,1.72440)--(4.33837,1.77101)--(4.35870,1.81762)--(4.37931,1.86422)--(4.40019,1.91083)--(4.42134,1.95743)--(4.44277,2.00404)--(4.46446,2.05064)--(4.48643,2.09725)--(4.50866,2.14385)--(4.53117,2.19046)--(4.55395,2.23706)--(4.57700,2.28367)--(4.60032,2.33028)--(4.62391,2.37688)--(4.64778,2.42349)--(4.67191,2.47009)--(4.69632,2.51670)--(4.72100,2.56330)--(4.74595,2.60991)--(4.77117,2.65651)--(4.79666,2.70312)--(4.82242,2.74973)--(4.84846,2.79633)--(4.87476,2.84294)--(4.90134,2.88954)--(4.92819,2.93615)--(4.95531,2.98275)--(4.98270,3.02936)--(5.01036,3.07596)--(5.03829,3.12257)--(5.06649,3.16918)--(5.09497,3.21578)--(5.12372,3.26239)--(5.15273,3.30899)--(5.18202,3.35560)--(5.21158,3.40220)--(5.24142,3.44881)--(5.27152,3.49541)--(5.30189,3.54202)--(5.33254,3.58863)--(5.36346,3.63523)--(5.39464,3.68184)--(5.42610,3.72844)--(5.45783,3.77505)--(5.48984,3.82165)--(5.52211,3.86826)--(5.55465,3.91486)--(5.58747,3.96147)--(5.62056,4.00807)--(5.65391,4.05468)--(5.68754,4.10129)--(5.70000,4.11846)--(5.72144,4.14789)--(5.75561,4.19450)--(5.79006,4.24110)--(5.82477,4.28771)--(5.85976,4.33431)--(5.89501,4.38092)--(5.93054,4.42752)--(5.96634,4.47413)--(6.00241,4.52074)--(6.03875,4.56734)--(6.07537,4.61395)--(6.11225,4.66055)--(6.14941,4.70716)--(6.18683,4.75376)--(6.22453,4.80037)--(6.26250,4.84697)--(6.30074,4.89358)--(6.33925,4.94019)--(6.37804,4.98679)--(6.41709,5.03340)--(6.45642,5.08000)--(6.47338,5.10000)--(6.49562,5.12661)--(6.53287,5.17321)--(6.56795,5.21982)--(6.60087,5.26642)--(6.63161,5.31303)--(6.66019,5.35963)--(6.68659,5.40624)--(6.71082,5.45285)--(6.73289,5.49945)--(6.75278,5.54606)--(6.77050,5.59266)--(6.78606,5.63927)--(6.79944,5.68587)--(6.81065,5.73248)--(6.81970,5.77908)--(6.82657,5.82569)--(6.83127,5.87230)--(6.83381,5.91890)--(6.83429,5.95000)--(6.83417,5.96551)--(6.83236,6.01211)--(6.82838,6.05872)--(6.82224,6.10532)--(6.81392,6.15193)--(6.80343,6.19853)--(6.79078,6.24514)--(6.77595,6.29175)--(6.75895,6.33835)--(6.73978,6.38496)--(6.71845,6.43156)--(6.69494,6.47817)--(6.66926,6.52477)--(6.64141,6.57138)--(6.61140,6.61798)--(6.57921,6.66459)--(6.54485,6.71119)--(6.50832,6.75780)--(6.46962,6.80441)--(6.42876,6.85101)--(6.38572,6.89762)--(6.34051,6.94422)--(6.29313,6.99083)--(6.24358,7.03743)--(6.19187,7.08404)--(6.13798,7.13064)--(6.08192,7.17725)--(6.02369,7.22386)--(5.96329,7.27046)--(5.90073,7.31707)--(5.83599,7.36367)--(5.76908,7.41028)--(5.70000,7.45688);
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (4.15000,1.27500) {$-45.8098$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (5.70000,4.11846) {$0$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (5.70000,7.45688) {$0$};
\node[above right,font=\scriptsize,fill=white,inner sep=1pt] at (5.90301,1.27500) {$6$};
\node[above] at (9.60000,-0.20000) {$M\ (\mathrm{kNm/m})$};
\draw[line width=1.1pt] (9.60000,0.00000)--(9.60000,7.45688);
\fill[black!9] (9.60000,0.00000)--(9.60000,0.00000)--(9.60000,0.04661)--(9.60002,0.09321)--(9.60007,0.13982)--(9.60018,0.18642)--(9.60034,0.23303)--(9.60060,0.27963)--(9.60094,0.32624)--(9.60141,0.37284)--(9.60201,0.41945)--(9.60275,0.46606)--(9.60367,0.51266)--(9.60476,0.55927)--(9.60605,0.60587)--(9.60756,0.65248)--(9.60930,0.69908)--(9.61128,0.74569)--(9.61353,0.79229)--(9.61607,0.83890)--(9.61889,0.88550)--(9.62204,0.93211)--(9.62551,0.97872)--(9.62933,1.02532)--(9.63352,1.07193)--(9.63808,1.11853)--(9.64304,1.16514)--(9.64842,1.21174)--(9.65422,1.25835)--(9.65640,1.27500)--(9.62615,1.30495)--(9.57945,1.35156)--(9.53324,1.39817)--(9.48752,1.44477)--(9.44231,1.49138)--(9.39763,1.53798)--(9.35350,1.58459)--(9.30993,1.63119)--(9.26693,1.67780)--(9.24666,1.70000)--(9.22454,1.72440)--(9.18275,1.77101)--(9.14157,1.81762)--(9.10102,1.86422)--(9.06110,1.91083)--(9.02182,1.95743)--(8.98319,2.00404)--(8.94522,2.05064)--(8.90791,2.09725)--(8.87127,2.14385)--(8.83532,2.19046)--(8.80006,2.23706)--(8.76549,2.28367)--(8.73163,2.33028)--(8.69849,2.37688)--(8.66607,2.42349)--(8.63438,2.47009)--(8.60342,2.51670)--(8.57322,2.56330)--(8.54377,2.60991)--(8.51509,2.65651)--(8.48718,2.70312)--(8.46005,2.74973)--(8.43371,2.79633)--(8.40817,2.84294)--(8.38343,2.88954)--(8.35950,2.93615)--(8.33640,2.98275)--(8.31413,3.02936)--(8.29270,3.07596)--(8.27211,3.12257)--(8.25238,3.16918)--(8.23351,3.21578)--(8.21552,3.26239)--(8.19840,3.30899)--(8.18217,3.35560)--(8.16684,3.40220)--(8.15242,3.44881)--(8.13890,3.49541)--(8.12631,3.54202)--(8.11465,3.58863)--(8.10392,3.63523)--(8.09414,3.68184)--(8.08532,3.72844)--(8.07746,3.77505)--(8.07057,3.82165)--(8.06465,3.86826)--(8.05973,3.91486)--(8.05580,3.96147)--(8.05288,4.00807)--(8.05096,4.05468)--(8.05007,4.10129)--(8.05000,4.11846)--(8.05021,4.14789)--(8.05138,4.19450)--(8.05360,4.24110)--(8.05687,4.28771)--(8.06120,4.33431)--(8.06661,4.38092)--(8.07309,4.42752)--(8.08066,4.47413)--(8.08932,4.52074)--(8.09909,4.56734)--(8.10996,4.61395)--(8.12196,4.66055)--(8.13509,4.70716)--(8.14935,4.75376)--(8.16475,4.80037)--(8.18131,4.84697)--(8.19903,4.89358)--(8.21792,4.94019)--(8.23799,4.98679)--(8.25924,5.03340)--(8.28168,5.08000)--(8.29168,5.10000)--(8.30533,5.12661)--(8.33014,5.17321)--(8.35606,5.21982)--(8.38301,5.26642)--(8.41093,5.31303)--(8.43975,5.35963)--(8.46941,5.40624)--(8.49984,5.45285)--(8.53098,5.49945)--(8.56276,5.54606)--(8.59511,5.59266)--(8.62796,5.63927)--(8.66126,5.68587)--(8.69493,5.73248)--(8.72892,5.77908)--(8.76314,5.82569)--(8.79754,5.87230)--(8.83205,5.91890)--(8.85510,5.95000)--(8.86660,5.96551)--(8.90113,6.01211)--(8.93558,6.05872)--(8.96987,6.10532)--(9.00394,6.15193)--(9.03772,6.19853)--(9.07115,6.24514)--(9.10416,6.29175)--(9.13669,6.33835)--(9.16866,6.38496)--(9.20002,6.43156)--(9.23070,6.47817)--(9.26063,6.52477)--(9.28974,6.57138)--(9.31797,6.61798)--(9.34525,6.66459)--(9.37152,6.71119)--(9.39671,6.75780)--(9.42075,6.80441)--(9.44358,6.85101)--(9.46513,6.89762)--(9.48534,6.94422)--(9.50414,6.99083)--(9.52146,7.03743)--(9.53724,7.08404)--(9.55141,7.13064)--(9.56390,7.17725)--(9.57466,7.22386)--(9.58360,7.27046)--(9.59068,7.31707)--(9.59581,7.36367)--(9.59894,7.41028)--(9.60000,7.45688)--(9.60000,7.45688)--cycle;
\draw[edge] (9.60000,0.00000)--(9.60000,0.04661)--(9.60002,0.09321)--(9.60007,0.13982)--(9.60018,0.18642)--(9.60034,0.23303)--(9.60060,0.27963)--(9.60094,0.32624)--(9.60141,0.37284)--(9.60201,0.41945)--(9.60275,0.46606)--(9.60367,0.51266)--(9.60476,0.55927)--(9.60605,0.60587)--(9.60756,0.65248)--(9.60930,0.69908)--(9.61128,0.74569)--(9.61353,0.79229)--(9.61607,0.83890)--(9.61889,0.88550)--(9.62204,0.93211)--(9.62551,0.97872)--(9.62933,1.02532)--(9.63352,1.07193)--(9.63808,1.11853)--(9.64304,1.16514)--(9.64842,1.21174)--(9.65422,1.25835)--(9.65640,1.27500)--(9.62615,1.30495)--(9.57945,1.35156)--(9.53324,1.39817)--(9.48752,1.44477)--(9.44231,1.49138)--(9.39763,1.53798)--(9.35350,1.58459)--(9.30993,1.63119)--(9.26693,1.67780)--(9.24666,1.70000)--(9.22454,1.72440)--(9.18275,1.77101)--(9.14157,1.81762)--(9.10102,1.86422)--(9.06110,1.91083)--(9.02182,1.95743)--(8.98319,2.00404)--(8.94522,2.05064)--(8.90791,2.09725)--(8.87127,2.14385)--(8.83532,2.19046)--(8.80006,2.23706)--(8.76549,2.28367)--(8.73163,2.33028)--(8.69849,2.37688)--(8.66607,2.42349)--(8.63438,2.47009)--(8.60342,2.51670)--(8.57322,2.56330)--(8.54377,2.60991)--(8.51509,2.65651)--(8.48718,2.70312)--(8.46005,2.74973)--(8.43371,2.79633)--(8.40817,2.84294)--(8.38343,2.88954)--(8.35950,2.93615)--(8.33640,2.98275)--(8.31413,3.02936)--(8.29270,3.07596)--(8.27211,3.12257)--(8.25238,3.16918)--(8.23351,3.21578)--(8.21552,3.26239)--(8.19840,3.30899)--(8.18217,3.35560)--(8.16684,3.40220)--(8.15242,3.44881)--(8.13890,3.49541)--(8.12631,3.54202)--(8.11465,3.58863)--(8.10392,3.63523)--(8.09414,3.68184)--(8.08532,3.72844)--(8.07746,3.77505)--(8.07057,3.82165)--(8.06465,3.86826)--(8.05973,3.91486)--(8.05580,3.96147)--(8.05288,4.00807)--(8.05096,4.05468)--(8.05007,4.10129)--(8.05000,4.11846)--(8.05021,4.14789)--(8.05138,4.19450)--(8.05360,4.24110)--(8.05687,4.28771)--(8.06120,4.33431)--(8.06661,4.38092)--(8.07309,4.42752)--(8.08066,4.47413)--(8.08932,4.52074)--(8.09909,4.56734)--(8.10996,4.61395)--(8.12196,4.66055)--(8.13509,4.70716)--(8.14935,4.75376)--(8.16475,4.80037)--(8.18131,4.84697)--(8.19903,4.89358)--(8.21792,4.94019)--(8.23799,4.98679)--(8.25924,5.03340)--(8.28168,5.08000)--(8.29168,5.10000)--(8.30533,5.12661)--(8.33014,5.17321)--(8.35606,5.21982)--(8.38301,5.26642)--(8.41093,5.31303)--(8.43975,5.35963)--(8.46941,5.40624)--(8.49984,5.45285)--(8.53098,5.49945)--(8.56276,5.54606)--(8.59511,5.59266)--(8.62796,5.63927)--(8.66126,5.68587)--(8.69493,5.73248)--(8.72892,5.77908)--(8.76314,5.82569)--(8.79754,5.87230)--(8.83205,5.91890)--(8.85510,5.95000)--(8.86660,5.96551)--(8.90113,6.01211)--(8.93558,6.05872)--(8.96987,6.10532)--(9.00394,6.15193)--(9.03772,6.19853)--(9.07115,6.24514)--(9.10416,6.29175)--(9.13669,6.33835)--(9.16866,6.38496)--(9.20002,6.43156)--(9.23070,6.47817)--(9.26063,6.52477)--(9.28974,6.57138)--(9.31797,6.61798)--(9.34525,6.66459)--(9.37152,6.71119)--(9.39671,6.75780)--(9.42075,6.80441)--(9.44358,6.85101)--(9.46513,6.89762)--(9.48534,6.94422)--(9.50414,6.99083)--(9.52146,7.03743)--(9.53724,7.08404)--(9.55141,7.13064)--(9.56390,7.17725)--(9.57466,7.22386)--(9.58360,7.27046)--(9.59068,7.31707)--(9.59581,7.36367)--(9.59894,7.41028)--(9.60000,7.45688);
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.60000,0.00000) {$0$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.65640,1.27500) {$3$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (8.05000,4.11846) {$-82.4434$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.60000,7.45688) {$0$};
\draw[guide] (-0.10000,0.00000)--(11.45000,0.00000);
\node[left,font=\scriptsize] at (-0.15000,0.00000) {$0$};
\draw[guide] (-0.10000,1.27500)--(11.45000,1.27500);
\node[left,font=\scriptsize] at (-0.15000,1.27500) {$1.5$};
\draw[guide] (-0.10000,1.70000)--(11.45000,1.70000);
\node[left,font=\scriptsize] at (-0.15000,1.70000) {$2$};
\draw[guide] (-0.10000,5.10000)--(11.45000,5.10000);
\node[left,font=\scriptsize] at (-0.15000,5.10000) {$6$};
\draw[guide] (-0.10000,4.11846)--(11.45000,4.11846);
\node[left,font=\scriptsize] at (-0.15000,4.11846) {$4.8452$};
\draw[guide] (-0.10000,7.45688)--(11.45000,7.45688);
\node[left,font=\scriptsize] at (-0.15000,7.45688) {$8.7728$};
\node[above] at (-0.15000,-0.20000) {$z\ (m)$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.8.** *Biểu đồ áp lực và nội lực của tường cừ. Từ trái sang phải: áp lực ròng $p$ (kPa); lực cắt $Q$ (kN/m); mômen uốn $M$ (kNm/m). Tại cao độ neo/chống, $Q$ gián đoạn một lượng bằng phản lực ngang $F$, còn $M$ liên tục. Các biểu đồ dùng chung trục chiều sâu $z$ (m); tại mũi cừ lý thuyết, $Q=M=0$.*

#### Bước 7. Thiết kế tiết diện thép


$$\boxed{W_{yc}=\frac{1000|M_{max}|}{[\sigma]}}$$


$$W_{yc}=\frac{1000\times82.4434}{210}=\boxed{392.5874\,\mathrm{cm^3/m}}$$


$$\boxed{W_{chon}\ge W_{yc}}$$

Giả sử bảng tra có tiết diện $W=1000$ cm³/m; đây là giá trị minh họa, không gán mã sản phẩm. Kiểm tra $W=1000> 392.5874$.


$$\boxed{\sigma_{thuc}=\frac{1000|M_{max}|}{W_{chon}}}$$


$$\sigma_{thuc}=\frac{1000\times82.4434}{1000}=\boxed{82.4434\,\mathrm{MPa}}$$

Thỏa mãn điều kiện chịu uốn theo ứng suất cho phép.


---

## II. Trường hợp 3.2 – Có phụ tải phân bố đều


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
\fill[black!8] (0,0)--(2.5,0)--(2.5,4.199999999999999)--(0,4.199999999999999)--cycle;
\fill[black!8] (-1.8,4.199999999999999) rectangle (2.5,6.875352766664796);
\draw[edge] (0.00000,0.00000)--(2.50000,0.00000);
\draw[edge] (-1.80000,4.20000)--(2.50000,4.20000);
\draw[line width=2.5pt] (0.00000,0.00000)--(0.00000,6.47535);
\draw[dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,1.40000)--(2.50000,1.40000);
\draw[line width=1.5pt] (0.00000,1.05000)--(2.15000,1.05000);
\draw[line width=2pt] (2.15000,0.87000)--(2.15000,1.23000);
\node[above,fill=white,inner sep=1pt] at (1.10000,1.05000) {$F$};
\node[above] at (-0.85000,1.40000) {MNN};
\node[above] at (-0.85000,4.20000) {DDM};
\node[] at (1.25000,0.37000) {$\gamma$};
\node[] at (1.25000,2.10000) {$\gamma_{sat}$};
\node[] at (1.25000,2.65000) {$\varphi$};
\node[] at (1.25000,4.58000) {$c=0$};
\draw[->,thin] (0.15000,-0.50000)--(0.15000,-0.05000);
\draw[->,thin] (0.42500,-0.50000)--(0.42500,-0.05000);
\draw[->,thin] (0.70000,-0.50000)--(0.70000,-0.05000);
\draw[->,thin] (0.97500,-0.50000)--(0.97500,-0.05000);
\draw[->,thin] (1.25000,-0.50000)--(1.25000,-0.05000);
\draw[->,thin] (1.52500,-0.50000)--(1.52500,-0.05000);
\draw[->,thin] (1.80000,-0.50000)--(1.80000,-0.05000);
\draw[->,thin] (2.07500,-0.50000)--(2.07500,-0.05000);
\draw[->,thin] (2.35000,-0.50000)--(2.35000,-0.05000);
\draw[thin] (0.15000,-0.50000)--(2.35000,-0.50000);
\node[above] at (1.25000,-0.55000) {$q$};
\draw[dim] (-2.15000,0.00000)--(-2.15000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$H$};
\draw[dim] (-2.15000,4.20000)--(-2.15000,6.47535) node[midway,right,fill=white,inner sep=1pt] {$D$};
\draw[dim] (2.75000,0.00000)--(2.75000,1.40000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (2.75000,1.40000)--(2.75000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (-1.35000,0.00000)--(-1.35000,1.05000) node[midway,right,fill=white,inner sep=1pt] {$\ell_1$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,6.47535) {$B$};
\draw[guide] (3.40000,0.00000)--(11.40000,0.00000);
\draw[guide] (3.40000,1.05000)--(11.40000,1.05000);
\draw[guide] (3.40000,1.40000)--(11.40000,1.40000);
\draw[guide] (3.40000,4.20000)--(11.40000,4.20000);
\draw[guide] (3.40000,5.07500)--(11.40000,5.07500);
\draw[guide] (3.40000,6.47535)--(11.40000,6.47535);
\begin{scope}
\clip (7.60000,0.00000)--(7.94000,0.00000)--(8.62000,1.40000)--(9.30000,4.20000)--(7.60000,5.07500)--(7.60000,5.07500)--cycle;
\foreach \j in {2.52500,2.68500,...,9.46000}{\draw[thin,black!75] (\j,0.00000)--({\j+5.07500},5.07500);}
\end{scope}
\draw[edge] (7.60000,0.00000)--(7.94000,0.00000)--(8.62000,1.40000)--(9.30000,4.20000)--(7.60000,5.07500)--(7.60000,5.07500)--cycle;
\begin{scope}
\clip (7.60000,5.07500)--(4.87931,6.47535)--(7.60000,6.47535)--cycle;
\foreach \j in {5.07500,5.22500,...,6.62535}{\draw[thin,black!75] (4.87931,\j)--(7.60000,\j);}
\end{scope}
\draw[edge] (7.60000,5.07500)--(4.87931,6.47535)--(7.60000,6.47535)--cycle;
\draw[line width=1.2pt] (7.60000,0.00000)--(7.60000,6.47535);
\draw[->,line width=1.4pt] (7.60000,1.05000)--(10.40000,1.05000);
\node[above,fill=white,inner sep=1pt] at (9.00000,1.05000) {$F$};
\draw[->,line width=1.4pt] (10.15000,2.76626)--(7.60000,2.76626);
\node[above,fill=white,inner sep=1pt] at (8.87500,2.76626) {$P$};
\draw[->,line width=1.4pt] (5.10000,6.00857)--(7.60000,6.00857);
\node[above,fill=white,inner sep=1pt] at (6.35000,6.00857) {$P_p$};
\draw[dim] (11.00000,2.76626)--(11.00000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\node[above] at (7.60000,0.00000) {$p_{net}$};
\node[right,fill=white,inner sep=1pt] at (8.62000,1.40000) {$\sigma'_1$};
\node[right,fill=white,inner sep=1pt] at (9.30000,4.20000) {$\sigma'_2$};
\node[above right] at (7.94000,0.00000) {$\sigma'_0$};
\node[below] at (4.87931,6.47535) {$-\sigma'_8$};
\node[below] at (7.60000,6.47535) {$B$};
\node[left,fill=white,inner sep=1pt] at (7.60000,1.05000) {$O'$};
\draw[dim] (10.30000,4.20000)--(10.30000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\draw[dim] (10.30000,5.07500)--(10.30000,6.47535) node[midway,right,fill=white,inner sep=1pt] {$L_4$};
\node[right] at (7.60000,5.07500) {$E$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.9.** *Sơ đồ tính toán tường cừ có một tầng neo/chống, có phụ tải phân bố đều. Bên trái: hình học tường cừ, các kích thước và vị trí thanh neo chịu kéo. Bên phải: áp lực ròng, phản lực ngang $F$, hợp lực $P$ với cánh tay đòn $\bar z$ và tam giác sức kháng ròng dưới E. Sơ đồ theo phương pháp gối đỡ đất tự do; hình không theo tỷ lệ chung.*

**Bảng 3.6.** *Ký hiệu và ý nghĩa các đại lượng.*

| Ký hiệu | Ý nghĩa |
|---|---|
| $H=L_1+L_2$ | Chiều sâu hố đào |
| $L_1,L_2$ | Mặt đất–MNN; MNN–ĐĐM |
| $\ell_1$ | Độ sâu đặt neo/chống tính từ mặt đất |
| $D$ | Chiều sâu chôn cừ |
| $F$ | Phản lực ngang neo/chống trên mỗi mét dài tường |
| $P_p$ | Hợp lực sức kháng ròng phía dưới E |
| $L_3,L_4$ | ĐĐM–E; E–B |
| $P,\bar z$ | Hợp lực ACDE và cánh tay đòn tới E |
| $\sigma'_8$ | Độ lớn áp lực ròng tại mũi cừ |

### 2. Trình tự tính toán

#### Bước 1. Tính ứng suất và áp lực ngang


$$\boxed{\gamma'=\gamma_{sat}-\gamma_w}$$


$$\boxed{\begin{aligned}K_a&=\tan^2(45^\circ-\varphi/2)\\K_p&=\tan^2(45^\circ+\varphi/2)=1/K_a\end{aligned}}$$

**HSAT:** Nếu đề cho HSAT để chiết giảm áp lực bị động, tính hệ số thiết kế trước rồi dùng $K_p^*$ thay $K_p$ trong toàn bộ quá trình tính toán. Nếu không cho HSAT này hoặc HSAT = 1, dùng $K_p$ nguyên bản.

$$\boxed{K_p^*=\frac{K_p}{HSAT}}$$


$$\boxed{\begin{aligned}\sigma'_0&=K_a q\\\sigma'_1&=K_a(q+\gamma L_1)\\\sigma'_2&=K_a(q+\gamma L_1+\gamma'L_2)\end{aligned}}$$

Với $x$ là độ sâu tính từ ĐĐM xuống:

$$\boxed{\begin{aligned}p'_a(x)&=\sigma'_2+K_a\gamma'x\\p'_p(x)&=K_p\gamma'x\\p'_{net}(x)&=\sigma'_2-\gamma'(K_p-K_a)x\end{aligned}}$$

#### Bước 2. Quy đổi biểu đồ áp lực thành hợp lực


$$\boxed{L_3=\frac{\sigma'_2}{\gamma'(K_p-K_a)}}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\begin{scope}
\clip (0.00000,0.00000)--(0.56000,0.00000)--(0.56000,1.60000)--(0.00000,1.60000)--cycle;
\foreach \j in {-1.60000,-1.44000,...,0.72000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.60000},1.60000);}
\end{scope}
\draw[edge] (0.00000,0.00000)--(0.56000,0.00000)--(0.56000,1.60000)--(0.00000,1.60000)--cycle;
\node[fill=white,inner sep=1pt] at (0.28000,0.67000) {$P_{1}$};
\draw[->,line width=1.4pt] (5.00000,0.80000)--(3.70000,0.80000);
\node[above,fill=white,inner sep=1pt] at (4.35000,0.80000) {$P_{1}$};
\draw[dim] (5.50000,0.80000)--(5.50000,5.80000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\begin{scope}
\clip (0.56000,0.00000)--(1.68000,1.60000)--(0.56000,1.60000)--cycle;
\foreach \j in {-1.04000,-0.88000,...,1.84000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.60000},1.60000);}
\end{scope}
\draw[edge] (0.56000,0.00000)--(1.68000,1.60000)--(0.56000,1.60000)--cycle;
\node[fill=white,inner sep=1pt] at (0.93333,0.93667) {$P_{2}$};
\draw[->,line width=1.4pt] (5.00000,1.06667)--(3.70000,1.06667);
\node[above,fill=white,inner sep=1pt] at (4.35000,1.06667) {$P_{2}$};
\draw[dim] (6.30000,1.06667)--(6.30000,5.80000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\begin{scope}
\clip (0.00000,1.60000)--(1.68000,1.60000)--(1.68000,4.80000)--(0.00000,4.80000)--cycle;
\foreach \j in {-3.20000,-3.04000,...,1.84000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (0.00000,1.60000)--(1.68000,1.60000)--(1.68000,4.80000)--(0.00000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.84000,3.07000) {$P_{3}$};
\draw[->,line width=1.4pt] (5.00000,3.20000)--(3.70000,3.20000);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.20000) {$P_{3}$};
\draw[dim] (7.10000,3.20000)--(7.10000,5.80000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\begin{scope}
\clip (1.68000,1.60000)--(2.80000,4.80000)--(1.68000,4.80000)--cycle;
\foreach \j in {-1.52000,-1.36000,...,2.96000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (1.68000,1.60000)--(2.80000,4.80000)--(1.68000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (2.05333,3.60333) {$P_{4}$};
\draw[->,line width=1.4pt] (5.00000,3.73333)--(3.70000,3.73333);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.73333) {$P_{4}$};
\draw[dim] (7.90000,3.73333)--(7.90000,5.80000) node[midway,right,fill=white,inner sep=1pt] {$a_4$};
\begin{scope}
\clip (0.00000,4.80000)--(2.80000,4.80000)--(0.00000,5.80000)--cycle;
\foreach \j in {-1.00000,-0.84000,...,2.96000}{\draw[thin,black!75] (\j,4.80000)--({\j+1.00000},5.80000);}
\end{scope}
\draw[edge] (0.00000,4.80000)--(2.80000,4.80000)--(0.00000,5.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.93333,5.00333) {$P_{5}$};
\draw[->,line width=1.4pt] (5.00000,5.13333)--(3.70000,5.13333);
\node[above,fill=white,inner sep=1pt] at (4.35000,5.13333) {$P_{5}$};
\draw[dim] (8.70000,5.13333)--(8.70000,5.80000) node[midway,right,fill=white,inner sep=1pt] {$a_5$};
\draw[line width=1.2pt] (0.00000,0.00000)--(0.00000,5.80000);
\draw[line width=1.2pt] (3.70000,0.00000)--(3.70000,5.80000);
\draw[guide] (-0.65000,0.00000)--(9.70000,0.00000);
\draw[guide] (-0.65000,1.60000)--(9.70000,1.60000);
\draw[guide] (-0.65000,4.80000)--(9.70000,4.80000);
\draw[guide] (-0.65000,5.80000)--(9.70000,5.80000);
\node[right,fill=white,inner sep=1pt] at (1.68000,1.60000) {$\sigma'_1$};
\node[right,fill=white,inner sep=1pt] at (2.80000,4.80000) {$\sigma'_2$};
\node[above right] at (0.56000,0.00000) {$\sigma'_0$};
\draw[dim] (-0.90000,0.00000)--(-0.90000,1.60000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.90000,1.60000)--(-0.90000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (-0.90000,4.80000)--(-0.90000,5.80000) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\node[below] at (0.00000,5.80000) {$E$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.10.** *Quy đổi biểu đồ áp lực thành hợp lực. Bên trái: phân chia diện tích áp lực dương thành 5 thành phần. Bên phải: các lực $P_i$ và cánh tay đòn $a_i$ đo đến điểm E.*

**Bảng 3.7.** *Hợp lực thành phần và cánh tay đòn.*

| Hình | Hợp lực thành phần | Cánh tay đòn |
|---|---|---|
| Chữ nhật 1 | $P_1=\sigma'_0 L_1$ | $a_1=L_1/2+L_2+L_3$ |
| Tam giác 2 | $P_2=\frac{(\sigma'_1-\sigma'_0)L_1}{2}$ | $a_2=L_1/3+L_2+L_3$ |
| Chữ nhật 3 | $P_3=\sigma'_1 L_2$ | $a_3=L_2/2+L_3$ |
| Tam giác 4 | $P_4=\frac{(\sigma'_2-\sigma'_1)L_2}{2}$ | $a_4=L_2/3+L_3$ |
| Tam giác 5 | $P_5=\frac{\sigma'_2 L_3}{2}$ | $a_5=2L_3/3$ |


$$\boxed{\begin{aligned}P&=\sum_iP_i\\\bar z&=\frac{\sum_iP_i a_i}{P}\end{aligned}}$$

#### Bước 3. Giải phương trình tìm $L_4$

Khi neo ở trên MNN, $\ell_2=L_1-\ell_1$.


$$\boxed{\begin{aligned}L_4^3+1.5L_4^2(L_1+L_2+L_3-\ell_1)&\\-\frac{3P[L_1+L_2+L_3-(\bar z+\ell_1)]}{\gamma'(K_p-K_a)}&=0\end{aligned}}$$

Chọn nghiệm thực dương phù hợp.

#### Bước 4. Thiết kế chiều sâu chôn cừ


$$\boxed{\begin{aligned}D_{lt}&=L_3+L_4\\D_{tk}&=HSAT_D D_{lt}\\L_{cu}&=L_1+L_2+D_{tk}\end{aligned}}$$

Hệ số gia tăng lấy theo đề (thường 1.3–1.4).


$$\boxed{\sigma'_8=\gamma'(K_p-K_a)L_4}$$

#### Bước 5. Tính phản lực ngang và lực dọc thanh neo/chống


$$\boxed{P_p=\frac12\gamma'(K_p-K_a)L_4^2}$$


$$\boxed{F=P-P_p}$$


$$\boxed{N=Fs,\qquad N_{tk}=HSAT_N Fs}$$

$F$ (kN/m) là phản lực ngang trên mỗi mét dài tường; $s$ (m) là khoảng cách giữa các thanh neo hoặc thanh chống dọc theo tường; $N$ (kN) là lực dọc trong một thanh. Với thanh ngang, $N=Fs$: thanh neo chịu kéo, thanh chống chịu nén.

Nếu thanh neo nghiêng góc $\alpha$ so với phương ngang và $F$ vẫn là thành phần phản lực ngang yêu cầu:

$$\boxed{N=\frac{Fs}{\cos\alpha},\qquad N_{tk}=HSAT_N\frac{Fs}{\cos\alpha}}$$

Công thức trên chỉ quy đổi thành phần ngang sang lực dọc thanh neo. Thành phần đứng $N\sin\alpha$ và ảnh hưởng của nó đến tường, liên kết, nền đất cần được xét riêng nếu đề yêu cầu. Trình tự tính tường cừ trong tài liệu này giả thiết hệ neo/chống ngang.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!15] (0,0) rectangle (8,.4);
\fill[black!15] (0,3) rectangle (8,3.4);
\foreach \x in {1,4,7}{\draw[line width=3pt] (\x,.4)--(\x,3);\draw[->] (\x,.7)--(\x,1.45);\draw[->] (\x,2.7)--(\x,1.95);}
\draw[dim] (1,-.35)--(4,-.35) node[midway,above] {$s$};
\draw[dim] (4,-.35)--(7,-.35) node[midway,above] {$s$};
\node[right] at (4,1.7) {$N$};
\node at (4,3.8) {PLAN};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.11.** *Mặt bằng bố trí hệ thanh chống ngang. Các thanh chống nối hai tường cừ đối diện, bố trí cách nhau một khoảng $s$; $N$ là lực dọc trong một thanh chống.*

#### Bước 6. Tính nội lực và mômen lớn nhất

**Tìm vị trí $Q=0$.** Chọn chiều sâu $z$ tính từ mặt đất. Với mặt cắt dưới cao độ neo/chống: 

$$\boxed{Q(z)=\sum_i P_i(z)-F}$$


$$\boxed{M(z)=\sum_i P_i(z)a_i(z)-F(z-\ell_1)}$$

Các hợp lực lấy phần biểu đồ phía trên mặt cắt, mang dấu áp lực tương ứng. Trên cao độ neo/chống bỏ số hạng $F$.

**Trường hợp mặt cắt nằm giữa MNN và ĐĐM, dưới cao độ neo/chống** ($L_1\le z\le L_1+L_2$, $z\ge\ell_1$):

$$\boxed{\begin{aligned}Q(z)&=\frac{(\sigma'_0+\sigma'_1)L_1}{2}\\&+\sigma'_1(z-L_1)+\frac{K_a\gamma'(z-L_1)^2}{2}-F=0\end{aligned}}$$


$$\boxed{\begin{aligned}M(z)&=\sigma'_0 L_1(z-L_1/2)\\&+\frac{(\sigma'_1-\sigma'_0)L_1}{2}(z-2L_1/3)\\&+\frac{\sigma'_1(z-L_1)^2}{2}+\frac{K_a\gamma'(z-L_1)^3}{6}\\&-F(z-\ell_1)\end{aligned}}$$

**Vẽ biểu đồ nội lực từng đoạn** (nếu đề yêu cầu): với $t$ tính từ đầu đoạn, $p(t)=p_i+mt$.

$$\boxed{\begin{aligned}Q(t)&=Q_i+p_it+mt^2/2\\M(t)&=M_i+Q_it+p_it^2/2+mt^3/6\end{aligned}}$$

Tách đoạn tại vị trí neo/chống: $Q(\ell_1^+)=Q(\ell_1^-)-F$, $M$ liên tục. Tại đỉnh tự do $Q=M=0$.

**Bảng 3.8.** *Thông số áp lực dùng để xác định nội lực từng đoạn.*

| Đoạn | $p_i$ | $m$ | Chiều dài |
|---|---|---|---|
| MĐ – MNN | $K_aq$ | $K_a\gamma$ | $L_1$ |
| MNN – ĐĐM | $\sigma'_1$ | $K_a\gamma'$ | $L_2$ |
| ĐĐM – E | $\sigma'_2$ | $-\gamma'(K_p-K_a)$ | $L_3$ |
| E – B | $0$ | $-\gamma'(K_p-K_a)$ | $L_4$ |

Nếu neo/chống nằm trong một đoạn, tách đoạn đó tại cao độ neo/chống, cập nhật $p_i$ tại điểm tách. Lấy $Q_i,M_i$ từ cuối đoạn trước. So sánh trị tuyệt đối $M$ tại các nghiệm $Q=0$, tại cao độ neo/chống và các điểm biên để chọn $|M_{max}|$.

#### Bước 7. Thiết kế tiết diện

**Cừ thép Larssen** (tính trên 1 m dài tường):

$$\boxed{W_{yc}=\frac{1000|M_{max}|}{[\sigma]}}$$


$$\boxed{W_{chon}\ge W_{yc}}$$


$$\boxed{\sigma_{thuc}=\frac{1000|M_{max}|}{W_{chon}}\le[\sigma]}$$

$M$ tính bằng kNm/m, $W$ bằng cm³/m, ứng suất bằng MPa.

**Tường BTCT**:


$$\boxed{\begin{aligned}h_0&=h-a\\\alpha_m&=\frac{|M|}{R_bbh_0^2}\\\xi&=1-\sqrt{1-2\alpha_m}\\A_s&=\frac{\xi R_bbh_0}{R_s}\end{aligned}}$$


$$\boxed{A_s\approx\frac{|M|}{0.9R_sh_0}}$$


$$\boxed{s\le\frac{1000\pi\phi^2}{4A_s}}$$

Dùng N–mm–MPa, $b=1000$ mm; $a$ là khoảng cách từ mép chịu kéo đến trọng tâm thép. Kiểm tra điều kiện chịu uốn đơn và cấu tạo theo đề.

### 3. Ví dụ 3.2 – Có phụ tải phân bố đều

Thêm $q=16$ kPa vào ví dụ không phụ tải. Tính trên 1 m dài tường; áp lực nước hai bên cân bằng.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0)--(2.5,0)--(2.5,4.199999999999999)--(0,4.199999999999999)--cycle;
\fill[black!8] (-1.8,4.199999999999999) rectangle (2.5,6.875352766664796);
\draw[edge] (0.00000,0.00000)--(2.50000,0.00000);
\draw[edge] (-1.80000,4.20000)--(2.50000,4.20000);
\draw[line width=2.5pt] (0.00000,0.00000)--(0.00000,6.47535);
\draw[dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,1.40000)--(2.50000,1.40000);
% Compression strut in excavation; broken end indicates continuation.
\fill[black!12] (-1.18,.96) rectangle (0,1.14);
\draw[edge] (-1.18,.96)--(0,.96) (-1.18,1.14)--(0,1.14);
\draw[white,line width=2.5pt] (-1.10,.92)--(-1.17,1.05)--(-1.10,1.18);
\draw[thin] (-1.10,.92)--(-1.17,1.05)--(-1.10,1.18);
\node[above,fill=white,inner sep=1pt] at (-.55,.96) {$N$};
\node[below] at (-0.85000,1.40000) {MNN};
\node[above] at (-0.85000,4.20000) {DDM};
\node[] at (1.25000,0.37000) {$\gamma=16$};
\node[] at (1.25000,2.10000) {$\gamma_{sat}=18$};
\node[] at (1.25000,2.65000) {$\varphi=30^\circ$};
\node[] at (1.25000,4.58000) {$c=0$};
\draw[->,thin] (0.15000,-0.50000)--(0.15000,-0.05000);
\draw[->,thin] (0.42500,-0.50000)--(0.42500,-0.05000);
\draw[->,thin] (0.70000,-0.50000)--(0.70000,-0.05000);
\draw[->,thin] (0.97500,-0.50000)--(0.97500,-0.05000);
\draw[->,thin] (1.25000,-0.50000)--(1.25000,-0.05000);
\draw[->,thin] (1.52500,-0.50000)--(1.52500,-0.05000);
\draw[->,thin] (1.80000,-0.50000)--(1.80000,-0.05000);
\draw[->,thin] (2.07500,-0.50000)--(2.07500,-0.05000);
\draw[->,thin] (2.35000,-0.50000)--(2.35000,-0.05000);
\draw[thin] (0.15000,-0.50000)--(2.35000,-0.50000);
\node[above] at (1.25000,-0.55000) {$q=16$};
\draw[dim] (-2.15000,0.00000)--(-2.15000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$H=6$};
\draw[dim] (-2.15000,4.20000)--(-2.15000,6.47535) node[midway,right,fill=white,inner sep=1pt] {$D=?$};
\draw[dim] (2.75000,0.00000)--(2.75000,1.40000) node[midway,right,fill=white,inner sep=1pt] {$L_1=2$};
\draw[dim] (2.75000,1.40000)--(2.75000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$L_2=4$};
\draw[dim] (-1.35000,0.00000)--(-1.35000,1.05000) node[midway,right,fill=white,inner sep=1pt] {$\ell_1=1.5$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,6.47535) {$B$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.12.** *Sơ đồ hình học và thông số của bài toán có phụ tải phân bố đều. Các kích thước hố đào, cao độ thanh chống, mực nước ngầm và chỉ tiêu cơ lý của đất. Thanh chống chịu nén nằm bên trái tường, nét gãy biểu thị phần tiếp tục đến gối đỡ đối diện. Chiều sâu chôn cừ cần xác định; dung trọng tính bằng kN/m³, các đại lượng ứng suất tính bằng kPa.*

**Bảng 3.9.** *Thông số đầu vào của bài toán.*

| Thông số | Giá trị |
|---|---|
| $L_1,L_2,H$ | 2; 4; 6 m |
| $\ell_1$ | 1.5 m |
| $\gamma,\gamma_{sat},\gamma_w$ | 16; 18; 10 kN/m³ |
| $\varphi$ của cát | 30° |
| $q$ | 16 kPa |
| HSAT chiết giảm bị động | 1 |
| $HSAT_D$ (giả định) | 1.3 |
| $s,HSAT_N$ | 3 m; 1.25 |
| $[\sigma]$ | 210 MPa |

Yêu cầu: tìm chiều sâu chôn cừ, phản lực ngang $F$, lực một thanh chống, mômen lớn nhất và chọn tiết diện thép.

#### Bài giải

#### Bước 1. Tính ứng suất và áp lực ngang


$$\boxed{\gamma'=\gamma_{sat}-\gamma_w}$$


$$\gamma'=18-10=\boxed{8\,\mathrm{kN/m^3}}$$


$$\boxed{\begin{aligned}K_a&=\tan^2(45^\circ-\varphi/2)\\K_p&=1/K_a\end{aligned}}$$


$$\begin{aligned}K_a&=\tan^2(45^\circ-30^\circ/2)=\boxed{0.3333}\\K_p&=1/0.3333\approx\boxed{3}\end{aligned}$$


$$\boxed{\sigma'_0=K_aq}$$


$$\sigma'_0=0.3333\times16=\boxed{5.3333\,\mathrm{kPa}}$$


$$\boxed{\begin{aligned}\sigma'_1&=K_a(q+\gamma L_1)\\\sigma'_2&=K_a(q+\gamma L_1+\gamma'L_2)\end{aligned}}$$


$$\begin{aligned}\sigma'_1&=0.3333(16+16\times2)=\boxed{16}\\\sigma'_2&=0.3333(16+16\times2+8\times4)=\boxed{26.6667}\end{aligned}$$

Đơn vị áp lực: kPa. Các phép tính sử dụng số chưa làm tròn.

#### Bước 2. Tính hợp lực và cánh tay đòn


$$\boxed{L_3=\frac{\sigma'_2}{\gamma'(K_p-K_a)}}$$


$$L_3=\frac{26.6667}{8(3-0.3333)}=\boxed{1.25\,\mathrm m}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\begin{scope}
\clip (0.00000,0.00000)--(0.56000,0.00000)--(0.56000,1.60000)--(0.00000,1.60000)--cycle;
\foreach \j in {-1.60000,-1.44000,...,0.72000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.60000},1.60000);}
\end{scope}
\draw[edge] (0.00000,0.00000)--(0.56000,0.00000)--(0.56000,1.60000)--(0.00000,1.60000)--cycle;
\node[fill=white,inner sep=1pt] at (0.28000,0.67000) {$P_{1}$};
\draw[->,line width=1.4pt] (5.00000,0.80000)--(3.70000,0.80000);
\node[above,fill=white,inner sep=1pt] at (4.35000,0.80000) {$P_{1}$};
\draw[dim] (5.50000,0.80000)--(5.50000,5.80000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\begin{scope}
\clip (0.56000,0.00000)--(1.68000,1.60000)--(0.56000,1.60000)--cycle;
\foreach \j in {-1.04000,-0.88000,...,1.84000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.60000},1.60000);}
\end{scope}
\draw[edge] (0.56000,0.00000)--(1.68000,1.60000)--(0.56000,1.60000)--cycle;
\node[fill=white,inner sep=1pt] at (0.93333,0.93667) {$P_{2}$};
\draw[->,line width=1.4pt] (5.00000,1.06667)--(3.70000,1.06667);
\node[above,fill=white,inner sep=1pt] at (4.35000,1.06667) {$P_{2}$};
\draw[dim] (6.30000,1.06667)--(6.30000,5.80000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\begin{scope}
\clip (0.00000,1.60000)--(1.68000,1.60000)--(1.68000,4.80000)--(0.00000,4.80000)--cycle;
\foreach \j in {-3.20000,-3.04000,...,1.84000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (0.00000,1.60000)--(1.68000,1.60000)--(1.68000,4.80000)--(0.00000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.84000,3.07000) {$P_{3}$};
\draw[->,line width=1.4pt] (5.00000,3.20000)--(3.70000,3.20000);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.20000) {$P_{3}$};
\draw[dim] (7.10000,3.20000)--(7.10000,5.80000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\begin{scope}
\clip (1.68000,1.60000)--(2.80000,4.80000)--(1.68000,4.80000)--cycle;
\foreach \j in {-1.52000,-1.36000,...,2.96000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (1.68000,1.60000)--(2.80000,4.80000)--(1.68000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (2.05333,3.60333) {$P_{4}$};
\draw[->,line width=1.4pt] (5.00000,3.73333)--(3.70000,3.73333);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.73333) {$P_{4}$};
\draw[dim] (7.90000,3.73333)--(7.90000,5.80000) node[midway,right,fill=white,inner sep=1pt] {$a_4$};
\begin{scope}
\clip (0.00000,4.80000)--(2.80000,4.80000)--(0.00000,5.80000)--cycle;
\foreach \j in {-1.00000,-0.84000,...,2.96000}{\draw[thin,black!75] (\j,4.80000)--({\j+1.00000},5.80000);}
\end{scope}
\draw[edge] (0.00000,4.80000)--(2.80000,4.80000)--(0.00000,5.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.93333,5.00333) {$P_{5}$};
\draw[->,line width=1.4pt] (5.00000,5.13333)--(3.70000,5.13333);
\node[above,fill=white,inner sep=1pt] at (4.35000,5.13333) {$P_{5}$};
\draw[dim] (8.70000,5.13333)--(8.70000,5.80000) node[midway,right,fill=white,inner sep=1pt] {$a_5$};
\draw[line width=1.2pt] (0.00000,0.00000)--(0.00000,5.80000);
\draw[line width=1.2pt] (3.70000,0.00000)--(3.70000,5.80000);
\draw[guide] (-0.65000,0.00000)--(9.70000,0.00000);
\draw[guide] (-0.65000,1.60000)--(9.70000,1.60000);
\draw[guide] (-0.65000,4.80000)--(9.70000,4.80000);
\draw[guide] (-0.65000,5.80000)--(9.70000,5.80000);
\node[right,fill=white,inner sep=1pt] at (1.68000,1.60000) {$16$};
\node[right,fill=white,inner sep=1pt] at (2.80000,4.80000) {$26.6667$};
\node[above right] at (0.56000,0.00000) {$5.3333$};
\draw[dim] (-0.90000,0.00000)--(-0.90000,1.60000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.90000,1.60000)--(-0.90000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (-0.90000,4.80000)--(-0.90000,5.80000) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\node[below] at (0.00000,5.80000) {$E$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.13.** *Phân chia biểu đồ áp lực trong ví dụ. Bên trái: biểu đồ áp lực (kPa) được chia thành 5 phần. Bên phải: các hợp lực $P_i$ và cánh tay đòn tương ứng đến điểm E.*

$$\boxed{\begin{aligned}P_1&=\sigma'_0 L_1\\P_2&=\frac{(\sigma'_1-\sigma'_0)L_1}{2}\\P_3&=\sigma'_1 L_2\\P_4&=\frac{(\sigma'_2-\sigma'_1)L_2}{2}\\P_5&=\frac{\sigma'_2 L_3}{2}\end{aligned}}$$


$$\boxed{\begin{aligned}a_1&=L_1/2+L_2+L_3\\a_2&=L_1/3+L_2+L_3\\a_3&=L_2/2+L_3\\a_4&=L_2/3+L_3\\a_5&=2L_3/3\end{aligned}}$$


$$\begin{aligned}P_1&=5.3333\times2=10.6667\\P_2&=(16-5.3333)\times2/2=10.6667\\P_3&=16\times4=64\\P_4&=(26.6667-16)\times4/2=21.3333\\P_5&=26.6667\times1.25/2=16.6667\end{aligned}$$


$$\begin{aligned}a_1&=2/2+4+1.25=6.25\\a_2&=2/3+4+1.25=5.9167\\a_3&=4/2+1.25=3.25\\a_4&=4/3+1.25=2.5833\\a_5&=2\times1.25/3=0.8333\end{aligned}$$

**Bảng 3.10.** *Tính hợp lực và mômen của các thành phần.*

| Hình | $P_i$ (kN/m) | $a_i$ (m) | $P_ia_i$ (kNm/m) |
|---|---:|---:|---:|
| 1 | 10.6667 | 6.25 | 66.6667 |
| 2 | 10.6667 | 5.9167 | 63.1111 |
| 3 | 64 | 3.25 | 208 |
| 4 | 21.3333 | 2.5833 | 55.1111 |
| 5 | 16.6667 | 0.8333 | 13.8889 |
| **Tổng** | **123.3333** | — | **406.7778** |


$$\boxed{P=\sum_iP_i,\qquad \bar z=\frac{\sum_iP_i a_i}{P}}$$


$$\begin{aligned}P&=10.6667+10.6667+64+21.3333+16.6667\approx\boxed{123.3333\,\mathrm{kN/m}}\\\bar z&=\frac{406.7778}{123.3333}=\boxed{3.2982\,\mathrm m}\end{aligned}$$

#### Bước 3. Giải phương trình tìm chiều sâu


$$\boxed{\begin{aligned}L_4^3+1.5L_4^2(L_1+L_2+L_3-\ell_1)&\\-\frac{3P[L_1+L_2+L_3-(\bar z+\ell_1)]}{\gamma'(K_p-K_a)}&=0\end{aligned}}$$


$$\begin{aligned}L_4^3+1.5L_4^2(6+1.25-1.5)&\\-\frac{3(123.3333)[6+1.25-(3.2982+1.5)]}{8(3-0.3333)}&=0\end{aligned}$$


$$L_4^3+8.625L_4^2-42.5234=0$$


$$\boxed{L_4=2.0005\,\mathrm m}$$

#### Bước 4. Thiết kế chiều sâu chôn cừ


$$\boxed{\begin{aligned}D_{lt}&=L_3+L_4\\D_{tk}&=HSAT_D\,D_{lt}\\L_{cu}&=H+D_{tk}\end{aligned}}$$


$$\begin{aligned}D_{lt}&=1.25+2.0005=\boxed{3.2505}\\D_{tk}&=1.3\times3.2505=\boxed{4.2257}\\L_{cu}&=6+4.2257=\boxed{10.2257}\end{aligned}$$

Đơn vị: m.


$$\boxed{\sigma'_8=\gamma'(K_p-K_a)L_4}$$


$$\sigma'_8=8(3-0.3333)\times2.0005=\boxed{42.6774\,\mathrm{kPa}}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0)--(2.5,0)--(2.5,4.199999999999999)--(0,4.199999999999999)--cycle;
\fill[black!8] (-1.8,4.199999999999999) rectangle (2.5,6.875352766664796);
\draw[edge] (0.00000,0.00000)--(2.50000,0.00000);
\draw[edge] (-1.80000,4.20000)--(2.50000,4.20000);
\draw[line width=2.5pt] (0.00000,0.00000)--(0.00000,6.47535);
\draw[dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,1.40000)--(2.50000,1.40000);
% Compression strut in excavation; broken end indicates continuation.
\fill[black!12] (-1.18,.96) rectangle (0,1.14);
\draw[edge] (-1.18,.96)--(0,.96) (-1.18,1.14)--(0,1.14);
\draw[white,line width=2.5pt] (-1.10,.92)--(-1.17,1.05)--(-1.10,1.18);
\draw[thin] (-1.10,.92)--(-1.17,1.05)--(-1.10,1.18);
\node[above,fill=white,inner sep=1pt] at (-.55,.96) {$N$};
\node[below] at (-0.85000,1.40000) {MNN};
\node[above] at (-0.85000,4.20000) {DDM};
\node[] at (1.25000,0.37000) {$\gamma=16$};
\node[] at (1.25000,2.10000) {$\gamma_{sat}=18$};
\node[] at (1.25000,2.65000) {$\varphi=30^\circ$};
\node[] at (1.25000,4.58000) {$c=0$};
\draw[->,thin] (0.15000,-0.50000)--(0.15000,-0.05000);
\draw[->,thin] (0.42500,-0.50000)--(0.42500,-0.05000);
\draw[->,thin] (0.70000,-0.50000)--(0.70000,-0.05000);
\draw[->,thin] (0.97500,-0.50000)--(0.97500,-0.05000);
\draw[->,thin] (1.25000,-0.50000)--(1.25000,-0.05000);
\draw[->,thin] (1.52500,-0.50000)--(1.52500,-0.05000);
\draw[->,thin] (1.80000,-0.50000)--(1.80000,-0.05000);
\draw[->,thin] (2.07500,-0.50000)--(2.07500,-0.05000);
\draw[->,thin] (2.35000,-0.50000)--(2.35000,-0.05000);
\draw[thin] (0.15000,-0.50000)--(2.35000,-0.50000);
\node[above] at (1.25000,-0.55000) {$q=16$};
\draw[dim] (-2.15000,0.00000)--(-2.15000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$H=6$};
\draw[dim] (-2.15000,4.20000)--(-2.15000,6.47535) node[midway,right,fill=white,inner sep=1pt] {$D=3.2505$};
\draw[dim] (2.75000,0.00000)--(2.75000,1.40000) node[midway,right,fill=white,inner sep=1pt] {$L_1=2$};
\draw[dim] (2.75000,1.40000)--(2.75000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$L_2=4$};
\draw[dim] (-1.35000,0.00000)--(-1.35000,1.05000) node[midway,right,fill=white,inner sep=1pt] {$\ell_1=1.5$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,6.47535) {$B$};
\draw[guide] (3.40000,0.00000)--(11.40000,0.00000);
\draw[guide] (3.40000,1.05000)--(11.40000,1.05000);
\draw[guide] (3.40000,1.40000)--(11.40000,1.40000);
\draw[guide] (3.40000,4.20000)--(11.40000,4.20000);
\draw[guide] (3.40000,5.07500)--(11.40000,5.07500);
\draw[guide] (3.40000,6.47535)--(11.40000,6.47535);
\begin{scope}
\clip (7.60000,0.00000)--(7.94000,0.00000)--(8.62000,1.40000)--(9.30000,4.20000)--(7.60000,5.07500)--(7.60000,5.07500)--cycle;
\foreach \j in {2.52500,2.68500,...,9.46000}{\draw[thin,black!75] (\j,0.00000)--({\j+5.07500},5.07500);}
\end{scope}
\draw[edge] (7.60000,0.00000)--(7.94000,0.00000)--(8.62000,1.40000)--(9.30000,4.20000)--(7.60000,5.07500)--(7.60000,5.07500)--cycle;
\begin{scope}
\clip (7.60000,5.07500)--(4.87931,6.47535)--(7.60000,6.47535)--cycle;
\foreach \j in {5.07500,5.22500,...,6.62535}{\draw[thin,black!75] (4.87931,\j)--(7.60000,\j);}
\end{scope}
\draw[edge] (7.60000,5.07500)--(4.87931,6.47535)--(7.60000,6.47535)--cycle;
\draw[line width=1.2pt] (7.60000,0.00000)--(7.60000,6.47535);
\draw[->,line width=1.4pt] (7.60000,1.05000)--(10.40000,1.05000);
\node[above,fill=white,inner sep=1pt] at (9.00000,1.05000) {$F$};
\draw[->,line width=1.4pt] (10.15000,2.76626)--(7.60000,2.76626);
\node[above,fill=white,inner sep=1pt] at (8.87500,2.76626) {$P$};
\draw[->,line width=1.4pt] (5.10000,6.00857)--(7.60000,6.00857);
\node[above,fill=white,inner sep=1pt] at (6.35000,6.00857) {$P_p$};
\draw[dim] (11.00000,2.76626)--(11.00000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$\bar z$};
\node[above] at (7.60000,0.00000) {$p_{net}$};
\node[right,fill=white,inner sep=1pt] at (8.62000,1.40000) {$16$};
\node[right,fill=white,inner sep=1pt] at (9.30000,4.20000) {$26.6667$};
\node[above right] at (7.94000,0.00000) {$5.3333$};
\node[below] at (4.87931,6.47535) {$-42.6774$};
\node[below] at (7.60000,6.47535) {$B$};
\node[left,fill=white,inner sep=1pt] at (7.60000,1.05000) {$O'$};
\draw[dim] (10.30000,4.20000)--(10.30000,5.07500) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\draw[dim] (10.30000,5.07500)--(10.30000,6.47535) node[midway,right,fill=white,inner sep=1pt] {$L_4$};
\node[right] at (7.60000,5.07500) {$E$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.14.** *Biểu đồ áp lực tại chiều sâu chôn cừ lý thuyết. Bên trái: sơ đồ tường cừ có thanh chống nằm trong hố đào. Bên phải: áp lực ròng (kPa), phản lực ngang $F$, hợp lực $P$ và tam giác sức kháng ròng dưới E. Chiều sâu trên hình không bao gồm phần gia tăng thiết kế; đoạn ngàm có thể được phóng đại để dễ đọc.*

#### Bước 5. Tính phản lực ngang và lực dọc thanh neo/chống


$$\boxed{P_p=\frac12\gamma'(K_p-K_a)L_4^2}$$


$$P_p=\frac12\times8(3-0.3333)2.0005^2=\boxed{42.6882\,\mathrm{kN/m}}$$


$$\boxed{F=P-P_p}$$


$$F=123.3333-42.6882=\boxed{80.6452\,\mathrm{kN/m}}$$


$$\boxed{N=Fs,\qquad N_{tk}=HSAT_N\,Fs}$$


$$\begin{aligned}N&=80.6452\times3=\boxed{241.9355\,\mathrm{kN}}\\N_{tk}&=1.25\times80.6452\times3=\boxed{302.4194\,\mathrm{kN}}\end{aligned}$$

#### Bước 6. Tính mômen lớn nhất

**Tìm mặt cắt $Q=0$:** thử mặt cắt dưới MNN, trên ĐĐM và dưới cao độ neo/chống.

$$\boxed{\begin{aligned}Q(z)&=\frac{(\sigma'_0+\sigma'_1)L_1}{2}\\&+\sigma'_1(z-L_1)+\frac{K_a\gamma'(z-L_1)^2}{2}-F=0\end{aligned}}$$


$$\begin{aligned}0&=21.3333+16(z-2)\\&+1.3333(z-2)^2-80.6452\end{aligned}$$


$$\boxed{z=4.9713\,\mathrm m}$$

Nghiệm nằm trong đoạn MNN–ĐĐM, dưới cao độ neo/chống.


$$\boxed{\begin{aligned}M(z)&=\sigma'_0 L_1(z-L_1/2)\\&+\frac{(\sigma'_1-\sigma'_0)L_1}{2}(z-2L_1/3)\\&+\frac{\sigma'_1(z-L_1)^2}{2}+\frac{K_a\gamma'(z-L_1)^3}{6}\\&-F(z-\ell_1)\end{aligned}}$$


$$\begin{aligned}M(4.9713)&=5.3333\times2(4.9713-1)\\&+(16-5.3333)\times2/2(4.9713-4/3)\\&+\frac{16(4.9713-2)^2}{2}\\&+\frac{0.3333\times8(4.9713-2)^3}{6}\\&-80.6452(4.9713-1.5)\\&=\boxed{-116.4902\,\mathrm{kNm/m}}\end{aligned}$$

Mômen tại neo (liên tục, lấy phần tải phía trên neo):

$$\boxed{M(\ell_1)=K_aq\ell_1^2/2+K_a\gamma\ell_1^3/6}$$


$$M(1.5)=5.3333\times1.5^2/2+0.3333\times16\times1.5^3/6=\boxed{9\,\mathrm{kNm/m}}$$

Mômen tại đỉnh và mũi cừ lý thuyết bằng 0. So sánh trị tuyệt đối:

$$\boxed{|M_{max}|=\max(|M(z)|,|M(\ell_1)|)}$$


$$|M_{max}|=\max(116.4902,9)=\boxed{116.4902\,\mathrm{kNm/m}}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\node[above] at (1.80000,-0.20000) {$p\ (\mathrm{kPa})$};
\draw[line width=1.1pt] (1.80000,0.00000)--(1.80000,7.86293);
\fill[black!9] (1.80000,0.00000)--(1.99370,0.00000)--(2.00490,0.04914)--(2.01610,0.09829)--(2.02730,0.14743)--(2.03850,0.19657)--(2.04970,0.24572)--(2.06089,0.29486)--(2.07209,0.34400)--(2.08329,0.39315)--(2.09449,0.44229)--(2.10569,0.49143)--(2.11689,0.54058)--(2.12809,0.58972)--(2.13929,0.63886)--(2.15049,0.68801)--(2.16169,0.73715)--(2.17288,0.78629)--(2.18408,0.83544)--(2.19528,0.88458)--(2.20648,0.93372)--(2.21768,0.98287)--(2.22888,1.03201)--(2.24008,1.08115)--(2.25128,1.13030)--(2.26248,1.17944)--(2.27368,1.22858)--(2.28425,1.27500)--(2.28487,1.27773)--(2.29607,1.32687)--(2.30727,1.37601)--(2.31847,1.42516)--(2.32967,1.47430)--(2.34087,1.52344)--(2.35207,1.57259)--(2.36327,1.62173)--(2.37447,1.67087)--(2.38110,1.70000)--(2.38338,1.72002)--(2.38898,1.76916)--(2.39458,1.81830)--(2.40018,1.86745)--(2.40578,1.91659)--(2.41138,1.96573)--(2.41698,2.01488)--(2.42258,2.06402)--(2.42818,2.11316)--(2.43378,2.16231)--(2.43938,2.21145)--(2.44498,2.26059)--(2.45058,2.30974)--(2.45618,2.35888)--(2.46178,2.40802)--(2.46738,2.45717)--(2.47298,2.50631)--(2.47858,2.55545)--(2.48417,2.60460)--(2.48977,2.65374)--(2.49537,2.70288)--(2.50097,2.75202)--(2.50657,2.80117)--(2.51217,2.85031)--(2.51777,2.89945)--(2.52337,2.94860)--(2.52897,2.99774)--(2.53457,3.04688)--(2.54017,3.09603)--(2.54577,3.14517)--(2.55137,3.19431)--(2.55697,3.24346)--(2.56257,3.29260)--(2.56817,3.34174)--(2.57377,3.39089)--(2.57937,3.44003)--(2.58497,3.48917)--(2.59056,3.53832)--(2.59616,3.58746)--(2.60176,3.63660)--(2.60736,3.68575)--(2.61296,3.73489)--(2.61856,3.78403)--(2.62416,3.83318)--(2.62976,3.88232)--(2.63536,3.93146)--(2.64096,3.98061)--(2.64656,4.02975)--(2.65216,4.07889)--(2.65776,4.12804)--(2.66336,4.17718)--(2.66887,4.22559)--(2.66896,4.22632)--(2.67456,4.27547)--(2.68016,4.32461)--(2.68576,4.37375)--(2.69136,4.42290)--(2.69696,4.47204)--(2.70255,4.52118)--(2.70815,4.57033)--(2.71375,4.61947)--(2.71935,4.66861)--(2.72495,4.71776)--(2.73055,4.76690)--(2.73615,4.81604)--(2.74175,4.86519)--(2.74735,4.91433)--(2.75295,4.96347)--(2.75855,5.01262)--(2.76415,5.06176)--(2.76851,5.10000)--(2.75857,5.11090)--(2.71377,5.16005)--(2.66898,5.20919)--(2.62418,5.25833)--(2.57938,5.30748)--(2.53459,5.35662)--(2.48979,5.40576)--(2.44500,5.45491)--(2.40020,5.50405)--(2.35540,5.55319)--(2.31061,5.60234)--(2.26581,5.65148)--(2.22102,5.70062)--(2.17622,5.74977)--(2.13143,5.79891)--(2.08663,5.84805)--(2.04183,5.89720)--(1.99704,5.94634)--(1.95224,5.99548)--(1.90745,6.04463)--(1.86265,6.09377)--(1.81785,6.14291)--(1.80000,6.16250)--(1.77306,6.19206)--(1.72826,6.24120)--(1.68347,6.29034)--(1.63867,6.33949)--(1.59388,6.38863)--(1.54908,6.43777)--(1.50428,6.48692)--(1.45949,6.53606)--(1.41469,6.58520)--(1.36990,6.63435)--(1.32510,6.68349)--(1.28030,6.73263)--(1.23551,6.78178)--(1.19071,6.83092)--(1.14592,6.88006)--(1.10112,6.92921)--(1.05633,6.97835)--(1.01153,7.02749)--(0.96673,7.07664)--(0.92194,7.12578)--(0.87714,7.17492)--(0.83235,7.22407)--(0.78755,7.27321)--(0.74275,7.32235)--(0.69796,7.37150)--(0.65316,7.42064)--(0.60837,7.46978)--(0.56357,7.51893)--(0.51878,7.56807)--(0.47398,7.61721)--(0.42918,7.66636)--(0.38439,7.71550)--(0.33959,7.76464)--(0.29480,7.81379)--(0.25000,7.86293)--(1.80000,7.86293)--cycle;
\draw[edge] (1.99370,0.00000)--(2.00490,0.04914)--(2.01610,0.09829)--(2.02730,0.14743)--(2.03850,0.19657)--(2.04970,0.24572)--(2.06089,0.29486)--(2.07209,0.34400)--(2.08329,0.39315)--(2.09449,0.44229)--(2.10569,0.49143)--(2.11689,0.54058)--(2.12809,0.58972)--(2.13929,0.63886)--(2.15049,0.68801)--(2.16169,0.73715)--(2.17288,0.78629)--(2.18408,0.83544)--(2.19528,0.88458)--(2.20648,0.93372)--(2.21768,0.98287)--(2.22888,1.03201)--(2.24008,1.08115)--(2.25128,1.13030)--(2.26248,1.17944)--(2.27368,1.22858)--(2.28425,1.27500)--(2.28487,1.27773)--(2.29607,1.32687)--(2.30727,1.37601)--(2.31847,1.42516)--(2.32967,1.47430)--(2.34087,1.52344)--(2.35207,1.57259)--(2.36327,1.62173)--(2.37447,1.67087)--(2.38110,1.70000)--(2.38338,1.72002)--(2.38898,1.76916)--(2.39458,1.81830)--(2.40018,1.86745)--(2.40578,1.91659)--(2.41138,1.96573)--(2.41698,2.01488)--(2.42258,2.06402)--(2.42818,2.11316)--(2.43378,2.16231)--(2.43938,2.21145)--(2.44498,2.26059)--(2.45058,2.30974)--(2.45618,2.35888)--(2.46178,2.40802)--(2.46738,2.45717)--(2.47298,2.50631)--(2.47858,2.55545)--(2.48417,2.60460)--(2.48977,2.65374)--(2.49537,2.70288)--(2.50097,2.75202)--(2.50657,2.80117)--(2.51217,2.85031)--(2.51777,2.89945)--(2.52337,2.94860)--(2.52897,2.99774)--(2.53457,3.04688)--(2.54017,3.09603)--(2.54577,3.14517)--(2.55137,3.19431)--(2.55697,3.24346)--(2.56257,3.29260)--(2.56817,3.34174)--(2.57377,3.39089)--(2.57937,3.44003)--(2.58497,3.48917)--(2.59056,3.53832)--(2.59616,3.58746)--(2.60176,3.63660)--(2.60736,3.68575)--(2.61296,3.73489)--(2.61856,3.78403)--(2.62416,3.83318)--(2.62976,3.88232)--(2.63536,3.93146)--(2.64096,3.98061)--(2.64656,4.02975)--(2.65216,4.07889)--(2.65776,4.12804)--(2.66336,4.17718)--(2.66887,4.22559)--(2.66896,4.22632)--(2.67456,4.27547)--(2.68016,4.32461)--(2.68576,4.37375)--(2.69136,4.42290)--(2.69696,4.47204)--(2.70255,4.52118)--(2.70815,4.57033)--(2.71375,4.61947)--(2.71935,4.66861)--(2.72495,4.71776)--(2.73055,4.76690)--(2.73615,4.81604)--(2.74175,4.86519)--(2.74735,4.91433)--(2.75295,4.96347)--(2.75855,5.01262)--(2.76415,5.06176)--(2.76851,5.10000)--(2.75857,5.11090)--(2.71377,5.16005)--(2.66898,5.20919)--(2.62418,5.25833)--(2.57938,5.30748)--(2.53459,5.35662)--(2.48979,5.40576)--(2.44500,5.45491)--(2.40020,5.50405)--(2.35540,5.55319)--(2.31061,5.60234)--(2.26581,5.65148)--(2.22102,5.70062)--(2.17622,5.74977)--(2.13143,5.79891)--(2.08663,5.84805)--(2.04183,5.89720)--(1.99704,5.94634)--(1.95224,5.99548)--(1.90745,6.04463)--(1.86265,6.09377)--(1.81785,6.14291)--(1.80000,6.16250)--(1.77306,6.19206)--(1.72826,6.24120)--(1.68347,6.29034)--(1.63867,6.33949)--(1.59388,6.38863)--(1.54908,6.43777)--(1.50428,6.48692)--(1.45949,6.53606)--(1.41469,6.58520)--(1.36990,6.63435)--(1.32510,6.68349)--(1.28030,6.73263)--(1.23551,6.78178)--(1.19071,6.83092)--(1.14592,6.88006)--(1.10112,6.92921)--(1.05633,6.97835)--(1.01153,7.02749)--(0.96673,7.07664)--(0.92194,7.12578)--(0.87714,7.17492)--(0.83235,7.22407)--(0.78755,7.27321)--(0.74275,7.32235)--(0.69796,7.37150)--(0.65316,7.42064)--(0.60837,7.46978)--(0.56357,7.51893)--(0.51878,7.56807)--(0.47398,7.61721)--(0.42918,7.66636)--(0.38439,7.71550)--(0.33959,7.76464)--(0.29480,7.81379)--(0.25000,7.86293);
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (1.99370,0.00000) {$5.3333$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (2.38110,1.70000) {$16$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (2.76851,5.10000) {$26.6667$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (0.25000,7.86293) {$-42.6774$};
\node[above] at (5.70000,-0.20000) {$Q\ (\mathrm{kN/m})$};
\draw[line width=1.1pt] (5.70000,0.00000)--(5.70000,7.86293);
\fill[black!9] (5.70000,0.00000)--(5.70000,0.00000)--(5.70738,0.04914)--(5.71517,0.09829)--(5.72338,0.14743)--(5.73200,0.19657)--(5.74104,0.24572)--(5.75049,0.29486)--(5.76036,0.34400)--(5.77064,0.39315)--(5.78134,0.44229)--(5.79245,0.49143)--(5.80397,0.54058)--(5.81591,0.58972)--(5.82826,0.63886)--(5.84103,0.68801)--(5.85422,0.73715)--(5.86781,0.78629)--(5.88183,0.83544)--(5.89625,0.88458)--(5.91110,0.93372)--(5.92635,0.98287)--(5.94202,1.03201)--(5.95811,1.08115)--(5.97461,1.13030)--(5.99153,1.17944)--(6.00886,1.22858)--(6.02561,1.27500)--(4.15000,1.27500)--(4.15100,1.27773)--(4.16915,1.32687)--(4.18773,1.37601)--(4.20672,1.42516)--(4.22612,1.47430)--(4.24594,1.52344)--(4.26617,1.57259)--(4.28681,1.62173)--(4.30788,1.67087)--(4.32056,1.70000)--(4.32933,1.72002)--(4.35104,1.76916)--(4.37295,1.81830)--(4.39506,1.86745)--(4.41739,1.91659)--(4.43992,1.96573)--(4.46266,2.01488)--(4.48561,2.06402)--(4.50876,2.11316)--(4.53212,2.16231)--(4.55569,2.21145)--(4.57946,2.26059)--(4.60345,2.30974)--(4.62764,2.35888)--(4.65203,2.40802)--(4.67664,2.45717)--(4.70145,2.50631)--(4.72647,2.55545)--(4.75170,2.60460)--(4.77713,2.65374)--(4.80277,2.70288)--(4.82862,2.75202)--(4.85468,2.80117)--(4.88094,2.85031)--(4.90741,2.89945)--(4.93409,2.94860)--(4.96097,2.99774)--(4.98807,3.04688)--(5.01537,3.09603)--(5.04287,3.14517)--(5.07059,3.19431)--(5.09851,3.24346)--(5.12664,3.29260)--(5.15498,3.34174)--(5.18352,3.39089)--(5.21227,3.44003)--(5.24123,3.48917)--(5.27039,3.53832)--(5.29977,3.58746)--(5.32935,3.63660)--(5.35914,3.68575)--(5.38913,3.73489)--(5.41933,3.78403)--(5.44974,3.83318)--(5.48036,3.88232)--(5.51118,3.93146)--(5.54221,3.98061)--(5.57345,4.02975)--(5.60490,4.07889)--(5.63655,4.12804)--(5.66841,4.17718)--(5.70000,4.22559)--(5.70048,4.22632)--(5.73276,4.27547)--(5.76524,4.32461)--(5.79793,4.37375)--(5.83083,4.42290)--(5.86393,4.47204)--(5.89724,4.52118)--(5.93076,4.57033)--(5.96449,4.61947)--(5.99842,4.66861)--(6.03256,4.71776)--(6.06691,4.76690)--(6.10147,4.81604)--(6.13623,4.86519)--(6.17120,4.91433)--(6.20638,4.96347)--(6.24176,5.01262)--(6.27736,5.06176)--(6.30520,5.10000)--(6.31311,5.11090)--(6.34777,5.16005)--(6.38077,5.20919)--(6.41211,5.25833)--(6.44180,5.30748)--(6.46983,5.35662)--(6.49619,5.40576)--(6.52090,5.45491)--(6.54395,5.50405)--(6.56534,5.55319)--(6.58508,5.60234)--(6.60315,5.65148)--(6.61957,5.70062)--(6.63433,5.74977)--(6.64743,5.79891)--(6.65887,5.84805)--(6.66865,5.89720)--(6.67678,5.94634)--(6.68324,5.99548)--(6.68805,6.04463)--(6.69120,6.09377)--(6.69269,6.14291)--(6.69282,6.16250)--(6.69252,6.19206)--(6.69069,6.24120)--(6.68721,6.29034)--(6.68206,6.33949)--(6.67526,6.38863)--(6.66680,6.43777)--(6.65668,6.48692)--(6.64491,6.53606)--(6.63147,6.58520)--(6.61637,6.63435)--(6.59962,6.68349)--(6.58121,6.73263)--(6.56114,6.78178)--(6.53941,6.83092)--(6.51602,6.88006)--(6.49098,6.92921)--(6.46427,6.97835)--(6.43591,7.02749)--(6.40589,7.07664)--(6.37421,7.12578)--(6.34087,7.17492)--(6.30588,7.22407)--(6.26922,7.27321)--(6.23091,7.32235)--(6.19094,7.37150)--(6.14931,7.42064)--(6.10602,7.46978)--(6.06107,7.51893)--(6.01446,7.56807)--(5.96620,7.61721)--(5.91628,7.66636)--(5.86470,7.71550)--(5.81146,7.76464)--(5.75656,7.81379)--(5.70000,7.86293)--(5.70000,7.86293)--cycle;
\draw[edge] (5.70000,0.00000)--(5.70738,0.04914)--(5.71517,0.09829)--(5.72338,0.14743)--(5.73200,0.19657)--(5.74104,0.24572)--(5.75049,0.29486)--(5.76036,0.34400)--(5.77064,0.39315)--(5.78134,0.44229)--(5.79245,0.49143)--(5.80397,0.54058)--(5.81591,0.58972)--(5.82826,0.63886)--(5.84103,0.68801)--(5.85422,0.73715)--(5.86781,0.78629)--(5.88183,0.83544)--(5.89625,0.88458)--(5.91110,0.93372)--(5.92635,0.98287)--(5.94202,1.03201)--(5.95811,1.08115)--(5.97461,1.13030)--(5.99153,1.17944)--(6.00886,1.22858)--(6.02561,1.27500)--(4.15000,1.27500)--(4.15100,1.27773)--(4.16915,1.32687)--(4.18773,1.37601)--(4.20672,1.42516)--(4.22612,1.47430)--(4.24594,1.52344)--(4.26617,1.57259)--(4.28681,1.62173)--(4.30788,1.67087)--(4.32056,1.70000)--(4.32933,1.72002)--(4.35104,1.76916)--(4.37295,1.81830)--(4.39506,1.86745)--(4.41739,1.91659)--(4.43992,1.96573)--(4.46266,2.01488)--(4.48561,2.06402)--(4.50876,2.11316)--(4.53212,2.16231)--(4.55569,2.21145)--(4.57946,2.26059)--(4.60345,2.30974)--(4.62764,2.35888)--(4.65203,2.40802)--(4.67664,2.45717)--(4.70145,2.50631)--(4.72647,2.55545)--(4.75170,2.60460)--(4.77713,2.65374)--(4.80277,2.70288)--(4.82862,2.75202)--(4.85468,2.80117)--(4.88094,2.85031)--(4.90741,2.89945)--(4.93409,2.94860)--(4.96097,2.99774)--(4.98807,3.04688)--(5.01537,3.09603)--(5.04287,3.14517)--(5.07059,3.19431)--(5.09851,3.24346)--(5.12664,3.29260)--(5.15498,3.34174)--(5.18352,3.39089)--(5.21227,3.44003)--(5.24123,3.48917)--(5.27039,3.53832)--(5.29977,3.58746)--(5.32935,3.63660)--(5.35914,3.68575)--(5.38913,3.73489)--(5.41933,3.78403)--(5.44974,3.83318)--(5.48036,3.88232)--(5.51118,3.93146)--(5.54221,3.98061)--(5.57345,4.02975)--(5.60490,4.07889)--(5.63655,4.12804)--(5.66841,4.17718)--(5.70000,4.22559)--(5.70048,4.22632)--(5.73276,4.27547)--(5.76524,4.32461)--(5.79793,4.37375)--(5.83083,4.42290)--(5.86393,4.47204)--(5.89724,4.52118)--(5.93076,4.57033)--(5.96449,4.61947)--(5.99842,4.66861)--(6.03256,4.71776)--(6.06691,4.76690)--(6.10147,4.81604)--(6.13623,4.86519)--(6.17120,4.91433)--(6.20638,4.96347)--(6.24176,5.01262)--(6.27736,5.06176)--(6.30520,5.10000)--(6.31311,5.11090)--(6.34777,5.16005)--(6.38077,5.20919)--(6.41211,5.25833)--(6.44180,5.30748)--(6.46983,5.35662)--(6.49619,5.40576)--(6.52090,5.45491)--(6.54395,5.50405)--(6.56534,5.55319)--(6.58508,5.60234)--(6.60315,5.65148)--(6.61957,5.70062)--(6.63433,5.74977)--(6.64743,5.79891)--(6.65887,5.84805)--(6.66865,5.89720)--(6.67678,5.94634)--(6.68324,5.99548)--(6.68805,6.04463)--(6.69120,6.09377)--(6.69269,6.14291)--(6.69282,6.16250)--(6.69252,6.19206)--(6.69069,6.24120)--(6.68721,6.29034)--(6.68206,6.33949)--(6.67526,6.38863)--(6.66680,6.43777)--(6.65668,6.48692)--(6.64491,6.53606)--(6.63147,6.58520)--(6.61637,6.63435)--(6.59962,6.68349)--(6.58121,6.73263)--(6.56114,6.78178)--(6.53941,6.83092)--(6.51602,6.88006)--(6.49098,6.92921)--(6.46427,6.97835)--(6.43591,7.02749)--(6.40589,7.07664)--(6.37421,7.12578)--(6.34087,7.17492)--(6.30588,7.22407)--(6.26922,7.27321)--(6.23091,7.32235)--(6.19094,7.37150)--(6.14931,7.42064)--(6.10602,7.46978)--(6.06107,7.51893)--(6.01446,7.56807)--(5.96620,7.61721)--(5.91628,7.66636)--(5.86470,7.71550)--(5.81146,7.76464)--(5.75656,7.81379)--(5.70000,7.86293);
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (4.15000,1.27500) {$-66.6452$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (5.70000,4.22559) {$0$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (5.70000,7.86293) {$0$};
\node[above right,font=\scriptsize,fill=white,inner sep=1pt] at (6.02561,1.27500) {$14$};
\node[above] at (9.60000,-0.20000) {$M\ (\mathrm{kNm/m})$};
\draw[line width=1.1pt] (9.60000,0.00000)--(9.60000,7.86293);
\fill[black!9] (9.60000,0.00000)--(9.60000,0.00000)--(9.60012,0.04914)--(9.60049,0.09829)--(9.60113,0.14743)--(9.60204,0.19657)--(9.60325,0.24572)--(9.60476,0.29486)--(9.60660,0.34400)--(9.60876,0.39315)--(9.61127,0.44229)--(9.61415,0.49143)--(9.61739,0.54058)--(9.62103,0.58972)--(9.62507,0.63886)--(9.62952,0.68801)--(9.63440,0.73715)--(9.63973,0.78629)--(9.64551,0.83544)--(9.65176,0.88458)--(9.65849,0.93372)--(9.66573,0.98287)--(9.67347,1.03201)--(9.68174,1.08115)--(9.69055,1.13030)--(9.69991,1.17944)--(9.70984,1.22858)--(9.71975,1.27500)--(9.71691,1.27773)--(9.66597,1.32687)--(9.61564,1.37601)--(9.56593,1.42516)--(9.51686,1.47430)--(9.46844,1.52344)--(9.42067,1.57259)--(9.37359,1.62173)--(9.32719,1.67087)--(9.30002,1.70000)--(9.28150,1.72002)--(9.23652,1.76916)--(9.19226,1.81830)--(9.14873,1.86745)--(9.10594,1.91659)--(9.06388,1.96573)--(9.02258,2.01488)--(8.98203,2.06402)--(8.94225,2.11316)--(8.90323,2.16231)--(8.86499,2.21145)--(8.82753,2.26059)--(8.79086,2.30974)--(8.75499,2.35888)--(8.71992,2.40802)--(8.68567,2.45717)--(8.65223,2.50631)--(8.61961,2.55545)--(8.58783,2.60460)--(8.55688,2.65374)--(8.52678,2.70288)--(8.49753,2.75202)--(8.46914,2.80117)--(8.44161,2.85031)--(8.41495,2.89945)--(8.38918,2.94860)--(8.36429,2.99774)--(8.34029,3.04688)--(8.31719,3.09603)--(8.29500,3.14517)--(8.27372,3.19431)--(8.25337,3.24346)--(8.23394,3.29260)--(8.21544,3.34174)--(8.19788,3.39089)--(8.18127,3.44003)--(8.16562,3.48917)--(8.15093,3.53832)--(8.13720,3.58746)--(8.12445,3.63660)--(8.11268,3.68575)--(8.10190,3.73489)--(8.09212,3.78403)--(8.08334,3.83318)--(8.07557,3.88232)--(8.06881,3.93146)--(8.06308,3.98061)--(8.05838,4.02975)--(8.05471,4.07889)--(8.05209,4.12804)--(8.05052,4.17718)--(8.05000,4.22559)--(8.05000,4.22632)--(8.05055,4.27547)--(8.05217,4.32461)--(8.05487,4.37375)--(8.05865,4.42290)--(8.06352,4.47204)--(8.06950,4.52118)--(8.07658,4.57033)--(8.08477,4.61947)--(8.09407,4.66861)--(8.10451,4.71776)--(8.11608,4.76690)--(8.12878,4.81604)--(8.14264,4.86519)--(8.15764,4.91433)--(8.17381,4.96347)--(8.19115,5.01262)--(8.20965,5.06176)--(8.22487,5.10000)--(8.22934,5.11090)--(8.25020,5.16005)--(8.27218,5.20919)--(8.29522,5.25833)--(8.31927,5.30748)--(8.34427,5.35662)--(8.37018,5.40576)--(8.39692,5.45491)--(8.42446,5.50405)--(8.45274,5.55319)--(8.48169,5.60234)--(8.51127,5.65148)--(8.54142,5.70062)--(8.57209,5.74977)--(8.60321,5.79891)--(8.63474,5.84805)--(8.66663,5.89720)--(8.69880,5.94634)--(8.73122,5.99548)--(8.76383,6.04463)--(8.79657,6.09377)--(8.82938,6.14291)--(8.84247,6.16250)--(8.86222,6.19206)--(8.89503,6.24120)--(8.92774,6.29034)--(8.96031,6.33949)--(8.99269,6.38863)--(9.02481,6.43777)--(9.05663,6.48692)--(9.08808,6.53606)--(9.11912,6.58520)--(9.14969,6.63435)--(9.17972,6.68349)--(9.20918,6.73263)--(9.23800,6.78178)--(9.26613,6.83092)--(9.29351,6.88006)--(9.32009,6.92921)--(9.34582,6.97835)--(9.37064,7.02749)--(9.39449,7.07664)--(9.41732,7.12578)--(9.43907,7.17492)--(9.45969,7.22407)--(9.47913,7.27321)--(9.49733,7.32235)--(9.51424,7.37150)--(9.52979,7.42064)--(9.54394,7.46978)--(9.55663,7.51893)--(9.56781,7.56807)--(9.57742,7.61721)--(9.58540,7.66636)--(9.59171,7.71550)--(9.59628,7.76464)--(9.59906,7.81379)--(9.60000,7.86293)--(9.60000,7.86293)--cycle;
\draw[edge] (9.60000,0.00000)--(9.60012,0.04914)--(9.60049,0.09829)--(9.60113,0.14743)--(9.60204,0.19657)--(9.60325,0.24572)--(9.60476,0.29486)--(9.60660,0.34400)--(9.60876,0.39315)--(9.61127,0.44229)--(9.61415,0.49143)--(9.61739,0.54058)--(9.62103,0.58972)--(9.62507,0.63886)--(9.62952,0.68801)--(9.63440,0.73715)--(9.63973,0.78629)--(9.64551,0.83544)--(9.65176,0.88458)--(9.65849,0.93372)--(9.66573,0.98287)--(9.67347,1.03201)--(9.68174,1.08115)--(9.69055,1.13030)--(9.69991,1.17944)--(9.70984,1.22858)--(9.71975,1.27500)--(9.71691,1.27773)--(9.66597,1.32687)--(9.61564,1.37601)--(9.56593,1.42516)--(9.51686,1.47430)--(9.46844,1.52344)--(9.42067,1.57259)--(9.37359,1.62173)--(9.32719,1.67087)--(9.30002,1.70000)--(9.28150,1.72002)--(9.23652,1.76916)--(9.19226,1.81830)--(9.14873,1.86745)--(9.10594,1.91659)--(9.06388,1.96573)--(9.02258,2.01488)--(8.98203,2.06402)--(8.94225,2.11316)--(8.90323,2.16231)--(8.86499,2.21145)--(8.82753,2.26059)--(8.79086,2.30974)--(8.75499,2.35888)--(8.71992,2.40802)--(8.68567,2.45717)--(8.65223,2.50631)--(8.61961,2.55545)--(8.58783,2.60460)--(8.55688,2.65374)--(8.52678,2.70288)--(8.49753,2.75202)--(8.46914,2.80117)--(8.44161,2.85031)--(8.41495,2.89945)--(8.38918,2.94860)--(8.36429,2.99774)--(8.34029,3.04688)--(8.31719,3.09603)--(8.29500,3.14517)--(8.27372,3.19431)--(8.25337,3.24346)--(8.23394,3.29260)--(8.21544,3.34174)--(8.19788,3.39089)--(8.18127,3.44003)--(8.16562,3.48917)--(8.15093,3.53832)--(8.13720,3.58746)--(8.12445,3.63660)--(8.11268,3.68575)--(8.10190,3.73489)--(8.09212,3.78403)--(8.08334,3.83318)--(8.07557,3.88232)--(8.06881,3.93146)--(8.06308,3.98061)--(8.05838,4.02975)--(8.05471,4.07889)--(8.05209,4.12804)--(8.05052,4.17718)--(8.05000,4.22559)--(8.05000,4.22632)--(8.05055,4.27547)--(8.05217,4.32461)--(8.05487,4.37375)--(8.05865,4.42290)--(8.06352,4.47204)--(8.06950,4.52118)--(8.07658,4.57033)--(8.08477,4.61947)--(8.09407,4.66861)--(8.10451,4.71776)--(8.11608,4.76690)--(8.12878,4.81604)--(8.14264,4.86519)--(8.15764,4.91433)--(8.17381,4.96347)--(8.19115,5.01262)--(8.20965,5.06176)--(8.22487,5.10000)--(8.22934,5.11090)--(8.25020,5.16005)--(8.27218,5.20919)--(8.29522,5.25833)--(8.31927,5.30748)--(8.34427,5.35662)--(8.37018,5.40576)--(8.39692,5.45491)--(8.42446,5.50405)--(8.45274,5.55319)--(8.48169,5.60234)--(8.51127,5.65148)--(8.54142,5.70062)--(8.57209,5.74977)--(8.60321,5.79891)--(8.63474,5.84805)--(8.66663,5.89720)--(8.69880,5.94634)--(8.73122,5.99548)--(8.76383,6.04463)--(8.79657,6.09377)--(8.82938,6.14291)--(8.84247,6.16250)--(8.86222,6.19206)--(8.89503,6.24120)--(8.92774,6.29034)--(8.96031,6.33949)--(8.99269,6.38863)--(9.02481,6.43777)--(9.05663,6.48692)--(9.08808,6.53606)--(9.11912,6.58520)--(9.14969,6.63435)--(9.17972,6.68349)--(9.20918,6.73263)--(9.23800,6.78178)--(9.26613,6.83092)--(9.29351,6.88006)--(9.32009,6.92921)--(9.34582,6.97835)--(9.37064,7.02749)--(9.39449,7.07664)--(9.41732,7.12578)--(9.43907,7.17492)--(9.45969,7.22407)--(9.47913,7.27321)--(9.49733,7.32235)--(9.51424,7.37150)--(9.52979,7.42064)--(9.54394,7.46978)--(9.55663,7.51893)--(9.56781,7.56807)--(9.57742,7.61721)--(9.58540,7.66636)--(9.59171,7.71550)--(9.59628,7.76464)--(9.59906,7.81379)--(9.60000,7.86293);
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.60000,0.00000) {$0$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.71975,1.27500) {$9$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (8.05000,4.22559) {$-116.4902$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.60000,7.86293) {$0$};
\draw[guide] (-0.10000,0.00000)--(11.45000,0.00000);
\node[left,font=\scriptsize] at (-0.15000,0.00000) {$0$};
\draw[guide] (-0.10000,1.27500)--(11.45000,1.27500);
\node[left,font=\scriptsize] at (-0.15000,1.27500) {$1.5$};
\draw[guide] (-0.10000,1.70000)--(11.45000,1.70000);
\node[left,font=\scriptsize] at (-0.15000,1.70000) {$2$};
\draw[guide] (-0.10000,5.10000)--(11.45000,5.10000);
\node[left,font=\scriptsize] at (-0.15000,5.10000) {$6$};
\draw[guide] (-0.10000,4.22559)--(11.45000,4.22559);
\node[left,font=\scriptsize] at (-0.15000,4.22559) {$4.9713$};
\draw[guide] (-0.10000,7.86293)--(11.45000,7.86293);
\node[left,font=\scriptsize] at (-0.15000,7.86293) {$9.2505$};
\node[above] at (-0.15000,-0.20000) {$z\ (m)$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 3.15.** *Biểu đồ áp lực và nội lực của tường cừ. Từ trái sang phải: áp lực ròng $p$ (kPa); lực cắt $Q$ (kN/m); mômen uốn $M$ (kNm/m). Tại cao độ neo/chống, $Q$ gián đoạn một lượng bằng phản lực ngang $F$, còn $M$ liên tục. Các biểu đồ dùng chung trục chiều sâu $z$ (m); tại mũi cừ lý thuyết, $Q=M=0$.*

#### Bước 7. Thiết kế tiết diện thép


$$\boxed{W_{yc}=\frac{1000|M_{max}|}{[\sigma]}}$$


$$W_{yc}=\frac{1000\times116.4902}{210}=\boxed{554.7151\,\mathrm{cm^3/m}}$$


$$\boxed{W_{chon}\ge W_{yc}}$$

Giả sử bảng tra có tiết diện $W=1000$ cm³/m; đây là giá trị minh họa, không gán mã sản phẩm. Kiểm tra $W=1000> 554.7151$.


$$\boxed{\sigma_{thuc}=\frac{1000|M_{max}|}{W_{chon}}}$$


$$\sigma_{thuc}=\frac{1000\times116.4902}{1000}=\boxed{116.4902\,\mathrm{MPa}}$$

Thỏa mãn điều kiện chịu uốn theo ứng suất cho phép.


---

## III. Thiết kế và kiểm tra theo hệ số an toàn

**Bảng 3.11.** *Các yêu cầu thiết kế và cách sử dụng hệ số an toàn.*

| Mục đích | Cách sử dụng |
|---|---|
| Không cho HSAT chiết giảm hoặc HSAT = 1 | Giữ nguyên thông số đất |
| Giảm sức kháng bị động | $K_p^*=K_p/HSAT$ cho sơ đồ đất rời |
| Giảm lực dính | Chỉ khi đề quy định cách giảm |
| Gia tăng chiều sâu | $D_{tk}=HSAT_D D_{lt}$ |
| Thiết kế một thanh neo/chống ngang | $N_{tk}=HSAT_N Fs$ |
| Dự trữ chịu uốn (nếu đề yêu cầu riêng) | $HSAT_M=M_{tk}/\lvert M_{max}\rvert$ |

Không mặc định dùng cùng một HSAT cho tất cả các mục đích.

### 1. Thiết kế và kiểm tra chiều sâu chôn cừ

$$\boxed{D_{tk}=HSAT_D\,D_{lt}}$$


$$D_{tk}=1.4\times2.7728=\boxed{3.8819\,\mathrm m}$$


$$\boxed{HSAT_{D,thuc}=D_{thuc}/D_{lt}}$$

Nếu đề cho chiều sâu thực tế, áp dụng tỷ số trên để kiểm tra hệ số gia tăng yêu cầu.

### 2. HSAT chịu uốn

$$\boxed{M_{tk}=W[\sigma]/1000}$$


$$\boxed{HSAT_M=M_{tk}/|M_{max}|}$$


$$\boxed{W_{yc}=1000HSAT_M\,|M_{max}|/[\sigma]}$$


$$W_{yc}=\frac{1000\times1.25\times82.4434}{210}=\boxed{490.7343\,\mathrm{cm^3/m}}$$

Chỉ nhân thêm HSAT chịu uốn khi đề yêu cầu mức dự trữ riêng; không nhân trùng hệ số đã nằm trong ứng suất cho phép.

## IV. Phương pháp Rowe – Xét độ mềm của tường cừ

Phương pháp Rowe xét sự phân phối lại mômen do độ mềm tường. Đây là phần riêng, không thay phương trình cân bằng của trình tự tính toán chính.

### 1. Trình tự tính toán

1. Từ phương pháp truyền thống xác định $D_{lt},D_{tk},F,M_{max}$.
2. Chọn các tiết diện thử, tra mômen quán tính $J$ và mômen kháng uốn $W$ trên mỗi mét dài tường.
3. Xác định $H'$ theo sơ đồ của đồ thị Rowe hoặc theo đề bài.
4. Tính độ mềm:

$$\boxed{\rho=10.91\times10^{-7}\frac{H'^4}{EJ}}$$

$H'$ (m), $E$ (MPa), $J$ (m⁴/m). Không đổi hệ đơn vị tùy ý.

$$\boxed{\log_{10}\rho=\log_{10}\left(10.91\times10^{-7}\frac{H'^4}{EJ}\right)}$$

5. Tính khả năng chịu uốn và tỷ số:

$$\boxed{M_{tk}=W[\sigma]}$$

Nếu dùng $W$ (cm³/m), $[\sigma]$ (MPa):

$$\boxed{M_{tk}\ (\mathrm{kNm/m})=\frac{W[\sigma]}{1000}}$$

$$\boxed{\frac{M_{tk}}{|M_{max}|}}$$

6. Đặt điểm $(\log_{10}\rho,M_{tk}/|M_{max}|)$ lên đồ thị thực nghiệm Rowe phù hợp điều kiện đất. Điểm phía trên đường giới hạn đạt theo phương pháp; điểm phía dưới không đạt; điểm gần đường giới hạn có thể kinh tế hơn. Lặp lại cho nhiều tiết diện.

**Bảng 3.12.** *Các đại lượng tính toán theo phương pháp Rowe.*

| Tiết diện | $J$ (m⁴/m) | $H'$ (m) | $\rho$ | $\log\rho$ | $W$ (cm³/m) | $M_{tk}$ (kNm/m) | $M_{tk}/M_{max}$ |
|---|---|---|---|---|---|---|---|
| Tiết diện 1 | Tra | Đề cho | Tính | Tính | Tra | Tính | Tính |
| Tiết diện 2 | Tra | Đề cho | Tính | Tính | Tra | Tính | Tính |

### 2. Ví dụ tính các cột của bảng Rowe

Cho $D_{lt}=2.06$ m, $D_{tk}=2.88\div2.9$ m, $F=30.86$ kN/m, $M_{max}=43.72$ kNm/m. Để minh họa phép tính, giả định thêm $H'=8$ m, $E=200000$ MPa, $J=0.0002$ m⁴/m, $W=1000$ cm³/m, $[\sigma]=210$ MPa.

$$\boxed{\rho=10.91\times10^{-7}\frac{H'^4}{EJ}}$$

$$\rho=10.91\times10^{-7}\frac{8^4}{200000\times0.0002}=\boxed{1.117184\times10^{-4}}$$

$$\boxed{\log\rho=\log_{10}(\rho)}$$

$$\log\rho=\log_{10}(1.117184\times10^{-4})\approx\boxed{-3.952}$$

$$\boxed{M_{tk}=\frac{W[\sigma]}{1000}}$$

$$M_{tk}=\frac{1000\times210}{1000}=\boxed{210\,\mathrm{kNm/m}}$$

$$\boxed{\frac{M_{tk}}{|M_{max}|}}$$

$$\frac{210}{43.72}=\boxed{4.803}$$

Cần đồ thị thực nghiệm Rowe để kết luận. Không hiệu chỉnh mômen theo phương pháp này đối với cát bời rời hoặc sét dẻo. Tỷ số trên không phải mặc định là HSAT chiết giảm $K_p$.
