---
title: "Đề kiểm tra cuối học kỳ I – Toán 11 – Đề 2"
tags: [toan-11, de-thi, hoc-ky-1]
cssclasses: [hki-exam]
---

# ĐỀ KIỂM TRA CUỐI HỌC KỲ I – TOÁN 11

**Mã đề: 02**  
**Thời gian làm bài:** 90 phút (không kể thời gian phát đề)  
**Tổng điểm:** 10,0

Họ và tên: ..................................................................... Lớp: .....................


## PHẦN I. TRẮC NGHIỆM NHIỀU PHƯƠNG ÁN (3,0 điểm)

Thí sinh trả lời từ câu 1 đến câu 12. Mỗi câu chỉ chọn một phương án đúng (0,25 điểm/câu).

**Câu 1.** Giá trị chính xác của $\cos 75^\circ$ bằng

| **A.** $\dfrac{\sqrt{6}+\sqrt{2}}{4}$ | **B.** $\dfrac{\sqrt{6}-\sqrt{2}}{4}$ |
| :--- | :--- |
| **C.** $\dfrac{\sqrt{3}-1}{2}$ | **D.** $\dfrac{\sqrt{2}}{2}$ |

**Câu 2.** Tập xác định của hàm số $y=\tan\left(2x+\dfrac{\pi}{6}\right)$ là tập các số thực $x$ thỏa mãn điều kiện nào sau đây? ($k\in\mathbb Z$)

| **A.** $x\ne\dfrac{\pi}{3}+k\pi$ | **B.** $x\ne\dfrac{\pi}{6}+k\pi$ |
| :--- | :--- |
| **C.** $x\ne-\dfrac{\pi}{12}+\dfrac{k\pi}{2}$ | **D.** $x\ne\dfrac{\pi}{6}+\dfrac{k\pi}{2}$ |

**Câu 3.** Giá trị lớn nhất của hàm số $y=2-3\sin x$ là

| **A.** $5$ | **B.** $2$ | **C.** $3$ | **D.** $-1$ |
| :--- | :--- | :--- | :--- |

**Câu 4.** Cho dãy số $(u_n)$ với $u_n=\dfrac{n}{n+1}$, $n\in\mathbb N^*$. Khẳng định nào sau đây đúng?

| **A.** Dãy giảm, bị chặn. | **B.** Dãy tăng, không bị chặn. |
| :--- | :--- |
| **C.** Dãy tăng, bị chặn. | **D.** Dãy không đổi. |

**Câu 5.** Ba số $2,m,14$ theo thứ tự lập thành một cấp số cộng. Giá trị của $m$ bằng

| **A.** $8$ | **B.** $6$ | **C.** $12$ | **D.** $16$ |
| :--- | :--- | :--- | :--- |

**Câu 6.** Tổng $3+6+12+24+48+96$ bằng

| **A.** $96$ | **B.** $189$ | **C.** $186$ | **D.** $192$ |
| :--- | :--- | :--- | :--- |

**Câu 7.** Cho hình lăng trụ tam giác $ABC.A'B'C'$. Đường thẳng nào sau đây song song với $BC$?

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
\coordinate (A) at (0,0); \coordinate (B) at (3.8,0); \coordinate (C) at (5.0,1.2);
\coordinate (Ap) at (.45,2.65); \coordinate (Bp) at (4.25,2.65); \coordinate (Cp) at (5.45,3.85);
\draw[edge] (A)--(B)--(C)--(Cp)--(Ap)--(A);
\draw[edge] (B)--(Bp) (Ap)--(Bp)--(Cp);
\draw[hidden] (A)--(C);

\foreach \p/\lab/\pos in {A/A/below left,B/B/below right,C/C/right,Ap/A'/left,Bp/B'/right,Cp/C'/above}{
  \fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\lab$};
}
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

| **A.** $AC$ | **B.** $A'B'$ | **C.** $AA'$ | **D.** $B'C'$ |
| :--- | :--- | :--- | :--- |

**Câu 8.** Cho tứ diện $ABCD$. Gọi $M,N$ lần lượt là trung điểm của $AB$ và $CD$. Giao tuyến của hai mặt phẳng $(MCD)$ và $(NAB)$ là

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
\foreach \p/\pos in {A/above,B/below left,C/below right,D/right}{\fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\p$};}

