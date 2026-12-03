---
title: "Đề kiểm tra cuối học kỳ I – Toán 11 – Đề 4"
tags: [toan-11, de-thi, hoc-ky-1]
cssclasses: [hki-exam]
---

# ĐỀ KIỂM TRA CUỐI HỌC KỲ I – TOÁN 11

**Mã đề: 04**  
**Thời gian làm bài:** 90 phút (không kể thời gian phát đề)  
**Tổng điểm:** 10,0

Họ và tên: ..................................................................... Lớp: .....................


## PHẦN I. TRẮC NGHIỆM NHIỀU PHƯƠNG ÁN (3,0 điểm)

Thí sinh trả lời từ câu 1 đến câu 12. Mỗi câu chỉ chọn một phương án đúng (0,25 điểm/câu).

**Câu 1.** Giá trị của $\cos\left(\pi+\dfrac{\pi}{6}\right)$ bằng

| **A.** $\dfrac{\sqrt{3}}{2}$ | **B.** $\dfrac{1}{2}$ | **C.** $-\dfrac{1}{2}$ | **D.** $-\dfrac{\sqrt{3}}{2}$ |
| :--- | :--- | :--- | :--- |

**Câu 2.** Biểu thức $\sin x\cos 3x$ bằng biểu thức nào sau đây?

| **A.** $\dfrac{1}{2}(\sin4x-\sin2x)$ | **B.** $\dfrac{1}{2}(\sin4x+\sin2x)$ |
| :--- | :--- |
| **C.** $\dfrac{1}{2}(\cos4x-\cos2x)$ | **D.** $\sin4x-\sin2x$ |

**Câu 3.** Hàm số $y=\sin x$ đồng biến trên khoảng nào sau đây?

| **A.** $\left(\dfrac{\pi}{2};\dfrac{3\pi}{2}\right)$ | **B.** $\left(-\dfrac{\pi}{2};\dfrac{\pi}{2}\right)$ |
| :--- | :--- |
| **C.** $(0;\pi)$ | **D.** $(\pi;2\pi)$ |

**Câu 4.** Dãy số nào sau đây bị chặn cả trên và dưới ($n\in\mathbb N^*$)?

| **A.** $u_n=n+1$ | **B.** $u_n=-n$ | **C.** $u_n=(-1)^n$ | **D.** $u_n=n^2$ |
| :--- | :--- | :--- | :--- |

**Câu 5.** Ba số $4,m,36$ theo thứ tự lập thành một cấp số nhân với $m>0$. Giá trị của $m$ bằng

| **A.** $8$ | **B.** $12$ | **C.** $18$ | **D.** $24$ |
| :--- | :--- | :--- | :--- |

**Câu 6.** Cho dãy số $(u_n)$ có tổng $n$ số hạng đầu tiên là $S_n=n^2+2n$. Số hạng $u_5$ bằng

| **A.** $9$ | **B.** $10$ | **C.** $35$ | **D.** $11$ |
| :--- | :--- | :--- | :--- |

