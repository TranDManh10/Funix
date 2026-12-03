---
title: "Đề kiểm tra cuối học kỳ I – Toán 11 – Đề 1"
tags: [toan-11, de-thi, hoc-ky-1]
cssclasses: [hki-exam]
---

# ĐỀ KIỂM TRA CUỐI HỌC KỲ I – TOÁN 11

**Mã đề: 01**  
**Thời gian làm bài:** 90 phút (không kể thời gian phát đề)  
**Tổng điểm:** 10,0

Họ và tên: ..................................................................... Lớp: .....................

## PHẦN I. TRẮC NGHIỆM NHIỀU PHƯƠNG ÁN (3,0 điểm)

Thí sinh trả lời từ câu 1 đến câu 12. Mỗi câu chỉ chọn một phương án đúng (0,25 điểm/câu).

**Câu 1.** Cho $\sin\alpha=\dfrac{3}{5}$ và $\dfrac{\pi}{2}<\alpha<\pi$. Giá trị của $\cos\alpha$ bằng

| **A.** $\dfrac{4}{5}$ | **B.** $\dfrac{3}{5}$ | **C.** $-\dfrac{4}{5}$ | **D.** $-\dfrac{3}{5}$ |
| :--- | :--- | :--- | :--- |

**Câu 2.** Chu kỳ dương nhỏ nhất của hàm số $y=\cos\left(3x-\dfrac{\pi}{4}\right)$ là

| **A.** $2\pi$ | **B.** $\dfrac{2\pi}{3}$ | **C.** $3\pi$ | **D.** $\dfrac{\pi}{3}$ |
| :--- | :--- | :--- | :--- |

**Câu 3.** Tập nghiệm của phương trình $\sin x=-\dfrac{1}{2}$ là ($k\in\mathbb Z$)

| **A.** $\begin{aligned}x&=-\dfrac{\pi}{6}+2k\pi\\\text{hoặc }x&=\dfrac{7\pi}{6}+2k\pi\end{aligned}$ | **B.** $\begin{aligned}x&=\dfrac{\pi}{6}+2k\pi\\\text{hoặc }x&=\dfrac{5\pi}{6}+2k\pi\end{aligned}$ |
| :--- | :--- |
| **C.** $x=-\dfrac{\pi}{6}+k\pi$ | **D.** $x=\pm\dfrac{\pi}{6}+2k\pi$ |

**Câu 4.** Cho cấp số cộng $(u_n)$ có $u_1=5$, công sai $d=-2$. Số hạng $u_6$ bằng

| **A.** $-7$ | **B.** $15$ | **C.** $-3$ | **D.** $-5$ |
| :--- | :--- | :--- | :--- |

**Câu 5.** Cho cấp số nhân $(u_n)$ có công bội $q>0$, biết $u_2=6$ và $u_4=54$. Công bội của cấp số nhân bằng

| **A.** $9$ | **B.** $2$ | **C.** $-3$ | **D.** $3$ |
| :--- | :--- | :--- | :--- |

**Câu 6.** Tổng $4+7+10+\cdots+31$ bằng

| **A.** $155$ | **B.** $175$ | **C.** $180$ | **D.** $160$ |
| :--- | :--- | :--- | :--- |

**Câu 7.** Cho hình chóp $S.ABC$ có đáy là tam giác. Cặp đường thẳng nào sau đây chéo nhau?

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
\coordinate (A) at (0,0); \coordinate (B) at (3.5,0);
\coordinate (C) at (4.875,1); \coordinate (S) at (1.145,3.86);
\draw[edge] (A)--(B)--(C)--(S)--cycle;
\draw[edge] (S)--(B);
\draw[hidden] (A)--(C);
\foreach \p/\pos in {A/below left,B/below right,C/right,S/above}{
  \fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\p$};
}
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

| **A.** $SA\text{ và }BC$ | **B.** $SA\text{ và }SB$ | **C.** $AB\text{ và }AC$ | **D.** $SC\text{ và }BC$ |
| :--- | :--- | :--- | :--- |

**Câu 8.** Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành, tâm $O$. Giao tuyến của hai mặt phẳng $(SAC)$ và $(SBD)$ là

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
\coordinate (A) at (0,0); \coordinate (B) at (3.5,0);
\coordinate (C) at (4.875,1); \coordinate (D) at (1.375,1);
\coordinate (S) at (1.145,3.86);
\draw[edge] (A)--(B)--(C)--(S)--cycle;
\draw[edge] (S)--(B);
\draw[hidden] (A)--(D)--(C);
\draw[hidden] (S)--(D);
\coordinate (O) at (2.4375,0.5);
\draw[guide] (A)--(C) (B)--(D);
\fill[black] (O) circle[radius=2pt] node[below=5pt] {$O$};
\foreach \p/\pos in {A/below left,B/below right,C/right,D/above left,S/above}{
  \fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\p$};
}
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