\coordinate (M) at (.475,1.85); \coordinate (N) at (4.3,.625);
\fill[mainblue] (M) circle[radius=2pt] node[left=4pt,text=black] {$M$};
\fill[mainblue] (N) circle[radius=2pt] node[right=4pt,text=black] {$N$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

| **A.** $AB$ | **B.** $CD$ | **C.** $MN$ | **D.** $AD$ |
| :--- | :--- | :--- | :--- |

**Câu 9.** Cho hình chóp $S.ABCD$ có đáy là hình thang với $AB\parallel CD$ ($AB>CD$). Giao tuyến của $(SAB)$ và $(SCD)$ là đường thẳng nào sau đây?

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
\coordinate (A) at (0,0); \coordinate (B) at (4.4,0); \coordinate (D) at (1.25,1.45); \coordinate (C) at (3.45,1.45); \coordinate (S) at (.8,4.05);
\draw[edge] (S)--(A)--(B)--(C)--(S) (S)--(B);
\draw[hidden] (A)--(D)--(C) (S)--(D);
\foreach \p/\pos in {A/below left,B/below right,C/right,D/above right,S/above}{\fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\p$};}
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

| **A.** Đường thẳng $SA$. | **B.** Đường thẳng $CD$. |
| :--- | :--- |
| **C.** Đường thẳng qua $S$ song song với $AB$. | **D.** Đường thẳng qua $S$ song song với $AD$. |

**Câu 10.** Giá trị của giới hạn $\displaystyle\lim_{n\to+\infty}\frac{2\cdot3^n+5^n}{4\cdot5^n-3^n}$ bằng

| **A.** $2$ | **B.** $\dfrac{1}{2}$ | **C.** $0$ | **D.** $\dfrac{1}{4}$ |
| :--- | :--- | :--- | :--- |

**Câu 11.** Giá trị của giới hạn $\displaystyle\lim_{x\to2^+}\frac{3-x}{x-2}$ bằng

| **A.** $-\infty$ | **B.** $+\infty$ | **C.** $0$ | **D.** $1$ |
| :--- | :--- | :--- | :--- |

**Câu 12.** Hàm số $y=\sqrt{x+2}$ liên tục trên khoảng nào sau đây?

| **A.** $(-2;+\infty)$ | **B.** $(-3;1)$ | **C.** $(-\infty;-2)$ | **D.** $(-\infty;+\infty)$ |
| :--- | :--- | :--- | :--- |

## PHẦN II. TRẮC NGHIỆM ĐÚNG/SAI (2,0 điểm)

Thí sinh trả lời câu 1 và câu 2. Trong mỗi ý a), b), c), d), chọn Đúng hoặc Sai.

**Câu 1.** Cho hình lăng trụ tam giác $ABC.A'B'C'$. Gọi $M,P$ lần lượt là trung điểm của $AB,AC$; $N,Q$ lần lượt là trung điểm của $A'B',A'C'$.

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
\coordinate (A) at (0,0); \coordinate (B) at (3.8,0); \coordinate (C) at (5.0,1.2);
\coordinate (Ap) at (.45,2.65); \coordinate (Bp) at (4.25,2.65); \coordinate (Cp) at (5.45,3.85);
\draw[edge] (A)--(B)--(C)--(Cp)--(Ap)--(A);
\draw[edge] (B)--(Bp) (Ap)--(Bp)--(Cp);
\draw[hidden] (A)--(C);

\coordinate (M) at (1.9,0); \coordinate (P) at (2.5,.6);
\coordinate (N) at (2.35,2.65); \coordinate (Q) at (2.95,3.25);
\draw[main,dashed] (M)--(P)--(Q);
\draw[main] (Q)--(N)--(M);

\foreach \p/\lab/\pos in {A/A/below left,B/B/below right,C/C/right,Ap/A'/left,Bp/B'/right,Cp/C'/above}{
  \fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\lab$};
}

\foreach \p/\pos in {M/below,P/above right,N/below left,Q/above right}{\fill[mainblue] (\p) circle[radius=2pt] node[\pos=4pt,text=black] {$\p$};}
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

Xét tính đúng sai của các khẳng định sau:

- a) Hai đường thẳng $MN$ và $AA'$ song song.
- b) $MP\parallel B'C'$.
- c) $(MNP)\parallel(BCC')$.
- d) Diện tích tứ giác $MPQN$ bằng $\dfrac{1}{4}$ diện tích hình bình hành $BCC'B'$.

**Câu 2.** Cho hàm số

$$
f(x)=\begin{cases}
\dfrac{x^2-4}{x-2}, & x<2,\\[4pt]
mx-1, & x\ge2,
\end{cases}
$$

trong đó $m$ là tham số thực. Xét tính đúng sai của các khẳng định sau:

- a) $\displaystyle\lim_{x\to2^-}f(x)=0$.
- b) $\displaystyle\lim_{x\to2^+}f(x)=2m-1$.
- c) Hàm số liên tục tại $x=2$ khi và chỉ khi $m=\dfrac{5}{2}$.
- d) Với $m=2$, hàm số liên tục trên $\mathbb R$.