**Câu 7.** Cho tứ diện $ABCD$ và điểm $M$ là trung điểm của $AB$. Bộ ba điểm nào sau đây **không** xác định duy nhất một mặt phẳng?

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,font=\Large,text=black,scale=1.15,
edge/.style={draw=black!90,line width=1.05pt},
hidden/.style={draw=black!75,line width=.85pt,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.5pt},
plane/.style={draw=black!65,fill=mainblue!5,line width=.8pt}]
\coordinate (A) at (1.25,4.25);
\coordinate (B) at (0,0);
\coordinate (C) at (5.5,0);
\coordinate (D) at (3.0,1.45);
\coordinate (M) at (0.625,2.125);
\draw[hidden] (A)--(D)--(B) (D)--(C);
\draw[edge] (A)--(B)--(C)--cycle;
\fill[black] (A) circle[radius=2pt] node[above=5pt,text=black] {$A$};
\fill[black] (B) circle[radius=2pt] node[below left=5pt,text=black] {$B$};
\fill[black] (C) circle[radius=2pt] node[below right=5pt,text=black] {$C$};
\fill[black] (D) circle[radius=2pt] node[right=5pt,text=black] {$D$};
\fill[mainblue] (M) circle[radius=2pt] node[left=5pt,text=black] {$M$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

| **A.** $M,B,C$ | **B.** $A,B,D$ | **C.** $M,A,B$ | **D.** $M,C,D$ |
| :--- | :--- | :--- | :--- |

**Câu 8.** Cho hình chóp $S.ABCD$ có đáy là hình thang với $AB\parallel CD$, $AB>CD$. Giao tuyến của hai mặt phẳng $(SAD)$ và $(SBC)$ là đường thẳng nào sau đây?

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,font=\Large,text=black,scale=1.15,
edge/.style={draw=black!90,line width=1.05pt},
hidden/.style={draw=black!75,line width=.85pt,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.5pt},
plane/.style={draw=black!65,fill=mainblue!5,line width=.8pt}]
\coordinate (A) at (0,0);
\coordinate (B) at (5,0);
\coordinate (C) at (5.6,1.5);
\coordinate (D) at (2.2,1.5);
\coordinate (S) at (1.0,4.55);
\draw[hidden] (A)--(D)--(C) (S)--(D);
\draw[edge] (S)--(A)--(B)--(C)--(S) (S)--(B);
\fill[black] (A) circle[radius=2pt] node[below left=5pt,text=black] {$A$};
\fill[black] (B) circle[radius=2pt] node[below=5pt,text=black] {$B$};
\fill[black] (C) circle[radius=2pt] node[right=5pt,text=black] {$C$};
\fill[black] (D) circle[radius=2pt] node[above right=5pt,text=black] {$D$};
\fill[black] (S) circle[radius=2pt] node[above=5pt,text=black] {$S$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

| **A.** Đường thẳng qua $S$ và giao điểm của $AD,BC$. | **B.** Đường thẳng qua $S$ song song với $AB$. |
| :--- | :--- |
| **C.** $SD$. | **D.** $SB$. |

**Câu 9.** Cho hình lăng trụ tam giác $ABC.A'B'C'$. Gọi $M,N,P$ lần lượt là trung điểm của $AA',BB',CC'$. Mặt phẳng $(MNP)$ song song với mặt phẳng nào sau đây?

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,font=\Large,text=black,scale=1.02,
edge/.style={draw=black!90,line width=1.05pt},
hidden/.style={draw=black!75,line width=.85pt,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.5pt},
plane/.style={draw=black!65,fill=mainblue!5,line width=.8pt}]
\coordinate (A) at (0,0);
\coordinate (B) at (5.4,0);
\coordinate (C) at (3.2,1.2);
\coordinate (Ap) at (0.7,3.8);
\coordinate (Bp) at (6.1,3.8);
\coordinate (Cp) at (3.9,5.0);
\coordinate (M) at (0.35,1.9);
\coordinate (N) at (5.75,1.9);
\coordinate (P) at (3.55,3.1);
\draw[hidden] (A)--(C)--(B) (C)--(Cp);
\draw[edge] (A)--(B)--(Bp)--(Ap)--cycle (Ap)--(Cp)--(Bp);
\fill[black] (A) circle[radius=2pt] node[below left=5pt,text=black] {$A$};
\fill[black] (B) circle[radius=2pt] node[below right=5pt,text=black] {$B$};
\fill[black] (C) circle[radius=2pt] node[below left=5pt,text=black] {$C$};
\fill[black] (Ap) circle[radius=2pt] node[left=5pt,text=black] {$A'$};
\fill[black] (Bp) circle[radius=2pt] node[right=5pt,text=black] {$B'$};
\fill[black] (Cp) circle[radius=2pt] node[above=5pt,text=black] {$C'$};
\fill[mainblue] (M) circle[radius=2pt] node[left=5pt,text=black] {$M$};
\fill[mainblue] (N) circle[radius=2pt] node[right=5pt,text=black] {$N$};
\fill[mainblue] (P) circle[radius=2pt] node[right=5pt,text=black] {$P$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

| **A.** $(ABB')$ | **B.** $(BCC')$ | **C.** $(ACC')$ | **D.** $(ABC)$ |
| :--- | :--- | :--- | :--- |

**Câu 10.** Giá trị của giới hạn $\displaystyle\lim_{n\to+\infty}\frac{\sin n}{n^2}$ bằng

| **A.** $0$ | **B.** $1$ | **C.** $-1$ | **D.** Không tồn tại |
| :--- | :--- | :--- | :--- |

**Câu 11.** Giá trị của giới hạn $\displaystyle\lim_{x\to-\infty}\frac{2x^3+1}{x^2+3}$ bằng

| **A.** $0$ | **B.** $2$ | **C.** $-\infty$ | **D.** $+\infty$ |
| :--- | :--- | :--- | :--- |

**Câu 12.** Hàm số nào sau đây **không** liên tục tại $x=\dfrac{\pi}{2}$?

| **A.** $y=\sin x$ | **B.** $y=\tan x$ | **C.** $y=\cos x$ | **D.** $y=x^2+1$ |
| :--- | :--- | :--- | :--- |

## PHẦN II. TRẮC NGHIỆM ĐÚNG/SAI (2,0 điểm)

Thí sinh trả lời câu 1 và câu 2. Trong mỗi ý a), b), c), d), chọn Đúng hoặc Sai. Mỗi câu tối đa 1,0 điểm.

**Câu 1.** Cho tứ diện $ABCD$. Các điểm $M,N,P$ lần lượt thuộc các cạnh $AB,AC,AD$ và thỏa mãn $\dfrac{AM}{AB}=\dfrac{AN}{AC}=\dfrac{1}{3}$, $\dfrac{AP}{AD}=\dfrac{2}{3}$.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,font=\Large,text=black,scale=1.15,
edge/.style={draw=black!90,line width=1.05pt},
hidden/.style={draw=black!75,line width=.85pt,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.5pt},
plane/.style={draw=black!65,fill=mainblue!5,line width=.8pt}]
\coordinate (A) at (1.25,4.25);
\coordinate (B) at (0,0);
\coordinate (C) at (5.5,0);
\coordinate (D) at (3.0,1.45);
\coordinate (M) at (0.833333,2.833333);
\coordinate (N) at (2.666667,2.833333);
\coordinate (P) at (2.416667,2.383333);
\draw[hidden] (A)--(D)--(B) (D)--(C);
\draw[edge] (A)--(B)--(C)--cycle;
\fill[black] (A) circle[radius=2pt] node[above=5pt,text=black] {$A$};
\fill[black] (B) circle[radius=2pt] node[below left=5pt,text=black] {$B$};
\fill[black] (C) circle[radius=2pt] node[below right=5pt,text=black] {$C$};
\fill[black] (D) circle[radius=2pt] node[right=5pt,text=black] {$D$};
\fill[mainblue] (M) circle[radius=2pt] node[left=5pt,text=black] {$M$};
\fill[mainblue] (N) circle[radius=2pt] node[above right=5pt,text=black] {$N$};
\fill[mainblue] (P) circle[radius=2pt] node[below left=5pt,text=black] {$P$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

- a) $MN\parallel BC$.
- b) $MP\parallel BD$.
- c) $(MNP)\parallel(BCD)$.
- d) Trong mặt phẳng $(ABD)$, đường thẳng qua $P$ song song với $BD$ cắt $AB$ tại $K$. Khi đó $\dfrac{BK}{BA}=\dfrac{1}{3}$.

