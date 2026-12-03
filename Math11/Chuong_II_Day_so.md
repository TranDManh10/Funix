---
title: "Chương II – Dãy số, cấp số cộng và cấp số nhân"
tags: [toan-11, day-so, cap-so-cong, cap-so-nhan, cong-thuc]
---

# CHƯƠNG II. DÃY SỐ, CẤP SỐ CỘNG VÀ CẤP SỐ NHÂN

> [!note] Quy ước
> $n,k\in\mathbb N^*$; $S_n=u_1+\cdots+u_n$. **★**: công thức mở rộng / suy ra, phục vụ bài tập chuyên đề. Các hệ thức chỉ dùng khi biểu thức xác định.

## Mục lục

- [[#Bài 5. Dãy số]]
  - [[#Dạng 01. Xác định số hạng và số hạng tổng quát]]
  - [[#Dạng 02. Tính tăng, giảm và bị chặn]]
- [[#Bài 6. Cấp số cộng]]
  - [[#Dạng 03. Nhận biết và số hạng tổng quát]]
  - [[#Dạng 04. Tính chất và xác định cấp số cộng]]
  - [[#Dạng 05. Tổng cấp số cộng và ứng dụng]]
- [[#Bài 7. Cấp số nhân]]
  - [[#Dạng 06. Nhận biết và số hạng tổng quát]]
  - [[#Dạng 07. Tính chất và xác định cấp số nhân]]
  - [[#Dạng 08. Tổng cấp số nhân]]
  - [[#Dạng 09. Bài toán thực tế]]
- [[#Tài liệu tham khảo]]

## Bài 5. Dãy số

### Dạng 01. Xác định số hạng và số hạng tổng quát

**Bảng 2.1. Định nghĩa, ký hiệu và cách cho dãy số**

| Nội dung | Kí hiệu / công thức |
|---|---|
| Dãy số vô hạn | $u:\mathbb N^*\to\mathbb R,\quad n\mapsto u_n$ |
| Dãy số hữu hạn | $u_1,u_2,\ldots,u_N$ với $N\in\mathbb N^*$ |
| Số hạng đầu / thứ $k$ | $u_1$ / $u_k=u(k)$ |
| Số hạng tổng quát | $u_n=f(n)$ |
| Truy hồi bậc một | $u_1=a,\quad u_{n+1}=F(n,u_n)$ |
| Truy hồi bậc hai | $u_1=a,\ u_2=b,\quad u_{n+2}=F(n,u_{n+1},u_n)$ |
| Mô tả dãy số | Quy luật bằng lời; ví dụ các số lẻ dương: $u_n=2n-1$ |

**Bảng 2.2. Số hạng tổng quát của các dãy thường gặp**

| Dãy số thường gặp | Số hạng tổng quát |
|---|---|
| $1,2,3,\ldots$ | $u_n=n$ |
| $2,4,6,\ldots$ | $u_n=2n$ |
| $1,3,5,\ldots$ | $u_n=2n-1$ |
| $1,4,9,\ldots$ | $u_n=n^2$ |
| $-1,1,-1,1,\ldots$ | $u_n=(-1)^n$ |
| $1,-1,1,-1,\ldots$ | $u_n=(-1)^{n-1}$ |
| $1,\frac12,\frac13,\ldots$ | $u_n=\dfrac1n$ |
| ★ Fibonacci | $F_1=F_2=1,\quad F_{n+2}=F_{n+1}+F_n$ |
| ★ Giai thừa | $n!=1\cdot2\cdots n,\quad (n+1)!=(n+1)n!,\quad 0!=1$ |

**★ Các hệ thức tổng và truy hồi**

$$
\boxed{\begin{aligned}
S_n&=\sum_{k=1}^{n}u_k,\qquad S_0=0\\
u_n&=S_n-S_{n-1}\\
u_{n+1}-u_n&=a_n\ \Longrightarrow\ u_n=u_1+\sum_{k=1}^{n-1}a_k\\
u_{n+1}&=a_nu_n\ \Longrightarrow\ u_n=u_1\prod_{k=1}^{n-1}a_k
\end{aligned}}
$$

**Bảng 2.3. ★ Tổng hữu hạn và tổng rút gọn**

| ★ Tổng thường gặp | Công thức |
|---|---|
| $1+2+\cdots+n$ | $\dfrac{n(n+1)}2$ |
| $1+3+\cdots+(2n-1)$ | $n^2$ |
| $2+4+\cdots+2n$ | $n(n+1)$ |
| $1^2+2^2+\cdots+n^2$ | $\dfrac{n(n+1)(2n+1)}6$ |
| $1^3+2^3+\cdots+n^3$ | $\left[\dfrac{n(n+1)}2\right]^2$ |
| Tổng rút gọn | $\displaystyle\sum_{k=1}^{n}(v_k-v_{k+1})=v_1-v_{n+1}$ |
| Phân tích phân thức | $\dfrac1{k(k+1)}=\dfrac1k-\dfrac1{k+1}$ |
| Tổng phân thức | $\displaystyle\sum_{k=1}^n\dfrac1{k(k+1)}=1-\dfrac1{n+1}$ |
| ★ Công thức tổng quát | $\dfrac1{(k+a)(k+b)}=\dfrac1{b-a}\left(\dfrac1{k+a}-\dfrac1{k+b}\right),\quad a\ne b$ |

**★ Quy nạp toán học**

$$
\boxed{\left.\begin{aligned} &P(1)\text{ đúng}\\ &P(k)\Rightarrow P(k+1),\quad \forall k\ge1\end{aligned}\right\}\Rightarrow P(n)\text{ đúng},\ \forall n\ge1}
$$

### Dạng 02. Tính tăng, giảm và bị chặn

**Hình 2.1. Dãy tăng (trái) — Dãy giảm (phải)**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\begin{scope}
\node[anchor=south,font=\Large\bfseries\boldmath] at (2.750,4.150) {$\displaystyle u_n=n$};
\draw[guidegray!38,line width=.4pt] (0.991,0.000)--(0.991,3.600);
\node[below,inner sep=2pt] at (0.991,-0.080) {$1$};
\draw[guidegray!38,line width=.4pt] (1.982,0.000)--(1.982,3.600);
\node[below,inner sep=2pt] at (1.982,-0.080) {$2$};
\draw[guidegray!38,line width=.4pt] (2.973,0.000)--(2.973,3.600);
\node[below,inner sep=2pt] at (2.973,-0.080) {$3$};
\draw[guidegray!38,line width=.4pt] (3.964,0.000)--(3.964,3.600);
\node[below,inner sep=2pt] at (3.964,-0.080) {$4$};
\draw[guidegray!38,line width=.4pt] (4.955,0.000)--(4.955,3.600);
\node[below,inner sep=2pt] at (4.955,-0.080) {$5$};
\draw[guidegray!60,dashed,line width=.55pt] (0,1.200)--(5.500,1.200); \node[left,inner sep=3pt] at (0,1.200) {$2$};
\draw[guidegray!60,dashed,line width=.55pt] (0,2.400)--(5.500,2.400); \node[left,inner sep=3pt] at (0,2.400) {$4$};
\draw[black!90,line width=.95pt,->] (-.18,0)--(5.750,0) node[right] {$n$};
\draw[black!90,line width=.95pt,->] (0,-0.050)--(0,3.780) node[above] {$u_n$};
\node[below left,inner sep=3pt] at (0,0) {$O$};
\draw[guidegray,dashed,line width=.7pt] (0.991,0)--(0.991,0.600);
\draw[guidegray,dashed,line width=.7pt] (1.982,0)--(1.982,1.200);
\draw[guidegray,dashed,line width=.7pt] (2.973,0)--(2.973,1.800);
\draw[guidegray,dashed,line width=.7pt] (3.964,0)--(3.964,2.400);
\draw[guidegray,dashed,line width=.7pt] (4.955,0)--(4.955,3.000);
\fill[mainblue] (0.991,0.600) circle[radius=2.7pt];
\fill[mainblue] (1.982,1.200) circle[radius=2.7pt];
\fill[mainblue] (2.973,1.800) circle[radius=2.7pt];
\fill[mainblue] (3.964,2.400) circle[radius=2.7pt];
\fill[mainblue] (4.955,3.000) circle[radius=2.7pt];
\end{scope}
\begin{scope}[shift={(7.4,0)}]
\node[anchor=south,font=\Large\bfseries\boldmath] at (2.750,4.150) {$\displaystyle u_n=\frac1n$};
\draw[guidegray!38,line width=.4pt] (0.991,0.000)--(0.991,3.600);
\node[below,inner sep=2pt] at (0.991,-0.080) {$1$};
\draw[guidegray!38,line width=.4pt] (1.982,0.000)--(1.982,3.600);
\node[below,inner sep=2pt] at (1.982,-0.080) {$2$};
\draw[guidegray!38,line width=.4pt] (2.973,0.000)--(2.973,3.600);
\node[below,inner sep=2pt] at (2.973,-0.080) {$3$};
\draw[guidegray!38,line width=.4pt] (3.964,0.000)--(3.964,3.600);
\node[below,inner sep=2pt] at (3.964,-0.080) {$4$};
\draw[guidegray!38,line width=.4pt] (4.955,0.000)--(4.955,3.600);
\node[below,inner sep=2pt] at (4.955,-0.080) {$5$};
\draw[guidegray!60,dashed,line width=.55pt] (0,1.565)--(5.500,1.565); \node[left,inner sep=3pt] at (0,1.565) {$\frac12$};
\draw[guidegray!60,dashed,line width=.55pt] (0,3.130)--(5.500,3.130); \node[left,inner sep=3pt] at (0,3.130) {$1$};
\draw[black!90,line width=.95pt,->] (-.18,0)--(5.750,0) node[right] {$n$};
\draw[black!90,line width=.95pt,->] (0,-0.050)--(0,3.780) node[above] {$u_n$};
\node[below left,inner sep=3pt] at (0,0) {$O$};
\draw[guidegray,dashed,line width=.7pt] (0.991,0)--(0.991,3.130);
\draw[guidegray,dashed,line width=.7pt] (1.982,0)--(1.982,1.565);
\draw[guidegray,dashed,line width=.7pt] (2.973,0)--(2.973,1.043);
\draw[guidegray,dashed,line width=.7pt] (3.964,0)--(3.964,0.783);
\draw[guidegray,dashed,line width=.7pt] (4.955,0)--(4.955,0.626);
\fill[mainblue] (0.991,3.130) circle[radius=2.7pt];
\fill[mainblue] (1.982,1.565) circle[radius=2.7pt];
\fill[mainblue] (2.973,1.043) circle[radius=2.7pt];
\fill[mainblue] (3.964,0.783) circle[radius=2.7pt];
\fill[mainblue] (4.955,0.626) circle[radius=2.7pt];
\end{scope}

\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Hình 2.2. Dãy dao động (không phải dãy tăng, không phải dãy giảm)**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\node[anchor=south,font=\Large\bfseries\boldmath] at (6.150,2.350) {$\displaystyle u_n=(-1)^n$};
\draw[guidegray!38,line width=.4pt] (1.439,-1.800)--(1.439,1.800);
\node[below,inner sep=2pt] at (1.439,-1.880) {$1$};
\draw[guidegray!38,line width=.4pt] (2.877,-1.800)--(2.877,1.800);
\node[below,inner sep=2pt] at (2.877,-1.880) {$2$};
\draw[guidegray!38,line width=.4pt] (4.316,-1.800)--(4.316,1.800);
\node[below,inner sep=2pt] at (4.316,-1.880) {$3$};
\draw[guidegray!38,line width=.4pt] (5.754,-1.800)--(5.754,1.800);
\node[below,inner sep=2pt] at (5.754,-1.880) {$4$};
\draw[guidegray!38,line width=.4pt] (7.193,-1.800)--(7.193,1.800);
\node[below,inner sep=2pt] at (7.193,-1.880) {$5$};
\draw[guidegray!38,line width=.4pt] (8.632,-1.800)--(8.632,1.800);
\node[below,inner sep=2pt] at (8.632,-1.880) {$6$};
\draw[guidegray!38,line width=.4pt] (10.070,-1.800)--(10.070,1.800);
\node[below,inner sep=2pt] at (10.070,-1.880) {$7$};
\draw[guidegray!38,line width=.4pt] (11.509,-1.800)--(11.509,1.800);
\node[below,inner sep=2pt] at (11.509,-1.880) {$8$};
\draw[guidegray!60,dashed,line width=.55pt] (0,-1.241)--(12.300,-1.241); \node[left,inner sep=3pt] at (0,-1.241) {$-1$};
\draw[guidegray!60,dashed,line width=.55pt] (0,1.241)--(12.300,1.241); \node[left,inner sep=3pt] at (0,1.241) {$1$};
\draw[black!90,line width=.95pt,->] (-.18,0)--(12.550,0) node[right] {$n$};
\draw[black!90,line width=.95pt,->] (0,-1.850)--(0,1.980) node[above] {$u_n$};
\node[below left,inner sep=3pt] at (0,0) {$O$};
\draw[guidegray,dashed,line width=.7pt] (1.439,0)--(1.439,-1.241);
\draw[guidegray,dashed,line width=.7pt] (2.877,0)--(2.877,1.241);
\draw[guidegray,dashed,line width=.7pt] (4.316,0)--(4.316,-1.241);
\draw[guidegray,dashed,line width=.7pt] (5.754,0)--(5.754,1.241);
\draw[guidegray,dashed,line width=.7pt] (7.193,0)--(7.193,-1.241);
\draw[guidegray,dashed,line width=.7pt] (8.632,0)--(8.632,1.241);
\draw[guidegray,dashed,line width=.7pt] (10.070,0)--(10.070,-1.241);
\draw[guidegray,dashed,line width=.7pt] (11.509,0)--(11.509,1.241);
\fill[mainblue] (1.439,-1.241) circle[radius=2.7pt];
\fill[mainblue] (2.877,1.241) circle[radius=2.7pt];
\fill[mainblue] (4.316,-1.241) circle[radius=2.7pt];
\fill[mainblue] (5.754,1.241) circle[radius=2.7pt];
\fill[mainblue] (7.193,-1.241) circle[radius=2.7pt];
\fill[mainblue] (8.632,1.241) circle[radius=2.7pt];
\fill[mainblue] (10.070,-1.241) circle[radius=2.7pt];
\fill[mainblue] (11.509,1.241) circle[radius=2.7pt];

\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 2.4. Điều kiện dãy tăng, giảm và không đổi**

| Tính chất | Điều kiện (mọi $n$ có hai số hạng liên tiếp) |
|---|---|
| Dãy tăng | $u_{n+1}>u_n\iff u_{n+1}-u_n>0$ |
| Dãy giảm | $u_{n+1}<u_n\iff u_{n+1}-u_n<0$ |
| Dãy không đổi | $u_{n+1}=u_n$ |
| Dãy tăng, nếu $u_n>0$ | $\dfrac{u_{n+1}}{u_n}>1$ |
| Dãy giảm, nếu $u_n>0$ | $\dfrac{u_{n+1}}{u_n}<1$ |

**Bảng 2.5. Điều kiện phủ định tính tăng, giảm**

| Phủ định | Điều kiện |
|---|---|
| Không phải dãy tăng | $\exists k:\ u_{k+1}\le u_k$ |
| Không phải dãy giảm | $\exists k:\ u_{k+1}\ge u_k$ |

**Hình 2.3. Dãy bị chặn trên và dưới**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\node[anchor=south,font=\Large\bfseries\boldmath] at (5.750,2.750) {$\displaystyle u_n=\frac{(-1)^n}{n}$};
\draw[guidegray!38,line width=.4pt] (1.090,-2.200)--(1.090,2.200);
\node[below,inner sep=2pt] at (1.090,-2.280) {$1$};
\draw[guidegray!38,line width=.4pt] (2.180,-2.200)--(2.180,2.200);
\node[below,inner sep=2pt] at (2.180,-2.280) {$2$};
\draw[guidegray!38,line width=.4pt] (3.270,-2.200)--(3.270,2.200);
\node[below,inner sep=2pt] at (3.270,-2.280) {$3$};
\draw[guidegray!38,line width=.4pt] (4.360,-2.200)--(4.360,2.200);
\node[below,inner sep=2pt] at (4.360,-2.280) {$4$};
\draw[guidegray!38,line width=.4pt] (5.450,-2.200)--(5.450,2.200);
\node[below,inner sep=2pt] at (5.450,-2.280) {$5$};
\draw[guidegray!38,line width=.4pt] (6.540,-2.200)--(6.540,2.200);
\node[below,inner sep=2pt] at (6.540,-2.280) {$6$};
\draw[guidegray!38,line width=.4pt] (7.630,-2.200)--(7.630,2.200);
\node[below,inner sep=2pt] at (7.630,-2.280) {$7$};
\draw[guidegray!38,line width=.4pt] (8.720,-2.200)--(8.720,2.200);
\node[below,inner sep=2pt] at (8.720,-2.280) {$8$};
\draw[guidegray!38,line width=.4pt] (9.810,-2.200)--(9.810,2.200);
\node[below,inner sep=2pt] at (9.810,-2.280) {$9$};
\draw[guidegray!38,line width=.4pt] (10.900,-2.200)--(10.900,2.200);
\node[below,inner sep=2pt] at (10.900,-2.280) {$10$};
\draw[auxred,dashed,line width=1pt] (0,1.630)--(11.500,1.630) node[right,auxred] {$M=1$};
\draw[auxred,dashed,line width=1pt] (0,-1.630)--(11.500,-1.630) node[right,auxred] {$m=-1$};
\draw[black!90,line width=.95pt,->] (-.18,0)--(11.750,0) node[right] {$n$};
\draw[black!90,line width=.95pt,->] (0,-2.250)--(0,2.380) node[above] {$u_n$};
\node[below left,inner sep=3pt] at (0,0) {$O$};
\draw[guidegray,dashed,line width=.7pt] (1.090,0)--(1.090,-1.630);
\draw[guidegray,dashed,line width=.7pt] (2.180,0)--(2.180,0.815);
\draw[guidegray,dashed,line width=.7pt] (3.270,0)--(3.270,-0.543);
\draw[guidegray,dashed,line width=.7pt] (4.360,0)--(4.360,0.407);
\draw[guidegray,dashed,line width=.7pt] (5.450,0)--(5.450,-0.326);
\draw[guidegray,dashed,line width=.7pt] (6.540,0)--(6.540,0.272);
\draw[guidegray,dashed,line width=.7pt] (7.630,0)--(7.630,-0.233);
\draw[guidegray,dashed,line width=.7pt] (8.720,0)--(8.720,0.204);
\draw[guidegray,dashed,line width=.7pt] (9.810,0)--(9.810,-0.181);
\draw[guidegray,dashed,line width=.7pt] (10.900,0)--(10.900,0.163);
\fill[mainblue] (1.090,-1.630) circle[radius=2.7pt];
\fill[mainblue] (2.180,0.815) circle[radius=2.7pt];
\fill[mainblue] (3.270,-0.543) circle[radius=2.7pt];
\fill[mainblue] (4.360,0.407) circle[radius=2.7pt];
\fill[mainblue] (5.450,-0.326) circle[radius=2.7pt];
\fill[mainblue] (6.540,0.272) circle[radius=2.7pt];
\fill[mainblue] (7.630,-0.233) circle[radius=2.7pt];
\fill[mainblue] (8.720,0.204) circle[radius=2.7pt];
\fill[mainblue] (9.810,-0.181) circle[radius=2.7pt];
\fill[mainblue] (10.900,0.163) circle[radius=2.7pt];

\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 2.6. Điều kiện dãy số bị chặn**

| Tính chất | Điều kiện ($\forall n\in\mathbb N^*$) |
|---|---|
| Bị chặn trên | $\exists M\in\mathbb R:\ u_n\le M$ |
| Bị chặn dưới | $\exists m\in\mathbb R:\ u_n\ge m$ |
| Bị chặn | $\exists m,M\in\mathbb R:\ m\le u_n\le M$ |
| Điều kiện tương đương | $\exists C\ge0:\ \lvert u_n\rvert\le C$ |
| Dãy tăng | $u_n\ge u_1$ (bị chặn dưới) |
| Dãy giảm | $u_n\le u_1$ (bị chặn trên) |

**Bảng 2.7. ★ Xét tính tăng, giảm và bị chặn của các dạng thường gặp**

| ★ Dạng thường gặp | Hệ thức |
|---|---|
| $u_n=an+b$ | $u_{n+1}-u_n=a$ |
| $u_n=an^2+bn+c$ | $u_{n+1}-u_n=2an+a+b$ |
| $u_n=\dfrac{an+b}{cn+d}$ | $u_{n+1}-u_n=\dfrac{ad-bc}{(cn+d)(c(n+1)+d)}$ |
| Dãy dao động | $-1\le(-1)^n\le1$; $-1\le\sin n,\cos n\le1$ |
| Dãy truy hồi $u_{n+1}=F(u_n)$ | $u_1\in[m;M],\ F([m;M])\subseteq[m;M]\Rightarrow m\le u_n\le M$ |

## Bài 6. Cấp số cộng

### Dạng 03. Nhận biết và số hạng tổng quát

**Hình 2.4. Cấp số cộng với công sai không đổi**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\node[anchor=south,font=\Large\bfseries\boldmath] at (6.150,4.950) {$\displaystyle u_n=2+3(n-1)$};
\draw[guidegray!38,line width=.4pt] (2.216,0.000)--(2.216,4.400);
\node[below,inner sep=2pt] at (2.216,-0.080) {$1$};
\draw[guidegray!38,line width=.4pt] (4.432,0.000)--(4.432,4.400);
\node[below,inner sep=2pt] at (4.432,-0.080) {$2$};
\draw[guidegray!38,line width=.4pt] (6.649,0.000)--(6.649,4.400);
\node[below,inner sep=2pt] at (6.649,-0.080) {$3$};
\draw[guidegray!38,line width=.4pt] (8.865,0.000)--(8.865,4.400);
\node[below,inner sep=2pt] at (8.865,-0.080) {$4$};
\draw[guidegray!38,line width=.4pt] (11.081,0.000)--(11.081,4.400);
\node[below,inner sep=2pt] at (11.081,-0.080) {$5$};
\draw[guidegray!60,dashed,line width=.55pt] (0,0.550)--(12.300,0.550); \node[left,inner sep=3pt] at (0,0.550) {$2$};
\draw[guidegray!60,dashed,line width=.55pt] (0,2.200)--(12.300,2.200); \node[left,inner sep=3pt] at (0,2.200) {$8$};
\draw[guidegray!60,dashed,line width=.55pt] (0,3.850)--(12.300,3.850); \node[left,inner sep=3pt] at (0,3.850) {$14$};
\draw[black!90,line width=.95pt,->] (-.18,0)--(12.550,0) node[right] {$n$};
\draw[black!90,line width=.95pt,->] (0,-0.050)--(0,4.580) node[above] {$u_n$};
\node[below left,inner sep=3pt] at (0,0) {$O$};
\draw[guidegray,dashed,line width=.7pt] (2.216,0)--(2.216,0.550);
\draw[auxred,dashed,line width=.85pt] (2.216,0.550)--(4.432,0.550);\draw[auxred,line width=1pt,->] (4.432,0.550)--(4.432,1.375) node[midway,right,inner sep=2pt] {$+3$};
\draw[guidegray,dashed,line width=.7pt] (4.432,0)--(4.432,1.375);
\draw[auxred,dashed,line width=.85pt] (4.432,1.375)--(6.649,1.375);\draw[auxred,line width=1pt,->] (6.649,1.375)--(6.649,2.200) node[midway,right,inner sep=2pt] {$+3$};
\draw[guidegray,dashed,line width=.7pt] (6.649,0)--(6.649,2.200);
\draw[auxred,dashed,line width=.85pt] (6.649,2.200)--(8.865,2.200);\draw[auxred,line width=1pt,->] (8.865,2.200)--(8.865,3.025) node[midway,right,inner sep=2pt] {$+3$};
\draw[guidegray,dashed,line width=.7pt] (8.865,0)--(8.865,3.025);
\draw[auxred,dashed,line width=.85pt] (8.865,3.025)--(11.081,3.025);\draw[auxred,line width=1pt,->] (11.081,3.025)--(11.081,3.850) node[midway,right,inner sep=2pt] {$+3$};
\draw[guidegray,dashed,line width=.7pt] (11.081,0)--(11.081,3.850);
\fill[mainblue] (2.216,0.550) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$2$};
\fill[mainblue] (4.432,1.375) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$5$};
\fill[mainblue] (6.649,2.200) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$8$};
\fill[mainblue] (8.865,3.025) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$11$};
\fill[mainblue] (11.081,3.850) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$14$};

\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


$$
\boxed{\begin{aligned}
u_{n+1}&=u_n+d\\
d&=u_{n+1}-u_n\\
u_n&=u_1+(n-1)d
\end{aligned}}
$$

**Bảng 2.8. Nhận biết cấp số cộng và xác định số hạng**

| Nội dung | Công thức |
|---|---|
| Nhận biết cấp số cộng | $u_{n+1}-u_n=d$ không đổi |
| Liên hệ hai số hạng | $u_n=u_k+(n-k)d$ |
| Công sai ($n\ne k$) | $d=\dfrac{u_n-u_k}{n-k}$ |
| Số hạng đầu | $u_1=u_k-(k-1)d$ |
| Vị trí số hạng $A$ ($d\ne0$) | $u_n=A\iff n=1+\dfrac{A-u_1}{d}\in\mathbb N^*$ |
| Dãy tăng / giảm / không đổi | $d>0$ / $d<0$ / $d=0$ |

### Dạng 04. Tính chất và xác định cấp số cộng

$$
\boxed{2u_k=u_{k-1}+u_{k+1}\qquad(k\ge2)}
$$

**Bảng 2.9. Tính chất và xác định cấp số cộng**

| Nội dung | Công thức |
|---|---|
| Ba số liên tiếp $a,b,c$ lập CSC | $a+c=2b$ |
| Trung bình cộng | $u_k=\dfrac{u_{k-r}+u_{k+r}}2$ với $k-r\ge1$ |
| Tổng các chỉ số bằng nhau | $i+j=k+l\Rightarrow u_i+u_j=u_k+u_l$ |
| Biết hai số hạng | $\begin{cases}u_i=u_1+(i-1)d\\u_j=u_1+(j-1)d\end{cases}$ |
| ★ Dãy con cách đều chỉ số $r\ge1$ | $v_k=u_{i+(k-1)r},\quad d_v=rd$ |

**Bảng 2.10. ★ Biểu diễn đối xứng các số hạng cấp số cộng**

| Số lượng số hạng liên tiếp | Biểu diễn đối xứng (★) |
|---|---|
| 3 | $a-d,\ a,\ a+d$ |
| 4 | $a-3h,\ a-h,\ a+h,\ a+3h$ (công sai $2h$) |
| 5 | $a-2d,\ a-d,\ a,\ a+d,\ a+2d$ |

**★ Chèn $m$ số vào giữa $A$ và $B$ để lập CSC ($m\ge0$ nguyên)**

$$
\boxed{d=\frac{B-A}{m+1},\qquad u_{j+1}=A+jd\quad(0\le j\le m+1)}
$$

### Dạng 05. Tổng cấp số cộng và ứng dụng

$$
\boxed{S_n=\frac{n(u_1+u_n)}2=\frac{n[2u_1+(n-1)d]}2}
$$

**Bảng 2.11. Tổng các số hạng của cấp số cộng**

| Nội dung | Công thức |
|---|---|
| Tổng từ $u_i$ đến $u_j$ ($j\ge i$) | $\displaystyle\sum_{k=i}^ju_k=\dfrac{(j-i+1)(u_i+u_j)}2=S_j-S_{i-1}$ |
| Tổng $m$ số hạng cách đều chỉ số $r$ | $u_i+u_{i+r}+\cdots+u_{i+(m-1)r}=\dfrac{m(2u_i+(m-1)rd)}2$ |
| Tổng số hạng đối xứng | $u_k+u_{n+1-k}=u_1+u_n$ |
| Tổng $2m+1$ số hạng đầu | $S_{2m+1}=(2m+1)u_{m+1}$ |
| Trung bình cộng $n$ số hạng | $\dfrac{S_n}{n}=\dfrac{u_1+u_n}2$ |
| Biết $S_n$ | $u_n=S_n-S_{n-1}$ |
| ★ Tìm $n$ khi biết tổng $S$ | $dn^2+(2u_1-d)n-2S=0,\quad n\in\mathbb N^*$ |

**Bảng 2.12. ★ Ứng dụng cấp số cộng và lãi đơn**

| Bài toán thực tế (★) | Công thức |
|---|---|
| Ban đầu $A_0$, mỗi kỳ thêm $d$ | $A_n=A_0+nd$ |
| Kỳ thứ nhất $A_1$, mỗi kỳ thêm $d$ | $A_n=A_1+(n-1)d$ |
| Tổng lương / tiền tiết kiệm tăng đều | $S_n=\dfrac{n(A_1+A_n)}2$ |
| Số ghế / vật xếp theo hàng tăng đều | $u_n=u_1+(n-1)d,\quad S_n=\dfrac{n(u_1+u_n)}2$ |
| Lãi đơn (gốc $A_0$, lãi suất $r$/kỳ) | $A_n=A_0(1+nr),\quad I_n=A_0nr$ |

## Bài 7. Cấp số nhân

### Dạng 06. Nhận biết và số hạng tổng quát

**Hình 2.5. Cấp số nhân tăng ($u_1>0,\ q>1$)**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\node[anchor=south,font=\Large\bfseries\boldmath] at (6.150,4.850) {$\displaystyle u_n=2^{n-1}\qquad(q=2)$};
\draw[guidegray!38,line width=.4pt] (2.216,0.000)--(2.216,4.300);
\node[below,inner sep=2pt] at (2.216,-0.080) {$1$};
\draw[guidegray!38,line width=.4pt] (4.432,0.000)--(4.432,4.300);
\node[below,inner sep=2pt] at (4.432,-0.080) {$2$};
\draw[guidegray!38,line width=.4pt] (6.649,0.000)--(6.649,4.300);
\node[below,inner sep=2pt] at (6.649,-0.080) {$3$};
\draw[guidegray!38,line width=.4pt] (8.865,0.000)--(8.865,4.300);
\node[below,inner sep=2pt] at (8.865,-0.080) {$4$};
\draw[guidegray!38,line width=.4pt] (11.081,0.000)--(11.081,4.300);
\node[below,inner sep=2pt] at (11.081,-0.080) {$5$};
\draw[guidegray!60,dashed,line width=.55pt] (0,0.956)--(12.300,0.956); \node[left,inner sep=3pt] at (0,0.956) {$4$};
\draw[guidegray!60,dashed,line width=.55pt] (0,1.911)--(12.300,1.911); \node[left,inner sep=3pt] at (0,1.911) {$8$};
\draw[guidegray!60,dashed,line width=.55pt] (0,3.822)--(12.300,3.822); \node[left,inner sep=3pt] at (0,3.822) {$16$};
\draw[black!90,line width=.95pt,->] (-.18,0)--(12.550,0) node[right] {$n$};
\draw[black!90,line width=.95pt,->] (0,-0.050)--(0,4.480) node[above] {$u_n$};
\node[below left,inner sep=3pt] at (0,0) {$O$};
\draw[guidegray,dashed,line width=.7pt] (2.216,0)--(2.216,0.239);
\draw[guidegray,dashed,line width=.7pt] (4.432,0)--(4.432,0.478);
\draw[guidegray,dashed,line width=.7pt] (6.649,0)--(6.649,0.956);
\draw[guidegray,dashed,line width=.7pt] (8.865,0)--(8.865,1.911);
\draw[guidegray,dashed,line width=.7pt] (11.081,0)--(11.081,3.822);
\fill[mainblue] (2.216,0.239) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$1$};
\fill[mainblue] (4.432,0.478) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$2$};
\fill[mainblue] (6.649,0.956) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$4$};
\fill[mainblue] (8.865,1.911) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$8$};
\fill[mainblue] (11.081,3.822) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$16$};

\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Hình 2.6. Cấp số nhân giảm ($u_1>0,\ 0<q<1$)**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\node[anchor=south,font=\Large\bfseries\boldmath] at (6.150,4.850) {$\displaystyle u_n=\left(\frac12\right)^{n-1}\qquad(q=\frac12)$};
\draw[guidegray!38,line width=.4pt] (2.216,0.000)--(2.216,4.300);
\node[below,inner sep=2pt] at (2.216,-0.080) {$1$};
\draw[guidegray!38,line width=.4pt] (4.432,0.000)--(4.432,4.300);
\node[below,inner sep=2pt] at (4.432,-0.080) {$2$};
\draw[guidegray!38,line width=.4pt] (6.649,0.000)--(6.649,4.300);
\node[below,inner sep=2pt] at (6.649,-0.080) {$3$};
\draw[guidegray!38,line width=.4pt] (8.865,0.000)--(8.865,4.300);
\node[below,inner sep=2pt] at (8.865,-0.080) {$4$};
\draw[guidegray!38,line width=.4pt] (11.081,0.000)--(11.081,4.300);
\node[below,inner sep=2pt] at (11.081,-0.080) {$5$};
\draw[guidegray!60,dashed,line width=.55pt] (0,1.822)--(12.300,1.822); \node[left,inner sep=3pt] at (0,1.822) {$\frac12$};
\draw[guidegray!60,dashed,line width=.55pt] (0,3.644)--(12.300,3.644); \node[left,inner sep=3pt] at (0,3.644) {$1$};
\draw[black!90,line width=.95pt,->] (-.18,0)--(12.550,0) node[right] {$n$};
\draw[black!90,line width=.95pt,->] (0,-0.050)--(0,4.480) node[above] {$u_n$};
\node[below left,inner sep=3pt] at (0,0) {$O$};
\draw[guidegray,dashed,line width=.7pt] (2.216,0)--(2.216,3.644);
\draw[guidegray,dashed,line width=.7pt] (4.432,0)--(4.432,1.822);
\draw[guidegray,dashed,line width=.7pt] (6.649,0)--(6.649,0.911);
\draw[guidegray,dashed,line width=.7pt] (8.865,0)--(8.865,0.456);
\draw[guidegray,dashed,line width=.7pt] (11.081,0)--(11.081,0.228);
\fill[mainblue] (2.216,3.644) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$1$};
\fill[mainblue] (4.432,1.822) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$\frac12$};
\fill[mainblue] (6.649,0.911) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$\frac14$};
\fill[mainblue] (8.865,0.456) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$\frac18$};
\fill[mainblue] (11.081,0.228) circle[radius=2.7pt] node[above,inner sep=4pt,mainblue] {$\frac1{16}$};

\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


$$
\boxed{\begin{aligned}
u_{n+1}&=qu_n\\
q&=\frac{u_{n+1}}{u_n}\quad(u_n\ne0)\\
u_n&=u_1q^{n-1}\quad(n\ge2)
\end{aligned}}
$$

**Bảng 2.13. Nhận biết cấp số nhân và xác định số hạng**

| Nội dung | Công thức |
|---|---|
| Nhận biết cấp số nhân | $u_{n+1}=qu_n$, $q$ không đổi |
| Liên hệ hai số hạng ($n>k$) | $u_n=u_kq^{n-k}$ |
| Tìm số hạng đầu ($q\ne0$) | $u_1=\dfrac{u_k}{q^{k-1}}$ |
| Biết hai số hạng ($j>i$, $u_i\ne0$) | $q^{j-i}=\dfrac{u_j}{u_i}$ |
| Vị trí số hạng $A$ | $u_1q^{n-1}=A,\quad n\in\mathbb N^*$ (xét riêng $n=1$ nếu $q=0$) |

**Bảng 2.14. Tính tăng, giảm theo dấu số hạng đầu và công bội**

| Công bội | $u_1>0$ | $u_1<0$ |
|---|---|---|
| $q>1$ | Tăng | Giảm |
| $0<q<1$ | Giảm | Tăng |
| $q=1$ | Không đổi | Không đổi |
| $q=0$ | $u_1,0,0,\ldots$ | $u_1,0,0,\ldots$ |
| $q<0$ | Luân phiên dấu | Luân phiên dấu |

> [!note] $u_1=0\Rightarrow u_n=0$ với mọi $n$, công bội không duy nhất. Với $q=0$, dãy bằng $0$ từ $u_2$; với $q<0$, $u_1\ne0$, dãy không phải dãy tăng, cũng không phải dãy giảm.

### Dạng 07. Tính chất và xác định cấp số nhân

$$
\boxed{u_k^2=u_{k-1}u_{k+1}\qquad(k\ge2)}
$$

**Bảng 2.15. Tính chất và xác định cấp số nhân**

| Nội dung | Công thức |
|---|---|
| Ba số liên tiếp $a,b,c$ của CSN | $b^2=ac$; chiều đảo đúng nếu $a\ne0$; nếu $a=0$ thì cần $b=c=0$ |
| Trung bình nhân | $\lvert u_k\rvert=\sqrt{u_{k-r}u_{k+r}}$ với $k-r\ge1$ |
| Số hạng đối xứng | $u_k^2=u_{k-r}u_{k+r}$ với $k-r\ge1$ |
| Tổng các chỉ số bằng nhau | $i+j=k+l\Rightarrow u_i u_j=u_k u_l$ |
| Biết hai số hạng | $\begin{cases}u_i=u_1q^{i-1}\\u_j=u_1q^{j-1}\end{cases}$ (với $q\ne0$; xét riêng $q=0$) |
| ★ Dãy con cách đều chỉ số $r\ge1$ | $v_k=u_{i+(k-1)r},\quad q_v=q^r$ |
| ★ Nghịch đảo ($u_1q\ne0$) | $v_n=\dfrac1{u_n}$ là CSN, công bội $\dfrac1q$ |

**Bảng 2.16. Biểu diễn các số hạng liên tiếp của cấp số nhân**

| Số lượng số hạng liên tiếp | Biểu diễn |
|---|---|
| 3 | $a,aq,aq^2$; hoặc $\dfrac aq,a,aq$ ($q\ne0$) |
| 4 | $a,aq,aq^2,aq^3$ |
| 5 | $\dfrac a{q^2},\dfrac aq,a,aq,aq^2$ ($q\ne0$) |

**★ Chèn $m$ số vào giữa $A$ và $B$ để lập CSN ($A\ne0$, $m\ge0$ nguyên)**

$$
\boxed{q^{m+1}=\frac BA,\qquad u_{j+1}=Aq^j\quad(1\le j\le m+1)}
$$

**Bảng 2.17. Công bội khi chèn số hạng**

| Điều kiện ($A\ne0$) | Công bội thực |
|---|---|
| $m+1$ lẻ | $q=\sqrt[m+1]{B/A}$ |
| $m+1$ chẵn, $B/A>0$ | $q=\pm\sqrt[m+1]{B/A}$ |
| $m+1$ chẵn, $B/A<0$ | Không có |
| $B=0$ | $q=0$ |

**Bảng 2.18. Hệ thức kết hợp cấp số cộng và cấp số nhân**

| Bài toán kết hợp CSC và CSN | Hệ thức |
|---|---|
| $a,b,c$ lập CSC | $a+c=2b$ |
| $A,B,C$ lập CSN, cả ba khác $0$ | $B^2=AC$ |
| Ba số cùng lập CSC và CSN | $a=b=c$ |

### Dạng 08. Tổng cấp số nhân

$$
\boxed{S_n=\begin{cases}\dfrac{u_1(1-q^n)}{1-q},&q\ne1\\nu_1,&q=1\end{cases}}
$$

**Bảng 2.19. Tổng hữu hạn của cấp số nhân**

| Nội dung | Công thức |
|---|---|
| Tổng từ $u_i$ đến $u_j$ ($j\ge i$, $q\ne1$) | $\displaystyle\sum_{k=i}^{j}u_k=u_i\dfrac{1-q^{j-i+1}}{1-q}$ |
| Tổng từ $u_i$ đến $u_j$ ($q=1$) | $(j-i+1)u_i$ |
| Tổng $m$ số hạng cách đều chỉ số $r$ | $u_i\dfrac{1-q^{rm}}{1-q^r}$ nếu $q^r\ne1$; $mu_i$ nếu $q^r=1$ |
| Tổng lũy thừa | $1+q+\cdots+q^{n-1}=\dfrac{1-q^n}{1-q}$ ($q\ne1$) |
| Tổng lũy thừa từ $q$ | $q+q^2+\cdots+q^n=q\dfrac{1-q^n}{1-q}$ ($q\ne1$) |
| Tổng với $q=1$ | $\underbrace{1+1+\cdots+1}_{n\text{ số hạng}}=n$ |
| ★ Tổng qua số hạng cuối | $S_n=\dfrac{u_1-qu_n}{1-q}$ ($q\ne1$) |
| ★ Tích $n$ số hạng đầu ($q\ne0$) | $u_1u_2\cdots u_n=u_1^nq^{n(n-1)/2}$ |

**★ Số có các chữ số lặp lại** ($a\in\{1,2,\ldots,9\}$)

$$
\boxed{\underbrace{\overline{aa\ldots a}}_{k\text{ chữ số}}=\frac{a(10^k-1)}9}
$$

$$
\boxed{a+\overline{aa}+\cdots+\underbrace{\overline{aa\ldots a}}_{n\text{ chữ số}}=\frac a9\left[\frac{10(10^n-1)}9-n\right]}
$$

### Dạng 09. Bài toán thực tế

**Hình 2.7. Thời điểm ban đầu $n=0$ — Kỳ đầu tiên $n=1$**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[line cap=round,line join=round,>=stealth,font=\large,text=black,line width=.85pt]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{177,58,58}
\definecolor{guidegray}{RGB}{145,158,175}
\node[font=\Large\bfseries\boldmath] at (6,4.95) {$\displaystyle u_n=u_0q^{n}$};
\draw[black!90,line width=.95pt,->] (-.2,3.2)--(12.4,3.2) node[right] {$n$};
\fill[mainblue] (0.60,3.2) circle[radius=2.7pt] node[below=4pt,black] {$0$};\node[above=5pt,mainblue] at (0.60,3.2) {$u_0$};
\draw[auxred,line width=1.1pt,->] (0.90,3.68) to[bend left=35] node[midway,above,inner sep=2pt] {$\times q$} (2.95,3.68);
\fill[mainblue] (3.25,3.2) circle[radius=2.7pt] node[below=4pt,black] {$1$};\node[above=5pt,mainblue] at (3.25,3.2) {$u_1$};
\draw[auxred,line width=1.1pt,->] (3.55,3.68) to[bend left=35] node[midway,above,inner sep=2pt] {$\times q$} (5.60,3.68);
\fill[mainblue] (5.90,3.2) circle[radius=2.7pt] node[below=4pt,black] {$2$};\node[above=5pt,mainblue] at (5.90,3.2) {$u_2$};
\draw[auxred,line width=1.1pt,->] (6.20,3.68) to[bend left=35] node[midway,above,inner sep=2pt] {$\times q$} (8.25,3.68);
\fill[mainblue] (8.55,3.2) circle[radius=2.7pt] node[below=4pt,black] {$3$};\node[above=5pt,mainblue] at (8.55,3.2) {$u_3$};
\draw[auxred,line width=1.1pt,->] (8.85,3.68) to[bend left=35] node[midway,above,inner sep=2pt] {$\times q$} (10.90,3.68);
\fill[mainblue] (11.20,3.2) circle[radius=2.7pt] node[below=4pt,black] {$4$};\node[above=5pt,mainblue] at (11.20,3.2) {$u_4$};
\node[font=\Large\bfseries\boldmath] at (6,1.75) {$\displaystyle u_n=u_1q^{n-1}$};
\draw[black!90,line width=.95pt,->] (-.2,0)--(12.4,0) node[right] {$n$};
\fill[mainblue] (0.60,0) circle[radius=2.7pt] node[below=4pt,black] {$1$};\node[above=5pt,mainblue] at (0.60,0) {$u_1$};
\draw[auxred,line width=1.1pt,->] (0.90,0.48) to[bend left=35] node[midway,above,inner sep=2pt] {$\times q$} (2.95,0.48);
\fill[mainblue] (3.25,0) circle[radius=2.7pt] node[below=4pt,black] {$2$};\node[above=5pt,mainblue] at (3.25,0) {$u_2$};
\draw[auxred,line width=1.1pt,->] (3.55,0.48) to[bend left=35] node[midway,above,inner sep=2pt] {$\times q$} (5.60,0.48);
\fill[mainblue] (5.90,0) circle[radius=2.7pt] node[below=4pt,black] {$3$};\node[above=5pt,mainblue] at (5.90,0) {$u_3$};
\draw[auxred,line width=1.1pt,->] (6.20,0.48) to[bend left=35] node[midway,above,inner sep=2pt] {$\times q$} (8.25,0.48);
\fill[mainblue] (8.55,0) circle[radius=2.7pt] node[below=4pt,black] {$4$};\node[above=5pt,mainblue] at (8.55,0) {$u_4$};
\draw[auxred,line width=1.1pt,->] (8.85,0.48) to[bend left=35] node[midway,above,inner sep=2pt] {$\times q$} (10.90,0.48);
\fill[mainblue] (11.20,0) circle[radius=2.7pt] node[below=4pt,black] {$5$};\node[above=5pt,mainblue] at (11.20,0) {$u_5$};

\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 2.20. Quy ước mốc thời gian và số hạng**

| Mốc thời gian | Công thức |
|---|---|
| Giá trị tại thời điểm ban đầu $u_0$ | $u_n=u_0q^n$ ($n\ge1$) |
| Giá trị ở kỳ đầu tiên $u_1$ | $u_n=u_1q^{n-1}$ ($n\ge2$) |
| Tăng $r$ mỗi kỳ theo tỉ lệ | $q=1+r$ |
| Giảm $r$ mỗi kỳ theo tỉ lệ | $q=1-r$ ($0\le r\le1$) |
| Tỉ lệ phần trăm | $p\%=\dfrac p{100}=r$ |

**Bảng 2.21. Công thức bài toán thực tế**

| Bài toán | Công thức |
|---|---|
| Lãi kép (gốc $A_0$) | $A_n=A_0(1+r)^n$ |
| Tiền lãi sau $n$ kỳ | $I_n=A_n-A_0=A_0[(1+r)^n-1]$ |
| Tăng trưởng dân số, vi khuẩn | $P_n=P_0(1+r)^n$ |
| Khấu hao / suy giảm | $A_n=A_0(1-r)^n$ |
| Giá trị gấp $q$ lần sau mỗi $T$ đơn vị thời gian | $A_{kT}=A_0q^k$, $k\in\mathbb N^*$ |
| Tăng / giảm nhiều kỳ với tỉ lệ khác nhau (★) | $A_n=A_0\displaystyle\prod_{k=1}^n(1+r_k)$, $r_k$ có dấu |
| Tỉ lệ biến động sau $n$ kỳ (★) | $\dfrac{A_n-A_0}{A_0}=q^n-1$, $A_0\ne0$ |

**★ Lãi kép gửi / rút định kỳ**

> [!note] $A_0$: số dư ban đầu; $a$: tiền giao dịch mỗi kỳ; $r$: lãi suất mỗi kỳ; $q=1+r>0$. Số dư được tính ngay cuối kỳ thứ $n$. Rút tiền hoặc trả nợ: $a$ mang dấu âm; giả thiết mô hình không có phí và giao dịch đúng thời điểm.

**Bảng 2.22. Số dư khi giao dịch đầu kỳ hoặc cuối kỳ**

| Trường hợp | Truy hồi | Số dư cuối kỳ thứ $n$ ($r\ne0$) |
|---|---|---|
| Giao dịch cuối kỳ | $A_{n+1}=qA_n+a$ | $A_n=A_0q^n+a\dfrac{q^n-1}{r}$ |
| Giao dịch đầu kỳ | $A_{n+1}=q(A_n+a)$ | $A_n=A_0q^n+aq\dfrac{q^n-1}{r}$ |
| Không có lãi ($r=0$) | $A_{n+1}=A_n+a$ | $A_n=A_0+na$ |

**Bảng 2.23. ★ Số hạng tổng quát của dãy truy hồi**

| ★ Dạng truy hồi tổng quát | Số hạng tổng quát |
|---|---|
| $u_{n+1}=qu_n+b$, $q\ne1$ | $u_n=\dfrac b{1-q}+\left(u_1-\dfrac b{1-q}\right)q^{n-1}$ ($n\ge2$) |
| $u_{n+1}=u_n+b$ | $u_n=u_1+(n-1)b$ |
| ★ Khoản trả cuối kỳ để tất toán | $a_{\rm trả}=\dfrac{A_0rq^n}{q^n-1}$ ($r\ne0$); $a_{\rm trả}=A_0/n$ ($r=0$) |

## Tài liệu tham khảo

1. *Toán 11 – Tập một, Kết nối tri thức với cuộc sống*, NXB Giáo dục Việt Nam, Chương II, Bài 5–7 (Dãy số; Cấp số cộng; Cấp số nhân).
2. Diệp Tuân, *Chuyên đề Dãy số, cấp số cộng và cấp số nhân*, Trung tâm LTĐH Amsterdam – Huế, Bài 5–7.
