---
title: "Chương IV – Quan hệ song song trong không gian"
tags: [toan-11, hinh-hoc-khong-gian, cong-thuc]
---

# CHƯƠNG IV. QUAN HỆ SONG SONG TRONG KHÔNG GIAN

> [!note] Quy ước
> $(P),(Q),(R)$: mặt phẳng; $a,b,c,d$: đường thẳng; $A,B,C$: điểm. Nét đứt: cạnh khuất hoặc đường phụ; màu xanh: đối tượng chính; đỏ: đối tượng so sánh hoặc đường phụ. **★**: công thức mở rộng / suy ra.

## Mục lục

- [[#Bài 10. Đường thẳng và mặt phẳng trong không gian]]
  - [[#Dạng 01. Các tính chất cơ bản và cách xác định mặt phẳng]]
  - [[#Dạng 02. Tìm giao tuyến của hai mặt phẳng]]
  - [[#Dạng 03. Tìm giao điểm của đường thẳng và mặt phẳng]]
  - [[#Dạng 04. Chứng minh thẳng hàng, đồng quy và đường thẳng cố định]]
  - [[#Dạng 05. Xác định thiết diện]]
- [[#Bài 11. Hai đường thẳng song song]]
  - [[#Dạng 06. Vị trí tương đối và chứng minh hai đường thẳng song song]]
  - [[#Dạng 07. Định lý ba giao tuyến và giao tuyến song song]]
- [[#Bài 12. Đường thẳng và mặt phẳng song song]]
  - [[#Dạng 08. Chứng minh đường thẳng song song với mặt phẳng]]
- [[#Bài 13. Hai mặt phẳng song song]]
  - [[#Dạng 09. Chứng minh hai mặt phẳng song song]]
  - [[#Dạng 10. Định lý Thalès trong không gian và tính tỉ số]]
  - [[#Dạng 11. Hình lăng trụ, hình hộp và hình chóp cụt]]
- [[#Bài 14. Phép chiếu song song]]
  - [[#Dạng 12. Phép chiếu song song và hình biểu diễn]]
- [[#Hình học phẳng bổ trợ]]
- [[#Tài liệu tham khảo]]

## Bài 10. Đường thẳng và mặt phẳng trong không gian

### Dạng 01. Các tính chất cơ bản và cách xác định mặt phẳng

**Bảng 4.1. Ký hiệu hình học không gian**

| Ký hiệu | Ý nghĩa |
|---|---|
| $A\in a$, $A\notin a$ | Điểm thuộc / không thuộc đường thẳng |
| $A\in(P)$, $A\notin(P)$ | Điểm thuộc / không thuộc mặt phẳng |
| $a\subset(P)$, $a\not\subset(P)$ | Đường thẳng nằm / không nằm trong mặt phẳng |
| $a\cap b=\{I\}$ | Hai đường thẳng cắt nhau tại $I$ |
| $a\cap(P)=\{I\}$ | Giao điểm của đường thẳng và mặt phẳng |
| $(P)\cap(Q)=d$ | Giao tuyến của hai mặt phẳng |

**Bảng 4.2. Các tính chất thừa nhận**

| Tính chất | Điều kiện / kết luận |
|---|---|
| Đường thẳng duy nhất | Qua hai điểm phân biệt $A,B$ |
| Mặt phẳng duy nhất | Qua ba điểm không thẳng hàng $A,B,C$ |
| Đường thẳng thuộc mặt phẳng | $A,B\in(P),\ A\ne B\Rightarrow AB\subset(P)$ |
| Không đồng phẳng | Tồn tại bốn điểm không cùng thuộc một mặt phẳng |
| Giao tuyến | Hai mặt phẳng phân biệt có điểm chung thì có một đường thẳng chung duy nhất chứa mọi điểm chung |
| Hình học phẳng | Trong mỗi mặt phẳng, các kết quả hình học phẳng đều đúng |

**Bảng 4.3. Các cách xác định mặt phẳng**

| Mặt phẳng xác định bởi | Ký hiệu / điều kiện |
|---|---|
| Ba điểm | $(ABC)$, $A,B,C$ không thẳng hàng |
| Một đường và một điểm | $(a,A)$, $A\notin a$ |
| Hai đường cắt nhau | $(a,b)$, $a\cap b=\{I\}$ |
| Hai đường song song | $(a,b)$, $a\parallel b$ (Bài 11) |

**Hình 4.1. Mặt phẳng qua ba điểm không thẳng hàng**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.517,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\path[plane] (-0.9388,-0.2900)--(4.1412,-0.2900)--(6.3138,1.2900)--(1.2338,1.2900)--cycle;
\fill[black] (1.0300,0.2400) circle[radius=2.25pt] node[below=4pt,text=black,inner sep=3pt] {$A$};
\fill[black] (3.2300,0.2400) circle[radius=2.25pt] node[below=4pt,text=black,inner sep=3pt] {$B$};
\fill[black] (2.4125,0.7000) circle[radius=2.25pt] node[above=4pt,text=black,inner sep=3pt] {$C$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.2028,-0.0688) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle (ABC)$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.2. Mặt phẳng qua một đường thẳng và một điểm ngoài đường thẳng**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.517,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x6]
\path[plane] (-0.9388,-0.2900)--(4.1412,-0.2900)--(6.3138,1.2900)--(1.2338,1.2900)--cycle;
\draw[main] (0.8075,0.2600)--(3.8575,0.2600);
\node[above=4pt,text=black,inner sep=3pt] at (3.8575,0.2600) {$a$};
\fill[black] (2.5450,0.7600) circle[radius=2.25pt] node[above=4pt,text=black,inner sep=3pt] {$A$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.2028,-0.0688) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x6.north) {$\displaystyle (a,A)$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.3. Mặt phẳng qua hai đường thẳng cắt nhau**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.517,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\path[plane] (-0.9388,-0.2900)--(4.1412,-0.2900)--(6.3138,1.2900)--(1.2338,1.2900)--cycle;
\draw[main] (1.0325,0.4600)--(4.1825,0.4600);
\draw[aux] (2.0100,0.0800)--(3.0550,0.8400);
\fill[black] (2.5325,0.4600) circle[radius=2.25pt] node[below right=4pt,text=black,inner sep=3pt] {$I$};
\node[above=4pt,text=black,inner sep=3pt] at (4.1325,0.4600) {$a$};
\node[above=4pt,text=black,inner sep=3pt] at (3.0550,0.8400) {$b$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.2028,-0.0688) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle (a,b),\ a\cap b=\{I\}$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.4. Mặt phẳng qua hai đường thẳng song song**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.517,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x6]
\path[plane] (-0.9388,-0.2900)--(4.1412,-0.2900)--(6.3138,1.2900)--(1.2338,1.2900)--cycle;
\draw[main] (0.8850,0.2800)--(3.9850,0.2800);
\draw[aux] (1.4900,0.7200)--(4.5900,0.7200);
\node[above=4pt,text=black,inner sep=3pt] at (3.9850,0.2800) {$a$};
\node[above=4pt,text=black,inner sep=3pt] at (4.5900,0.7200) {$b$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.2028,-0.0688) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x6.north) {$\displaystyle (a,b),\ a\parallel b$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Bảng 4.4. Đặc điểm hình chóp và tứ diện**

| Hình | Đặc điểm |
|---|---|
| Hình chóp $S.A_1A_2\ldots A_n$ | $S\notin(A_1A_2\ldots A_n)$; đáy đa giác lồi; $n$ mặt bên tam giác |
| Số đỉnh / cạnh / mặt | $n+1$ / $2n$ / $n+1$ |
| Tứ diện $ABCD$ | 4 đỉnh không đồng phẳng; 6 cạnh; 4 mặt tam giác |
| Tứ diện đều | 4 mặt là tam giác đều bằng nhau |

**Hình 4.5. Hình chóp tam giác (tứ diện)**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\draw[edge] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000)--(1.1450,3.8600)--(0.0000,0.0000);
\draw[edge] (1.1450,3.8600)--(3.5000,0.0000);
\draw[hidden] (0.0000,0.0000)--(4.8750,1.0000);
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$A$};
\node[below right=4pt,text=black,inner sep=3pt] at (3.5000,0.0000) {$B$};
\node[right=4pt,text=black,inner sep=3pt] at (4.8750,1.0000) {$C$};
\node[above=4pt,text=black,inner sep=3pt] at (1.1450,3.8600) {$S$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle S.ABC$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.6. Hình chóp tứ giác**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x3]
\draw[edge] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000)--(1.1450,3.8600)--(0.0000,0.0000);
\draw[edge] (1.1450,3.8600)--(3.5000,0.0000);
\draw[hidden] (0.0000,0.0000)--(1.3750,1.0000)--(4.8750,1.0000);
\draw[hidden] (1.1450,3.8600)--(1.3750,1.0000);
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$A$};
\node[below right=4pt,text=black,inner sep=3pt] at (3.5000,0.0000) {$B$};
\node[right=4pt,text=black,inner sep=3pt] at (4.8750,1.0000) {$C$};
\node[above left=4pt,text=black,inner sep=3pt] at (1.3750,1.0000) {$D$};
\node[above=4pt,text=black,inner sep=3pt] at (1.1450,3.8600) {$S$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x3.north) {$\displaystyle S.ABCD$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

### Dạng 02. Tìm giao tuyến của hai mặt phẳng

$$
\boxed{\begin{cases}A,B\in(P)\\ A,B\in(Q)\\ A\ne B,\ (P)\ne(Q)\end{cases}\Rightarrow (P)\cap(Q)=AB}
$$

**Bảng 4.5. Xác định điểm chung của hai mặt phẳng**

| Điểm chung | Kết luận |
|---|---|
| $A\in a\subset(P)$, $A\in b\subset(Q)$ | $A\in(P)\cap(Q)$ |
| $a\subset(P),\ b\subset(Q),\ a\cap b=\{A\}$ | $A\in(P)\cap(Q)$ |

**Hình 4.7. Giao tuyến qua hai điểm chung**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\begin{tikzpicture}[x=1cm,y=1cm,font=\Large,text=black,line cap=round,line join=round,
edge/.style={draw=black,line width=1.05pt},hidden/.style={draw=black!65,line width=.85pt,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!65,line width=1pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!3,line width=1.05pt},
heading/.style={font=\Large\bfseries\boldmath}]

\node[heading] at (0,3.75) {$AB=(P)\cap(Q)$};
% Back portion of P, behind Q.
\fill[mainblue!3] (-5.15,0)--(5.15,0)--(6.25,1.7)--(-4.05,1.7)--cycle;
\draw[edge] (-5.15,0)--(-4.05,1.7)--(6.25,1.7)--(5.15,0);
% Q, then foreground P.
\fill[white] (-4.25,-2.4) rectangle (4.25,2.95);
\fill[auxred!3] (-4.25,-2.4) rectangle (4.25,2.95);
\draw[edge] (-4.25,0)--(-4.25,2.95)--(4.25,2.95)--(4.25,0);
\draw[edge] (-4.25,-1.7)--(-4.25,-2.4)--(4.25,-2.4)--(4.25,-1.7);
\fill[mainblue!3] (-6.25,-1.7)--(4.05,-1.7)--(5.15,0)--(-5.15,0)--cycle;
\draw[edge] (-5.15,0)--(-6.25,-1.7)--(4.05,-1.7)--(5.15,0);
% Q's lower edges obscured by P (right edge exits earlier).
\draw[hidden] (-4.25,0)--(-4.25,-1.7);
\draw[hidden] (4.25,0)--(4.25,-1.39);
\draw[edge] (4.25,-1.39)--(4.25,-1.7);
\draw[main] (-5.4,0)--(5.65,0) node[right=7pt] {$d$};
\foreach \x/\lab in {-2.3/A,2.3/B}{\fill[black] (\x,0) circle[radius=2.5pt] node[below=9pt] {$\lab$};}
\node at (-5.0,-1.16) {$(P)$};
\node at (-3.45,2.38) {$(Q)$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-7pt,yshift=-7pt]current bounding box.south west) rectangle ([xshift=7pt,yshift=7pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.8. Giao tuyến của hai mặt phẳng trong hình chóp**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x5]
\draw[edge] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000)--(1.1450,3.8600)--(0.0000,0.0000);
\draw[edge] (1.1450,3.8600)--(3.5000,0.0000);
\draw[hidden] (0.0000,0.0000)--(1.3750,1.0000)--(4.8750,1.0000);
\draw[hidden] (1.1450,3.8600)--(1.3750,1.0000);
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$A$};
\node[below right=4pt,text=black,inner sep=3pt] at (3.5000,0.0000) {$B$};
\node[right=4pt,text=black,inner sep=3pt] at (4.8750,1.0000) {$C$};
\node[above left=4pt,text=black,inner sep=3pt] at (1.3750,1.0000) {$D$};
\node[above=4pt,text=black,inner sep=3pt] at (1.1450,3.8600) {$S$};
\draw[guide] (0.0000,0.0000)--(4.8750,1.0000);
\draw[guide] (3.5000,0.0000)--(1.3750,1.0000);
\draw[main] (1.1450,3.8600)--(2.4375,0.5000);
\fill[mainblue] (2.4375,0.5000) circle[radius=2.25pt] node[below=4pt,text=black,inner sep=3pt] {$O$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x5.north) {$\displaystyle (SAC)\cap(SBD)=SO$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

### Dạng 03. Tìm giao điểm của đường thẳng và mặt phẳng

$$
\boxed{\begin{cases}a\subset(Q)\\(P)\cap(Q)=d\\a\cap d=\{I\}\end{cases}\Rightarrow a\cap(P)=\{I\}}
$$

**Bảng 4.6. Giao điểm của đường thẳng và mặt phẳng**

| Trường hợp | Giao điểm |
|---|---|
| $I\in a$, $I\in b\subset(P)$, $a\not\subset(P)$ | $a\cap(P)=\{I\}$ |
| $a\parallel(P)$ | Không có giao điểm |
| $a\subset(P)$ | Mọi điểm của $a$ thuộc $(P)$ |

**Hình 4.9. Giao điểm qua mặt phẳng phụ**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.535,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\path[plane] (-0.9228,-0.2784)--(4.1572,-0.2784)--(6.2428,1.2384)--(1.1628,1.2384)--cycle;
\path[planeB] (0.5500,-0.4200)--(4.9300,-0.4200)--(4.9300,3.0600)--(0.5500,3.0600)--cycle;
\draw[main] (0.9150,0.5200)--(4.5650,0.5200);
\draw[aux] (1.3150,2.3200)--(4.2150,-0.0800);
\fill[mainblue] (3.4900,0.5200) circle[radius=2.25pt] node[above right=4pt,text=black,inner sep=3pt] {$I$};
\node[right=4pt,text=black,inner sep=3pt] at (4.5650,0.5200) {$d$};
\node[above=4pt,text=black,inner sep=3pt] at (1.3150,2.3200) {$a$};
\node[text=black,inner sep=3pt] at (4.2150,2.5700) {$(Q)$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.1990,-0.0660) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle I=a\cap d$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.10. Giao điểm của đường thẳng và mặt phẳng trong hình chóp**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x55]
\draw[edge] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000)--(1.1450,3.8600)--(0.0000,0.0000);
\draw[edge] (1.1450,3.8600)--(3.5000,0.0000);
\draw[hidden] (0.0000,0.0000)--(1.3750,1.0000)--(4.8750,1.0000);
\draw[hidden] (1.1450,3.8600)--(1.3750,1.0000);
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$A$};
\node[below right=4pt,text=black,inner sep=3pt] at (3.5000,0.0000) {$B$};
\node[right=4pt,text=black,inner sep=3pt] at (4.8750,1.0000) {$C$};
\node[above left=4pt,text=black,inner sep=3pt] at (1.3750,1.0000) {$D$};
\node[above=4pt,text=black,inner sep=3pt] at (1.1450,3.8600) {$S$};
\draw[guide] (0.0000,0.0000)--(4.8750,1.0000);
\draw[guide] (3.5000,0.0000)--(1.3750,1.0000);
\draw[main] (1.1450,3.8600)--(2.4375,0.5000);
\draw[aux] (0.0000,0.0000)--(3.0100,2.4300);
\fill[black] (2.4375,0.5000) circle[radius=2.25pt] node[below=4pt,text=black,inner sep=3pt] {$O$};
\fill[auxred] (3.0100,2.4300) circle[radius=2.25pt] node[right=4pt,text=black,inner sep=3pt] {$N$};
\fill[mainblue] (2.0067,1.6200) circle[radius=2.25pt] node[above left=4pt,text=black,inner sep=3pt] {$I$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x55.north) {$\displaystyle AN\cap(SBD)=\{I\}$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

### Dạng 04. Chứng minh thẳng hàng, đồng quy và đường thẳng cố định

$$
\boxed{\begin{cases}A,B,C\in(P)\\A,B,C\in(Q)\\(P)\ne(Q)\end{cases}\Rightarrow A,B,C\text{ thẳng hàng}}
$$

$$
\boxed{\begin{cases}a\cap b=\{I\}\\ I\in c\end{cases}\Rightarrow a,b,c\text{ đồng quy tại }I}
$$

**Bảng 4.7. ★ Dấu hiệu xác định đường thẳng cố định**

| ★ Đường thẳng cố định | Điều kiện |
|---|---|
| $X$ thuộc đường thẳng cố định $d$ | $X\in(P)\cap(Q)=d$, với $(P),(Q)$ cố định |
| Mặt phẳng di động $(M)$ chứa đường cố định $AB$ | $A,B\in(M)$ với $A,B$ cố định, phân biệt |

**Hình 4.11. Ba điểm thẳng hàng**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\begin{tikzpicture}[x=1cm,y=1cm,font=\Large,text=black,line cap=round,line join=round,
edge/.style={draw=black,line width=1.05pt},hidden/.style={draw=black!65,line width=.85pt,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!65,line width=1pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!3,line width=1.05pt},
heading/.style={font=\Large\bfseries\boldmath}]

\node[heading] at (0,3.75) {$A,B,C\in d$};
% Back portion of P, behind Q.
\fill[mainblue!3] (-5.15,0)--(5.15,0)--(6.25,1.7)--(-4.05,1.7)--cycle;
\draw[edge] (-5.15,0)--(-4.05,1.7)--(6.25,1.7)--(5.15,0);
% Q, then foreground P.
\fill[white] (-4.25,-2.4) rectangle (4.25,2.95);
\fill[auxred!3] (-4.25,-2.4) rectangle (4.25,2.95);
\draw[edge] (-4.25,0)--(-4.25,2.95)--(4.25,2.95)--(4.25,0);
\draw[edge] (-4.25,-1.7)--(-4.25,-2.4)--(4.25,-2.4)--(4.25,-1.7);
\fill[mainblue!3] (-6.25,-1.7)--(4.05,-1.7)--(5.15,0)--(-5.15,0)--cycle;
\draw[edge] (-5.15,0)--(-6.25,-1.7)--(4.05,-1.7)--(5.15,0);
% Q's lower edges obscured by P (right edge exits earlier).
\draw[hidden] (-4.25,0)--(-4.25,-1.7);
\draw[hidden] (4.25,0)--(4.25,-1.39);
\draw[edge] (4.25,-1.39)--(4.25,-1.7);
\draw[main] (-5.4,0)--(5.65,0) node[right=7pt] {$d$};
\foreach \x/\lab in {-2.9/A,0/B,2.9/C}{\fill[black] (\x,0) circle[radius=2.5pt] node[below=9pt] {$\lab$};}
\node at (-5.0,-1.16) {$(P)$};
\node at (-3.45,2.38) {$(Q)$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-7pt,yshift=-7pt]current bounding box.south west) rectangle ([xshift=7pt,yshift=7pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.12. Ba đường thẳng đồng quy**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x5]
\draw[main] (0.8600,1.8800)--(4.4600,1.8800);
\draw[aux] (2.0000,1.4000)--(3.3200,2.3600);
\draw[edge] (2.6600,0.4800)--(2.6600,3.5800);
\fill[mainblue] (2.6600,1.8800) circle[radius=2.25pt] node[below right=4pt,text=black,inner sep=3pt] {$I$};
\node[right=4pt,text=black,inner sep=3pt] at (4.4600,1.8800) {$a$};
\node[right=4pt,text=black,inner sep=3pt] at (3.3200,2.3600) {$b$};
\node[above=4pt,text=black,inner sep=3pt] at (2.6600,3.5800) {$c$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x5.north) {$\displaystyle I\in a\cap b\cap c$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

### Dạng 05. Xác định thiết diện

**Bảng 4.8. Xác định thiết diện của hình chóp và lăng trụ**

| Thiết diện của hình chóp / lăng trụ | Điều kiện |
|---|---|
| Đỉnh thiết diện | Giao điểm của mặt phẳng cắt với cạnh của hình (hoặc đỉnh nằm trong mặt phẳng cắt) |
| Cạnh thiết diện | Đoạn giao tuyến của mặt phẳng cắt với một mặt của hình |
| Hai đỉnh trên cùng một mặt | Nối thành cạnh nếu chúng là hai đầu mút của đoạn giao tuyến trên mặt đó |
| Mặt phẳng cắt song song đường thẳng $a$ | Giao tuyến với mặt phẳng chứa $a$ song song $a$ (nếu có giao tuyến) |
| Mặt phẳng cắt song song đáy | Thiết diện đồng dạng với đáy hình chóp |

**★ Thiết diện song song đáy hình chóp** ($M\in SA$, $N\in SB$, $P\in SC$, $Q\in SD$)

$$
\boxed{\begin{aligned}(MNPQ)\parallel(ABCD)&\Rightarrow \frac{SM}{SA}=\frac{SN}{SB}=\frac{SP}{SC}=\frac{SQ}{SD}=k\\\frac{MN}{AB}=\frac{NP}{BC}=\frac{PQ}{CD}&=\frac{QM}{DA}=k\\\frac{S_{MNPQ}}{S_{ABCD}}&=k^2\quad(0<k<1)\end{aligned}}
$$

**Hình 4.13. Thiết diện tam giác song song với đáy**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\path[sectionfill] (0.5267,1.7756)--(2.4167,1.7756)--(3.1592,2.3156)--cycle;
\draw[edge] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000)--(1.1450,3.8600)--(0.0000,0.0000);
\draw[edge] (1.1450,3.8600)--(3.5000,0.0000);
\draw[hidden] (0.0000,0.0000)--(4.8750,1.0000);
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$A$};
\node[below right=4pt,text=black,inner sep=3pt] at (3.5000,0.0000) {$B$};
\node[right=4pt,text=black,inner sep=3pt] at (4.8750,1.0000) {$C$};
\node[above=4pt,text=black,inner sep=3pt] at (1.1450,3.8600) {$S$};
\draw[main] (0.5267,1.7756)--(2.4167,1.7756);
\draw[main] (2.4167,1.7756)--(3.1592,2.3156);
\draw[main,dashed] (3.1592,2.3156)--(0.5267,1.7756);
\fill[mainblue] (0.5267,1.7756) circle[radius=2.25pt] node[left=4pt,text=black,inner sep=3pt] {$M$};
\fill[mainblue] (2.4167,1.7756) circle[radius=2.25pt] node[below right=4pt,text=black,inner sep=3pt] {$N$};
\fill[mainblue] (3.1592,2.3156) circle[radius=2.25pt] node[right=4pt,text=black,inner sep=3pt] {$P$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle (MNP)\parallel(ABC)$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.14. Thiết diện tứ giác song song với đáy**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x25]
\path[sectionfill] (0.5725,1.9300)--(2.3225,1.9300)--(3.0100,2.4300)--(1.2600,2.4300)--cycle;
\draw[edge] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000)--(1.1450,3.8600)--(0.0000,0.0000);
\draw[edge] (1.1450,3.8600)--(3.5000,0.0000);
\draw[hidden] (0.0000,0.0000)--(1.3750,1.0000)--(4.8750,1.0000);
\draw[hidden] (1.1450,3.8600)--(1.3750,1.0000);
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$A$};
\node[below right=4pt,text=black,inner sep=3pt] at (3.5000,0.0000) {$B$};
\node[right=4pt,text=black,inner sep=3pt] at (4.8750,1.0000) {$C$};
\node[above left=4pt,text=black,inner sep=3pt] at (1.3750,1.0000) {$D$};
\node[above=4pt,text=black,inner sep=3pt] at (1.1450,3.8600) {$S$};
\draw[main] (0.5725,1.9300)--(2.3225,1.9300);
\draw[main] (2.3225,1.9300)--(3.0100,2.4300);
\draw[main,dashed] (3.0100,2.4300)--(1.2600,2.4300);
\draw[main,dashed] (1.2600,2.4300)--(0.5725,1.9300);
\fill[mainblue] (0.5725,1.9300) circle[radius=2.25pt] node[left=4pt,text=black,inner sep=3pt] {$M$};
\fill[mainblue] (2.3225,1.9300) circle[radius=2.25pt] node[below right=4pt,text=black,inner sep=3pt] {$N$};
\fill[mainblue] (3.0100,2.4300) circle[radius=2.25pt] node[right=4pt,text=black,inner sep=3pt] {$P$};
\fill[mainblue] (1.2600,2.4300) circle[radius=2.25pt] node[above=4pt,text=black,inner sep=3pt] {$Q$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x25.north) {$\displaystyle (MNPQ)\parallel(ABCD)$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.15. Thiết diện ngũ giác của hình chóp tứ giác**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\path[sectionfill] (0.9338,3.1480)--(1.9090,2.6077)--(4.2425,0.5400)--(2.2212,1.0000)--(1.2919,2.0332)--cycle;
\draw[edge] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000)--(1.1450,3.8600)--(0.0000,0.0000);
\draw[edge] (1.1450,3.8600)--(3.5000,0.0000);
\draw[hidden] (0.0000,0.0000)--(1.3750,1.0000)--(4.8750,1.0000);
\draw[hidden] (1.1450,3.8600)--(1.3750,1.0000);
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$A$};
\node[below right=4pt,text=black,inner sep=3pt] at (3.5000,0.0000) {$B$};
\node[right=4pt,text=black,inner sep=3pt] at (4.8750,1.0000) {$C$};
\node[above left=4pt,text=black,inner sep=3pt] at (1.3750,1.0000) {$D$};
\node[above=4pt,text=black,inner sep=3pt] at (1.1450,3.8600) {$S$};
\draw[main] (0.9338,3.1480)--(1.9090,2.6077);
\draw[main] (1.9090,2.6077)--(4.2425,0.5400);
\draw[main,dashed] (4.2425,0.5400)--(2.2212,1.0000);
\draw[main,dashed] (2.2212,1.0000)--(1.2919,2.0332);
\draw[main,dashed] (1.2919,2.0332)--(0.9338,3.1480);
\fill[mainblue] (0.9338,3.1480) circle[radius=2.25pt] node[left=4pt,text=black,inner sep=3pt] {$M$};
\fill[mainblue] (1.9090,2.6077) circle[radius=2.25pt] node[above right=4pt,text=black,inner sep=3pt] {$N$};
\fill[mainblue] (4.2425,0.5400) circle[radius=2.25pt] node[right=4pt,text=black,inner sep=3pt] {$P$};
\fill[mainblue] (2.2212,1.0000) circle[radius=2.25pt] node[below=4pt,text=black,inner sep=3pt] {$Q$};
\fill[mainblue] (1.2919,2.0332) circle[radius=2.25pt] node[left=4pt,text=black,inner sep=3pt] {$R$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle (MNPQR)$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

## Bài 11. Hai đường thẳng song song

### Dạng 06. Vị trí tương đối và chứng minh hai đường thẳng song song

**Bảng 4.9. Vị trí tương đối của hai đường thẳng**

| Vị trí của hai đường thẳng | Điều kiện |
|---|---|
| Trùng nhau | $a=b$ |
| Cắt nhau | $a\cap b=\{I\}$ |
| Song song | Đồng phẳng và không có điểm chung |
| Chéo nhau | Không đồng phẳng |

$$
\boxed{\begin{cases}a\parallel c\\b\parallel c\\a\ne b\end{cases}\Rightarrow a\parallel b}
$$

**Bảng 4.10. Định lý và dấu hiệu hai đường thẳng song song**

| Định lý / dấu hiệu | Điều kiện |
|---|---|
| Đường song song duy nhất qua $M$ | $M\notin a\Rightarrow\exists!\ b:\ M\in b,\ b\parallel a$ |
| Hình học phẳng | Đường trung bình; Thalès đảo; hai cạnh đối hình bình hành (xem cuối chương) |
| ★ Hai đường chéo nhau | $a\subset(P)$, $b\cap(P)=\{I\}$, $I\notin a$ |

**Hình 4.16. Hai đường thẳng trùng nhau**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.535,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\path[plane] (-0.9228,-0.2784)--(4.1572,-0.2784)--(6.2428,1.2384)--(1.1628,1.2384)--cycle;
\draw[main] (0.9825,0.4600)--(4.2325,0.4600);
\node[above=4pt,text=black,inner sep=3pt] at (4.2325,0.4600) {$a=b$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.1990,-0.0660) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle a=b$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.17. Hai đường thẳng cắt nhau**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.535,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x5]
\path[plane] (-0.9228,-0.2784)--(4.1572,-0.2784)--(6.2428,1.2384)--(1.1628,1.2384)--cycle;
\draw[main] (0.9550,0.4400)--(4.2050,0.4400);
\draw[aux] (1.9825,0.0600)--(3.1100,0.8800);
\fill[black] (2.5050,0.4400) circle[radius=2.25pt] node[below right=4pt,text=black,inner sep=3pt] {$I$};
\node[above=4pt,text=black,inner sep=3pt] at (4.2050,0.4400) {$a$};
\node[above=4pt,text=black,inner sep=3pt] at (3.1100,0.8800) {$b$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.1990,-0.0660) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x5.north) {$\displaystyle a\cap b=\{I\}$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.18. Hai đường thẳng song song**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.535,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\path[plane] (-0.9228,-0.2784)--(4.1572,-0.2784)--(6.2428,1.2384)--(1.1628,1.2384)--cycle;
\draw[main] (0.7075,0.2600)--(3.9575,0.2600);
\draw[aux] (1.3400,0.7200)--(4.5900,0.7200);
\node[above=4pt,text=black,inner sep=3pt] at (3.9575,0.2600) {$a$};
\node[above=4pt,text=black,inner sep=3pt] at (4.5900,0.7200) {$b$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.1990,-0.0660) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle a\parallel b$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.19. Hai đường thẳng chéo nhau**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.115,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\coordinate (A) at (0,0); \coordinate (B) at (5.2,0); \coordinate (C) at (4.25,2.05); \coordinate (S) at (1.65,4.1);
\draw[edge] (A)--(S)--(B)--(C)--(S);
\draw[hidden] (A)--(C);
\draw[main] (A)--(B); \draw[aux] (S)--(C);
\foreach \p/\pos in {A/below left,B/below right,C/right,S/above}{\fill[black] (\p) circle[radius=2pt] node[\pos=6pt] {$\p$};}
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=12pt]panel0.north) {$AB\not\parallel SC,\quad AB\cap SC=\emptyset$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

### Dạng 07. Định lý ba giao tuyến và giao tuyến song song

**Định lý ba giao tuyến** (ba mặt phẳng phân biệt, ba giao tuyến phân biệt)

$$
\boxed{\begin{cases}(P)\cap(Q)=a\\(Q)\cap(R)=b\\(R)\cap(P)=c\end{cases}\Rightarrow\left[\begin{array}{l}a,b,c\text{ đồng quy}\\a\parallel b\parallel c\end{array}\right.}
$$

**Hệ quả**

$$
\boxed{\begin{cases}a\subset(P),\ b\subset(Q)\\a\parallel b\\(P)\cap(Q)=d\end{cases}\Rightarrow d\parallel a\parallel b\ \text{hoặc }d=a\ \text{hoặc }d=b}
$$

$$
\boxed{\begin{cases}I\in(P)\cap(Q)\\a\subset(P),\ b\subset(Q)\\a\parallel b,\ I\notin a\cup b\end{cases}\Rightarrow (P)\cap(Q)=d,\ I\in d,\ d\parallel a\parallel b}
$$

**Hình 4.20. Ba giao tuyến đồng quy**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\path[plane] (1.7500,0.7000)--(4.6500,0.7000)--(6.0250,1.7000)--(3.1250,1.7000)--cycle;
\path[planeB] (1.7500,0.7000)--(3.1250,1.7000)--(3.1250,4.3000)--(1.7500,3.3000)--cycle;
\path[plane] (1.7500,0.7000)--(4.6500,0.7000)--(4.6500,3.3000)--(1.7500,3.3000)--cycle;
\draw[main] (1.7500,0.7000)--(4.6500,0.7000);
\draw[aux] (1.7500,0.7000)--(3.1250,1.7000);
\draw[main] (1.7500,0.7000)--(1.7500,3.3000);
\fill[black] (1.7500,0.7000) circle[radius=2.25pt] node[below left=4pt,text=black,inner sep=3pt] {$I$};
\node[right=4pt,text=black,inner sep=3pt] at (4.6500,0.7000) {$a$};
\node[right=4pt,text=black,inner sep=3pt] at (3.1250,1.7000) {$b$};
\node[above=4pt,text=black,inner sep=3pt] at (1.7500,3.3000) {$c$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle I\in a\cap b\cap c$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.21. Ba giao tuyến đôi một song song**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.068,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x4]
\path[plane] (0.1100,0.0800)--(4.1100,0.0800)--(5.4300,1.1400)--(1.4300,1.1400)--cycle;
\path[planeB] (1.4300,1.1400)--(5.4300,1.1400)--(4.5500,2.9000)--(0.5500,2.9000)--cycle;
\path[plane] (0.1100,0.0800)--(4.1100,0.0800)--(4.5500,2.9000)--(0.5500,2.9000)--cycle;
\draw[main] (0.1100,0.0800)--(4.1100,0.0800);
\node[right=4pt,text=black,inner sep=3pt] at (4.1100,0.0800) {$a$};
\draw[main] (1.4300,1.1400)--(5.4300,1.1400);
\node[right=4pt,text=black,inner sep=3pt] at (5.4300,1.1400) {$b$};
\draw[main] (0.5500,2.9000)--(4.5500,2.9000);
\node[right=4pt,text=black,inner sep=3pt] at (4.5500,2.9000) {$c$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x4.north) {$\displaystyle a\parallel b\parallel c$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.22. Giao tuyến đi qua đỉnh và song song hai cạnh đáy**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\draw[edge] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000)--(1.1450,3.8600)--(0.0000,0.0000);
\draw[edge] (1.1450,3.8600)--(3.5000,0.0000);
\draw[hidden] (0.0000,0.0000)--(1.3750,1.0000)--(4.8750,1.0000);
\draw[hidden] (1.1450,3.8600)--(1.3750,1.0000);
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$A$};
\node[below right=4pt,text=black,inner sep=3pt] at (3.5000,0.0000) {$B$};
\node[right=4pt,text=black,inner sep=3pt] at (4.8750,1.0000) {$C$};
\node[above left=4pt,text=black,inner sep=3pt] at (1.3750,1.0000) {$D$};
\node[above=4pt,text=black,inner sep=3pt] at (1.1450,3.8600) {$S$};
\draw[main] (0.0000,0.0000)--(3.5000,0.0000);
\draw[main,dashed] (1.3750,1.0000)--(4.8750,1.0000);
\draw[aux] (0.0450,3.8600)--(4.3450,3.8600);
\node[right=4pt,text=black,inner sep=3pt] at (4.3450,3.8600) {$d$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle d=(SAB)\cap(SCD),\ d\parallel AB\parallel CD$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

## Bài 12. Đường thẳng và mặt phẳng song song

### Dạng 08. Chứng minh đường thẳng song song với mặt phẳng

**Bảng 4.11. Vị trí tương đối của đường thẳng và mặt phẳng**

| Vị trí tương đối | Điều kiện |
|---|---|
| $a\subset(P)$ | Mọi điểm của $a$ thuộc $(P)$ |
| $a\cap(P)=\{I\}$ | Có đúng một điểm chung |
| $a\parallel(P)$ | Không có điểm chung |

**Dấu hiệu nhận biết**

$$
\boxed{\begin{cases}a\parallel b\\b\subset(P)\\a\not\subset(P)\end{cases}\Rightarrow a\parallel(P)}
$$

**Định lý giao tuyến**

$$
\boxed{\begin{cases}a\parallel(P)\\a\subset(Q)\\(P)\cap(Q)=b\end{cases}\Rightarrow a\parallel b}
$$

$$
\boxed{\begin{cases}a\parallel(P),\ a\parallel(Q)\\(P)\cap(Q)=d\end{cases}\Rightarrow a\parallel d}
$$

**Bảng 4.12. Tính chất đường thẳng song song với mặt phẳng**

| Tính chất | Kết luận |
|---|---|
| $a,b$ chéo nhau | Tồn tại duy nhất $(P)$ chứa $a$ và song song $b$ |
| $a\subset(Q)$, $(P)\parallel(Q)$ | $a\parallel(P)$ |

**Hình 4.23. Đường thẳng nằm trong mặt phẳng**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.535,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\path[plane] (-0.9228,-0.2784)--(4.1572,-0.2784)--(6.2428,1.2384)--(1.1628,1.2384)--cycle;
\draw[main] (1.0050,0.4400)--(4.2050,0.4400);
\node[above=4pt,text=black,inner sep=3pt] at (4.2050,0.4400) {$a$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.1990,-0.0660) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle a\subset(P)$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.24. Đường thẳng cắt mặt phẳng**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.535,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x5]
\path[plane] (-0.9228,-0.2784)--(4.1572,-0.2784)--(6.2428,1.2384)--(1.1628,1.2384)--cycle;
\draw[aux,dashed] (2.4050,-0.9500)--(2.4050,0.4400);
\draw[aux] (2.4050,0.4400)--(2.4050,2.4400);
\fill[black] (2.4050,0.4400) circle[radius=2.25pt] node[right=4pt,text=black,inner sep=3pt] {$I$};
\node[above=4pt,text=black,inner sep=3pt] at (2.4050,2.4400) {$a$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.1990,-0.0660) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x5.north) {$\displaystyle a\cap(P)=\{I\}$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.25. Dấu hiệu đường thẳng song song với mặt phẳng**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\begin{tikzpicture}[x=1cm,y=1cm,font=\Large,text=black,line cap=round,line join=round,
edge/.style={draw=black,line width=1.05pt},hidden/.style={draw=black!65,line width=.85pt,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!65,line width=1pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!3,line width=1.05pt},
heading/.style={font=\Large\bfseries\boldmath}]

\node[heading] at (0,3.9) {$a\parallel(P)$};
\path[plane] (-6.2,-1.65)--(4.1,-1.65)--(6.2,1.65)--(-4.1,1.65)--cycle;
\draw[main] (-3.7,-.15)--(4.15,-.15) node[right=8pt] {$b$};
\draw[main] (-3.7,2.7)--(4.15,2.7) node[right=8pt] {$a$};
\foreach \y in {-.15,2.7}{\draw[black,line width=1.25pt] (.0,\y-.12)--(.18,\y)--(.0,\y+.12) (.2,\y-.12)--(.38,\y)--(.2,\y+.12);}
\node at (-4.9,-1.03) {$(P)$};
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-7pt,yshift=-7pt]current bounding box.south west) rectangle ([xshift=7pt,yshift=7pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.26. Định lý giao tuyến khi đường thẳng song song với mặt phẳng**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.535,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x5]
\path[plane] (-0.9228,-0.2784)--(4.1572,-0.2784)--(6.2428,1.2384)--(1.1628,1.2384)--cycle;
\path[planeB] (0.5000,0.3000)--(4.8200,0.3000)--(4.8200,2.9100)--(0.5000,2.9100)--cycle;
\draw[main] (0.8600,0.4800)--(4.4600,0.4800);
\draw[aux] (1.1100,2.1300)--(4.2600,2.1300);
\node[right=4pt,text=black,inner sep=3pt] at (4.4600,0.4800) {$b$};
\node[right=4pt,text=black,inner sep=3pt] at (4.2600,2.1300) {$a$};
\node[right=4pt,text=black,inner sep=3pt] at (1.0100,2.4800) {$(Q)$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.1990,-0.0660) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x5.north) {$\displaystyle (P)\cap(Q)=b\parallel a$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

## Bài 13. Hai mặt phẳng song song

### Dạng 09. Chứng minh hai mặt phẳng song song

**Bảng 4.13. Vị trí tương đối của hai mặt phẳng**

| Vị trí tương đối | Điều kiện |
|---|---|
| Trùng nhau | $(P)=(Q)$ |
| Cắt nhau | $(P)\cap(Q)=d$ |
| Song song | $(P)\cap(Q)=\emptyset$ |

**Dấu hiệu nhận biết**

$$
\boxed{\begin{cases}a,b\subset(P)\\a\cap b=\{I\}\\a\parallel(Q),\ b\parallel(Q)\end{cases}\Rightarrow(P)\parallel(Q)}
$$

$$
\boxed{\begin{cases}a,b\subset(P),\ a\cap b=\{I\}\\a',b'\subset(Q),\ a'\cap b'=\{J\}\\a\parallel a',\ b\parallel b'\\(P)\ne(Q)\end{cases}\Rightarrow(P)\parallel(Q)}\quad\text{★}
$$

**Bảng 4.14. Tính chất hai mặt phẳng song song**

| Tính chất | Điều kiện / kết luận |
|---|---|
| Mặt phẳng song song duy nhất qua $A$ | $A\notin(P)\Rightarrow\exists!\ (Q): A\in(Q),\ (Q)\parallel(P)$ |
| Mặt phẳng song song duy nhất qua $d$ | $d\parallel(P)\Rightarrow\exists!\ (Q):d\subset(Q),\ (Q)\parallel(P)$ |
| Đường thẳng trong mặt phẳng song song | $(P)\parallel(Q),\ a\subset(P)\Rightarrow a\parallel(Q)$ |
| Tính chất bắc cầu | $(P)\parallel(R),\ (Q)\parallel(R),\ (P)\ne(Q)\Rightarrow(P)\parallel(Q)$ |
| Đường song song qua điểm | $A\in(Q),\ (Q)\parallel(P),\ A\in a,\ a\parallel(P)\Rightarrow a\subset(Q)$ |

**Tính chất giao tuyến**

$$
\boxed{\begin{cases}(P)\parallel(Q)\\(R)\cap(P)=a\end{cases}\Rightarrow (R)\cap(Q)=b,\ a\parallel b}
$$

$$
\boxed{\begin{cases}(P)\parallel(Q)\\a\parallel b\\a\cap(P)=\{A\},\ a\cap(Q)=\{B\}\\b\cap(P)=\{A'\},\ b\cap(Q)=\{B'\}\end{cases}\Rightarrow AB=A'B'}
$$

**Hình 4.27. Dấu hiệu hai mặt phẳng song song**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.535,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\path[plane] (-0.9228,-0.2784)--(4.1572,-0.2784)--(6.2428,1.2384)--(1.1628,1.2384)--cycle;
\path[planeB] (-0.9228,1.8716)--(4.1572,1.8716)--(6.2428,3.3884)--(1.1628,3.3884)--cycle;
\draw[aux] (0.9825,0.4600)--(4.2325,0.4600);
\draw[aux] (1.9825,0.0600)--(3.1100,0.8800);
\node[right=4pt,text=black,inner sep=3pt] at (4.2325,0.4600) {$a'$};
\node[above=4pt,text=black,inner sep=3pt] at (3.1100,0.8800) {$b'$};
\draw[main] (0.9825,2.6100)--(4.2325,2.6100);
\draw[main] (1.9825,2.2100)--(3.1100,3.0300);
\node[right=4pt,text=black,inner sep=3pt] at (4.2325,2.6100) {$a$};
\node[above=4pt,text=black,inner sep=3pt] at (3.1100,3.0300) {$b$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.1990,-0.0660) {$(Q)$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.1990,2.0840) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle (P)\parallel(Q)$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.28. Giao tuyến song song khi cắt hai mặt phẳng song song**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.535,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x5]
\path[plane] (-0.9228,-0.2784)--(4.1572,-0.2784)--(6.2428,1.2384)--(1.1628,1.2384)--cycle;
\path[plane] (-0.9228,1.8716)--(4.1572,1.8716)--(6.2428,3.3884)--(1.1628,3.3884)--cycle;
\path[planeB] (0.6800,-0.1720)--(4.6400,-0.1720)--(4.6400,3.4820)--(0.6800,3.4820)--cycle;
\draw[main] (1.0100,0.4800)--(4.3100,0.4800);
\node[right=4pt,text=black,inner sep=3pt] at (4.3100,0.4800) {$b$};
\draw[main] (1.0100,2.6300)--(4.3100,2.6300);
\node[right=4pt,text=black,inner sep=3pt] at (4.3100,2.6300) {$a$};
\node[text=black,inner sep=3pt] at (1.2100,2.9800) {$(R)$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.1990,-0.0660) {$(Q)$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.1990,2.0840) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x5.north) {$\displaystyle a\parallel b$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

### Dạng 10. Định lý Thalès trong không gian và tính tỉ số

**Định lý Thalès trong không gian**

$$
\boxed{\begin{gathered}(P)\parallel(Q)\parallel(R)\\d\cap(P)=\{A\},\quad d'\cap(P)=\{A'\}\\d\cap(Q)=\{B\},\quad d'\cap(Q)=\{B'\}\\d\cap(R)=\{C\},\quad d'\cap(R)=\{C'\}\\\Downarrow\\\frac{AB}{A'B'}=\frac{BC}{B'C'}=\frac{AC}{A'C'}\\\frac{AB}{BC}=\frac{A'B'}{B'C'},\qquad\frac{AB}{AC}=\frac{A'B'}{A'C'}\end{gathered}}
$$

**Hình 4.29. Ba mặt phẳng song song chắn trên hai cát tuyến**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\begin{tikzpicture}[x=1cm,y=1cm,font=\Large,text=black,line cap=round,line join=round,
edge/.style={draw=black,line width=1.05pt},hidden/.style={draw=black!65,line width=.85pt,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!65,line width=1pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!3,line width=1.05pt},
heading/.style={font=\Large\bfseries\boldmath}]

\node[heading] at (0,7.05) {$(P)\parallel(Q)\parallel(R)$};
\foreach \y/\lab in {0/R,2.6/Q,5.2/P}{
\begin{scope}[shift={(0,\y)}]
\path[plane] (-5.75,-.8)--(4.25,-.8)--(5.75,.8)--(-4.25,.8)--cycle;
\node at (-4.65,-.38) {$(\lab)$};
\end{scope}}
% Both transversal lines are affine projections of spatial straight lines.
\draw[main] (-2.65,-.65)--(-1.35,5.85) node[above=4pt] {$a$};
\draw[main] (3.35,-.65)--(1.4,5.85) node[above=4pt] {$b$};
\foreach \y/\x/\xx/\lab/\ll in {0/-2.52/3.155/C/C',2.6/-2.0/2.375/B/B',5.2/-1.48/1.595/A/A'}{
\fill[black] (\x,\y) circle[radius=2.5pt] node[left=9pt] {$\lab$};
\fill[black] (\xx,\y) circle[radius=2.5pt] node[right=9pt] {$\ll$};}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-7pt,yshift=-7pt]current bounding box.south west) rectangle ([xshift=7pt,yshift=7pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

### Dạng 11. Hình lăng trụ, hình hộp và hình chóp cụt

**Bảng 4.15. Tính chất hình lăng trụ**

| Hình lăng trụ $A_1\ldots A_n.A'_1\ldots A'_n$ | Tính chất |
|---|---|
| Hai đáy | Hai đa giác bằng nhau, nằm trong hai mặt phẳng song song |
| Cạnh bên | $A_1A'_1\parallel\cdots\parallel A_nA'_n$; $A_1A'_1=\cdots=A_nA'_n$ |
| Mặt bên | Các hình bình hành |
| Số đỉnh / cạnh / mặt | $2n$ / $3n$ / $n+2$ |
| Hình hộp | Lăng trụ có đáy là hình bình hành |
| Hình chóp cụt | Phần hình chóp giữa đáy và thiết diện song song đáy; hai đáy đồng dạng, mặt bên hình thang |

**Hình 4.30. Hình lăng trụ tam giác**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.014,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\draw[hidden] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000)--cycle;
\draw[edge] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000);
\draw[edge] (0.5875,2.7500)--(4.0875,2.7500)--(5.4625,3.7500)--cycle;
\draw[edge] (0.0000,0.0000)--(0.5875,2.7500);
\draw[edge] (3.5000,0.0000)--(4.0875,2.7500);
\draw[edge] (4.8750,1.0000)--(5.4625,3.7500);
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$A$};
\node[left=4pt,text=black,inner sep=3pt] at (0.5875,2.7500) {$A'$};
\node[below right=4pt,text=black,inner sep=3pt] at (3.5000,0.0000) {$B$};
\node[right=4pt,text=black,inner sep=3pt] at (4.0875,2.7500) {$B'$};
\node[right=4pt,text=black,inner sep=3pt] at (4.8750,1.0000) {$C$};
\node[above right=4pt,text=black,inner sep=3pt] at (5.4625,3.7500) {$C'$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle ABC.A'B'C'$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.31. Hình hộp**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.014,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x4]
\draw[hidden] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000)--(1.3750,1.0000)--cycle;
\draw[edge] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000);
\draw[edge] (0.5875,2.7500)--(4.0875,2.7500)--(5.4625,3.7500)--(1.9625,3.7500)--cycle;
\draw[edge] (0.0000,0.0000)--(0.5875,2.7500);
\draw[edge] (3.5000,0.0000)--(4.0875,2.7500);
\draw[edge] (4.8750,1.0000)--(5.4625,3.7500);
\draw[hidden] (1.3750,1.0000)--(1.9625,3.7500);
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$A$};
\node[left=4pt,text=black,inner sep=3pt] at (0.5875,2.7500) {$A'$};
\node[below right=4pt,text=black,inner sep=3pt] at (3.5000,0.0000) {$B$};
\node[right=4pt,text=black,inner sep=3pt] at (4.0875,2.7500) {$B'$};
\node[right=4pt,text=black,inner sep=3pt] at (4.8750,1.0000) {$C$};
\node[above right=4pt,text=black,inner sep=3pt] at (5.4625,3.7500) {$C'$};
\node[above left=4pt,text=black,inner sep=3pt] at (1.3750,1.0000) {$D$};
\node[above left=4pt,text=black,inner sep=3pt] at (1.9625,3.7500) {$D'$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x4.north) {$\displaystyle ABCD.A'B'C'D'$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**★ Hình hộp**

$$
\boxed{\begin{aligned}AB\parallel DC\parallel A'B'\parallel D'C',\quad &AB=DC=A'B'=D'C'\\AD\parallel BC\parallel A'D'\parallel B'C',\quad &AD=BC=A'D'=B'C'\end{aligned}}
$$

$$
\boxed{AC'\cap BD'\cap CA'\cap DB'=\{O\},\qquad AO=OC',\ BO=OD',\ CO=OA',\ DO=OB'}
$$

**Hình 4.32. Đường chéo hình hộp**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.014,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\draw[hidden] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000)--(1.3750,1.0000)--cycle;
\draw[edge] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000);
\draw[edge] (0.5875,2.7500)--(4.0875,2.7500)--(5.4625,3.7500)--(1.9625,3.7500)--cycle;
\draw[edge] (0.0000,0.0000)--(0.5875,2.7500);
\draw[edge] (3.5000,0.0000)--(4.0875,2.7500);
\draw[edge] (4.8750,1.0000)--(5.4625,3.7500);
\draw[hidden] (1.3750,1.0000)--(1.9625,3.7500);
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$A$};
\node[left=4pt,text=black,inner sep=3pt] at (0.5875,2.7500) {$A'$};
\node[below right=4pt,text=black,inner sep=3pt] at (3.5000,0.0000) {$B$};
\node[right=4pt,text=black,inner sep=3pt] at (4.0875,2.7500) {$B'$};
\node[right=4pt,text=black,inner sep=3pt] at (4.8750,1.0000) {$C$};
\node[above right=4pt,text=black,inner sep=3pt] at (5.4625,3.7500) {$C'$};
\node[above left=4pt,text=black,inner sep=3pt] at (1.3750,1.0000) {$D$};
\node[above left=4pt,text=black,inner sep=3pt] at (1.9625,3.7500) {$D'$};
\draw[main,dashed] (0.0000,0.0000)--(5.4625,3.7500);
\draw[main,dashed] (3.5000,0.0000)--(1.9625,3.7500);
\draw[main,dashed] (4.8750,1.0000)--(0.5875,2.7500);
\draw[main,dashed] (1.3750,1.0000)--(4.0875,2.7500);
\fill[mainblue] (2.7313,1.8750) circle[radius=2.25pt] node[above=4pt,text=black,inner sep=3pt] {$O$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle AC',BD',CA',DB'$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.33. Hình chóp cụt**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x5]
\draw[edge] (0.0000,0.0000)--(3.5000,0.0000)--(4.8750,1.0000);
\draw[hidden] (0.0000,0.0000)--(1.3750,1.0000)--(4.8750,1.0000);
\draw[edge] (0.5152,1.7370)--(2.4403,1.7370)--(3.1965,2.2870)--(1.2715,2.2870)--cycle;
\draw[edge] (0.0000,0.0000)--(0.5152,1.7370);
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$A$};
\node[left=4pt,text=black,inner sep=3pt] at (0.5152,1.7370) {$A'$};
\draw[edge] (3.5000,0.0000)--(2.4403,1.7370);
\node[below right=4pt,text=black,inner sep=3pt] at (3.5000,0.0000) {$B$};
\node[right=4pt,text=black,inner sep=3pt] at (2.4403,1.7370) {$B'$};
\draw[edge] (4.8750,1.0000)--(3.1965,2.2870);
\node[right=4pt,text=black,inner sep=3pt] at (4.8750,1.0000) {$C$};
\node[above right=4pt,text=black,inner sep=3pt] at (3.1965,2.2870) {$C'$};
\draw[hidden] (1.3750,1.0000)--(1.2715,2.2870);
\node[above left=4pt,text=black,inner sep=3pt] at (1.3750,1.0000) {$D$};
\node[above left=4pt,text=black,inner sep=3pt] at (1.2715,2.2870) {$D'$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x5.north) {$\displaystyle ABCD.A'B'C'D'$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

## Bài 14. Phép chiếu song song

### Dạng 12. Phép chiếu song song và hình biểu diễn

**Phép chiếu song song** lên $(P)$ theo phương $\Delta$ (phương chiếu không song song và không nằm trong $(P)$).

$$
\boxed{\begin{cases}M'\in(P)\\MM'\parallel\Delta\end{cases}\Rightarrow M'=\operatorname{proj}_{(P),\Delta}(M)\quad(M\notin(P))}
$$

**Bảng 4.16. Ảnh của các đối tượng qua phép chiếu song song**

| Đối tượng | Ảnh qua phép chiếu |
|---|---|
| Điểm $M\in(P)$ | $M'=M$ |
| Đường thẳng $a$ không cùng phương chiếu | Đường thẳng $a'$ |
| Đường thẳng cùng phương chiếu | Một điểm |
| Tia / đoạn thẳng không cùng phương chiếu | Tia / đoạn thẳng |
| Ba điểm thẳng hàng (không cùng phương chiếu) | Thẳng hàng, bảo toàn thứ tự |
| Hai đường song song không cùng phương chiếu | Song song hoặc trùng nhau |
| Trung điểm $M$ của $AB$ | $M'$ là trung điểm $A'B'$ nếu $A'\ne B'$ |

$$
\boxed{\frac{A'B'}{C'D'}=\frac{AB}{CD}}\qquad\text{($AB,CD$ cùng đường thẳng hoặc song song; không suy biến)}
$$

**Bảng 4.17. Hình biểu diễn của các hình phẳng**

| Hình phẳng | Hình biểu diễn không suy biến |
|---|---|
| Tam giác | Tam giác |
| Hình bình hành / chữ nhật / thoi / vuông | Hình bình hành |
| Hình thang | Hình thang |
| Đường tròn | Elip hoặc đường tròn |
| Không bảo toàn nói chung | Độ dài, góc, vuông góc, tỉ số hai đoạn không song song |

Mặt phẳng chứa hình có phương chiếu nằm trong hoặc song song với nó: ảnh có thể suy biến thành đường thẳng. Cạnh khuất vẽ nét đứt.

**Hình 4.34. Chiếu song song hình bình hành lên mặt phẳng**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.394,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\path[plane] (-1.0167,-0.3074)--(4.5713,-0.3074)--(6.8742,1.3674)--(1.2862,1.3674)--cycle;
\draw[main] (0.9575,0.2600)--(3.0075,0.2600)--(3.6950,0.7600)--(1.6450,0.7600)--cycle;
\draw[edge] (1.7065,2.6320)--(3.7565,2.6320)--(4.4440,3.1320)--(2.3940,3.1320)--cycle;
\draw[aux,->] (1.7065,2.6320)--(0.9575,0.2600);
\fill[mainblue] (0.9575,0.2600) circle[radius=2.25pt] node[below left=4pt,text=black,inner sep=3pt] {$A'$};
\fill[black] (1.7065,2.6320) circle[radius=2.25pt] node[below left=4pt,text=black,inner sep=3pt] {$A$};
\draw[aux,->] (3.7565,2.6320)--(3.0075,0.2600);
\fill[mainblue] (3.0075,0.2600) circle[radius=2.25pt] node[below right=4pt,text=black,inner sep=3pt] {$B'$};
\fill[black] (3.7565,2.6320) circle[radius=2.25pt] node[below right=4pt,text=black,inner sep=3pt] {$B$};
\draw[aux,->] (4.4440,3.1320)--(3.6950,0.7600);
\fill[mainblue] (3.6950,0.7600) circle[radius=2.25pt] node[right=4pt,text=black,inner sep=3pt] {$C'$};
\fill[black] (4.4440,3.1320) circle[radius=2.25pt] node[right=4pt,text=black,inner sep=3pt] {$C$};
\draw[aux,->] (2.3940,3.1320)--(1.6450,0.7600);
\fill[mainblue] (1.6450,0.7600) circle[radius=2.25pt] node[left=4pt,text=black,inner sep=3pt] {$D'$};
\fill[black] (2.3940,3.1320) circle[radius=2.25pt] node[left=4pt,text=black,inner sep=3pt] {$D$};
\draw[aux,->] (0.4915,2.5120)--(-0.2575,0.1400);
\node[above=4pt,text=black,inner sep=3pt] at (0.4915,2.5120) {$\Delta$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.2193,-0.0729) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle ABCD\longmapsto A'B'C'D'$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.35. Bảo toàn thứ tự và tỉ số trên cùng đường thẳng**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=1.458,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\path[plane] (-0.9633,-0.2784)--(4.4977,-0.2784)--(6.5833,1.2384)--(1.1223,1.2384)--cycle;
\draw[main] (0.8950,0.3600)--(2.0450,0.3600)--(3.9950,0.3600);
\draw[edge] (1.6440,2.7320)--(2.7940,2.7320)--(4.7440,2.7320);
\draw[aux,->] (1.6440,2.7320)--(0.8950,0.3600);
\fill[mainblue] (0.8950,0.3600) circle[radius=2.25pt] node[below=4pt,text=black,inner sep=3pt] {$A'$};
\fill[black] (1.6440,2.7320) circle[radius=2.25pt] node[above=4pt,text=black,inner sep=3pt] {$A$};
\draw[aux,->] (2.7940,2.7320)--(2.0450,0.3600);
\fill[mainblue] (2.0450,0.3600) circle[radius=2.25pt] node[below=4pt,text=black,inner sep=3pt] {$B'$};
\fill[black] (2.7940,2.7320) circle[radius=2.25pt] node[above=4pt,text=black,inner sep=3pt] {$B$};
\draw[aux,->] (4.7440,2.7320)--(3.9950,0.3600);
\fill[mainblue] (3.9950,0.3600) circle[radius=2.25pt] node[below=4pt,text=black,inner sep=3pt] {$C'$};
\fill[black] (4.7440,2.7320) circle[radius=2.25pt] node[above=4pt,text=black,inner sep=3pt] {$C$};
\node[anchor=west,text=black,inner sep=1pt] at (-0.2071,-0.0660) {$(P)$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle \frac{A'B'}{B'C'}=\frac{AB}{BC}$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

## Hình học phẳng bổ trợ

**Bảng 4.18. ★ Đường trung bình, Thalès và tam giác đồng dạng**

| Kiến thức | Giả thiết / kết luận |
|---|---|
| Đường trung bình tam giác $ABC$ | $M,N$ là trung điểm $AB,AC\Rightarrow MN\parallel BC,\ MN=BC/2$ |
| Đường trung bình hình thang $ABCD$ | $AB\parallel CD$, $M,N$ là trung điểm $AD,BC\Rightarrow MN\parallel AB\parallel CD,\ MN=(AB+CD)/2$ |
| Thalès thuận trong tam giác | $M,N$ nằm trên hai cạnh $AB,AC$; $MN\parallel BC\Rightarrow AM/AB=AN/AC=MN/BC$ |
| Thalès đảo | $M,N$ nằm trong hai cạnh $AB,AC$; $AM/AB=AN/AC$, $0<AM/AB<1\Rightarrow MN\parallel BC$ |
| Hệ quả | $MN\parallel BC\Rightarrow AM/MB=AN/NC$ (hai điểm trong cạnh) |
| Tam giác đồng dạng | g.g, c.g.c (hai cạnh tỉ lệ, góc xen giữa bằng nhau), c.c.c (ba cạnh tỉ lệ) |
| Trọng tâm $G$ | $M$ trung điểm $BC$, $AG=2GM=\dfrac23 AM$ |
| Hình bình hành | Hai cặp cạnh đối song song; hoặc một cặp cạnh đối song song và bằng nhau; hoặc hai đường chéo cắt nhau tại trung điểm mỗi đường |
| ★ Tỉ số diện tích đồng dạng | $\triangle ABC\sim\triangle A'B'C'$ tỉ số $k=AB/A'B'\Rightarrow S_{ABC}/S_{A'B'C'}=k^2$ |

$$
\boxed{AG=2GM=\frac23 AM,\qquad GM=\frac13 AM}
$$

**Bảng 4.19. Công thức diện tích hình phẳng**

| Hình | Diện tích |
|---|---|
| Tam giác | $S=\dfrac12 ah=\dfrac12 ab\sin C$ |
| Tam giác đều | $S=\dfrac{a^2\sqrt3}{4}$ |
| Hình bình hành | $S=ah=ab\sin\alpha$ |
| Hình thang | $S=\dfrac{(a+b)h}{2}$ |
| Hình chữ nhật / vuông | $S=ab$ / $S=a^2$ |
| Hai tam giác chung chiều cao | $S_1/S_2=a_1/a_2$ |
| Hai tam giác chung đáy | $S_1/S_2=h_1/h_2$ |

**Hình 4.36. Đường trung bình tam giác**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel0]
\draw[edge] (1.2500,2.6500)--(0.0000,0.0000)--(4.1500,0.0000)--cycle;
\draw[main] (0.6250,1.3250)--(2.7000,1.3250);
\fill[black] (1.2500,2.6500) circle[radius=2.25pt] node[above=4pt,text=black,inner sep=3pt] {$A$};
\fill[black] (0.0000,0.0000) circle[radius=2.25pt] node[below left=4pt,text=black,inner sep=3pt] {$B$};
\fill[black] (4.1500,0.0000) circle[radius=2.25pt] node[below right=4pt,text=black,inner sep=3pt] {$C$};
\fill[black] (0.6250,1.3250) circle[radius=2.25pt] node[left=4pt,text=black,inner sep=3pt] {$M$};
\fill[black] (2.7000,1.3250) circle[radius=2.25pt] node[right=4pt,text=black,inner sep=3pt] {$N$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel0.north) {$\displaystyle MN\parallel BC$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 4.37. Trọng tâm tam giác**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\definecolor{guidegray}{RGB}{112,112,112}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\Large,text=black,scale=2.150,
edge/.style={draw=black!90,line width=1.05pt},hidden/.style={edge,dash pattern=on 4pt off 3pt},
main/.style={draw=mainblue,line width=1.8pt},aux/.style={draw=auxred,line width=1.4pt},
guide/.style={draw=guidegray,line width=.95pt,dash pattern=on 4pt off 3pt},
plane/.style={draw=black!85,fill=mainblue!4,fill opacity=.6,line width=1pt},
planeB/.style={draw=black!85,fill=auxred!4,fill opacity=.6,line width=1pt},
sectionfill/.style={fill=mainblue!10,draw=none}]
\begin{scope}[local bounding box=panel6x1]
\draw[edge] (1.2500,2.6500)--(0.0000,0.0000)--(4.1500,0.0000)--cycle;
\draw[main] (1.2500,2.6500)--(2.0750,0.0000);
\draw[guide] (0.0000,0.0000)--(2.7000,1.3250);
\fill[mainblue] (1.8000,0.8833) circle[radius=2.25pt] node[right=4pt,text=black,inner sep=3pt] {$G$};
\fill[black] (2.0750,0.0000) circle[radius=2.25pt] node[below=4pt,text=black,inner sep=3pt] {$M$};
\node[above=4pt,text=black,inner sep=3pt] at (1.2500,2.6500) {$A$};
\node[below left=4pt,text=black,inner sep=3pt] at (0.0000,0.0000) {$B$};
\node[below right=4pt,text=black,inner sep=3pt] at (4.1500,0.0000) {$C$};
\node[anchor=south,font=\Large\bfseries\boldmath,inner sep=3pt] at ([yshift=13pt]panel6x1.north) {$\displaystyle AG=2GM$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] ([xshift=-8pt,yshift=-8pt]current bounding box.south west) rectangle ([xshift=8pt,yshift=8pt]current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

## Tài liệu tham khảo

1. *Toán 11 – Tập một, Kết nối tri thức với cuộc sống*, NXB Giáo dục Việt Nam, Chương IV, Bài 10–14.
2. *Tài liệu hình học không gian dành cho học sinh lớp 11*, Chương 1–2, tr. 3–124 .
3. Kiến thức hình học phẳng THCS và hệ thức lượng trong tam giác.