**Câu 2.** Cho hàm số $f(x)=\dfrac{2x^2-3x-2}{x^2-4}$.

- a) Tập xác định của hàm số là $\mathbb R\setminus\{-2;2\}$.
- b) $\displaystyle\lim_{x\to2}f(x)=\dfrac{5}{4}$.
- c) $\displaystyle\lim_{x\to-2^+}f(x)=+\infty$.
- d) Nếu bổ sung giá trị $f(2)=1$ (giữ nguyên hàm số tại các điểm thuộc tập xác định ban đầu), hàm số thu được liên tục tại $x=2$.

## PHẦN III. TRẮC NGHIỆM TRẢ LỜI NGẮN (2,0 điểm)

Thí sinh trả lời từ câu 1 đến câu 4. Mỗi câu đúng được 0,50 điểm.

**Câu 1.** Tìm giá trị lớn nhất của hàm số $y=3+4\sin x-4\sin^2x$ trên $\mathbb R$.

**Câu 2.** Một máy móc có giá ban đầu 120 triệu đồng. Sau mỗi năm sử dụng, giá trị còn lại bằng $80\%$ giá trị vào đầu năm đó. Sau ít nhất bao nhiêu năm tròn thì giá trị máy thấp hơn 50 triệu đồng?

**Câu 3.** Ba mặt phẳng đôi một song song $(P),(Q),(R)$ lần lượt cắt đường thẳng $a$ tại $A,B,C$ và đường thẳng $b$ tại $D,E,F$. Biết $B$ nằm giữa $A,C$, $E$ nằm giữa $D,F$, $AB=6\,\mathrm{cm}$, $AC=15\,\mathrm{cm}$ và $EF=12\,\mathrm{cm}$. Tính $DF$ (đơn vị cm).

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,font=\Large,text=black,scale=0.98,
edge/.style={draw=black!90,line width=1.05pt},
hidden/.style={draw=black!75,line width=.85pt,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.5pt},
plane/.style={draw=black!65,fill=mainblue!5,line width=.8pt}]
\foreach \y/\lab in {4.8/P,2.88/Q,0/R}{
  \begin{scope}[shift={(0,\y)}]
  \path[plane] (-1.45,-.38)--(6.35,-.38)--(7.3,.48)--(-.5,.48)--cycle;
  \node at (-.55,-.02) {$(\lab)$};
  \end{scope}
}
\coordinate (A) at (1.2,4.8);
\coordinate (B) at (1.8,2.88);
\coordinate (C) at (2.7,0);
\coordinate (D) at (5.8,4.8);
\coordinate (E) at (5.2,2.88);
\coordinate (F) at (4.3,0);
\draw[main] (A)--(C) (D)--(F);
\node[above=14pt] at (A) {$a$}; \node[above=14pt] at (D) {$b$};
\fill[black] (A) circle[radius=2pt] node[left=5pt,text=black] {$A$};
\fill[black] (B) circle[radius=2pt] node[left=5pt,text=black] {$B$};
\fill[black] (C) circle[radius=2pt] node[left=5pt,text=black] {$C$};
\fill[black] (D) circle[radius=2pt] node[right=5pt,text=black] {$D$};
\fill[black] (E) circle[radius=2pt] node[right=5pt,text=black] {$E$};
\fill[black] (F) circle[radius=2pt] node[right=5pt,text=black] {$F$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Câu 4.** Tính giới hạn

$$
\lim_{n\to+\infty}\left[\frac{(n+2)(n+4)}{n+1}-n\right].
$$

## PHẦN IV. TỰ LUẬN (3,0 điểm)

Trình bày lập luận và các bước giải. Mỗi câu 0,75 điểm.

**Câu 1.** Giải phương trình

$$
\cos3x+\cos x=0.
$$

**Câu 2.** Ba số dương tăng dần $a,b,c$ lập thành một cấp số cộng và có tổng bằng $18$. Nếu giữ nguyên số thứ nhất, tăng số thứ hai thêm $2$ và tăng số thứ ba thêm $8$ thì ba số mới theo thứ tự lập thành một cấp số nhân. Tìm $a,b,c$.

**Câu 3.** Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành. Gọi $M,N,P$ lần lượt là trung điểm của $AB,CD,SA$.

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,font=\Large,text=black,scale=1.15,
edge/.style={draw=black!90,line width=1.05pt},
hidden/.style={draw=black!75,line width=.85pt,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.5pt},
plane/.style={draw=black!65,fill=mainblue!5,line width=.8pt}]
\coordinate (A) at (0,0);
\coordinate (B) at (4.6,0);
\coordinate (C) at (6,1.65);
\coordinate (D) at (1.4,1.65);
\coordinate (S) at (1.2,4.55);
\coordinate (M) at (2.3,0);
\coordinate (N) at (3.7,1.65);
\coordinate (P) at (0.6,2.275);
\draw[hidden] (A)--(D)--(C) (S)--(D);
\draw[edge] (S)--(A)--(B)--(C)--(S) (S)--(B);
\fill[black] (A) circle[radius=2pt] node[below left=5pt,text=black] {$A$};
\fill[black] (B) circle[radius=2pt] node[below right=5pt,text=black] {$B$};
\fill[black] (C) circle[radius=2pt] node[right=5pt,text=black] {$C$};
\fill[black] (D) circle[radius=2pt] node[above left=5pt,text=black] {$D$};
\fill[black] (S) circle[radius=2pt] node[above=5pt,text=black] {$S$};
\fill[mainblue] (M) circle[radius=2pt] node[below=5pt,text=black] {$M$};
\fill[mainblue] (N) circle[radius=2pt] node[above right=5pt,text=black] {$N$};
\fill[mainblue] (P) circle[radius=2pt] node[left=5pt,text=black] {$P$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

- a) Xác định giao tuyến của $(MNP)$ và $(SAD)$.
- b) Gọi $Q$ là giao điểm của $SD$ với $(MNP)$. Tính $\dfrac{SQ}{SD}$ và xác định thiết diện của hình chóp khi cắt bởi $(MNP)$.

**Câu 4.**

- a) Tính $\displaystyle\lim_{x\to-2}\frac{x^3+8}{x^2-4}$.
- b) Tìm hai tham số thực $a,b$ để hàm số sau liên tục trên $\mathbb R$:

$$
f(x)=\begin{cases}
x^2,&x\le1,\\[4pt]
ax+b,&1<x<3,\\[4pt]
2x+1,&x\ge3.
\end{cases}
$$

**HẾT**
