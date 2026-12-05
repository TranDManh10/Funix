---
title: "Dạng 02 – Tường cừ không neo cắm vào đất dính"
tags: [ho-dao-sau, tuong-cu, on-thi, dat-dinh]
---

# Dạng 02. Tường cừ không neo cắm vào đất dính

```mermaid
flowchart TD
    A["DẠNG 02 – KHÔNG NEO, ĐẤT DÍNH"]
    A --> B["Trường hợp 2.1<br/>Không có phụ tải (q = 0)"]
    A --> C["Trường hợp 2.2<br/>Có phụ tải phân bố đều (q > 0)"]
    B --> D["Trình tự tính toán<br/>Ví dụ minh họa"]
    C --> E["Trình tự tính toán<br/>Ví dụ minh họa"]
    D --> F["Thiết kế và kiểm tra theo HSAT"]
    E --> F
    F --> G["Chiều sâu chôn cừ D"]
    F --> H["Tiết diện thép hoặc BTCT"]
    F --> I["HSAT chịu uốn"]
    classDef mono fill:#fff,stroke:#222,color:#111,stroke-width:1px;
    class A,B,C,D,E,F,G,H,I mono;
    linkStyle default stroke:#444,stroke-width:1px;
```

**Sơ đồ 2.1.** *Phân loại trường hợp tính toán và các yêu cầu thiết kế.*

## Mục lục