| **A.** $AC$ | **B.** $BD$ | **C.** $SO$ | **D.** $SC$ |
| :--- | :--- | :--- | :--- |

**Câu 9.** Cho hình chóp $S.ABCD$. Gọi $M,N$ lần lượt là trung điểm của $SA,SB$. Đường thẳng $MN$ song song với mặt phẳng nào sau đây?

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
\coordinate (A) at (0,0); \coordinate (B) at (3.5,0);
\coordinate (C) at (4.8,1.05); \coordinate (D) at (1.55,1.25);
\coordinate (S) at (1.145,3.86);
\draw[edge] (A)--(B)--(C)--(S)--cycle;
\draw[edge] (S)--(B);
\draw[hidden] (A)--(D)--(C);
\draw[hidden] (S)--(D);
\coordinate (M) at (0.5725,1.93);
\coordinate (N) at (2.3225,1.93);
\draw[main] (M)--(N);
\fill[mainblue] (M) circle[radius=2pt] node[left=4pt,text=black] {$M$};
\fill[mainblue] (N) circle[radius=2pt] node[right=4pt,text=black] {$N$};
\foreach \p/\pos in {A/below left,B/below right,C/right,D/above left,S/above}{
  \fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\p$};
}
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

| **A.** $(ABCD)$ | **B.** $(SAB)$ | **C.** $(SBC)$ | **D.** $(SAD)$ |
| :--- | :--- | :--- | :--- |

**Câu 10.** Giá trị của giới hạn $\displaystyle\lim_{n\to+\infty}\frac{2n^2+3}{n^2+1}$ bằng

| **A.** $0$ | **B.** $2$ | **C.** $+\infty$ | **D.** $1$ |
| :--- | :--- | :--- | :--- |

**Câu 11.** Giá trị của giới hạn $\displaystyle\lim_{x\to3}\frac{x^2-9}{x-3}$ bằng

| **A.** $9$ | **B.** $3$ | **C.** $0$ | **D.** $6$ |
| :--- | :--- | :--- | :--- |

**Câu 12.** Hàm số nào sau đây liên tục trên $\mathbb R$?

| **A.** $y=\dfrac{1}{x-2}$ | **B.** $y=\tan x$ |
| :--- | :--- |
| **C.** $y=x^3-2x+1$ | **D.** $y=\sqrt{x-1}$ |

## PHẦN II. TRẮC NGHIỆM ĐÚNG/SAI (2,0 điểm)

Thí sinh trả lời câu 1 và câu 2. Trong mỗi ý a), b), c), d), chọn Đúng hoặc Sai.

**Câu 1.** Cho tứ diện $ABCD$. Gọi $M,N,P$ lần lượt là trung điểm của $AB,AC,AD$. Gọi $G$ là trọng tâm tam giác $BCD$ và $H$ là giao điểm của $AG$ với mặt phẳng $(MNP)$.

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
\coordinate (A) at (1.14500,3.86000);
\coordinate (B) at (0.00000,0.00000);
\coordinate (C) at (3.50000,0.00000);
\coordinate (D) at (4.87500,1.00000);
\coordinate (M) at (0.57250,1.93000);
\coordinate (N) at (2.32250,1.93000);
\coordinate (P) at (3.01000,2.43000);
\coordinate (G) at (2.79167,0.33333);
\coordinate (H) at (1.96833,2.09667);
\path[sectionfill] (M)--(N)--(P)--cycle;
\draw[edge] (B)--(C)--(D)--(A)--cycle;
\draw[edge] (A)--(C);
\draw[hidden] (B)--(D);
\draw[main] (M)--(N)--(P);
\draw[main,dashed] (P)--(M);
\draw[guide] (A)--(G);
\fill[black] (G) circle[radius=2pt] node[left=5pt] {$G$};
\fill[black] (H) circle[radius=2pt] node[above left=3pt] {$H$};
\foreach \p/\pos in {A/above,B/below left,C/below right,D/right}{
  \fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\p$};
}
\foreach \p/\pos in {M/left,N/below right,P/right}{
  \fill[mainblue] (\p) circle[radius=2pt] node[\pos=4pt,text=black] {$\p$};
}
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

Xét tính đúng sai của các khẳng định sau:

- a) $MN\parallel BC$.
- b) $MP\parallel(ACD)$.
- c) $(MNP)\parallel(BCD)$.
- d) $AH=2HG$.

**Câu 2.** Cho hàm số

$$
f(x)=\begin{cases}
mx+1, & x\le 1,\\[4pt]
\dfrac{\sqrt{x+3}-2}{x-1}, & x>1,
\end{cases}
$$

trong đó $m$ là tham số thực. Xét tính đúng sai của các khẳng định sau:

- a) Tập xác định của hàm số là $[-3;+\infty)$.
- b) $\displaystyle\lim_{x\to1^+}f(x)=\dfrac{1}{4}$.
- c) $\displaystyle\lim_{x\to1^-}f(x)=m+1$.
- d) Hàm số liên tục tại $x=1$ khi và chỉ khi $m=-\dfrac{1}{4}$.

