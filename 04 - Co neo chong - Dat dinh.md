---
title: "Dạng 04 – Tường cừ có neo/chống cắm vào đất dính"
tags: [ho-dao-sau, tuong-cu, on-thi, co-neo]
---

# Dạng 04. Tường cừ có neo/chống cắm vào đất dính

```mermaid
flowchart TD
    A["DẠNG 04 – CÓ NEO/CHỐNG, ĐẤT DÍNH"]
    A --> B["Trường hợp 4.1<br/>Không có phụ tải (q = 0)"]
    A --> C["Trường hợp 4.2<br/>Có phụ tải phân bố đều (q > 0)"]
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

**Sơ đồ 4.1.** *Phân loại trường hợp tính toán và các yêu cầu thiết kế.*

## Mục lục

- [[#Sơ đồ làm việc của hệ neo và hệ chống]]
- [[#I. Trường hợp 4.1 – Không có phụ tải]]
- [[#II. Trường hợp 4.2 – Có phụ tải phân bố đều]]
- [[#III. Thiết kế và kiểm tra theo hệ số an toàn]]
- [[#IV. Phương pháp Rowe – Xét độ mềm của tường cừ]]

**Phạm vi:** Phương pháp gối đỡ đất tự do, một tầng neo/chống ngang, mặt đất ngang, áp lực nước hai bên cân bằng, tính trên 1 m dài tường. Cát trên ĐĐM, sét không thoát nước ở chân cừ (φu = 0). $p>0$ hướng vào hố đào; $F$ hướng ngược lại. Quy ước hình vẽ: nét gạch chéo biểu thị áp lực dương, nét gạch ngang biểu thị áp lực âm; hình chia lực có đường biên từng thành phần. Không áp dụng các công thức của phương pháp gối đỡ đất cố định, Blum hoặc Terzaghi trong sơ đồ này.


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

**Hình 4.1.** *Hai sơ đồ chống đỡ tường cừ tại cùng một cao độ: (a) thanh neo chịu kéo nằm trong đất giữ lại; (b) thanh chống chịu nén nằm trong lòng hố đào và tiếp tục đến gối đỡ đối diện. I – hố đào; II – đất giữ lại; $P$ – hợp lực áp lực đất hướng vào hố đào; $F$ – phản lực ngang của hệ neo/chống tác dụng lên tường; $N$ – lực dọc trong một thanh chống. Phản lực $F$ cùng chiều và cùng cao độ trong hai sơ đồ.*

## I. Trường hợp 4.1 – Không có phụ tải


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
\fill[black!16] (-1.8,4.199999999999999) rectangle (2.5,5.8999999999999995);
\draw[edge] (0.00000,0.00000)--(2.50000,0.00000);
\draw[edge] (-1.80000,4.20000)--(2.50000,4.20000);
\draw[line width=2.5pt] (0.00000,0.00000)--(0.00000,5.50000);
\draw[dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,1.40000)--(2.50000,1.40000);
\draw[line width=1.5pt] (0.00000,1.05000)--(2.15000,1.05000);
\draw[line width=2pt] (2.15000,0.87000)--(2.15000,1.23000);
\node[above,fill=white,inner sep=1pt] at (1.10000,1.05000) {$F$};
\node[above] at (-0.85000,1.40000) {MNN};
\node[above] at (-0.85000,4.20000) {DDM};
\node[] at (1.25000,0.37000) {$\gamma$};
\node[] at (1.25000,2.10000) {$\gamma_{sat}$};
\node[] at (1.25000,2.65000) {$\varphi$};
\node[] at (1.25000,4.58000) {$c,\ \varphi_u=0$};
\draw[dim] (-2.15000,0.00000)--(-2.15000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$H$};
\draw[dim] (-2.15000,4.20000)--(-2.15000,5.50000) node[midway,right,fill=white,inner sep=1pt] {$D$};
\draw[dim] (2.75000,0.00000)--(2.75000,1.40000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (2.75000,1.40000)--(2.75000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (-1.35000,0.00000)--(-1.35000,1.05000) node[midway,right,fill=white,inner sep=1pt] {$\ell_1$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,5.50000) {$B$};
\draw[guide] (3.40000,0.00000)--(11.40000,0.00000);
\draw[guide] (3.40000,1.05000)--(11.40000,1.05000);
\draw[guide] (3.40000,1.40000)--(11.40000,1.40000);
\draw[guide] (3.40000,4.20000)--(11.40000,4.20000);
\draw[guide] (3.40000,5.50000)--(11.40000,5.50000);
\begin{scope}
\clip (7.60000,0.00000)--(7.60000,0.00000)--(7.86031,1.40000)--(8.12062,4.20000)--(7.60000,4.20000)--cycle;
\foreach \j in {3.40000,3.56000,...,8.28062}{\draw[thin,black!75] (\j,0.00000)--({\j+4.20000},4.20000);}
\end{scope}
\draw[edge] (7.60000,0.00000)--(7.60000,0.00000)--(7.86031,1.40000)--(8.12062,4.20000)--(7.60000,4.20000)--cycle;
\begin{scope}
\clip (7.60000,4.20000)--(5.60000,4.20000)--(5.60000,5.50000)--(7.60000,5.50000)--cycle;
\foreach \j in {4.20000,4.35000,...,5.65000}{\draw[thin,black!75] (5.60000,\j)--(7.60000,\j);}
\end{scope}
\draw[edge] (7.60000,4.20000)--(5.60000,4.20000)--(5.60000,5.50000)--(7.60000,5.50000)--cycle;
\draw[line width=1.2pt] (7.60000,0.00000)--(7.60000,5.50000);
\draw[->,line width=1.4pt] (7.60000,1.05000)--(10.40000,1.05000);
\node[above,fill=white,inner sep=1pt] at (9.00000,1.05000) {$F$};
\draw[->,line width=1.4pt] (10.15000,2.66667)--(7.60000,2.66667);
\node[above,fill=white,inner sep=1pt] at (8.87500,2.66667) {$P_1$};
\draw[->,line width=1.4pt] (5.10000,4.85000)--(7.60000,4.85000);
\node[above,fill=white,inner sep=1pt] at (6.35000,4.85000) {$P_p$};
\draw[dim] (11.00000,2.66667)--(11.00000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$\bar z_1$};
\node[above] at (7.60000,0.00000) {$p_{net}$};
\node[right,fill=white,inner sep=1pt] at (7.86031,1.40000) {$\sigma'_1$};
\node[right,fill=white,inner sep=1pt] at (8.12062,4.20000) {$\sigma'_2$};
\node[below] at (5.60000,5.50000) {$-\sigma_6$};
\node[below] at (7.60000,5.50000) {$B$};
\node[left,fill=white,inner sep=1pt] at (7.60000,1.05000) {$O'$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.2.** *Sơ đồ tính toán tường cừ có một tầng neo/chống, không có phụ tải. Bên trái: hình học tường cừ, các kích thước và vị trí thanh neo chịu kéo. Bên phải: áp lực ròng, phản lực ngang $F$, hợp lực $P_1$ với cánh tay đòn $\bar z_1$ và hình chữ nhật sức kháng ròng $-\sigma_6$ dưới đáy hố đào. Sơ đồ theo phương pháp gối đỡ đất tự do; hình không theo tỷ lệ chung.*

**Bảng 4.1.** *Ký hiệu và ý nghĩa các đại lượng.*

| Ký hiệu | Ý nghĩa |
|---|---|
| $H=L_1+L_2$ | Chiều sâu hố đào |
| $L_1,L_2$ | Mặt đất–MNN; MNN–ĐĐM |
| $\ell_1$ | Độ sâu đặt neo/chống tính từ mặt đất |
| $D$ | Chiều sâu chôn cừ |
| $F$ | Phản lực ngang neo/chống trên mỗi mét dài tường |
| $P_p$ | Hợp lực sức kháng ròng phía dưới ĐĐM |
| $P_1,\bar z_1$ | Hợp lực ACD và cánh tay đòn tới ĐĐM |
| $q_0,\sigma_6$ | Áp lực phủ tại ĐĐM; sức kháng ròng trong sét |

### 2. Trình tự tính toán

#### Bước 1. Tính ứng suất và áp lực ngang


$$\boxed{\gamma'=\gamma_{sat}-\gamma_w}$$


$$\boxed{\begin{aligned}K_a&=\tan^2(45^\circ-\varphi/2)\\K_p&=\tan^2(45^\circ+\varphi/2)=1/K_a\end{aligned}}$$

**HSAT:** Không dùng $K_p$ của cát cho sét ở chân cừ. Sét không thoát nước: $K_{a,s}=K_{p,s}=1$, dùng $c$. Chỉ giảm lực dính nếu đề quy định; xem mục III.


$$\boxed{\begin{aligned}\sigma'_1&=K_a(\gamma L_1)\\\sigma'_2&=K_a(\gamma L_1+\gamma'L_2)\end{aligned}}$$


$$\boxed{q_0=\gamma L_1+\gamma'L_2}$$


$$\boxed{\sigma_6=4c-q_0=4c-(\gamma L_1+\gamma'L_2)}$$

Dưới ĐĐM: áp lực ròng $p=-\sigma_6$ (hình chữ nhật), theo quy ước dấu đã chọn.

#### Bước 2. Quy đổi biểu đồ áp lực thành hợp lực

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
\draw[dim] (5.50000,1.06667)--(5.50000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\begin{scope}
\clip (0.00000,1.60000)--(1.40000,1.60000)--(1.40000,4.80000)--(0.00000,4.80000)--cycle;
\foreach \j in {-3.20000,-3.04000,...,1.56000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (0.00000,1.60000)--(1.40000,1.60000)--(1.40000,4.80000)--(0.00000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.70000,3.07000) {$P_{2}$};
\draw[->,line width=1.4pt] (5.00000,3.20000)--(3.70000,3.20000);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.20000) {$P_{2}$};
\draw[dim] (6.30000,3.20000)--(6.30000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\begin{scope}
\clip (1.40000,1.60000)--(2.80000,4.80000)--(1.40000,4.80000)--cycle;
\foreach \j in {-1.80000,-1.64000,...,2.96000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (1.40000,1.60000)--(2.80000,4.80000)--(1.40000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (1.86667,3.60333) {$P_{3}$};
\draw[->,line width=1.4pt] (5.00000,3.73333)--(3.70000,3.73333);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.73333) {$P_{3}$};
\draw[dim] (7.10000,3.73333)--(7.10000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\draw[line width=1.2pt] (0.00000,0.00000)--(0.00000,4.80000);
\draw[line width=1.2pt] (3.70000,0.00000)--(3.70000,4.80000);
\draw[guide] (-0.65000,0.00000)--(9.70000,0.00000);
\draw[guide] (-0.65000,1.60000)--(9.70000,1.60000);
\draw[guide] (-0.65000,4.80000)--(9.70000,4.80000);
\node[right,fill=white,inner sep=1pt] at (1.40000,1.60000) {$\sigma'_1$};
\node[right,fill=white,inner sep=1pt] at (2.80000,4.80000) {$\sigma'_2$};
\draw[dim] (-0.90000,0.00000)--(-0.90000,1.60000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.90000,1.60000)--(-0.90000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\node[below] at (0.00000,4.80000) {$C$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.3.** *Quy đổi biểu đồ áp lực thành hợp lực. Bên trái: phân chia diện tích áp lực dương thành 3 thành phần. Bên phải: các lực $P_i$ và cánh tay đòn $a_i$ đo đến đáy hố đào C.*

**Bảng 4.2.** *Hợp lực thành phần và cánh tay đòn.*

| Hình | Hợp lực thành phần | Cánh tay đòn |
|---|---|---|
| Tam giác 1 | $P_1=\frac{\sigma'_1L_1}{2}$ | $a_1=L_1/3+L_2$ |
| Chữ nhật 2 | $P_2=\sigma'_1 L_2$ | $a_2=L_2/2$ |
| Tam giác 3 | $P_3=\frac{(\sigma'_2-\sigma'_1)L_2}{2}$ | $a_3=L_2/3$ |


$$\boxed{\begin{aligned}P&=\sum_iP_i\\\bar z_1&=\frac{\sum_iP_i a_i}{P}\end{aligned}}$$

Từ Bước 3, dùng $P_1=P$ là **tổng hợp lực**, không phải riêng lực thành phần thứ nhất.

#### Bước 3. Giải phương trình tìm $D$


$$\boxed{\sigma_6D^2+2\sigma_6D(L_1+L_2-\ell_1)-2P_1(L_1+L_2-\ell_1-\bar z_1)=0}$$

Chọn nghiệm thực dương phù hợp.

#### Bước 4. Thiết kế chiều sâu chôn cừ


$$\boxed{\begin{aligned}D_{lt}&=D\\D_{tk}&=HSAT_D D_{lt}\\L_{cu}&=L_1+L_2+D_{tk}\end{aligned}}$$

Hệ số gia tăng lấy theo đề (thường 1.3–1.4).

#### Bước 5. Tính phản lực ngang và lực dọc thanh neo/chống


$$\boxed{P_p=\sigma_6D_{lt}}$$


$$\boxed{F=P_1-P_p}$$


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

**Hình 4.4.** *Mặt bằng bố trí hệ thanh chống ngang. Các thanh chống nối hai tường cừ đối diện, bố trí cách nhau một khoảng $s$; $N$ là lực dọc trong một thanh chống.*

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

**Bảng 4.3.** *Thông số áp lực dùng để xác định nội lực từng đoạn.*

| Đoạn | $p_i$ | $m$ | Chiều dài |
|---|---|---|---|
| MĐ – MNN | $0$ | $K_a\gamma$ | $L_1$ |
| MNN – ĐĐM | $\sigma'_1$ | $K_a\gamma'$ | $L_2$ |
| ĐĐM – B | $-\sigma_6$ | $0$ | $D_{lt}$ |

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

### 3. Ví dụ 4.1 – Không có phụ tải

Cho tường cừ cắm vào sét, lớp cát phía trên có dung trọng bão hòa 18 kN/m³. Tính trên 1 m dài tường; áp lực nước hai bên cân bằng.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0)--(2.5,0)--(2.5,4.199999999999999)--(0,4.199999999999999)--cycle;
\fill[black!16] (-1.8,4.199999999999999) rectangle (2.5,5.8999999999999995);
\draw[edge] (0.00000,0.00000)--(2.50000,0.00000);
\draw[edge] (-1.80000,4.20000)--(2.50000,4.20000);
\draw[line width=2.5pt] (0.00000,0.00000)--(0.00000,5.50000);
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
\node[] at (1.25000,2.65000) {$\varphi=26^\circ$};
\node[] at (1.25000,4.58000) {$c=40,\ \varphi_u=0$};
\draw[dim] (-2.15000,0.00000)--(-2.15000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$H=6$};
\draw[dim] (-2.15000,4.20000)--(-2.15000,5.50000) node[midway,right,fill=white,inner sep=1pt] {$D=?$};
\draw[dim] (2.75000,0.00000)--(2.75000,1.40000) node[midway,right,fill=white,inner sep=1pt] {$L_1=2$};
\draw[dim] (2.75000,1.40000)--(2.75000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$L_2=4$};
\draw[dim] (-1.35000,0.00000)--(-1.35000,1.05000) node[midway,right,fill=white,inner sep=1pt] {$\ell_1=1.5$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,5.50000) {$B$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.5.** *Sơ đồ hình học và thông số của bài toán không có phụ tải. Các kích thước hố đào, cao độ thanh chống, mực nước ngầm và chỉ tiêu cơ lý của đất. Thanh chống chịu nén nằm bên trái tường, nét gãy biểu thị phần tiếp tục đến gối đỡ đối diện. Chiều sâu chôn cừ cần xác định; dung trọng tính bằng kN/m³, các đại lượng ứng suất tính bằng kPa.*

**Bảng 4.4.** *Thông số đầu vào của bài toán.*

| Thông số | Giá trị |
|---|---|
| $L_1,L_2,H$ | 2; 4; 6 m |
| $\ell_1$ | 1.5 m |
| $\gamma,\gamma_{sat},\gamma_w$ | 16; 18; 10 kN/m³ |
| $\varphi$ của cát | 26° |
| $c,\varphi_u,\gamma_{sat,s}$ của sét | 40 kPa; 0°; 20 kN/m³ |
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


$$\begin{aligned}K_a&=\tan^2(45^\circ-26^\circ/2)=\boxed{0.3905}\\K_p&=1/0.3905\approx\boxed{2.5611}\end{aligned}$$


$$\boxed{\begin{aligned}\sigma'_1&=K_a(\gamma L_1)\\\sigma'_2&=K_a(\gamma L_1+\gamma'L_2)\end{aligned}}$$


$$\begin{aligned}\sigma'_1&=0.3905(16\times2)=\boxed{12.4948}\\\sigma'_2&=0.3905(16\times2+8\times4)=\boxed{24.9895}\end{aligned}$$

Đơn vị áp lực: kPa. Các phép tính sử dụng số chưa làm tròn.


$$\boxed{q_0=\gamma L_1+\gamma'L_2}$$


$$q_0=16\times2+8\times4=\boxed{64\,\mathrm{kPa}}$$


$$\boxed{\sigma_6=4c-q_0}$$


$$\sigma_6=4\times40-64=\boxed{96\,\mathrm{kPa}}$$

#### Bước 2. Tính hợp lực và cánh tay đòn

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
\draw[dim] (5.50000,1.06667)--(5.50000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\begin{scope}
\clip (0.00000,1.60000)--(1.40000,1.60000)--(1.40000,4.80000)--(0.00000,4.80000)--cycle;
\foreach \j in {-3.20000,-3.04000,...,1.56000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (0.00000,1.60000)--(1.40000,1.60000)--(1.40000,4.80000)--(0.00000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.70000,3.07000) {$P_{2}$};
\draw[->,line width=1.4pt] (5.00000,3.20000)--(3.70000,3.20000);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.20000) {$P_{2}$};
\draw[dim] (6.30000,3.20000)--(6.30000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\begin{scope}
\clip (1.40000,1.60000)--(2.80000,4.80000)--(1.40000,4.80000)--cycle;
\foreach \j in {-1.80000,-1.64000,...,2.96000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (1.40000,1.60000)--(2.80000,4.80000)--(1.40000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (1.86667,3.60333) {$P_{3}$};
\draw[->,line width=1.4pt] (5.00000,3.73333)--(3.70000,3.73333);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.73333) {$P_{3}$};
\draw[dim] (7.10000,3.73333)--(7.10000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\draw[line width=1.2pt] (0.00000,0.00000)--(0.00000,4.80000);
\draw[line width=1.2pt] (3.70000,0.00000)--(3.70000,4.80000);
\draw[guide] (-0.65000,0.00000)--(9.70000,0.00000);
\draw[guide] (-0.65000,1.60000)--(9.70000,1.60000);
\draw[guide] (-0.65000,4.80000)--(9.70000,4.80000);
\node[right,fill=white,inner sep=1pt] at (1.40000,1.60000) {$12.4948$};
\node[right,fill=white,inner sep=1pt] at (2.80000,4.80000) {$24.9895$};
\draw[dim] (-0.90000,0.00000)--(-0.90000,1.60000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.90000,1.60000)--(-0.90000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\node[below] at (0.00000,4.80000) {$C$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.6.** *Phân chia biểu đồ áp lực trong ví dụ. Bên trái: biểu đồ áp lực (kPa) được chia thành 3 phần. Bên phải: các hợp lực $P_i$ và cánh tay đòn tương ứng đến đáy hố đào C.*

$$\boxed{\begin{aligned}P_1&=\frac{\sigma'_1L_1}{2}\\P_2&=\sigma'_1 L_2\\P_3&=\frac{(\sigma'_2-\sigma'_1)L_2}{2}\end{aligned}}$$


$$\boxed{\begin{aligned}a_1&=L_1/3+L_2\\a_2&=L_2/2\\a_3&=L_2/3\end{aligned}}$$


$$\begin{aligned}P_1&=12.4948\times2/2=12.4948\\P_2&=12.4948\times4=49.9791\\P_3&=(24.9895-12.4948)\times4/2=24.9895\end{aligned}$$


$$\begin{aligned}a_1&=2/3+4=4.6667\\a_2&=4/2=2\\a_3&=4/3=1.3333\end{aligned}$$

**Bảng 4.5.** *Tính hợp lực và mômen của các thành phần.*

| Hình | $P_i$ (kN/m) | $a_i$ (m) | $P_ia_i$ (kNm/m) |
|---|---:|---:|---:|
| 1 | 12.4948 | 4.6667 | 58.3089 |
| 2 | 49.9791 | 2 | 99.9582 |
| 3 | 24.9895 | 1.3333 | 33.3194 |
| **Tổng** | **87.4634** | — | **191.5865** |


$$\boxed{P=\sum_iP_i,\qquad \bar z_1=\frac{\sum_iP_i a_i}{P}}$$


$$\begin{aligned}P&=12.4948+49.9791+24.9895\approx\boxed{87.4634\,\mathrm{kN/m}}\\\bar z_1&=\frac{191.5865}{87.4634}=\boxed{2.1905\,\mathrm m}\end{aligned}$$

Từ đây $P_1=P=87.4634$ kN/m.

#### Bước 3. Giải phương trình tìm chiều sâu


$$\boxed{\sigma_6D^2+2\sigma_6D(L_1+L_2-\ell_1)-2P_1(L_1+L_2-\ell_1-\bar z_1)=0}$$


$$\begin{aligned}96D^2+2(96)D(6-1.5)&\\-2(87.4634)(6-1.5-2.1905)&=0\end{aligned}$$


$$96D^2+864D-403.9977=0$$


$$\boxed{D=0.4455\,\mathrm m}$$

#### Bước 4. Thiết kế chiều sâu chôn cừ


$$\boxed{\begin{aligned}D_{lt}&=D\\D_{tk}&=HSAT_D\,D_{lt}\\L_{cu}&=H+D_{tk}\end{aligned}}$$


$$\begin{aligned}D_{lt}&=0.4455=\boxed{0.4455}\\D_{tk}&=1.3\times0.4455=\boxed{0.5792}\\L_{cu}&=6+0.5792=\boxed{6.5792}\end{aligned}$$

Đơn vị: m.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0)--(2.5,0)--(2.5,4.199999999999999)--(0,4.199999999999999)--cycle;
\fill[black!16] (-1.8,4.199999999999999) rectangle (2.5,5.8999999999999995);
\draw[edge] (0.00000,0.00000)--(2.50000,0.00000);
\draw[edge] (-1.80000,4.20000)--(2.50000,4.20000);
\draw[line width=2.5pt] (0.00000,0.00000)--(0.00000,5.50000);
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
\node[] at (1.25000,2.65000) {$\varphi=26^\circ$};
\node[] at (1.25000,4.58000) {$c=40,\ \varphi_u=0$};
\draw[dim] (-2.15000,0.00000)--(-2.15000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$H=6$};
\draw[dim] (-2.15000,4.20000)--(-2.15000,5.50000) node[midway,right,fill=white,inner sep=1pt] {$D=0.4455$};
\draw[dim] (2.75000,0.00000)--(2.75000,1.40000) node[midway,right,fill=white,inner sep=1pt] {$L_1=2$};
\draw[dim] (2.75000,1.40000)--(2.75000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$L_2=4$};
\draw[dim] (-1.35000,0.00000)--(-1.35000,1.05000) node[midway,right,fill=white,inner sep=1pt] {$\ell_1=1.5$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,5.50000) {$B$};
\draw[guide] (3.40000,0.00000)--(11.40000,0.00000);
\draw[guide] (3.40000,1.05000)--(11.40000,1.05000);
\draw[guide] (3.40000,1.40000)--(11.40000,1.40000);
\draw[guide] (3.40000,4.20000)--(11.40000,4.20000);
\draw[guide] (3.40000,5.50000)--(11.40000,5.50000);
\begin{scope}
\clip (7.60000,0.00000)--(7.60000,0.00000)--(7.86031,1.40000)--(8.12062,4.20000)--(7.60000,4.20000)--cycle;
\foreach \j in {3.40000,3.56000,...,8.28062}{\draw[thin,black!75] (\j,0.00000)--({\j+4.20000},4.20000);}
\end{scope}
\draw[edge] (7.60000,0.00000)--(7.60000,0.00000)--(7.86031,1.40000)--(8.12062,4.20000)--(7.60000,4.20000)--cycle;
\begin{scope}
\clip (7.60000,4.20000)--(5.60000,4.20000)--(5.60000,5.50000)--(7.60000,5.50000)--cycle;
\foreach \j in {4.20000,4.35000,...,5.65000}{\draw[thin,black!75] (5.60000,\j)--(7.60000,\j);}
\end{scope}
\draw[edge] (7.60000,4.20000)--(5.60000,4.20000)--(5.60000,5.50000)--(7.60000,5.50000)--cycle;
\draw[line width=1.2pt] (7.60000,0.00000)--(7.60000,5.50000);
\draw[->,line width=1.4pt] (7.60000,1.05000)--(10.40000,1.05000);
\node[above,fill=white,inner sep=1pt] at (9.00000,1.05000) {$F$};
\draw[->,line width=1.4pt] (10.15000,2.66667)--(7.60000,2.66667);
\node[above,fill=white,inner sep=1pt] at (8.87500,2.66667) {$P_1$};
\draw[->,line width=1.4pt] (5.10000,4.85000)--(7.60000,4.85000);
\node[above,fill=white,inner sep=1pt] at (6.35000,4.85000) {$P_p$};
\draw[dim] (11.00000,2.66667)--(11.00000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$\bar z_1$};
\node[above] at (7.60000,0.00000) {$p_{net}$};
\node[right,fill=white,inner sep=1pt] at (7.86031,1.40000) {$12.4948$};
\node[right,fill=white,inner sep=1pt] at (8.12062,4.20000) {$24.9895$};
\node[below] at (5.60000,5.50000) {$-96$};
\node[below] at (7.60000,5.50000) {$B$};
\node[left,fill=white,inner sep=1pt] at (7.60000,1.05000) {$O'$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.7.** *Biểu đồ áp lực tại chiều sâu chôn cừ lý thuyết. Bên trái: sơ đồ tường cừ có thanh chống nằm trong hố đào. Bên phải: áp lực ròng (kPa), phản lực ngang $F$, hợp lực $P_1$ và hình chữ nhật sức kháng ròng $-\sigma_6$ dưới đáy hố đào. Chiều sâu trên hình không bao gồm phần gia tăng thiết kế; đoạn ngàm có thể được phóng đại để dễ đọc.*

#### Bước 5. Tính phản lực ngang và lực dọc thanh neo/chống


$$\boxed{P_p=\sigma_6D_{lt}}$$


$$P_p=96\times0.4455=\boxed{42.7713\,\mathrm{kN/m}}$$


$$\boxed{F=P_1-P_p}$$


$$F=87.4634-42.7713=\boxed{44.6921\,\mathrm{kN/m}}$$


$$\boxed{N=Fs,\qquad N_{tk}=HSAT_N\,Fs}$$


$$\begin{aligned}N&=44.6921\times3=\boxed{134.0764\,\mathrm{kN}}\\N_{tk}&=1.25\times44.6921\times3=\boxed{167.5955\,\mathrm{kN}}\end{aligned}$$

#### Bước 6. Tính mômen lớn nhất

**Tìm mặt cắt $Q=0$:** thử mặt cắt dưới MNN, trên ĐĐM và dưới cao độ neo/chống.

$$\boxed{\begin{aligned}Q(z)&=\frac{\sigma'_1L_1}{2}\\&+\sigma'_1(z-L_1)+\frac{K_a\gamma'(z-L_1)^2}{2}-F=0\end{aligned}}$$


$$\begin{aligned}0&=12.4948+12.4948(z-2)\\&+1.5618(z-2)^2-44.6921\end{aligned}$$


$$\boxed{z=4.051\,\mathrm m}$$

Nghiệm nằm trong đoạn MNN–ĐĐM, dưới cao độ neo/chống.


$$\boxed{\begin{aligned}M(z)&=\frac{\sigma'_1L_1}{2}(z-2L_1/3)\\&+\frac{\sigma'_1(z-L_1)^2}{2}+\frac{K_a\gamma'(z-L_1)^3}{6}\\&-F(z-\ell_1)\end{aligned}}$$


$$\begin{aligned}M(4.051)&=12.4948\times2/2(4.051-4/3)\\&+\frac{12.4948(4.051-2)^2}{2}\\&+\frac{0.3905\times8(4.051-2)^3}{6}\\&-44.6921(4.051-1.5)\\&=\boxed{-49.281\,\mathrm{kNm/m}}\end{aligned}$$

Mômen tại neo (liên tục, lấy phần tải phía trên neo):

$$\boxed{M(\ell_1)=K_a\gamma\ell_1^3/6}$$


$$M(1.5)=0.3905\times16\times1.5^3/6=\boxed{3.5142\,\mathrm{kNm/m}}$$

Mômen tại đỉnh và mũi cừ lý thuyết bằng 0. So sánh trị tuyệt đối:

$$\boxed{|M_{max}|=\max(|M(z)|,|M(\ell_1)|)}$$


$$|M_{max}|=\max(49.281,3.5142)=\boxed{49.281\,\mathrm{kNm/m}}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\node[above] at (1.80000,-0.20000) {$p\ (\mathrm{kPa})$};
\draw[line width=1.1pt] (1.80000,0.00000)--(1.80000,5.47870);
\fill[black!9] (1.80000,0.00000)--(1.80000,0.00000)--(1.80406,0.03424)--(1.80813,0.06848)--(1.81219,0.10273)--(1.81625,0.13697)--(1.82032,0.17121)--(1.82438,0.20545)--(1.82844,0.23969)--(1.83251,0.27394)--(1.83657,0.30818)--(1.84063,0.34242)--(1.84470,0.37666)--(1.84876,0.41090)--(1.85283,0.44514)--(1.85689,0.47939)--(1.86095,0.51363)--(1.86502,0.54787)--(1.86908,0.58211)--(1.87314,0.61635)--(1.87721,0.65060)--(1.88127,0.68484)--(1.88533,0.71908)--(1.88940,0.75332)--(1.89346,0.78756)--(1.89752,0.82181)--(1.90159,0.85605)--(1.90565,0.89029)--(1.90971,0.92453)--(1.91378,0.95877)--(1.91784,0.99302)--(1.92190,1.02726)--(1.92597,1.06150)--(1.93003,1.09574)--(1.93409,1.12998)--(1.93816,1.16422)--(1.94222,1.19847)--(1.94629,1.23271)--(1.95035,1.26695)--(1.95130,1.27500)--(1.95441,1.30119)--(1.95848,1.33543)--(1.96254,1.36968)--(1.96660,1.40392)--(1.97067,1.43816)--(1.97473,1.47240)--(1.97879,1.50664)--(1.98286,1.54089)--(1.98692,1.57513)--(1.99098,1.60937)--(1.99505,1.64361)--(1.99911,1.67785)--(2.00174,1.70000)--(2.00246,1.71210)--(2.00449,1.74634)--(2.00652,1.78058)--(2.00855,1.81482)--(2.01058,1.84906)--(2.01261,1.88330)--(2.01465,1.91755)--(2.01668,1.95179)--(2.01871,1.98603)--(2.02074,2.02027)--(2.02277,2.05451)--(2.02481,2.08876)--(2.02684,2.12300)--(2.02887,2.15724)--(2.03090,2.19148)--(2.03293,2.22572)--(2.03496,2.25997)--(2.03700,2.29421)--(2.03903,2.32845)--(2.04106,2.36269)--(2.04309,2.39693)--(2.04512,2.43117)--(2.04715,2.46542)--(2.04919,2.49966)--(2.05122,2.53390)--(2.05325,2.56814)--(2.05528,2.60238)--(2.05731,2.63663)--(2.05934,2.67087)--(2.06138,2.70511)--(2.06341,2.73935)--(2.06544,2.77359)--(2.06747,2.80784)--(2.06950,2.84208)--(2.07154,2.87632)--(2.07357,2.91056)--(2.07560,2.94480)--(2.07763,2.97905)--(2.07966,3.01329)--(2.08169,3.04753)--(2.08373,3.08177)--(2.08576,3.11601)--(2.08779,3.15025)--(2.08982,3.18450)--(2.09185,3.21874)--(2.09388,3.25298)--(2.09592,3.28722)--(2.09795,3.32146)--(2.09998,3.35571)--(2.10201,3.38995)--(2.10404,3.42419)--(2.10518,3.44337)--(2.10607,3.45843)--(2.10811,3.49267)--(2.11014,3.52692)--(2.11217,3.56116)--(2.11420,3.59540)--(2.11623,3.62964)--(2.11827,3.66388)--(2.12030,3.69813)--(2.12233,3.73237)--(2.12436,3.76661)--(2.12639,3.80085)--(2.12842,3.83509)--(2.13046,3.86933)--(2.13249,3.90358)--(2.13452,3.93782)--(2.13655,3.97206)--(2.13858,4.00630)--(2.14061,4.04054)--(2.14265,4.07479)--(2.14468,4.10903)--(2.14671,4.14327)--(2.14874,4.17751)--(2.15077,4.21175)--(2.15280,4.24600)--(2.15484,4.28024)--(2.15687,4.31448)--(2.15890,4.34872)--(2.16093,4.38296)--(2.16296,4.41721)--(2.16500,4.45145)--(2.16703,4.48569)--(2.16906,4.51993)--(2.17109,4.55417)--(2.17312,4.58841)--(2.17515,4.62266)--(2.17719,4.65690)--(2.17922,4.69114)--(2.18125,4.72538)--(2.18328,4.75962)--(2.18531,4.79387)--(2.18734,4.82811)--(2.18938,4.86235)--(2.19141,4.89659)--(2.19344,4.93083)--(2.19547,4.96508)--(2.19750,4.99932)--(2.19953,5.03356)--(2.20157,5.06780)--(2.20348,5.10000)--(0.25000,5.10000)--(0.25000,5.10204)--(0.25000,5.13629)--(0.25000,5.17053)--(0.25000,5.20477)--(0.25000,5.23901)--(0.25000,5.27325)--(0.25000,5.30749)--(0.25000,5.34174)--(0.25000,5.37598)--(0.25000,5.41022)--(0.25000,5.44446)--(0.25000,5.47870)--(1.80000,5.47870)--cycle;
\draw[edge] (1.80000,0.00000)--(1.80406,0.03424)--(1.80813,0.06848)--(1.81219,0.10273)--(1.81625,0.13697)--(1.82032,0.17121)--(1.82438,0.20545)--(1.82844,0.23969)--(1.83251,0.27394)--(1.83657,0.30818)--(1.84063,0.34242)--(1.84470,0.37666)--(1.84876,0.41090)--(1.85283,0.44514)--(1.85689,0.47939)--(1.86095,0.51363)--(1.86502,0.54787)--(1.86908,0.58211)--(1.87314,0.61635)--(1.87721,0.65060)--(1.88127,0.68484)--(1.88533,0.71908)--(1.88940,0.75332)--(1.89346,0.78756)--(1.89752,0.82181)--(1.90159,0.85605)--(1.90565,0.89029)--(1.90971,0.92453)--(1.91378,0.95877)--(1.91784,0.99302)--(1.92190,1.02726)--(1.92597,1.06150)--(1.93003,1.09574)--(1.93409,1.12998)--(1.93816,1.16422)--(1.94222,1.19847)--(1.94629,1.23271)--(1.95035,1.26695)--(1.95130,1.27500)--(1.95441,1.30119)--(1.95848,1.33543)--(1.96254,1.36968)--(1.96660,1.40392)--(1.97067,1.43816)--(1.97473,1.47240)--(1.97879,1.50664)--(1.98286,1.54089)--(1.98692,1.57513)--(1.99098,1.60937)--(1.99505,1.64361)--(1.99911,1.67785)--(2.00174,1.70000)--(2.00246,1.71210)--(2.00449,1.74634)--(2.00652,1.78058)--(2.00855,1.81482)--(2.01058,1.84906)--(2.01261,1.88330)--(2.01465,1.91755)--(2.01668,1.95179)--(2.01871,1.98603)--(2.02074,2.02027)--(2.02277,2.05451)--(2.02481,2.08876)--(2.02684,2.12300)--(2.02887,2.15724)--(2.03090,2.19148)--(2.03293,2.22572)--(2.03496,2.25997)--(2.03700,2.29421)--(2.03903,2.32845)--(2.04106,2.36269)--(2.04309,2.39693)--(2.04512,2.43117)--(2.04715,2.46542)--(2.04919,2.49966)--(2.05122,2.53390)--(2.05325,2.56814)--(2.05528,2.60238)--(2.05731,2.63663)--(2.05934,2.67087)--(2.06138,2.70511)--(2.06341,2.73935)--(2.06544,2.77359)--(2.06747,2.80784)--(2.06950,2.84208)--(2.07154,2.87632)--(2.07357,2.91056)--(2.07560,2.94480)--(2.07763,2.97905)--(2.07966,3.01329)--(2.08169,3.04753)--(2.08373,3.08177)--(2.08576,3.11601)--(2.08779,3.15025)--(2.08982,3.18450)--(2.09185,3.21874)--(2.09388,3.25298)--(2.09592,3.28722)--(2.09795,3.32146)--(2.09998,3.35571)--(2.10201,3.38995)--(2.10404,3.42419)--(2.10518,3.44337)--(2.10607,3.45843)--(2.10811,3.49267)--(2.11014,3.52692)--(2.11217,3.56116)--(2.11420,3.59540)--(2.11623,3.62964)--(2.11827,3.66388)--(2.12030,3.69813)--(2.12233,3.73237)--(2.12436,3.76661)--(2.12639,3.80085)--(2.12842,3.83509)--(2.13046,3.86933)--(2.13249,3.90358)--(2.13452,3.93782)--(2.13655,3.97206)--(2.13858,4.00630)--(2.14061,4.04054)--(2.14265,4.07479)--(2.14468,4.10903)--(2.14671,4.14327)--(2.14874,4.17751)--(2.15077,4.21175)--(2.15280,4.24600)--(2.15484,4.28024)--(2.15687,4.31448)--(2.15890,4.34872)--(2.16093,4.38296)--(2.16296,4.41721)--(2.16500,4.45145)--(2.16703,4.48569)--(2.16906,4.51993)--(2.17109,4.55417)--(2.17312,4.58841)--(2.17515,4.62266)--(2.17719,4.65690)--(2.17922,4.69114)--(2.18125,4.72538)--(2.18328,4.75962)--(2.18531,4.79387)--(2.18734,4.82811)--(2.18938,4.86235)--(2.19141,4.89659)--(2.19344,4.93083)--(2.19547,4.96508)--(2.19750,4.99932)--(2.19953,5.03356)--(2.20157,5.06780)--(2.20348,5.10000)--(0.25000,5.10000)--(0.25000,5.10204)--(0.25000,5.13629)--(0.25000,5.17053)--(0.25000,5.20477)--(0.25000,5.23901)--(0.25000,5.27325)--(0.25000,5.30749)--(0.25000,5.34174)--(0.25000,5.37598)--(0.25000,5.41022)--(0.25000,5.44446)--(0.25000,5.47870);
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (1.80000,0.00000) {$0$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (2.00174,1.70000) {$12.4948$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (0.25000,5.10000) {$-96$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (0.25000,5.47870) {$-96$};
\node[above] at (5.70000,-0.20000) {$Q\ (\mathrm{kN/m})$};
\draw[line width=1.1pt] (5.70000,0.00000)--(5.70000,5.47870);
\fill[black!9] (5.70000,0.00000)--(5.70000,0.00000)--(5.70018,0.03424)--(5.70073,0.06848)--(5.70165,0.10273)--(5.70294,0.13697)--(5.70459,0.17121)--(5.70661,0.20545)--(5.70900,0.23969)--(5.71176,0.27394)--(5.71488,0.30818)--(5.71837,0.34242)--(5.72223,0.37666)--(5.72645,0.41090)--(5.73105,0.44514)--(5.73601,0.47939)--(5.74133,0.51363)--(5.74703,0.54787)--(5.75309,0.58211)--(5.75952,0.61635)--(5.76632,0.65060)--(5.77348,0.68484)--(5.78101,0.71908)--(5.78891,0.75332)--(5.79718,0.78756)--(5.80582,0.82181)--(5.81482,0.85605)--(5.82419,0.89029)--(5.83392,0.92453)--(5.84403,0.95877)--(5.85450,0.99302)--(5.86534,1.02726)--(5.87654,1.06150)--(5.88812,1.09574)--(5.90006,1.12998)--(5.91237,1.16422)--(5.92504,1.19847)--(5.93808,1.23271)--(5.95149,1.26695)--(5.95470,1.27500)--(4.33509,1.27500)--(4.34566,1.30119)--(4.35981,1.33543)--(4.37432,1.36968)--(4.38920,1.40392)--(4.40445,1.43816)--(4.42006,1.47240)--(4.43605,1.50664)--(4.45240,1.54089)--(4.46911,1.57513)--(4.48620,1.60937)--(4.50365,1.64361)--(4.52147,1.67785)--(4.53319,1.70000)--(4.53965,1.71210)--(4.55804,1.74634)--(4.57663,1.78058)--(4.59539,1.81482)--(4.61434,1.84906)--(4.63347,1.88330)--(4.65279,1.91755)--(4.67229,1.95179)--(4.69197,1.98603)--(4.71184,2.02027)--(4.73189,2.05451)--(4.75212,2.08876)--(4.77254,2.12300)--(4.79315,2.15724)--(4.81393,2.19148)--(4.83490,2.22572)--(4.85605,2.25997)--(4.87739,2.29421)--(4.89891,2.32845)--(4.92062,2.36269)--(4.94250,2.39693)--(4.96458,2.43117)--(4.98683,2.46542)--(5.00927,2.49966)--(5.03189,2.53390)--(5.05470,2.56814)--(5.07769,2.60238)--(5.10086,2.63663)--(5.12422,2.67087)--(5.14776,2.70511)--(5.17149,2.73935)--(5.19540,2.77359)--(5.21949,2.80784)--(5.24377,2.84208)--(5.26823,2.87632)--(5.29287,2.91056)--(5.31770,2.94480)--(5.34271,2.97905)--(5.36790,3.01329)--(5.39328,3.04753)--(5.41884,3.08177)--(5.44459,3.11601)--(5.47052,3.15025)--(5.49663,3.18450)--(5.52293,3.21874)--(5.54941,3.25298)--(5.57608,3.28722)--(5.60292,3.32146)--(5.62996,3.35571)--(5.65717,3.38995)--(5.68457,3.42419)--(5.70000,3.44337)--(5.71215,3.45843)--(5.73992,3.49267)--(5.76787,3.52692)--(5.79600,3.56116)--(5.82432,3.59540)--(5.85282,3.62964)--(5.88151,3.66388)--(5.91038,3.69813)--(5.93943,3.73237)--(5.96867,3.76661)--(5.99809,3.80085)--(6.02769,3.83509)--(6.05748,3.86933)--(6.08745,3.90358)--(6.11760,3.93782)--(6.14794,3.97206)--(6.17847,4.00630)--(6.20917,4.04054)--(6.24006,4.07479)--(6.27113,4.10903)--(6.30239,4.14327)--(6.33383,4.17751)--(6.36546,4.21175)--(6.39727,4.24600)--(6.42926,4.28024)--(6.46143,4.31448)--(6.49379,4.34872)--(6.52634,4.38296)--(6.55906,4.41721)--(6.59197,4.45145)--(6.62507,4.48569)--(6.65835,4.51993)--(6.69181,4.55417)--(6.72545,4.58841)--(6.75928,4.62266)--(6.79329,4.65690)--(6.82749,4.69114)--(6.86187,4.72538)--(6.89643,4.75962)--(6.93118,4.79387)--(6.96611,4.82811)--(7.00123,4.86235)--(7.03653,4.89659)--(7.07201,4.93083)--(7.10768,4.96508)--(7.14353,4.99932)--(7.17956,5.03356)--(7.21578,5.06780)--(7.25000,5.10000)--(7.24164,5.10204)--(7.10149,5.13629)--(6.96134,5.17053)--(6.82119,5.20477)--(6.68104,5.23901)--(6.54089,5.27325)--(6.40074,5.30749)--(6.26060,5.34174)--(6.12045,5.37598)--(5.98030,5.41022)--(5.84015,5.44446)--(5.70000,5.47870)--(5.70000,5.47870)--cycle;
\draw[edge] (5.70000,0.00000)--(5.70018,0.03424)--(5.70073,0.06848)--(5.70165,0.10273)--(5.70294,0.13697)--(5.70459,0.17121)--(5.70661,0.20545)--(5.70900,0.23969)--(5.71176,0.27394)--(5.71488,0.30818)--(5.71837,0.34242)--(5.72223,0.37666)--(5.72645,0.41090)--(5.73105,0.44514)--(5.73601,0.47939)--(5.74133,0.51363)--(5.74703,0.54787)--(5.75309,0.58211)--(5.75952,0.61635)--(5.76632,0.65060)--(5.77348,0.68484)--(5.78101,0.71908)--(5.78891,0.75332)--(5.79718,0.78756)--(5.80582,0.82181)--(5.81482,0.85605)--(5.82419,0.89029)--(5.83392,0.92453)--(5.84403,0.95877)--(5.85450,0.99302)--(5.86534,1.02726)--(5.87654,1.06150)--(5.88812,1.09574)--(5.90006,1.12998)--(5.91237,1.16422)--(5.92504,1.19847)--(5.93808,1.23271)--(5.95149,1.26695)--(5.95470,1.27500)--(4.33509,1.27500)--(4.34566,1.30119)--(4.35981,1.33543)--(4.37432,1.36968)--(4.38920,1.40392)--(4.40445,1.43816)--(4.42006,1.47240)--(4.43605,1.50664)--(4.45240,1.54089)--(4.46911,1.57513)--(4.48620,1.60937)--(4.50365,1.64361)--(4.52147,1.67785)--(4.53319,1.70000)--(4.53965,1.71210)--(4.55804,1.74634)--(4.57663,1.78058)--(4.59539,1.81482)--(4.61434,1.84906)--(4.63347,1.88330)--(4.65279,1.91755)--(4.67229,1.95179)--(4.69197,1.98603)--(4.71184,2.02027)--(4.73189,2.05451)--(4.75212,2.08876)--(4.77254,2.12300)--(4.79315,2.15724)--(4.81393,2.19148)--(4.83490,2.22572)--(4.85605,2.25997)--(4.87739,2.29421)--(4.89891,2.32845)--(4.92062,2.36269)--(4.94250,2.39693)--(4.96458,2.43117)--(4.98683,2.46542)--(5.00927,2.49966)--(5.03189,2.53390)--(5.05470,2.56814)--(5.07769,2.60238)--(5.10086,2.63663)--(5.12422,2.67087)--(5.14776,2.70511)--(5.17149,2.73935)--(5.19540,2.77359)--(5.21949,2.80784)--(5.24377,2.84208)--(5.26823,2.87632)--(5.29287,2.91056)--(5.31770,2.94480)--(5.34271,2.97905)--(5.36790,3.01329)--(5.39328,3.04753)--(5.41884,3.08177)--(5.44459,3.11601)--(5.47052,3.15025)--(5.49663,3.18450)--(5.52293,3.21874)--(5.54941,3.25298)--(5.57608,3.28722)--(5.60292,3.32146)--(5.62996,3.35571)--(5.65717,3.38995)--(5.68457,3.42419)--(5.70000,3.44337)--(5.71215,3.45843)--(5.73992,3.49267)--(5.76787,3.52692)--(5.79600,3.56116)--(5.82432,3.59540)--(5.85282,3.62964)--(5.88151,3.66388)--(5.91038,3.69813)--(5.93943,3.73237)--(5.96867,3.76661)--(5.99809,3.80085)--(6.02769,3.83509)--(6.05748,3.86933)--(6.08745,3.90358)--(6.11760,3.93782)--(6.14794,3.97206)--(6.17847,4.00630)--(6.20917,4.04054)--(6.24006,4.07479)--(6.27113,4.10903)--(6.30239,4.14327)--(6.33383,4.17751)--(6.36546,4.21175)--(6.39727,4.24600)--(6.42926,4.28024)--(6.46143,4.31448)--(6.49379,4.34872)--(6.52634,4.38296)--(6.55906,4.41721)--(6.59197,4.45145)--(6.62507,4.48569)--(6.65835,4.51993)--(6.69181,4.55417)--(6.72545,4.58841)--(6.75928,4.62266)--(6.79329,4.65690)--(6.82749,4.69114)--(6.86187,4.72538)--(6.89643,4.75962)--(6.93118,4.79387)--(6.96611,4.82811)--(7.00123,4.86235)--(7.03653,4.89659)--(7.07201,4.93083)--(7.10768,4.96508)--(7.14353,4.99932)--(7.17956,5.03356)--(7.21578,5.06780)--(7.25000,5.10000)--(7.24164,5.10204)--(7.10149,5.13629)--(6.96134,5.17053)--(6.82119,5.20477)--(6.68104,5.23901)--(6.54089,5.27325)--(6.40074,5.30749)--(6.26060,5.34174)--(6.12045,5.37598)--(5.98030,5.41022)--(5.84015,5.44446)--(5.70000,5.47870);
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (4.33509,1.27500) {$-37.6638$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (5.70000,3.44337) {$0$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (5.70000,5.47870) {$0$};
\node[above right,font=\scriptsize,fill=white,inner sep=1pt] at (5.95470,1.27500) {$7.0283$};
\node[above] at (9.60000,-0.20000) {$M\ (\mathrm{kNm/m})$};
\draw[line width=1.1pt] (9.60000,0.00000)--(9.60000,5.47870);
\fill[black!9] (9.60000,0.00000)--(9.60000,0.00000)--(9.60000,0.03424)--(9.60002,0.06848)--(9.60006,0.10273)--(9.60014,0.13697)--(9.60027,0.17121)--(9.60046,0.20545)--(9.60073,0.23969)--(9.60110,0.27394)--(9.60156,0.30818)--(9.60214,0.34242)--(9.60285,0.37666)--(9.60370,0.41090)--(9.60470,0.44514)--(9.60587,0.47939)--(9.60723,0.51363)--(9.60877,0.54787)--(9.61052,0.58211)--(9.61249,0.61635)--(9.61469,0.65060)--(9.61713,0.68484)--(9.61983,0.71908)--(9.62280,0.75332)--(9.62605,0.78756)--(9.62960,0.82181)--(9.63345,0.85605)--(9.63763,0.89029)--(9.64214,0.92453)--(9.64700,0.95877)--(9.65222,0.99302)--(9.65781,1.02726)--(9.66378,1.06150)--(9.67016,1.09574)--(9.67694,1.12998)--(9.68415,1.16422)--(9.69180,1.19847)--(9.69989,1.23271)--(9.70845,1.26695)--(9.71053,1.27500)--(9.67417,1.30119)--(9.62706,1.33543)--(9.58046,1.36968)--(9.53436,1.40392)--(9.48880,1.43816)--(9.44378,1.47240)--(9.39930,1.50664)--(9.35540,1.54089)--(9.31207,1.57513)--(9.26933,1.60937)--(9.22719,1.64361)--(9.18568,1.67785)--(9.15916,1.70000)--(9.14479,1.71210)--(9.10454,1.74634)--(9.06494,1.78058)--(9.02599,1.81482)--(8.98770,1.84906)--(8.95007,1.88330)--(8.91312,1.91755)--(8.87685,1.95179)--(8.84126,1.98603)--(8.80636,2.02027)--(8.77216,2.05451)--(8.73867,2.08876)--(8.70588,2.12300)--(8.67382,2.15724)--(8.64247,2.19148)--(8.61186,2.22572)--(8.58198,2.25997)--(8.55285,2.29421)--(8.52446,2.32845)--(8.49683,2.36269)--(8.46996,2.39693)--(8.44386,2.43117)--(8.41854,2.46542)--(8.39400,2.49966)--(8.37024,2.53390)--(8.34728,2.56814)--(8.32512,2.60238)--(8.30377,2.63663)--(8.28323,2.67087)--(8.26351,2.70511)--(8.24461,2.73935)--(8.22655,2.77359)--(8.20933,2.80784)--(8.19295,2.84208)--(8.17743,2.87632)--(8.16276,2.91056)--(8.14896,2.94480)--(8.13603,2.97905)--(8.12398,3.01329)--(8.11281,3.04753)--(8.10253,3.08177)--(8.09315,3.11601)--(8.08468,3.15025)--(8.07711,3.18450)--(8.07046,3.21874)--(8.06473,3.25298)--(8.05993,3.28722)--(8.05607,3.32146)--(8.05314,3.35571)--(8.05117,3.38995)--(8.05015,3.42419)--(8.05000,3.44337)--(8.05009,3.45843)--(8.05100,3.49267)--(8.05289,3.52692)--(8.05575,3.56116)--(8.05960,3.59540)--(8.06445,3.62964)--(8.07029,3.66388)--(8.07714,3.69813)--(8.08500,3.73237)--(8.09389,3.76661)--(8.10379,3.80085)--(8.11473,3.83509)--(8.12671,3.86933)--(8.13973,3.90358)--(8.15380,3.93782)--(8.16894,3.97206)--(8.18513,4.00630)--(8.20240,4.04054)--(8.22074,4.07479)--(8.24016,4.10903)--(8.26068,4.14327)--(8.28229,4.17751)--(8.30500,4.21175)--(8.32882,4.24600)--(8.35376,4.28024)--(8.37982,4.31448)--(8.40701,4.34872)--(8.43533,4.38296)--(8.46479,4.41721)--(8.49540,4.45145)--(8.52717,4.48569)--(8.56009,4.51993)--(8.59418,4.55417)--(8.62945,4.58841)--(8.66589,4.62266)--(8.70352,4.65690)--(8.74234,4.69114)--(8.78236,4.72538)--(8.82359,4.75962)--(8.86603,4.79387)--(8.90968,4.82811)--(8.95457,4.86235)--(9.00068,4.89659)--(9.04803,4.93083)--(9.09662,4.96508)--(9.14646,4.99932)--(9.19756,5.03356)--(9.24993,5.06780)--(9.30032,5.10000)--(9.30355,5.10204)--(9.35500,5.13629)--(9.40155,5.17053)--(9.44320,5.20477)--(9.47995,5.23901)--(9.51180,5.27325)--(9.53875,5.30749)--(9.56080,5.34174)--(9.57795,5.37598)--(9.59020,5.41022)--(9.59755,5.44446)--(9.60000,5.47870)--(9.60000,5.47870)--cycle;
\draw[edge] (9.60000,0.00000)--(9.60000,0.03424)--(9.60002,0.06848)--(9.60006,0.10273)--(9.60014,0.13697)--(9.60027,0.17121)--(9.60046,0.20545)--(9.60073,0.23969)--(9.60110,0.27394)--(9.60156,0.30818)--(9.60214,0.34242)--(9.60285,0.37666)--(9.60370,0.41090)--(9.60470,0.44514)--(9.60587,0.47939)--(9.60723,0.51363)--(9.60877,0.54787)--(9.61052,0.58211)--(9.61249,0.61635)--(9.61469,0.65060)--(9.61713,0.68484)--(9.61983,0.71908)--(9.62280,0.75332)--(9.62605,0.78756)--(9.62960,0.82181)--(9.63345,0.85605)--(9.63763,0.89029)--(9.64214,0.92453)--(9.64700,0.95877)--(9.65222,0.99302)--(9.65781,1.02726)--(9.66378,1.06150)--(9.67016,1.09574)--(9.67694,1.12998)--(9.68415,1.16422)--(9.69180,1.19847)--(9.69989,1.23271)--(9.70845,1.26695)--(9.71053,1.27500)--(9.67417,1.30119)--(9.62706,1.33543)--(9.58046,1.36968)--(9.53436,1.40392)--(9.48880,1.43816)--(9.44378,1.47240)--(9.39930,1.50664)--(9.35540,1.54089)--(9.31207,1.57513)--(9.26933,1.60937)--(9.22719,1.64361)--(9.18568,1.67785)--(9.15916,1.70000)--(9.14479,1.71210)--(9.10454,1.74634)--(9.06494,1.78058)--(9.02599,1.81482)--(8.98770,1.84906)--(8.95007,1.88330)--(8.91312,1.91755)--(8.87685,1.95179)--(8.84126,1.98603)--(8.80636,2.02027)--(8.77216,2.05451)--(8.73867,2.08876)--(8.70588,2.12300)--(8.67382,2.15724)--(8.64247,2.19148)--(8.61186,2.22572)--(8.58198,2.25997)--(8.55285,2.29421)--(8.52446,2.32845)--(8.49683,2.36269)--(8.46996,2.39693)--(8.44386,2.43117)--(8.41854,2.46542)--(8.39400,2.49966)--(8.37024,2.53390)--(8.34728,2.56814)--(8.32512,2.60238)--(8.30377,2.63663)--(8.28323,2.67087)--(8.26351,2.70511)--(8.24461,2.73935)--(8.22655,2.77359)--(8.20933,2.80784)--(8.19295,2.84208)--(8.17743,2.87632)--(8.16276,2.91056)--(8.14896,2.94480)--(8.13603,2.97905)--(8.12398,3.01329)--(8.11281,3.04753)--(8.10253,3.08177)--(8.09315,3.11601)--(8.08468,3.15025)--(8.07711,3.18450)--(8.07046,3.21874)--(8.06473,3.25298)--(8.05993,3.28722)--(8.05607,3.32146)--(8.05314,3.35571)--(8.05117,3.38995)--(8.05015,3.42419)--(8.05000,3.44337)--(8.05009,3.45843)--(8.05100,3.49267)--(8.05289,3.52692)--(8.05575,3.56116)--(8.05960,3.59540)--(8.06445,3.62964)--(8.07029,3.66388)--(8.07714,3.69813)--(8.08500,3.73237)--(8.09389,3.76661)--(8.10379,3.80085)--(8.11473,3.83509)--(8.12671,3.86933)--(8.13973,3.90358)--(8.15380,3.93782)--(8.16894,3.97206)--(8.18513,4.00630)--(8.20240,4.04054)--(8.22074,4.07479)--(8.24016,4.10903)--(8.26068,4.14327)--(8.28229,4.17751)--(8.30500,4.21175)--(8.32882,4.24600)--(8.35376,4.28024)--(8.37982,4.31448)--(8.40701,4.34872)--(8.43533,4.38296)--(8.46479,4.41721)--(8.49540,4.45145)--(8.52717,4.48569)--(8.56009,4.51993)--(8.59418,4.55417)--(8.62945,4.58841)--(8.66589,4.62266)--(8.70352,4.65690)--(8.74234,4.69114)--(8.78236,4.72538)--(8.82359,4.75962)--(8.86603,4.79387)--(8.90968,4.82811)--(8.95457,4.86235)--(9.00068,4.89659)--(9.04803,4.93083)--(9.09662,4.96508)--(9.14646,4.99932)--(9.19756,5.03356)--(9.24993,5.06780)--(9.30032,5.10000)--(9.30355,5.10204)--(9.35500,5.13629)--(9.40155,5.17053)--(9.44320,5.20477)--(9.47995,5.23901)--(9.51180,5.27325)--(9.53875,5.30749)--(9.56080,5.34174)--(9.57795,5.37598)--(9.59020,5.41022)--(9.59755,5.44446)--(9.60000,5.47870);
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.60000,0.00000) {$0$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.71053,1.27500) {$3.5142$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (8.05000,3.44337) {$-49.281$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.60000,5.47870) {$0$};
\draw[guide] (-0.10000,0.00000)--(11.45000,0.00000);
\node[left,font=\scriptsize] at (-0.15000,0.00000) {$0$};
\draw[guide] (-0.10000,1.27500)--(11.45000,1.27500);
\node[left,font=\scriptsize] at (-0.15000,1.27500) {$1.5$};
\draw[guide] (-0.10000,1.70000)--(11.45000,1.70000);
\node[left,font=\scriptsize] at (-0.15000,1.70000) {$2$};
\draw[guide] (-0.10000,5.10000)--(11.45000,5.10000);
\node[left,font=\scriptsize] at (-0.15000,5.10000) {$6$};
\draw[guide] (-0.10000,3.44337)--(11.45000,3.44337);
\node[left,font=\scriptsize] at (-0.15000,3.44337) {$4.051$};
\draw[guide] (-0.10000,5.47870)--(11.45000,5.47870);
\node[left,font=\scriptsize] at (-0.15000,5.47870) {$6.4455$};
\node[above] at (-0.15000,-0.20000) {$z\ (m)$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.8.** *Biểu đồ áp lực và nội lực của tường cừ. Từ trái sang phải: áp lực ròng $p$ (kPa); lực cắt $Q$ (kN/m); mômen uốn $M$ (kNm/m). Tại cao độ neo/chống, $Q$ gián đoạn một lượng bằng phản lực ngang $F$, còn $M$ liên tục. Các biểu đồ dùng chung trục chiều sâu $z$ (m); tại mũi cừ lý thuyết, $Q=M=0$.*

#### Bước 7. Thiết kế tiết diện thép


$$\boxed{W_{yc}=\frac{1000|M_{max}|}{[\sigma]}}$$


$$W_{yc}=\frac{1000\times49.281}{210}=\boxed{234.6714\,\mathrm{cm^3/m}}$$


$$\boxed{W_{chon}\ge W_{yc}}$$

Giả sử chọn tiết diện Larssen 605 có $W=2020$ cm³/m (cần đối chiếu bảng tiết diện thực tế). Kiểm tra $W=2020>234.6714$.


$$\boxed{\sigma_{thuc}=\frac{1000|M_{max}|}{W_{chon}}}$$


$$\sigma_{thuc}=\frac{1000\times49.281}{2020}=\boxed{24.3965\,\mathrm{MPa}}$$

Thỏa mãn điều kiện chịu uốn theo ứng suất cho phép.


---

## II. Trường hợp 4.2 – Có phụ tải phân bố đều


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
\fill[black!16] (-1.8,4.199999999999999) rectangle (2.5,5.8999999999999995);
\draw[edge] (0.00000,0.00000)--(2.50000,0.00000);
\draw[edge] (-1.80000,4.20000)--(2.50000,4.20000);
\draw[line width=2.5pt] (0.00000,0.00000)--(0.00000,5.50000);
\draw[dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,1.40000)--(2.50000,1.40000);
\draw[line width=1.5pt] (0.00000,1.05000)--(2.15000,1.05000);
\draw[line width=2pt] (2.15000,0.87000)--(2.15000,1.23000);
\node[above,fill=white,inner sep=1pt] at (1.10000,1.05000) {$F$};
\node[above] at (-0.85000,1.40000) {MNN};
\node[above] at (-0.85000,4.20000) {DDM};
\node[] at (1.25000,0.37000) {$\gamma$};
\node[] at (1.25000,2.10000) {$\gamma_{sat}$};
\node[] at (1.25000,2.65000) {$\varphi$};
\node[] at (1.25000,4.58000) {$c,\ \varphi_u=0$};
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
\draw[dim] (-2.15000,4.20000)--(-2.15000,5.50000) node[midway,right,fill=white,inner sep=1pt] {$D$};
\draw[dim] (2.75000,0.00000)--(2.75000,1.40000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (2.75000,1.40000)--(2.75000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\draw[dim] (-1.35000,0.00000)--(-1.35000,1.05000) node[midway,right,fill=white,inner sep=1pt] {$\ell_1$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,5.50000) {$B$};
\draw[guide] (3.40000,0.00000)--(11.40000,0.00000);
\draw[guide] (3.40000,1.05000)--(11.40000,1.05000);
\draw[guide] (3.40000,1.40000)--(11.40000,1.40000);
\draw[guide] (3.40000,4.20000)--(11.40000,4.20000);
\draw[guide] (3.40000,5.50000)--(11.40000,5.50000);
\begin{scope}
\clip (7.60000,0.00000)--(7.75618,0.00000)--(8.06855,1.40000)--(8.38092,4.20000)--(7.60000,4.20000)--cycle;
\foreach \j in {3.40000,3.56000,...,8.54092}{\draw[thin,black!75] (\j,0.00000)--({\j+4.20000},4.20000);}
\end{scope}
\draw[edge] (7.60000,0.00000)--(7.75618,0.00000)--(8.06855,1.40000)--(8.38092,4.20000)--(7.60000,4.20000)--cycle;
\begin{scope}
\clip (7.60000,4.20000)--(5.60000,4.20000)--(5.60000,5.50000)--(7.60000,5.50000)--cycle;
\foreach \j in {4.20000,4.35000,...,5.65000}{\draw[thin,black!75] (5.60000,\j)--(7.60000,\j);}
\end{scope}
\draw[edge] (7.60000,4.20000)--(5.60000,4.20000)--(5.60000,5.50000)--(7.60000,5.50000)--cycle;
\draw[line width=1.2pt] (7.60000,0.00000)--(7.60000,5.50000);
\draw[->,line width=1.4pt] (7.60000,1.05000)--(10.40000,1.05000);
\node[above,fill=white,inner sep=1pt] at (9.00000,1.05000) {$F$};
\draw[->,line width=1.4pt] (10.15000,2.49667)--(7.60000,2.49667);
\node[above,fill=white,inner sep=1pt] at (8.87500,2.49667) {$P_1$};
\draw[->,line width=1.4pt] (5.10000,4.85000)--(7.60000,4.85000);
\node[above,fill=white,inner sep=1pt] at (6.35000,4.85000) {$P_p$};
\draw[dim] (11.00000,2.49667)--(11.00000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$\bar z_1$};
\node[above] at (7.60000,0.00000) {$p_{net}$};
\node[right,fill=white,inner sep=1pt] at (8.06855,1.40000) {$\sigma'_1$};
\node[right,fill=white,inner sep=1pt] at (8.38092,4.20000) {$\sigma'_2$};
\node[above right] at (7.75618,0.00000) {$\sigma'_0$};
\node[below] at (5.60000,5.50000) {$-\sigma_6$};
\node[below] at (7.60000,5.50000) {$B$};
\node[left,fill=white,inner sep=1pt] at (7.60000,1.05000) {$O'$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.9.** *Sơ đồ tính toán tường cừ có một tầng neo/chống, có phụ tải phân bố đều. Bên trái: hình học tường cừ, các kích thước và vị trí thanh neo chịu kéo. Bên phải: áp lực ròng, phản lực ngang $F$, hợp lực $P_1$ với cánh tay đòn $\bar z_1$ và hình chữ nhật sức kháng ròng $-\sigma_6$ dưới đáy hố đào. Sơ đồ theo phương pháp gối đỡ đất tự do; hình không theo tỷ lệ chung.*

**Bảng 4.6.** *Ký hiệu và ý nghĩa các đại lượng.*

| Ký hiệu | Ý nghĩa |
|---|---|
| $H=L_1+L_2$ | Chiều sâu hố đào |
| $L_1,L_2$ | Mặt đất–MNN; MNN–ĐĐM |
| $\ell_1$ | Độ sâu đặt neo/chống tính từ mặt đất |
| $D$ | Chiều sâu chôn cừ |
| $F$ | Phản lực ngang neo/chống trên mỗi mét dài tường |
| $P_p$ | Hợp lực sức kháng ròng phía dưới ĐĐM |
| $P_1,\bar z_1$ | Hợp lực ACD và cánh tay đòn tới ĐĐM |
| $q_0,\sigma_6$ | Áp lực phủ tại ĐĐM; sức kháng ròng trong sét |

### 2. Trình tự tính toán

#### Bước 1. Tính ứng suất và áp lực ngang


$$\boxed{\gamma'=\gamma_{sat}-\gamma_w}$$


$$\boxed{\begin{aligned}K_a&=\tan^2(45^\circ-\varphi/2)\\K_p&=\tan^2(45^\circ+\varphi/2)=1/K_a\end{aligned}}$$

**HSAT:** Không dùng $K_p$ của cát cho sét ở chân cừ. Sét không thoát nước: $K_{a,s}=K_{p,s}=1$, dùng $c$. Chỉ giảm lực dính nếu đề quy định; xem mục III.


$$\boxed{\begin{aligned}\sigma'_0&=K_a q\\\sigma'_1&=K_a(q+\gamma L_1)\\\sigma'_2&=K_a(q+\gamma L_1+\gamma'L_2)\end{aligned}}$$


$$\boxed{q_0=q+\gamma L_1+\gamma'L_2}$$


$$\boxed{\sigma_6=4c-q_0=4c-(q+\gamma L_1+\gamma'L_2)}$$

Dưới ĐĐM: áp lực ròng $p=-\sigma_6$ (hình chữ nhật), theo quy ước dấu đã chọn.

#### Bước 2. Quy đổi biểu đồ áp lực thành hợp lực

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
\draw[dim] (5.50000,0.80000)--(5.50000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\begin{scope}
\clip (0.56000,0.00000)--(1.68000,1.60000)--(0.56000,1.60000)--cycle;
\foreach \j in {-1.04000,-0.88000,...,1.84000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.60000},1.60000);}
\end{scope}
\draw[edge] (0.56000,0.00000)--(1.68000,1.60000)--(0.56000,1.60000)--cycle;
\node[fill=white,inner sep=1pt] at (0.93333,0.93667) {$P_{2}$};
\draw[->,line width=1.4pt] (5.00000,1.06667)--(3.70000,1.06667);
\node[above,fill=white,inner sep=1pt] at (4.35000,1.06667) {$P_{2}$};
\draw[dim] (6.30000,1.06667)--(6.30000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\begin{scope}
\clip (0.00000,1.60000)--(1.68000,1.60000)--(1.68000,4.80000)--(0.00000,4.80000)--cycle;
\foreach \j in {-3.20000,-3.04000,...,1.84000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (0.00000,1.60000)--(1.68000,1.60000)--(1.68000,4.80000)--(0.00000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.84000,3.07000) {$P_{3}$};
\draw[->,line width=1.4pt] (5.00000,3.20000)--(3.70000,3.20000);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.20000) {$P_{3}$};
\draw[dim] (7.10000,3.20000)--(7.10000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\begin{scope}
\clip (1.68000,1.60000)--(2.80000,4.80000)--(1.68000,4.80000)--cycle;
\foreach \j in {-1.52000,-1.36000,...,2.96000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (1.68000,1.60000)--(2.80000,4.80000)--(1.68000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (2.05333,3.60333) {$P_{4}$};
\draw[->,line width=1.4pt] (5.00000,3.73333)--(3.70000,3.73333);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.73333) {$P_{4}$};
\draw[dim] (7.90000,3.73333)--(7.90000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_4$};
\draw[line width=1.2pt] (0.00000,0.00000)--(0.00000,4.80000);
\draw[line width=1.2pt] (3.70000,0.00000)--(3.70000,4.80000);
\draw[guide] (-0.65000,0.00000)--(9.70000,0.00000);
\draw[guide] (-0.65000,1.60000)--(9.70000,1.60000);
\draw[guide] (-0.65000,4.80000)--(9.70000,4.80000);
\node[right,fill=white,inner sep=1pt] at (1.68000,1.60000) {$\sigma'_1$};
\node[right,fill=white,inner sep=1pt] at (2.80000,4.80000) {$\sigma'_2$};
\node[above right] at (0.56000,0.00000) {$\sigma'_0$};
\draw[dim] (-0.90000,0.00000)--(-0.90000,1.60000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.90000,1.60000)--(-0.90000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\node[below] at (0.00000,4.80000) {$C$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.10.** *Quy đổi biểu đồ áp lực thành hợp lực. Bên trái: phân chia diện tích áp lực dương thành 4 thành phần. Bên phải: các lực $P_i$ và cánh tay đòn $a_i$ đo đến đáy hố đào C.*

**Bảng 4.7.** *Hợp lực thành phần và cánh tay đòn.*

| Hình | Hợp lực thành phần | Cánh tay đòn |
|---|---|---|
| Chữ nhật 1 | $P_1=\sigma'_0 L_1$ | $a_1=L_1/2+L_2$ |
| Tam giác 2 | $P_2=\frac{(\sigma'_1-\sigma'_0)L_1}{2}$ | $a_2=L_1/3+L_2$ |
| Chữ nhật 3 | $P_3=\sigma'_1 L_2$ | $a_3=L_2/2$ |
| Tam giác 4 | $P_4=\frac{(\sigma'_2-\sigma'_1)L_2}{2}$ | $a_4=L_2/3$ |


$$\boxed{\begin{aligned}P&=\sum_iP_i\\\bar z_1&=\frac{\sum_iP_i a_i}{P}\end{aligned}}$$

Từ Bước 3, dùng $P_1=P$ là **tổng hợp lực**, không phải riêng lực thành phần thứ nhất.

#### Bước 3. Giải phương trình tìm $D$


$$\boxed{\sigma_6D^2+2\sigma_6D(L_1+L_2-\ell_1)-2P_1(L_1+L_2-\ell_1-\bar z_1)=0}$$

Chọn nghiệm thực dương phù hợp.

#### Bước 4. Thiết kế chiều sâu chôn cừ


$$\boxed{\begin{aligned}D_{lt}&=D\\D_{tk}&=HSAT_D D_{lt}\\L_{cu}&=L_1+L_2+D_{tk}\end{aligned}}$$

Hệ số gia tăng lấy theo đề (thường 1.3–1.4).

#### Bước 5. Tính phản lực ngang và lực dọc thanh neo/chống


$$\boxed{P_p=\sigma_6D_{lt}}$$


$$\boxed{F=P_1-P_p}$$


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

**Hình 4.11.** *Mặt bằng bố trí hệ thanh chống ngang. Các thanh chống nối hai tường cừ đối diện, bố trí cách nhau một khoảng $s$; $N$ là lực dọc trong một thanh chống.*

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

**Bảng 4.8.** *Thông số áp lực dùng để xác định nội lực từng đoạn.*

| Đoạn | $p_i$ | $m$ | Chiều dài |
|---|---|---|---|
| MĐ – MNN | $K_aq$ | $K_a\gamma$ | $L_1$ |
| MNN – ĐĐM | $\sigma'_1$ | $K_a\gamma'$ | $L_2$ |
| ĐĐM – B | $-\sigma_6$ | $0$ | $D_{lt}$ |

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

### 3. Ví dụ 4.2 – Có phụ tải phân bố đều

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
\fill[black!16] (-1.8,4.199999999999999) rectangle (2.5,5.8999999999999995);
\draw[edge] (0.00000,0.00000)--(2.50000,0.00000);
\draw[edge] (-1.80000,4.20000)--(2.50000,4.20000);
\draw[line width=2.5pt] (0.00000,0.00000)--(0.00000,5.50000);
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
\node[] at (1.25000,2.65000) {$\varphi=26^\circ$};
\node[] at (1.25000,4.58000) {$c=40,\ \varphi_u=0$};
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
\draw[dim] (-2.15000,4.20000)--(-2.15000,5.50000) node[midway,right,fill=white,inner sep=1pt] {$D=?$};
\draw[dim] (2.75000,0.00000)--(2.75000,1.40000) node[midway,right,fill=white,inner sep=1pt] {$L_1=2$};
\draw[dim] (2.75000,1.40000)--(2.75000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$L_2=4$};
\draw[dim] (-1.35000,0.00000)--(-1.35000,1.05000) node[midway,right,fill=white,inner sep=1pt] {$\ell_1=1.5$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,5.50000) {$B$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.12.** *Sơ đồ hình học và thông số của bài toán có phụ tải phân bố đều. Các kích thước hố đào, cao độ thanh chống, mực nước ngầm và chỉ tiêu cơ lý của đất. Thanh chống chịu nén nằm bên trái tường, nét gãy biểu thị phần tiếp tục đến gối đỡ đối diện. Chiều sâu chôn cừ cần xác định; dung trọng tính bằng kN/m³, các đại lượng ứng suất tính bằng kPa.*

**Bảng 4.9.** *Thông số đầu vào của bài toán.*

| Thông số | Giá trị |
|---|---|
| $L_1,L_2,H$ | 2; 4; 6 m |
| $\ell_1$ | 1.5 m |
| $\gamma,\gamma_{sat},\gamma_w$ | 16; 18; 10 kN/m³ |
| $\varphi$ của cát | 26° |
| $c,\varphi_u,\gamma_{sat,s}$ của sét | 40 kPa; 0°; 20 kN/m³ |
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


$$\begin{aligned}K_a&=\tan^2(45^\circ-26^\circ/2)=\boxed{0.3905}\\K_p&=1/0.3905\approx\boxed{2.5611}\end{aligned}$$


$$\boxed{\sigma'_0=K_aq}$$


$$\sigma'_0=0.3905\times16=\boxed{6.2474\,\mathrm{kPa}}$$


$$\boxed{\begin{aligned}\sigma'_1&=K_a(q+\gamma L_1)\\\sigma'_2&=K_a(q+\gamma L_1+\gamma'L_2)\end{aligned}}$$


$$\begin{aligned}\sigma'_1&=0.3905(16+16\times2)=\boxed{18.7422}\\\sigma'_2&=0.3905(16+16\times2+8\times4)=\boxed{31.2369}\end{aligned}$$

Đơn vị áp lực: kPa. Các phép tính sử dụng số chưa làm tròn.


$$\boxed{q_0=q+\gamma L_1+\gamma'L_2}$$


$$q_0=16+16\times2+8\times4=\boxed{80\,\mathrm{kPa}}$$


$$\boxed{\sigma_6=4c-q_0}$$


$$\sigma_6=4\times40-80=\boxed{80\,\mathrm{kPa}}$$

#### Bước 2. Tính hợp lực và cánh tay đòn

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
\draw[dim] (5.50000,0.80000)--(5.50000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\begin{scope}
\clip (0.56000,0.00000)--(1.68000,1.60000)--(0.56000,1.60000)--cycle;
\foreach \j in {-1.04000,-0.88000,...,1.84000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.60000},1.60000);}
\end{scope}
\draw[edge] (0.56000,0.00000)--(1.68000,1.60000)--(0.56000,1.60000)--cycle;
\node[fill=white,inner sep=1pt] at (0.93333,0.93667) {$P_{2}$};
\draw[->,line width=1.4pt] (5.00000,1.06667)--(3.70000,1.06667);
\node[above,fill=white,inner sep=1pt] at (4.35000,1.06667) {$P_{2}$};
\draw[dim] (6.30000,1.06667)--(6.30000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\begin{scope}
\clip (0.00000,1.60000)--(1.68000,1.60000)--(1.68000,4.80000)--(0.00000,4.80000)--cycle;
\foreach \j in {-3.20000,-3.04000,...,1.84000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (0.00000,1.60000)--(1.68000,1.60000)--(1.68000,4.80000)--(0.00000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.84000,3.07000) {$P_{3}$};
\draw[->,line width=1.4pt] (5.00000,3.20000)--(3.70000,3.20000);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.20000) {$P_{3}$};
\draw[dim] (7.10000,3.20000)--(7.10000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\begin{scope}
\clip (1.68000,1.60000)--(2.80000,4.80000)--(1.68000,4.80000)--cycle;
\foreach \j in {-1.52000,-1.36000,...,2.96000}{\draw[thin,black!75] (\j,1.60000)--({\j+3.20000},4.80000);}
\end{scope}
\draw[edge] (1.68000,1.60000)--(2.80000,4.80000)--(1.68000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (2.05333,3.60333) {$P_{4}$};
\draw[->,line width=1.4pt] (5.00000,3.73333)--(3.70000,3.73333);
\node[above,fill=white,inner sep=1pt] at (4.35000,3.73333) {$P_{4}$};
\draw[dim] (7.90000,3.73333)--(7.90000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_4$};
\draw[line width=1.2pt] (0.00000,0.00000)--(0.00000,4.80000);
\draw[line width=1.2pt] (3.70000,0.00000)--(3.70000,4.80000);
\draw[guide] (-0.65000,0.00000)--(9.70000,0.00000);
\draw[guide] (-0.65000,1.60000)--(9.70000,1.60000);
\draw[guide] (-0.65000,4.80000)--(9.70000,4.80000);
\node[right,fill=white,inner sep=1pt] at (1.68000,1.60000) {$18.7422$};
\node[right,fill=white,inner sep=1pt] at (2.80000,4.80000) {$31.2369$};
\node[above right] at (0.56000,0.00000) {$6.2474$};
\draw[dim] (-0.90000,0.00000)--(-0.90000,1.60000) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.90000,1.60000)--(-0.90000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\node[below] at (0.00000,4.80000) {$C$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.13.** *Phân chia biểu đồ áp lực trong ví dụ. Bên trái: biểu đồ áp lực (kPa) được chia thành 4 phần. Bên phải: các hợp lực $P_i$ và cánh tay đòn tương ứng đến đáy hố đào C.*

$$\boxed{\begin{aligned}P_1&=\sigma'_0 L_1\\P_2&=\frac{(\sigma'_1-\sigma'_0)L_1}{2}\\P_3&=\sigma'_1 L_2\\P_4&=\frac{(\sigma'_2-\sigma'_1)L_2}{2}\end{aligned}}$$


$$\boxed{\begin{aligned}a_1&=L_1/2+L_2\\a_2&=L_1/3+L_2\\a_3&=L_2/2\\a_4&=L_2/3\end{aligned}}$$


$$\begin{aligned}P_1&=6.2474\times2=12.4948\\P_2&=(18.7422-6.2474)\times2/2=12.4948\\P_3&=18.7422\times4=74.9686\\P_4&=(31.2369-18.7422)\times4/2=24.9895\end{aligned}$$


$$\begin{aligned}a_1&=2/2+4=5\\a_2&=2/3+4=4.6667\\a_3&=4/2=2\\a_4&=4/3=1.3333\end{aligned}$$

**Bảng 4.10.** *Tính hợp lực và mômen của các thành phần.*

| Hình | $P_i$ (kN/m) | $a_i$ (m) | $P_ia_i$ (kNm/m) |
|---|---:|---:|---:|
| 1 | 12.4948 | 5 | 62.4739 |
| 2 | 12.4948 | 4.6667 | 58.3089 |
| 3 | 74.9686 | 2 | 149.9373 |
| 4 | 24.9895 | 1.3333 | 33.3194 |
| **Tổng** | **124.9477** | — | **304.0395** |


$$\boxed{P=\sum_iP_i,\qquad \bar z_1=\frac{\sum_iP_i a_i}{P}}$$


$$\begin{aligned}P&=12.4948+12.4948+74.9686+24.9895\approx\boxed{124.9477\,\mathrm{kN/m}}\\\bar z_1&=\frac{304.0395}{124.9477}=\boxed{2.4333\,\mathrm m}\end{aligned}$$

Từ đây $P_1=P=124.9477$ kN/m.

#### Bước 3. Giải phương trình tìm chiều sâu


$$\boxed{\sigma_6D^2+2\sigma_6D(L_1+L_2-\ell_1)-2P_1(L_1+L_2-\ell_1-\bar z_1)=0}$$


$$\begin{aligned}80D^2+2(80)D(6-1.5)&\\-2(124.9477)(6-1.5-2.4333)&=0\end{aligned}$$


$$80D^2+720D-516.4507=0$$


$$\boxed{D=0.6677\,\mathrm m}$$

#### Bước 4. Thiết kế chiều sâu chôn cừ


$$\boxed{\begin{aligned}D_{lt}&=D\\D_{tk}&=HSAT_D\,D_{lt}\\L_{cu}&=H+D_{tk}\end{aligned}}$$


$$\begin{aligned}D_{lt}&=0.6677=\boxed{0.6677}\\D_{tk}&=1.3\times0.6677=\boxed{0.8681}\\L_{cu}&=6+0.8681=\boxed{6.8681}\end{aligned}$$

Đơn vị: m.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0)--(2.5,0)--(2.5,4.199999999999999)--(0,4.199999999999999)--cycle;
\fill[black!16] (-1.8,4.199999999999999) rectangle (2.5,5.8999999999999995);
\draw[edge] (0.00000,0.00000)--(2.50000,0.00000);
\draw[edge] (-1.80000,4.20000)--(2.50000,4.20000);
\draw[line width=2.5pt] (0.00000,0.00000)--(0.00000,5.50000);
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
\node[] at (1.25000,2.65000) {$\varphi=26^\circ$};
\node[] at (1.25000,4.58000) {$c=40,\ \varphi_u=0$};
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
\draw[dim] (-2.15000,4.20000)--(-2.15000,5.50000) node[midway,right,fill=white,inner sep=1pt] {$D=0.6677$};
\draw[dim] (2.75000,0.00000)--(2.75000,1.40000) node[midway,right,fill=white,inner sep=1pt] {$L_1=2$};
\draw[dim] (2.75000,1.40000)--(2.75000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$L_2=4$};
\draw[dim] (-1.35000,0.00000)--(-1.35000,1.05000) node[midway,right,fill=white,inner sep=1pt] {$\ell_1=1.5$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,5.50000) {$B$};
\draw[guide] (3.40000,0.00000)--(11.40000,0.00000);
\draw[guide] (3.40000,1.05000)--(11.40000,1.05000);
\draw[guide] (3.40000,1.40000)--(11.40000,1.40000);
\draw[guide] (3.40000,4.20000)--(11.40000,4.20000);
\draw[guide] (3.40000,5.50000)--(11.40000,5.50000);
\begin{scope}
\clip (7.60000,0.00000)--(7.75618,0.00000)--(8.06855,1.40000)--(8.38092,4.20000)--(7.60000,4.20000)--cycle;
\foreach \j in {3.40000,3.56000,...,8.54092}{\draw[thin,black!75] (\j,0.00000)--({\j+4.20000},4.20000);}
\end{scope}
\draw[edge] (7.60000,0.00000)--(7.75618,0.00000)--(8.06855,1.40000)--(8.38092,4.20000)--(7.60000,4.20000)--cycle;
\begin{scope}
\clip (7.60000,4.20000)--(5.60000,4.20000)--(5.60000,5.50000)--(7.60000,5.50000)--cycle;
\foreach \j in {4.20000,4.35000,...,5.65000}{\draw[thin,black!75] (5.60000,\j)--(7.60000,\j);}
\end{scope}
\draw[edge] (7.60000,4.20000)--(5.60000,4.20000)--(5.60000,5.50000)--(7.60000,5.50000)--cycle;
\draw[line width=1.2pt] (7.60000,0.00000)--(7.60000,5.50000);
\draw[->,line width=1.4pt] (7.60000,1.05000)--(10.40000,1.05000);
\node[above,fill=white,inner sep=1pt] at (9.00000,1.05000) {$F$};
\draw[->,line width=1.4pt] (10.15000,2.49667)--(7.60000,2.49667);
\node[above,fill=white,inner sep=1pt] at (8.87500,2.49667) {$P_1$};
\draw[->,line width=1.4pt] (5.10000,4.85000)--(7.60000,4.85000);
\node[above,fill=white,inner sep=1pt] at (6.35000,4.85000) {$P_p$};
\draw[dim] (11.00000,2.49667)--(11.00000,4.20000) node[midway,right,fill=white,inner sep=1pt] {$\bar z_1$};
\node[above] at (7.60000,0.00000) {$p_{net}$};
\node[right,fill=white,inner sep=1pt] at (8.06855,1.40000) {$18.7422$};
\node[right,fill=white,inner sep=1pt] at (8.38092,4.20000) {$31.2369$};
\node[above right] at (7.75618,0.00000) {$6.2474$};
\node[below] at (5.60000,5.50000) {$-80$};
\node[below] at (7.60000,5.50000) {$B$};
\node[left,fill=white,inner sep=1pt] at (7.60000,1.05000) {$O'$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.14.** *Biểu đồ áp lực tại chiều sâu chôn cừ lý thuyết. Bên trái: sơ đồ tường cừ có thanh chống nằm trong hố đào. Bên phải: áp lực ròng (kPa), phản lực ngang $F$, hợp lực $P_1$ và hình chữ nhật sức kháng ròng $-\sigma_6$ dưới đáy hố đào. Chiều sâu trên hình không bao gồm phần gia tăng thiết kế; đoạn ngàm có thể được phóng đại để dễ đọc.*

#### Bước 5. Tính phản lực ngang và lực dọc thanh neo/chống


$$\boxed{P_p=\sigma_6D_{lt}}$$


$$P_p=80\times0.6677=\boxed{53.4199\,\mathrm{kN/m}}$$


$$\boxed{F=P_1-P_p}$$


$$F=124.9477-53.4199=\boxed{71.5278\,\mathrm{kN/m}}$$


$$\boxed{N=Fs,\qquad N_{tk}=HSAT_N\,Fs}$$


$$\begin{aligned}N&=71.5278\times3=\boxed{214.5834\,\mathrm{kN}}\\N_{tk}&=1.25\times71.5278\times3=\boxed{268.2292\,\mathrm{kN}}\end{aligned}$$

#### Bước 6. Tính mômen lớn nhất

**Tìm mặt cắt $Q=0$:** thử mặt cắt dưới MNN, trên ĐĐM và dưới cao độ neo/chống.

$$\boxed{\begin{aligned}Q(z)&=\frac{(\sigma'_0+\sigma'_1)L_1}{2}\\&+\sigma'_1(z-L_1)+\frac{K_a\gamma'(z-L_1)^2}{2}-F=0\end{aligned}}$$


$$\begin{aligned}0&=24.9895+18.7422(z-2)\\&+1.5618(z-2)^2-71.5278\end{aligned}$$


$$\boxed{z=4.1115\,\mathrm m}$$

Nghiệm nằm trong đoạn MNN–ĐĐM, dưới cao độ neo/chống.


$$\boxed{\begin{aligned}M(z)&=\sigma'_0 L_1(z-L_1/2)\\&+\frac{(\sigma'_1-\sigma'_0)L_1}{2}(z-2L_1/3)\\&+\frac{\sigma'_1(z-L_1)^2}{2}+\frac{K_a\gamma'(z-L_1)^3}{6}\\&-F(z-\ell_1)\end{aligned}}$$


$$\begin{aligned}M(4.1115)&=6.2474\times2(4.1115-1)\\&+(18.7422-6.2474)\times2/2(4.1115-4/3)\\&+\frac{18.7422(4.1115-2)^2}{2}\\&+\frac{0.3905\times8(4.1115-2)^3}{6}\\&-71.5278(4.1115-1.5)\\&=\boxed{-66.5234\,\mathrm{kNm/m}}\end{aligned}$$

Mômen tại neo (liên tục, lấy phần tải phía trên neo):

$$\boxed{M(\ell_1)=K_aq\ell_1^2/2+K_a\gamma\ell_1^3/6}$$


$$M(1.5)=6.2474\times1.5^2/2+0.3905\times16\times1.5^3/6=\boxed{10.5425\,\mathrm{kNm/m}}$$

Mômen tại đỉnh và mũi cừ lý thuyết bằng 0. So sánh trị tuyệt đối:

$$\boxed{|M_{max}|=\max(|M(z)|,|M(\ell_1)|)}$$


$$|M_{max}|=\max(66.5234,10.5425)=\boxed{66.5234\,\mathrm{kNm/m}}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\node[above] at (1.80000,-0.20000) {$p\ (\mathrm{kPa})$};
\draw[line width=1.1pt] (1.80000,0.00000)--(1.80000,5.66759);
\fill[black!9] (1.80000,0.00000)--(1.92104,0.00000)--(1.92609,0.03542)--(1.93113,0.07084)--(1.93618,0.10627)--(1.94122,0.14169)--(1.94626,0.17711)--(1.95131,0.21253)--(1.95635,0.24796)--(1.96140,0.28338)--(1.96644,0.31880)--(1.97149,0.35422)--(1.97653,0.38965)--(1.98157,0.42507)--(1.98662,0.46049)--(1.99166,0.49591)--(1.99671,0.53134)--(2.00175,0.56676)--(2.00680,0.60218)--(2.01184,0.63760)--(2.01688,0.67303)--(2.02193,0.70845)--(2.02697,0.74387)--(2.03202,0.77929)--(2.03706,0.81472)--(2.04211,0.85014)--(2.04715,0.88556)--(2.05219,0.92098)--(2.05724,0.95641)--(2.06228,0.99183)--(2.06733,1.02725)--(2.07237,1.06267)--(2.07742,1.09809)--(2.08246,1.13352)--(2.08750,1.16894)--(2.09255,1.20436)--(2.09759,1.23978)--(2.10261,1.27500)--(2.10264,1.27521)--(2.10768,1.31063)--(2.11273,1.34605)--(2.11777,1.38147)--(2.12281,1.41690)--(2.12786,1.45232)--(2.13290,1.48774)--(2.13795,1.52316)--(2.14299,1.55859)--(2.14804,1.59401)--(2.15308,1.62943)--(2.15812,1.66485)--(2.16313,1.70000)--(2.16315,1.70028)--(2.16567,1.73570)--(2.16819,1.77112)--(2.17072,1.80654)--(2.17324,1.84197)--(2.17576,1.87739)--(2.17828,1.91281)--(2.18080,1.94823)--(2.18333,1.98366)--(2.18585,2.01908)--(2.18837,2.05450)--(2.19089,2.08992)--(2.19341,2.12535)--(2.19594,2.16077)--(2.19846,2.19619)--(2.20098,2.23161)--(2.20350,2.26703)--(2.20603,2.30246)--(2.20855,2.33788)--(2.21107,2.37330)--(2.21359,2.40872)--(2.21611,2.44415)--(2.21864,2.47957)--(2.22116,2.51499)--(2.22368,2.55041)--(2.22620,2.58584)--(2.22872,2.62126)--(2.23125,2.65668)--(2.23377,2.69210)--(2.23629,2.72753)--(2.23881,2.76295)--(2.24134,2.79837)--(2.24386,2.83379)--(2.24638,2.86922)--(2.24890,2.90464)--(2.25142,2.94006)--(2.25395,2.97548)--(2.25647,3.01091)--(2.25899,3.04633)--(2.26151,3.08175)--(2.26403,3.11717)--(2.26656,3.15260)--(2.26908,3.18802)--(2.27160,3.22344)--(2.27412,3.25886)--(2.27665,3.29428)--(2.27917,3.32971)--(2.28169,3.36513)--(2.28421,3.40055)--(2.28673,3.43597)--(2.28926,3.47140)--(2.29092,3.49480)--(2.29178,3.50682)--(2.29430,3.54224)--(2.29682,3.57766)--(2.29934,3.61309)--(2.30187,3.64851)--(2.30439,3.68393)--(2.30691,3.71935)--(2.30943,3.75478)--(2.31196,3.79020)--(2.31448,3.82562)--(2.31700,3.86104)--(2.31952,3.89647)--(2.32204,3.93189)--(2.32457,3.96731)--(2.32709,4.00273)--(2.32961,4.03816)--(2.33213,4.07358)--(2.33465,4.10900)--(2.33718,4.14442)--(2.33970,4.17985)--(2.34222,4.21527)--(2.34474,4.25069)--(2.34727,4.28611)--(2.34979,4.32154)--(2.35231,4.35696)--(2.35483,4.39238)--(2.35735,4.42780)--(2.35988,4.46322)--(2.36240,4.49865)--(2.36492,4.53407)--(2.36744,4.56949)--(2.36996,4.60491)--(2.37249,4.64034)--(2.37501,4.67576)--(2.37753,4.71118)--(2.38005,4.74660)--(2.38258,4.78203)--(2.38510,4.81745)--(2.38762,4.85287)--(2.39014,4.88829)--(2.39266,4.92372)--(2.39519,4.95914)--(2.39771,4.99456)--(2.40023,5.02998)--(2.40275,5.06541)--(2.40522,5.10000)--(0.25000,5.10000)--(0.25000,5.10083)--(0.25000,5.13625)--(0.25000,5.17167)--(0.25000,5.20710)--(0.25000,5.24252)--(0.25000,5.27794)--(0.25000,5.31336)--(0.25000,5.34879)--(0.25000,5.38421)--(0.25000,5.41963)--(0.25000,5.45505)--(0.25000,5.49047)--(0.25000,5.52590)--(0.25000,5.56132)--(0.25000,5.59674)--(0.25000,5.63216)--(0.25000,5.66759)--(1.80000,5.66759)--cycle;
\draw[edge] (1.92104,0.00000)--(1.92609,0.03542)--(1.93113,0.07084)--(1.93618,0.10627)--(1.94122,0.14169)--(1.94626,0.17711)--(1.95131,0.21253)--(1.95635,0.24796)--(1.96140,0.28338)--(1.96644,0.31880)--(1.97149,0.35422)--(1.97653,0.38965)--(1.98157,0.42507)--(1.98662,0.46049)--(1.99166,0.49591)--(1.99671,0.53134)--(2.00175,0.56676)--(2.00680,0.60218)--(2.01184,0.63760)--(2.01688,0.67303)--(2.02193,0.70845)--(2.02697,0.74387)--(2.03202,0.77929)--(2.03706,0.81472)--(2.04211,0.85014)--(2.04715,0.88556)--(2.05219,0.92098)--(2.05724,0.95641)--(2.06228,0.99183)--(2.06733,1.02725)--(2.07237,1.06267)--(2.07742,1.09809)--(2.08246,1.13352)--(2.08750,1.16894)--(2.09255,1.20436)--(2.09759,1.23978)--(2.10261,1.27500)--(2.10264,1.27521)--(2.10768,1.31063)--(2.11273,1.34605)--(2.11777,1.38147)--(2.12281,1.41690)--(2.12786,1.45232)--(2.13290,1.48774)--(2.13795,1.52316)--(2.14299,1.55859)--(2.14804,1.59401)--(2.15308,1.62943)--(2.15812,1.66485)--(2.16313,1.70000)--(2.16315,1.70028)--(2.16567,1.73570)--(2.16819,1.77112)--(2.17072,1.80654)--(2.17324,1.84197)--(2.17576,1.87739)--(2.17828,1.91281)--(2.18080,1.94823)--(2.18333,1.98366)--(2.18585,2.01908)--(2.18837,2.05450)--(2.19089,2.08992)--(2.19341,2.12535)--(2.19594,2.16077)--(2.19846,2.19619)--(2.20098,2.23161)--(2.20350,2.26703)--(2.20603,2.30246)--(2.20855,2.33788)--(2.21107,2.37330)--(2.21359,2.40872)--(2.21611,2.44415)--(2.21864,2.47957)--(2.22116,2.51499)--(2.22368,2.55041)--(2.22620,2.58584)--(2.22872,2.62126)--(2.23125,2.65668)--(2.23377,2.69210)--(2.23629,2.72753)--(2.23881,2.76295)--(2.24134,2.79837)--(2.24386,2.83379)--(2.24638,2.86922)--(2.24890,2.90464)--(2.25142,2.94006)--(2.25395,2.97548)--(2.25647,3.01091)--(2.25899,3.04633)--(2.26151,3.08175)--(2.26403,3.11717)--(2.26656,3.15260)--(2.26908,3.18802)--(2.27160,3.22344)--(2.27412,3.25886)--(2.27665,3.29428)--(2.27917,3.32971)--(2.28169,3.36513)--(2.28421,3.40055)--(2.28673,3.43597)--(2.28926,3.47140)--(2.29092,3.49480)--(2.29178,3.50682)--(2.29430,3.54224)--(2.29682,3.57766)--(2.29934,3.61309)--(2.30187,3.64851)--(2.30439,3.68393)--(2.30691,3.71935)--(2.30943,3.75478)--(2.31196,3.79020)--(2.31448,3.82562)--(2.31700,3.86104)--(2.31952,3.89647)--(2.32204,3.93189)--(2.32457,3.96731)--(2.32709,4.00273)--(2.32961,4.03816)--(2.33213,4.07358)--(2.33465,4.10900)--(2.33718,4.14442)--(2.33970,4.17985)--(2.34222,4.21527)--(2.34474,4.25069)--(2.34727,4.28611)--(2.34979,4.32154)--(2.35231,4.35696)--(2.35483,4.39238)--(2.35735,4.42780)--(2.35988,4.46322)--(2.36240,4.49865)--(2.36492,4.53407)--(2.36744,4.56949)--(2.36996,4.60491)--(2.37249,4.64034)--(2.37501,4.67576)--(2.37753,4.71118)--(2.38005,4.74660)--(2.38258,4.78203)--(2.38510,4.81745)--(2.38762,4.85287)--(2.39014,4.88829)--(2.39266,4.92372)--(2.39519,4.95914)--(2.39771,4.99456)--(2.40023,5.02998)--(2.40275,5.06541)--(2.40522,5.10000)--(0.25000,5.10000)--(0.25000,5.10083)--(0.25000,5.13625)--(0.25000,5.17167)--(0.25000,5.20710)--(0.25000,5.24252)--(0.25000,5.27794)--(0.25000,5.31336)--(0.25000,5.34879)--(0.25000,5.38421)--(0.25000,5.41963)--(0.25000,5.45505)--(0.25000,5.49047)--(0.25000,5.52590)--(0.25000,5.56132)--(0.25000,5.59674)--(0.25000,5.63216)--(0.25000,5.66759);
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (1.92104,0.00000) {$6.2474$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (2.16313,1.70000) {$18.7422$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (0.25000,5.10000) {$-80$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (0.25000,5.66759) {$-80$};
\node[above] at (5.70000,-0.20000) {$Q\ (\mathrm{kN/m})$};
\draw[line width=1.1pt] (5.70000,0.00000)--(5.70000,5.66759);
\fill[black!9] (5.70000,0.00000)--(5.70000,0.00000)--(5.70747,0.03542)--(5.71525,0.07084)--(5.72333,0.10627)--(5.73172,0.14169)--(5.74041,0.17711)--(5.74941,0.21253)--(5.75871,0.24796)--(5.76832,0.28338)--(5.77824,0.31880)--(5.78845,0.35422)--(5.79898,0.38965)--(5.80980,0.42507)--(5.82094,0.46049)--(5.83238,0.49591)--(5.84412,0.53134)--(5.85617,0.56676)--(5.86852,0.60218)--(5.88118,0.63760)--(5.89414,0.67303)--(5.90741,0.70845)--(5.92098,0.74387)--(5.93486,0.77929)--(5.94905,0.81472)--(5.96354,0.85014)--(5.97833,0.88556)--(5.99343,0.92098)--(6.00883,0.95641)--(6.02454,0.99183)--(6.04056,1.02725)--(6.05687,1.06267)--(6.07350,1.09809)--(6.09043,1.13352)--(6.10766,1.16894)--(6.12520,1.20436)--(6.14305,1.23978)--(6.16109,1.27500)--(4.15000,1.27500)--(4.15011,1.27521)--(4.16856,1.31063)--(4.18732,1.34605)--(4.20639,1.38147)--(4.22576,1.41690)--(4.24543,1.45232)--(4.26541,1.48774)--(4.28569,1.52316)--(4.30628,1.55859)--(4.32718,1.59401)--(4.34838,1.62943)--(4.36988,1.66485)--(4.39152,1.70000)--(4.39169,1.70028)--(4.41373,1.73570)--(4.43592,1.77112)--(4.45826,1.80654)--(4.48076,1.84197)--(4.50341,1.87739)--(4.52621,1.91281)--(4.54916,1.94823)--(4.57227,1.98366)--(4.59552,2.01908)--(4.61893,2.05450)--(4.64250,2.08992)--(4.66621,2.12535)--(4.69008,2.16077)--(4.71410,2.19619)--(4.73827,2.23161)--(4.76260,2.26703)--(4.78708,2.30246)--(4.81171,2.33788)--(4.83649,2.37330)--(4.86143,2.40872)--(4.88651,2.44415)--(4.91175,2.47957)--(4.93715,2.51499)--(4.96269,2.55041)--(4.98839,2.58584)--(5.01424,2.62126)--(5.04025,2.65668)--(5.06640,2.69210)--(5.09271,2.72753)--(5.11917,2.76295)--(5.14578,2.79837)--(5.17255,2.83379)--(5.19947,2.86922)--(5.22654,2.90464)--(5.25376,2.94006)--(5.28114,2.97548)--(5.30867,3.01091)--(5.33635,3.04633)--(5.36418,3.08175)--(5.39217,3.11717)--(5.42031,3.15260)--(5.44860,3.18802)--(5.47704,3.22344)--(5.50564,3.25886)--(5.53439,3.29428)--(5.56329,3.32971)--(5.59234,3.36513)--(5.62155,3.40055)--(5.65091,3.43597)--(5.68042,3.47140)--(5.70000,3.49480)--(5.71008,3.50682)--(5.73990,3.54224)--(5.76987,3.57766)--(5.79999,3.61309)--(5.83026,3.64851)--(5.86069,3.68393)--(5.89127,3.71935)--(5.92200,3.75478)--(5.95288,3.79020)--(5.98392,3.82562)--(6.01511,3.86104)--(6.04645,3.89647)--(6.07795,3.93189)--(6.10959,3.96731)--(6.14139,4.00273)--(6.17334,4.03816)--(6.20545,4.07358)--(6.23770,4.10900)--(6.27011,4.14442)--(6.30268,4.17985)--(6.33539,4.21527)--(6.36826,4.25069)--(6.40128,4.28611)--(6.43445,4.32154)--(6.46777,4.35696)--(6.50125,4.39238)--(6.53488,4.42780)--(6.56866,4.46322)--(6.60260,4.49865)--(6.63668,4.53407)--(6.67092,4.56949)--(6.70531,4.60491)--(6.73986,4.64034)--(6.77456,4.67576)--(6.80941,4.71118)--(6.84441,4.74660)--(6.87956,4.78203)--(6.91487,4.81745)--(6.95033,4.85287)--(6.98594,4.88829)--(7.02171,4.92372)--(7.05763,4.95914)--(7.09370,4.99456)--(7.12992,5.02998)--(7.16629,5.06541)--(7.20196,5.10000)--(7.19977,5.10083)--(7.10604,5.13625)--(7.01230,5.17167)--(6.91857,5.20710)--(6.82483,5.24252)--(6.73109,5.27794)--(6.63736,5.31336)--(6.54362,5.34879)--(6.44989,5.38421)--(6.35615,5.41963)--(6.26241,5.45505)--(6.16868,5.49047)--(6.07494,5.52590)--(5.98121,5.56132)--(5.88747,5.59674)--(5.79374,5.63216)--(5.70000,5.66759)--(5.70000,5.66759)--cycle;
\draw[edge] (5.70000,0.00000)--(5.70747,0.03542)--(5.71525,0.07084)--(5.72333,0.10627)--(5.73172,0.14169)--(5.74041,0.17711)--(5.74941,0.21253)--(5.75871,0.24796)--(5.76832,0.28338)--(5.77824,0.31880)--(5.78845,0.35422)--(5.79898,0.38965)--(5.80980,0.42507)--(5.82094,0.46049)--(5.83238,0.49591)--(5.84412,0.53134)--(5.85617,0.56676)--(5.86852,0.60218)--(5.88118,0.63760)--(5.89414,0.67303)--(5.90741,0.70845)--(5.92098,0.74387)--(5.93486,0.77929)--(5.94905,0.81472)--(5.96354,0.85014)--(5.97833,0.88556)--(5.99343,0.92098)--(6.00883,0.95641)--(6.02454,0.99183)--(6.04056,1.02725)--(6.05687,1.06267)--(6.07350,1.09809)--(6.09043,1.13352)--(6.10766,1.16894)--(6.12520,1.20436)--(6.14305,1.23978)--(6.16109,1.27500)--(4.15000,1.27500)--(4.15011,1.27521)--(4.16856,1.31063)--(4.18732,1.34605)--(4.20639,1.38147)--(4.22576,1.41690)--(4.24543,1.45232)--(4.26541,1.48774)--(4.28569,1.52316)--(4.30628,1.55859)--(4.32718,1.59401)--(4.34838,1.62943)--(4.36988,1.66485)--(4.39152,1.70000)--(4.39169,1.70028)--(4.41373,1.73570)--(4.43592,1.77112)--(4.45826,1.80654)--(4.48076,1.84197)--(4.50341,1.87739)--(4.52621,1.91281)--(4.54916,1.94823)--(4.57227,1.98366)--(4.59552,2.01908)--(4.61893,2.05450)--(4.64250,2.08992)--(4.66621,2.12535)--(4.69008,2.16077)--(4.71410,2.19619)--(4.73827,2.23161)--(4.76260,2.26703)--(4.78708,2.30246)--(4.81171,2.33788)--(4.83649,2.37330)--(4.86143,2.40872)--(4.88651,2.44415)--(4.91175,2.47957)--(4.93715,2.51499)--(4.96269,2.55041)--(4.98839,2.58584)--(5.01424,2.62126)--(5.04025,2.65668)--(5.06640,2.69210)--(5.09271,2.72753)--(5.11917,2.76295)--(5.14578,2.79837)--(5.17255,2.83379)--(5.19947,2.86922)--(5.22654,2.90464)--(5.25376,2.94006)--(5.28114,2.97548)--(5.30867,3.01091)--(5.33635,3.04633)--(5.36418,3.08175)--(5.39217,3.11717)--(5.42031,3.15260)--(5.44860,3.18802)--(5.47704,3.22344)--(5.50564,3.25886)--(5.53439,3.29428)--(5.56329,3.32971)--(5.59234,3.36513)--(5.62155,3.40055)--(5.65091,3.43597)--(5.68042,3.47140)--(5.70000,3.49480)--(5.71008,3.50682)--(5.73990,3.54224)--(5.76987,3.57766)--(5.79999,3.61309)--(5.83026,3.64851)--(5.86069,3.68393)--(5.89127,3.71935)--(5.92200,3.75478)--(5.95288,3.79020)--(5.98392,3.82562)--(6.01511,3.86104)--(6.04645,3.89647)--(6.07795,3.93189)--(6.10959,3.96731)--(6.14139,4.00273)--(6.17334,4.03816)--(6.20545,4.07358)--(6.23770,4.10900)--(6.27011,4.14442)--(6.30268,4.17985)--(6.33539,4.21527)--(6.36826,4.25069)--(6.40128,4.28611)--(6.43445,4.32154)--(6.46777,4.35696)--(6.50125,4.39238)--(6.53488,4.42780)--(6.56866,4.46322)--(6.60260,4.49865)--(6.63668,4.53407)--(6.67092,4.56949)--(6.70531,4.60491)--(6.73986,4.64034)--(6.77456,4.67576)--(6.80941,4.71118)--(6.84441,4.74660)--(6.87956,4.78203)--(6.91487,4.81745)--(6.95033,4.85287)--(6.98594,4.88829)--(7.02171,4.92372)--(7.05763,4.95914)--(7.09370,4.99456)--(7.12992,5.02998)--(7.16629,5.06541)--(7.20196,5.10000)--(7.19977,5.10083)--(7.10604,5.13625)--(7.01230,5.17167)--(6.91857,5.20710)--(6.82483,5.24252)--(6.73109,5.27794)--(6.63736,5.31336)--(6.54362,5.34879)--(6.44989,5.38421)--(6.35615,5.41963)--(6.26241,5.45505)--(6.16868,5.49047)--(6.07494,5.52590)--(5.98121,5.56132)--(5.88747,5.59674)--(5.79374,5.63216)--(5.70000,5.66759);
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (4.15000,1.27500) {$-55.1284$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (5.70000,3.49480) {$0$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (5.70000,5.66759) {$0$};
\node[above right,font=\scriptsize,fill=white,inner sep=1pt] at (6.16109,1.27500) {$16.3994$};
\node[above] at (9.60000,-0.20000) {$M\ (\mathrm{kNm/m})$};
\draw[line width=1.1pt] (9.60000,0.00000)--(9.60000,5.66759);
\fill[black!9] (9.60000,0.00000)--(9.60000,0.00000)--(9.60013,0.03542)--(9.60052,0.07084)--(9.60119,0.10627)--(9.60213,0.14169)--(9.60338,0.17711)--(9.60493,0.21253)--(9.60680,0.24796)--(9.60899,0.28338)--(9.61152,0.31880)--(9.61440,0.35422)--(9.61763,0.38965)--(9.62124,0.42507)--(9.62522,0.46049)--(9.62959,0.49591)--(9.63437,0.53134)--(9.63955,0.56676)--(9.64516,0.60218)--(9.65119,0.63760)--(9.65767,0.67303)--(9.66461,0.70845)--(9.67200,0.74387)--(9.67987,0.77929)--(9.68823,0.81472)--(9.69708,0.85014)--(9.70643,0.88556)--(9.71631,0.92098)--(9.72671,0.95641)--(9.73764,0.99183)--(9.74912,1.02725)--(9.76117,1.06267)--(9.77378,1.09809)--(9.78697,1.13352)--(9.80075,1.16894)--(9.81513,1.20436)--(9.83012,1.23978)--(9.84564,1.27500)--(9.84533,1.27521)--(9.79212,1.31063)--(9.73955,1.34605)--(9.68764,1.38147)--(9.63639,1.41690)--(9.58582,1.45232)--(9.53593,1.48774)--(9.48674,1.52316)--(9.43825,1.55859)--(9.39047,1.59401)--(9.34343,1.62943)--(9.29712,1.66485)--(9.25191,1.70000)--(9.25156,1.70028)--(9.20676,1.73570)--(9.16272,1.77112)--(9.11945,1.80654)--(9.07696,1.84197)--(9.03524,1.87739)--(8.99431,1.91281)--(8.95417,1.94823)--(8.91482,1.98366)--(8.87628,2.01908)--(8.83854,2.05450)--(8.80161,2.08992)--(8.76550,2.12535)--(8.73021,2.16077)--(8.69574,2.19619)--(8.66211,2.23161)--(8.62932,2.26703)--(8.59737,2.30246)--(8.56626,2.33788)--(8.53601,2.37330)--(8.50662,2.40872)--(8.47810,2.44415)--(8.45044,2.47957)--(8.42365,2.51499)--(8.39775,2.55041)--(8.37273,2.58584)--(8.34860,2.62126)--(8.32537,2.65668)--(8.30303,2.69210)--(8.28160,2.72753)--(8.26109,2.76295)--(8.24149,2.79837)--(8.22281,2.83379)--(8.20506,2.86922)--(8.18824,2.90464)--(8.17236,2.94006)--(8.15742,2.97548)--(8.14343,3.01091)--(8.13039,3.04633)--(8.11831,3.08175)--(8.10720,3.11717)--(8.09705,3.15260)--(8.08788,3.18802)--(8.07969,3.22344)--(8.07248,3.25886)--(8.06627,3.29428)--(8.06105,3.32971)--(8.05683,3.36513)--(8.05361,3.40055)--(8.05141,3.43597)--(8.05022,3.47140)--(8.05000,3.49480)--(8.05006,3.50682)--(8.05092,3.54224)--(8.05282,3.57766)--(8.05575,3.61309)--(8.05972,3.64851)--(8.06475,3.68393)--(8.07083,3.71935)--(8.07796,3.75478)--(8.08616,3.79020)--(8.09543,3.82562)--(8.10577,3.86104)--(8.11720,3.89647)--(8.12970,3.93189)--(8.14330,3.96731)--(8.15800,4.00273)--(8.17379,4.03816)--(8.19069,4.07358)--(8.20870,4.10900)--(8.22783,4.14442)--(8.24808,4.17985)--(8.26946,4.21527)--(8.29197,4.25069)--(8.31562,4.28611)--(8.34041,4.32154)--(8.36635,4.35696)--(8.39344,4.39238)--(8.42169,4.42780)--(8.45111,4.46322)--(8.48169,4.49865)--(8.51345,4.53407)--(8.54639,4.56949)--(8.58052,4.60491)--(8.61583,4.64034)--(8.65234,4.67576)--(8.69005,4.71118)--(8.72897,4.74660)--(8.76910,4.78203)--(8.81045,4.81745)--(8.85301,4.85287)--(8.89681,4.88829)--(8.94183,4.92372)--(8.98810,4.95914)--(9.03561,4.99456)--(9.08436,5.02998)--(9.13437,5.06541)--(9.18443,5.10000)--(9.18564,5.10083)--(9.23582,5.13625)--(9.28276,5.17167)--(9.32646,5.20710)--(9.36692,5.24252)--(9.40415,5.27794)--(9.43814,5.31336)--(9.46889,5.34879)--(9.49641,5.38421)--(9.52069,5.41963)--(9.54173,5.45505)--(9.55954,5.49047)--(9.57410,5.52590)--(9.58543,5.56132)--(9.59353,5.59674)--(9.59838,5.63216)--(9.60000,5.66759)--(9.60000,5.66759)--cycle;
\draw[edge] (9.60000,0.00000)--(9.60013,0.03542)--(9.60052,0.07084)--(9.60119,0.10627)--(9.60213,0.14169)--(9.60338,0.17711)--(9.60493,0.21253)--(9.60680,0.24796)--(9.60899,0.28338)--(9.61152,0.31880)--(9.61440,0.35422)--(9.61763,0.38965)--(9.62124,0.42507)--(9.62522,0.46049)--(9.62959,0.49591)--(9.63437,0.53134)--(9.63955,0.56676)--(9.64516,0.60218)--(9.65119,0.63760)--(9.65767,0.67303)--(9.66461,0.70845)--(9.67200,0.74387)--(9.67987,0.77929)--(9.68823,0.81472)--(9.69708,0.85014)--(9.70643,0.88556)--(9.71631,0.92098)--(9.72671,0.95641)--(9.73764,0.99183)--(9.74912,1.02725)--(9.76117,1.06267)--(9.77378,1.09809)--(9.78697,1.13352)--(9.80075,1.16894)--(9.81513,1.20436)--(9.83012,1.23978)--(9.84564,1.27500)--(9.84533,1.27521)--(9.79212,1.31063)--(9.73955,1.34605)--(9.68764,1.38147)--(9.63639,1.41690)--(9.58582,1.45232)--(9.53593,1.48774)--(9.48674,1.52316)--(9.43825,1.55859)--(9.39047,1.59401)--(9.34343,1.62943)--(9.29712,1.66485)--(9.25191,1.70000)--(9.25156,1.70028)--(9.20676,1.73570)--(9.16272,1.77112)--(9.11945,1.80654)--(9.07696,1.84197)--(9.03524,1.87739)--(8.99431,1.91281)--(8.95417,1.94823)--(8.91482,1.98366)--(8.87628,2.01908)--(8.83854,2.05450)--(8.80161,2.08992)--(8.76550,2.12535)--(8.73021,2.16077)--(8.69574,2.19619)--(8.66211,2.23161)--(8.62932,2.26703)--(8.59737,2.30246)--(8.56626,2.33788)--(8.53601,2.37330)--(8.50662,2.40872)--(8.47810,2.44415)--(8.45044,2.47957)--(8.42365,2.51499)--(8.39775,2.55041)--(8.37273,2.58584)--(8.34860,2.62126)--(8.32537,2.65668)--(8.30303,2.69210)--(8.28160,2.72753)--(8.26109,2.76295)--(8.24149,2.79837)--(8.22281,2.83379)--(8.20506,2.86922)--(8.18824,2.90464)--(8.17236,2.94006)--(8.15742,2.97548)--(8.14343,3.01091)--(8.13039,3.04633)--(8.11831,3.08175)--(8.10720,3.11717)--(8.09705,3.15260)--(8.08788,3.18802)--(8.07969,3.22344)--(8.07248,3.25886)--(8.06627,3.29428)--(8.06105,3.32971)--(8.05683,3.36513)--(8.05361,3.40055)--(8.05141,3.43597)--(8.05022,3.47140)--(8.05000,3.49480)--(8.05006,3.50682)--(8.05092,3.54224)--(8.05282,3.57766)--(8.05575,3.61309)--(8.05972,3.64851)--(8.06475,3.68393)--(8.07083,3.71935)--(8.07796,3.75478)--(8.08616,3.79020)--(8.09543,3.82562)--(8.10577,3.86104)--(8.11720,3.89647)--(8.12970,3.93189)--(8.14330,3.96731)--(8.15800,4.00273)--(8.17379,4.03816)--(8.19069,4.07358)--(8.20870,4.10900)--(8.22783,4.14442)--(8.24808,4.17985)--(8.26946,4.21527)--(8.29197,4.25069)--(8.31562,4.28611)--(8.34041,4.32154)--(8.36635,4.35696)--(8.39344,4.39238)--(8.42169,4.42780)--(8.45111,4.46322)--(8.48169,4.49865)--(8.51345,4.53407)--(8.54639,4.56949)--(8.58052,4.60491)--(8.61583,4.64034)--(8.65234,4.67576)--(8.69005,4.71118)--(8.72897,4.74660)--(8.76910,4.78203)--(8.81045,4.81745)--(8.85301,4.85287)--(8.89681,4.88829)--(8.94183,4.92372)--(8.98810,4.95914)--(9.03561,4.99456)--(9.08436,5.02998)--(9.13437,5.06541)--(9.18443,5.10000)--(9.18564,5.10083)--(9.23582,5.13625)--(9.28276,5.17167)--(9.32646,5.20710)--(9.36692,5.24252)--(9.40415,5.27794)--(9.43814,5.31336)--(9.46889,5.34879)--(9.49641,5.38421)--(9.52069,5.41963)--(9.54173,5.45505)--(9.55954,5.49047)--(9.57410,5.52590)--(9.58543,5.56132)--(9.59353,5.59674)--(9.59838,5.63216)--(9.60000,5.66759);
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.60000,0.00000) {$0$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.84564,1.27500) {$10.5425$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (8.05000,3.49480) {$-66.5234$};
\node[right,fill=white,inner sep=1pt,font=\scriptsize] at (9.60000,5.66759) {$0$};
\draw[guide] (-0.10000,0.00000)--(11.45000,0.00000);
\node[left,font=\scriptsize] at (-0.15000,0.00000) {$0$};
\draw[guide] (-0.10000,1.27500)--(11.45000,1.27500);
\node[left,font=\scriptsize] at (-0.15000,1.27500) {$1.5$};
\draw[guide] (-0.10000,1.70000)--(11.45000,1.70000);
\node[left,font=\scriptsize] at (-0.15000,1.70000) {$2$};
\draw[guide] (-0.10000,5.10000)--(11.45000,5.10000);
\node[left,font=\scriptsize] at (-0.15000,5.10000) {$6$};
\draw[guide] (-0.10000,3.49480)--(11.45000,3.49480);
\node[left,font=\scriptsize] at (-0.15000,3.49480) {$4.1115$};
\draw[guide] (-0.10000,5.66759)--(11.45000,5.66759);
\node[left,font=\scriptsize] at (-0.15000,5.66759) {$6.6677$};
\node[above] at (-0.15000,-0.20000) {$z\ (m)$};

\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.15.** *Biểu đồ áp lực và nội lực của tường cừ. Từ trái sang phải: áp lực ròng $p$ (kPa); lực cắt $Q$ (kN/m); mômen uốn $M$ (kNm/m). Tại cao độ neo/chống, $Q$ gián đoạn một lượng bằng phản lực ngang $F$, còn $M$ liên tục. Các biểu đồ dùng chung trục chiều sâu $z$ (m); tại mũi cừ lý thuyết, $Q=M=0$.*

#### Bước 7. Thiết kế tiết diện thép


$$\boxed{W_{yc}=\frac{1000|M_{max}|}{[\sigma]}}$$


$$W_{yc}=\frac{1000\times66.5234}{210}=\boxed{316.778\,\mathrm{cm^3/m}}$$


$$\boxed{W_{chon}\ge W_{yc}}$$

Giả sử bảng tra có tiết diện $W=1000$ cm³/m; đây là giá trị minh họa, không gán mã sản phẩm. Kiểm tra $W=1000> 316.778$.


$$\boxed{\sigma_{thuc}=\frac{1000|M_{max}|}{W_{chon}}}$$


$$\sigma_{thuc}=\frac{1000\times66.5234}{1000}=\boxed{66.5234\,\mathrm{MPa}}$$

Thỏa mãn điều kiện chịu uốn theo ứng suất cho phép.


---

## III. Thiết kế và kiểm tra theo hệ số an toàn

**Bảng 4.11.** *Các yêu cầu thiết kế và cách sử dụng hệ số an toàn.*

| Mục đích | Cách sử dụng |
|---|---|
| Không cho HSAT chiết giảm hoặc HSAT = 1 | Giữ nguyên thông số đất |
| Giảm sức kháng bị động | $K_p^*=K_p/HSAT$ cho sơ đồ đất rời |
| Giảm lực dính | Chỉ khi đề quy định cách giảm |
| Gia tăng chiều sâu | $D_{tk}=HSAT_D D_{lt}$ |
| Thiết kế một thanh neo/chống ngang | $N_{tk}=HSAT_N Fs$ |
| Dự trữ chịu uốn (nếu đề yêu cầu riêng) | $HSAT_M=M_{tk}/\lvert M_{max}\rvert$ |

Không mặc định dùng cùng một HSAT cho tất cả các mục đích.

Công thức $c^*=c(K_p-1)/HSAT$ chỉ sử dụng khi đề quy định. Dùng $c$ trực tiếp trong $\sigma_6=4c-q_0$. Không tự thay $c^*$ hoặc $K_p^*$ của lớp cát vào phương trình bậc hai; chỉ giảm lực dính khi đề quy định (ví dụ $c_{tk}=c/HSAT$ nếu đề định nghĩa như vậy).

### 1. Thiết kế và kiểm tra chiều sâu chôn cừ

$$\boxed{D_{tk}=HSAT_D\,D_{lt}}$$


$$D_{tk}=1.4\times0.4455=\boxed{0.6237\,\mathrm m}$$


$$\boxed{HSAT_{D,thuc}=D_{thuc}/D_{lt}}$$

Nếu đề cho chiều sâu thực tế, áp dụng tỷ số trên để kiểm tra hệ số gia tăng yêu cầu.

### 2. HSAT chịu uốn

$$\boxed{M_{tk}=W[\sigma]/1000}$$


$$\boxed{HSAT_M=M_{tk}/|M_{max}|}$$


$$\boxed{W_{yc}=1000HSAT_M\,|M_{max}|/[\sigma]}$$


$$W_{yc}=\frac{1000\times1.25\times49.281}{210}=\boxed{293.3392\,\mathrm{cm^3/m}}$$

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

**Bảng 4.12.** *Các đại lượng tính toán theo phương pháp Rowe.*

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
