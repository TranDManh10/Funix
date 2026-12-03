---
title: "Chương I – Hàm số lượng giác và phương trình lượng giác"
tags: [toan-11, luong-giac, cong-thuc]
---

# CHƯƠNG I. HÀM SỐ LƯỢNG GIÁC VÀ PHƯƠNG TRÌNH LƯỢNG GIÁC

> [!note] Quy ước
> $k\in\mathbb Z$; góc tính bằng radian nếu không có kí hiệu độ. Mọi công thức chỉ dùng khi các biểu thức xác định. **★**: công thức mở rộng / suy ra, phục vụ bài tập chuyên đề.

## Mục lục

- [[#Bài 1. Giá trị lượng giác của góc lượng giác]]
  - [[#Dạng 01. Góc lượng giác, đổi đơn vị và độ dài cung]]
  - [[#Dạng 02. Xét dấu và tính giá trị lượng giác]]
  - [[#Dạng 03. Góc có liên quan đặc biệt]]
  - [[#Dạng 04. Rút gọn và chứng minh đẳng thức]]
- [[#Bài 2. Công thức lượng giác]]
  - [[#Dạng 05. Công thức cộng, nhân đôi và hạ bậc]]
  - [[#Dạng 06. Biến đổi tích – tổng và kết hợp công thức]]
  - [[#Dạng 07. Biểu thức lượng giác trong tam giác]]
- [[#Bài 3. Hàm số lượng giác]]
  - [[#Dạng 08. Tập xác định và tính chất hàm số]]
  - [[#Dạng 09. Đồ thị hàm số lượng giác]]
  - [[#Dạng 10. Tập giá trị, GTLN và GTNN]]
- [[#Bài 4. Phương trình lượng giác cơ bản]]
  - [[#Dạng 11. Bốn phương trình lượng giác cơ bản]]
  - [[#Dạng 12. Phương trình lượng giác tổng hợp]]
- [[#Tài liệu tham khảo]]

## Bài 1. Giá trị lượng giác của góc lượng giác

### Dạng 01. Góc lượng giác, đổi đơn vị và độ dài cung


**Hình 1.1. Chiều quay của góc lượng giác (trái) — Độ dài cung tròn (phải)**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt,scale=2.12]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\begin{scope}[shift={(0,0)}]
\node[anchor=south,font=\Large\bfseries\boldmath, text=black] at (0,1.55) {$\displaystyle +\alpha,\;-\beta$};

\draw[black!90,line width=.95pt,->] (-1.23,0)--(1.28,0) node[right] {$x$};
\draw[black!90,line width=.95pt,->] (0,-1.20)--(0,1.23) node[above] {$y$};
\draw[black!90] (0,0) circle[radius=1];
\node[below left,inner sep=2pt] at (0,0) {$O$};
\draw[mainblue,line width=1.65pt] (0,0)--(60:1) node[above right] {$M$};
\draw[auxred,line width=1.65pt] (0,0)--(-45:1) node[below right] {$N$};
\draw[mainblue,line width=1.2pt,->] (.30,0) arc[start angle=0,end angle=60,radius=.30];
\draw[auxred,line width=1.2pt,->] (.43,0) arc[start angle=0,end angle=-45,radius=.43];
\node[mainblue] at (30:.53) {$+\alpha$};
\node[auxred] at (-24:.70) {$-\beta$};
\node[above right] at (1,0) {$A$};
\end{scope}
\begin{scope}[shift={(3.35,-0.45)}]
\node[anchor=south,font=\Large\bfseries\boldmath, text=black] at (0,2.0) {$\displaystyle \widehat{AB}\;(R,\alpha)$};


\draw[black!90] (0,0) node[below left] {$O$} -- (1.23,0) node[below right] {$A$};
\draw[black!90] (0,0)--(65:1.23) node[above] {$B$};
\draw[mainblue,line width=1.65pt,->] (1.23,0) arc[start angle=0,end angle=65,radius=1.23];
\draw[guidegray] (.33,0) arc[start angle=0,end angle=65,radius=.33];
\node at (32:.51) {$\alpha$}; \node[below] at (.62,0) {$R$};
\node[mainblue,right] at (32:1.26) {$\ell$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 1.1. Góc lượng giác và đổi đơn vị đo góc**

| Nội dung | Công thức |
|---|---|
| Các số đo cùng tia đầu, tia cuối | $\alpha+2k\pi$ hoặc $a^\circ+k360^\circ$ |
| Đổi độ sang radian | $\alpha=\dfrac{a\pi}{180}$ |
| Đổi radian sang độ | $a=\dfrac{180\alpha}{\pi}$ |
| Một vòng quay | $360^\circ=2\pi\ \text{rad}$ |
| Độ, phút, giây | $1^\circ=60',\quad 1'=60''$ |
| Đổi độ phút giây sang độ thập phân | $a^\circ b'c''=\left(a+\dfrac b{60}+\dfrac c{3600}\right)^\circ$ (số đo không âm) |

$$
\boxed{\begin{aligned}
\operatorname{sd}(Ou,Ov)+\operatorname{sd}(Ov,Ow)&=\operatorname{sd}(Ou,Ow)+2k\pi\\
\operatorname{sd}(Ou,Ov)&=\operatorname{sd}(Ou,Ow)-\operatorname{sd}(Ov,Ow)+2k\pi
\end{aligned}}
$$

**Bảng 1.2. Độ dài cung tròn và chuyển động quay**

| Đại lượng | Công thức |
|---|---|
| Độ dài cung tròn | $l=R\alpha=\dfrac{\pi Ra}{180}$ với góc không âm (độ dài cung quay: $R\lvert\alpha\rvert$) |
| ★ Quãng đường sau $N$ vòng | $s=2\pi RN$ (lăn không trượt) |
| ★ Số vòng quay | $N=\dfrac{s}{2\pi R}=\dfrac{\lvert\alpha\rvert}{2\pi}$ |
| ★ Tần số quay $f$ (vòng/đơn vị thời gian) | $N=ft$, độ lớn góc quay $\lvert\alpha\rvert=2\pi ft$ |
| ★ Vận tốc dài khi quay đều | $v=2\pi Rf$ |
| ★ Kim đồng hồ trong $t$ phút | Kim phút: $\lvert\alpha\rvert=\dfrac{2\pi t}{60}$; kim giờ: $\lvert\alpha\rvert=\dfrac{2\pi t}{720}$ |

Chiều ngược kim đồng hồ: dương; cùng chiều: âm.

### Dạng 02. Xét dấu và tính giá trị lượng giác


**Hình 1.2. Đường tròn lượng giác**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt,scale=3.22]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}

\node[anchor=south,font=\Large\bfseries\boldmath, text=black] at (0,1.67) {$\displaystyle M(\cos\alpha,\sin\alpha)$};
\draw[black!90,line width=.95pt,->] (-1.23,0)--(1.78,0) node[right] {$x$};
\draw[black!90,line width=.95pt,->] (0,-1.20)--(0,1.35) node[above] {$y$};
\draw[black!90] (0,0) circle[radius=1];
\node[below left] at (0,0) {$O$};
\coordinate (M) at (35:1); \coordinate (T) at (1,{tan(35)}); \coordinate (C) at ({1/tan(35)},1);
\draw[guidegray] (1,-.32)--(1,1.20); \draw[guidegray] (-.22,1)--(1.68,1);
\draw[guidegray,dashed,line width=.65pt] (M)--({cos(35)},0) (M)--(0,{sin(35)});
\draw[mainblue,line width=1.65pt] (0,0)--(35:1.82);
\draw[mainblue,line width=1.9pt] (0,0)--({cos(35)},0) node[midway,below] {$\cos\alpha$};
\draw[auxred,line width=1.9pt] (0,0)--(0,{sin(35)}) node[midway,left] {$\sin\alpha$};
\draw[auxred,line width=1.65pt] (1,0)--(T) node[midway,right] {$\tan\alpha$};
\draw[auxred,line width=1.65pt] (0,1)--(C) node[midway,above] {$\cot\alpha$};
\draw[mainblue,line width=1.2pt,->] (.30,0) arc[start angle=0,end angle=35,radius=.30];
\node[mainblue] at (17.5:.48) {$\alpha$};
\foreach \p/\lab/\pos in {M/M/above left,T/T/right,C/C/above right}{\fill[mainblue] (\p) circle[radius=.024] node[\pos] {$\lab$};}
\fill (1,0) circle[radius=.022] node[below right] {$A$};
\fill (-1,0) circle[radius=.022] node[below left] {$A'$};
\fill (0,1) circle[radius=.022] node[above left] {$B$};
\fill (0,-1) circle[radius=.022] node[below left] {$B'$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 1.3. Đường tròn lượng giác và tọa độ điểm biểu diễn**

| Đường tròn lượng giác | Giá trị / điều kiện |
|---|---|
| Tâm, bán kính, điểm gốc | $O(0;0),\ R=1,\ A(1;0)$ |
| Điểm biểu diễn | $M(\cos\alpha;\sin\alpha)$ |
| Cùng điểm biểu diễn | $\alpha-\beta=2k\pi$ |
| Sin, cos | $\sin\alpha=y_M,\quad\cos\alpha=x_M$ |

**Bảng 1.4. Dấu giá trị lượng giác theo góc phần tư**

| Góc phần tư | Khoảng góc sau khi quy về một vòng | $\sin$ | $\cos$ | $\tan$ | $\cot$ |
|---|---|:---:|:---:|:---:|:---:|
| I | $(0;\pi/2)$ | + | + | + | + |
| II | $(\pi/2;\pi)$ | + | − | − | − |
| III | $(\pi;3\pi/2)$ | − | − | + | + |
| IV | $(3\pi/2;2\pi)$ | − | + | − | − |


**Hình 1.3. Dấu theo bốn góc phần tư**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt,scale=3.25]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\node[anchor=south,font=\Large\bfseries\boldmath, text=black] at (0,1.52) {$\displaystyle \sin\alpha,\;\cos\alpha,\;\tan\alpha,\;\cot\alpha$};
\draw[black!90,line width=.95pt,->] (-1.23,0)--(1.28,0) node[right] {$x$};
\draw[black!90,line width=.95pt,->] (0,-1.20)--(0,1.23) node[above] {$y$};
\draw[black!90] (0,0) circle[radius=1];
\node[below left,inner sep=2pt] at (0,0) {$O$};
\foreach \xx/\yy/\q/\s/\c/\t in {.43/.43/I/+/+/+,-.43/.43/II/+/-/-,-.43/-.51/III/-/-/+,.43/-.51/IV/-/+/-}{
\node[mainblue,font=\large\bfseries] at (\xx,\yy+.31) {\q};
\node[anchor=center,inner sep=0pt] at (\xx,\yy-.02) {$\begin{array}{ll}\sin&\s\\\cos&\c\\\tan&\t\\\cot&\t\end{array}$};}

\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 1.5. Giá trị lượng giác của các góc đặc biệt**

| $\alpha$ | $0$ | $\pi/6$ | $\pi/4$ | $\pi/3$ | $\pi/2$ | $\pi$ | $3\pi/2$ |
|---|---|---|---|---|---|---|---|
| Độ | $0^\circ$ | $30^\circ$ | $45^\circ$ | $60^\circ$ | $90^\circ$ | $180^\circ$ | $270^\circ$ |
| $\sin\alpha$ | $0$ | $1/2$ | $\sqrt2/2$ | $\sqrt3/2$ | $1$ | $0$ | $-1$ |
| $\cos\alpha$ | $1$ | $\sqrt3/2$ | $\sqrt2/2$ | $1/2$ | $0$ | $-1$ | $0$ |
| $\tan\alpha$ | $0$ | $\sqrt3/3$ | $1$ | $\sqrt3$ | KXĐ | $0$ | KXĐ |
| $\cot\alpha$ | KXĐ | $\sqrt3$ | $1$ | $\sqrt3/3$ | $0$ | KXĐ | $0$ |

**Bảng 1.6. Hệ thức lượng giác cơ bản và điều kiện xác định**

| Công thức | Điều kiện |
|---|---|
| $\sin^2\alpha+\cos^2\alpha=1$ | Mọi $\alpha\in\mathbb R$ |
| $\tan\alpha=\dfrac{\sin\alpha}{\cos\alpha}$; $1+\tan^2\alpha=\dfrac1{\cos^2\alpha}$ | $\alpha\ne\dfrac\pi2+k\pi$ |
| $\cot\alpha=\dfrac{\cos\alpha}{\sin\alpha}$; $1+\cot^2\alpha=\dfrac1{\sin^2\alpha}$ | $\alpha\ne k\pi$ |
| $\tan\alpha\cot\alpha=1$ | $\alpha\ne\dfrac{k\pi}2$ |
| $-1\le\sin\alpha,\cos\alpha\le1$ | Mọi $\alpha$ |

**Bảng 1.7. Tính giá trị lượng giác từ giá trị đã biết**

| Đã biết | Tính tiếp |
|---|---|
| $\sin\alpha=s$ | $\cos\alpha=\pm\sqrt{1-s^2}$ |
| $\cos\alpha=c$ | $\sin\alpha=\pm\sqrt{1-c^2}$ |
| $\tan\alpha=t$ | $\cos^2\alpha=\dfrac1{1+t^2}$; $\sin\alpha=t\cos\alpha$ |
| $\cot\alpha=t$ | $\sin^2\alpha=\dfrac1{1+t^2}$; $\cos\alpha=t\sin\alpha$ |

Dấu của căn theo góc phần tư. KXĐ: không xác định.

### Dạng 03. Góc có liên quan đặc biệt


**Hình 1.4. Góc đối nhau (trái) — Góc bù nhau (phải)**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt,scale=2.12]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\begin{scope}[shift={(0.0,0)}]
\node[anchor=south,font=\Large\bfseries\boldmath, text=black] at (0,1.65) {$\displaystyle \alpha\;,\;-\alpha$};

\draw[black!90,line width=.95pt,->] (-1.23,0)--(1.28,0) node[right] {$x$};
\draw[black!90,line width=.95pt,->] (0,-1.20)--(0,1.23) node[above] {$y$};
\draw[black!90] (0,0) circle[radius=1];
\node[below left,inner sep=2pt] at (0,0) {$O$};
\draw[guidegray,dashed,line width=.65pt] (33:1)--(-33:1);
\draw[mainblue,line width=1.65pt] (0,0)--(33:1) node[above right,mainblue] {$\alpha$};
\fill[mainblue] (33:1) circle[radius=.024];
\draw[mainblue,line width=1.2pt,->] (.28,0) arc[start angle=0,end angle=33,radius=.28];
\draw[auxred,line width=1.65pt] (0,0)--(-33:1) node[below right,auxred] {$-\alpha$};
\fill[auxred] (-33:1) circle[radius=.024];
\draw[auxred,line width=1.2pt,->] (.52,0) arc[start angle=0,end angle=-33,radius=.52];
\end{scope}
\begin{scope}[shift={(3.4,0)}]
\node[anchor=south,font=\Large\bfseries\boldmath, text=black] at (0,1.65) {$\displaystyle \alpha\;,\;\pi-\alpha$};

\draw[black!90,line width=.95pt,->] (-1.23,0)--(1.28,0) node[right] {$x$};
\draw[black!90,line width=.95pt,->] (0,-1.20)--(0,1.23) node[above] {$y$};
\draw[black!90] (0,0) circle[radius=1];
\node[below left,inner sep=2pt] at (0,0) {$O$};
\draw[guidegray,dashed,line width=.65pt] (33:1)--(147:1);
\draw[mainblue,line width=1.65pt] (0,0)--(33:1) node[above right,mainblue] {$\alpha$};
\fill[mainblue] (33:1) circle[radius=.024];
\draw[mainblue,line width=1.2pt,->] (.28,0) arc[start angle=0,end angle=33,radius=.28];
\draw[auxred,line width=1.65pt] (0,0)--(147:1) node[above left,auxred] {$\pi-\alpha$};
\fill[auxred] (147:1) circle[radius=.024];
\draw[auxred,line width=1.2pt,->] (.52,0) arc[start angle=0,end angle=147,radius=.52];
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.5. Góc phụ nhau (trái) — Góc hơn kém $\pi$ (phải)**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt,scale=2.12]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\begin{scope}[shift={(0.0,0)}]
\node[anchor=south,font=\Large\bfseries\boldmath, text=black] at (0,1.65) {$\displaystyle \alpha\;,\;\frac{\pi}{2}-\alpha$};

\draw[black!90,line width=.95pt,->] (-1.23,0)--(1.28,0) node[right] {$x$};
\draw[black!90,line width=.95pt,->] (0,-1.20)--(0,1.23) node[above] {$y$};
\draw[black!90] (0,0) circle[radius=1];
\node[below left,inner sep=2pt] at (0,0) {$O$};
\draw[guidegray,dashed,line width=.65pt] (0,0)--(45:1.12); \draw[guidegray,dashed,line width=.65pt] (33:1)--(57:1);
\draw[mainblue,line width=1.65pt] (0,0)--(33:1) node[above right,mainblue] {$\alpha$};
\fill[mainblue] (33:1) circle[radius=.024];
\draw[mainblue,line width=1.2pt,->] (.28,0) arc[start angle=0,end angle=33,radius=.28];
\draw[auxred,line width=1.65pt] (0,0)--(57:1) node[above right,auxred,inner sep=2pt] {$\frac{\pi}{2}-\alpha$};
\fill[auxred] (57:1) circle[radius=.024];
\draw[auxred,line width=1.2pt,->] (.52,0) arc[start angle=0,end angle=57,radius=.52];
\end{scope}
\begin{scope}[shift={(3.4,0)}]
\node[anchor=south,font=\Large\bfseries\boldmath, text=black] at (0,1.65) {$\displaystyle \alpha\;,\;\pi+\alpha$};

\draw[black!90,line width=.95pt,->] (-1.23,0)--(1.28,0) node[right] {$x$};
\draw[black!90,line width=.95pt,->] (0,-1.20)--(0,1.23) node[above] {$y$};
\draw[black!90] (0,0) circle[radius=1];
\node[below right,inner sep=2pt] at (0,0) {$O$};

\draw[mainblue,line width=1.65pt] (0,0)--(33:1) node[above right,mainblue] {$\alpha$};
\fill[mainblue] (33:1) circle[radius=.024];
\draw[mainblue,line width=1.2pt,->] (.28,0) arc[start angle=0,end angle=33,radius=.28];
\draw[auxred,line width=1.65pt] (0,0)--(213:1) node[below left,auxred] {$\pi+\alpha$};
\fill[auxred] (213:1) circle[radius=.024];
\draw[auxred,line width=1.2pt,->] (.52,0) arc[start angle=0,end angle=213,radius=.52];
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 1.8. Hệ thức lượng giác của các góc liên quan đặc biệt**

| **Hệ thức** | Góc đối nhau<br>($\alpha$ và $-\alpha$) | Góc bù nhau<br>($\alpha$ và $\pi-\alpha$) | Góc phụ nhau<br>($\alpha$ và $\dfrac{\pi}{2}-\alpha$) | Góc hơn kém $\pi$<br>($\alpha$ và $\alpha+\pi$) |
|---|---|---|---|---|
| **$\sin$** | $\sin(-\alpha)=-\sin\alpha$ | $\sin(\pi-\alpha)=\sin\alpha$ | $\sin\left(\dfrac{\pi}{2}-\alpha\right)=\cos\alpha$ | $\sin(\alpha+\pi)=-\sin\alpha$ |
| **$\cos$** | $\cos(-\alpha)=\cos\alpha$ | $\cos(\pi-\alpha)=-\cos\alpha$ | $\cos\left(\dfrac{\pi}{2}-\alpha\right)=\sin\alpha$ | $\cos(\alpha+\pi)=-\cos\alpha$ |
| **$\tan$** | $\tan(-\alpha)=-\tan\alpha$ | $\tan(\pi-\alpha)=-\tan\alpha$ | $\tan\left(\dfrac{\pi}{2}-\alpha\right)=\cot\alpha$ | $\tan(\alpha+\pi)=\tan\alpha$ |
| **$\cot$** | $\cot(-\alpha)=-\cot\alpha$ | $\cot(\pi-\alpha)=-\cot\alpha$ | $\cot\left(\dfrac{\pi}{2}-\alpha\right)=\tan\alpha$ | $\cot(\alpha+\pi)=\cot\alpha$ |

$$
\boxed{\begin{aligned}
\sin\left(\frac{\pi}{2}+\alpha\right)&=\cos\alpha,&
\cos\left(\frac{\pi}{2}+\alpha\right)&=-\sin\alpha\\
\tan\left(\frac{\pi}{2}+\alpha\right)&=-\cot\alpha,&
\cot\left(\frac{\pi}{2}+\alpha\right)&=-\tan\alpha
\end{aligned}}
$$

$$
\boxed{\begin{aligned}
\sin(\alpha+2k\pi)&=\sin\alpha,\qquad\cos(\alpha+2k\pi)=\cos\alpha\\
\tan(\alpha+k\pi)&=\tan\alpha,\qquad\cot(\alpha+k\pi)=\cot\alpha
\end{aligned}}
$$

### Dạng 04. Rút gọn và chứng minh đẳng thức

**Bảng 1.9. Hệ thức rút gọn và chứng minh đẳng thức**

| Biểu thức | Công thức tương đương |
|---|---|
| Bình phương | $\sin^2x=1-\cos^2x;\quad\cos^2x=1-\sin^2x$ |
| Căn bậc hai | $\sqrt{\sin^2x}=\lvert\sin x\rvert;\quad\sqrt{\cos^2x}=\lvert\cos x\rvert$ |
| Tổng và hiệu | $(\sin x\pm\cos x)^2=1\pm2\sin x\cos x$ |
| ★ Bậc bốn | $\sin^4x+\cos^4x=1-2\sin^2x\cos^2x$ |
| ★ Bậc sáu | $\sin^6x+\cos^6x=1-3\sin^2x\cos^2x$ |
| ★ Phân thức đồng bậc | $\dfrac{a\sin x+b\cos x}{c\sin x+d\cos x}=\dfrac{a\tan x+b}{c\tan x+d}$ ($\cos x\ne0$, mẫu khác $0$) |

## Bài 2. Công thức lượng giác

### Dạng 05. Công thức cộng, nhân đôi và hạ bậc

**Bảng 1.10. Công thức cộng và hiệu hai góc**

| Hàm | Tổng hai góc | Hiệu hai góc |
|---|---|---|
| Cos | $\cos(a+b)=\cos a\cos b-\sin a\sin b$ | $\cos(a-b)=\cos a\cos b+\sin a\sin b$ |
| Sin | $\sin(a+b)=\sin a\cos b+\cos a\sin b$ | $\sin(a-b)=\sin a\cos b-\cos a\sin b$ |
| Tan | $\tan(a+b)=\dfrac{\tan a+\tan b}{1-\tan a\tan b}$ | $\tan(a-b)=\dfrac{\tan a-\tan b}{1+\tan a\tan b}$ |

**Bảng 1.11. Công thức nhân đôi và hạ bậc**

| Công thức nhân đôi | Công thức hạ bậc |
|---|---|
| $\sin2a=2\sin a\cos a$ | $\sin^2a=\dfrac{1-\cos2a}{2}$ |
| $\cos2a=\cos^2a-\sin^2a$ | $\cos^2a=\dfrac{1+\cos2a}{2}$ |
| $\cos2a=2\cos^2a-1=1-2\sin^2a$ | $\tan^2a=\dfrac{1-\cos2a}{1+\cos2a}$ |
| $\tan2a=\dfrac{2\tan a}{1-\tan^2a}$ | $\sin a\cos a=\dfrac12\sin2a$ |

### Dạng 06. Biến đổi tích – tổng và kết hợp công thức

**Bảng 1.12. Công thức tích thành tổng**

| Tích thành tổng |
|---|
| $\cos a\cos b=\dfrac12[\cos(a-b)+\cos(a+b)]$ |
| $\sin a\sin b=\dfrac12[\cos(a-b)-\cos(a+b)]$ |
| $\sin a\cos b=\dfrac12[\sin(a+b)+\sin(a-b)]$ |

**Bảng 1.13. Công thức tổng thành tích**

| Tổng thành tích |
|---|
| $\cos u+\cos v=2\cos\dfrac{u+v}{2}\cos\dfrac{u-v}{2}$ |
| $\cos u-\cos v=-2\sin\dfrac{u+v}{2}\sin\dfrac{u-v}{2}$ |
| $\sin u+\sin v=2\sin\dfrac{u+v}{2}\cos\dfrac{u-v}{2}$ |
| $\sin u-\sin v=2\cos\dfrac{u+v}{2}\sin\dfrac{u-v}{2}$ |

**Bảng 1.14. ★ Công thức kết hợp**

| Nội dung | Công thức |
|---|---|
| Nhân ba | $\sin3x=3\sin x-4\sin^3x$ |
| | $\cos3x=4\cos^3x-3\cos x$ |
| $S=\sin x+\cos x$ | $\sin2x=S^2-1$ |
| $D=\sin x-\cos x$ | $\sin2x=1-D^2$ |
| Lũy thừa bậc cao | $\sin^4x+\cos^4x=1-\dfrac12\sin^22x$ |
| | $\sin^6x+\cos^6x=1-\dfrac34\sin^22x$ |

$$
\boxed{\begin{aligned}
a\sin x+b\cos x&=R\sin(x+\varphi)\\
R&=\sqrt{a^2+b^2}>0\\
\cos\varphi&=\frac aR,\quad \sin\varphi=\frac bR
\end{aligned}}
$$

$$
\boxed{\sin x\pm\cos x=\sqrt2\sin\left(x\pm\frac\pi4\right)}
$$

### Dạng 07. Biểu thức lượng giác trong tam giác

**★ Mở rộng theo chuyên đề**

$$
\boxed{A+B+C=\pi,\qquad 0<A,B,C<\pi}
$$

**Bảng 1.15. ★ Hệ thức lượng giác trong tam giác**

| Nội dung | Hệ thức |
|---|---|
| Góc bù | $\sin(A+B)=\sin C$; $\cos(A+B)=-\cos C$ |
| Nửa góc | $\dfrac{A+B}{2}=\dfrac\pi2-\dfrac C2$ |
| Góc phụ | $\cos\dfrac{A+B}{2}=\sin\dfrac C2$; $\tan\dfrac{A+B}{2}=\cot\dfrac C2$ |
| Tang | $\tan A+\tan B+\tan C=\tan A\tan B\tan C$ (nếu cả ba tang xác định) |
| Côtang | $\cot A\cot B+\cot B\cot C+\cot C\cot A=1$ |
| Tam giác cân tại $C$ | $A=B$; tương đương $\sin A=\sin B$ hoặc $\cos A=\cos B$ |
| Tam giác vuông tại $C$ | $C=\pi/2\Leftrightarrow \cos C=0\Leftrightarrow \sin C=1$ |
| Tam giác đều | $A=B=C=\pi/3$ |

## Bài 3. Hàm số lượng giác

### Dạng 08. Tập xác định và tính chất hàm số

**Bảng 1.16. Tính chất bốn hàm số lượng giác**

| Hàm số | Tập xác định | Tập giá trị | Chẵn/lẻ | Chu kì |
|---|---|---|---|---|
| $\sin x$ | $\mathbb R$ | $[-1;1]$ | Lẻ | $2\pi$ |
| $\cos x$ | $\mathbb R$ | $[-1;1]$ | Chẵn | $2\pi$ |
| $\tan x$ | $\mathbb R\setminus\{\pi/2+k\pi\}$ | $\mathbb R$ | Lẻ | $\pi$ |
| $\cot x$ | $\mathbb R\setminus\{k\pi\}$ | $\mathbb R$ | Lẻ | $\pi$ |

**Bảng 1.17. Điều kiện xác định của biểu thức**

| Biểu thức chứa | Điều kiện xác định |
|---|---|
| $\tan u(x)$ | $u(x)\ne\pi/2+k\pi$ |
| $\cot u(x)$ | $u(x)\ne k\pi$ |
| $\dfrac{P(x)}{Q(x)}$ | $Q(x)\ne0$ |
| $\sqrt[2r]{Q(x)}$ ($r\in\mathbb N^*$) | $Q(x)\ge0$ |
| $\dfrac{P(x)}{\sqrt[2r]{Q(x)}}$ | $Q(x)>0$ |

**Bảng 1.18. Tính chẵn, lẻ và đối xứng đồ thị**

| Tính chất | Điều kiện trên miền đối xứng | Đối xứng đồ thị |
|---|---|---|
| Hàm chẵn | $f(-x)=f(x)$ với mọi $x\in D$ | Qua trục $Oy$ |
| Hàm lẻ | $f(-x)=-f(x)$ với mọi $x\in D$ | Qua gốc $O$ |
| Không chẵn, không lẻ | Miền không đối xứng hoặc không thỏa đẳng thức nào trong hai đẳng thức | Không có hai tính đối xứng trên |

**Bảng 1.19. Điều kiện chẵn, lẻ và tuần hoàn**

| Tính chất | Điều kiện |
|---|---|
| Miền đối xứng (chẵn/lẻ) | $x\in D\Rightarrow -x\in D$ |
| Tuần hoàn | $T>0;\quad x\pm T\in D;\quad f(x+T)=f(x),\ \forall x\in D$ |
| Chu kì | $T>0$ nhỏ nhất thỏa điều kiện tuần hoàn (nếu tồn tại) |
| ★ Tích / thương | Chẵn × chẵn, lẻ × lẻ: chẵn; chẵn × lẻ: lẻ (miền đối xứng) |
| ★ Tổng / hiệu | Chẵn ± chẵn: chẵn; lẻ ± lẻ: lẻ (miền đối xứng) |

**Bảng 1.20. ★ Chu kì của các hàm lượng giác biến đổi**

| ★ Hàm số ($A\omega\ne0$) | Chu kì |
|---|---|
| $A\sin(\omega x+\varphi)+B$ | $\dfrac{2\pi}{\lvert\omega\rvert}$ |
| $A\cos(\omega x+\varphi)+B$ | $\dfrac{2\pi}{\lvert\omega\rvert}$ |
| $A\tan(\omega x+\varphi)+B$ | $\dfrac{\pi}{\lvert\omega\rvert}$ |
| $A\cot(\omega x+\varphi)+B$ | $\dfrac{\pi}{\lvert\omega\rvert}$ |
| $\sin^2(\omega x+\varphi)$, $\cos^2(\omega x+\varphi)$ ($\omega\ne0$) | $\dfrac\pi{\lvert\omega\rvert}$ |

> [!note] ★ Chu kì
> Bội chung chu kì thành phần không nhất thiết là chu kì nhỏ nhất. Hàm hằng trên $\mathbb R$ không có chu kì nhỏ nhất.

### Dạng 09. Đồ thị hàm số lượng giác

**Hình 1.6. Liên hệ giữa đường tròn lượng giác và đồ thị hàm số $y=\sin x$**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,>=stealth,line cap=round,line join=round,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{145,40,40}
\definecolor{guidegray}{RGB}{145,145,145}
\tikzset{axis/.style={black,line width=.9pt,->},base/.style={black,line width=.9pt},curve/.style={mainblue,line width=1.65pt},projection/.style={auxred,dashed,line width=.95pt},guide/.style={guidegray,dashed,line width=.65pt}}
\draw[guide] (-0.18600,-1.55000)--(12.62080,-1.55000);
\draw[guide] (-0.18600,1.55000)--(12.62080,1.55000);
\draw[axis] (-1.85000,0.00000)--(2.20000,0.00000) node[right] {$u$};
\draw[axis] (0.00000,-1.78000)--(0.00000,1.90000) node[above] {$v$};
\draw[base] (0,0) circle[radius=1.55cm];
\node[below left,inner sep=4pt] at (0,0) {$O$};
\fill (0,0) circle[radius=1.3pt];
\draw[base,->] (.38,0) arc[start angle=0,end angle=30,radius=.38];
\node at (0.65683,0.17600) {$\alpha$};
\draw[base] (0,0)--(1.34234,0.77500);
\draw[guide] (1.34234,0.77500)--(1.34234,0.00000);
\draw[auxred,line width=1.7pt] (0,0)--(0.00000,0.77500);
\draw[projection] (0.00000,0.77500)--(1.34234,0.77500);
\node[left=4pt,auxred,fill=white,inner sep=2pt] at (0.00000,0.38750) {$\sin\alpha$};
\fill (0.00000,0.77500) circle[radius=1.5pt];
\draw[axis] (3.54000,0.00000)--(12.85080,0.00000) node[right] {$x$};
\draw[axis] (3.80000,-2.17000)--(3.80000,2.32000) node[above] {$y$};
\draw[base] (3.73500,-1.55000)--(3.86500,-1.55000);
\node[left=4pt,fill=white,inner sep=1pt] at (3.73500,-1.55000) {$-1$};
\draw[base] (3.73500,1.55000)--(3.86500,1.55000);
\node[left=4pt,fill=white,inner sep=1pt] at (3.73500,1.55000) {$1$};
\draw[base] (3.80000,-0.06000)--(3.80000,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (3.80000,-0.06500) {$0$};
\draw[base] (5.96770,-0.06000)--(5.96770,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (5.96770,-0.06500) {$\frac{\pi}{2}$};
\draw[base] (8.13540,-0.06000)--(8.13540,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (8.13540,-0.06500) {$\pi$};
\draw[base] (10.30310,-0.06000)--(10.30310,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (10.30310,-0.06500) {$\frac{3\pi}{2}$};
\draw[base] (12.47080,-0.06000)--(12.47080,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (12.47080,-0.06500) {$2\pi$};
\begin{scope}
\clip (3.80000,-2.17000) rectangle (12.47080,2.17000);
\draw[curve,samples=241,smooth,variable=\t,domain=0.00000000:6.28318531] plot ({3.8+1.38*\t},{1.55*(sin(deg(\t)))});
\end{scope}
\draw[projection] (1.34234,0.77500)--(4.52257,0.77500)--(4.52257,0.00000);
\fill[auxred] (4.52257,0.77500) circle[radius=2.4pt];
\node[below=4pt,auxred,inner sep=1.5pt] at (4.52257,-0.06500) {$\alpha$};
\node[above=3pt,auxred,fill=white,inner sep=1.5pt] at (2.65000,0.77500) {$\sin\alpha$};
\fill (1.34234,0.77500) circle[radius=2pt] node[above right,inner sep=5pt] {$M$};
\node[font=\Large\bfseries\boldmath] at (8.13540,3.22000) {$y=\sin x$};
\node[font=\large\boldmath] at (0.00000,3.22000) {$u^2+v^2=1$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Hình 1.7. Liên hệ giữa đường tròn lượng giác và đồ thị hàm số $y=\cos x$**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,>=stealth,line cap=round,line join=round,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{145,40,40}
\definecolor{guidegray}{RGB}{145,145,145}
\tikzset{axis/.style={black,line width=.9pt,->},base/.style={black,line width=.9pt},curve/.style={mainblue,line width=1.65pt},projection/.style={auxred,dashed,line width=.95pt},guide/.style={guidegray,dashed,line width=.65pt}}
\draw[guide] (-0.18600,-1.55000)--(12.62080,-1.55000);
\draw[guide] (-0.18600,1.55000)--(12.62080,1.55000);
\draw[axis] (1.79000,0.00000)--(-2.05000,0.00000) node[left] {$v$};
\draw[axis] (0.00000,-1.78000)--(0.00000,1.90000) node[above] {$u$};
\draw[base] (0,0) circle[radius=1.55cm];
\node[below right,inner sep=4pt] at (0,0) {$O$};
\draw[base,->] (0,.38) arc[start angle=90,end angle=150,radius=.38];
\node at (-0.34000,0.58890) {$\alpha$};
\draw[base] (0,0)--(-1.34234,0.77500);
\draw[guide] (-1.34234,0.77500)--(-1.34234,0.00000);
\draw[auxred,line width=1.7pt] (0,0)--(0.00000,0.77500);
\node[right=4pt,auxred,fill=white,inner sep=2pt] at (0.00000,0.38750) {$\cos\alpha$};
\fill (0.00000,0.77500) circle[radius=1.5pt];
\draw[axis] (3.54000,0.00000)--(12.85080,0.00000) node[right] {$x$};
\draw[axis] (3.80000,-2.17000)--(3.80000,2.32000) node[above] {$y$};
\draw[base] (3.73500,-1.55000)--(3.86500,-1.55000);
\node[left=4pt,fill=white,inner sep=1pt] at (3.73500,-1.55000) {$-1$};
\draw[base] (3.73500,1.55000)--(3.86500,1.55000);
\node[left=4pt,fill=white,inner sep=1pt] at (3.73500,1.55000) {$1$};
\draw[base] (3.80000,-0.06000)--(3.80000,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (3.80000,-0.06500) {$0$};
\draw[base] (5.96770,-0.06000)--(5.96770,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (5.96770,-0.06500) {$\frac{\pi}{2}$};
\draw[base] (8.13540,-0.06000)--(8.13540,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (8.13540,-0.06500) {$\pi$};
\draw[base] (10.30310,-0.06000)--(10.30310,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (10.30310,-0.06500) {$\frac{3\pi}{2}$};
\draw[base] (12.47080,-0.06000)--(12.47080,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (12.47080,-0.06500) {$2\pi$};
\begin{scope}
\clip (3.80000,-2.17000) rectangle (12.47080,2.17000);
\draw[curve,samples=241,smooth,variable=\t,domain=0.00000000:6.28318531] plot ({3.8+1.38*\t},{1.55*(cos(deg(\t)))});
\end{scope}
\draw[projection] (-1.34234,0.77500)--(5.24513,0.77500)--(5.24513,0.00000);
\fill[auxred] (5.24513,0.77500) circle[radius=2.4pt];
\node[below=4pt,auxred,inner sep=1.5pt] at (5.24513,-0.06500) {$\alpha$};
\node[above=3pt,auxred,fill=white,inner sep=1.5pt] at (2.65000,0.77500) {$\cos\alpha$};
\fill (-1.34234,0.77500) circle[radius=2pt] node[above left,inner sep=5pt] {$M$};
\node[font=\Large\bfseries\boldmath] at (8.13540,3.22000) {$y=\cos x$};
\node[font=\large\boldmath] at (0.00000,3.22000) {$u^2+v^2=1$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Hình 1.8. Liên hệ giữa đường tròn lượng giác và đồ thị hàm số $y=\tan x$**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,>=stealth,line cap=round,line join=round,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{145,40,40}
\definecolor{guidegray}{RGB}{145,145,145}
\tikzset{axis/.style={black,line width=.9pt,->},base/.style={black,line width=.9pt},curve/.style={mainblue,line width=1.65pt},projection/.style={auxred,dashed,line width=.95pt},guide/.style={guidegray,dashed,line width=.65pt}}
\draw[axis] (-1.85000,0.00000)--(2.20000,0.00000) node[right] {$u$};
\draw[axis] (0.00000,-1.78000)--(0.00000,1.90000) node[above] {$v$};
\draw[base] (0,0) circle[radius=1.55cm];
\node[below left,inner sep=4pt] at (0,0) {$O$};
\fill (0,0) circle[radius=1.3pt];
\draw[base,->] (.38,0) arc[start angle=0,end angle=55,radius=.38];
\node at (0.60317,0.31399) {$\alpha$};
\draw[base] (1.55000,-1.90000)--(1.55000,3.16600);
\node[below=4pt] at (1.55000,-1.90000) {$u=1$};
\draw[base] (0,0)--(1.55000,2.21363);
\draw[auxred,line width=1.9pt] (1.55000,0.00000)--(1.55000,2.21363);
\fill (1.55000,0.00000) circle[radius=1.7pt] node[below right,inner sep=5pt] {$A$};
\node[right=6pt,auxred] at (1.55000,1.10681) {$\tan\alpha$};
\draw[black!65,dashed,line width=.85pt] (3.83739,-3.28600)--(3.83739,3.28600);
\draw[black!65,dashed,line width=.85pt] (12.16261,-3.28600)--(12.16261,3.28600);
\draw[axis] (3.57739,0.00000)--(12.54261,0.00000) node[right] {$x$};
\draw[axis] (8.00000,-3.28600)--(8.00000,3.43600) node[above] {$y$};
\draw[base] (7.93500,-1.55000)--(8.06500,-1.55000);
\node[left=4pt,fill=white,inner sep=1pt] at (7.93500,-1.55000) {$-1$};
\draw[base] (7.93500,1.55000)--(8.06500,1.55000);
\node[left=4pt,fill=white,inner sep=1pt] at (7.93500,1.55000) {$1$};
\draw[base] (3.83739,-0.06000)--(3.83739,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (3.83739,-0.06500) {$-\frac{\pi}{2}$};
\draw[base] (8.00000,-0.06000)--(8.00000,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (8.00000,-0.06500) {$0$};
\draw[base] (12.16261,-0.06000)--(12.16261,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (12.16261,-0.06500) {$\frac{\pi}{2}$};
\begin{scope}
\clip (3.83739,-3.28600) rectangle (12.16261,3.28600);
\draw[curve,samples=241,smooth,variable=\t,domain=-1.45000000:1.45000000] plot ({8.0+2.65*\t},{1.55*(tan(deg(\t)))});
\end{scope}
\draw[projection] (1.55000,2.21363)--(10.54382,2.21363)--(10.54382,0.00000);
\fill[auxred] (10.54382,2.21363) circle[radius=2.4pt];
\node[below=4pt,auxred,inner sep=1.5pt] at (10.54382,-0.06500) {$\alpha$};
\node[above=3pt,auxred,fill=white,inner sep=1.5pt] at (3.10000,2.21363) {$\tan\alpha$};
\fill (0.88904,1.26969) circle[radius=2pt];
\node at (0.51904,1.73969) {$M$};
\fill[auxred] (1.55000,2.21363) circle[radius=2.2pt] node[above right,inner sep=5pt] {$T$};
\node[font=\Large\bfseries\boldmath] at (8.00000,4.33600) {$y=\tan x$};
\node[font=\large\boldmath] at (0.00000,4.33600) {$u^2+v^2=1$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Hình 1.9. Liên hệ giữa đường tròn lượng giác và đồ thị hàm số $y=\cot x$**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,>=stealth,line cap=round,line join=round,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{145,40,40}
\definecolor{guidegray}{RGB}{145,145,145}
\tikzset{axis/.style={black,line width=.9pt,->},base/.style={black,line width=.9pt},curve/.style={mainblue,line width=1.65pt},projection/.style={auxred,dashed,line width=.95pt},guide/.style={guidegray,dashed,line width=.65pt}}
\draw[axis] (1.79000,0.00000)--(-2.05000,0.00000) node[left] {$v$};
\draw[axis] (0.00000,-1.78000)--(0.00000,1.90000) node[below right,inner sep=3pt] {$u$};
\draw[base] (0,0) circle[radius=1.55cm];
\node[below right,inner sep=4pt] at (0,0) {$O$};
\draw[base,->] (0,.38) arc[start angle=90,end angle=125,radius=.38];
\node at (-0.20448,0.64853) {$\alpha$};
\draw[base] (-1.55000,-1.90000)--(-1.55000,3.16600);
\node[below=4pt] at (-1.55000,-1.90000) {$v=1$};
\draw[base] (0,0)--(-1.55000,2.21363);
\draw[auxred,line width=1.9pt] (-1.55000,0.00000)--(-1.55000,2.21363);
\fill (-1.55000,0.00000) circle[radius=1.7pt] node[below left,inner sep=5pt] {$B$};
\node[left=6pt,auxred] at (-1.55000,1.10681) {$\cot\alpha$};
\draw[black!65,dashed,line width=.85pt] (3.80000,-3.28600)--(3.80000,3.28600);
\draw[black!65,dashed,line width=.85pt] (12.12522,-3.28600)--(12.12522,3.28600);
\draw[axis] (3.54000,0.00000)--(12.50522,0.00000) node[right] {$x$};
\draw[axis,dashed] (3.80000,-3.28600)--(3.80000,3.43600) node[above] {$y$};
\draw[base] (3.73500,-1.55000)--(3.86500,-1.55000);
\node[left=4pt,fill=white,inner sep=1pt] at (3.73500,-1.55000) {$-1$};
\draw[base] (3.73500,1.55000)--(3.86500,1.55000);
\node[left=4pt,fill=white,inner sep=1pt] at (3.73500,1.55000) {$1$};
\draw[base] (3.80000,-0.06000)--(3.80000,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (3.80000,-0.06500) {$0$};
\draw[base] (7.96261,-0.06000)--(7.96261,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (7.96261,-0.06500) {$\frac{\pi}{2}$};
\draw[base] (12.12522,-0.06000)--(12.12522,0.06000);
\node[below=4pt,fill=white,inner sep=1.5pt] at (12.12522,-0.06500) {$\pi$};
\begin{scope}
\clip (3.80000,-3.28600) rectangle (12.12522,3.28600);
\draw[curve,samples=241,smooth,variable=\t,domain=0.12000000:3.02159265] plot ({3.8+2.65*\t},{1.55*(cos(deg(\t))/sin(deg(\t)))});
\end{scope}
\draw[projection] (-1.55000,2.21363)--(5.41879,2.21363)--(5.41879,0.00000);
\fill[auxred] (5.41879,2.21363) circle[radius=2.4pt];
\node[below=4pt,auxred,inner sep=1.5pt] at (5.41879,-0.06500) {$\alpha$};
\node[above=3pt,auxred,fill=white,inner sep=1.5pt] at (3.10000,2.21363) {$\cot\alpha$};
\fill (-0.88904,1.26969) circle[radius=2pt];
\node at (-0.51904,1.73969) {$M$};
\fill[auxred] (-1.55000,2.21363) circle[radius=2.2pt] node[above left,inner sep=5pt] {$C$};
\node[font=\Large\bfseries\boldmath] at (7.96261,4.33600) {$y=\cot x$};
\node[font=\large\boldmath] at (0.00000,4.33600) {$u^2+v^2=1$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 1.21. Khoảng đồng biến và nghịch biến**

| Hàm số | Đồng biến trên | Nghịch biến trên |
|---|---|---|
| $\sin x$ | $(-\pi/2+2k\pi;\pi/2+2k\pi)$ | $(\pi/2+2k\pi;3\pi/2+2k\pi)$ |
| $\cos x$ | $(-\pi+2k\pi;2k\pi)$ | $(2k\pi;\pi+2k\pi)$ |
| $\tan x$ | $(-\pi/2+k\pi;\pi/2+k\pi)$ | Không có khoảng |
| $\cot x$ | Không có khoảng | $(k\pi;\pi+k\pi)$ |

**Bảng 1.22. Điểm mốc của đồ thị trong một chu kì**

| Hàm | Điểm mốc $(x;y)$ trên một chu kì |
|---|---|
| Sin | $(0;0),(\pi/2;1),(\pi;0),(3\pi/2;-1),(2\pi;0)$ |
| Cos | $(0;1),(\pi/2;0),(\pi;-1),(3\pi/2;0),(2\pi;1)$ |
| Tan | $(-\pi/4;-1),(0;0),(\pi/4;1)$; không xác định tại $x=\pm\pi/2$ |
| Cot | $(\pi/4;1),(\pi/2;0),(3\pi/4;-1)$; không xác định tại $x=0,\pi$ |

**Bảng 1.23. Dấu của các hàm số lượng giác**

| Hàm | Dương khi | Âm khi |
|---|---|---|
| $\sin x$ | $x\in(2k\pi;\pi+2k\pi)$ | $x\in(\pi+2k\pi;2\pi+2k\pi)$ |
| $\cos x$ | $x\in(-\pi/2+2k\pi;\pi/2+2k\pi)$ | $x\in(\pi/2+2k\pi;3\pi/2+2k\pi)$ |
| $\tan x$ | $x\in(k\pi;\pi/2+k\pi)$ | $x\in(-\pi/2+k\pi;k\pi)$ |
| $\cot x$ | $x\in(k\pi;\pi/2+k\pi)$ | $x\in(\pi/2+k\pi;\pi+k\pi)$ |

**Bảng 1.24. ★ Đường tiệm cận đứng**

| Đường tiệm cận đứng (★) | Phương trình |
|---|---|
| $y=\tan x$ | $x=\dfrac\pi2+k\pi$ |
| $y=\cot x$ | $x=k\pi$ |

### Dạng 10. Tập giá trị, GTLN và GTNN

> [!note] Điều kiện
> Toàn miền xác định; $u=\omega x+\varphi$, $\omega\ne0$.

**Bảng 1.25. Giá trị lớn nhất và nhỏ nhất**

| Biểu thức | GTNN | GTLN |
|---|---|---|
| $\sin u$, $\cos u$ | $-1$ | $1$ |
| $\sin^{2r}u$, $\cos^{2r}u$ ($r\in\mathbb N^*$) | $0$ | $1$ |
| $\lvert\sin u\rvert$, $\lvert\cos u\rvert$ | $0$ | $1$ |
| $A\sin u+B$, $A\cos u+B$ | $B-\lvert A\rvert$ | $B+\lvert A\rvert$ |
| $a\sin x+b\cos x+c$ | $c-\sqrt{a^2+b^2}$ | $c+\sqrt{a^2+b^2}$ |
| $a\sin^2x+b\cos^2x+c$ | $c+\min(a,b)$ | $c+\max(a,b)$ |
| $\sin^4x+\cos^4x$ | $1/2$ | $1$ |
| $\sin^6x+\cos^6x$ | $1/4$ | $1$ |
| $\tan^2x$, $\cot^2x$ | $0$ | Không có |

**Bảng 1.26. Đặt ẩn phụ và điều kiện của ẩn**

| Biểu thức | Đặt ẩn | Điều kiện của ẩn trên toàn miền |
|---|---|---|
| Đa thức theo sin hoặc cos | $t=\sin x$ hoặc $t=\cos x$ | $-1\le t\le1$ |
| Đa thức theo bình phương sin hoặc cos | $t=\sin^2x$ hoặc $t=\cos^2x$ | $0\le t\le1$ |
| Đa thức theo $\sin x\pm\cos x$ | $t=\sin x\pm\cos x$ | $-\sqrt2\le t\le\sqrt2$ |
| Đa thức theo $\sin x\cos x$ | $t=\sin x\cos x$ | $-1/2\le t\le1/2$ |
| Biểu thức theo tan hoặc cot | $t=\tan x$ hoặc $t=\cot x$ | $t\in\mathbb R$, loại các giá trị làm mẫu bằng $0$ |

**Bảng 1.27. ★ Giá trị lớn nhất, nhỏ nhất của hàm bậc hai trên đoạn**

| ★ Hàm bậc hai trên đoạn | Giá trị cần so sánh |
|---|---|
| $F(t)=at^2+bt+c,\ a\ne0,\ t\in[p;q]$ | $F(p),\ F(q),\ F(-b/(2a))$ nếu $-b/(2a)\in[p;q]$ |

**★ Mô hình tuần hoàn thực tế**

$$
\boxed{y=A\sin(\omega t+\varphi)+B\quad\text{hoặc}\quad y=A\cos(\omega t+\varphi)+B}
$$

**Bảng 1.28. Đại lượng trong mô hình dao động điều hòa**

| Đại lượng | Công thức |
|---|---|
| Biên độ | $\lvert A\rvert$ |
| Giá trị trung tâm | $B$ |
| Chu kì | $T=2\pi/\lvert\omega\rvert$ |
| Tần số | $f=1/T=\lvert\omega\rvert/(2\pi)$ |
| Mức thấp nhất / cao nhất qua đủ chu kì | $B-\lvert A\rvert$ / $B+\lvert A\rvert$ |
| Khoảng biến thiên | $2\lvert A\rvert$ |
| Số chu kì trong thời gian $\Delta t$ | $\Delta t/T$ |

GTLN, GTNN phải đạt được trên miền đang xét.

## Bài 4. Phương trình lượng giác cơ bản

### Dạng 11. Bốn phương trình lượng giác cơ bản

**Bảng 1.29. Phép biến đổi phương trình và điều kiện**

| Phép biến đổi | Điều kiện |
|---|---|
| $A=B\Leftrightarrow A+C=B+C$ | $C$ xác định trên miền đang xét |
| $A=B\Leftrightarrow AC=BC$ | $C$ xác định và khác $0$ |
| $AB=0\Leftrightarrow A=0\text{ hoặc }B=0$ | Cả hai nhân tử xác định |
| $\dfrac{A}{B}=0\Leftrightarrow A=0,\ B\ne0$ | Giữ điều kiện mẫu |

**Bảng 1.30. Bốn phương trình lượng giác cơ bản**

| Phương trình | Điều kiện / góc chính $v$ | Nghiệm ($k\in\mathbb Z$) |
|---|---|---|
| $\sin u=m$ | $\lvert m\rvert\le1$; $v=\arcsin m\in[-\pi/2;\pi/2]$ | $\left[\begin{array}{l}u=v+2k\pi\\u=\pi-v+2k\pi\end{array}\right.$ |
| $\cos u=m$ | $\lvert m\rvert\le1$; $v=\arccos m\in[0;\pi]$ | $u=\pm v+2k\pi$ |
| $\tan u=m$ | $m\in\mathbb R$; $v=\arctan m\in(-\pi/2;\pi/2)$ | $u=v+k\pi$ |
| $\cot u=m$ | $m\in\mathbb R$; $v=\dfrac\pi2-\arctan m\in(0;\pi)$ | $u=v+k\pi$ |

> [!note] Quy ước
> $u$ là biểu thức chứa ẩn (ví dụ $2x$, $3x-\pi/4$); $v$ là góc so sánh, hoặc góc chính khi biết $m$. Nếu $\lvert m\rvert>1$, phương trình sin và cos vô nghiệm.

**Hình 1.10. Nghiệm phương trình sin và cos**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt,scale=2.12]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\begin{scope}[shift={(0.0,0)}]
\node[anchor=south,font=\Large\bfseries\boldmath, text=black] at (0,1.65) {$\displaystyle \sin u=\sin v$};

\draw[black!90,line width=.95pt,->] (-1.23,0)--(1.28,0) node[right] {$x$};
\draw[black!90,line width=.95pt,->] (0,-1.20)--(0,1.23) node[above] {$y$};
\draw[black!90] (0,0) circle[radius=1];
\node[below left,inner sep=2pt] at (0,0) {$O$};\draw[guidegray,dashed,line width=.65pt] (-1.13,{sin(36)})--(1.13,{sin(36)});\node[above left] at (0,{sin(36)}) {$m$};
\draw[mainblue,line width=1.65pt] (0,0)--(36:1);\fill[mainblue] (36:1) circle[radius=.024] node[above right,mainblue,inner sep=5pt] {$u=v$};
\draw[mainblue,line width=1.65pt] (0,0)--(144:1);\fill[mainblue] (144:1) circle[radius=.024] node[above left] {$u=\pi-v$};
\draw[mainblue,line width=1.2pt,->] (.32,0) arc[start angle=0,end angle=36,radius=.32];\node[mainblue] at (18.0:.51) {$v$};
\end{scope}
\begin{scope}[shift={(3.4,0)}]
\node[anchor=south,font=\Large\bfseries\boldmath, text=black] at (0,1.65) {$\displaystyle \cos u=\cos v$};

\draw[black!90,line width=.95pt,->] (-1.23,0)--(1.28,0) node[right] {$x$};
\draw[black!90,line width=.95pt,->] (0,-1.20)--(0,1.23) node[above] {$y$};
\draw[black!90] (0,0) circle[radius=1];
\node[below left,inner sep=2pt] at (0,0) {$O$};\draw[guidegray,dashed,line width=.65pt] ({cos(36)},-1.12)--({cos(36)},1.12);\node[below right] at ({cos(36)},0) {$m$};
\draw[mainblue,line width=1.65pt] (0,0)--(36:1);\fill[mainblue] (36:1) circle[radius=.024] node[above right,mainblue,inner sep=5pt] {$u=v$};
\draw[mainblue,line width=1.65pt] (0,0)--(-36:1);\fill[mainblue] (-36:1) circle[radius=.024] node[below right] {$u=-v$};
\draw[mainblue,line width=1.2pt,->] (.32,0) arc[start angle=0,end angle=36,radius=.32];\node[mainblue] at (18.0:.51) {$v$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 1.11. Nghiệm phương trình tan và cot**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt,scale=2.12]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\begin{scope}[shift={(0.0,0)}]
\node[anchor=south,font=\Large\bfseries\boldmath, text=black] at (0,1.65) {$\displaystyle \tan u=\tan v$};

\draw[black!90,line width=.95pt,->] (-1.23,0)--(1.28,0) node[right] {$x$};
\draw[black!90,line width=.95pt,->] (0,-1.20)--(0,1.23) node[above] {$y$};
\draw[black!90] (0,0) circle[radius=1];
\node[below right,inner sep=2pt] at (0,0) {$O$};\draw[guidegray] (1,-.22)--(1,1.15);\draw[auxred,line width=1.65pt] (1,0)--(1,{tan(36)}) node[midway,right] {$m$};\draw[mainblue,line width=1.65pt] (0,0)--(1,{tan(36)});\fill[auxred] (1,{tan(36)}) circle[radius=.024];
\draw[mainblue,line width=1.65pt] (0,0)--(36:1);\fill[mainblue] (36:1) circle[radius=.024] node[above left,mainblue,inner sep=5pt] {$u=v$};
\draw[mainblue,line width=1.65pt] (0,0)--(216:1);\fill[mainblue] (216:1) circle[radius=.024] node[below left] {$u=v+\pi$};
\draw[mainblue,line width=1.2pt,->] (.32,0) arc[start angle=0,end angle=36,radius=.32];\node[mainblue] at (18.0:.51) {$v$};
\end{scope}
\begin{scope}[shift={(3.4,0)}]
\node[anchor=south,font=\Large\bfseries\boldmath, text=black] at (0,1.65) {$\displaystyle \cot u=\cot v$};

\draw[black!90,line width=.95pt,->] (-1.23,0)--(1.28,0) node[right] {$x$};
\draw[black!90,line width=.95pt,->] (0,-1.20)--(0,1.23) node[above] {$y$};
\draw[black!90] (0,0) circle[radius=1];
\node[below right,inner sep=2pt] at (0,0) {$O$};\draw[guidegray] (-.20,1)--(1.18,1);\draw[auxred,line width=1.65pt] (0,1)--({1/tan(54)},1) node[midway,above] {$m$};\draw[mainblue,line width=1.65pt] (0,0)--({1/tan(54)},1);\fill[auxred] ({1/tan(54)},1) circle[radius=.024];
\draw[mainblue,line width=1.65pt] (0,0)--(54:1);\fill[mainblue] (54:1) circle[radius=.024] node[above left,mainblue,inner sep=5pt] {$u=v$};
\draw[mainblue,line width=1.65pt] (0,0)--(234:1);\fill[mainblue] (234:1) circle[radius=.024] node[below left] {$u=v+\pi$};
\draw[mainblue,line width=1.2pt,->] (.32,0) arc[start angle=0,end angle=54,radius=.32];\node[mainblue] at (27.0:.51) {$v$};
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

*Minh họa: $0<m<1$ (sin, cos); $m>0$ (tan, cot); các góc trên hình chưa cộng bội chu kì.*


**Bảng 1.31. Phương trình có hai vế cùng loại**

| Phương trình | Nghiệm tương đương ($k\in\mathbb Z$) |
|---|---|
| $\sin u=\sin v$ | $\left[\begin{array}{l}u=v+2k\pi\\u=\pi-v+2k\pi\end{array}\right.$ |
| $\cos u=\cos v$ | $u=\pm v+2k\pi$ |
| $\tan u=\tan v$ | $u=v+k\pi$ |
| $\cot u=\cot v$ | $u=v+k\pi$ |

Hai vế phải xác định (đặc biệt với tan và cot).

**Bảng 1.32. Nghiệm ứng với các giá trị đặc biệt**

| Phương trình | Nghiệm ($k\in\mathbb Z$) |
|---|---|
| $\sin u=0$ | $u=k\pi$ |
| $\sin u=1$ | $u=\dfrac\pi2+2k\pi$ |
| $\sin u=-1$ | $u=-\dfrac\pi2+2k\pi$ |
| $\cos u=0$ | $u=\dfrac\pi2+k\pi$ |
| $\cos u=1$ | $u=2k\pi$ |
| $\cos u=-1$ | $u=\pi+2k\pi$ |
| $\tan u=0$ | $u=k\pi$ |
| $\tan u=1$ | $u=\dfrac\pi4+k\pi$ |
| $\tan u=-1$ | $u=-\dfrac\pi4+k\pi$ |
| $\cot u=0$ | $u=\dfrac\pi2+k\pi$ |
| $\cot u=1$ | $u=\dfrac\pi4+k\pi$ |
| $\cot u=-1$ | $u=-\dfrac\pi4+k\pi$ |

**Bảng 1.33. Phương trình lượng giác theo đơn vị độ**

| Phương trình ($u,v$ tính bằng độ) | Nghiệm ($k\in\mathbb Z$) |
|---|---|
| $\sin u=\sin v$ | $\left[\begin{array}{l}u=v+k\cdot360^\circ\\u=180^\circ-v+k\cdot360^\circ\end{array}\right.$ |
| $\cos u=\cos v$ | $u=\pm v+k\cdot360^\circ$ |
| $\tan u=\tan v$ | $u=v+k\cdot180^\circ$ |
| $\cot u=\cot v$ | $u=v+k\cdot180^\circ$ |

**Bảng 1.34. Góc chính và phím máy tính**

| Phương trình | Góc chính $v$ (RAD) | Cách bấm máy tính |
|---|---|---|
| $\sin u=m$ | $v=\arcsin m$ | `SHIFT SIN(m)` |
| $\cos u=m$ | $v=\arccos m$ | `SHIFT COS(m)` |
| $\tan u=m$ | $v=\arctan m$ | `SHIFT TAN(m)` |
| $\cot u=m$ | $v=\dfrac\pi2-\arctan m$ | `π/2 - SHIFT TAN(m)` |

RAD: radian; DEG: độ. Ở chế độ DEG, với cot dùng `90 - SHIFT TAN(m)`. Nhấn `=` (hoặc `EXE`) để nhận $v$. Sin, cos: $\lvert m\rvert\le1$.

### Dạng 12. Phương trình lượng giác tổng hợp

**Bảng 1.35. ★ Các dạng phương trình lượng giác tổng hợp**

| ★ Dạng phương trình | Công thức / điều kiện |
|---|---|
| $F(u)=m,\ u=ax+b,\ a\ne0$ | $u=v+kT\Rightarrow x=\dfrac{v-b+kT}{a}$ (với mỗi họ nghiệm, $v$ là góc gốc của họ đó) |
| $\sin u=\cos v$ | $\sin u=\sin(\pi/2-v)$ |
| $\tan u=\cot v$ | $u=\pi/2-v+k\pi$ (hai vế xác định) |
| $P(\sin u)=0$, $P(\cos u)=0$ | $P(t)=0;\quad t\in[-1;1]$ |
| $P(\tan u)=0$, $P(\cot u)=0$ | $P(t)=0;\quad t\in\mathbb R$, giữ ĐKXĐ |
| $a\sin u+b\cos u=c$ | $R\sin(u+\varphi)=c;\quad R=\sqrt{a^2+b^2}>0$ (Dạng 06) |
| $a\sin^2u+b\sin u\cos u+c\cos^2u=0$ | $\cos u\ne0:\ at^2+bt+c=0,\ t=\tan u$ |
| | $\cos u=0:\ u=\pi/2+k\pi$ là nghiệm khi $a=0$ |
| $AB=0$ | $A=0$ hoặc $B=0$ (cả hai xác định) |
| $A/B=0$ | $A=0,\ B\ne0$ |

**★ Nghiệm trên khoảng, đoạn**

$$
\boxed{x=x_0+kT,\quad T>0}
$$

**Bảng 1.36. Điều kiện của chỉ số nguyên trên khoảng, đoạn**

| Miền nghiệm | Điều kiện của $k$ |
|---|---|
| $[a;b]$ | $\dfrac{a-x_0}{T}\le k\le\dfrac{b-x_0}{T}$ |
| $(a;b)$ | $\dfrac{a-x_0}{T}< k<\dfrac{b-x_0}{T}$ |
| $[a;b)$ | $\dfrac{a-x_0}{T}\le k<\dfrac{b-x_0}{T}$ |
| $(a;b]$ | $\dfrac{a-x_0}{T}< k\le\dfrac{b-x_0}{T}$ |

$$
\boxed{\begin{aligned}
N&=\max(0,k_{\max}-k_{\min}+1)\\
S&=N\frac{x_{\min}+x_{\max}}2\quad(N>0)
\end{aligned}}
$$

**Bảng 1.37. ★ Nghiệm biểu diễn trên đường tròn lượng giác**

| ★ Nghiệm trên đường tròn | Công thức |
|---|---|
| Hai nghiệm biểu diễn cùng điểm | $x_1-x_2=2k\pi$ |
| Họ nghiệm bước $T=2\pi p/q$, $p,q\in\mathbb N^*$ nguyên tố cùng nhau | $q$ điểm phân biệt |

> [!note] $k_{\min},k_{\max}$: hai số nguyên biên thỏa điều kiện. Không có số nguyên phù hợp: $N=0$. Nhiều họ nghiệm: lấy hợp, loại trùng.

**Bảng 1.38. ★ Điều kiện có nghiệm trên toàn miền**

| ★ Điều kiện có nghiệm trên toàn miền | Điều kiện |
|---|---|
| $\sin(ax+b)=m$, $\cos(ax+b)=m$, $a\ne0$ | $\lvert m\rvert\le1$ |
| $\tan(ax+b)=m$, $\cot(ax+b)=m$, $a\ne0$ | $m\in\mathbb R$ |
| $a\sin u+b\cos u=c$, $a^2+b^2>0$, $u$ nhận mọi giá trị thực | $c^2\le a^2+b^2$ |
| $P(\sin u)=0$, $P(\cos u)=0$, $u$ nhận mọi giá trị thực | $\exists t\in[-1;1]:P(t)=0$ |

## Tài liệu tham khảo

1. Bộ GD&ĐT, *Toán 11 – Tập một, Kết nối tri thức với cuộc sống*, NXB Giáo dục Việt Nam, Chương I, Bài 1–4, tr. 5–41 (trang in).
2. *Chuyên đề I – Toán 11 – Hàm số lượng giác và phương trình lượng giác*, tài liệu sưu tầm và biên soạn.