- [[#I. Trường hợp 2.1 – Không có phụ tải]]
- [[#II. Trường hợp 2.2 – Có phụ tải phân bố đều]]
- [[#III. Thiết kế và kiểm tra theo hệ số an toàn]]

> [!note] Phạm vi và quy ước
> **Đất đắp phía trên ĐĐM là đất rời, chân cừ cắm vào sét** có $\varphi_u=0$, lực dính $c$ (sức kháng cắt không thoát nước). Tính trên 1 m dài tường; mặt đất ngang, áp lực nước hai bên cân bằng. $p>0$ hướng vào hố đào. Quy ước hình vẽ: nét gạch chéo biểu thị áp lực dương, nét gạch ngang biểu thị áp lực âm. Phần cát dùng dung trọng đẩy nổi, phần sét dùng $\gamma_{sat,s}$ trong công thức không thoát nước; không áp dụng máy móc cho điều kiện thấm hoặc khe nứt kéo khác.


## I. Trường hợp 2.1 – Không có phụ tải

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
\fill[black!8] (0,0)--(2.6,0)--(2.6,3.9000000000000004)--(0,3.9000000000000004)--cycle;
\fill[black!16] (-1.8,3.9000000000000004) rectangle (2.6,6.3369473291792096);
\draw[edge] (-1.80000,3.90000)--(2.60000,3.90000);
\draw[edge] (0.00000,0.00000)--(2.60000,0.00000);
\draw[black,line width=2.5pt] (0.00000,0.00000)--(0.00000,6.03695);
\draw[black,dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,0.97500)--(2.60000,0.97500);
\node[above] at (-0.85000,0.97500) {MNN};
\node[above] at (-0.85000,3.90000) {DDM};
\node[] at (1.30000,0.42000) {$\gamma,\varphi$};
\node[] at (1.30000,1.65000) {$\gamma_{sat},\varphi$};
\node[] at (1.30000,2.18000) {$c=0$};
\node[] at (1.30000,4.33000) {$c,\ \varphi_u=0$};
\node[] at (1.30000,4.76000) {$\gamma_{sat,s}$};
\draw[dim] (-2.10000,0.00000)--(-2.10000,3.90000) node[midway,left,fill=white,inner sep=1pt] {$H$};
\draw[dim] (-2.10000,3.90000)--(-2.10000,6.03695) node[midway,left,fill=white,inner sep=1pt] {$D$};
\draw[dim] (2.85000,0.00000)--(2.85000,0.97500) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (2.85000,0.97500)--(2.85000,3.90000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,6.03695) {$B$};
\draw[guide] (3.40000,0.00000)--(11.20000,0.00000);
\draw[guide] (3.40000,0.97500)--(11.20000,0.97500);
\draw[guide] (3.40000,3.90000)--(11.20000,3.90000);
\draw[guide] (3.40000,5.05548)--(11.20000,5.05548);
\draw[guide] (3.40000,6.03695)--(11.20000,6.03695);
\begin{scope}
\clip (7.50000,0.00000)--(8.02000,0.97500)--(8.89750,3.90000)--(7.50000,3.90000)--cycle;
\foreach \j in {3.50000,3.66000,...,8.99750}{\draw[thin,black!75] (\j,0.00000)--({\j+3.90000},3.90000);}
\end{scope}
\draw[edge] (7.50000,0.00000)--(8.02000,0.97500)--(8.89750,3.90000)--(7.50000,3.90000)--cycle;
\begin{scope}
\clip (7.50000,3.90000)--(6.25850,3.90000)--(6.25850,5.05548)--(7.50000,5.34839)--(7.50000,3.90000)--cycle;
\foreach \j in {3.97000,4.11000,...,5.34839}{\draw[thin,black!75] (6.25850,\j)--(7.50000,\j);}
\end{scope}
\draw[edge] (7.50000,3.90000)--(6.25850,3.90000)--(6.25850,5.05548)--(7.50000,5.34839)--(7.50000,3.90000)--cycle;
\begin{scope}
\clip (7.50000,5.34839)--(10.41850,6.03695)--(7.50000,6.03695)--cycle;
\foreach \j in {6.71144,6.87144,...,10.51850}{\draw[thin,black!75] (\j,5.34839)--({\j+0.68856},6.03695);}
\end{scope}
\draw[edge] (7.50000,5.34839)--(10.41850,6.03695)--(7.50000,6.03695)--cycle;
\draw[dashed] (6.25850,5.05548)--(6.25850,6.03695);
\draw[dashed] (6.25850,6.03695)--(7.50000,6.03695);
\draw[black,line width=1.2pt] (7.50000,0.00000)--(7.50000,6.03695);
\node[above] at (7.50000,0.00000) {$p_{net}$};
\node[right,fill=white,inner sep=1pt] at (8.02000,0.97500) {$\sigma'_1$};
\node[above right] at (8.89750,3.90000) {$\sigma'_2$};
\node[left,fill=white,inner sep=1pt] at (6.25850,3.90000) {$-\sigma_6$};
\node[below] at (10.41850,6.03695) {$+\sigma_7$};
\node[below right] at (7.50000,3.90000) {$E$};
\node[below] at (7.50000,6.03695) {$B$};
\draw[dim] (10.90000,3.90000)--(10.90000,5.05548) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\draw[dim] (10.90000,5.05548)--(10.90000,6.03695) node[midway,right,fill=white,inner sep=1pt] {$L_4$};
\draw[->,line width=1.5pt] (10.00000,2.49391)--(7.50000,2.49391);
\node[above] at (9.40000,2.49391) {$P_1$};
\draw[dim] (10.70000,2.49391)--(10.70000,3.90000) node[midway,right,fill=white,inner sep=1pt] {$z_1$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.1.** *Sơ đồ tính toán tường cừ không có phụ tải. Bên trái: lớp đất rời phía trên đáy hố đào và lớp sét ở chân cừ. Bên phải: áp lực ròng, hợp lực $P_1$, cánh tay đòn $z_1$, đoạn áp lực không đổi $-\sigma_6$ và vùng đảo chiều đến $+\sigma_7$. Áp lực gián đoạn tại đáy hố đào; hình không theo tỷ lệ chung.*

**Bảng 2.1.** *Ký hiệu và ý nghĩa các đại lượng.*

| Ký hiệu | Ý nghĩa |
|---|---|
| $H=L_1+L_2$ | Chiều sâu hố đào |
| $L_1,L_2$ | Chiều dày cát phía trên và dưới MNN |
| $D=L_3+L_4$ | Chiều sâu chôn cừ lý thuyết |
| $L_3$ | ĐĐM đến đầu vùng đảo chiều áp lực |
| $L_4$ | Chiều cao vùng hiệu chỉnh đến mũi cừ B |
| $q_0$ | Ứng suất phủ tại ĐĐM |
| $P_1$ | Tổng hợp lực áp lực cát phía trên ĐĐM |
| $z_1$ | Cánh tay đòn của $P_1$ đến ĐĐM |
| $\sigma_6$ | Độ lớn áp lực ròng chống lại chuyển vị trong sét |
| $\sigma_7$ | Độ lớn áp lực ròng đảo chiều tại mũi cừ |
| $z'$ | Độ sâu mặt cắt $Q=0$ tính từ ĐĐM |

### 2. Trình tự tính toán

#### Bước 1. Tính ứng suất và áp lực ngang

**Đất rời phía trên ĐĐM:**

$$\boxed{\gamma'=\gamma_{sat}-\gamma_w}$$

$$\boxed{K_a=\tan^2(45^\circ-\varphi/2),\qquad K_p=\tan^2(45^\circ+\varphi/2)}$$

**Đất sét phía dưới ĐĐM:**

$$\boxed{\varphi_u=0,\qquad K_{a,s}=K_{p,s}=1}$$

**Chú thích HSAT:**

- Đối với cát phía trên: nếu đề yêu cầu chiết giảm áp lực bị động, $K_p^*=K_p/HSAT$. Không giảm $K_a$. Khi HSAT = 1, $K_p^*=K_p$.
- Đối với sét ở chân cừ: dùng $K_{a,s}=K_{p,s}=1$ và $c$. Không tự thay $c$ bằng $c^*$ hoặc đưa $K_p^*$ của cát vào $4c\pm q_0$.
- Chỉ hiệu chỉnh lực dính khi đề quy định rõ; xem mục III.


**Áp lực tại các cao độ:**

$$\boxed{q_0=\gamma L_1+\gamma'L_2}$$

$$\boxed{\begin{aligned}\sigma'_1&=K_a(\gamma L_1)\\
\sigma'_2&=K_a(\gamma L_1+\gamma'L_2)
\end{aligned}}$$

**Áp lực trong đất sét, phía trên điểm xoay** (với $z$ đo từ mặt đất):

$$\boxed{\begin{aligned}
\sigma_a&=\gamma L_1+\gamma'L_2+\gamma_{sat,s}(z-L_1-L_2)-2c\\
\sigma_p&=\gamma_{sat,s}(z-L_1-L_2)+2c\\
\sigma_6&=\sigma_p-\sigma_a=4c-q_0
\end{aligned}}$$

**Tại mũi cừ khi áp lực đổi chiều:**

$$\boxed{\begin{aligned}
\sigma_a&=\gamma_{sat,s}D-2c\\
\sigma_p&=\gamma_{sat,s}D+q_0+2c\\
\sigma_7&=\sigma_p-\sigma_a=4c+q_0
\end{aligned}}$$

#### Bước 2. Quy đổi biểu đồ áp lực thành hợp lực và cánh tay đòn

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\draw[black,line width=1.4pt] (0.00000,0.00000)--(0.00000,4.80000);
\node[below] at (0.00000,4.80000) {$E$};
\draw[dim] (-0.80000,0.00000)--(-0.80000,1.20000) node[midway,left,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.80000,1.20000)--(-0.80000,4.80000) node[midway,left,fill=white,inner sep=1pt] {$L_2$};
\begin{scope}
\clip (0.00000,0.00000)--(0.96000,1.20000)--(0.00000,1.20000)--cycle;
\foreach \j in {-1.30000,-1.14000,...,1.06000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.20000},1.20000);}
\end{scope}
\draw[edge] (0.00000,0.00000)--(0.96000,1.20000)--(0.00000,1.20000)--cycle;
\node[fill=white,inner sep=1pt] at (0.32000,0.80000) {$P_1$};
\draw[->,line width=1.2pt] (5.00000,0.80000)--(4.00000,0.80000);
\node[above] at (4.50000,0.80000) {$P_1$};
\draw[dim] (6.00000,0.80000)--(6.00000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\begin{scope}
\clip (0.00000,1.20000)--(0.96000,1.20000)--(0.96000,4.80000)--(0.00000,4.80000)--cycle;
\foreach \j in {-3.70000,-3.54000,...,1.06000}{\draw[thin,black!75] (\j,1.20000)--({\j+3.60000},4.80000);}
\end{scope}
\draw[edge] (0.00000,1.20000)--(0.96000,1.20000)--(0.96000,4.80000)--(0.00000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.48000,3.00000) {$P_2$};
\draw[->,line width=1.2pt] (5.00000,3.00000)--(4.00000,3.00000);
\node[above] at (4.50000,3.00000) {$P_2$};
\draw[dim] (6.60000,3.00000)--(6.60000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\begin{scope}
\clip (0.96000,1.20000)--(2.58000,4.80000)--(0.96000,4.80000)--cycle;
\foreach \j in {-2.74000,-2.58000,...,2.68000}{\draw[thin,black!75] (\j,1.20000)--({\j+3.60000},4.80000);}
\end{scope}
\draw[edge] (0.96000,1.20000)--(2.58000,4.80000)--(0.96000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (1.50000,3.60000) {$P_3$};
\draw[->,line width=1.2pt] (5.00000,3.60000)--(4.00000,3.60000);
\node[above] at (4.50000,3.60000) {$P_3$};
\draw[dim] (7.20000,3.60000)--(7.20000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\draw[guide] (0.00000,0.00000)--(8.70000,0.00000);
\draw[guide] (0.00000,1.20000)--(8.70000,1.20000);
\draw[guide] (0.00000,4.80000)--(8.70000,4.80000);
\draw[black,line width=1.4pt] (4.00000,0.00000)--(4.00000,4.80000);
\node[below] at (4.00000,4.80000) {$E$};
\node[right] at (0.96000,1.20000) {$\sigma'_1$};
\node[right] at (2.58000,4.80000) {$\sigma'_2$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.2.** *Quy đổi biểu đồ áp lực phía trên đáy hố đào. Bên trái: phân chia diện tích thành 3 thành phần. Bên phải: các hợp lực thành phần $P_i$ và cánh tay đòn $a_i$ đo đến đáy hố đào E.*

Trong bảng dưới đây, $P_i$ là các lực thành phần. Cộng các thành phần thành $P$, rồi đặt $P_1=P$ trong các công thức từ Bước 3. Cánh tay đòn đo đến ĐĐM.

**Bảng 2.2.** *Hợp lực thành phần và cánh tay đòn.*

| Hình | Hợp lực thành phần | Cánh tay đòn |
|---|---|---|
| Tam giác 1 | $P_1=\sigma'_1L_1/2$ | $a_1=L_1/3+L_2$ |
| Chữ nhật 2 | $P_2=\sigma'_1L_2$ | $a_2=L_2/2$ |
| Tam giác 3 | $P_3=(\sigma'_2-\sigma'_1)L_2/2$ | $a_3=L_2/3$ |


$$\boxed{P=\sum P_i,\qquad z_1=\bar z=\frac{\sum P_i a_i}{P}}$$

Từ Bước 3 dùng $P_1=P$. **Không cộng phần sét vào hợp lực này.**

#### Bước 3. Giải phương trình bậc hai tìm D

**Phương trình xác định chiều sâu chôn cừ:**

$$\boxed{D^2(4c-q_0)-2DP_1-\frac{P_1(P_1+12cz_1)}{q_0+2c}=0}$$

Nhập hệ số phương trình bậc hai vào máy tính (không cần lập lại cân bằng lực và mômen):

**Bảng 2.3.** *Các hệ số của phương trình tính toán.*

| Hệ số | Giá trị |
|---|---|
| $a$ | $4c-q_0$ |
| $b$ | $-2P_1$ |
| $c_{pt}$ | $-P_1(P_1+12cz_1)/(q_0+2c)$ |

Chọn nghiệm thực dương phù hợp.

#### Bước 4. Thiết kế chiều sâu chôn cừ và hoàn thiện biểu đồ

$$\boxed{L_4=\frac{D(4c-q_0)-P_1}{4c}}$$

$$\boxed{L_3=D-L_4}$$

Kiểm tra $0<L_4<D$. **Khác Dạng 01: $L_3$ không phải khoảng cách tới điểm áp lực bằng 0.**

$$\boxed{D_{lt}=D,\qquad D_{tk}=HSAT_D D_{lt},\qquad L_{cu}=H+D_{tk}}$$

Hệ số gia tăng lấy theo đề. Không tự động dùng lại HSAT chiết giảm sức kháng.

#### Bước 5. Tính nội lực và mômen lớn nhất

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\draw[black,line width=1.4pt] (0.00000,0.00000)--(0.00000,5.00000);
\begin{scope}
\clip (0.00000,0.00000)--(0.70000,0.90000)--(1.40000,3.60000)--(0.00000,3.60000)--cycle;
\foreach \j in {-3.70000,-3.54000,...,1.50000}{\draw[thin,black!75] (\j,0.00000)--({\j+3.60000},3.60000);}
\end{scope}
\draw[edge] (0.00000,0.00000)--(0.70000,0.90000)--(1.40000,3.60000)--(0.00000,3.60000)--cycle;
\begin{scope}
\clip (0.00000,3.60000)--(-1.30000,3.60000)--(-1.30000,5.00000)--(0.00000,5.00000)--cycle;
\foreach \j in {3.67000,3.81000,...,5.00000}{\draw[thin,black!75] (-1.30000,\j)--(0.00000,\j);}
\end{scope}
\draw[edge] (0.00000,3.60000)--(-1.30000,3.60000)--(-1.30000,5.00000)--(0.00000,5.00000)--cycle;
\draw[->,line width=1.5pt] (2.70000,1.80000)--(0.00000,1.80000);
\node[above] at (2.50000,1.80000) {$P_1$};
\draw[->,line width=1.5pt] (-1.60000,4.30000)--(0.00000,4.30000);
\node[above] at (-1.50000,4.30000) {$\sigma_6 z\prime$};
\draw[dim] (3.00000,1.80000)--(3.00000,3.60000) node[midway,right,fill=white,inner sep=1pt] {$z_1$};
\draw[dim] (3.00000,3.60000)--(3.00000,5.00000) node[midway,right,fill=white,inner sep=1pt] {$z'$};
\draw[dim] (-2.20000,4.30000)--(-2.20000,5.00000) node[midway,left,fill=white,inner sep=1pt] {$z'/2$};
\node[right] at (0.00000,3.60000) {$E$};
\node[below] at (0.00000,5.00000) {$S$};
\node[right] at (1.00000,5.15000) {$Q=0$};
\node[above] at (-0.65000,3.60000) {$-\sigma_6$};
\node[right] at (0.00000,5.65000) {$M_{max}$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.3.** *Sơ đồ xác định mômen cực đại tại mặt cắt S. Hợp lực $P_1$ và sức kháng ròng $\sigma_6 z'$ tác dụng trái chiều. Cánh tay đòn của sức kháng hình chữ nhật đến S bằng $z'/2$; tại S, $Q=0$.*

$$\boxed{z'=\frac{P_1}{\sigma_6}=\frac{P_1}{4c-q_0}}$$

$$\boxed{z_S=L_1+L_2+z'}$$

Kiểm tra $0<z'\le L_3$.

$$\boxed{M_{max}=P_1(z'+z_1)-\frac{\sigma_6(z')^2}{2}}$$

**Biểu đồ nội lực (nếu đề yêu cầu):** Với mỗi đoạn áp lực tuyến tính $p(t)=p_i+mt$, tọa độ $t$ đo từ đầu đoạn:

$$\boxed{\begin{aligned}Q(t)&=Q_i+p_it+\frac{mt^2}{2}\\ M(t)&=M_i+Q_it+\frac{p_it^2}{2}+\frac{mt^3}{6}\end{aligned}}$$

**Bảng 2.4.** *Thông số áp lực dùng để xác định nội lực từng đoạn.*

| Đoạn | $p_i$ | Độ dốc $m$ | Chiều dài |
|---|---|---|---|
| MĐ – MNN | $0$ | $K_a\gamma$ | $L_1$ |
| MNN – ĐĐM | $\sigma'_1$ | $K_a\gamma'$ | $L_2$ |
| ĐĐM – đầu hiệu chỉnh | $-\sigma_6$ | $0$ | $L_3$ |
| Đầu hiệu chỉnh – B | $-\sigma_6$ | $(\sigma_6+\sigma_7)/L_4=8c/L_4$ | $L_4$ |

$Q_A=M_A=0$; tại ĐĐM $Q=P_1,\ M=P_1z_1$. Tại mũi cừ lý thuyết kiểm tra $Q_B=M_B=0$. Không tự kéo dài biểu đồ cân bằng đến $D_{tk}$.

#### Bước 6. Thiết kế tiết diện

**a. Tường BTCT**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0) rectangle (4,2.4);
\draw[edge] (0,0) rectangle (4,2.4);
\fill[black!22] (0,0) rectangle (4,.38);
\draw[thin] (0,.38)--(4,.38);
\foreach \j in {.3,.85,...,3.7}{\fill[black] (\j,2.16) circle (.07);}
\draw[dim] (-.55,0)--(-.55,2.4) node[midway,left] {$h$};
\draw[dim] (-1.1,0)--(-1.1,2.16) node[midway,left] {$h_0$};
\draw[dim] (0,2.85)--(4,2.85) node[midway,below] {$b=1000\,\mathrm{mm}$};
\node[above] at (2,2.1) {$A_s$};
\draw[dim] (4.4,0)--(4.4,.38) node[midway,right] {$x$};
\draw[->,line width=1.5pt] (6,.19)--(7.6,.19) node[right] {$R_b b x$};
\draw[<-,line width=1.5pt] (6,2.16)--(7.6,2.16) node[right] {$R_s A_s$};
\draw[dim] (5.65,.19)--(5.65,2.16) node[midway,right] {$h_0-x/2$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.4.** *Tiết diện tường bê tông cốt thép chịu uốn đơn. Bên trái: tiết diện tính toán, chiều cao làm việc $h_0$, chiều cao vùng nén $x$ và cốt thép chịu kéo $A_s$. Bên phải: cặp nội lực nén bê tông và kéo cốt thép, với cánh tay đòn $h_0-x/2$.*

$$\boxed{h_0=h-a,\qquad h_0\approx0.9h}$$

Tính gần đúng:

$$\boxed{A_s\approx\frac{|M_{max}|}{0.9R_s h_0}}$$

Tính theo tiết diện chịu uốn đơn:

$$\boxed{\begin{aligned}A_0&=\frac{|M_{max}|}{R_b b h_0^2}\\ \alpha&=1-\sqrt{1-2A_0}\\ A_s&=\frac{\alpha R_b b h_0}{R_s}\end{aligned}}$$

$$\boxed{A_\phi=\frac{\pi\phi^2}{4},\qquad A_{s,bt}=nA_\phi,\qquad A_{s,bt}=\frac{1000A_\phi}{s}}$$

$$\boxed{A_{s,bt}\ge A_s}$$

Dùng N–mm–MPa, $1\,\mathrm{kNm}=10^6\,\mathrm{Nmm}$. Kiểm tra giới hạn chịu uốn đơn và cấu tạo theo đề. Đây chỉ là tính cốt thép chịu uốn, chưa kiểm tra cắt, nứt hoặc toàn bộ cấu tạo.

**b. Cừ thép – nếu đề yêu cầu**

$$\boxed{W_{yc}=\frac{1000|M_{max}|}{[\sigma]}}$$

$$\boxed{W_{ch}\ge W_{yc},\qquad \sigma_{thuc}=\frac{1000|M_{max}|}{W_{ch}}\le[\sigma]}$$

Trong công thức này $W_{ch}$ là mômen kháng uốn tiết diện chọn, $W$ tính bằng cm³/m, $M$ bằng kNm/m, $[\sigma]$ bằng MPa.

**★ Nếu đề yêu cầu hệ số dự trữ chịu uốn riêng:**

$$\boxed{M_{tk}=\frac{W_{ch}[\sigma]}{1000},\qquad HSAT_M=\frac{M_{tk}}{|M_{max}|}}$$

$$\boxed{W_{yc}=\frac{1000 HSAT_M|M_{max}|}{[\sigma]}}$$

Không nhân thêm HSAT nếu đã bao gồm trong ứng suất cho phép hoặc mômen tính toán.


### 3. Ví dụ 2.1 – Không có phụ tải



**Đề bài.** Tính biểu đồ áp lực, chiều sâu chôn cừ, mômen lớn nhất và bố trí cốt thép cho tường BTCT.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0)--(2.6,0)--(2.6,3.9000000000000004)--(0,3.9000000000000004)--cycle;
\fill[black!16] (-1.8,3.9000000000000004) rectangle (2.6,6.3369473291792096);
\draw[edge] (-1.80000,3.90000)--(2.60000,3.90000);
\draw[edge] (0.00000,0.00000)--(2.60000,0.00000);
\draw[black,line width=2.5pt] (0.00000,0.00000)--(0.00000,6.03695);
\draw[black,dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,0.97500)--(2.60000,0.97500);
\node[above] at (-0.85000,0.97500) {MNN};
\node[above] at (-0.85000,3.90000) {DDM};
\node[] at (1.30000,0.42000) {$\gamma=16$};
\node[] at (1.30000,1.65000) {$\gamma_{sat}=19$};
\node[] at (1.30000,2.18000) {$\varphi=30^\circ$};
\node[] at (1.30000,4.33000) {$c=40\,\mathrm{kPa}$};
\node[] at (1.30000,4.76000) {$\gamma_{sat,s}=20$};
\draw[dim] (-2.10000,0.00000)--(-2.10000,3.90000) node[midway,left,fill=white,inner sep=1pt] {$H=6$};
\draw[dim] (-2.10000,3.90000)--(-2.10000,6.03695) node[midway,left,fill=white,inner sep=1pt] {$D=?$};
\draw[dim] (2.85000,0.00000)--(2.85000,0.97500) node[midway,right,fill=white,inner sep=1pt] {$1.5$};
\draw[dim] (2.85000,0.97500)--(2.85000,3.90000) node[midway,right,fill=white,inner sep=1pt] {$4.5$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,6.03695) {$B$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.5.** *Sơ đồ hình học và thông số của bài toán không có phụ tải. Các kích thước hố đào, vị trí mực nước ngầm và chỉ tiêu cơ lý của cát, sét; chiều sâu chôn cừ cần xác định. Dung trọng tính bằng kN/m³, lực dính và phụ tải tính bằng kPa.*

**Bảng 2.5.** *Thông số đầu vào của bài toán.*

| Thông số | Giá trị |
|---|---:|
| $H$ | 6 m |
| $L_1,L_2$ | 1.5 m; 4.5 m |
| $\gamma,\gamma_{sat}$ của cát | 16; 19 kN/m³ |
| $\gamma_w$ | 10 kN/m³ |
| $\varphi$ của cát | 30° |
| $\gamma_{sat,s}$ của sét | 20 kN/m³ |
| $c$ của sét | 40 kPa |
| $\varphi_u$ của sét | 0° |
| $HSAT$ bài cân bằng | 1 |
| $HSAT_D$ | 1.2 |
| $h,b$ | 600; 1000 mm |
| $R_s$ | 270 MPa |
| $R_b$ | 12 MPa (theo cách đổi 120 daN/cm²) |
| $q$ | 0 kPa |


#### Bước 1. Tính ứng suất và áp lực ngang

$$\boxed{\gamma'=\gamma_{sat}-\gamma_w}$$

$$\gamma'=19-10=\boxed{9\,\mathrm{kN/m^3}}$$

$$\boxed{K_a=\tan^2(45^\circ-\varphi/2),\quad K_p=\frac{1}{K_a}}$$

$$K_a=\tan^2(45^\circ-15^\circ)=\boxed{1/3},\qquad K_p=\boxed{3}$$

$$\boxed{K_p^*=\frac{K_p}{HSAT}}\qquad K_p^*=3/1=3$$

Đối với sét, $K_{a,s}=K_{p,s}=1$.


$$\boxed{q_0=\gamma L_1+\gamma'L_2}$$

$$q_0=16\times1.5+9\times4.5=\boxed{64.5\,\mathrm{kPa}}$$

$$\boxed{\begin{aligned}\sigma'_1&=K_a(\gamma L_1)\\\sigma'_2&=K_a(\gamma L_1+\gamma'L_2)\end{aligned}}$$

$$\begin{aligned}\sigma'_1&=(16\times1.5)/3=\boxed{8.000\,\mathrm{kPa}}\\
\sigma'_2&=64.5/3=\boxed{21.500\,\mathrm{kPa}}\end{aligned}$$

$$\boxed{\sigma_6=4c-q_0,\qquad\sigma_7=4c+q_0}$$

$$\begin{aligned}\sigma_6&=4\times40-64.5=\boxed{95.5\,\mathrm{kPa}}\\\sigma_7&=4\times40+64.5=\boxed{224.5\,\mathrm{kPa}}\end{aligned}$$

#### Bước 2. Tính hợp lực và cánh tay đòn

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\draw[black,line width=1.4pt] (0.00000,0.00000)--(0.00000,4.80000);
\node[below] at (0.00000,4.80000) {$E$};
\draw[dim] (-0.80000,0.00000)--(-0.80000,1.20000) node[midway,left,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.80000,1.20000)--(-0.80000,4.80000) node[midway,left,fill=white,inner sep=1pt] {$L_2$};
\begin{scope}
\clip (0.00000,0.00000)--(0.96000,1.20000)--(0.00000,1.20000)--cycle;
\foreach \j in {-1.30000,-1.14000,...,1.06000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.20000},1.20000);}
\end{scope}
\draw[edge] (0.00000,0.00000)--(0.96000,1.20000)--(0.00000,1.20000)--cycle;
\node[fill=white,inner sep=1pt] at (0.32000,0.80000) {$P_1$};
\draw[->,line width=1.2pt] (5.00000,0.80000)--(4.00000,0.80000);
\node[above] at (4.50000,0.80000) {$P_1$};
\draw[dim] (6.00000,0.80000)--(6.00000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\begin{scope}
\clip (0.00000,1.20000)--(0.96000,1.20000)--(0.96000,4.80000)--(0.00000,4.80000)--cycle;
\foreach \j in {-3.70000,-3.54000,...,1.06000}{\draw[thin,black!75] (\j,1.20000)--({\j+3.60000},4.80000);}
\end{scope}
\draw[edge] (0.00000,1.20000)--(0.96000,1.20000)--(0.96000,4.80000)--(0.00000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.48000,3.00000) {$P_2$};
\draw[->,line width=1.2pt] (5.00000,3.00000)--(4.00000,3.00000);
\node[above] at (4.50000,3.00000) {$P_2$};
\draw[dim] (6.60000,3.00000)--(6.60000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\begin{scope}
\clip (0.96000,1.20000)--(2.58000,4.80000)--(0.96000,4.80000)--cycle;
\foreach \j in {-2.74000,-2.58000,...,2.68000}{\draw[thin,black!75] (\j,1.20000)--({\j+3.60000},4.80000);}
\end{scope}
\draw[edge] (0.96000,1.20000)--(2.58000,4.80000)--(0.96000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (1.50000,3.60000) {$P_3$};
\draw[->,line width=1.2pt] (5.00000,3.60000)--(4.00000,3.60000);
\node[above] at (4.50000,3.60000) {$P_3$};
\draw[dim] (7.20000,3.60000)--(7.20000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\draw[guide] (0.00000,0.00000)--(8.70000,0.00000);
\draw[guide] (0.00000,1.20000)--(8.70000,1.20000);
\draw[guide] (0.00000,4.80000)--(8.70000,4.80000);
\draw[black,line width=1.4pt] (4.00000,0.00000)--(4.00000,4.80000);
\node[below] at (4.00000,4.80000) {$E$};
\node[right] at (0.96000,1.20000) {$8.000$};
\node[right] at (2.58000,4.80000) {$21.500$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.6.** *Phân chia biểu đồ áp lực trong ví dụ. Bên trái: biểu đồ áp lực (kPa) được chia thành 3 phần. Bên phải: các lực $P_i$ và cánh tay đòn tương ứng đến đáy hố đào E.*

$$\boxed{\begin{aligned}P_1&=\sigma'_1L_1/2\\P_2&=\sigma'_1 L_2\\P_3&=(\sigma'_2-\sigma'_1)L_2/2\end{aligned}}$$


$$\begin{aligned}P_1&=8.000\times1.5/2=6.000\\P_2&=8.000\times4.5=36.000\\P_3&=(21.500-8.000)\times4.5/2=30.375\end{aligned}$$


$$\boxed{\begin{aligned}a_1&=L_1/3+L_2\\a_2&=L_2/2\\a_3&=L_2/3\end{aligned}}$$


$$\begin{aligned}a_1&=1.5/3+4.5=5.000\\a_2&=4.5/2=2.250\\a_3&=4.5/3=1.500\end{aligned}$$


**Bảng 2.6.** *Tính hợp lực và mômen của các thành phần.*

| Hình | $P_i$ (kN/m) | $a_i$ (m) | $P_i a_i$ (kNm/m) |
|---|---:|---:|---:|
| 1 | 6.000 | 5.000 | 30.000 |
| 2 | 36.000 | 2.250 | 81.000 |
| 3 | 30.375 | 1.500 | 45.562 |
| **Tổng** | **72.375** | | **156.562** |


$$\boxed{P=\sum P_i,\qquad z_1=\frac{\sum P_i a_i}{P}}$$

$$P=6.000+36.000+30.375=\boxed{72.375\,\mathrm{kN/m}}$$

$$z_1=\frac{156.5625}{72.375}=\boxed{2.163212\,\mathrm{m}}$$

Từ đây $P_1=P=72.375\,\mathrm{kN/m}$.

#### Bước 3. Giải phương trình bậc hai tìm D

$$\boxed{D^2(4c-q_0)-2DP_1-\frac{P_1(P_1+12cz_1)}{q_0+2c}=0}$$

Thay số:

$$\begin{aligned} &D^2(4\times40-64.5)-2D\times72.375\\ &-\frac{72.375(72.375+12\times40\times2.163212)}{64.5+2\times40}=0\end{aligned}$$

$$ 95.5D^2-144.75D-556.319=0$$

Giải phương trình và chọn nghiệm dương:

$$\boxed{D=3.288\,\mathrm{m}}$$

#### Bước 4. Thiết kế chiều sâu chôn cừ

$$\boxed{L_4=\frac{D(4c-q_0)-P_1}{4c},\qquad L_3=D-L_4}$$

$$L_4=\frac{3.287611(4\times40-64.5)-72.375}{4\times40}=\boxed{1.510\,\mathrm{m}}$$

$$L_3=3.287611-1.509949=\boxed{1.778\,\mathrm{m}}$$

$$\boxed{D_{tk}=HSAT_D D,\qquad L_{cu}=H+D_{tk}}$$

$$D_{tk}=1.2\times3.287611=\boxed{3.945\,\mathrm{m}}$$

Chọn tròn lên $D_{tk}=4\,\mathrm{m}$:

$$L_{cu}=6+4=\boxed{10\,\mathrm{m}}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0)--(2.6,0)--(2.6,3.9000000000000004)--(0,3.9000000000000004)--cycle;
\fill[black!16] (-1.8,3.9000000000000004) rectangle (2.6,6.3369473291792096);
\draw[edge] (-1.80000,3.90000)--(2.60000,3.90000);
\draw[edge] (0.00000,0.00000)--(2.60000,0.00000);
\draw[black,line width=2.5pt] (0.00000,0.00000)--(0.00000,6.03695);
\draw[black,dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,0.97500)--(2.60000,0.97500);
\node[above] at (-0.85000,0.97500) {MNN};
\node[above] at (-0.85000,3.90000) {DDM};
\node[] at (1.30000,0.42000) {$\gamma=16$};
\node[] at (1.30000,1.65000) {$\gamma_{sat}=19$};
\node[] at (1.30000,2.18000) {$\varphi=30^\circ$};
\node[] at (1.30000,4.33000) {$c=40\,\mathrm{kPa}$};
\node[] at (1.30000,4.76000) {$\gamma_{sat,s}=20$};
\draw[dim] (-2.10000,0.00000)--(-2.10000,3.90000) node[midway,left,fill=white,inner sep=1pt] {$H=6$};
\draw[dim] (-2.10000,3.90000)--(-2.10000,6.03695) node[midway,left,fill=white,inner sep=1pt] {$D=3.288$};
\draw[dim] (2.85000,0.00000)--(2.85000,0.97500) node[midway,right,fill=white,inner sep=1pt] {$1.5$};
\draw[dim] (2.85000,0.97500)--(2.85000,3.90000) node[midway,right,fill=white,inner sep=1pt] {$4.5$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,6.03695) {$B$};
\draw[guide] (3.40000,0.00000)--(11.20000,0.00000);
\draw[guide] (3.40000,0.97500)--(11.20000,0.97500);
\draw[guide] (3.40000,3.90000)--(11.20000,3.90000);
\draw[guide] (3.40000,5.05548)--(11.20000,5.05548);
\draw[guide] (3.40000,6.03695)--(11.20000,6.03695);
\begin{scope}
\clip (7.50000,0.00000)--(8.02000,0.97500)--(8.89750,3.90000)--(7.50000,3.90000)--cycle;
\foreach \j in {3.50000,3.66000,...,8.99750}{\draw[thin,black!75] (\j,0.00000)--({\j+3.90000},3.90000);}
\end{scope}
\draw[edge] (7.50000,0.00000)--(8.02000,0.97500)--(8.89750,3.90000)--(7.50000,3.90000)--cycle;
\begin{scope}
\clip (7.50000,3.90000)--(6.25850,3.90000)--(6.25850,5.05548)--(7.50000,5.34839)--(7.50000,3.90000)--cycle;
\foreach \j in {3.97000,4.11000,...,5.34839}{\draw[thin,black!75] (6.25850,\j)--(7.50000,\j);}
\end{scope}
\draw[edge] (7.50000,3.90000)--(6.25850,3.90000)--(6.25850,5.05548)--(7.50000,5.34839)--(7.50000,3.90000)--cycle;
\begin{scope}
\clip (7.50000,5.34839)--(10.41850,6.03695)--(7.50000,6.03695)--cycle;
\foreach \j in {6.71144,6.87144,...,10.51850}{\draw[thin,black!75] (\j,5.34839)--({\j+0.68856},6.03695);}
\end{scope}
\draw[edge] (7.50000,5.34839)--(10.41850,6.03695)--(7.50000,6.03695)--cycle;
\draw[dashed] (6.25850,5.05548)--(6.25850,6.03695);
\draw[dashed] (6.25850,6.03695)--(7.50000,6.03695);
\draw[black,line width=1.2pt] (7.50000,0.00000)--(7.50000,6.03695);
\node[above] at (7.50000,0.00000) {$p_{net}$};
\node[right,fill=white,inner sep=1pt] at (8.02000,0.97500) {$8.000$};
\node[above right] at (8.89750,3.90000) {$21.500$};
\node[left,fill=white,inner sep=1pt] at (6.25850,3.90000) {$-95.500$};
\node[below] at (10.41850,6.03695) {$+224.500$};
\node[below right] at (7.50000,3.90000) {$E$};
\node[below] at (7.50000,6.03695) {$B$};
\draw[dim] (10.90000,3.90000)--(10.90000,5.05548) node[midway,right,fill=white,inner sep=1pt] {$L_3=1.778$};
\draw[dim] (10.90000,5.05548)--(10.90000,6.03695) node[midway,right,fill=white,inner sep=1pt] {$L_4=1.510$};
\draw[->,line width=1.5pt] (10.00000,2.49391)--(7.50000,2.49391);
\node[above] at (9.40000,2.49391) {$P_1$};
\draw[dim] (10.70000,2.49391)--(10.70000,3.90000) node[midway,right,fill=white,inner sep=1pt] {$z_1$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.7.** *Biểu đồ áp lực tại chiều sâu chôn cừ lý thuyết. Bên trái: sơ đồ hình học. Bên phải: biểu đồ áp lực ròng (kPa), gồm áp lực dương phía trên đáy hố đào, đoạn sức kháng không đổi của sét và vùng đảo chiều tại chân cừ. Không bao gồm phần gia tăng chiều sâu thiết kế.*

#### Bước 5. Tính mômen lớn nhất

$$\boxed{z'=\frac{P_1}{\sigma_6}}$$

$$z'=\frac{72.375}{95.5}=\boxed{0.758\,\mathrm{m}}$$

Kiểm tra $z'=0.758<L_3=1.778$ m.

$$\boxed{z_S=H+z'}$$

$$z_S=6+0.758=\boxed{6.758\,\mathrm{m}}$$

$$\boxed{M_{max}=P_1(z'+z_1)-\frac{\sigma_6(z')^2}{2}}$$

$$\begin{aligned} M_{max}&=72.375(0.757853+2.163212)\\&\quad-\frac{95.5\times0.757853^2}{2}\end{aligned}$$

$$\boxed{M_{max}=183.987\,\mathrm{kNm/m}}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\draw[guide] (0.15000,0.00000)--(12.00000,0.00000);
\node[left,fill=white,inner sep=1pt,font=\small] at (0.05000,0.00000) {0};
\draw[guide] (0.15000,0.97500)--(12.00000,0.97500);
\node[left,fill=white,inner sep=1pt,font=\small] at (0.05000,0.97500) {1.5};
\draw[guide] (0.15000,3.90000)--(12.00000,3.90000);
\node[left,fill=white,inner sep=1pt,font=\small] at (0.05000,3.90000) {6};
\draw[guide] (0.15000,4.39260)--(12.00000,4.39260);
\node[left,fill=white,inner sep=1pt,font=\small] at (0.05000,4.39260) {6.758};
\draw[guide] (0.15000,6.03695)--(12.00000,6.03695);
\node[left,fill=white,inner sep=1pt,font=\small] at (0.05000,6.03695) {9.288};
\fill[black!10] (2.00000,0.00000)--(2.00000,0.00000)--(2.00121,0.01950)--(2.00242,0.03900)--(2.00363,0.05850)--(2.00485,0.07800)--(2.00606,0.09750)--(2.00727,0.11700)--(2.00848,0.13650)--(2.00969,0.15600)--(2.01090,0.17550)--(2.01212,0.19500)--(2.01333,0.21450)--(2.01454,0.23400)--(2.01575,0.25350)--(2.01696,0.27300)--(2.01817,0.29250)--(2.01939,0.31200)--(2.02060,0.33150)--(2.02181,0.35100)--(2.02302,0.37050)--(2.02423,0.39000)--(2.02544,0.40950)--(2.02665,0.42900)--(2.02787,0.44850)--(2.02908,0.46800)--(2.03029,0.48750)--(2.03150,0.50700)--(2.03271,0.52650)--(2.03392,0.54600)--(2.03514,0.56550)--(2.03635,0.58500)--(2.03756,0.60450)--(2.03877,0.62400)--(2.03998,0.64350)--(2.04119,0.66300)--(2.04241,0.68250)--(2.04362,0.70200)--(2.04483,0.72150)--(2.04604,0.74100)--(2.04725,0.76050)--(2.04846,0.78000)--(2.04967,0.79950)--(2.05089,0.81900)--(2.05210,0.83850)--(2.05331,0.85800)--(2.05452,0.87750)--(2.05573,0.89700)--(2.05694,0.91650)--(2.05816,0.93600)--(2.05937,0.95550)--(2.06058,0.97500)--(2.06058,0.97500)--(2.06262,1.03350)--(2.06467,1.09200)--(2.06671,1.15050)--(2.06876,1.20900)--(2.07080,1.26750)--(2.07285,1.32600)--(2.07489,1.38450)--(2.07694,1.44300)--(2.07898,1.50150)--(2.08102,1.56000)--(2.08307,1.61850)--(2.08511,1.67700)--(2.08716,1.73550)--(2.08920,1.79400)--(2.09125,1.85250)--(2.09329,1.91100)--(2.09534,1.96950)--(2.09738,2.02800)--(2.09943,2.08650)--(2.10147,2.14500)--(2.10351,2.20350)--(2.10556,2.26200)--(2.10760,2.32050)--(2.10965,2.37900)--(2.11169,2.43750)--(2.11374,2.49600)--(2.11578,2.55450)--(2.11783,2.61300)--(2.11987,2.67150)--(2.12192,2.73000)--(2.12396,2.78850)--(2.12600,2.84700)--(2.12805,2.90550)--(2.13009,2.96400)--(2.13214,3.02250)--(2.13418,3.08100)--(2.13623,3.13950)--(2.13827,3.19800)--(2.14032,3.25650)--(2.14236,3.31500)--(2.14441,3.37350)--(2.14645,3.43200)--(2.14849,3.49050)--(2.15054,3.54900)--(2.15258,3.60750)--(2.15463,3.66600)--(2.15667,3.72450)--(2.15872,3.78300)--(2.16076,3.84150)--(2.16281,3.90000)--(1.27684,3.90000)--(1.27684,3.92311)--(1.27684,3.94622)--(1.27684,3.96933)--(1.27684,3.99244)--(1.27684,4.01555)--(1.27684,4.03866)--(1.27684,4.06177)--(1.27684,4.08488)--(1.27684,4.10799)--(1.27684,4.13110)--(1.27684,4.15421)--(1.27684,4.17732)--(1.27684,4.20042)--(1.27684,4.22353)--(1.27684,4.24664)--(1.27684,4.26975)--(1.27684,4.29286)--(1.27684,4.31597)--(1.27684,4.33908)--(1.27684,4.36219)--(1.27684,4.38530)--(1.27684,4.40841)--(1.27684,4.43152)--(1.27684,4.45463)--(1.27684,4.47774)--(1.27684,4.50085)--(1.27684,4.52396)--(1.27684,4.54707)--(1.27684,4.57018)--(1.27684,4.59329)--(1.27684,4.61640)--(1.27684,4.63951)--(1.27684,4.66262)--(1.27684,4.68573)--(1.27684,4.70884)--(1.27684,4.73195)--(1.27684,4.75506)--(1.27684,4.77817)--(1.27684,4.80127)--(1.27684,4.82438)--(1.27684,4.84749)--(1.27684,4.87060)--(1.27684,4.89371)--(1.27684,4.91682)--(1.27684,4.93993)--(1.27684,4.96304)--(1.27684,4.98615)--(1.27684,5.00926)--(1.27684,5.03237)--(1.27684,5.05548)--(1.27684,5.05548)--(1.32530,5.07511)--(1.37376,5.09474)--(1.42223,5.11437)--(1.47069,5.13400)--(1.51915,5.15363)--(1.56762,5.17326)--(1.61608,5.19289)--(1.66454,5.21252)--(1.71301,5.23214)--(1.76147,5.25177)--(1.80993,5.27140)--(1.85840,5.29103)--(1.90686,5.31066)--(1.95532,5.33029)--(2.00379,5.34992)--(2.05225,5.36955)--(2.10071,5.38918)--(2.14918,5.40881)--(2.19764,5.42844)--(2.24610,5.44807)--(2.29457,5.46770)--(2.34303,5.48733)--(2.39149,5.50696)--(2.43996,5.52658)--(2.48842,5.54621)--(2.53688,5.56584)--(2.58535,5.58547)--(2.63381,5.60510)--(2.68227,5.62473)--(2.73073,5.64436)--(2.77920,5.66399)--(2.82766,5.68362)--(2.87612,5.70325)--(2.92459,5.72288)--(2.97305,5.74251)--(3.02151,5.76214)--(3.06998,5.78177)--(3.11844,5.80140)--(3.16690,5.82102)--(3.21537,5.84065)--(3.26383,5.86028)--(3.31229,5.87991)--(3.36076,5.89954)--(3.40922,5.91917)--(3.45768,5.93880)--(3.50615,5.95843)--(3.55461,5.97806)--(3.60307,5.99769)--(3.65154,6.01732)--(3.70000,6.03695)--(2.00000,6.03695)--cycle;
\draw[edge] (2.00000,0.00000)--(2.00121,0.01950)--(2.00242,0.03900)--(2.00363,0.05850)--(2.00485,0.07800)--(2.00606,0.09750)--(2.00727,0.11700)--(2.00848,0.13650)--(2.00969,0.15600)--(2.01090,0.17550)--(2.01212,0.19500)--(2.01333,0.21450)--(2.01454,0.23400)--(2.01575,0.25350)--(2.01696,0.27300)--(2.01817,0.29250)--(2.01939,0.31200)--(2.02060,0.33150)--(2.02181,0.35100)--(2.02302,0.37050)--(2.02423,0.39000)--(2.02544,0.40950)--(2.02665,0.42900)--(2.02787,0.44850)--(2.02908,0.46800)--(2.03029,0.48750)--(2.03150,0.50700)--(2.03271,0.52650)--(2.03392,0.54600)--(2.03514,0.56550)--(2.03635,0.58500)--(2.03756,0.60450)--(2.03877,0.62400)--(2.03998,0.64350)--(2.04119,0.66300)--(2.04241,0.68250)--(2.04362,0.70200)--(2.04483,0.72150)--(2.04604,0.74100)--(2.04725,0.76050)--(2.04846,0.78000)--(2.04967,0.79950)--(2.05089,0.81900)--(2.05210,0.83850)--(2.05331,0.85800)--(2.05452,0.87750)--(2.05573,0.89700)--(2.05694,0.91650)--(2.05816,0.93600)--(2.05937,0.95550)--(2.06058,0.97500)--(2.06058,0.97500)--(2.06262,1.03350)--(2.06467,1.09200)--(2.06671,1.15050)--(2.06876,1.20900)--(2.07080,1.26750)--(2.07285,1.32600)--(2.07489,1.38450)--(2.07694,1.44300)--(2.07898,1.50150)--(2.08102,1.56000)--(2.08307,1.61850)--(2.08511,1.67700)--(2.08716,1.73550)--(2.08920,1.79400)--(2.09125,1.85250)--(2.09329,1.91100)--(2.09534,1.96950)--(2.09738,2.02800)--(2.09943,2.08650)--(2.10147,2.14500)--(2.10351,2.20350)--(2.10556,2.26200)--(2.10760,2.32050)--(2.10965,2.37900)--(2.11169,2.43750)--(2.11374,2.49600)--(2.11578,2.55450)--(2.11783,2.61300)--(2.11987,2.67150)--(2.12192,2.73000)--(2.12396,2.78850)--(2.12600,2.84700)--(2.12805,2.90550)--(2.13009,2.96400)--(2.13214,3.02250)--(2.13418,3.08100)--(2.13623,3.13950)--(2.13827,3.19800)--(2.14032,3.25650)--(2.14236,3.31500)--(2.14441,3.37350)--(2.14645,3.43200)--(2.14849,3.49050)--(2.15054,3.54900)--(2.15258,3.60750)--(2.15463,3.66600)--(2.15667,3.72450)--(2.15872,3.78300)--(2.16076,3.84150)--(2.16281,3.90000)--(1.27684,3.90000)--(1.27684,3.92311)--(1.27684,3.94622)--(1.27684,3.96933)--(1.27684,3.99244)--(1.27684,4.01555)--(1.27684,4.03866)--(1.27684,4.06177)--(1.27684,4.08488)--(1.27684,4.10799)--(1.27684,4.13110)--(1.27684,4.15421)--(1.27684,4.17732)--(1.27684,4.20042)--(1.27684,4.22353)--(1.27684,4.24664)--(1.27684,4.26975)--(1.27684,4.29286)--(1.27684,4.31597)--(1.27684,4.33908)--(1.27684,4.36219)--(1.27684,4.38530)--(1.27684,4.40841)--(1.27684,4.43152)--(1.27684,4.45463)--(1.27684,4.47774)--(1.27684,4.50085)--(1.27684,4.52396)--(1.27684,4.54707)--(1.27684,4.57018)--(1.27684,4.59329)--(1.27684,4.61640)--(1.27684,4.63951)--(1.27684,4.66262)--(1.27684,4.68573)--(1.27684,4.70884)--(1.27684,4.73195)--(1.27684,4.75506)--(1.27684,4.77817)--(1.27684,4.80127)--(1.27684,4.82438)--(1.27684,4.84749)--(1.27684,4.87060)--(1.27684,4.89371)--(1.27684,4.91682)--(1.27684,4.93993)--(1.27684,4.96304)--(1.27684,4.98615)--(1.27684,5.00926)--(1.27684,5.03237)--(1.27684,5.05548)--(1.27684,5.05548)--(1.32530,5.07511)--(1.37376,5.09474)--(1.42223,5.11437)--(1.47069,5.13400)--(1.51915,5.15363)--(1.56762,5.17326)--(1.61608,5.19289)--(1.66454,5.21252)--(1.71301,5.23214)--(1.76147,5.25177)--(1.80993,5.27140)--(1.85840,5.29103)--(1.90686,5.31066)--(1.95532,5.33029)--(2.00379,5.34992)--(2.05225,5.36955)--(2.10071,5.38918)--(2.14918,5.40881)--(2.19764,5.42844)--(2.24610,5.44807)--(2.29457,5.46770)--(2.34303,5.48733)--(2.39149,5.50696)--(2.43996,5.52658)--(2.48842,5.54621)--(2.53688,5.56584)--(2.58535,5.58547)--(2.63381,5.60510)--(2.68227,5.62473)--(2.73073,5.64436)--(2.77920,5.66399)--(2.82766,5.68362)--(2.87612,5.70325)--(2.92459,5.72288)--(2.97305,5.74251)--(3.02151,5.76214)--(3.06998,5.78177)--(3.11844,5.80140)--(3.16690,5.82102)--(3.21537,5.84065)--(3.26383,5.86028)--(3.31229,5.87991)--(3.36076,5.89954)--(3.40922,5.91917)--(3.45768,5.93880)--(3.50615,5.95843)--(3.55461,5.97806)--(3.60307,5.99769)--(3.65154,6.01732)--(3.70000,6.03695);
\draw[black,line width=1.1pt] (2.00000,0.00000)--(2.00000,6.03695);
\node[above] at (2.00000,-0.22000) {$p\ (\mathrm{kPa})$};
\node[below] at (2.00000,6.15695) {$224.500$};
\fill[black!10] (6.10000,0.00000)--(6.10000,0.00000)--(6.10003,0.01950)--(6.10012,0.03900)--(6.10027,0.05850)--(6.10048,0.07800)--(6.10076,0.09750)--(6.10109,0.11700)--(6.10148,0.13650)--(6.10194,0.15600)--(6.10245,0.17550)--(6.10303,0.19500)--(6.10366,0.21450)--(6.10436,0.23400)--(6.10512,0.25350)--(6.10593,0.27300)--(6.10681,0.29250)--(6.10775,0.31200)--(6.10875,0.33150)--(6.10981,0.35100)--(6.11093,0.37050)--(6.11211,0.39000)--(6.11335,0.40950)--(6.11465,0.42900)--(6.11602,0.44850)--(6.11744,0.46800)--(6.11892,0.48750)--(6.12047,0.50700)--(6.12207,0.52650)--(6.12374,0.54600)--(6.12546,0.56550)--(6.12725,0.58500)--(6.12909,0.60450)--(6.13100,0.62400)--(6.13297,0.64350)--(6.13500,0.66300)--(6.13709,0.68250)--(6.13924,0.70200)--(6.14145,0.72150)--(6.14372,0.74100)--(6.14605,0.76050)--(6.14844,0.78000)--(6.15089,0.79950)--(6.15341,0.81900)--(6.15598,0.83850)--(6.15861,0.85800)--(6.16131,0.87750)--(6.16406,0.89700)--(6.16688,0.91650)--(6.16975,0.93600)--(6.17269,0.95550)--(6.17569,0.97500)--(6.17569,0.97500)--(6.18492,1.03350)--(6.19447,1.09200)--(6.20432,1.15050)--(6.21447,1.20900)--(6.22493,1.26750)--(6.23570,1.32600)--(6.24678,1.38450)--(6.25816,1.44300)--(6.26985,1.50150)--(6.28184,1.56000)--(6.29414,1.61850)--(6.30675,1.67700)--(6.31966,1.73550)--(6.33289,1.79400)--(6.34641,1.85250)--(6.36025,1.91100)--(6.37439,1.96950)--(6.38883,2.02800)--(6.40359,2.08650)--(6.41865,2.14500)--(6.43402,2.20350)--(6.44969,2.26200)--(6.46567,2.32050)--(6.48195,2.37900)--(6.49855,2.43750)--(6.51545,2.49600)--(6.53265,2.55450)--(6.55016,2.61300)--(6.56798,2.67150)--(6.58611,2.73000)--(6.60454,2.78850)--(6.62328,2.84700)--(6.64232,2.90550)--(6.66168,2.96400)--(6.68133,3.02250)--(6.70130,3.08100)--(6.72157,3.13950)--(6.74215,3.19800)--(6.76303,3.25650)--(6.78422,3.31500)--(6.80572,3.37350)--(6.82752,3.43200)--(6.84964,3.49050)--(6.87205,3.54900)--(6.89478,3.60750)--(6.91781,3.66600)--(6.94114,3.72450)--(6.96479,3.78300)--(6.98874,3.84150)--(7.01299,3.90000)--(7.01299,3.90000)--(6.97016,3.92311)--(6.92733,3.94622)--(6.88450,3.96933)--(6.84167,3.99244)--(6.79884,4.01555)--(6.75600,4.03866)--(6.71317,4.06177)--(6.67034,4.08488)--(6.62751,4.10799)--(6.58468,4.13110)--(6.54185,4.15421)--(6.49902,4.17732)--(6.45619,4.20042)--(6.41335,4.22353)--(6.37052,4.24664)--(6.32769,4.26975)--(6.28486,4.29286)--(6.24203,4.31597)--(6.19920,4.33908)--(6.15637,4.36219)--(6.11354,4.38530)--(6.07070,4.40841)--(6.02787,4.43152)--(5.98504,4.45463)--(5.94221,4.47774)--(5.89938,4.50085)--(5.85655,4.52396)--(5.81372,4.54707)--(5.77089,4.57018)--(5.72805,4.59329)--(5.68522,4.61640)--(5.64239,4.63951)--(5.59956,4.66262)--(5.55673,4.68573)--(5.51390,4.70884)--(5.47107,4.73195)--(5.42824,4.75506)--(5.38540,4.77817)--(5.34257,4.80127)--(5.29974,4.82438)--(5.25691,4.84749)--(5.21408,4.87060)--(5.17125,4.89371)--(5.12842,4.91682)--(5.08558,4.93993)--(5.04275,4.96304)--(4.99992,4.98615)--(4.95709,5.00926)--(4.91426,5.03237)--(4.87143,5.05548)--(4.87143,5.05548)--(4.83627,5.07511)--(4.80354,5.09474)--(4.77326,5.11437)--(4.74541,5.13400)--(4.72000,5.15363)--(4.69703,5.17326)--(4.67650,5.19289)--(4.65840,5.21252)--(4.64274,5.23214)--(4.62952,5.25177)--(4.61874,5.27140)--(4.61040,5.29103)--(4.60450,5.31066)--(4.60103,5.33029)--(4.60000,5.34992)--(4.60141,5.36955)--(4.60526,5.38918)--(4.61154,5.40881)--(4.62027,5.42844)--(4.63143,5.44807)--(4.64503,5.46770)--(4.66107,5.48733)--(4.67954,5.50696)--(4.70046,5.52658)--(4.72381,5.54621)--(4.74960,5.56584)--(4.77783,5.58547)--(4.80850,5.60510)--(4.84160,5.62473)--(4.87714,5.64436)--(4.91512,5.66399)--(4.95554,5.68362)--(4.99840,5.70325)--(5.04370,5.72288)--(5.09143,5.74251)--(5.14160,5.76214)--(5.19421,5.78177)--(5.24926,5.80140)--(5.30674,5.82102)--(5.36667,5.84065)--(5.42903,5.86028)--(5.49383,5.87991)--(5.56107,5.89954)--(5.63074,5.91917)--(5.70286,5.93880)--(5.77741,5.95843)--(5.85440,5.97806)--(5.93383,5.99769)--(6.01570,6.01732)--(6.10000,6.03695)--(6.10000,6.03695)--cycle;
\draw[edge] (6.10000,0.00000)--(6.10003,0.01950)--(6.10012,0.03900)--(6.10027,0.05850)--(6.10048,0.07800)--(6.10076,0.09750)--(6.10109,0.11700)--(6.10148,0.13650)--(6.10194,0.15600)--(6.10245,0.17550)--(6.10303,0.19500)--(6.10366,0.21450)--(6.10436,0.23400)--(6.10512,0.25350)--(6.10593,0.27300)--(6.10681,0.29250)--(6.10775,0.31200)--(6.10875,0.33150)--(6.10981,0.35100)--(6.11093,0.37050)--(6.11211,0.39000)--(6.11335,0.40950)--(6.11465,0.42900)--(6.11602,0.44850)--(6.11744,0.46800)--(6.11892,0.48750)--(6.12047,0.50700)--(6.12207,0.52650)--(6.12374,0.54600)--(6.12546,0.56550)--(6.12725,0.58500)--(6.12909,0.60450)--(6.13100,0.62400)--(6.13297,0.64350)--(6.13500,0.66300)--(6.13709,0.68250)--(6.13924,0.70200)--(6.14145,0.72150)--(6.14372,0.74100)--(6.14605,0.76050)--(6.14844,0.78000)--(6.15089,0.79950)--(6.15341,0.81900)--(6.15598,0.83850)--(6.15861,0.85800)--(6.16131,0.87750)--(6.16406,0.89700)--(6.16688,0.91650)--(6.16975,0.93600)--(6.17269,0.95550)--(6.17569,0.97500)--(6.17569,0.97500)--(6.18492,1.03350)--(6.19447,1.09200)--(6.20432,1.15050)--(6.21447,1.20900)--(6.22493,1.26750)--(6.23570,1.32600)--(6.24678,1.38450)--(6.25816,1.44300)--(6.26985,1.50150)--(6.28184,1.56000)--(6.29414,1.61850)--(6.30675,1.67700)--(6.31966,1.73550)--(6.33289,1.79400)--(6.34641,1.85250)--(6.36025,1.91100)--(6.37439,1.96950)--(6.38883,2.02800)--(6.40359,2.08650)--(6.41865,2.14500)--(6.43402,2.20350)--(6.44969,2.26200)--(6.46567,2.32050)--(6.48195,2.37900)--(6.49855,2.43750)--(6.51545,2.49600)--(6.53265,2.55450)--(6.55016,2.61300)--(6.56798,2.67150)--(6.58611,2.73000)--(6.60454,2.78850)--(6.62328,2.84700)--(6.64232,2.90550)--(6.66168,2.96400)--(6.68133,3.02250)--(6.70130,3.08100)--(6.72157,3.13950)--(6.74215,3.19800)--(6.76303,3.25650)--(6.78422,3.31500)--(6.80572,3.37350)--(6.82752,3.43200)--(6.84964,3.49050)--(6.87205,3.54900)--(6.89478,3.60750)--(6.91781,3.66600)--(6.94114,3.72450)--(6.96479,3.78300)--(6.98874,3.84150)--(7.01299,3.90000)--(7.01299,3.90000)--(6.97016,3.92311)--(6.92733,3.94622)--(6.88450,3.96933)--(6.84167,3.99244)--(6.79884,4.01555)--(6.75600,4.03866)--(6.71317,4.06177)--(6.67034,4.08488)--(6.62751,4.10799)--(6.58468,4.13110)--(6.54185,4.15421)--(6.49902,4.17732)--(6.45619,4.20042)--(6.41335,4.22353)--(6.37052,4.24664)--(6.32769,4.26975)--(6.28486,4.29286)--(6.24203,4.31597)--(6.19920,4.33908)--(6.15637,4.36219)--(6.11354,4.38530)--(6.07070,4.40841)--(6.02787,4.43152)--(5.98504,4.45463)--(5.94221,4.47774)--(5.89938,4.50085)--(5.85655,4.52396)--(5.81372,4.54707)--(5.77089,4.57018)--(5.72805,4.59329)--(5.68522,4.61640)--(5.64239,4.63951)--(5.59956,4.66262)--(5.55673,4.68573)--(5.51390,4.70884)--(5.47107,4.73195)--(5.42824,4.75506)--(5.38540,4.77817)--(5.34257,4.80127)--(5.29974,4.82438)--(5.25691,4.84749)--(5.21408,4.87060)--(5.17125,4.89371)--(5.12842,4.91682)--(5.08558,4.93993)--(5.04275,4.96304)--(4.99992,4.98615)--(4.95709,5.00926)--(4.91426,5.03237)--(4.87143,5.05548)--(4.87143,5.05548)--(4.83627,5.07511)--(4.80354,5.09474)--(4.77326,5.11437)--(4.74541,5.13400)--(4.72000,5.15363)--(4.69703,5.17326)--(4.67650,5.19289)--(4.65840,5.21252)--(4.64274,5.23214)--(4.62952,5.25177)--(4.61874,5.27140)--(4.61040,5.29103)--(4.60450,5.31066)--(4.60103,5.33029)--(4.60000,5.34992)--(4.60141,5.36955)--(4.60526,5.38918)--(4.61154,5.40881)--(4.62027,5.42844)--(4.63143,5.44807)--(4.64503,5.46770)--(4.66107,5.48733)--(4.67954,5.50696)--(4.70046,5.52658)--(4.72381,5.54621)--(4.74960,5.56584)--(4.77783,5.58547)--(4.80850,5.60510)--(4.84160,5.62473)--(4.87714,5.64436)--(4.91512,5.66399)--(4.95554,5.68362)--(4.99840,5.70325)--(5.04370,5.72288)--(5.09143,5.74251)--(5.14160,5.76214)--(5.19421,5.78177)--(5.24926,5.80140)--(5.30674,5.82102)--(5.36667,5.84065)--(5.42903,5.86028)--(5.49383,5.87991)--(5.56107,5.89954)--(5.63074,5.91917)--(5.70286,5.93880)--(5.77741,5.95843)--(5.85440,5.97806)--(5.93383,5.99769)--(6.01570,6.01732)--(6.10000,6.03695);
\draw[black,line width=1.1pt] (6.10000,0.00000)--(6.10000,6.03695);
\node[above] at (6.10000,-0.22000) {$Q\ (\mathrm{kN/m})$};
\node[below] at (6.10000,6.15695) {$0$};
\fill[black!10] (9.70000,0.00000)--(9.70000,0.00000)--(9.70000,0.01950)--(9.70000,0.03900)--(9.70001,0.05850)--(9.70002,0.07800)--(9.70003,0.09750)--(9.70005,0.11700)--(9.70009,0.13650)--(9.70013,0.15600)--(9.70018,0.17550)--(9.70025,0.19500)--(9.70033,0.21450)--(9.70043,0.23400)--(9.70054,0.25350)--(9.70068,0.27300)--(9.70084,0.29250)--(9.70102,0.31200)--(9.70122,0.33150)--(9.70145,0.35100)--(9.70170,0.37050)--(9.70198,0.39000)--(9.70230,0.40950)--(9.70264,0.42900)--(9.70302,0.44850)--(9.70343,0.46800)--(9.70387,0.48750)--(9.70436,0.50700)--(9.70488,0.52650)--(9.70544,0.54600)--(9.70604,0.56550)--(9.70669,0.58500)--(9.70738,0.60450)--(9.70812,0.62400)--(9.70891,0.64350)--(9.70974,0.66300)--(9.71063,0.68250)--(9.71156,0.70200)--(9.71255,0.72150)--(9.71360,0.74100)--(9.71470,0.76050)--(9.71586,0.78000)--(9.71708,0.79950)--(9.71836,0.81900)--(9.71971,0.83850)--(9.72111,0.85800)--(9.72259,0.87750)--(9.72412,0.89700)--(9.72573,0.91650)--(9.72741,0.93600)--(9.72916,0.95550)--(9.73098,0.97500)--(9.73098,0.97500)--(9.73690,1.03350)--(9.74350,1.09200)--(9.75082,1.15050)--(9.75888,1.20900)--(9.76770,1.26750)--(9.77730,1.32600)--(9.78770,1.38450)--(9.79894,1.44300)--(9.81102,1.50150)--(9.82397,1.56000)--(9.83782,1.61850)--(9.85259,1.67700)--(9.86830,1.73550)--(9.88497,1.79400)--(9.90262,1.85250)--(9.92128,1.91100)--(9.94098,1.96950)--(9.96172,2.02800)--(9.98355,2.08650)--(10.00647,2.14500)--(10.03051,2.20350)--(10.05570,2.26200)--(10.08205,2.32050)--(10.10959,2.37900)--(10.13834,2.43750)--(10.16832,2.49600)--(10.19957,2.55450)--(10.23209,2.61300)--(10.26591,2.67150)--(10.30105,2.73000)--(10.33755,2.78850)--(10.37541,2.84700)--(10.41467,2.90550)--(10.45533,2.96400)--(10.49744,3.02250)--(10.54101,3.08100)--(10.58605,3.13950)--(10.63261,3.19800)--(10.68069,3.25650)--(10.73032,3.31500)--(10.78152,3.37350)--(10.83432,3.43200)--(10.88874,3.49050)--(10.94479,3.54900)--(11.00251,3.60750)--(11.06192,3.66600)--(11.12303,3.72450)--(11.18587,3.78300)--(11.25047,3.84150)--(11.31684,3.90000)--(11.31684,3.90000)--(11.34279,3.92311)--(11.36750,3.94622)--(11.39095,3.96933)--(11.41316,3.99244)--(11.43413,4.01555)--(11.45384,4.03866)--(11.47231,4.06177)--(11.48954,4.08488)--(11.50551,4.10799)--(11.52024,4.13110)--(11.53373,4.15421)--(11.54597,4.17732)--(11.55696,4.20042)--(11.56670,4.22353)--(11.57520,4.24664)--(11.58245,4.26975)--(11.58845,4.29286)--(11.59321,4.31597)--(11.59672,4.33908)--(11.59898,4.36219)--(11.60000,4.38530)--(11.59977,4.40841)--(11.59829,4.43152)--(11.59557,4.45463)--(11.59160,4.47774)--(11.58639,4.50085)--(11.57992,4.52396)--(11.57221,4.54707)--(11.56326,4.57018)--(11.55306,4.59329)--(11.54161,4.61640)--(11.52891,4.63951)--(11.51497,4.66262)--(11.49978,4.68573)--(11.48334,4.70884)--(11.46566,4.73195)--(11.44673,4.75506)--(11.42656,4.77817)--(11.40514,4.80127)--(11.38247,4.82438)--(11.35855,4.84749)--(11.33339,4.87060)--(11.30698,4.89371)--(11.27932,4.91682)--(11.25042,4.93993)--(11.22027,4.96304)--(11.18888,4.98615)--(11.15624,5.00926)--(11.12235,5.03237)--(11.08721,5.05548)--(11.08721,5.05548)--(11.05640,5.07511)--(11.02475,5.09474)--(10.99232,5.11437)--(10.95917,5.13400)--(10.92536,5.15363)--(10.89095,5.17326)--(10.85601,5.19289)--(10.82059,5.21252)--(10.78475,5.23214)--(10.74855,5.25177)--(10.71206,5.27140)--(10.67533,5.29103)--(10.63843,5.31066)--(10.60141,5.33029)--(10.56433,5.34992)--(10.52726,5.36955)--(10.49025,5.38918)--(10.45337,5.40881)--(10.41667,5.42844)--(10.38022,5.44807)--(10.34408,5.46770)--(10.30830,5.48733)--(10.27295,5.50696)--(10.23809,5.52658)--(10.20377,5.54621)--(10.17006,5.56584)--(10.13702,5.58547)--(10.10471,5.60510)--(10.07318,5.62473)--(10.04251,5.64436)--(10.01274,5.66399)--(9.98394,5.68362)--(9.95617,5.70325)--(9.92949,5.72288)--(9.90396,5.74251)--(9.87964,5.76214)--(9.85659,5.78177)--(9.83488,5.80140)--(9.81455,5.82102)--(9.79567,5.84065)--(9.77831,5.86028)--(9.76252,5.87991)--(9.74836,5.89954)--(9.73589,5.91917)--(9.72517,5.93880)--(9.71627,5.95843)--(9.70924,5.97806)--(9.70415,5.99769)--(9.70105,6.01732)--(9.70000,6.03695)--(9.70000,6.03695)--cycle;
\draw[edge] (9.70000,0.00000)--(9.70000,0.01950)--(9.70000,0.03900)--(9.70001,0.05850)--(9.70002,0.07800)--(9.70003,0.09750)--(9.70005,0.11700)--(9.70009,0.13650)--(9.70013,0.15600)--(9.70018,0.17550)--(9.70025,0.19500)--(9.70033,0.21450)--(9.70043,0.23400)--(9.70054,0.25350)--(9.70068,0.27300)--(9.70084,0.29250)--(9.70102,0.31200)--(9.70122,0.33150)--(9.70145,0.35100)--(9.70170,0.37050)--(9.70198,0.39000)--(9.70230,0.40950)--(9.70264,0.42900)--(9.70302,0.44850)--(9.70343,0.46800)--(9.70387,0.48750)--(9.70436,0.50700)--(9.70488,0.52650)--(9.70544,0.54600)--(9.70604,0.56550)--(9.70669,0.58500)--(9.70738,0.60450)--(9.70812,0.62400)--(9.70891,0.64350)--(9.70974,0.66300)--(9.71063,0.68250)--(9.71156,0.70200)--(9.71255,0.72150)--(9.71360,0.74100)--(9.71470,0.76050)--(9.71586,0.78000)--(9.71708,0.79950)--(9.71836,0.81900)--(9.71971,0.83850)--(9.72111,0.85800)--(9.72259,0.87750)--(9.72412,0.89700)--(9.72573,0.91650)--(9.72741,0.93600)--(9.72916,0.95550)--(9.73098,0.97500)--(9.73098,0.97500)--(9.73690,1.03350)--(9.74350,1.09200)--(9.75082,1.15050)--(9.75888,1.20900)--(9.76770,1.26750)--(9.77730,1.32600)--(9.78770,1.38450)--(9.79894,1.44300)--(9.81102,1.50150)--(9.82397,1.56000)--(9.83782,1.61850)--(9.85259,1.67700)--(9.86830,1.73550)--(9.88497,1.79400)--(9.90262,1.85250)--(9.92128,1.91100)--(9.94098,1.96950)--(9.96172,2.02800)--(9.98355,2.08650)--(10.00647,2.14500)--(10.03051,2.20350)--(10.05570,2.26200)--(10.08205,2.32050)--(10.10959,2.37900)--(10.13834,2.43750)--(10.16832,2.49600)--(10.19957,2.55450)--(10.23209,2.61300)--(10.26591,2.67150)--(10.30105,2.73000)--(10.33755,2.78850)--(10.37541,2.84700)--(10.41467,2.90550)--(10.45533,2.96400)--(10.49744,3.02250)--(10.54101,3.08100)--(10.58605,3.13950)--(10.63261,3.19800)--(10.68069,3.25650)--(10.73032,3.31500)--(10.78152,3.37350)--(10.83432,3.43200)--(10.88874,3.49050)--(10.94479,3.54900)--(11.00251,3.60750)--(11.06192,3.66600)--(11.12303,3.72450)--(11.18587,3.78300)--(11.25047,3.84150)--(11.31684,3.90000)--(11.31684,3.90000)--(11.34279,3.92311)--(11.36750,3.94622)--(11.39095,3.96933)--(11.41316,3.99244)--(11.43413,4.01555)--(11.45384,4.03866)--(11.47231,4.06177)--(11.48954,4.08488)--(11.50551,4.10799)--(11.52024,4.13110)--(11.53373,4.15421)--(11.54597,4.17732)--(11.55696,4.20042)--(11.56670,4.22353)--(11.57520,4.24664)--(11.58245,4.26975)--(11.58845,4.29286)--(11.59321,4.31597)--(11.59672,4.33908)--(11.59898,4.36219)--(11.60000,4.38530)--(11.59977,4.40841)--(11.59829,4.43152)--(11.59557,4.45463)--(11.59160,4.47774)--(11.58639,4.50085)--(11.57992,4.52396)--(11.57221,4.54707)--(11.56326,4.57018)--(11.55306,4.59329)--(11.54161,4.61640)--(11.52891,4.63951)--(11.51497,4.66262)--(11.49978,4.68573)--(11.48334,4.70884)--(11.46566,4.73195)--(11.44673,4.75506)--(11.42656,4.77817)--(11.40514,4.80127)--(11.38247,4.82438)--(11.35855,4.84749)--(11.33339,4.87060)--(11.30698,4.89371)--(11.27932,4.91682)--(11.25042,4.93993)--(11.22027,4.96304)--(11.18888,4.98615)--(11.15624,5.00926)--(11.12235,5.03237)--(11.08721,5.05548)--(11.08721,5.05548)--(11.05640,5.07511)--(11.02475,5.09474)--(10.99232,5.11437)--(10.95917,5.13400)--(10.92536,5.15363)--(10.89095,5.17326)--(10.85601,5.19289)--(10.82059,5.21252)--(10.78475,5.23214)--(10.74855,5.25177)--(10.71206,5.27140)--(10.67533,5.29103)--(10.63843,5.31066)--(10.60141,5.33029)--(10.56433,5.34992)--(10.52726,5.36955)--(10.49025,5.38918)--(10.45337,5.40881)--(10.41667,5.42844)--(10.38022,5.44807)--(10.34408,5.46770)--(10.30830,5.48733)--(10.27295,5.50696)--(10.23809,5.52658)--(10.20377,5.54621)--(10.17006,5.56584)--(10.13702,5.58547)--(10.10471,5.60510)--(10.07318,5.62473)--(10.04251,5.64436)--(10.01274,5.66399)--(9.98394,5.68362)--(9.95617,5.70325)--(9.92949,5.72288)--(9.90396,5.74251)--(9.87964,5.76214)--(9.85659,5.78177)--(9.83488,5.80140)--(9.81455,5.82102)--(9.79567,5.84065)--(9.77831,5.86028)--(9.76252,5.87991)--(9.74836,5.89954)--(9.73589,5.91917)--(9.72517,5.93880)--(9.71627,5.95843)--(9.70924,5.97806)--(9.70415,5.99769)--(9.70105,6.01732)--(9.70000,6.03695);
\draw[black,line width=1.1pt] (9.70000,0.00000)--(9.70000,6.03695);
\node[above] at (9.70000,-0.22000) {$M\ (\mathrm{kNm/m})$};
\node[below] at (9.70000,6.15695) {$0$};
\node[left,fill=white,inner sep=1pt,font=\small] at (1.27684,3.90000) {$-95.500$};
\node[right,fill=white,inner sep=1pt,font=\small] at (7.01299,3.90000) {$72.375$};
\node[right,fill=white,inner sep=1pt,font=\small] at (6.10000,4.39260) {$Q=0$};
\node[right,fill=white,inner sep=1pt,font=\small] at (11.60006,4.39260) {$183.987$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.8.** *Biểu đồ áp lực và nội lực của tường cừ. Từ trái sang phải: áp lực ròng $p$ (kPa); lực cắt $Q$ (kN/m); mômen uốn $M$ (kNm/m). Các biểu đồ dùng chung trục chiều sâu (m); vị trí $Q=0$ xác định mômen cực đại, $Q=M=0$ tại mũi cừ lý thuyết.*

#### Bước 6. Thiết kế tiết diện BTCT

$$\boxed{h_0=0.9h}$$

$$h_0=0.9\times600=\boxed{540\,\mathrm{mm}}$$

**Tính gần đúng:**

$$\boxed{A_s\approx\frac{|M_{max}|}{0.9R_s h_0}}$$

$$A_s\approx\frac{183.987\times10^6}{0.9\times270\times540}=\boxed{1402.13\,\mathrm{mm^2/m}}$$

**Tính theo tiết diện chịu uốn đơn:**

$$\boxed{A_0=\frac{|M_{max}|}{R_b b h_0^2}}$$

$$A_0=\frac{183.987\times10^6}{12\times1000\times540^2}=\boxed{0.052580}$$

$$\boxed{\alpha=1-\sqrt{1-2A_0}}$$

$$\alpha=1-\sqrt{1-2\times0.052580}=\boxed{0.054040}$$

$$\boxed{A_s=\frac{\alpha R_b b h_0}{R_s}}$$

$$A_s=\frac{0.054040\times12\times1000\times540}{270}=\boxed{1296.96\,\mathrm{mm^2/m}}$$

**Bố trí cốt thép** (chọn $\phi16$, lấy số thanh đáp ứng cả hai cách tính):

$$\boxed{A_\phi=\frac{\pi\phi^2}{4}}$$

$$A_\phi=\frac{\pi\times16^2}{4}=201.062\,\mathrm{mm^2}$$

$$\boxed{A_{s,bt}=n A_\phi}$$

$$A_{s,bt}=8\times201.062=\boxed{1608.50\,\mathrm{mm^2/m}}$$

Chọn **8 thanh $\phi16$/m**. Diện tích bố trí lớn hơn diện tích yêu cầu. Kiểm tra cấu tạo, lớp bảo vệ, cốt thép tối thiểu và chịu cắt nếu đề yêu cầu.

**Nếu đề yêu cầu cừ thép thay cho BTCT (★ giả sử $[\sigma]=210$ MPa):**

$$\boxed{W_{yc}=\frac{1000|M_{max}|}{[\sigma]}}$$

$$W_{yc}=\frac{1000\times183.987}{210}=\boxed{876.13\,\mathrm{cm^3/m}}$$

Tra catalogue chọn $W\ge W_{yc}$; không giả định một mã cừ khi chưa có bảng tra.






## II. Trường hợp 2.2 – Có phụ tải phân bố đều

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
\fill[black!8] (0,0)--(2.6,0)--(2.6,3.9000000000000004)--(0,3.9000000000000004)--cycle;
\fill[black!16] (-1.8,3.9000000000000004) rectangle (2.6,7.24531712711545);
\draw[edge] (-1.80000,3.90000)--(2.60000,3.90000);
\draw[edge] (0.00000,0.00000)--(2.60000,0.00000);
\draw[black,line width=2.5pt] (0.00000,0.00000)--(0.00000,6.94532);
\draw[black,dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,0.97500)--(2.60000,0.97500);
\node[above] at (-0.85000,0.97500) {MNN};
\node[above] at (-0.85000,3.90000) {DDM};
\node[] at (1.30000,0.42000) {$\gamma,\varphi$};
\node[] at (1.30000,1.65000) {$\gamma_{sat},\varphi$};
\node[] at (1.30000,2.18000) {$c=0$};
\node[] at (1.30000,4.33000) {$c,\ \varphi_u=0$};
\node[] at (1.30000,4.76000) {$\gamma_{sat,s}$};
\draw[dim] (-2.10000,0.00000)--(-2.10000,3.90000) node[midway,left,fill=white,inner sep=1pt] {$H$};
\draw[dim] (-2.10000,3.90000)--(-2.10000,6.94532) node[midway,left,fill=white,inner sep=1pt] {$D$};
\draw[dim] (2.85000,0.00000)--(2.85000,0.97500) node[midway,right,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (2.85000,0.97500)--(2.85000,3.90000) node[midway,right,fill=white,inner sep=1pt] {$L_2$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,6.94532) {$B$};
\draw[edge] (0.15000,-0.55000)--(2.50000,-0.55000);
\foreach \j in {.2,.55,...,2.3}{\draw[->] (\j,-.55)--(\j,-.03);}
\node[above] at (1.30000,-0.55000) {$q$};
\draw[guide] (3.40000,0.00000)--(11.20000,0.00000);
\draw[guide] (3.40000,0.97500)--(11.20000,0.97500);
\draw[guide] (3.40000,3.90000)--(11.20000,3.90000);
\draw[guide] (3.40000,5.82904)--(11.20000,5.82904);
\draw[guide] (3.40000,6.94532)--(11.20000,6.94532);
\begin{scope}
\clip (7.50000,0.00000)--(7.82500,0.00000)--(8.34500,0.97500)--(9.22250,3.90000)--(7.50000,3.90000)--cycle;
\foreach \j in {3.50000,3.66000,...,9.32250}{\draw[thin,black!75] (\j,0.00000)--({\j+3.90000},3.90000);}
\end{scope}
\draw[edge] (7.50000,0.00000)--(7.82500,0.00000)--(8.34500,0.97500)--(9.22250,3.90000)--(7.50000,3.90000)--cycle;
\begin{scope}
\clip (7.50000,3.90000)--(6.45350,3.90000)--(6.45350,5.82904)--(7.50000,6.10985)--(7.50000,3.90000)--cycle;
\foreach \j in {3.97000,4.11000,...,6.10985}{\draw[thin,black!75] (6.45350,\j)--(7.50000,\j);}
\end{scope}
\draw[edge] (7.50000,3.90000)--(6.45350,3.90000)--(6.45350,5.82904)--(7.50000,6.10985)--(7.50000,3.90000)--cycle;
\begin{scope}
\clip (7.50000,6.10985)--(10.61350,6.94532)--(7.50000,6.94532)--cycle;
\foreach \j in {6.56454,6.72454,...,10.71350}{\draw[thin,black!75] (\j,6.10985)--({\j+0.83546},6.94532);}
\end{scope}
\draw[edge] (7.50000,6.10985)--(10.61350,6.94532)--(7.50000,6.94532)--cycle;
\draw[dashed] (6.45350,5.82904)--(6.45350,6.94532);
\draw[dashed] (6.45350,6.94532)--(7.50000,6.94532);
\draw[black,line width=1.2pt] (7.50000,0.00000)--(7.50000,6.94532);
\node[above] at (7.50000,0.00000) {$p_{net}$};
\node[right,fill=white,inner sep=1pt] at (8.34500,0.97500) {$\sigma'_1$};
\node[above right] at (9.22250,3.90000) {$\sigma'_2$};
\node[left,fill=white,inner sep=1pt] at (6.45350,3.90000) {$-\sigma_6$};
\node[below] at (10.61350,6.94532) {$+\sigma_7$};
\node[below right] at (7.50000,3.90000) {$E$};
\node[below] at (7.50000,6.94532) {$B$};
\draw[dim] (10.90000,3.90000)--(10.90000,5.82904) node[midway,right,fill=white,inner sep=1pt] {$L_3$};
\draw[dim] (10.90000,5.82904)--(10.90000,6.94532) node[midway,right,fill=white,inner sep=1pt] {$L_4$};
\draw[->,line width=1.5pt] (10.00000,2.33452)--(7.50000,2.33452);
\node[above] at (9.40000,2.33452) {$P_1$};
\draw[dim] (10.70000,2.33452)--(10.70000,3.90000) node[midway,right,fill=white,inner sep=1pt] {$z_1$};
\node[right] at (7.82500,0.00000) {$\sigma'_0$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.9.** *Sơ đồ tính toán tường cừ có phụ tải phân bố đều. Bên trái: lớp đất rời phía trên đáy hố đào và lớp sét ở chân cừ. Bên phải: áp lực ròng, hợp lực $P_1$, cánh tay đòn $z_1$, đoạn áp lực không đổi $-\sigma_6$ và vùng đảo chiều đến $+\sigma_7$. Áp lực gián đoạn tại đáy hố đào; hình không theo tỷ lệ chung.*

**Bảng 2.7.** *Ký hiệu và ý nghĩa các đại lượng.*

| Ký hiệu | Ý nghĩa |
|---|---|
| $H=L_1+L_2$ | Chiều sâu hố đào |
| $L_1,L_2$ | Chiều dày cát phía trên và dưới MNN |
| $D=L_3+L_4$ | Chiều sâu chôn cừ lý thuyết |
| $L_3$ | ĐĐM đến đầu vùng đảo chiều áp lực |
| $L_4$ | Chiều cao vùng hiệu chỉnh đến mũi cừ B |
| $q_0$ | Ứng suất phủ tại ĐĐM |
| $P_1$ | Tổng hợp lực áp lực cát phía trên ĐĐM |
| $z_1$ | Cánh tay đòn của $P_1$ đến ĐĐM |
| $\sigma_6$ | Độ lớn áp lực ròng chống lại chuyển vị trong sét |
| $\sigma_7$ | Độ lớn áp lực ròng đảo chiều tại mũi cừ |
| $z'$ | Độ sâu mặt cắt $Q=0$ tính từ ĐĐM |

### 2. Trình tự tính toán

#### Bước 1. Tính ứng suất và áp lực ngang

**Đất rời phía trên ĐĐM:**

$$\boxed{\gamma'=\gamma_{sat}-\gamma_w}$$

$$\boxed{K_a=\tan^2(45^\circ-\varphi/2),\qquad K_p=\tan^2(45^\circ+\varphi/2)}$$

**Đất sét phía dưới ĐĐM:**

$$\boxed{\varphi_u=0,\qquad K_{a,s}=K_{p,s}=1}$$

**Chú thích HSAT:**

- Đối với cát phía trên: nếu đề yêu cầu chiết giảm áp lực bị động, $K_p^*=K_p/HSAT$. Không giảm $K_a$. Khi HSAT = 1, $K_p^*=K_p$.
- Đối với sét ở chân cừ: dùng $K_{a,s}=K_{p,s}=1$ và $c$. Không tự thay $c$ bằng $c^*$ hoặc đưa $K_p^*$ của cát vào $4c\pm q_0$.
- Chỉ hiệu chỉnh lực dính khi đề quy định rõ; xem mục III.


**Áp lực tại các cao độ:**

$$\boxed{q_0=q+\gamma L_1+\gamma'L_2}$$

$$\boxed{\begin{aligned}\sigma'_0&=K_aq\\\sigma'_1&=K_a(q+\gamma L_1)\\
\sigma'_2&=K_a(q+\gamma L_1+\gamma'L_2)
\end{aligned}}$$

**Áp lực trong đất sét, phía trên điểm xoay** (với $z$ đo từ mặt đất):

$$\boxed{\begin{aligned}
\sigma_a&=q+\gamma L_1+\gamma'L_2+\gamma_{sat,s}(z-L_1-L_2)-2c\\
\sigma_p&=\gamma_{sat,s}(z-L_1-L_2)+2c\\
\sigma_6&=\sigma_p-\sigma_a=4c-q_0
\end{aligned}}$$

**Tại mũi cừ khi áp lực đổi chiều:**

$$\boxed{\begin{aligned}
\sigma_a&=\gamma_{sat,s}D-2c\\
\sigma_p&=\gamma_{sat,s}D+q_0+2c\\
\sigma_7&=\sigma_p-\sigma_a=4c+q_0
\end{aligned}}$$

#### Bước 2. Quy đổi biểu đồ áp lực thành hợp lực và cánh tay đòn

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\draw[black,line width=1.4pt] (0.00000,0.00000)--(0.00000,4.80000);
\node[below] at (0.00000,4.80000) {$E$};
\draw[dim] (-0.80000,0.00000)--(-0.80000,1.20000) node[midway,left,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.80000,1.20000)--(-0.80000,4.80000) node[midway,left,fill=white,inner sep=1pt] {$L_2$};
\begin{scope}
\clip (0.00000,0.00000)--(0.60000,0.00000)--(0.60000,1.20000)--(0.00000,1.20000)--cycle;
\foreach \j in {-1.30000,-1.14000,...,0.70000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.20000},1.20000);}
\end{scope}
\draw[edge] (0.00000,0.00000)--(0.60000,0.00000)--(0.60000,1.20000)--(0.00000,1.20000)--cycle;
\node[fill=white,inner sep=1pt] at (0.30000,0.60000) {$P_1$};
\draw[->,line width=1.2pt] (5.00000,0.60000)--(4.00000,0.60000);
\node[above] at (4.50000,0.60000) {$P_1$};
\draw[dim] (6.00000,0.60000)--(6.00000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\begin{scope}
\clip (0.60000,0.00000)--(1.56000,1.20000)--(0.60000,1.20000)--cycle;
\foreach \j in {-0.70000,-0.54000,...,1.66000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.20000},1.20000);}
\end{scope}
\draw[edge] (0.60000,0.00000)--(1.56000,1.20000)--(0.60000,1.20000)--cycle;
\node[fill=white,inner sep=1pt] at (0.92000,0.80000) {$P_2$};
\draw[->,line width=1.2pt] (5.00000,0.80000)--(4.00000,0.80000);
\node[below] at (4.50000,0.80000) {$P_2$};
\draw[dim] (6.60000,0.80000)--(6.60000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\begin{scope}
\clip (0.00000,1.20000)--(1.56000,1.20000)--(1.56000,4.80000)--(0.00000,4.80000)--cycle;
\foreach \j in {-3.70000,-3.54000,...,1.66000}{\draw[thin,black!75] (\j,1.20000)--({\j+3.60000},4.80000);}
\end{scope}
\draw[edge] (0.00000,1.20000)--(1.56000,1.20000)--(1.56000,4.80000)--(0.00000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.78000,3.00000) {$P_3$};
\draw[->,line width=1.2pt] (5.00000,3.00000)--(4.00000,3.00000);
\node[above] at (4.50000,3.00000) {$P_3$};
\draw[dim] (7.20000,3.00000)--(7.20000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\begin{scope}
\clip (1.56000,1.20000)--(3.18000,4.80000)--(1.56000,4.80000)--cycle;
\foreach \j in {-2.14000,-1.98000,...,3.28000}{\draw[thin,black!75] (\j,1.20000)--({\j+3.60000},4.80000);}
\end{scope}
\draw[edge] (1.56000,1.20000)--(3.18000,4.80000)--(1.56000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (2.10000,3.60000) {$P_4$};
\draw[->,line width=1.2pt] (5.00000,3.60000)--(4.00000,3.60000);
\node[above] at (4.50000,3.60000) {$P_4$};
\draw[dim] (7.80000,3.60000)--(7.80000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_4$};
\draw[guide] (0.00000,0.00000)--(8.70000,0.00000);
\draw[guide] (0.00000,1.20000)--(8.70000,1.20000);
\draw[guide] (0.00000,4.80000)--(8.70000,4.80000);
\draw[black,line width=1.4pt] (4.00000,0.00000)--(4.00000,4.80000);
\node[below] at (4.00000,4.80000) {$E$};
\node[right] at (1.56000,1.20000) {$\sigma'_1$};
\node[right] at (3.18000,4.80000) {$\sigma'_2$};
\node[above right] at (0.60000,0.00000) {$\sigma'_0$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.10.** *Quy đổi biểu đồ áp lực phía trên đáy hố đào. Bên trái: phân chia diện tích thành 4 thành phần. Bên phải: các hợp lực thành phần $P_i$ và cánh tay đòn $a_i$ đo đến đáy hố đào E.*

Trong bảng dưới đây, $P_i$ là các lực thành phần. Cộng các thành phần thành $P$, rồi đặt $P_1=P$ trong các công thức từ Bước 3. Cánh tay đòn đo đến ĐĐM.

**Bảng 2.8.** *Hợp lực thành phần và cánh tay đòn.*

| Hình | Hợp lực thành phần | Cánh tay đòn |
|---|---|---|
| Chữ nhật 1 | $P_1=\sigma'_0 L_1$ | $a_1=L_1/2+L_2$ |
| Tam giác 2 | $P_2=(\sigma'_1-\sigma'_0)L_1/2$ | $a_2=L_1/3+L_2$ |
| Chữ nhật 3 | $P_3=\sigma'_1L_2$ | $a_3=L_2/2$ |
| Tam giác 4 | $P_4=(\sigma'_2-\sigma'_1)L_2/2$ | $a_4=L_2/3$ |


$$\boxed{P=\sum P_i,\qquad z_1=\bar z=\frac{\sum P_i a_i}{P}}$$

Từ Bước 3 dùng $P_1=P$. **Không cộng phần sét vào hợp lực này.**

#### Bước 3. Giải phương trình bậc hai tìm D

**Phương trình xác định chiều sâu chôn cừ:**

$$\boxed{D^2(4c-q_0)-2DP_1-\frac{P_1(P_1+12cz_1)}{q_0+2c}=0}$$

Nhập hệ số phương trình bậc hai vào máy tính (không cần lập lại cân bằng lực và mômen):

**Bảng 2.9.** *Các hệ số của phương trình tính toán.*

| Hệ số | Giá trị |
|---|---|
| $a$ | $4c-q_0$ |
| $b$ | $-2P_1$ |
| $c_{pt}$ | $-P_1(P_1+12cz_1)/(q_0+2c)$ |

Chọn nghiệm thực dương phù hợp.

#### Bước 4. Thiết kế chiều sâu chôn cừ và hoàn thiện biểu đồ

$$\boxed{L_4=\frac{D(4c-q_0)-P_1}{4c}}$$

$$\boxed{L_3=D-L_4}$$

Kiểm tra $0<L_4<D$. **Khác Dạng 01: $L_3$ không phải khoảng cách tới điểm áp lực bằng 0.**

$$\boxed{D_{lt}=D,\qquad D_{tk}=HSAT_D D_{lt},\qquad L_{cu}=H+D_{tk}}$$

Hệ số gia tăng lấy theo đề. Không tự động dùng lại HSAT chiết giảm sức kháng.

#### Bước 5. Tính nội lực và mômen lớn nhất

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\draw[black,line width=1.4pt] (0.00000,0.00000)--(0.00000,5.00000);
\begin{scope}
\clip (0.00000,0.00000)--(0.30000,0.00000)--(0.80000,0.90000)--(1.50000,3.60000)--(0.00000,3.60000)--cycle;
\foreach \j in {-3.70000,-3.54000,...,1.60000}{\draw[thin,black!75] (\j,0.00000)--({\j+3.60000},3.60000);}
\end{scope}
\draw[edge] (0.00000,0.00000)--(0.30000,0.00000)--(0.80000,0.90000)--(1.50000,3.60000)--(0.00000,3.60000)--cycle;
\begin{scope}
\clip (0.00000,3.60000)--(-1.30000,3.60000)--(-1.30000,5.00000)--(0.00000,5.00000)--cycle;
\foreach \j in {3.67000,3.81000,...,5.00000}{\draw[thin,black!75] (-1.30000,\j)--(0.00000,\j);}
\end{scope}
\draw[edge] (0.00000,3.60000)--(-1.30000,3.60000)--(-1.30000,5.00000)--(0.00000,5.00000)--cycle;
\draw[->,line width=1.5pt] (2.70000,1.80000)--(0.00000,1.80000);
\node[above] at (2.50000,1.80000) {$P_1$};
\draw[->,line width=1.5pt] (-1.60000,4.30000)--(0.00000,4.30000);
\node[above] at (-1.50000,4.30000) {$\sigma_6 z\prime$};
\draw[dim] (3.00000,1.80000)--(3.00000,3.60000) node[midway,right,fill=white,inner sep=1pt] {$z_1$};
\draw[dim] (3.00000,3.60000)--(3.00000,5.00000) node[midway,right,fill=white,inner sep=1pt] {$z'$};
\draw[dim] (-2.20000,4.30000)--(-2.20000,5.00000) node[midway,left,fill=white,inner sep=1pt] {$z'/2$};
\node[right] at (0.00000,3.60000) {$E$};
\node[below] at (0.00000,5.00000) {$S$};
\node[right] at (1.00000,5.15000) {$Q=0$};
\node[above] at (-0.65000,3.60000) {$-\sigma_6$};
\node[right] at (0.00000,5.65000) {$M_{max}$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.11.** *Sơ đồ xác định mômen cực đại tại mặt cắt S. Hợp lực $P_1$ và sức kháng ròng $\sigma_6 z'$ tác dụng trái chiều. Cánh tay đòn của sức kháng hình chữ nhật đến S bằng $z'/2$; tại S, $Q=0$.*

$$\boxed{z'=\frac{P_1}{\sigma_6}=\frac{P_1}{4c-q_0}}$$

$$\boxed{z_S=L_1+L_2+z'}$$

Kiểm tra $0<z'\le L_3$.

$$\boxed{M_{max}=P_1(z'+z_1)-\frac{\sigma_6(z')^2}{2}}$$

**Biểu đồ nội lực (nếu đề yêu cầu):** Với mỗi đoạn áp lực tuyến tính $p(t)=p_i+mt$, tọa độ $t$ đo từ đầu đoạn:

$$\boxed{\begin{aligned}Q(t)&=Q_i+p_it+\frac{mt^2}{2}\\ M(t)&=M_i+Q_it+\frac{p_it^2}{2}+\frac{mt^3}{6}\end{aligned}}$$

**Bảng 2.10.** *Thông số áp lực dùng để xác định nội lực từng đoạn.*

| Đoạn | $p_i$ | Độ dốc $m$ | Chiều dài |
|---|---|---|---|
| MĐ – MNN | $K_aq$ | $K_a\gamma$ | $L_1$ |
| MNN – ĐĐM | $\sigma'_1$ | $K_a\gamma'$ | $L_2$ |
| ĐĐM – đầu hiệu chỉnh | $-\sigma_6$ | $0$ | $L_3$ |
| Đầu hiệu chỉnh – B | $-\sigma_6$ | $(\sigma_6+\sigma_7)/L_4=8c/L_4$ | $L_4$ |

$Q_A=M_A=0$; tại ĐĐM $Q=P_1,\ M=P_1z_1$. Tại mũi cừ lý thuyết kiểm tra $Q_B=M_B=0$. Không tự kéo dài biểu đồ cân bằng đến $D_{tk}$.

#### Bước 6. Thiết kế tiết diện

**a. Tường BTCT**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0) rectangle (4,2.4);
\draw[edge] (0,0) rectangle (4,2.4);
\fill[black!22] (0,0) rectangle (4,.38);
\draw[thin] (0,.38)--(4,.38);
\foreach \j in {.3,.85,...,3.7}{\fill[black] (\j,2.16) circle (.07);}
\draw[dim] (-.55,0)--(-.55,2.4) node[midway,left] {$h$};
\draw[dim] (-1.1,0)--(-1.1,2.16) node[midway,left] {$h_0$};
\draw[dim] (0,2.85)--(4,2.85) node[midway,below] {$b=1000\,\mathrm{mm}$};
\node[above] at (2,2.1) {$A_s$};
\draw[dim] (4.4,0)--(4.4,.38) node[midway,right] {$x$};
\draw[->,line width=1.5pt] (6,.19)--(7.6,.19) node[right] {$R_b b x$};
\draw[<-,line width=1.5pt] (6,2.16)--(7.6,2.16) node[right] {$R_s A_s$};
\draw[dim] (5.65,.19)--(5.65,2.16) node[midway,right] {$h_0-x/2$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.12.** *Tiết diện tường bê tông cốt thép chịu uốn đơn. Bên trái: tiết diện tính toán, chiều cao làm việc $h_0$, chiều cao vùng nén $x$ và cốt thép chịu kéo $A_s$. Bên phải: cặp nội lực nén bê tông và kéo cốt thép, với cánh tay đòn $h_0-x/2$.*

$$\boxed{h_0=h-a,\qquad h_0\approx0.9h}$$

Tính gần đúng:

$$\boxed{A_s\approx\frac{|M_{max}|}{0.9R_s h_0}}$$

Tính theo tiết diện chịu uốn đơn:

$$\boxed{\begin{aligned}A_0&=\frac{|M_{max}|}{R_b b h_0^2}\\ \alpha&=1-\sqrt{1-2A_0}\\ A_s&=\frac{\alpha R_b b h_0}{R_s}\end{aligned}}$$

$$\boxed{A_\phi=\frac{\pi\phi^2}{4},\qquad A_{s,bt}=nA_\phi,\qquad A_{s,bt}=\frac{1000A_\phi}{s}}$$

$$\boxed{A_{s,bt}\ge A_s}$$

Dùng N–mm–MPa, $1\,\mathrm{kNm}=10^6\,\mathrm{Nmm}$. Kiểm tra giới hạn chịu uốn đơn và cấu tạo theo đề. Đây chỉ là tính cốt thép chịu uốn, chưa kiểm tra cắt, nứt hoặc toàn bộ cấu tạo.

**b. Cừ thép – nếu đề yêu cầu**

$$\boxed{W_{yc}=\frac{1000|M_{max}|}{[\sigma]}}$$

$$\boxed{W_{ch}\ge W_{yc},\qquad \sigma_{thuc}=\frac{1000|M_{max}|}{W_{ch}}\le[\sigma]}$$

Trong công thức này $W_{ch}$ là mômen kháng uốn tiết diện chọn, $W$ tính bằng cm³/m, $M$ bằng kNm/m, $[\sigma]$ bằng MPa.

**★ Nếu đề yêu cầu hệ số dự trữ chịu uốn riêng:**

$$\boxed{M_{tk}=\frac{W_{ch}[\sigma]}{1000},\qquad HSAT_M=\frac{M_{tk}}{|M_{max}|}}$$

$$\boxed{W_{yc}=\frac{1000 HSAT_M|M_{max}|}{[\sigma]}}$$

Không nhân thêm HSAT nếu đã bao gồm trong ứng suất cho phép hoặc mômen tính toán.


### 3. Ví dụ 2.2 – Có phụ tải phân bố đều

Giữ số liệu Ví dụ 2.1, thêm phụ tải đều $q=15\,\mathrm{kPa}$ phía đất đắp.

**Đề bài.** Tính biểu đồ áp lực, chiều sâu chôn cừ, mômen lớn nhất và bố trí cốt thép cho tường BTCT.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0)--(2.6,0)--(2.6,3.9000000000000004)--(0,3.9000000000000004)--cycle;
\fill[black!16] (-1.8,3.9000000000000004) rectangle (2.6,7.24531712711545);
\draw[edge] (-1.80000,3.90000)--(2.60000,3.90000);
\draw[edge] (0.00000,0.00000)--(2.60000,0.00000);
\draw[black,line width=2.5pt] (0.00000,0.00000)--(0.00000,6.94532);
\draw[black,dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,0.97500)--(2.60000,0.97500);
\node[above] at (-0.85000,0.97500) {MNN};
\node[above] at (-0.85000,3.90000) {DDM};
\node[] at (1.30000,0.42000) {$\gamma=16$};
\node[] at (1.30000,1.65000) {$\gamma_{sat}=19$};
\node[] at (1.30000,2.18000) {$\varphi=30^\circ$};
\node[] at (1.30000,4.33000) {$c=40\,\mathrm{kPa}$};
\node[] at (1.30000,4.76000) {$\gamma_{sat,s}=20$};
\draw[dim] (-2.10000,0.00000)--(-2.10000,3.90000) node[midway,left,fill=white,inner sep=1pt] {$H=6$};
\draw[dim] (-2.10000,3.90000)--(-2.10000,6.94532) node[midway,left,fill=white,inner sep=1pt] {$D=?$};
\draw[dim] (2.85000,0.00000)--(2.85000,0.97500) node[midway,right,fill=white,inner sep=1pt] {$1.5$};
\draw[dim] (2.85000,0.97500)--(2.85000,3.90000) node[midway,right,fill=white,inner sep=1pt] {$4.5$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,6.94532) {$B$};
\draw[edge] (0.15000,-0.55000)--(2.50000,-0.55000);
\foreach \j in {.2,.55,...,2.3}{\draw[->] (\j,-.55)--(\j,-.03);}
\node[above] at (1.30000,-0.55000) {$q=15$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.13.** *Sơ đồ hình học và thông số của bài toán có phụ tải phân bố đều. Các kích thước hố đào, vị trí mực nước ngầm và chỉ tiêu cơ lý của cát, sét; chiều sâu chôn cừ cần xác định. Dung trọng tính bằng kN/m³, lực dính và phụ tải tính bằng kPa.*

**Bảng 2.11.** *Thông số đầu vào của bài toán.*

| Thông số | Giá trị |
|---|---:|
| $H$ | 6 m |
| $L_1,L_2$ | 1.5 m; 4.5 m |
| $\gamma,\gamma_{sat}$ của cát | 16; 19 kN/m³ |
| $\gamma_w$ | 10 kN/m³ |
| $\varphi$ của cát | 30° |
| $\gamma_{sat,s}$ của sét | 20 kN/m³ |
| $c$ của sét | 40 kPa |
| $\varphi_u$ của sét | 0° |
| $HSAT$ bài cân bằng | 1 |
| $HSAT_D$ | 1.2 |
| $h,b$ | 600; 1000 mm |
| $R_s$ | 270 MPa |
| $R_b$ | 12 MPa (theo cách đổi 120 daN/cm²) |
| $q$ | 15 kPa |


#### Bước 1. Tính ứng suất và áp lực ngang

$$\boxed{\gamma'=\gamma_{sat}-\gamma_w}$$

$$\gamma'=19-10=\boxed{9\,\mathrm{kN/m^3}}$$

$$\boxed{K_a=\tan^2(45^\circ-\varphi/2),\quad K_p=\frac{1}{K_a}}$$

$$K_a=\tan^2(45^\circ-15^\circ)=\boxed{1/3},\qquad K_p=\boxed{3}$$

$$\boxed{K_p^*=\frac{K_p}{HSAT}}\qquad K_p^*=3/1=3$$

Đối với sét, $K_{a,s}=K_{p,s}=1$.


$$\boxed{q_0=q+\gamma L_1+\gamma'L_2}$$

$$q_0=15+16\times1.5+9\times4.5=\boxed{79.5\,\mathrm{kPa}}$$

$$\boxed{\begin{aligned}\sigma'_0&=K_aq\\\sigma'_1&=K_a(q+\gamma L_1)\\\sigma'_2&=K_a(q+\gamma L_1+\gamma'L_2)\end{aligned}}$$

$$\begin{aligned}\sigma'_0&=15/3=\boxed{5.000\,\mathrm{kPa}}\\\sigma'_1&=(15+16\times1.5)/3=\boxed{13.000\,\mathrm{kPa}}\\
\sigma'_2&=79.5/3=\boxed{26.500\,\mathrm{kPa}}\end{aligned}$$

$$\boxed{\sigma_6=4c-q_0,\qquad\sigma_7=4c+q_0}$$

$$\begin{aligned}\sigma_6&=4\times40-79.5=\boxed{80.5\,\mathrm{kPa}}\\\sigma_7&=4\times40+79.5=\boxed{239.5\,\mathrm{kPa}}\end{aligned}$$

#### Bước 2. Tính hợp lực và cánh tay đòn

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\draw[black,line width=1.4pt] (0.00000,0.00000)--(0.00000,4.80000);
\node[below] at (0.00000,4.80000) {$E$};
\draw[dim] (-0.80000,0.00000)--(-0.80000,1.20000) node[midway,left,fill=white,inner sep=1pt] {$L_1$};
\draw[dim] (-0.80000,1.20000)--(-0.80000,4.80000) node[midway,left,fill=white,inner sep=1pt] {$L_2$};
\begin{scope}
\clip (0.00000,0.00000)--(0.60000,0.00000)--(0.60000,1.20000)--(0.00000,1.20000)--cycle;
\foreach \j in {-1.30000,-1.14000,...,0.70000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.20000},1.20000);}
\end{scope}
\draw[edge] (0.00000,0.00000)--(0.60000,0.00000)--(0.60000,1.20000)--(0.00000,1.20000)--cycle;
\node[fill=white,inner sep=1pt] at (0.30000,0.60000) {$P_1$};
\draw[->,line width=1.2pt] (5.00000,0.60000)--(4.00000,0.60000);
\node[above] at (4.50000,0.60000) {$P_1$};
\draw[dim] (6.00000,0.60000)--(6.00000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_1$};
\begin{scope}
\clip (0.60000,0.00000)--(1.56000,1.20000)--(0.60000,1.20000)--cycle;
\foreach \j in {-0.70000,-0.54000,...,1.66000}{\draw[thin,black!75] (\j,0.00000)--({\j+1.20000},1.20000);}
\end{scope}
\draw[edge] (0.60000,0.00000)--(1.56000,1.20000)--(0.60000,1.20000)--cycle;
\node[fill=white,inner sep=1pt] at (0.92000,0.80000) {$P_2$};
\draw[->,line width=1.2pt] (5.00000,0.80000)--(4.00000,0.80000);
\node[below] at (4.50000,0.80000) {$P_2$};
\draw[dim] (6.60000,0.80000)--(6.60000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_2$};
\begin{scope}
\clip (0.00000,1.20000)--(1.56000,1.20000)--(1.56000,4.80000)--(0.00000,4.80000)--cycle;
\foreach \j in {-3.70000,-3.54000,...,1.66000}{\draw[thin,black!75] (\j,1.20000)--({\j+3.60000},4.80000);}
\end{scope}
\draw[edge] (0.00000,1.20000)--(1.56000,1.20000)--(1.56000,4.80000)--(0.00000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (0.78000,3.00000) {$P_3$};
\draw[->,line width=1.2pt] (5.00000,3.00000)--(4.00000,3.00000);
\node[above] at (4.50000,3.00000) {$P_3$};
\draw[dim] (7.20000,3.00000)--(7.20000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_3$};
\begin{scope}
\clip (1.56000,1.20000)--(3.18000,4.80000)--(1.56000,4.80000)--cycle;
\foreach \j in {-2.14000,-1.98000,...,3.28000}{\draw[thin,black!75] (\j,1.20000)--({\j+3.60000},4.80000);}
\end{scope}
\draw[edge] (1.56000,1.20000)--(3.18000,4.80000)--(1.56000,4.80000)--cycle;
\node[fill=white,inner sep=1pt] at (2.10000,3.60000) {$P_4$};
\draw[->,line width=1.2pt] (5.00000,3.60000)--(4.00000,3.60000);
\node[above] at (4.50000,3.60000) {$P_4$};
\draw[dim] (7.80000,3.60000)--(7.80000,4.80000) node[midway,right,fill=white,inner sep=1pt] {$a_4$};
\draw[guide] (0.00000,0.00000)--(8.70000,0.00000);
\draw[guide] (0.00000,1.20000)--(8.70000,1.20000);
\draw[guide] (0.00000,4.80000)--(8.70000,4.80000);
\draw[black,line width=1.4pt] (4.00000,0.00000)--(4.00000,4.80000);
\node[below] at (4.00000,4.80000) {$E$};
\node[right] at (1.56000,1.20000) {$13.000$};
\node[right] at (3.18000,4.80000) {$26.500$};
\node[above right] at (0.60000,0.00000) {$\sigma'_0$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.14.** *Phân chia biểu đồ áp lực trong ví dụ. Bên trái: biểu đồ áp lực (kPa) được chia thành 4 phần. Bên phải: các lực $P_i$ và cánh tay đòn tương ứng đến đáy hố đào E.*

$$\boxed{\begin{aligned}P_1&=\sigma'_0 L_1\\P_2&=(\sigma'_1-\sigma'_0)L_1/2\\P_3&=\sigma'_1 L_2\\P_4&=(\sigma'_2-\sigma'_1)L_2/2\end{aligned}}$$


$$\begin{aligned}P_1&=5.000\times1.5=7.500\\P_2&=(13.000-5.000)\times1.5/2=6.000\\P_3&=13.000\times4.5=58.500\\P_4&=(26.500-13.000)\times4.5/2=30.375\end{aligned}$$


$$\boxed{\begin{aligned}a_1&=L_1/2+L_2\\a_2&=L_1/3+L_2\\a_3&=L_2/2\\a_4&=L_2/3\end{aligned}}$$


$$\begin{aligned}a_1&=1.5/2+4.5=5.250\\a_2&=1.5/3+4.5=5.000\\a_3&=4.5/2=2.250\\a_4&=4.5/3=1.500\end{aligned}$$


**Bảng 2.12.** *Tính hợp lực và mômen của các thành phần.*

| Hình | $P_i$ (kN/m) | $a_i$ (m) | $P_i a_i$ (kNm/m) |
|---|---:|---:|---:|
| 1 | 7.500 | 5.250 | 39.375 |
| 2 | 6.000 | 5.000 | 30.000 |
| 3 | 58.500 | 2.250 | 131.625 |
| 4 | 30.375 | 1.500 | 45.562 |
| **Tổng** | **102.375** | | **246.562** |


$$\boxed{P=\sum P_i,\qquad z_1=\frac{\sum P_i a_i}{P}}$$

$$P=7.500+6.000+58.500+30.375=\boxed{102.375\,\mathrm{kN/m}}$$

$$z_1=\frac{246.5625}{102.375}=\boxed{2.408425\,\mathrm{m}}$$

Từ đây $P_1=P=102.375\,\mathrm{kN/m}$.

#### Bước 3. Giải phương trình bậc hai tìm D

$$\boxed{D^2(4c-q_0)-2DP_1-\frac{P_1(P_1+12cz_1)}{q_0+2c}=0}$$

Thay số:

$$\begin{aligned} &D^2(4\times40-79.5)-2D\times102.375\\ &-\frac{102.375(102.375+12\times40\times2.408425)}{79.5+2\times40}=0\end{aligned}$$

$$ 80.5D^2-204.75D-807.716=0$$

Giải phương trình và chọn nghiệm dương:

$$\boxed{D=4.685\,\mathrm{m}}$$

#### Bước 4. Thiết kế chiều sâu chôn cừ

$$\boxed{L_4=\frac{D(4c-q_0)-P_1}{4c},\qquad L_3=D-L_4}$$

$$L_4=\frac{4.685103(4\times40-79.5)-102.375}{4\times40}=\boxed{1.717\,\mathrm{m}}$$

$$L_3=4.685103-1.717349=\boxed{2.968\,\mathrm{m}}$$

$$\boxed{D_{tk}=HSAT_D D,\qquad L_{cu}=H+D_{tk}}$$

$$D_{tk}=1.2\times4.685103=\boxed{5.622\,\mathrm{m}}$$

Chọn tròn lên $D_{tk}=6\,\mathrm{m}$:

$$L_{cu}=6+6=\boxed{12\,\mathrm{m}}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\fill[black!8] (0,0)--(2.6,0)--(2.6,3.9000000000000004)--(0,3.9000000000000004)--cycle;
\fill[black!16] (-1.8,3.9000000000000004) rectangle (2.6,7.24531712711545);
\draw[edge] (-1.80000,3.90000)--(2.60000,3.90000);
\draw[edge] (0.00000,0.00000)--(2.60000,0.00000);
\draw[black,line width=2.5pt] (0.00000,0.00000)--(0.00000,6.94532);
\draw[black,dash pattern=on 5pt off 2pt on 1pt off 2pt] (-1.80000,0.97500)--(2.60000,0.97500);
\node[above] at (-0.85000,0.97500) {MNN};
\node[above] at (-0.85000,3.90000) {DDM};
\node[] at (1.30000,0.42000) {$\gamma=16$};
\node[] at (1.30000,1.65000) {$\gamma_{sat}=19$};
\node[] at (1.30000,2.18000) {$\varphi=30^\circ$};
\node[] at (1.30000,4.33000) {$c=40\,\mathrm{kPa}$};
\node[] at (1.30000,4.76000) {$\gamma_{sat,s}=20$};
\draw[dim] (-2.10000,0.00000)--(-2.10000,3.90000) node[midway,left,fill=white,inner sep=1pt] {$H=6$};
\draw[dim] (-2.10000,3.90000)--(-2.10000,6.94532) node[midway,left,fill=white,inner sep=1pt] {$D=4.685$};
\draw[dim] (2.85000,0.00000)--(2.85000,0.97500) node[midway,right,fill=white,inner sep=1pt] {$1.5$};
\draw[dim] (2.85000,0.97500)--(2.85000,3.90000) node[midway,right,fill=white,inner sep=1pt] {$4.5$};
\node[above left] at (0.00000,0.00000) {$A$};
\node[below left] at (0.00000,6.94532) {$B$};
\draw[edge] (0.15000,-0.55000)--(2.50000,-0.55000);
\foreach \j in {.2,.55,...,2.3}{\draw[->] (\j,-.55)--(\j,-.03);}
\node[above] at (1.30000,-0.55000) {$q=15$};
\draw[guide] (3.40000,0.00000)--(11.20000,0.00000);
\draw[guide] (3.40000,0.97500)--(11.20000,0.97500);
\draw[guide] (3.40000,3.90000)--(11.20000,3.90000);
\draw[guide] (3.40000,5.82904)--(11.20000,5.82904);
\draw[guide] (3.40000,6.94532)--(11.20000,6.94532);
\begin{scope}
\clip (7.50000,0.00000)--(7.82500,0.00000)--(8.34500,0.97500)--(9.22250,3.90000)--(7.50000,3.90000)--cycle;
\foreach \j in {3.50000,3.66000,...,9.32250}{\draw[thin,black!75] (\j,0.00000)--({\j+3.90000},3.90000);}
\end{scope}
\draw[edge] (7.50000,0.00000)--(7.82500,0.00000)--(8.34500,0.97500)--(9.22250,3.90000)--(7.50000,3.90000)--cycle;
\begin{scope}
\clip (7.50000,3.90000)--(6.45350,3.90000)--(6.45350,5.82904)--(7.50000,6.10985)--(7.50000,3.90000)--cycle;
\foreach \j in {3.97000,4.11000,...,6.10985}{\draw[thin,black!75] (6.45350,\j)--(7.50000,\j);}
\end{scope}
\draw[edge] (7.50000,3.90000)--(6.45350,3.90000)--(6.45350,5.82904)--(7.50000,6.10985)--(7.50000,3.90000)--cycle;
\begin{scope}
\clip (7.50000,6.10985)--(10.61350,6.94532)--(7.50000,6.94532)--cycle;
\foreach \j in {6.56454,6.72454,...,10.71350}{\draw[thin,black!75] (\j,6.10985)--({\j+0.83546},6.94532);}
\end{scope}
\draw[edge] (7.50000,6.10985)--(10.61350,6.94532)--(7.50000,6.94532)--cycle;
\draw[dashed] (6.45350,5.82904)--(6.45350,6.94532);
\draw[dashed] (6.45350,6.94532)--(7.50000,6.94532);
\draw[black,line width=1.2pt] (7.50000,0.00000)--(7.50000,6.94532);
\node[above] at (7.50000,0.00000) {$p_{net}$};
\node[right,fill=white,inner sep=1pt] at (8.34500,0.97500) {$13.000$};
\node[above right] at (9.22250,3.90000) {$26.500$};
\node[left,fill=white,inner sep=1pt] at (6.45350,3.90000) {$-80.500$};
\node[below] at (10.61350,6.94532) {$+239.500$};
\node[below right] at (7.50000,3.90000) {$E$};
\node[below] at (7.50000,6.94532) {$B$};
\draw[dim] (10.90000,3.90000)--(10.90000,5.82904) node[midway,right,fill=white,inner sep=1pt] {$L_3=2.968$};
\draw[dim] (10.90000,5.82904)--(10.90000,6.94532) node[midway,right,fill=white,inner sep=1pt] {$L_4=1.717$};
\draw[->,line width=1.5pt] (10.00000,2.33452)--(7.50000,2.33452);
\node[above] at (9.40000,2.33452) {$P_1$};
\draw[dim] (10.70000,2.33452)--(10.70000,3.90000) node[midway,right,fill=white,inner sep=1pt] {$z_1$};
\node[right] at (7.82500,0.00000) {$\sigma'_0$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.15.** *Biểu đồ áp lực tại chiều sâu chôn cừ lý thuyết. Bên trái: sơ đồ hình học. Bên phải: biểu đồ áp lực ròng (kPa), gồm áp lực dương phía trên đáy hố đào, đoạn sức kháng không đổi của sét và vùng đảo chiều tại chân cừ. Không bao gồm phần gia tăng chiều sâu thiết kế.*

#### Bước 5. Tính mômen lớn nhất

$$\boxed{z'=\frac{P_1}{\sigma_6}}$$

$$z'=\frac{102.375}{80.5}=\boxed{1.272\,\mathrm{m}}$$

Kiểm tra $z'=1.272<L_3=2.968$ m.

$$\boxed{z_S=H+z'}$$

$$z_S=6+1.272=\boxed{7.272\,\mathrm{m}}$$

$$\boxed{M_{max}=P_1(z'+z_1)-\frac{\sigma_6(z')^2}{2}}$$

$$\begin{aligned} M_{max}&=102.375(1.271739+2.408425)\\&\quad-\frac{80.5\times1.271739^2}{2}\end{aligned}$$

$$\boxed{M_{max}=311.660\,\mathrm{kNm/m}}$$

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=-1cm,line cap=round,line join=round,>=stealth,font=\normalsize,text=black,line width=.85pt]
\definecolor{guidegray}{gray}{.55}
\tikzset{guide/.style={guidegray,dashed,line width=.45pt},dim/.style={<->,thin},edge/.style={black,line width=1.05pt}}
\draw[guide] (0.15000,0.00000)--(12.00000,0.00000);
\node[left,fill=white,inner sep=1pt,font=\small] at (0.05000,0.00000) {0};
\draw[guide] (0.15000,0.97500)--(12.00000,0.97500);
\node[left,fill=white,inner sep=1pt,font=\small] at (0.05000,0.97500) {1.5};
\draw[guide] (0.15000,3.90000)--(12.00000,3.90000);
\node[left,fill=white,inner sep=1pt,font=\small] at (0.05000,3.90000) {6};
\draw[guide] (0.15000,4.72663)--(12.00000,4.72663);
\node[left,fill=white,inner sep=1pt,font=\small] at (0.05000,4.72663) {7.272};
\draw[guide] (0.15000,6.94532)--(12.00000,6.94532);
\node[left,fill=white,inner sep=1pt,font=\small] at (0.05000,6.94532) {10.685};
\fill[black!10] (2.00000,0.00000)--(2.03549,0.00000)--(2.03663,0.01950)--(2.03776,0.03900)--(2.03890,0.05850)--(2.04003,0.07800)--(2.04117,0.09750)--(2.04230,0.11700)--(2.04344,0.13650)--(2.04458,0.15600)--(2.04571,0.17550)--(2.04685,0.19500)--(2.04798,0.21450)--(2.04912,0.23400)--(2.05025,0.25350)--(2.05139,0.27300)--(2.05253,0.29250)--(2.05366,0.31200)--(2.05480,0.33150)--(2.05593,0.35100)--(2.05707,0.37050)--(2.05820,0.39000)--(2.05934,0.40950)--(2.06048,0.42900)--(2.06161,0.44850)--(2.06275,0.46800)--(2.06388,0.48750)--(2.06502,0.50700)--(2.06615,0.52650)--(2.06729,0.54600)--(2.06843,0.56550)--(2.06956,0.58500)--(2.07070,0.60450)--(2.07183,0.62400)--(2.07297,0.64350)--(2.07410,0.66300)--(2.07524,0.68250)--(2.07638,0.70200)--(2.07751,0.72150)--(2.07865,0.74100)--(2.07978,0.76050)--(2.08092,0.78000)--(2.08205,0.79950)--(2.08319,0.81900)--(2.08433,0.83850)--(2.08546,0.85800)--(2.08660,0.87750)--(2.08773,0.89700)--(2.08887,0.91650)--(2.09000,0.93600)--(2.09114,0.95550)--(2.09228,0.97500)--(2.09228,0.97500)--(2.09419,1.03350)--(2.09611,1.09200)--(2.09803,1.15050)--(2.09994,1.20900)--(2.10186,1.26750)--(2.10377,1.32600)--(2.10569,1.38450)--(2.10761,1.44300)--(2.10952,1.50150)--(2.11144,1.56000)--(2.11336,1.61850)--(2.11527,1.67700)--(2.11719,1.73550)--(2.11911,1.79400)--(2.12102,1.85250)--(2.12294,1.91100)--(2.12486,1.96950)--(2.12677,2.02800)--(2.12869,2.08650)--(2.13061,2.14500)--(2.13252,2.20350)--(2.13444,2.26200)--(2.13635,2.32050)--(2.13827,2.37900)--(2.14019,2.43750)--(2.14210,2.49600)--(2.14402,2.55450)--(2.14594,2.61300)--(2.14785,2.67150)--(2.14977,2.73000)--(2.15169,2.78850)--(2.15360,2.84700)--(2.15552,2.90550)--(2.15744,2.96400)--(2.15935,3.02250)--(2.16127,3.08100)--(2.16319,3.13950)--(2.16510,3.19800)--(2.16702,3.25650)--(2.16894,3.31500)--(2.17085,3.37350)--(2.17277,3.43200)--(2.17468,3.49050)--(2.17660,3.54900)--(2.17852,3.60750)--(2.18043,3.66600)--(2.18235,3.72450)--(2.18427,3.78300)--(2.18618,3.84150)--(2.18810,3.90000)--(1.42860,3.90000)--(1.42860,3.93858)--(1.42860,3.97716)--(1.42860,4.01574)--(1.42860,4.05432)--(1.42860,4.09290)--(1.42860,4.13148)--(1.42860,4.17007)--(1.42860,4.20865)--(1.42860,4.24723)--(1.42860,4.28581)--(1.42860,4.32439)--(1.42860,4.36297)--(1.42860,4.40155)--(1.42860,4.44013)--(1.42860,4.47871)--(1.42860,4.51729)--(1.42860,4.55587)--(1.42860,4.59445)--(1.42860,4.63304)--(1.42860,4.67162)--(1.42860,4.71020)--(1.42860,4.74878)--(1.42860,4.78736)--(1.42860,4.82594)--(1.42860,4.86452)--(1.42860,4.90310)--(1.42860,4.94168)--(1.42860,4.98026)--(1.42860,5.01884)--(1.42860,5.05742)--(1.42860,5.09601)--(1.42860,5.13459)--(1.42860,5.17317)--(1.42860,5.21175)--(1.42860,5.25033)--(1.42860,5.28891)--(1.42860,5.32749)--(1.42860,5.36607)--(1.42860,5.40465)--(1.42860,5.44323)--(1.42860,5.48181)--(1.42860,5.52039)--(1.42860,5.55897)--(1.42860,5.59756)--(1.42860,5.63614)--(1.42860,5.67472)--(1.42860,5.71330)--(1.42860,5.75188)--(1.42860,5.79046)--(1.42860,5.82904)--(1.42860,5.82904)--(1.47403,5.85137)--(1.51946,5.87369)--(1.56489,5.89602)--(1.61031,5.91834)--(1.65574,5.94067)--(1.70117,5.96299)--(1.74660,5.98532)--(1.79203,6.00764)--(1.83745,6.02997)--(1.88288,6.05230)--(1.92831,6.07462)--(1.97374,6.09695)--(2.01916,6.11927)--(2.06459,6.14160)--(2.11002,6.16392)--(2.15545,6.18625)--(2.20088,6.20857)--(2.24630,6.23090)--(2.29173,6.25323)--(2.33716,6.27555)--(2.38259,6.29788)--(2.42802,6.32020)--(2.47344,6.34253)--(2.51887,6.36485)--(2.56430,6.38718)--(2.60973,6.40950)--(2.65516,6.43183)--(2.70058,6.45416)--(2.74601,6.47648)--(2.79144,6.49881)--(2.83687,6.52113)--(2.88230,6.54346)--(2.92772,6.56578)--(2.97315,6.58811)--(3.01858,6.61043)--(3.06401,6.63276)--(3.10944,6.65509)--(3.15486,6.67741)--(3.20029,6.69974)--(3.24572,6.72206)--(3.29115,6.74439)--(3.33658,6.76671)--(3.38200,6.78904)--(3.42743,6.81136)--(3.47286,6.83369)--(3.51829,6.85601)--(3.56372,6.87834)--(3.60914,6.90067)--(3.65457,6.92299)--(3.70000,6.94532)--(2.00000,6.94532)--cycle;
\draw[edge] (2.03549,0.00000)--(2.03663,0.01950)--(2.03776,0.03900)--(2.03890,0.05850)--(2.04003,0.07800)--(2.04117,0.09750)--(2.04230,0.11700)--(2.04344,0.13650)--(2.04458,0.15600)--(2.04571,0.17550)--(2.04685,0.19500)--(2.04798,0.21450)--(2.04912,0.23400)--(2.05025,0.25350)--(2.05139,0.27300)--(2.05253,0.29250)--(2.05366,0.31200)--(2.05480,0.33150)--(2.05593,0.35100)--(2.05707,0.37050)--(2.05820,0.39000)--(2.05934,0.40950)--(2.06048,0.42900)--(2.06161,0.44850)--(2.06275,0.46800)--(2.06388,0.48750)--(2.06502,0.50700)--(2.06615,0.52650)--(2.06729,0.54600)--(2.06843,0.56550)--(2.06956,0.58500)--(2.07070,0.60450)--(2.07183,0.62400)--(2.07297,0.64350)--(2.07410,0.66300)--(2.07524,0.68250)--(2.07638,0.70200)--(2.07751,0.72150)--(2.07865,0.74100)--(2.07978,0.76050)--(2.08092,0.78000)--(2.08205,0.79950)--(2.08319,0.81900)--(2.08433,0.83850)--(2.08546,0.85800)--(2.08660,0.87750)--(2.08773,0.89700)--(2.08887,0.91650)--(2.09000,0.93600)--(2.09114,0.95550)--(2.09228,0.97500)--(2.09228,0.97500)--(2.09419,1.03350)--(2.09611,1.09200)--(2.09803,1.15050)--(2.09994,1.20900)--(2.10186,1.26750)--(2.10377,1.32600)--(2.10569,1.38450)--(2.10761,1.44300)--(2.10952,1.50150)--(2.11144,1.56000)--(2.11336,1.61850)--(2.11527,1.67700)--(2.11719,1.73550)--(2.11911,1.79400)--(2.12102,1.85250)--(2.12294,1.91100)--(2.12486,1.96950)--(2.12677,2.02800)--(2.12869,2.08650)--(2.13061,2.14500)--(2.13252,2.20350)--(2.13444,2.26200)--(2.13635,2.32050)--(2.13827,2.37900)--(2.14019,2.43750)--(2.14210,2.49600)--(2.14402,2.55450)--(2.14594,2.61300)--(2.14785,2.67150)--(2.14977,2.73000)--(2.15169,2.78850)--(2.15360,2.84700)--(2.15552,2.90550)--(2.15744,2.96400)--(2.15935,3.02250)--(2.16127,3.08100)--(2.16319,3.13950)--(2.16510,3.19800)--(2.16702,3.25650)--(2.16894,3.31500)--(2.17085,3.37350)--(2.17277,3.43200)--(2.17468,3.49050)--(2.17660,3.54900)--(2.17852,3.60750)--(2.18043,3.66600)--(2.18235,3.72450)--(2.18427,3.78300)--(2.18618,3.84150)--(2.18810,3.90000)--(1.42860,3.90000)--(1.42860,3.93858)--(1.42860,3.97716)--(1.42860,4.01574)--(1.42860,4.05432)--(1.42860,4.09290)--(1.42860,4.13148)--(1.42860,4.17007)--(1.42860,4.20865)--(1.42860,4.24723)--(1.42860,4.28581)--(1.42860,4.32439)--(1.42860,4.36297)--(1.42860,4.40155)--(1.42860,4.44013)--(1.42860,4.47871)--(1.42860,4.51729)--(1.42860,4.55587)--(1.42860,4.59445)--(1.42860,4.63304)--(1.42860,4.67162)--(1.42860,4.71020)--(1.42860,4.74878)--(1.42860,4.78736)--(1.42860,4.82594)--(1.42860,4.86452)--(1.42860,4.90310)--(1.42860,4.94168)--(1.42860,4.98026)--(1.42860,5.01884)--(1.42860,5.05742)--(1.42860,5.09601)--(1.42860,5.13459)--(1.42860,5.17317)--(1.42860,5.21175)--(1.42860,5.25033)--(1.42860,5.28891)--(1.42860,5.32749)--(1.42860,5.36607)--(1.42860,5.40465)--(1.42860,5.44323)--(1.42860,5.48181)--(1.42860,5.52039)--(1.42860,5.55897)--(1.42860,5.59756)--(1.42860,5.63614)--(1.42860,5.67472)--(1.42860,5.71330)--(1.42860,5.75188)--(1.42860,5.79046)--(1.42860,5.82904)--(1.42860,5.82904)--(1.47403,5.85137)--(1.51946,5.87369)--(1.56489,5.89602)--(1.61031,5.91834)--(1.65574,5.94067)--(1.70117,5.96299)--(1.74660,5.98532)--(1.79203,6.00764)--(1.83745,6.02997)--(1.88288,6.05230)--(1.92831,6.07462)--(1.97374,6.09695)--(2.01916,6.11927)--(2.06459,6.14160)--(2.11002,6.16392)--(2.15545,6.18625)--(2.20088,6.20857)--(2.24630,6.23090)--(2.29173,6.25323)--(2.33716,6.27555)--(2.38259,6.29788)--(2.42802,6.32020)--(2.47344,6.34253)--(2.51887,6.36485)--(2.56430,6.38718)--(2.60973,6.40950)--(2.65516,6.43183)--(2.70058,6.45416)--(2.74601,6.47648)--(2.79144,6.49881)--(2.83687,6.52113)--(2.88230,6.54346)--(2.92772,6.56578)--(2.97315,6.58811)--(3.01858,6.61043)--(3.06401,6.63276)--(3.10944,6.65509)--(3.15486,6.67741)--(3.20029,6.69974)--(3.24572,6.72206)--(3.29115,6.74439)--(3.33658,6.76671)--(3.38200,6.78904)--(3.42743,6.81136)--(3.47286,6.83369)--(3.51829,6.85601)--(3.56372,6.87834)--(3.60914,6.90067)--(3.65457,6.92299)--(3.70000,6.94532);
\draw[black,line width=1.1pt] (2.00000,0.00000)--(2.00000,6.94532);
\node[above] at (2.00000,-0.22000) {$p\ (\mathrm{kPa})$};
\node[below] at (2.00000,7.06532) {$239.500$};
\fill[black!10] (6.10000,0.00000)--(6.10000,0.00000)--(6.10149,0.01950)--(6.10302,0.03900)--(6.10460,0.05850)--(6.10622,0.07800)--(6.10789,0.09750)--(6.10961,0.11700)--(6.11138,0.13650)--(6.11319,0.15600)--(6.11505,0.17550)--(6.11696,0.19500)--(6.11891,0.21450)--(6.12091,0.23400)--(6.12296,0.25350)--(6.12505,0.27300)--(6.12719,0.29250)--(6.12938,0.31200)--(6.13161,0.33150)--(6.13390,0.35100)--(6.13622,0.37050)--(6.13860,0.39000)--(6.14102,0.40950)--(6.14349,0.42900)--(6.14600,0.44850)--(6.14856,0.46800)--(6.15117,0.48750)--(6.15383,0.50700)--(6.15653,0.52650)--(6.15928,0.54600)--(6.16207,0.56550)--(6.16491,0.58500)--(6.16780,0.60450)--(6.17074,0.62400)--(6.17372,0.64350)--(6.17675,0.66300)--(6.17983,0.68250)--(6.18295,0.70200)--(6.18612,0.72150)--(6.18933,0.74100)--(6.19260,0.76050)--(6.19591,0.78000)--(6.19926,0.79950)--(6.20267,0.81900)--(6.20612,0.83850)--(6.20962,0.85800)--(6.21316,0.87750)--(6.21675,0.89700)--(6.22039,0.91650)--(6.22407,0.93600)--(6.22780,0.95550)--(6.23158,0.97500)--(6.23158,0.97500)--(6.24310,1.03350)--(6.25486,1.09200)--(6.26686,1.15050)--(6.27909,1.20900)--(6.29156,1.26750)--(6.30427,1.32600)--(6.31721,1.38450)--(6.33039,1.44300)--(6.34381,1.50150)--(6.35746,1.56000)--(6.37135,1.61850)--(6.38548,1.67700)--(6.39984,1.73550)--(6.41444,1.79400)--(6.42928,1.85250)--(6.44435,1.91100)--(6.45967,1.96950)--(6.47521,2.02800)--(6.49100,2.08650)--(6.50702,2.14500)--(6.52328,2.20350)--(6.53978,2.26200)--(6.55651,2.32050)--(6.57348,2.37900)--(6.59068,2.43750)--(6.60813,2.49600)--(6.62581,2.55450)--(6.64372,2.61300)--(6.66188,2.67150)--(6.68027,2.73000)--(6.69890,2.78850)--(6.71776,2.84700)--(6.73686,2.90550)--(6.75620,2.96400)--(6.77577,3.02250)--(6.79559,3.08100)--(6.81563,3.13950)--(6.83592,3.19800)--(6.85644,3.25650)--(6.87720,3.31500)--(6.89820,3.37350)--(6.91943,3.43200)--(6.94090,3.49050)--(6.96260,3.54900)--(6.98455,3.60750)--(7.00673,3.66600)--(7.02915,3.72450)--(7.05180,3.78300)--(7.07469,3.84150)--(7.09782,3.90000)--(7.09782,3.90000)--(7.05125,3.93858)--(7.00468,3.97716)--(6.95811,4.01574)--(6.91153,4.05432)--(6.86496,4.09290)--(6.81839,4.13148)--(6.77182,4.17007)--(6.72525,4.20865)--(6.67868,4.24723)--(6.63211,4.28581)--(6.58554,4.32439)--(6.53897,4.36297)--(6.49240,4.40155)--(6.44583,4.44013)--(6.39926,4.47871)--(6.35269,4.51729)--(6.30612,4.55587)--(6.25955,4.59445)--(6.21298,4.63304)--(6.16641,4.67162)--(6.11984,4.71020)--(6.07327,4.74878)--(6.02670,4.78736)--(5.98013,4.82594)--(5.93355,4.86452)--(5.88698,4.90310)--(5.84041,4.94168)--(5.79384,4.98026)--(5.74727,5.01884)--(5.70070,5.05742)--(5.65413,5.09601)--(5.60756,5.13459)--(5.56099,5.17317)--(5.51442,5.21175)--(5.46785,5.25033)--(5.42128,5.28891)--(5.37471,5.32749)--(5.32814,5.36607)--(5.28157,5.40465)--(5.23500,5.44323)--(5.18843,5.48181)--(5.14186,5.52039)--(5.09529,5.55897)--(5.04872,5.59756)--(5.00215,5.63614)--(4.95557,5.67472)--(4.90900,5.71330)--(4.86243,5.75188)--(4.81586,5.79046)--(4.76929,5.82904)--(4.76929,5.82904)--(4.74342,5.85137)--(4.71968,5.87369)--(4.69809,5.89602)--(4.67864,5.91834)--(4.66133,5.94067)--(4.64616,5.96299)--(4.63314,5.98532)--(4.62226,6.00764)--(4.61352,6.02997)--(4.60693,6.05230)--(4.60248,6.07462)--(4.60017,6.09695)--(4.60000,6.11927)--(4.60198,6.14160)--(4.60609,6.16392)--(4.61235,6.18625)--(4.62076,6.20857)--(4.63130,6.23090)--(4.64399,6.25323)--(4.65882,6.27555)--(4.67579,6.29788)--(4.69491,6.32020)--(4.71616,6.34253)--(4.73957,6.36485)--(4.76511,6.38718)--(4.79279,6.40950)--(4.82262,6.43183)--(4.85459,6.45416)--(4.88870,6.47648)--(4.92496,6.49881)--(4.96336,6.52113)--(5.00390,6.54346)--(5.04658,6.56578)--(5.09141,6.58811)--(5.13838,6.61043)--(5.18749,6.63276)--(5.23874,6.65509)--(5.29214,6.67741)--(5.34767,6.69974)--(5.40535,6.72206)--(5.46518,6.74439)--(5.52714,6.76671)--(5.59125,6.78904)--(5.65750,6.81136)--(5.72590,6.83369)--(5.79643,6.85601)--(5.86911,6.87834)--(5.94393,6.90067)--(6.02089,6.92299)--(6.10000,6.94532)--(6.10000,6.94532)--cycle;
\draw[edge] (6.10000,0.00000)--(6.10149,0.01950)--(6.10302,0.03900)--(6.10460,0.05850)--(6.10622,0.07800)--(6.10789,0.09750)--(6.10961,0.11700)--(6.11138,0.13650)--(6.11319,0.15600)--(6.11505,0.17550)--(6.11696,0.19500)--(6.11891,0.21450)--(6.12091,0.23400)--(6.12296,0.25350)--(6.12505,0.27300)--(6.12719,0.29250)--(6.12938,0.31200)--(6.13161,0.33150)--(6.13390,0.35100)--(6.13622,0.37050)--(6.13860,0.39000)--(6.14102,0.40950)--(6.14349,0.42900)--(6.14600,0.44850)--(6.14856,0.46800)--(6.15117,0.48750)--(6.15383,0.50700)--(6.15653,0.52650)--(6.15928,0.54600)--(6.16207,0.56550)--(6.16491,0.58500)--(6.16780,0.60450)--(6.17074,0.62400)--(6.17372,0.64350)--(6.17675,0.66300)--(6.17983,0.68250)--(6.18295,0.70200)--(6.18612,0.72150)--(6.18933,0.74100)--(6.19260,0.76050)--(6.19591,0.78000)--(6.19926,0.79950)--(6.20267,0.81900)--(6.20612,0.83850)--(6.20962,0.85800)--(6.21316,0.87750)--(6.21675,0.89700)--(6.22039,0.91650)--(6.22407,0.93600)--(6.22780,0.95550)--(6.23158,0.97500)--(6.23158,0.97500)--(6.24310,1.03350)--(6.25486,1.09200)--(6.26686,1.15050)--(6.27909,1.20900)--(6.29156,1.26750)--(6.30427,1.32600)--(6.31721,1.38450)--(6.33039,1.44300)--(6.34381,1.50150)--(6.35746,1.56000)--(6.37135,1.61850)--(6.38548,1.67700)--(6.39984,1.73550)--(6.41444,1.79400)--(6.42928,1.85250)--(6.44435,1.91100)--(6.45967,1.96950)--(6.47521,2.02800)--(6.49100,2.08650)--(6.50702,2.14500)--(6.52328,2.20350)--(6.53978,2.26200)--(6.55651,2.32050)--(6.57348,2.37900)--(6.59068,2.43750)--(6.60813,2.49600)--(6.62581,2.55450)--(6.64372,2.61300)--(6.66188,2.67150)--(6.68027,2.73000)--(6.69890,2.78850)--(6.71776,2.84700)--(6.73686,2.90550)--(6.75620,2.96400)--(6.77577,3.02250)--(6.79559,3.08100)--(6.81563,3.13950)--(6.83592,3.19800)--(6.85644,3.25650)--(6.87720,3.31500)--(6.89820,3.37350)--(6.91943,3.43200)--(6.94090,3.49050)--(6.96260,3.54900)--(6.98455,3.60750)--(7.00673,3.66600)--(7.02915,3.72450)--(7.05180,3.78300)--(7.07469,3.84150)--(7.09782,3.90000)--(7.09782,3.90000)--(7.05125,3.93858)--(7.00468,3.97716)--(6.95811,4.01574)--(6.91153,4.05432)--(6.86496,4.09290)--(6.81839,4.13148)--(6.77182,4.17007)--(6.72525,4.20865)--(6.67868,4.24723)--(6.63211,4.28581)--(6.58554,4.32439)--(6.53897,4.36297)--(6.49240,4.40155)--(6.44583,4.44013)--(6.39926,4.47871)--(6.35269,4.51729)--(6.30612,4.55587)--(6.25955,4.59445)--(6.21298,4.63304)--(6.16641,4.67162)--(6.11984,4.71020)--(6.07327,4.74878)--(6.02670,4.78736)--(5.98013,4.82594)--(5.93355,4.86452)--(5.88698,4.90310)--(5.84041,4.94168)--(5.79384,4.98026)--(5.74727,5.01884)--(5.70070,5.05742)--(5.65413,5.09601)--(5.60756,5.13459)--(5.56099,5.17317)--(5.51442,5.21175)--(5.46785,5.25033)--(5.42128,5.28891)--(5.37471,5.32749)--(5.32814,5.36607)--(5.28157,5.40465)--(5.23500,5.44323)--(5.18843,5.48181)--(5.14186,5.52039)--(5.09529,5.55897)--(5.04872,5.59756)--(5.00215,5.63614)--(4.95557,5.67472)--(4.90900,5.71330)--(4.86243,5.75188)--(4.81586,5.79046)--(4.76929,5.82904)--(4.76929,5.82904)--(4.74342,5.85137)--(4.71968,5.87369)--(4.69809,5.89602)--(4.67864,5.91834)--(4.66133,5.94067)--(4.64616,5.96299)--(4.63314,5.98532)--(4.62226,6.00764)--(4.61352,6.02997)--(4.60693,6.05230)--(4.60248,6.07462)--(4.60017,6.09695)--(4.60000,6.11927)--(4.60198,6.14160)--(4.60609,6.16392)--(4.61235,6.18625)--(4.62076,6.20857)--(4.63130,6.23090)--(4.64399,6.25323)--(4.65882,6.27555)--(4.67579,6.29788)--(4.69491,6.32020)--(4.71616,6.34253)--(4.73957,6.36485)--(4.76511,6.38718)--(4.79279,6.40950)--(4.82262,6.43183)--(4.85459,6.45416)--(4.88870,6.47648)--(4.92496,6.49881)--(4.96336,6.52113)--(5.00390,6.54346)--(5.04658,6.56578)--(5.09141,6.58811)--(5.13838,6.61043)--(5.18749,6.63276)--(5.23874,6.65509)--(5.29214,6.67741)--(5.34767,6.69974)--(5.40535,6.72206)--(5.46518,6.74439)--(5.52714,6.76671)--(5.59125,6.78904)--(5.65750,6.81136)--(5.72590,6.83369)--(5.79643,6.85601)--(5.86911,6.87834)--(5.94393,6.90067)--(6.02089,6.92299)--(6.10000,6.94532);
\draw[black,line width=1.1pt] (6.10000,0.00000)--(6.10000,6.94532);
\node[above] at (6.10000,-0.22000) {$Q\ (\mathrm{kN/m})$};
\node[below] at (6.10000,7.06532) {$0$};
\fill[black!10] (9.70000,0.00000)--(9.70000,0.00000)--(9.70001,0.01950)--(9.70006,0.03900)--(9.70013,0.05850)--(9.70023,0.07800)--(9.70036,0.09750)--(9.70053,0.11700)--(9.70072,0.13650)--(9.70095,0.15600)--(9.70122,0.17550)--(9.70152,0.19500)--(9.70185,0.21450)--(9.70223,0.23400)--(9.70264,0.25350)--(9.70309,0.27300)--(9.70358,0.29250)--(9.70411,0.31200)--(9.70468,0.33150)--(9.70530,0.35100)--(9.70596,0.37050)--(9.70666,0.39000)--(9.70740,0.40950)--(9.70820,0.42900)--(9.70904,0.44850)--(9.70992,0.46800)--(9.71086,0.48750)--(9.71185,0.50700)--(9.71288,0.52650)--(9.71397,0.54600)--(9.71511,0.56550)--(9.71630,0.58500)--(9.71754,0.60450)--(9.71884,0.62400)--(9.72020,0.64350)--(9.72161,0.66300)--(9.72308,0.68250)--(9.72461,0.70200)--(9.72619,0.72150)--(9.72784,0.74100)--(9.72954,0.76050)--(9.73131,0.78000)--(9.73314,0.79950)--(9.73504,0.81900)--(9.73700,0.83850)--(9.73902,0.85800)--(9.74111,0.87750)--(9.74327,0.89700)--(9.74550,0.91650)--(9.74779,0.93600)--(9.75015,0.95550)--(9.75259,0.97500)--(9.75259,0.97500)--(9.76032,1.03350)--(9.76870,1.09200)--(9.77776,1.15050)--(9.78749,1.20900)--(9.79793,1.26750)--(9.80907,1.32600)--(9.82093,1.38450)--(9.83353,1.44300)--(9.84688,1.50150)--(9.86099,1.56000)--(9.87587,1.61850)--(9.89154,1.67700)--(9.90802,1.73550)--(9.92531,1.79400)--(9.94343,1.85250)--(9.96239,1.91100)--(9.98220,1.96950)--(10.00289,2.02800)--(10.02446,2.08650)--(10.04692,2.14500)--(10.07029,2.20350)--(10.09458,2.26200)--(10.11981,2.32050)--(10.14599,2.37900)--(10.17313,2.43750)--(10.20124,2.49600)--(10.23035,2.55450)--(10.26045,2.61300)--(10.29157,2.67150)--(10.32372,2.73000)--(10.35691,2.78850)--(10.39116,2.84700)--(10.42648,2.90550)--(10.46287,2.96400)--(10.50037,3.02250)--(10.53897,3.08100)--(10.57869,3.13950)--(10.61955,3.19800)--(10.66156,3.25650)--(10.70473,3.31500)--(10.74907,3.37350)--(10.79460,3.43200)--(10.84134,3.49050)--(10.88929,3.54900)--(10.93847,3.60750)--(10.98889,3.66600)--(11.04057,3.72450)--(11.09352,3.78300)--(11.14774,3.84150)--(11.20327,3.90000)--(11.20327,3.90000)--(11.23945,3.93858)--(11.27390,3.97716)--(11.30663,4.01574)--(11.33762,4.05432)--(11.36689,4.09290)--(11.39443,4.13148)--(11.42024,4.17007)--(11.44432,4.20865)--(11.46667,4.24723)--(11.48729,4.28581)--(11.50618,4.32439)--(11.52334,4.36297)--(11.53878,4.40155)--(11.55248,4.44013)--(11.56446,4.47871)--(11.57470,4.51729)--(11.58322,4.55587)--(11.59001,4.59445)--(11.59507,4.63304)--(11.59840,4.67162)--(11.60000,4.71020)--(11.59987,4.74878)--(11.59801,4.78736)--(11.59443,4.82594)--(11.58911,4.86452)--(11.58207,4.90310)--(11.57330,4.94168)--(11.56279,4.98026)--(11.55056,5.01884)--(11.53660,5.05742)--(11.52091,5.09601)--(11.50349,5.13459)--(11.48434,5.17317)--(11.46347,5.21175)--(11.44086,5.25033)--(11.41652,5.28891)--(11.39046,5.32749)--(11.36267,5.36607)--(11.33314,5.40465)--(11.30189,5.44323)--(11.26891,5.48181)--(11.23420,5.52039)--(11.19776,5.55897)--(11.15959,5.59756)--(11.11969,5.63614)--(11.07807,5.67472)--(11.03471,5.71330)--(10.98963,5.75188)--(10.94281,5.79046)--(10.89427,5.82904)--(10.89427,5.82904)--(10.86540,5.85137)--(10.83599,5.87369)--(10.80610,5.89602)--(10.77577,5.91834)--(10.74504,5.94067)--(10.71396,5.96299)--(10.68258,5.98532)--(10.65095,6.00764)--(10.61910,6.02997)--(10.58709,6.05230)--(10.55496,6.07462)--(10.52275,6.09695)--(10.49052,6.11927)--(10.45831,6.14160)--(10.42617,6.16392)--(10.39413,6.18625)--(10.36226,6.20857)--(10.33059,6.23090)--(10.29916,6.25323)--(10.26804,6.27555)--(10.23725,6.29788)--(10.20685,6.32020)--(10.17689,6.34253)--(10.14740,6.36485)--(10.11844,6.38718)--(10.09006,6.40950)--(10.06229,6.43183)--(10.03518,6.45416)--(10.00879,6.47648)--(9.98315,6.49881)--(9.95831,6.52113)--(9.93432,6.54346)--(9.91123,6.56578)--(9.88907,6.58811)--(9.86790,6.61043)--(9.84777,6.63276)--(9.82871,6.65509)--(9.81077,6.67741)--(9.79401,6.69974)--(9.77846,6.72206)--(9.76417,6.74439)--(9.75120,6.76671)--(9.73957,6.78904)--(9.72935,6.81136)--(9.72057,6.83369)--(9.71329,6.85601)--(9.70754,6.87834)--(9.70338,6.90067)--(9.70085,6.92299)--(9.70000,6.94532)--(9.70000,6.94532)--cycle;
\draw[edge] (9.70000,0.00000)--(9.70001,0.01950)--(9.70006,0.03900)--(9.70013,0.05850)--(9.70023,0.07800)--(9.70036,0.09750)--(9.70053,0.11700)--(9.70072,0.13650)--(9.70095,0.15600)--(9.70122,0.17550)--(9.70152,0.19500)--(9.70185,0.21450)--(9.70223,0.23400)--(9.70264,0.25350)--(9.70309,0.27300)--(9.70358,0.29250)--(9.70411,0.31200)--(9.70468,0.33150)--(9.70530,0.35100)--(9.70596,0.37050)--(9.70666,0.39000)--(9.70740,0.40950)--(9.70820,0.42900)--(9.70904,0.44850)--(9.70992,0.46800)--(9.71086,0.48750)--(9.71185,0.50700)--(9.71288,0.52650)--(9.71397,0.54600)--(9.71511,0.56550)--(9.71630,0.58500)--(9.71754,0.60450)--(9.71884,0.62400)--(9.72020,0.64350)--(9.72161,0.66300)--(9.72308,0.68250)--(9.72461,0.70200)--(9.72619,0.72150)--(9.72784,0.74100)--(9.72954,0.76050)--(9.73131,0.78000)--(9.73314,0.79950)--(9.73504,0.81900)--(9.73700,0.83850)--(9.73902,0.85800)--(9.74111,0.87750)--(9.74327,0.89700)--(9.74550,0.91650)--(9.74779,0.93600)--(9.75015,0.95550)--(9.75259,0.97500)--(9.75259,0.97500)--(9.76032,1.03350)--(9.76870,1.09200)--(9.77776,1.15050)--(9.78749,1.20900)--(9.79793,1.26750)--(9.80907,1.32600)--(9.82093,1.38450)--(9.83353,1.44300)--(9.84688,1.50150)--(9.86099,1.56000)--(9.87587,1.61850)--(9.89154,1.67700)--(9.90802,1.73550)--(9.92531,1.79400)--(9.94343,1.85250)--(9.96239,1.91100)--(9.98220,1.96950)--(10.00289,2.02800)--(10.02446,2.08650)--(10.04692,2.14500)--(10.07029,2.20350)--(10.09458,2.26200)--(10.11981,2.32050)--(10.14599,2.37900)--(10.17313,2.43750)--(10.20124,2.49600)--(10.23035,2.55450)--(10.26045,2.61300)--(10.29157,2.67150)--(10.32372,2.73000)--(10.35691,2.78850)--(10.39116,2.84700)--(10.42648,2.90550)--(10.46287,2.96400)--(10.50037,3.02250)--(10.53897,3.08100)--(10.57869,3.13950)--(10.61955,3.19800)--(10.66156,3.25650)--(10.70473,3.31500)--(10.74907,3.37350)--(10.79460,3.43200)--(10.84134,3.49050)--(10.88929,3.54900)--(10.93847,3.60750)--(10.98889,3.66600)--(11.04057,3.72450)--(11.09352,3.78300)--(11.14774,3.84150)--(11.20327,3.90000)--(11.20327,3.90000)--(11.23945,3.93858)--(11.27390,3.97716)--(11.30663,4.01574)--(11.33762,4.05432)--(11.36689,4.09290)--(11.39443,4.13148)--(11.42024,4.17007)--(11.44432,4.20865)--(11.46667,4.24723)--(11.48729,4.28581)--(11.50618,4.32439)--(11.52334,4.36297)--(11.53878,4.40155)--(11.55248,4.44013)--(11.56446,4.47871)--(11.57470,4.51729)--(11.58322,4.55587)--(11.59001,4.59445)--(11.59507,4.63304)--(11.59840,4.67162)--(11.60000,4.71020)--(11.59987,4.74878)--(11.59801,4.78736)--(11.59443,4.82594)--(11.58911,4.86452)--(11.58207,4.90310)--(11.57330,4.94168)--(11.56279,4.98026)--(11.55056,5.01884)--(11.53660,5.05742)--(11.52091,5.09601)--(11.50349,5.13459)--(11.48434,5.17317)--(11.46347,5.21175)--(11.44086,5.25033)--(11.41652,5.28891)--(11.39046,5.32749)--(11.36267,5.36607)--(11.33314,5.40465)--(11.30189,5.44323)--(11.26891,5.48181)--(11.23420,5.52039)--(11.19776,5.55897)--(11.15959,5.59756)--(11.11969,5.63614)--(11.07807,5.67472)--(11.03471,5.71330)--(10.98963,5.75188)--(10.94281,5.79046)--(10.89427,5.82904)--(10.89427,5.82904)--(10.86540,5.85137)--(10.83599,5.87369)--(10.80610,5.89602)--(10.77577,5.91834)--(10.74504,5.94067)--(10.71396,5.96299)--(10.68258,5.98532)--(10.65095,6.00764)--(10.61910,6.02997)--(10.58709,6.05230)--(10.55496,6.07462)--(10.52275,6.09695)--(10.49052,6.11927)--(10.45831,6.14160)--(10.42617,6.16392)--(10.39413,6.18625)--(10.36226,6.20857)--(10.33059,6.23090)--(10.29916,6.25323)--(10.26804,6.27555)--(10.23725,6.29788)--(10.20685,6.32020)--(10.17689,6.34253)--(10.14740,6.36485)--(10.11844,6.38718)--(10.09006,6.40950)--(10.06229,6.43183)--(10.03518,6.45416)--(10.00879,6.47648)--(9.98315,6.49881)--(9.95831,6.52113)--(9.93432,6.54346)--(9.91123,6.56578)--(9.88907,6.58811)--(9.86790,6.61043)--(9.84777,6.63276)--(9.82871,6.65509)--(9.81077,6.67741)--(9.79401,6.69974)--(9.77846,6.72206)--(9.76417,6.74439)--(9.75120,6.76671)--(9.73957,6.78904)--(9.72935,6.81136)--(9.72057,6.83369)--(9.71329,6.85601)--(9.70754,6.87834)--(9.70338,6.90067)--(9.70085,6.92299)--(9.70000,6.94532);
\draw[black,line width=1.1pt] (9.70000,0.00000)--(9.70000,6.94532);
\node[above] at (9.70000,-0.22000) {$M\ (\mathrm{kNm/m})$};
\node[below] at (9.70000,7.06532) {$0$};
\node[left,fill=white,inner sep=1pt,font=\small] at (1.42860,3.90000) {$-80.500$};
\node[right,fill=white,inner sep=1pt,font=\small] at (7.09782,3.90000) {$102.375$};
\node[right,fill=white,inner sep=1pt,font=\small] at (6.10000,4.72663) {$Q=0$};
\node[right,fill=white,inner sep=1pt,font=\small] at (11.60016,4.72663) {$311.660$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-2pt,yshift=-2pt]current bounding box.south west) rectangle ([xshift=2pt,yshift=2pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 2.16.** *Biểu đồ áp lực và nội lực của tường cừ. Từ trái sang phải: áp lực ròng $p$ (kPa); lực cắt $Q$ (kN/m); mômen uốn $M$ (kNm/m). Các biểu đồ dùng chung trục chiều sâu (m); vị trí $Q=0$ xác định mômen cực đại, $Q=M=0$ tại mũi cừ lý thuyết.*

#### Bước 6. Thiết kế tiết diện BTCT

$$\boxed{h_0=0.9h}$$

$$h_0=0.9\times600=\boxed{540\,\mathrm{mm}}$$

**Tính gần đúng:**

$$\boxed{A_s\approx\frac{|M_{max}|}{0.9R_s h_0}}$$

$$A_s\approx\frac{311.660\times10^6}{0.9\times270\times540}=\boxed{2375.09\,\mathrm{mm^2/m}}$$

**Tính theo tiết diện chịu uốn đơn:**

$$\boxed{A_0=\frac{|M_{max}|}{R_b b h_0^2}}$$

$$A_0=\frac{311.660\times10^6}{12\times1000\times540^2}=\boxed{0.089066}$$

$$\boxed{\alpha=1-\sqrt{1-2A_0}}$$

$$\alpha=1-\sqrt{1-2\times0.089066}=\boxed{0.093431}$$

$$\boxed{A_s=\frac{\alpha R_b b h_0}{R_s}}$$

$$A_s=\frac{0.093431\times12\times1000\times540}{270}=\boxed{2242.33\,\mathrm{mm^2/m}}$$

**Bố trí cốt thép** (chọn $\phi16$, lấy số thanh đáp ứng cả hai cách tính):

$$\boxed{A_\phi=\frac{\pi\phi^2}{4}}$$

$$A_\phi=\frac{\pi\times16^2}{4}=201.062\,\mathrm{mm^2}$$

$$\boxed{A_{s,bt}=n A_\phi}$$

$$A_{s,bt}=12\times201.062=\boxed{2412.74\,\mathrm{mm^2/m}}$$

Chọn **12 thanh $\phi16$/m**. Diện tích bố trí lớn hơn diện tích yêu cầu. Kiểm tra cấu tạo, lớp bảo vệ, cốt thép tối thiểu và chịu cắt nếu đề yêu cầu.

**Nếu đề yêu cầu cừ thép thay cho BTCT (★ giả sử $[\sigma]=210$ MPa):**

$$\boxed{W_{yc}=\frac{1000|M_{max}|}{[\sigma]}}$$

$$W_{yc}=\frac{1000\times311.660}{210}=\boxed{1484.09\,\mathrm{cm^3/m}}$$

Tra catalogue chọn $W\ge W_{yc}$; không giả định một mã cừ khi chưa có bảng tra.


## III. Thiết kế và kiểm tra theo hệ số an toàn

**Bảng 2.13.** *Các yêu cầu thiết kế và cách sử dụng hệ số an toàn.*

| Mục đích | Công thức/cách sử dụng |
|---|---|
| Bài cân bằng 20 | $HSAT=1$, dùng $c$ và $q_0$ trong $4c\pm q_0$ |
| Chiết giảm áp lực bị động | $K_p^*=K_p/HSAT$ nếu đề chỉ định. Không đưa $K_p$ của cát vào sức kháng sét |
| Gia tăng chiều sâu | $D_{tk}=HSAT_DD_{lt}$ |
| Kiểm tra chiều sâu đã cho | $HSAT_D=D_{thuc}/D_{lt}$ |
| Dự trữ chịu uốn | $HSAT_M=M_{tk}/\lvert M_{max}\rvert$ nếu đề yêu cầu riêng |

**Lực dính và HSAT:**

Công thức $c^*$ (chỉ sử dụng khi đề quy định):

$$\boxed{c^*=\frac{c(K_p-1)}{HSAT}}$$

Trong sơ đồ sét không thoát nước, dùng $c$ trực tiếp trong $\sigma_6=4c-q_0$, $\sigma_7=4c+q_0$ và phương trình bậc hai. Không tự thay $c^*$ vào phương trình này. $K_p$ của lớp cát không phải hệ số của sét.

**Bảng 2.14.** *Sử dụng hệ số an toàn theo điều kiện đề bài.*

| Điều kiện đề bài | Cách sử dụng |
|---|---|
| Không cho HSAT hoặc HSAT = 1 | Dùng $c$ nguyên bản trong công thức của Dạng 02 |
| HSAT khác 1 dùng để giảm áp lực bị động | Tính $K_p^*=K_p/HSAT$ cho sơ đồ có sử dụng sức kháng bị động tương ứng; không tự đưa hệ số cát vào công thức sét |
| Đề quy định giảm lực dính | Dùng lực dính thiết kế theo định nghĩa đề, ví dụ $c_{tk}=c/HSAT$ nếu đề quy định như vậy |
| Đề yêu cầu tính $c^*$ | Tính theo định nghĩa đề; chỉ thay vào công thức nếu sơ đồ tính quy định |
| HSAT gia tăng chiều sâu hoặc chịu uốn | Áp dụng đúng công thức chiều sâu hoặc tiết diện, không tự giảm thêm $c$ |

**Không mặc định hiệu chỉnh đồng thời $K_p$ và $c$ khi HSAT khác 1.**

### 1. Thiết kế hoặc kiểm tra chiều sâu chôn cừ

$$\boxed{D_{tk}=HSAT_D D_{lt}}$$

Ví dụ 2.1 với $D_{lt}=3.287611$ m. Nếu yêu cầu hệ số gia tăng 1.3:

$$D_{tk}=1.3\times3.287611=\boxed{4.274\,\mathrm m}$$

Nếu cho $D_{thuc}=4.5$ m:

$$\boxed{HSAT_{D,thuc}=\frac{D_{thuc}}{D_{lt}}}$$

$$HSAT_{D,thuc}=\frac{4.5}{3.287611}=\boxed{1.369}>1.3$$

### 2. HSAT chịu uốn

Ví dụ cho phương án cừ thép của Ví dụ 2.1, giả sử $W=1100\,\mathrm{cm^3/m}$ và $[\sigma]=210$ MPa.

$$\boxed{M_{tk}=\frac{W[\sigma]}{1000}}$$

$$M_{tk}=\frac{1100\times210}{1000}=231\,\mathrm{kNm/m}$$

$$\boxed{HSAT_M=\frac{M_{tk}}{|M_{max}|}}$$

$$HSAT_M=\frac{231}{183.987}=\boxed{1.255}$$

Nếu đề yêu cầu HSAT chịu uốn 1.25, tiết diện giả định đạt điều kiện này. Không đồng nhất hệ số với phương pháp Rowe hoặc HSAT chống lật.
