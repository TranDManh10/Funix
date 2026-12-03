---
title: "Chương V – Giới hạn. Hàm số liên tục"
tags: [toan-11, gioi-han, ham-so-lien-tuc, cong-thuc]
---

# CHƯƠNG V. GIỚI HẠN. HÀM SỐ LIÊN TỤC

> [!note] Quy ước
> $n,k\in\mathbb N^*$; giới hạn dãy số xét khi $n\to+\infty$. **★**: kiến thức mở rộng hoặc hệ thức suy ra phục vụ bài tập. Các biểu thức phải xác định trong miền đang xét.

## Mục lục

- [[#Bài 15. Giới hạn của dãy số]]
  - [[#Dạng 01. Giới hạn cơ bản và các phép toán]]
  - [[#Dạng 02. Giới hạn phân thức và lũy thừa]]
  - [[#Dạng 03. Giới hạn chứa căn thức]]
  - [[#Dạng 04. Định lý kẹp và dãy dao động]]
  - [[#Dạng 05. Cấp số nhân lùi vô hạn, tổng và truy hồi]]
- [[#Bài 16. Giới hạn của hàm số]]
  - [[#Dạng 06. Giới hạn hữu hạn và thay trực tiếp]]
  - [[#Dạng 07. Khử dạng vô định 0/0]]
  - [[#Dạng 08. Giới hạn một bên và hàm số từng đoạn]]
  - [[#Dạng 09. Giới hạn vô cực tại một điểm]]
  - [[#Dạng 10. Giới hạn tại vô cực và các dạng tổng hợp]]
- [[#Bài 17. Hàm số liên tục]]
  - [[#Dạng 11. Liên tục tại một điểm và tìm tham số]]
  - [[#Dạng 12. Liên tục trên khoảng, đoạn và tồn tại nghiệm]]
- [[#Công thức đại số bổ trợ]]
- [[#Tài liệu tham khảo]]

## Bài 15. Giới hạn của dãy số

### Dạng 01. Giới hạn cơ bản và các phép toán

**Bảng 5.1. Định nghĩa giới hạn của dãy số**

| Giới hạn | Điều kiện tương đương |
|---|---|
| $u_n\to0$ | $\forall\varepsilon>0,\ \exists N:\ n\ge N\Rightarrow \lvert u_n\rvert<\varepsilon$ |
| $u_n\to L$ | $\lim(u_n-L)=0$ |
| $u_n\to+\infty$ | $\forall M>0,\ \exists N:\ n\ge N\Rightarrow u_n>M$ |
| $u_n\to-\infty$ | $-u_n\to+\infty$ |

**Hình 5.1. Dãy số có giới hạn 0**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-0.9,-1.15) rectangle (11.4,5.05);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.25,4.85) {$\displaystyle u_n=\frac1n\quad\longrightarrow\quad 0$};
\draw[axis] (0,0)--(10.4,0) node[right] {$n$};
\draw[axis] (0,-0.7000000000000001)--(0,3.6999999999999997) node[above] {$u_n$};
\draw[aux] (0,2.8000)--(10,2.8000);\node[left=4pt,text=black] at (0,2.8000) {$1$};
\draw[black!45,line width=.6pt] (0.9500,-0.07)--(0.9500,0.07);\node[below=5pt,text=black] at (0.9500,-0.7200000000000001) {$1$};
\node[dot] at (0.9500,2.8000) {};
\draw[black!45,line width=.6pt] (1.9000,-0.07)--(1.9000,0.07);\node[below=5pt,text=black] at (1.9000,-0.7200000000000001) {$2$};
\node[dot] at (1.9000,1.4000) {};
\draw[black!45,line width=.6pt] (2.8500,-0.07)--(2.8500,0.07);\node[below=5pt,text=black] at (2.8500,-0.7200000000000001) {$3$};
\node[dot] at (2.8500,0.9333) {};
\draw[black!45,line width=.6pt] (3.8000,-0.07)--(3.8000,0.07);\node[below=5pt,text=black] at (3.8000,-0.7200000000000001) {$4$};
\node[dot] at (3.8000,0.7000) {};
\draw[black!45,line width=.6pt] (4.7500,-0.07)--(4.7500,0.07);\node[below=5pt,text=black] at (4.7500,-0.7200000000000001) {$5$};
\node[dot] at (4.7500,0.5600) {};
\draw[black!45,line width=.6pt] (5.7000,-0.07)--(5.7000,0.07);\node[below=5pt,text=black] at (5.7000,-0.7200000000000001) {$6$};
\node[dot] at (5.7000,0.4667) {};
\draw[black!45,line width=.6pt] (6.6500,-0.07)--(6.6500,0.07);\node[below=5pt,text=black] at (6.6500,-0.7200000000000001) {$7$};
\node[dot] at (6.6500,0.4000) {};
\draw[black!45,line width=.6pt] (7.6000,-0.07)--(7.6000,0.07);\node[below=5pt,text=black] at (7.6000,-0.7200000000000001) {$8$};
\node[dot] at (7.6000,0.3500) {};
\draw[black!45,line width=.6pt] (8.5500,-0.07)--(8.5500,0.07);\node[below=5pt,text=black] at (8.5500,-0.7200000000000001) {$9$};
\node[dot] at (8.5500,0.3111) {};
\draw[black!45,line width=.6pt] (9.5000,-0.07)--(9.5000,0.07);\node[below=5pt,text=black] at (9.5000,-0.7200000000000001) {$10$};
\node[dot] at (9.5000,0.2800) {};
\node[below left=3pt] at (0,0) {$0$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 5.2. Dãy số có giới hạn hữu hạn khác 0**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-0.9,-1.15) rectangle (11.4,5.05);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.25,4.85) {$\displaystyle u_n=1+\frac1n\quad\longrightarrow\quad 1$};
\draw[axis] (0,0)--(10.4,0) node[right] {$n$};
\draw[axis] (0,-0.7000000000000001)--(0,3.6999999999999997) node[above] {$u_n$};
\draw[aux] (0,1.5500)--(10,1.5500);\node[left=4pt,text=black] at (0,1.5500) {$1$};
\draw[black!45,line width=.6pt] (0.9500,-0.07)--(0.9500,0.07);\node[below=5pt,text=black] at (0.9500,-0.7200000000000001) {$1$};
\node[dot] at (0.9500,3.1000) {};
\draw[black!45,line width=.6pt] (1.9000,-0.07)--(1.9000,0.07);\node[below=5pt,text=black] at (1.9000,-0.7200000000000001) {$2$};
\node[dot] at (1.9000,2.3250) {};
\draw[black!45,line width=.6pt] (2.8500,-0.07)--(2.8500,0.07);\node[below=5pt,text=black] at (2.8500,-0.7200000000000001) {$3$};
\node[dot] at (2.8500,2.0667) {};
\draw[black!45,line width=.6pt] (3.8000,-0.07)--(3.8000,0.07);\node[below=5pt,text=black] at (3.8000,-0.7200000000000001) {$4$};
\node[dot] at (3.8000,1.9375) {};
\draw[black!45,line width=.6pt] (4.7500,-0.07)--(4.7500,0.07);\node[below=5pt,text=black] at (4.7500,-0.7200000000000001) {$5$};
\node[dot] at (4.7500,1.8600) {};
\draw[black!45,line width=.6pt] (5.7000,-0.07)--(5.7000,0.07);\node[below=5pt,text=black] at (5.7000,-0.7200000000000001) {$6$};
\node[dot] at (5.7000,1.8083) {};
\draw[black!45,line width=.6pt] (6.6500,-0.07)--(6.6500,0.07);\node[below=5pt,text=black] at (6.6500,-0.7200000000000001) {$7$};
\node[dot] at (6.6500,1.7714) {};
\draw[black!45,line width=.6pt] (7.6000,-0.07)--(7.6000,0.07);\node[below=5pt,text=black] at (7.6000,-0.7200000000000001) {$8$};
\node[dot] at (7.6000,1.7438) {};
\draw[black!45,line width=.6pt] (8.5500,-0.07)--(8.5500,0.07);\node[below=5pt,text=black] at (8.5500,-0.7200000000000001) {$9$};
\node[dot] at (8.5500,1.7222) {};
\draw[black!45,line width=.6pt] (9.5000,-0.07)--(9.5000,0.07);\node[below=5pt,text=black] at (9.5000,-0.7200000000000001) {$10$};
\node[dot] at (9.5000,1.7050) {};
\node[below left=3pt] at (0,0) {$0$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 5.3. Dãy số có giới hạn dương vô cực**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-0.9,-1.15) rectangle (11.4,5.05);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.25,4.85) {$\displaystyle u_n=n\quad\longrightarrow\quad+\infty$};
\draw[axis] (0,0)--(10.4,0) node[right] {$n$};
\draw[axis] (0,-0.7000000000000001)--(0,3.6999999999999997) node[above] {$u_n$};
\draw[aux] (0,1.5500)--(10,1.5500);\node[left=4pt,text=black] at (0,1.5500) {$5$};
\draw[black!45,line width=.6pt] (0.9500,-0.07)--(0.9500,0.07);\node[below=5pt,text=black] at (0.9500,-0.7200000000000001) {$1$};
\node[dot] at (0.9500,0.3100) {};
\draw[black!45,line width=.6pt] (1.9000,-0.07)--(1.9000,0.07);\node[below=5pt,text=black] at (1.9000,-0.7200000000000001) {$2$};
\node[dot] at (1.9000,0.6200) {};
\draw[black!45,line width=.6pt] (2.8500,-0.07)--(2.8500,0.07);\node[below=5pt,text=black] at (2.8500,-0.7200000000000001) {$3$};
\node[dot] at (2.8500,0.9300) {};
\draw[black!45,line width=.6pt] (3.8000,-0.07)--(3.8000,0.07);\node[below=5pt,text=black] at (3.8000,-0.7200000000000001) {$4$};
\node[dot] at (3.8000,1.2400) {};
\draw[black!45,line width=.6pt] (4.7500,-0.07)--(4.7500,0.07);\node[below=5pt,text=black] at (4.7500,-0.7200000000000001) {$5$};
\node[dot] at (4.7500,1.5500) {};
\draw[black!45,line width=.6pt] (5.7000,-0.07)--(5.7000,0.07);\node[below=5pt,text=black] at (5.7000,-0.7200000000000001) {$6$};
\node[dot] at (5.7000,1.8600) {};
\draw[black!45,line width=.6pt] (6.6500,-0.07)--(6.6500,0.07);\node[below=5pt,text=black] at (6.6500,-0.7200000000000001) {$7$};
\node[dot] at (6.6500,2.1700) {};
\draw[black!45,line width=.6pt] (7.6000,-0.07)--(7.6000,0.07);\node[below=5pt,text=black] at (7.6000,-0.7200000000000001) {$8$};
\node[dot] at (7.6000,2.4800) {};
\draw[black!45,line width=.6pt] (8.5500,-0.07)--(8.5500,0.07);\node[below=5pt,text=black] at (8.5500,-0.7200000000000001) {$9$};
\node[dot] at (8.5500,2.7900) {};
\draw[black!45,line width=.6pt] (9.5000,-0.07)--(9.5000,0.07);\node[below=5pt,text=black] at (9.5000,-0.7200000000000001) {$10$};
\node[dot] at (9.5000,3.1000) {};
\node[below left=3pt] at (0,0) {$0$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 5.4. Dãy số có giới hạn âm vô cực**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-0.9,-4.1499999999999995) rectangle (11.4,2.25);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.25,2.05) {$\displaystyle u_n=-n\quad\longrightarrow\quad-\infty$};
\draw[axis] (0,0)--(10.4,0) node[right] {$n$};
\draw[axis] (0,-3.6999999999999997)--(0,0.9) node[above] {$u_n$};
\draw[aux] (0,-1.5500)--(10,-1.5500);\node[left=4pt,text=black] at (0,-1.5500) {$-5$};
\draw[black!45,line width=.6pt] (0.9500,-0.07)--(0.9500,0.07);\node[below=5pt,text=black] at (0.9500,-3.7199999999999998) {$1$};
\node[dot] at (0.9500,-0.3100) {};
\draw[black!45,line width=.6pt] (1.9000,-0.07)--(1.9000,0.07);\node[below=5pt,text=black] at (1.9000,-3.7199999999999998) {$2$};
\node[dot] at (1.9000,-0.6200) {};
\draw[black!45,line width=.6pt] (2.8500,-0.07)--(2.8500,0.07);\node[below=5pt,text=black] at (2.8500,-3.7199999999999998) {$3$};
\node[dot] at (2.8500,-0.9300) {};
\draw[black!45,line width=.6pt] (3.8000,-0.07)--(3.8000,0.07);\node[below=5pt,text=black] at (3.8000,-3.7199999999999998) {$4$};
\node[dot] at (3.8000,-1.2400) {};
\draw[black!45,line width=.6pt] (4.7500,-0.07)--(4.7500,0.07);\node[below=5pt,text=black] at (4.7500,-3.7199999999999998) {$5$};
\node[dot] at (4.7500,-1.5500) {};
\draw[black!45,line width=.6pt] (5.7000,-0.07)--(5.7000,0.07);\node[below=5pt,text=black] at (5.7000,-3.7199999999999998) {$6$};
\node[dot] at (5.7000,-1.8600) {};
\draw[black!45,line width=.6pt] (6.6500,-0.07)--(6.6500,0.07);\node[below=5pt,text=black] at (6.6500,-3.7199999999999998) {$7$};
\node[dot] at (6.6500,-2.1700) {};
\draw[black!45,line width=.6pt] (7.6000,-0.07)--(7.6000,0.07);\node[below=5pt,text=black] at (7.6000,-3.7199999999999998) {$8$};
\node[dot] at (7.6000,-2.4800) {};
\draw[black!45,line width=.6pt] (8.5500,-0.07)--(8.5500,0.07);\node[below=5pt,text=black] at (8.5500,-3.7199999999999998) {$9$};
\node[dot] at (8.5500,-2.7900) {};
\draw[black!45,line width=.6pt] (9.5000,-0.07)--(9.5000,0.07);\node[below=5pt,text=black] at (9.5000,-3.7199999999999998) {$10$};
\node[dot] at (9.5000,-3.1000) {};
\node[below left=3pt] at (0,0) {$0$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 5.2. Giới hạn đặc biệt của dãy số**

| Giới hạn đặc biệt | Kết quả |
|---|---|
| $\lim c$ | $c$ (hằng số) |
| $\lim\dfrac{1}{n^k}$ | $0$ |
| $\lim n^k$ | $+\infty$ |
| $\lim q^n,\ \lvert q\rvert<1$ | $0$ |
| $\lim q^n,\ q>1$ | $+\infty$ |

**Bảng 5.3. Phép toán giới hạn hữu hạn** $u_n\to a,\ v_n\to b$.

| Biểu thức | Giới hạn | Điều kiện |
|---|---|---|
| $u_n\pm v_n$ | $a\pm b$ | |
| $u_nv_n$ | $ab$ | |
| $cu_n$ | $ca$ | $c$ hằng số |
| $u_n/v_n$ | $a/b$ | $b\ne0$ |
| $u_n^k$ | $a^k$ | |
| $\sqrt{u_n}$ | $\sqrt a$ | $u_n\ge0$ từ một chỉ số trở đi |
| $\sqrt[3]{u_n}$ | $\sqrt[3]a$ | |
| $\lvert u_n\rvert$ | $\lvert a\rvert$ | |

**Bảng 5.4. Quy tắc thứ tự và dấu của giới hạn**

| Quy tắc thứ tự | Kết luận |
|---|---|
| $u_n\ge0,\ u_n\to a$ | $a\ge0$ |
| $u_n\le v_n,\ u_n\to a,\ v_n\to b$ | $a\le b$ |
| $u_n\to a\in\mathbb R,\ v_n\to\pm\infty$ | $\lim u_n/v_n=0$ |
| $u_n\to\pm\infty,\ v_n\to a\ne0$ | $\lim u_nv_n=\pm\infty$ nếu $a>0$; đảo dấu nếu $a<0$ |
| $u_n\to a\ne0,\ v_n\to0$ | Xét dấu tử và mẫu như bảng Dạng 09 |

### Dạng 02. Giới hạn phân thức và lũy thừa

$$
\boxed{P(n)=a_pn^p+\cdots+a_0,\quad Q(n)=b_qn^q+\cdots+b_0,\quad a_pb_q\ne0}
$$

**Bảng 5.5. Giới hạn phân thức đa thức theo bậc tử và mẫu**

| Điều kiện | $\displaystyle\lim_{n\to+\infty}\frac{P(n)}{Q(n)}$ |
|---|---|
| $p<q$ | $0$ |
| $p=q$ | $a_p/b_q$ |
| $p>q,\ a_pb_q>0$ | $+\infty$ |
| $p>q,\ a_pb_q<0$ | $-\infty$ |

$$
\boxed{\frac{P(n)}{Q(n)}=n^{p-q}\frac{a_p+a_{p-1}/n+\cdots+a_0/n^p}{b_q+b_{q-1}/n+\cdots+b_0/n^q}}
$$

**Bảng 5.6. Giới hạn của lũy thừa theo công bội**

| Điều kiện | $\lim q^n$ |
|---|---|
| $-1<q<1$ | $0$ |
| $q=1$ | $1$ |
| $q>1$ | $+\infty$ |
| $q=-1$ | Không tồn tại (dao động giữa $-1$ và $1$) |
| $q<-1$ | Không tồn tại (hai dãy con trái dấu, độ lớn tăng vô hạn) |

**Bảng 5.7. Giới hạn và biến đổi lũy thừa**

| Dạng lũy thừa | Công thức |
|---|---|
| $a,b>0$ | $a^n/b^n=(a/b)^n$ |
| $0<a<b$ | $\lim(a/b)^n=0$ |
| $A,B>0$ | $\dfrac{aA^n+bB^n}{B^n}=a(A/B)^n+b$ |
| ★ $a>1,\ k\in\mathbb N^*$ | $\lim n^k/a^n=0$ |
| ★ $0<q<1$ | $\lim n^kq^n=0$ |

### Dạng 03. Giới hạn chứa căn thức

**Bảng 5.8. Đưa lũy thừa ra ngoài căn khi $n>0$**

| Đưa lũy thừa ra ngoài căn ($n>0$) | Công thức |
|---|---|
| Căn bậc hai | $\sqrt{n^{2k}A_n}=n^k\sqrt{A_n}$ |
| Căn bậc ba | $\sqrt[3]{n^{3k}A_n}=n^k\sqrt[3]{A_n}$ |
| Căn bậc $r$ | $\sqrt[r]{n^{rk}A_n}=n^k\sqrt[r]{A_n}$ |
| Ví dụ bậc hai | $\dfrac{\sqrt{an^2+bn+c}}n=\sqrt{a+b/n+c/n^2}$ |
| Ví dụ bậc ba | $\dfrac{\sqrt[3]{an^3+bn^2+cn+d}}n=\sqrt[3]{a+b/n+c/n^2+d/n^3}$ |

**Bảng 5.9. Công thức nhân liên hợp**

| Nhân liên hợp | Hệ thức |
|---|---|
| Bậc hai | $\sqrt A-\sqrt B=\dfrac{A-B}{\sqrt A+\sqrt B}$ |
| Bậc ba | $\sqrt[3]A-\sqrt[3]B=\dfrac{A-B}{(\sqrt[3]A)^2+\sqrt[3]A\sqrt[3]B+(\sqrt[3]B)^2}$ |

**Bảng 5.10. ★ Công thức tính nhanh giới hạn căn thức** ($a>0$, các căn xác định khi $n$ đủ lớn).

| Giới hạn | Kết quả |
|---|---|
| $\lim(\sqrt{a^2n^2+bn+c}-an)$ | $b/(2a)$ |
| $\lim n(\sqrt{n^2+c}-n)$ | $c/2$ |
| $\lim(\sqrt{a^2n^2+bn+c}-\sqrt{a^2n^2+dn+e})$ | $(b-d)/(2a)$ |
| $\lim(\sqrt[3]{a^3n^3+bn^2+cn+d}-an)$ | $b/(3a^2)$ |

### Dạng 04. Định lý kẹp và dãy dao động

$$
\boxed{\begin{cases}v_n\le u_n\le w_n\\\lim v_n=\lim w_n=L\end{cases}\Rightarrow\lim u_n=L}
$$

$$
\boxed{\lvert u_n-L\rvert\le v_n,\quad v_n\to0\quad\Rightarrow\quad u_n\to L}
$$

**Hình 5.5. Định lý kẹp – hai dãy chặn và dãy bị kẹp**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-0.9,-0.85) rectangle (11.4,5.45);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.25,5.25) {$\displaystyle -\frac1n\leq\frac{(-1)^n}{n}\leq\frac1n$};
\draw[axis] (0,2)--(10.4,2) node[right] {$n$};
\draw[axis] (0,-0.4)--(0,4.1) node[above] {$u_n$};
\draw[black!45,line width=.6pt] (0.7917,1.93)--(0.7917,2.07);\node[below=5pt,text=black] at (0.7917,-0.42) {$1$};
\node[dot] at (0.7917,0.3500) {};
\draw[black!45,line width=.6pt] (1.5833,1.93)--(1.5833,2.07);\node[below=5pt,text=black] at (1.5833,-0.42) {$2$};
\node[dot] at (1.5833,2.8250) {};
\draw[black!45,line width=.6pt] (2.3750,1.93)--(2.3750,2.07);\node[below=5pt,text=black] at (2.3750,-0.42) {$3$};
\node[dot] at (2.3750,1.4500) {};
\draw[black!45,line width=.6pt] (3.1667,1.93)--(3.1667,2.07);\node[below=5pt,text=black] at (3.1667,-0.42) {$4$};
\node[dot] at (3.1667,2.4125) {};
\draw[black!45,line width=.6pt] (3.9583,1.93)--(3.9583,2.07);\node[below=5pt,text=black] at (3.9583,-0.42) {$5$};
\node[dot] at (3.9583,1.6700) {};
\draw[black!45,line width=.6pt] (4.7500,1.93)--(4.7500,2.07);\node[below=5pt,text=black] at (4.7500,-0.42) {$6$};
\node[dot] at (4.7500,2.2750) {};
\draw[black!45,line width=.6pt] (5.5417,1.93)--(5.5417,2.07);\node[below=5pt,text=black] at (5.5417,-0.42) {$7$};
\node[dot] at (5.5417,1.7643) {};
\draw[black!45,line width=.6pt] (6.3333,1.93)--(6.3333,2.07);\node[below=5pt,text=black] at (6.3333,-0.42) {$8$};
\node[dot] at (6.3333,2.2062) {};
\draw[black!45,line width=.6pt] (7.1250,1.93)--(7.1250,2.07);\node[below=5pt,text=black] at (7.1250,-0.42) {$9$};
\node[dot] at (7.1250,1.8167) {};
\draw[black!45,line width=.6pt] (7.9167,1.93)--(7.9167,2.07);\node[below=5pt,text=black] at (7.9167,-0.42) {$10$};
\node[dot] at (7.9167,2.1650) {};
\draw[black!45,line width=.6pt] (8.7083,1.93)--(8.7083,2.07);\node[below=5pt,text=black] at (8.7083,-0.42) {$11$};
\node[dot] at (8.7083,1.8500) {};
\draw[black!45,line width=.6pt] (9.5000,1.93)--(9.5000,2.07);\node[below=5pt,text=black] at (9.5000,-0.42) {$12$};
\node[dot] at (9.5000,2.1375) {};
\node[below left=3pt] at (0,2) {$0$};
\draw[aux] (0.7917,0.3500) -- (1.5833,1.1750) -- (2.3750,1.4500) -- (3.1667,1.5875) -- (3.9583,1.6700) -- (4.7500,1.7250) -- (5.5417,1.7643) -- (6.3333,1.7937) -- (7.1250,1.8167) -- (7.9167,1.8350) -- (8.7083,1.8500) -- (9.5000,1.8625);\fill[auxred] (0.7917,0.3500) circle[radius=1.1pt];
\fill[auxred] (1.5833,1.1750) circle[radius=1.1pt];
\fill[auxred] (2.3750,1.4500) circle[radius=1.1pt];
\fill[auxred] (3.1667,1.5875) circle[radius=1.1pt];
\fill[auxred] (3.9583,1.6700) circle[radius=1.1pt];
\fill[auxred] (4.7500,1.7250) circle[radius=1.1pt];
\fill[auxred] (5.5417,1.7643) circle[radius=1.1pt];
\fill[auxred] (6.3333,1.7937) circle[radius=1.1pt];
\fill[auxred] (7.1250,1.8167) circle[radius=1.1pt];
\fill[auxred] (7.9167,1.8350) circle[radius=1.1pt];
\fill[auxred] (8.7083,1.8500) circle[radius=1.1pt];
\fill[auxred] (9.5000,1.8625) circle[radius=1.1pt];

\draw[aux] (0.7917,3.6500) -- (1.5833,2.8250) -- (2.3750,2.5500) -- (3.1667,2.4125) -- (3.9583,2.3300) -- (4.7500,2.2750) -- (5.5417,2.2357) -- (6.3333,2.2062) -- (7.1250,2.1833) -- (7.9167,2.1650) -- (8.7083,2.1500) -- (9.5000,2.1375);\fill[auxred] (0.7917,3.6500) circle[radius=1.1pt];
\fill[auxred] (1.5833,2.8250) circle[radius=1.1pt];
\fill[auxred] (2.3750,2.5500) circle[radius=1.1pt];
\fill[auxred] (3.1667,2.4125) circle[radius=1.1pt];
\fill[auxred] (3.9583,2.3300) circle[radius=1.1pt];
\fill[auxred] (4.7500,2.2750) circle[radius=1.1pt];
\fill[auxred] (5.5417,2.2357) circle[radius=1.1pt];
\fill[auxred] (6.3333,2.2062) circle[radius=1.1pt];
\fill[auxred] (7.1250,2.1833) circle[radius=1.1pt];
\fill[auxred] (7.9167,2.1650) circle[radius=1.1pt];
\fill[auxred] (8.7083,2.1500) circle[radius=1.1pt];
\fill[auxred] (9.5000,2.1375) circle[radius=1.1pt];
\node[dot] at (0.7917,0.3500) {};
\node[dot] at (1.5833,2.8250) {};
\node[dot] at (2.3750,1.4500) {};
\node[dot] at (3.1667,2.4125) {};
\node[dot] at (3.9583,1.6700) {};
\node[dot] at (4.7500,2.2750) {};
\node[dot] at (5.5417,1.7643) {};
\node[dot] at (6.3333,2.2062) {};
\node[dot] at (7.1250,1.8167) {};
\node[dot] at (7.9167,2.1650) {};
\node[dot] at (8.7083,1.8500) {};
\node[dot] at (9.5000,2.1375) {};
\node[auxred,right] at (2.0,3.75) {$1/n$};\node[auxred,right] at (2.0,.32) {$-1/n$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 5.11. Định lý kẹp và giới hạn dãy dao động**

| Bất đẳng thức | Kết quả |
|---|---|
| $\lvert\sin n\rvert,\lvert\cos n\rvert,\lvert(-1)^n\rvert\le1$ | $\lim\dfrac{\sin n}{n^k}=\lim\dfrac{\cos n}{n^k}=\lim\dfrac{(-1)^n}{n^k}=0$ |
| $\lvert v_n\rvert\le M,\ u_n\to0$ | $u_nv_n\to0$ |
| ★ $u_{2n}\to a,\ u_{2n-1}\to b,\ a\ne b$ | $(u_n)$ không có giới hạn |
| ★ $u_{2n}\to L,\ u_{2n-1}\to L$ | $u_n\to L$ |

**Hình 5.6. Dãy dao động không có giới hạn**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-0.9,-0.85) rectangle (11.4,4.75);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.25,4.55) {$\displaystyle u_n=(-1)^n$};
\draw[axis] (0,1.5)--(10.4,1.5) node[right] {$n$};
\draw[axis] (0,-0.4)--(0,3.4) node[above] {$u_n$};
\draw[aux] (0,2.7000)--(10,2.7000);\node[left=4pt,text=black] at (0,2.7000) {$1$};
\draw[aux] (0,0.3000)--(10,0.3000);\node[left=4pt,text=black] at (0,0.3000) {$-1$};
\draw[black!45,line width=.6pt] (0.9500,1.43)--(0.9500,1.57);\node[below=5pt,text=black] at (0.9500,-0.42) {$1$};
\node[dot] at (0.9500,0.3000) {};
\draw[black!45,line width=.6pt] (1.9000,1.43)--(1.9000,1.57);\node[below=5pt,text=black] at (1.9000,-0.42) {$2$};
\node[dot] at (1.9000,2.7000) {};
\draw[black!45,line width=.6pt] (2.8500,1.43)--(2.8500,1.57);\node[below=5pt,text=black] at (2.8500,-0.42) {$3$};
\node[dot] at (2.8500,0.3000) {};
\draw[black!45,line width=.6pt] (3.8000,1.43)--(3.8000,1.57);\node[below=5pt,text=black] at (3.8000,-0.42) {$4$};
\node[dot] at (3.8000,2.7000) {};
\draw[black!45,line width=.6pt] (4.7500,1.43)--(4.7500,1.57);\node[below=5pt,text=black] at (4.7500,-0.42) {$5$};
\node[dot] at (4.7500,0.3000) {};
\draw[black!45,line width=.6pt] (5.7000,1.43)--(5.7000,1.57);\node[below=5pt,text=black] at (5.7000,-0.42) {$6$};
\node[dot] at (5.7000,2.7000) {};
\draw[black!45,line width=.6pt] (6.6500,1.43)--(6.6500,1.57);\node[below=5pt,text=black] at (6.6500,-0.42) {$7$};
\node[dot] at (6.6500,0.3000) {};
\draw[black!45,line width=.6pt] (7.6000,1.43)--(7.6000,1.57);\node[below=5pt,text=black] at (7.6000,-0.42) {$8$};
\node[dot] at (7.6000,2.7000) {};
\draw[black!45,line width=.6pt] (8.5500,1.43)--(8.5500,1.57);\node[below=5pt,text=black] at (8.5500,-0.42) {$9$};
\node[dot] at (8.5500,0.3000) {};
\draw[black!45,line width=.6pt] (9.5000,1.43)--(9.5000,1.57);\node[below=5pt,text=black] at (9.5000,-0.42) {$10$};
\node[dot] at (9.5000,2.7000) {};
\node[below left=3pt] at (0,1.5) {$0$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


### Dạng 05. Cấp số nhân lùi vô hạn, tổng và truy hồi

$$
\boxed{\begin{aligned}S_n&=u_1\frac{1-q^n}{1-q}\\S&=\lim S_n=\frac{u_1}{1-q},\qquad \lvert q\rvert<1\end{aligned}}
$$

**Hình 5.7. Tổng riêng của cấp số nhân lùi vô hạn**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-0.9,-1.15) rectangle (11.4,5.05);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.25,4.85) {$\displaystyle S_n=\frac12+\cdots+\frac1{2^n}\quad\longrightarrow\quad1$};
\draw[axis] (0,0)--(10.4,0) node[right] {$n$};
\draw[axis] (0,-0.7000000000000001)--(0,3.6999999999999997) node[above] {$S_n$};
\draw[aux] (0,3.0000)--(10,3.0000);\node[left=4pt,text=black] at (0,3.0000) {$1$};
\draw[black!45,line width=.6pt] (0.9500,-0.07)--(0.9500,0.07);\node[below=5pt,text=black] at (0.9500,-0.7200000000000001) {$1$};
\node[dot] at (0.9500,1.5000) {};
\draw[black!45,line width=.6pt] (1.9000,-0.07)--(1.9000,0.07);\node[below=5pt,text=black] at (1.9000,-0.7200000000000001) {$2$};
\node[dot] at (1.9000,2.2500) {};
\draw[black!45,line width=.6pt] (2.8500,-0.07)--(2.8500,0.07);\node[below=5pt,text=black] at (2.8500,-0.7200000000000001) {$3$};
\node[dot] at (2.8500,2.6250) {};
\draw[black!45,line width=.6pt] (3.8000,-0.07)--(3.8000,0.07);\node[below=5pt,text=black] at (3.8000,-0.7200000000000001) {$4$};
\node[dot] at (3.8000,2.8125) {};
\draw[black!45,line width=.6pt] (4.7500,-0.07)--(4.7500,0.07);\node[below=5pt,text=black] at (4.7500,-0.7200000000000001) {$5$};
\node[dot] at (4.7500,2.9062) {};
\draw[black!45,line width=.6pt] (5.7000,-0.07)--(5.7000,0.07);\node[below=5pt,text=black] at (5.7000,-0.7200000000000001) {$6$};
\node[dot] at (5.7000,2.9531) {};
\draw[black!45,line width=.6pt] (6.6500,-0.07)--(6.6500,0.07);\node[below=5pt,text=black] at (6.6500,-0.7200000000000001) {$7$};
\node[dot] at (6.6500,2.9766) {};
\draw[black!45,line width=.6pt] (7.6000,-0.07)--(7.6000,0.07);\node[below=5pt,text=black] at (7.6000,-0.7200000000000001) {$8$};
\node[dot] at (7.6000,2.9883) {};
\draw[black!45,line width=.6pt] (8.5500,-0.07)--(8.5500,0.07);\node[below=5pt,text=black] at (8.5500,-0.7200000000000001) {$9$};
\node[dot] at (8.5500,2.9941) {};
\draw[black!45,line width=.6pt] (9.5000,-0.07)--(9.5000,0.07);\node[below=5pt,text=black] at (9.5000,-0.7200000000000001) {$10$};
\node[dot] at (9.5000,2.9971) {};
\node[below left=3pt] at (0,0) {$0$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 5.12. Tổng cấp số nhân lùi vô hạn và tổng rút gọn**

| Dạng tổng | Kết quả |
|---|---|
| $1+q+q^2+\cdots$ | $1/(1-q)$, $\lvert q\rvert<1$ |
| $\sum_{k=m}^{\infty}u_1q^{k-1}$ | $u_m/(1-q)$, $\lvert q\rvert<1$ |
| ★ $0,\overline{B}$ (chu kỳ $r$ chữ số, giá trị nguyên $B$) | $B/(10^r-1)$ |
| ★ $A,C\overline{B}$ ($C$ gồm $s$ chữ số không tuần hoàn) | $A+C/10^s+B/[10^s(10^r-1)]$ |
| ★ $\sum_{k=1}^n(v_k-v_{k+1})$ | $v_1-v_{n+1}$ |
| ★ $\dfrac1{(k+a)(k+a+1)}$ | $\dfrac1{k+a}-\dfrac1{k+a+1}$ |
| ★ $\dfrac1{(k+a)(k+b)}$, $a\ne b$ | $\dfrac1{b-a}\left(\dfrac1{k+a}-\dfrac1{k+b}\right)$ |

**★ Dãy truy hồi tuyến tính**

$$
\boxed{u_{n+1}=au_n+b,\quad a\ne1\quad\Rightarrow\quad L=\frac b{1-a},\quad u_n=L+(u_1-L)a^{n-1}\ (n\ge2)}
$$

**Bảng 5.13. Giới hạn dãy truy hồi theo hệ số**

| Điều kiện | Kết quả |
|---|---|
| $\lvert a\rvert<1$ | $u_n\to b/(1-a)$ |
| $a=1$ | $u_n=u_1+(n-1)b$ |
| $u_1=L$ ($a\ne1$) | $u_n=L$ |
| $u_{n+1}=F(u_n),\ u_n\to L$, $F$ liên tục tại $L$ | $L=F(L)$ |

> [!warning] Phương trình $L=F(L)$ chỉ cho giới hạn có thể có; không tự chứng minh dãy hội tụ.

## Bài 16. Giới hạn của hàm số

### Dạng 06. Giới hạn hữu hạn và thay trực tiếp

$$
\boxed{\lim_{x\to a}f(x)=L\quad\Longleftrightarrow\quad f(x_n)\to L\ \text{với mọi dãy }x_n\to a,\ x_n\ne a}
$$

Các $x_n$ thuộc miền xác định gần $a$. Giới hạn không phụ thuộc vào giá trị riêng $f(a)$.

**Hình 5.8. Giới hạn hữu hạn tại một điểm – không phụ thuộc giá trị tại điểm**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-1,-0.65) rectangle (11.3,5.3);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.15,5.1) {$\displaystyle \lim_{x\to a}f(x)=L$};
\draw[axis] (0,0)--(10.6,0) node[right] {$x$};
\draw[axis] (0,-.25)--(0,4.0) node[above] {$y$};
\node[below left] at (0,0) {$O$};\draw[guide] (0,2.5) node[left=4pt,text=black] {$L$} --(5,2.5)--(5,0) node[below=5pt,text=black] {$a$};
\draw[curve] (.8,.82)--(9.2,4.18);
\node[hole] at (5,2.5) {};\node[above right=4pt] at (8.1,3.74) {$f(x)$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 5.14. Giới hạn hữu hạn và thay trực tiếp**

| Giới hạn | Kết quả / điều kiện |
|---|---|
| $\lim_{x\to a}c$ | $c$ |
| $\lim_{x\to a}x$ | $a$ |
| $\lim_{x\to a}P(x)$ | $P(a)$, $P$ đa thức |
| $\lim_{x\to a}\dfrac{P(x)}{Q(x)}$ | $P(a)/Q(a)$, $Q(a)\ne0$ |
| $\lim_{x\to a}\sqrt{P(x)}$ | $\sqrt{P(a)}$, căn xác định gần $a$ |
| $\lim_{x\to a}\sqrt[3]{P(x)}$ | $\sqrt[3]{P(a)}$ |
| $\lim_{x\to a}\sin x,\ \lim_{x\to a}\cos x$ | $\sin a,\ \cos a$ |
| $\lim_{x\to a}\tan x$ | $\tan a$, $\cos a\ne0$ |
| $\lim_{x\to a}\cot x$ | $\cot a$, $\sin a\ne0$ |

**Phép toán:** với $f\to L,\ g\to M$ tại cùng điểm hoặc cùng phía.

$$
\boxed{\begin{aligned}\lim(f\pm g)&=L\pm M\\\lim(fg)&=LM\\\lim(f/g)&=L/M\quad(M\ne0)\\\lim\lvert f\rvert&=\lvert L\rvert\end{aligned}}
$$

### Dạng 07. Khử dạng vô định 0/0

**Bảng 5.15. Khử dạng vô định $0/0$**

| Dạng | Hệ thức biến đổi |
|---|---|
| Hai đa thức cùng có nghiệm $a$ | $\dfrac{(x-a)P_1(x)}{(x-a)Q_1(x)}=\dfrac{P_1(x)}{Q_1(x)}$ ($x\ne a$) |
| Hiệu bình phương | $x^2-a^2=(x-a)(x+a)$ |
| Hiệu lập phương | $x^3-a^3=(x-a)(x^2+ax+a^2)$ |
| Hiệu bậc bốn | $x^4-a^4=(x-a)(x+a)(x^2+a^2)$ |
| Căn bậc hai | $\dfrac{\sqrt{F(x)}-\sqrt{F(a)}}{x-a}=\dfrac{F(x)-F(a)}{(x-a)(\sqrt{F(x)}+\sqrt{F(a)})}$ |
| Căn bậc ba | Dùng hệ thức liên hợp tại Dạng 03 |
| Hiệu hai phân thức | $\dfrac AB-\dfrac CD=\dfrac{AD-BC}{BD}$ |
| Phân thức lồng nhau | $\dfrac{A/B}{C/D}=\dfrac{AD}{BC}$ |

**Bảng 5.16. ★ Công thức tính nhanh giới hạn dạng $0/0$**

| Giới hạn | Kết quả |
|---|---|
| $\lim_{x\to a}\dfrac{x^k-a^k}{x-a}$ | $ka^{k-1}$ ($k\ge2$); $1$ nếu $k=1$ |
| $\lim_{x\to a}\dfrac{\sqrt x-\sqrt a}{x-a}$ | $1/(2\sqrt a)$, $a>0$ |
| $\lim_{x\to a}\dfrac{\sqrt[3]x-\sqrt[3]a}{x-a}$ | $1/(3(\sqrt[3]a)^2)$, $a\ne0$ |
| $\lim_{x\to a}\dfrac{1/x-1/a}{x-a}$ | $-1/a^2$, $a\ne0$ |
| $\lim_{x\to a}\dfrac{(x-a)^rP(x)}{(x-a)^sQ(x)}$, $P(a)Q(a)\ne0$ | $0$ nếu $r>s$; $P(a)/Q(a)$ nếu $r=s$; xét Dạng 09 nếu $r<s$ |

### Dạng 08. Giới hạn một bên và hàm số từng đoạn

**Bảng 5.17. Ký hiệu giới hạn một bên**

| Ký hiệu | Miền tiến tới |
|---|---|
| $x\to a^-$ | $x<a$ |
| $x\to a^+$ | $x>a$ |

$$
\boxed{\lim_{x\to a}f(x)=L\quad\Longleftrightarrow\quad\lim_{x\to a^-}f(x)=\lim_{x\to a^+}f(x)=L}
$$

**Hình 5.9. Hai giới hạn một bên khác nhau**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-1,-0.65) rectangle (11.3,5.3);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.15,5.1) {$\displaystyle \lim_{x\to a^-}f(x)\ne\lim_{x\to a^+}f(x)$};
\draw[axis] (0,0)--(10.6,0) node[right] {$x$};
\draw[axis] (0,-.25)--(0,4.0) node[above] {$y$};
\node[below left] at (0,0) {$O$};\draw[guide] (0,1.6) node[left=4pt,text=black] {$L_-$} --(5,1.6)--(5,0) node[below=5pt,text=black] {$a$};
\draw[guide] (0,3.0) node[left=4pt,text=black] {$L_+$} --(5,3.0)--(5,1.6);
\draw[curve] (.8,.76)--(5,1.6);
\draw[curve] (5,3)--(9.2,4.05);
\node[hole] at (5,1.6) {};\node[dot] at (5,3) {};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 5.18. Điều kiện tồn tại giới hạn hai phía**

| Hai giới hạn một bên | Giới hạn hai phía |
|---|---|
| $L_-=L_+=L$ hữu hạn | $L$ |
| Cùng $+\infty$ | $+\infty$ |
| Cùng $-\infty$ | $-\infty$ |
| $L_-\ne L_+$ hoặc một phía không có giới hạn | Không tồn tại |

$$
\boxed{f(x)=\begin{cases}g(x),&x<a\\h(x),&x\ge a\end{cases}\quad\Rightarrow\quad\begin{cases}\lim_{x\to a^-}f(x)=\lim_{x\to a^-}g(x)\\\lim_{x\to a^+}f(x)=\lim_{x\to a^+}h(x)\\f(a)=h(a)\end{cases}}
$$

**Bảng 5.19. Giá trị tuyệt đối theo từng phía**

| Giá trị tuyệt đối | $x<a$ | $x>a$ |
|---|---|---|
| $\lvert x-a\rvert$ | $a-x$ | $x-a$ |
| $\lvert x-a\rvert/(x-a)$ | $-1$ | $1$ |
| $\sqrt{(x-a)^2}$ | $a-x$ | $x-a$ |

### Dạng 09. Giới hạn vô cực tại một điểm

**Bảng 5.20. Quy tắc dấu khi tính giới hạn vô cực** ($A\ne0$ hữu hạn).

| Dấu của $A$ | $\lim g=+\infty$ | $\lim g=-\infty$ | $\lim g=0^+$ | $\lim g=0^-$ |
|---|---|---|---|---|
| $A>0$ | $Ag\to+\infty$ | $Ag\to-\infty$ | $A/g\to+\infty$ | $A/g\to-\infty$ |
| $A<0$ | $Ag\to-\infty$ | $Ag\to+\infty$ | $A/g\to-\infty$ | $A/g\to+\infty$ |

Ký hiệu $0^+,0^-$: tiến về $0$ qua các giá trị dương, âm. Bảng cũng đúng nếu tử hoặc thừa số tiến tới $A$.

$$
\boxed{f(x)=\frac{P(x)}{(x-a)^kQ(x)},\quad P(a)Q(a)\ne0,\quad C=\frac{P(a)}{Q(a)}}
$$

**Bảng 5.21. Giới hạn vô cực theo bội của nghiệm mẫu**

| Điều kiện | $\lim_{x\to a^-}f(x)$ | $\lim_{x\to a^+}f(x)$ | $\lim_{x\to a}f(x)$ |
|---|---|---|---|
| $k$ chẵn, $C>0$ | $+\infty$ | $+\infty$ | $+\infty$ |
| $k$ chẵn, $C<0$ | $-\infty$ | $-\infty$ | $-\infty$ |
| $k$ lẻ, $C>0$ | $-\infty$ | $+\infty$ | Không tồn tại |
| $k$ lẻ, $C<0$ | $+\infty$ | $-\infty$ | Không tồn tại |

**Hình 5.10. Mẫu có nghiệm bội lẻ – hai phía trái dấu**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-5.65,-2.9) rectangle (5.95,3.85);
\node[font=\Large\bfseries\boldmath,anchor=south] at (0.1499999999999999,3.65) {$\displaystyle f(x)=\frac1x$};
\draw[axis] (-5.2,0)--(5.35,0) node[right] {$x$};
\draw[axis] (0,-2.6)--(0,2.8) node[above] {$y$};
\node[below right=3pt] at (0,0) {$O$};
\draw[aux] (0,-2.5)--(0,2.5);
\begin{scope}\clip (-5,-2.5) rectangle (5,2.5);
\draw[curve,samples=120,domain=-3.3:-0.15,variable=\t] plot ({1.5*\t},{1.2/((\t))});
\draw[curve,samples=120,domain=0.15:3.3,variable=\t] plot ({1.5*\t},{1.2/((\t))});
\end{scope}
\node[mainblue,left] at (-.65,-2.18) {$-\infty$};\node[mainblue,right] at (.65,2.18) {$+\infty$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 5.11. Mẫu có nghiệm bội chẵn – hai phía cùng dấu**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-5.65,-2.9) rectangle (5.95,3.85);
\node[font=\Large\bfseries\boldmath,anchor=south] at (0.1499999999999999,3.65) {$\displaystyle f(x)=\frac1{x^2}$};
\draw[axis] (-5.2,0)--(5.35,0) node[right] {$x$};
\draw[axis] (0,-2.6)--(0,2.8) node[above] {$y$};
\node[below right=3pt] at (0,0) {$O$};
\draw[aux] (0,-2.5)--(0,2.5);
\begin{scope}\clip (-5,-2.5) rectangle (5,2.5);
\draw[curve,samples=120,domain=-3.3:-0.15,variable=\t] plot ({1.5*\t},{1.2/((\t)^2)});
\draw[curve,samples=120,domain=0.15:3.3,variable=\t] plot ({1.5*\t},{1.2/((\t)^2)});
\end{scope}
\node[mainblue,left] at (-1.2,2.18) {$+\infty$};\node[mainblue,right] at (1.2,2.18) {$+\infty$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


### Dạng 10. Giới hạn tại vô cực và các dạng tổng hợp

**Bảng 5.22. Giới hạn cơ bản tại dương và âm vô cực**

| Giới hạn cơ bản ($k\in\mathbb N^*$) | $x\to+\infty$ | $x\to-\infty$ |
|---|---|---|
| $c$ | $c$ | $c$ |
| $1/x^k$ | $0$ | $0$ |
| $x^k$, $k$ chẵn | $+\infty$ | $+\infty$ |
| $x^k$, $k$ lẻ | $+\infty$ | $-\infty$ |

**Bảng 5.23. Giới hạn phân thức đa thức tại vô cực** $P_p,Q_q$ có hệ số cao nhất $a_p,b_q\ne0$; $C=a_p/b_q$.

| Điều kiện | $x\to+\infty$ | $x\to-\infty$ |
|---|---|---|
| $p<q$ | $0$ | $0$ |
| $p=q$ | $C$ | $C$ |
| $p>q$, $p-q$ chẵn, $C>0$ | $+\infty$ | $+\infty$ |
| $p>q$, $p-q$ chẵn, $C<0$ | $-\infty$ | $-\infty$ |
| $p>q$, $p-q$ lẻ, $C>0$ | $+\infty$ | $-\infty$ |
| $p>q$, $p-q$ lẻ, $C<0$ | $-\infty$ | $+\infty$ |

**Hình 5.12. Giới hạn hữu hạn tại vô cực**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-5.65,-1.95) rectangle (5.95,4.1);
\node[font=\Large\bfseries\boldmath,anchor=south] at (0.1499999999999999,3.8999999999999995) {$\displaystyle f(x)=1+\frac1x,\quad\lim_{x\to\pm\infty}f(x)=1$};
\draw[axis] (-5.2,0)--(5.35,0) node[right] {$x$};
\draw[axis] (0,-1.6)--(0,3.1) node[above] {$y$};
\draw[aux] (-5,1.2)--(5,1.2) node[above left=5pt] {$y=1$};
\node[below right] at (0,0) {$O$};
\node[left=4pt,text=black] at (0,1.2) {$1$};
\begin{scope}\clip (-5,-1.5) rectangle (5,2.9);
\draw[curve,samples=140,domain=-5:-.15,variable=\t] plot ({\t},{1.2*(1+1/\t)});
\draw[curve,samples=140,domain=.15:5,variable=\t] plot ({\t},{1.2*(1+1/\t)});
\end{scope}
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


$$
\boxed{\sqrt{x^2}=\lvert x\rvert=\begin{cases}x,&x\ge0\\-x,&x<0\end{cases}\qquad\sqrt[3]{x^3}=x}
$$

**Bảng 5.24. Đưa nhân tử ra ngoài căn tại vô cực**

| Đưa ra ngoài căn | Hệ thức |
|---|---|
| Căn bậc chẵn | $\sqrt[2k]{x^{2k}A}=\lvert x\rvert\sqrt[2k]{A}$ |
| Căn bậc lẻ | $\sqrt[2k+1]{x^{2k+1}A}=x\sqrt[2k+1]{A}$ |
| Căn bậc hai | $\dfrac{\sqrt{ax^2+bx+c}}{x}=\dfrac{\lvert x\rvert}{x}\sqrt{a+b/x+c/x^2}$ |

**Bảng 5.25. ★ Công thức tính nhanh giới hạn căn thức tại vô cực** ($a>0$).

| Biểu thức | $x\to+\infty$ | $x\to-\infty$ |
|---|---|---|
| $\dfrac{\sqrt{a^2x^2+bx+c}}{x}$ | $a$ | $-a$ |
| $\sqrt{a^2x^2+bx+c}-a\lvert x\rvert$ | $b/(2a)$ | $-b/(2a)$ |
| $\sqrt{a^2x^2+bx+c}-\sqrt{a^2x^2+dx+e}$ | $(b-d)/(2a)$ | $(d-b)/(2a)$ |
| $\sqrt[3]{a^3x^3+bx^2+cx+d}-ax$ | $b/(3a^2)$ | $b/(3a^2)$ |

**Bảng 5.26. Các dạng vô định và hệ thức biến đổi**

| Dạng | Hệ thức biến đổi |
|---|---|
| $0/0$ | Dạng 07 |
| $\infty/\infty$ | $P_p(x)/Q_q(x)=x^{p-q}\dfrac{a_p+\cdots+a_0/x^p}{b_q+\cdots+b_0/x^q}$ |
| $\infty-\infty$ | $\sqrt A-\sqrt B=(A-B)/(\sqrt A+\sqrt B)$; $A/B-C/D=(AD-BC)/(BD)$ |
| $0\cdot\infty$ | $fg=f/(1/g)=g/(1/f)$ khi các mẫu xác định |

**Bảng 5.27. Các dạng không vô định**

| Dạng không vô định | Kết quả |
|---|---|
| $A/(\pm\infty)$, $A\in\mathbb R$ | $0$ |
| $A+(\pm\infty)$, $A\in\mathbb R$ | $\pm\infty$ |
| $+\infty+(+\infty)$ | $+\infty$ |
| $-\infty+(-\infty)$ | $-\infty$ |
| Tích hai giới hạn vô cực | Cùng dấu: $+\infty$; trái dấu: $-\infty$ |
| $A\cdot(\pm\infty)$, $A\ne0$ | Theo bảng dấu Dạng 09 |

$$
\boxed{g(x)\le f(x)\le h(x),\quad\lim g=\lim h=L\quad\Rightarrow\quad\lim f=L}
$$

**Bảng 5.28. Giới hạn kẹp thường gặp**

| Giới hạn kẹp thường gặp | Kết quả |
|---|---|
| $\lim_{x\to\pm\infty}\dfrac{\sin x}{x^k}$, $\lim_{x\to\pm\infty}\dfrac{\cos x}{x^k}$ | $0$ |
| $\lim_{x\to0}x^k\sin(1/x)$, $\lim_{x\to0}x^k\cos(1/x)$ | $0$ |
| ★ $\lim_{x\to0}\sin(1/x)$ | Không tồn tại |
| ★ $\lim_{x\to+\infty}\sin x$, $\lim_{x\to+\infty}\cos x$ | Không tồn tại |

**Bảng 5.29. ★ Mô hình ứng dụng của giới hạn**

| ★ Mô hình ứng dụng | Giới hạn |
|---|---|
| Chi phí trung bình $C(x)=a+b/x$ | $\lim_{x\to+\infty}C(x)=a$ |
| Mô hình $F(t)=(at+b)/(ct+d)$, $c\ne0$ | $\lim_{t\to+\infty}F(t)=a/c$ |

## Bài 17. Hàm số liên tục

### Dạng 11. Liên tục tại một điểm và tìm tham số

$$
\boxed{f\text{ liên tục tại }a\iff\begin{cases}f(a)\text{ xác định}\\\lim_{x\to a}f(x)\text{ tồn tại hữu hạn}\\\lim_{x\to a}f(x)=f(a)\end{cases}}
$$

**Hình 5.13. Liên tục tại một điểm**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-1.4,-0.65) rectangle (11.3,5.3);
\node[font=\Large\bfseries\boldmath,anchor=south] at (4.95,5.1) {$\displaystyle \lim_{x\to a}f(x)=f(a)$};
\draw[axis] (0,0)--(10.6,0) node[right] {$x$};
\draw[axis] (0,-.25)--(0,4.0) node[above] {$y$};
\node[below left] at (0,0) {$O$};\draw[guide] (0,2.5) node[left=4pt,text=black] {$f(a)$} --(5,2.5)--(5,0) node[below=5pt,text=black] {$a$};
\draw[curve] (.8,.82)--(9.2,4.18);
\node[dot] at (5,2.5) {};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 5.14. Không xác định tại điểm**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-1,-0.65) rectangle (11.3,5.3);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.15,5.1) {$\displaystyle a\notin D_f$};
\draw[axis] (0,0)--(10.6,0) node[right] {$x$};
\draw[axis] (0,-.25)--(0,4.0) node[above] {$y$};
\node[below left] at (0,0) {$O$};\draw[guide] (0,2.5) node[left=4pt,text=black] {$L$} --(5,2.5)--(5,0) node[below=5pt,text=black] {$a$};
\draw[curve] (.8,.82)--(9.2,4.18);
\node[hole] at (5,2.5) {};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 5.15. Gián đoạn nhảy**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-1,-0.65) rectangle (11.3,5.3);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.15,5.1) {$\displaystyle L_-\ne L_+$};
\draw[axis] (0,0)--(10.6,0) node[right] {$x$};
\draw[axis] (0,-.25)--(0,4.0) node[above] {$y$};
\node[below left] at (0,0) {$O$};\draw[guide] (0,1.6) node[left=4pt,text=black] {$L_-$} --(5,1.6)--(5,0) node[below=5pt,text=black] {$a$};
\draw[guide] (0,3.0) node[left=4pt,text=black] {$L_+$} --(5,3.0)--(5,1.6);
\draw[curve] (.8,.76)--(5,1.6);
\draw[curve] (5,3)--(9.2,4.05);
\node[hole] at (5,1.6) {};\node[dot] at (5,3) {};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```

**Hình 5.16. Giới hạn khác giá trị hàm số**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-1.4,-0.65) rectangle (11.3,5.3);
\node[font=\Large\bfseries\boldmath,anchor=south] at (4.95,5.1) {$\displaystyle \lim_{x\to a}f(x)\ne f(a)$};
\draw[axis] (0,0)--(10.6,0) node[right] {$x$};
\draw[axis] (0,-.25)--(0,4.0) node[above] {$y$};
\node[below left] at (0,0) {$O$};\draw[guide] (0,2.5) node[left=4pt,text=black] {$L$} --(5,2.5)--(5,0) node[below=5pt,text=black] {$a$};
\draw[curve] (.8,.82)--(9.2,4.18);
\node[hole] at (5,2.5) {};\draw[guide] (0,3.65) node[left=4pt,text=black] {$f(a)$} --(5,3.65)--(5,2.5);\node[dot] at (5,3.65) {};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 5.30. Điều kiện liên tục tại một điểm và tìm tham số**

| Trường hợp | Điều kiện |
|---|---|
| $f(x)=g(x)$ khi $x\ne a$; $f(a)=m$ | $m=\lim_{x\to a}g(x)$ (hữu hạn) |
| $f(x)=g(x)$ khi $x<a$; $f(x)=h(x)$ khi $x\ge a$ | $\lim_{x\to a^-}g(x)=\lim_{x\to a^+}h(x)=h(a)$ |
| $f(x)=g(x)$ khi $x<a$; $f(a)=m$; $f(x)=h(x)$ khi $x>a$ | $\lim_{x\to a^-}g(x)=\lim_{x\to a^+}h(x)=m$ |
| $g,h$ liên tục tại $a$ | $g(a)=h(a)$ (và bằng $f(a)$) |

### Dạng 12. Liên tục trên khoảng, đoạn và tồn tại nghiệm

**Bảng 5.31. Liên tục trên khoảng, đoạn**

| Miền | Điều kiện |
|---|---|
| $(a;b)$ | Liên tục tại mọi $x\in(a;b)$ |
| $[a;b]$ | Liên tục trên $(a;b)$; $\lim_{x\to a^+}f(x)=f(a)$; $\lim_{x\to b^-}f(x)=f(b)$ |
| $[a;b)$ | Liên tục trên $(a;b)$; $\lim_{x\to a^+}f(x)=f(a)$ |
| $(a;b]$ | Liên tục trên $(a;b)$; $\lim_{x\to b^-}f(x)=f(b)$ |

**Hình 5.17. Liên tục trên đoạn**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-0.7,-0.65) rectangle (11.3,5.05);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.300000000000001,4.85) {$\displaystyle x\in[a;b]$};
\draw[axis] (0,0)--(10.6,0) node[right] {$x$};
\draw[axis] (0,-.25)--(0,4.0) node[above] {$y$};
\node[below left] at (0,0) {$O$};\draw[guide] (1.5,0) node[below=5pt,text=black] {$a$}--(1.5,1.2);
\draw[guide] (8.8,0) node[below=5pt,text=black] {$b$}--(8.8,2.6);
\draw[curve] (1.5,1.2) .. controls (3,4) and (4,3.7) .. (5.3,2.4) .. controls (6.7,1.1) and (7.8,1.5) .. (8.8,2.6);
\node[dot] at (1.5,1.2) {};\node[dot] at (8.8,2.6) {};
\node[above left=5pt] at (1.5,1.2) {$f(a)$};\node[above right=5pt] at (8.8,2.6) {$f(b)$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 5.32. Miền liên tục của các hàm số thường gặp**

| Hàm số | Miền liên tục |
|---|---|
| Đa thức | $\mathbb R$ |
| $P(x)/Q(x)$ | Từng khoảng xác định, $Q(x)\ne0$ |
| $\sin x,\ \cos x$ | $\mathbb R$ |
| $\tan x$ | $(-\pi/2+k\pi;\pi/2+k\pi)$, $k\in\mathbb Z$ |
| $\cot x$ | $(k\pi;(k+1)\pi)$, $k\in\mathbb Z$ |
| $\sqrt x$ | $[0;+\infty)$ (liên tục phải tại $0$) |
| $\sqrt[3]x,\ \lvert x\rvert$ | $\mathbb R$ |
| $\sqrt{g(x)}$, $g$ liên tục | Trên các khoảng/đoạn thuộc miền $g(x)\ge0$ |

$$
\boxed{f,g\text{ liên tục tại }a\Rightarrow\begin{cases}f\pm g,\ fg\text{ liên tục tại }a\\f/g\text{ liên tục tại }a\text{ nếu }g(a)\ne0\end{cases}}
$$

**Định lý tồn tại nghiệm**

$$
\boxed{\begin{cases}f\text{ liên tục trên }[a;b]\\f(a)f(b)<0\end{cases}\Rightarrow\exists c\in(a;b):f(c)=0}
$$

**Hình 5.18. Định lý tồn tại nghiệm – hàm số liên tục trên đoạn**

```tikz
\usepackage{tikz}
\begin{document}
\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}
\begin{tikzpicture}[x=1cm,y=1cm,line cap=round,line join=round,>=stealth,font=\large,text=black]
\definecolor{mainblue}{RGB}{35,79,156}
\definecolor{auxred}{RGB}{153,51,51}
\tikzset{axis/.style={black,line width=1pt,->},curve/.style={draw=mainblue,line width=1.8pt},guide/.style={draw=black!55,dashed,line width=.85pt},aux/.style={draw=auxred,dashed,line width=1.1pt},dot/.style={circle,fill=mainblue,inner sep=2.6pt},hole/.style={circle,draw=mainblue,fill=white,line width=1.3pt,inner sep=2.5pt}}
\path (-1.2,-2.35) rectangle (11.25,3.6);
\node[font=\Large\bfseries\boldmath,anchor=south] at (5.025,3.4) {$\displaystyle f(a)f(b)<0,\quad f(c)=0,\quad a<c<b$};
\draw[axis] (0,0)--(10.5,0) node[right] {$x$};
\draw[axis] (0,-2)--(0,2.6) node[above] {$y$};
\node[below left] at (0,0) {$O$};
\draw[guide] (1.5,0) node[above=5pt,text=black] {$a$}--(1.5,-1.5)--(0,-1.5) node[left=5pt,text=black] {$f(a)$};
\draw[guide] (8.8,0) node[below=5pt,text=black] {$b$}--(8.8,1.7)--(0,1.7) node[left=5pt,text=black] {$f(b)$};
\draw[curve] (1.5,-1.5) .. controls (3.1,-1.5) and (4,-.7) .. (5.2,0) .. controls (6.4,.7) and (7.5,1.7) .. (8.8,1.7);
\node[dot] at (1.5,-1.5) {};\node[dot] at (8.8,1.7) {};\node[dot] at (5.2,0) {};
\node[below right=5pt] at (5.2,0) {$c$};\node[auxred,above left=5pt] at (5.2,0) {$f(c)=0$};
\begin{pgfonlayer}{paper}
\fill[white] (current bounding box.south west) rectangle (current bounding box.north east);
\end{pgfonlayer}
\end{tikzpicture}
\end{document}
```


**Bảng 5.33. ★ Định lý giá trị trung gian và hệ quả**

| ★ Mở rộng | Kết luận |
|---|---|
| $f$ liên tục trên $[a;b]$, $m$ nằm giữa $f(a)$ và $f(b)$ | $\exists c\in(a;b):f(c)=m$ nếu $m$ nằm nghiêm ngặt giữa hai giá trị |
| $f$ liên tục, $f(a)f(b)<0$, $f$ đơn điệu nghiêm ngặt trên $[a;b]$ | Có đúng một nghiệm trên $(a;b)$ |
| $a<b<c$, $f$ liên tục trên $[a;c]$, $f(a)f(b)<0$, $f(b)f(c)<0$ | Có ít nhất hai nghiệm phân biệt |

> [!note] $f(a)f(b)>0$ không suy ra phương trình vô nghiệm. Điều kiện đổi dấu chỉ là điều kiện đủ.

## Công thức đại số bổ trợ

**Bảng 5.34. Hằng đẳng thức và công thức đại số**

| Hằng đẳng thức | Công thức |
|---|---|
| Bình phương | $(a\pm b)^2=a^2\pm2ab+b^2$ |
| Lập phương | $(a\pm b)^3=a^3\pm3a^2b+3ab^2\pm b^3$ |
| Hiệu bình phương | $a^2-b^2=(a-b)(a+b)$ |
| Tổng / hiệu lập phương | $a^3\pm b^3=(a\pm b)(a^2\mp ab+b^2)$ |
| Hiệu lũy thừa | $a^k-b^k=(a-b)\sum_{j=0}^{k-1}a^{k-1-j}b^j$ |
| Tam thức bậc hai có hai nghiệm | $ax^2+bx+c=a(x-x_1)(x-x_2)$ |
| Nghiệm kép $x_0$ | $ax^2+bx+c=a(x-x_0)^2$ |
| Giá trị tuyệt đối | $\lvert ab\rvert=\lvert a\rvert\lvert b\rvert$; $\lvert a+b\rvert\le\lvert a\rvert+\lvert b\rvert$ |
| Liên hợp | $(\sqrt A-\sqrt B)(\sqrt A+\sqrt B)=A-B$ |

**Bảng 5.35. ★ Công thức tổng hữu hạn**

| ★ Tổng hữu hạn | Kết quả |
|---|---|
| $\sum_{k=1}^n1$ | $n$ |
| $\sum_{k=1}^nk$ | $n(n+1)/2$ |
| $\sum_{k=1}^nk^2$ | $n(n+1)(2n+1)/6$ |
| $\sum_{k=1}^nk^3$ | $[n(n+1)/2]^2$ |
| $\sum_{k=0}^{n-1}q^k$ | $(1-q^n)/(1-q)$ nếu $q\ne1$; $n$ nếu $q=1$ |
| $\sum_{k=1}^n(v_k-v_{k+1})$ | $v_1-v_{n+1}$ |

## Tài liệu tham khảo

1. *Toán 11 – Tập một, Kết nối tri thức với cuộc sống*, NXB Giáo dục Việt Nam, Chương V, Bài 15–17.
2. Phan Nhật Linh, *Chuyên đề Giới hạn và hàm số liên tục – Toán 11, chương trình mới* (tài liệu PDF trong Project).
3. *Bộ 400 bài tập Giới hạn và Hàm số liên tục – Toán 11*, `Baitap_Gioihan.md` (tài liệu bài tập đi kèm).

