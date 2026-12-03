---
title: "Đề kiểm tra cuối học kỳ I – Toán 11 – Đề 3"
tags: [toan-11, de-thi, hoc-ky-1]
cssclasses: [hki-exam]
---

# ĐỀ KIỂM TRA CUỐI HỌC KỲ I – TOÁN 11

**Mã đề: 03**  
**Thời gian làm bài:** 90 phút (không kể thời gian phát đề)  
**Tổng điểm:** 10,0

Họ và tên: ..................................................................... Lớp: .....................


## PHẦN I. TRẮC NGHIỆM NHIỀU PHƯƠNG ÁN (3,0 điểm)

Thí sinh trả lời từ câu 1 đến câu 12. Mỗi câu chỉ chọn một phương án đúng (0,25 điểm/câu).

**Câu 1.** Số đo radian của góc $225^\circ$ là

| **A.** $\dfrac{3\pi}{4}$ | **B.** $\dfrac{7\pi}{4}$ | **C.** $\dfrac{5\pi}{4}$ | **D.** $\dfrac{4\pi}{5}$ |
| :--- | :--- | :--- | :--- |

**Câu 2.** Cho $\sin x=\dfrac{2}{3}$. Giá trị của $\cos 2x$ bằng

| **A.** $\dfrac19$ | **B.** $-\dfrac19$ | **C.** $\dfrac59$ | **D.** $\dfrac89$ |
| :--- | :--- | :--- | :--- |

**Câu 3.** Hàm số nào sau đây là hàm số lẻ?

| **A.** $y=\sin x+\cos x$ | **B.** $y=\cos x$ |
| :--- | :--- |
| **C.** $y=\sin^2x$ | **D.** $y=\sin 2x$ |

**Câu 4.** Cho dãy số $(u_n)$ xác định bởi $u_1=2$, $u_{n+1}=2u_n-1$ với $n\ge1$. Số hạng $u_4$ bằng

| **A.** $7$ | **B.** $9$ | **C.** $11$ | **D.** $15$ |
| :--- | :--- | :--- | :--- |

**Câu 5.** Cho dãy số $(u_n)$ có $u_n=7-3n$, $n\in\mathbb N^*$. Dãy số này là một cấp số cộng có công sai bằng

| **A.** $3$ | **B.** $7$ | **C.** $-3$ | **D.** $4$ |
| :--- | :--- | :--- | :--- |

**Câu 6.** Cho cấp số nhân có $u_1=2$ và công bội $q=-3$. Giá trị của $u_4$ bằng

| **A.** $54$ | **B.** $-54$ | **C.** $18$ | **D.** $-18$ |
| :--- | :--- | :--- | :--- |

**Câu 7.** Cho hình chóp $S.ABCDE$ có đáy là ngũ giác lồi. Hình chóp này có bao nhiêu mặt (kể cả mặt đáy)?

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\begin{tikzpicture}[line cap=round,line join=round,font=\Large,text=black,scale=1.12,
edge/.style={draw=black!90,line width=1.05pt},
hidden/.style={edge,dash pattern=on 4pt off 3pt}]
\coordinate (A) at (-2.8,0);
\coordinate (B) at (0.3,-1.0);
\coordinate (C) at (2.8,0);
\coordinate (D) at (1.15,1.25);
\coordinate (E) at (-1.2,1.25);
\coordinate (S) at (-0.35,4.4);
\draw[hidden] (A)--(E)--(D)--(C) (S)--(E) (S)--(D);
\draw[edge] (S)--(A)--(B)--(C)--(S) (S)--(B);
\foreach \p/\pos in {A/below left,B/below,C/below right,D/right,E/left,S/above} {\fill[black] (\p) circle[radius=1.8pt] node[\pos=4pt] {$\p$};}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

| **A.** $5$ | **B.** $10$ | **C.** $11$ | **D.** $6$ |
| :--- | :--- | :--- | :--- |