## PHẦN III. TRẮC NGHIỆM TRẢ LỜI NGẮN (2,0 điểm)

Thí sinh trả lời từ câu 1 đến câu 4. Mỗi câu đúng được 0,5 điểm. Chỉ ghi kết quả cuối cùng; làm tròn theo yêu cầu nếu có.

**Câu 1.** Phương trình

$$
\cos 2x+\sin x=0
$$

có bao nhiêu nghiệm trên khoảng nửa kín $[0;2\pi)$?

**Trả lời:** ....................

**Câu 2.** Một người gửi tiết kiệm 50 triệu đồng theo hình thức lãi kép với lãi suất cố định 6%/năm. Tiền lãi được nhập vào vốn cuối mỗi năm. Người đó không gửi thêm hay rút tiền trong thời gian gửi. Sau đúng 3 năm, số tiền cả vốn lẫn lãi là bao nhiêu triệu đồng? (Làm tròn đến hàng phần mười.)

**Trả lời:** ....................

**Câu 3.** Cho tứ diện $ABCD$ có diện tích tam giác $BCD$ bằng $100\,\mathrm{cm}^2$. Điểm $M$ thuộc cạnh $AB$ sao cho $AM=\dfrac{2}{5} AB$. Mặt phẳng qua $M$ và song song với $(BCD)$ cắt $AC,AD$ lần lượt tại $N,P$. Tính diện tích tam giác $MNP$ (đơn vị $\mathrm{cm}^2$).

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
\coordinate (A) at (1.14500,3.86000);
\coordinate (B) at (0.00000,0.00000);
\coordinate (C) at (3.50000,0.00000);
\coordinate (D) at (4.87500,1.00000);
\coordinate (M) at (0.68700,2.31600);
\coordinate (N) at (2.08700,2.31600);
\coordinate (P) at (2.63700,2.71600);
\path[sectionfill] (M)--(N)--(P)--cycle;
\draw[edge] (B)--(C)--(D)--(A)--cycle;
\draw[edge] (A)--(C);
\draw[hidden] (B)--(D);
\draw[main] (M)--(N)--(P);
\draw[main,dashed] (P)--(M);
\foreach \p/\pos in {A/above,B/below left,C/below right,D/right}{
  \fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\p$};
}
\foreach \p/\pos in {M/left,N/below right,P/right}{
  \fill[mainblue] (\p) circle[radius=2pt] node[\pos=4pt,text=black] {$\p$};
}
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
L=\lim_{n\to+\infty}\left(\sqrt{4n^2+12n}-2n\right).
$$

**Trả lời:** ....................

## PHẦN IV. TỰ LUẬN (3,0 điểm)

Trình bày lập luận và các bước giải. Mỗi câu 0,75 điểm.

**Câu 1.** Giải phương trình

$$
2\cos^2x-3\cos x+1=0.
$$

**Câu 2.** Cho cấp số cộng $(u_n)$ thỏa mãn

$$
\begin{cases}
u_3=11,\\
u_7=23.
\end{cases}
$$

Tìm số hạng đầu $u_1$, công sai $d$ và tổng $S_{15}$ của 15 số hạng đầu tiên.

**Câu 3.** Cho hình chóp $S.ABCD$ có đáy $ABCD$ là hình bình hành, tâm $O$. Gọi $M$ là trung điểm của $SC$.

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
\coordinate (A) at (0,0); \coordinate (B) at (3.5,0);
\coordinate (C) at (5.25,0.85); \coordinate (D) at (1.75,0.85);
\coordinate (S) at (1.145,3.86);
\draw[edge] (A)--(B)--(C)--(S)--cycle;
\draw[edge] (S)--(B);
\draw[hidden] (A)--(D)--(C);
\draw[hidden] (S)--(D);
\coordinate (O) at (2.625,0.425);
\draw[guide] (A)--(C) (B)--(D);
\fill[black] (O) circle[radius=2pt] node[below=5pt] {$O$};
\coordinate (M) at (3.1975,2.355);
\draw[main,dashed] (A)--(M);
\fill[mainblue] (M) circle[radius=2pt] node[right=4pt,text=black] {$M$};
\foreach \p/\pos in {A/below left,B/below right,C/right,D/above left,S/above}{
  \fill[black] (\p) circle[radius=2pt] node[\pos=4pt] {$\p$};
}
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

- a) Xác định giao điểm $I$ của đường thẳng $AM$ với mặt phẳng $(SBD)$.
- b) Tính tỉ số $\dfrac{AI}{IM}$.

**Câu 4.**

- a) Tính $\displaystyle\lim_{x\to-\infty}\frac{\sqrt{4x^2+1}}{x}$.
- b) Chứng minh phương trình $x^3+x-1=0$ có ít nhất một nghiệm thuộc khoảng $(0;1)$.

**HẾT**