## PHẦN III. TRẮC NGHIỆM TRẢ LỜI NGẮN (2,0 điểm)

Thí sinh trả lời từ câu 1 đến câu 4. Mỗi câu đúng được 0,5 điểm. Chỉ ghi kết quả cuối cùng; làm tròn theo yêu cầu nếu có.

**Câu 1.** Tại một trạm quan trắc, độ cao mực nước (mét) trong ngày được mô hình hóa bởi hàm số

$$h(t)=5+2\cos\left(\frac{\pi t}{6}\right),\qquad 0\le t<24,$$

trong đó $t$ là số giờ tính từ lúc 0 giờ. Trong khoảng thời gian đã cho, mực nước bằng $6$ mét tại bao nhiêu thời điểm?

**Trả lời:** ....................

**Câu 2.** Một hội trường có 16 hàng ghế. Hàng đầu tiên có 18 ghế, mỗi hàng tiếp theo có nhiều hơn hàng ngay trước nó 3 ghế. Hỏi hội trường có tất cả bao nhiêu ghế?

**Trả lời:** ....................

**Câu 3.** Cho hình chóp $S.ABCD$ có đáy là hình thang với $AB\parallel CD$, $AB=8\,\mathrm{cm}$ và $CD=4\,\mathrm{cm}$. Gọi $M$ là điểm trên $AD$ sao cho $AM=\dfrac{3}{4} AD$. Mặt phẳng qua $M$ và song song với $(SAB)$ cắt cạnh $BC$ tại $N$. Tính độ dài $MN$ (đơn vị cm).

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
\coordinate (A) at (0,0); \coordinate (B) at (4.4,0); \coordinate (D) at (1.25,1.45); \coordinate (C) at (3.45,1.45); \coordinate (S) at (.8,4.05);
\draw[edge] (S)--(A)--(B)--(C)--(S) (S)--(B);
\draw[hidden] (A)--(D)--(C) (S)--(D);
\foreach \p/\pos in {A/below left,B/below right,C/right,D/above right,S/above}{\fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\p$};}

\coordinate (M) at (.9375,1.0875); \coordinate (N) at (3.6875,1.0875);
\draw[main,dashed] (M)--(N);
\fill[mainblue] (M) circle[radius=2pt] node[left=5pt,text=black] {$M$};
\fill[mainblue] (N) circle[radius=2pt] node[right=5pt,text=black] {$N$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Trả lời:** ....................

**Câu 4.** Một quả bóng được thả rơi từ độ cao $6$ m. Sau mỗi lần chạm đất, bóng nảy lên đến độ cao bằng $\dfrac{2}{3}$ độ cao trước đó, rồi lại rơi xuống. Giả sử quá trình tiếp diễn vô hạn theo quy luật này. Tính tổng quãng đường bóng đi được (đơn vị mét).

**Trả lời:** ....................

## PHẦN IV. TỰ LUẬN (3,0 điểm)

Trình bày lập luận và các bước giải. Mỗi câu 0,75 điểm.

**Câu 1.** Giải phương trình

$$\sin 2x=\cos x.$$

**Câu 2.** Cho cấp số nhân $(u_n)$ có $u_2=12$ và $u_5=324$. Xác định số hạng đầu $u_1$, công bội $q$ và tính tổng sáu số hạng đầu tiên.

**Câu 3.** Cho tứ diện $ABCD$. Điểm $M$ là trung điểm của $AB$, điểm $N$ thuộc cạnh $AC$ sao cho $AN=\dfrac{2}{3} AC$.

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
\foreach \p/\pos in {A/above,B/below left,C/below right,D/right}{\fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\p$};}

\coordinate (M) at (.475,1.85); \coordinate (N) at (2.85,1.23333);
\draw[main] (M)--(N);
\fill[mainblue] (M) circle[radius=2pt] node[left=4pt,text=black] {$M$};
\fill[mainblue] (N) circle[radius=2pt] node[above right=4pt,text=black] {$N$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

- a) Gọi $I$ là giao điểm của hai đường thẳng $MN$ và $BC$. Xác định giao tuyến của $(DMN)$ và $(BCD)$.
- b) Tính tỉ số $\dfrac{BI}{CI}$.

**Câu 4.**

- a) Tính $\displaystyle\lim_{x\to1}\frac{\sqrt{3x+1}-2}{x^2-1}$.
- b) Tính hai giới hạn một phía của hàm số $g(x)=\dfrac{x+2}{x-1}$ tại $x=1$. Từ đó, kết luận giới hạn $\displaystyle\lim_{x\to1}g(x)$ có tồn tại hay không.

**HẾT**