**Câu 8.** Cho hình chóp $S.ABC$. Gọi $M$ là trung điểm của $SB$. Qua phép chiếu song song lên mặt phẳng $(ABC)$ theo phương $SA$, ảnh của $M$ là điểm nào sau đây?

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\begin{tikzpicture}[line cap=round,line join=round,font=\Large,text=black,scale=1.12,
edge/.style={draw=black!90,line width=1.05pt},
hidden/.style={edge,dash pattern=on 4pt off 3pt}]
\coordinate (A) at (-2.9,0);
\coordinate (B) at (1.4,-0.75);
\coordinate (C) at (3.25,1.05);
\coordinate (S) at (-0.9,4.0);
\coordinate (M) at (0.25,1.625);
\draw[hidden] (A)--(C);
\draw[edge] (S)--(A)--(B)--(C)--(S) (S)--(B);
\foreach \p/\pos in {A/below left,B/below,C/right,S/above} {\fill[black] (\p) circle[radius=1.8pt] node[\pos=4pt] {$\p$};}
\fill[mainblue] (M) circle[radius=2.2pt] node[right=5pt,text=black] {$M$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

| **A.** Trung điểm của $AB$. | **B.** Trung điểm của $AC$. |
| :--- | :--- |
| **C.** Trung điểm của $BC$. | **D.** Điểm $A$. |

**Câu 9.** Cho hình hộp $ABCD.A' B' C' D'$. Đường thẳng $AB'$ song song với mặt phẳng nào sau đây?

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.35,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.4pt},aux/.style={draw=auxred,line width=1.3pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\coordinate (A) at (0,0); \coordinate (B) at (3.7,0); \coordinate (C) at (5,1.25); \coordinate (D) at (1.3,1.25);
\coordinate (Ap) at (0,2.8); \coordinate (Bp) at (3.7,2.8); \coordinate (Cp) at (5,4.05); \coordinate (Dp) at (1.3,4.05);
\draw[hidden] (A)--(D)--(C) (D)--(Dp);
\draw[edge] (A)--(B)--(C)--(Cp)--(Bp)--(Ap)--(A) (B)--(Bp) (Ap)--(Dp)--(Cp);
\foreach \p/\lab/\pos in {A/A/below left,B/B/below right,C/C/right,D/D/left,Ap/A'/left,Bp/B'/below right,Cp/C'/right,Dp/D'/above}{\fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\lab$};}
\draw[main] (A)--(Bp);
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

| **A.** $(ABB' A')$ | **B.** $(ABCD)$ |
| :--- | :--- |
| **C.** $(DCC' D')$ | **D.** $(BCC' B')$ |

**Câu 10.** Giá trị của giới hạn $\displaystyle\lim_{n\to+\infty}\frac{\sqrt{9n^2+2n}}{n}$ bằng

| **A.** $0$ | **B.** $9$ | **C.** $+\infty$ | **D.** $3$ |
| :--- | :--- | :--- | :--- |

**Câu 11.** Giá trị của giới hạn $\displaystyle\lim_{x\to-1^-}\frac{|x+1|}{x+1}$ bằng

| **A.** $1$ | **B.** $-1$ | **C.** $0$ | **D.** $-\infty$ |
| :--- | :--- | :--- | :--- |

**Câu 12.** Hàm số $y=\dfrac{1}{x^2-4}$ không xác định tại bao nhiêu giá trị thực của $x$?

| **A.** $2$ | **B.** $0$ | **C.** $1$ | **D.** $4$ |
| :--- | :--- | :--- | :--- |

## PHẦN II. TRẮC NGHIỆM ĐÚNG/SAI (2,0 điểm)

Thí sinh trả lời câu 1 và câu 2. Trong mỗi ý a), b), c), d), chọn Đúng hoặc Sai. Mỗi câu tối đa 1,0 điểm.

**Câu 1.** Cho hình hộp $ABCD.A' B' C' D'$. Gọi $O,O'$ lần lượt là giao điểm hai đường chéo của đáy $ABCD$ và đáy $A' B' C' D'$; $P$ là trung điểm của $AA'$.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.35,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.4pt},aux/.style={draw=auxred,line width=1.3pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\coordinate (A) at (0,0); \coordinate (B) at (3.7,0); \coordinate (C) at (5,1.25); \coordinate (D) at (1.3,1.25);
\coordinate (Ap) at (0,2.8); \coordinate (Bp) at (3.7,2.8); \coordinate (Cp) at (5,4.05); \coordinate (Dp) at (1.3,4.05);
\draw[hidden] (A)--(D)--(C) (D)--(Dp);
\draw[edge] (A)--(B)--(C)--(Cp)--(Bp)--(Ap)--(A) (B)--(Bp) (Ap)--(Dp)--(Cp);
\foreach \p/\lab/\pos in {A/A/below left,B/B/below right,C/C/right,D/D/left,Ap/A'/left,Bp/B'/below right,Cp/C'/right,Dp/D'/above}{\fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\lab$};}
\coordinate (O) at (2.5,.625); \coordinate (Op) at (2.5,3.425); \coordinate (P) at (0,1.4);
\draw[hidden] (A)--(C) (B)--(D);
\draw[guide] (Ap)--(Cp) (Bp)--(Dp);
\fill[mainblue] (O) circle[radius=2pt] node[below=5pt,text=black] {$O$};
\fill[mainblue] (Op) circle[radius=2pt] node[above=5pt,text=black] {$O'$};
\fill[mainblue] (P) circle[radius=2pt] node[left=5pt,text=black] {$P$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

Xét tính đúng sai của các khẳng định sau:

- a) $OO'\parallel AA'$.
- b) $OP\parallel(A' B' C' D')$.
- c) $OO'\subset(AA' C')$.
- d) $(BOP)\parallel(D' O' C')$.

**Câu 2.** Cho hai dãy số $(u_n)$ và $(v_n)$ xác định bởi

$$
u_n=\frac{3n-2}{n+4},\qquad v_n=\left(\frac12\right)^n,\qquad n\ge1.
$$

Xét tính đúng sai của các khẳng định sau:

- a) $\displaystyle\lim_{n\to+\infty}u_n=3$.
- b) $\displaystyle\lim_{n\to+\infty}(u_n+v_n)=3$.
- c) $\displaystyle\lim_{n\to+\infty}\frac1{u_n-3}=+\infty$.
- d) Tổng $v_1+v_2+\cdots+v_n+\cdots$ bằng $2$.

## PHẦN III. TRẮC NGHIỆM TRẢ LỜI NGẮN (2,0 điểm)

Thí sinh trả lời từ câu 1 đến câu 4. Mỗi câu đúng được 0,50 điểm.

**Câu 1.** Một bánh xe đạp có bán kính $0{,}35$ m lăn không trượt trên đường thẳng. Sau đúng $120$ vòng quay, xe đi được bao nhiêu mét? (Làm tròn đến hàng đơn vị.)

**Trả lời:** ....................

**Câu 2.** Một cơ sở sản xuất thu được $100$ kg sản phẩm trong tháng đầu tiên. Từ tháng thứ hai, sản lượng mỗi tháng tăng $20\%$ so với tháng ngay trước. Tính tổng sản lượng của bốn tháng đầu tiên (đơn vị kg).

**Trả lời:** ....................

**Câu 3.** Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành và $AD=12\,\mathrm{cm}$. Gọi $G,H$ lần lượt là trọng tâm của hai tam giác $SAB$ và $SCD$. Tính độ dài $GH$ (đơn vị cm).

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.35,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.4pt},aux/.style={draw=auxred,line width=1.3pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\coordinate (A) at (0,0); \coordinate (B) at (3.8,0); \coordinate (D) at (1.35,1.45); \coordinate (C) at (5.15,1.45); \coordinate (S) at (1.55,4.1);
\draw[hidden] (A)--(D)--(C) (S)--(D);
\draw[edge] (S)--(A)--(B)--(C)--(S) (S)--(B);
\coordinate (G) at (1.783333,1.366667); \coordinate (H) at (2.683333,2.333333);
\foreach \p/\pos in {A/below left,B/below right,C/right,D/left,S/above}{\fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\p$};}
\fill[mainblue] (G) circle[radius=2pt] node[below=5pt,text=black] {$G$};
\fill[mainblue] (H) circle[radius=2pt] node[right=5pt,text=black] {$H$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Trả lời:** ....................

**Câu 4.** Tính giới hạn

$$
L=\lim_{n\to+\infty}\left(\frac1{1\cdot3}+\frac1{2\cdot4}+\cdots+\frac1{n(n+2)}\right).
$$

Viết kết quả dưới dạng số thập phân.

**Trả lời:** ....................

## PHẦN IV. TỰ LUẬN (3,0 điểm)

Trình bày lập luận và các bước giải. Mỗi câu 0,75 điểm.

**Câu 1.** Giải phương trình

$$
\sin 3x=\cos x.
$$

**Câu 2.** Cho cấp số cộng $(u_n)$ có $S_8=100$ và $u_8=23$. Tìm số hạng đầu $u_1$, công sai $d$ và tính $S_{12}$.

**Câu 3.** Cho tứ diện $ABCD$. Gọi $M,N,P$ lần lượt là trung điểm của $AB,AC,BD$.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.35,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.4pt},aux/.style={draw=auxred,line width=1.3pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\coordinate (A) at (.95,3.7); \coordinate (B) at (0,0); \coordinate (C) at (3.8,0); \coordinate (D) at (4.8,1.25);
\draw[edge] (A)--(B)--(C)--(D)--cycle (A)--(C);
\draw[hidden] (B)--(D);
\coordinate (M) at (.475,1.85); \coordinate (N) at (2.375,1.85); \coordinate (P) at (2.4,.625);
\draw[main] (M)--(N); \draw[main,dashed] (M)--(P);
\foreach \p/\pos in {A/above,B/below left,C/below right,D/right}{\fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\p$};}
\foreach \p/\pos in {M/left,N/above right,P/below}{\fill[mainblue] (\p) circle[radius=2pt] node[\pos=4pt,text=black] {$\p$};}
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

- a) Xác định giao tuyến của hai mặt phẳng $(MNP)$ và $(ACD)$.
- b) Gọi $Q$ là giao điểm của mặt phẳng $(MNP)$ với cạnh $CD$. Chứng minh thiết diện $MNQP$ là hình bình hành.

**Câu 4.**

- a) Tính $\displaystyle\lim_{x\to+\infty}(\sqrt{x^2+6x}-x)$.
- b) Tìm tất cả giá trị thực của tham số $m$ để hàm số sau liên tục tại $x=0$:

$$
f(x)=\begin{cases}
x+m^2-3m+4, & x\le0,\\[4pt]
\dfrac{\sqrt{1+4x}-1}{x}, & x>0.
\end{cases}
$$

**HẾT**
