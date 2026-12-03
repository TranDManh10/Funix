---
title: "Đề kiểm tra cuối học kỳ I – Toán 11 – Đề 2 – Đáp án"
tags: [toan-11, de-thi, hoc-ky-1]
cssclasses: [hki-exam]
---

# ĐỀ KIỂM TRA CUỐI HỌC KỲ I – TOÁN 11

**Mã đề: 02 – ĐÁP ÁN VÀ LỜI GIẢI**  
**Bộ sách:** Kết nối tri thức với cuộc sống  
**Thời gian làm bài:** 90 phút (không kể thời gian phát đề)  
**Tổng điểm:** 10,0

Họ và tên: ..................................................................... Lớp: .....................

**Phạm vi:** Chương I, II, IV và V. Không kiểm tra Chương III (mẫu số liệu ghép nhóm). Được sử dụng máy tính cầm tay theo quy định. Góc tính bằng radian nếu không có ký hiệu độ.

> [!note] Quy ước mức độ câu hỏi
> - **Nhận biết (NB):** Nhận ra khái niệm, tính chất, công thức hoặc áp dụng trực tiếp trong tình huống quen thuộc.
> - **Thông hiểu (TH):** Giải thích, biến đổi, suy luận hoặc kết hợp các công thức trong dạng toán quen thuộc.
> - **Vận dụng (VD):** Mô hình hóa bài toán thực tế hoặc phối hợp nhiều bước suy luận để giải quyết yêu cầu tổng hợp.
> - Với câu có nhiều ý, mức độ được ghi riêng theo từng ý a), b), c), d). Đây là phân loại sư phạm tham khảo của bộ đề luyện tập, không phải ma trận chính thức của trường.

## PHẦN I. TRẮC NGHIỆM NHIỀU PHƯƠNG ÁN (3,0 điểm)

Thí sinh trả lời từ câu 1 đến câu 12. Mỗi câu chỉ chọn một phương án đúng (0,25 điểm/câu).

**Câu 1.** Giá trị chính xác của $\cos 75^\circ$ bằng

| **A.** $\dfrac{\sqrt{6}+\sqrt{2}}{4}$ | **B.** $\dfrac{\sqrt{6}-\sqrt{2}}{4}$ |
| :--- | :--- |
| **C.** $\dfrac{\sqrt{3}-1}{2}$ | **D.** $\dfrac{\sqrt{2}}{2}$ |

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_I_Luong_giac#Dạng 05. Công thức cộng, nhân đôi và hạ bậc|Chương I – Dạng 05. Công thức cộng, nhân đôi và hạ bậc]] (Bảng 1.10).
- [[Chuong_I_Luong_giac#Dạng 02. Xét dấu và tính giá trị lượng giác|Chương I – Dạng 02. Xét dấu và tính giá trị lượng giác]] (Bảng 1.5).

$$\cos(a+b)=\cos a\cos b-\sin a\sin b.$$

**Lời giải:**

Ta có $75^\circ=45^\circ+30^\circ$. Áp dụng công thức cộng:

$$
\begin{aligned}
\cos75^\circ&=\cos45^\circ\cos30^\circ-\sin45^\circ\sin30^\circ\\
&=\frac{\sqrt{2}}{2}\cdot\frac{\sqrt{3}}{2}-\frac{\sqrt{2}}{2}\cdot\frac{1}{2}\\
&=\boxed{\frac{\sqrt{6}-\sqrt{2}}4}.
\end{aligned}
$$

**Đáp án: B.**

---

**Câu 2.** Tập xác định của hàm số $y=\tan\left(2x+\dfrac{\pi}{6}\right)$ là tập các số thực $x$ thỏa mãn điều kiện nào sau đây? ($k\in\mathbb Z$)

| **A.** $x\ne\dfrac{\pi}{3}+k\pi$ | **B.** $x\ne\dfrac{\pi}{6}+k\pi$ |
| :--- | :--- |
| **C.** $x\ne-\dfrac{\pi}{12}+\dfrac{k\pi}{2}$ | **D.** $x\ne\dfrac{\pi}{6}+\dfrac{k\pi}{2}$ |

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_I_Luong_giac#Dạng 08. Tập xác định và tính chất hàm số|Chương I – Dạng 08. Tập xác định và tính chất hàm số]] (Bảng 1.17).

$$\tan u(x)\text{ xác định}\iff u(x)\ne\frac{\pi}{2}+k\pi,\quad k\in\mathbb Z.$$

**Lời giải:**

Để hàm số xác định, cần

$$
\begin{aligned}
2x+\frac{\pi}{6}&\ne\frac{\pi}{2}+k\pi\\
2x&\ne\frac{\pi}{3}+k\pi\\
x&\ne\frac{\pi}{6}+\frac{k\pi}{2},\quad k\in\mathbb Z.
\end{aligned}
$$

Vậy $D=\mathbb R\setminus\left\{\dfrac{\pi}{6}+\dfrac{k\pi}{2}:k\in\mathbb Z\right\}$.

**Đáp án: D.**

---

**Câu 3.** Giá trị lớn nhất của hàm số $y=2-3\sin x$ là

| **A.** $5$ | **B.** $2$ | **C.** $3$ | **D.** $-1$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_I_Luong_giac#Dạng 10. Tập giá trị, GTLN và GTNN|Chương I – Dạng 10. Tập giá trị, GTLN và GTNN]] (Bảng 1.25).

$$-1\le\sin x\le1,\qquad \max(A\sin x+B)=B+\lvert A\rvert.$$

**Lời giải:**

Từ $-1\le\sin x\le1$, nhân với $-3$ (đổi chiều bất đẳng thức) rồi cộng $2$:

$$-3\le-3\sin x\le3\Rightarrow -1\le 2-3\sin x\le5.$$

Giá trị $5$ đạt được khi $\sin x=-1$, chẳng hạn $x=-\dfrac{\pi}{2}$. Vậy $\max y=\boxed{5}$.

**Đáp án: A.**

---

**Câu 4.** Cho dãy số $(u_n)$ với $u_n=\dfrac{n}{n+1}$, $n\in\mathbb N^*$. Khẳng định nào sau đây đúng?

| **A.** Dãy giảm, bị chặn. | **B.** Dãy tăng, không bị chặn. |
| :--- | :--- |
| **C.** Dãy tăng, bị chặn. | **D.** Dãy không đổi. |

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_II_Day_so#Dạng 02. Tính tăng, giảm và bị chặn|Chương II – Dạng 02. Tính tăng, giảm và bị chặn]] (Bảng 2.4, 2.6).

$$u_{n+1}-u_n>0\ \forall n\Rightarrow (u_n)\text{ tăng}.$$

Dãy bị chặn nếu tồn tại hai số thực $m,M$ sao cho $m\le u_n\le M$ với mọi $n$.

**Lời giải:**

Với mọi $n\ge1$,

$$u_{n+1}-u_n=\frac{n+1}{n+2}-\frac{n}{n+1}=\frac{1}{(n+1)(n+2)}>0.$$

Do $0<n<n+1$ nên $0<u_n<1$ với mọi $n$. Vì vậy dãy vừa tăng vừa bị chặn.

**Đáp án: C.**

---

**Câu 5.** Ba số $2,m,14$ theo thứ tự lập thành một cấp số cộng. Giá trị của $m$ bằng

| **A.** $8$ | **B.** $6$ | **C.** $12$ | **D.** $16$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Nhận biết.

**Công thức:**

- [[Chuong_II_Day_so#Dạng 04. Tính chất và xác định cấp số cộng|Chương II – Dạng 04. Tính chất và xác định cấp số cộng]] (Bảng 2.9).

$$a,b,c\text{ lập CSC}\iff a+c=2b.$$

**Lời giải:**

Do $2,m,14$ lập thành cấp số cộng, ta có

$$m-2=14-m\iff 2m=16\iff\boxed{m=8}.$$

Kiểm tra: $8-2=14-8=6$.

**Đáp án: A.**

---

**Câu 6.** Tổng $3+6+12+24+48+96$ bằng

| **A.** $96$ | **B.** $189$ | **C.** $186$ | **D.** $192$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_II_Day_so#Dạng 08. Tổng cấp số nhân|Chương II – Dạng 08. Tổng cấp số nhân]] (Bảng 2.19 và công thức tổng hữu hạn).

$$S_n=u_1\frac{1-q^n}{1-q},\qquad q\ne1.$$

**Lời giải:**

Các số hạng tạo thành cấp số nhân có $u_1=3$, công bội $q=2$ và $n=6$ số hạng. Do đó

$$S_6=3\frac{1-2^6}{1-2}=3(64-1)=\boxed{189}.$$

**Đáp án: B.**

---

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

**Mức độ:** Nhận biết.

**Công thức:**

- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 11. Hình lăng trụ, hình hộp và hình chóp cụt|Chương IV – Dạng 11. Hình lăng trụ, hình hộp và hình chóp cụt]] (Bảng 4.15).

Các mặt bên của hình lăng trụ là hình bình hành; hai cạnh đối của hình bình hành song song.

**Lời giải:**

Mặt bên $BCC'B'$ của hình lăng trụ là hình bình hành. Hai cạnh đối của mặt bên này là $BC$ và $B'C'$. Do đó $BC\parallel B'C'$.

Các đường $AC$ cắt $BC$ tại $C$; $A'B'$ có phương của $AB$, không song song $BC$; $AA'$ không có phương nằm trong mặt phẳng đáy.

**Đáp án: D.**

---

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

**Mức độ:** Nhận biết.

**Công thức:**

- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 02. Tìm giao tuyến của hai mặt phẳng|Chương IV – Dạng 02. Tìm giao tuyến của hai mặt phẳng]] (Bảng 4.5).

Nếu hai mặt phẳng phân biệt có hai điểm chung phân biệt $M,N$ thì giao tuyến của chúng là $MN$.

**Lời giải:**

Vì $M\in AB\subset(NAB)$ và $M\in(MCD)$ nên $M$ là điểm chung. Tương tự, $N\in CD\subset(MCD)$ và $N\in(NAB)$ nên $N$ là điểm chung thứ hai.

Hai mặt phẳng phân biệt vì nếu trùng nhau thì cả bốn đỉnh của tứ diện cùng thuộc một mặt phẳng, mâu thuẫn. Vậy

$$(MCD)\cap(NAB)=\boxed{MN}.$$

**Đáp án: C.**

---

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

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 07. Định lý ba giao tuyến và giao tuyến song song|Chương IV – Dạng 07. Định lý ba giao tuyến và giao tuyến song song]] (Hệ quả giao tuyến song song).

Hai mặt phẳng phân biệt có điểm chung $I$, lần lượt chứa hai đường thẳng song song $a,b$ không đi qua $I$, thì giao tuyến là đường qua $I$ song song với $a,b$.

**Lời giải:**

Ta có $S\in(SAB)\cap(SCD)$. Mặt khác,

$$AB\subset(SAB),\quad CD\subset(SCD),\quad AB\parallel CD.$$

Vì $S$ không thuộc mặt phẳng đáy nên $S\notin AB\cup CD$. Áp dụng hệ quả định lý ba giao tuyến: giao tuyến là đường thẳng duy nhất đi qua $S$ và song song với $AB$ (đồng thời song song với $CD$).

**Đáp án: C.**

---

**Câu 10.** Giá trị của giới hạn $\displaystyle\lim_{n\to+\infty}\frac{2\cdot3^n+5^n}{4\cdot5^n-3^n}$ bằng

| **A.** $2$ | **B.** $\dfrac{1}{2}$ | **C.** $0$ | **D.** $\dfrac{1}{4}$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_V_Gioi_han#Dạng 02. Giới hạn phân thức và lũy thừa|Chương V – Dạng 02. Giới hạn phân thức và lũy thừa]] (Bảng 5.6, 5.7).

$$\frac{a^n}{b^n}=\left(\frac ab\right)^n,\qquad \lim_{n\to+\infty}q^n=0\quad\text{khi }\lvert q\rvert<1.$$

**Lời giải:**

Chia tử và mẫu cho $5^n$:

$$
\begin{aligned}
L&=\lim_{n\to+\infty}\frac{2(3/5)^n+1}{4-(3/5)^n}\\
&=\frac{2\cdot0+1}{4-0}=\boxed{\frac{1}{4}},
\end{aligned}
$$

vì $0<3/5<1$.

**Đáp án: D.**

---

**Câu 11.** Giá trị của giới hạn $\displaystyle\lim_{x\to2^+}\frac{3-x}{x-2}$ bằng

| **A.** $-\infty$ | **B.** $+\infty$ | **C.** $0$ | **D.** $1$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_V_Gioi_han#Dạng 09. Giới hạn vô cực tại một điểm|Chương V – Dạng 09. Giới hạn vô cực tại một điểm]] (Bảng 5.20).

$$\lim f(x)=A>0,\quad g(x)\to0^+\Rightarrow\frac{f(x)}{g(x)}\to+\infty.$$

**Lời giải:**

Khi $x\to2^+$, tử số $3-x\to1>0$. Mẫu số $x-2>0$ và tiến tới $0$. Do đó

$$\boxed{\lim_{x\to2^+}\frac{3-x}{x-2}=+\infty}.$$

**Đáp án: B.**

---

**Câu 12.** Hàm số $y=\sqrt{x+2}$ liên tục trên khoảng nào sau đây?

| **A.** $(-2;+\infty)$ | **B.** $(-3;1)$ | **C.** $(-\infty;-2)$ | **D.** $(-\infty;+\infty)$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Nhận biết.

**Công thức:**

- [[Chuong_V_Gioi_han#Dạng 12. Liên tục trên khoảng, đoạn và tồn tại nghiệm|Chương V – Dạng 12. Liên tục trên khoảng, đoạn và tồn tại nghiệm]] (Bảng 5.32).

Hàm căn bậc hai $\sqrt{u(x)}$ liên tục tại những điểm $u(x)>0$ nếu $u$ liên tục; liên tục một phía tại đầu mút miền xác định khi giới hạn một phía bằng giá trị hàm.

**Lời giải:**

Điều kiện xác định $x+2\ge0\iff x\ge-2$. Hàm $x+2$ là đa thức liên tục trên $\mathbb R$; căn bậc hai liên tục với đối số dương. Vì vậy $y=\sqrt{x+2}$ liên tục trên $(-2;+\infty)$ (và liên tục phải tại $-2$).

Ba khoảng còn lại đều chứa điểm $x<-2$ nên không thể là khoảng liên tục của hàm đã cho.

**Đáp án: A.**

---

## PHẦN II. TRẮC NGHIỆM ĐÚNG/SAI (2,0 điểm)

Thí sinh trả lời câu 1 và câu 2. Trong mỗi ý a), b), c), d), chọn Đúng hoặc Sai.

**Quy ước chấm:** Mỗi câu đúng 1, 2, 3 hoặc 4 ý lần lượt được 0,10; 0,25; 0,50 hoặc 1,00 điểm. Không đúng ý nào: 0 điểm.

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

**Mức độ:** a) Nhận biết; b) Thông hiểu; c) Thông hiểu; d) Vận dụng.

**Công thức:**

- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 11. Hình lăng trụ, hình hộp và hình chóp cụt|Chương IV – Dạng 11. Hình lăng trụ, hình hộp và hình chóp cụt]] (Bảng 4.15).
- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 09. Chứng minh hai mặt phẳng song song|Chương IV – Dạng 09. Chứng minh hai mặt phẳng song song]] (Dấu hiệu nhận biết hai mặt phẳng song song).
- [[Chuong_IV_Hinh_hoc_khong_gian#Hình học phẳng bổ trợ|Chương IV – Hình học phẳng bổ trợ]] (Bảng 4.18, 4.19).

Đường trung bình tam giác: $MP\parallel BC$, $MP=BC/2$. Các cạnh đối hình bình hành song song và bằng nhau. Hai mặt phẳng phân biệt song song nếu hai đường thẳng cắt nhau trong mặt phẳng này lần lượt song song với hai đường thẳng cắt nhau trong mặt phẳng kia.

Diện tích hình bình hành có hai cạnh $a,b$ và góc xen giữa $\theta$: $S=ab\sin\theta$.

**Lời giải:**

**a) Đúng.** Mặt bên $ABB'A'$ là hình bình hành. Vì $M,N$ là trung điểm của hai cạnh đối $AB,A'B'$ nên $AMNA'$ là hình bình hành. Suy ra $MN\parallel AA'$, không phải chéo nhau.

**b) Đúng.** Trong tam giác $ABC$, $M,P$ là trung điểm nên $MP\parallel BC$. Mặt bên $BCC'B'$ là hình bình hành nên $BC\parallel B'C'$. Suy ra $MP\parallel B'C'$.

**c) Đúng.** Ta có $MN\parallel BB'$ và $MP\parallel BC$. Hai đường $MN,MP$ cắt nhau tại $M$; $BB',BC$ cắt nhau tại $B$. Mặt phẳng $(MNP)$ phân biệt với $(BCC')$ vì $M\in AB$ và $M\ne B$, trong khi $AB\cap(BCC')=\{B\}$. Theo dấu hiệu nhận biết,

$$(MNP)\parallel(BCC').$$

**d) Sai.** Tương tự ý a), $PQ\parallel AA'$ và $PQ=AA'$. Vậy $MPQN$ là hình bình hành. Hai cạnh xuất phát từ $M$ có độ dài $MP=BC/2$ và $MN=BB'$; chúng lần lượt cùng phương với hai cạnh $BC,BB'$ của hình bình hành $BCC'B'$. Giá trị sin của các góc xen giữa bằng nhau. Do đó

$$\frac{S_{MPQN}}{S_{BCC'B'}}=\frac{(BC/2)\,BB'}{BC\,BB'}=\boxed{\frac{1}{2}}\ne\frac{1}{4}.$$

**Đáp án: a) Đ; b) Đ; c) Đ; d) S.**

---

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

**Mức độ:** a) Thông hiểu; b) Nhận biết; c) Thông hiểu; d) Thông hiểu.

**Công thức:**

- [[Chuong_V_Gioi_han#Dạng 07. Khử dạng vô định 0/0|Chương V – Dạng 07. Khử dạng vô định 0/0]] (Bảng 5.15).
- [[Chuong_V_Gioi_han#Dạng 08. Giới hạn một bên và hàm số từng đoạn|Chương V – Dạng 08. Giới hạn một bên và hàm số từng đoạn]] (Bảng 5.18).
- [[Chuong_V_Gioi_han#Dạng 11. Liên tục tại một điểm và tìm tham số|Chương V – Dạng 11. Liên tục tại một điểm và tìm tham số]] (Bảng 5.30).
- [[Chuong_V_Gioi_han#Dạng 12. Liên tục trên khoảng, đoạn và tồn tại nghiệm|Chương V – Dạng 12. Liên tục trên khoảng, đoạn và tồn tại nghiệm]] (Bảng 5.32).

$$x^2-a^2=(x-a)(x+a).$$

Điều kiện liên tục tại $x=a$:

$$\lim_{x\to a^-}f(x)=\lim_{x\to a^+}f(x)=f(a)$$

với các giới hạn hữu hạn. Đa thức liên tục trên $\mathbb R$.

**Lời giải:**

**a) Sai.** Khi $x<2$ thì $x\ne2$, do đó

$$f(x)=\frac{(x-2)(x+2)}{x-2}=x+2.$$

Vậy $\displaystyle\lim_{x\to2^-}f(x)=4$, không phải $0$.

**b) Đúng.** Với $x>2$, $f(x)=mx-1$. Thay trực tiếp:

$$\lim_{x\to2^+}f(x)=2m-1.$$

**c) Đúng.** Ta có $f(2)=2m-1$. Để hàm số liên tục tại $2$ cần và đủ

$$4=2m-1=f(2)\iff\boxed{m=\frac{5}{2}}.$$

**d) Sai.** Khi $m=2$, giới hạn trái bằng $4$, giới hạn phải bằng $3$ và $f(2)=3$. Hai giới hạn một phía không bằng nhau, nên hàm gián đoạn tại $2$ và không liên tục trên $\mathbb R$.

**Đáp án: a) S; b) Đ; c) Đ; d) S.**

---

## PHẦN III. TRẮC NGHIỆM TRẢ LỜI NGẮN (2,0 điểm)

Thí sinh trả lời từ câu 1 đến câu 4. Mỗi câu đúng được 0,5 điểm. Chỉ ghi kết quả cuối cùng; làm tròn theo yêu cầu nếu có.

**Câu 1.** Tại một trạm quan trắc, độ cao mực nước (mét) trong ngày được mô hình hóa bởi hàm số

$$h(t)=5+2\cos\left(\frac{\pi t}{6}\right),\qquad 0\le t<24,$$

trong đó $t$ là số giờ tính từ lúc 0 giờ. Trong khoảng thời gian đã cho, mực nước bằng $6$ mét tại bao nhiêu thời điểm?

**Trả lời:** ....................

**Mức độ:** Vận dụng.

**Công thức:**

- [[Chuong_I_Luong_giac#Dạng 10. Tập giá trị, GTLN và GTNN|Chương I – Dạng 10. Tập giá trị, GTLN và GTNN]] (Bảng 1.28).
- [[Chuong_I_Luong_giac#Dạng 11. Bốn phương trình lượng giác cơ bản|Chương I – Dạng 11. Bốn phương trình lượng giác cơ bản]] (Bảng 1.30).
- [[Chuong_I_Luong_giac#Dạng 12. Phương trình lượng giác tổng hợp|Chương I – Dạng 12. Phương trình lượng giác tổng hợp]] (Bảng 1.36).

$$\cos u=\cos v\iff u=\pm v+2k\pi,\quad k\in\mathbb Z.$$

Để lấy nghiệm thuộc $[a;b)$ của họ $t=t_0+kT$ ($T>0$), giải $a\le t_0+kT<b$.

**Lời giải:**

Mực nước bằng $6$ mét khi

$$5+2\cos\left(\frac{\pi t}{6}\right)=6\iff\cos\left(\frac{\pi t}{6}\right)=\frac{1}{2}.$$

Suy ra

$$\frac{\pi t}{6}=\pm\frac{\pi}{3}+2k\pi\iff t=\pm2+12k,\quad k\in\mathbb Z.$$

- Với $t=2+12k$, điều kiện $0\le t<24$ cho $k=0,1$, tương ứng $t=2,14$.
- Với $t=-2+12k$, điều kiện trên cho $k=1,2$, tương ứng $t=10,22$.

Có bốn thời điểm phân biệt: $2,10,14,22$ giờ.

**Đáp án: $\boxed{4}$.**

---

**Câu 2.** Một hội trường có 16 hàng ghế. Hàng đầu tiên có 18 ghế, mỗi hàng tiếp theo có nhiều hơn hàng ngay trước nó 3 ghế. Hỏi hội trường có tất cả bao nhiêu ghế?

**Trả lời:** ....................

**Mức độ:** Vận dụng.

**Công thức:**

- [[Chuong_II_Day_so#Dạng 03. Nhận biết và số hạng tổng quát|Chương II – Dạng 03. Nhận biết và số hạng tổng quát]] (Bảng 2.8).
- [[Chuong_II_Day_so#Dạng 05. Tổng cấp số cộng và ứng dụng|Chương II – Dạng 05. Tổng cấp số cộng và ứng dụng]] (Công thức tổng $S_n$ và Bảng 2.11).

$$u_n=u_1+(n-1)d,\qquad S_n=\frac{n(u_1+u_n)}2.$$

**Lời giải:**

Gọi $u_n$ là số ghế ở hàng thứ $n$. Dãy $(u_n)$ là cấp số cộng với $u_1=18$, $d=3$.

Số ghế hàng cuối:

$$u_{16}=18+15\cdot3=63.$$

Tổng số ghế trong 16 hàng:

$$S_{16}=\frac{16(18+63)}{2}=8\cdot81=\boxed{648}.$$

**Đáp án: 648 ghế.**

---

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

**Mức độ:** Vận dụng.

**Công thức:**

- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 09. Chứng minh hai mặt phẳng song song|Chương IV – Dạng 09. Chứng minh hai mặt phẳng song song]] (Tính chất giao tuyến của hai mặt phẳng song song với mặt phẳng thứ ba).
- [[Chuong_IV_Hinh_hoc_khong_gian#Hình học phẳng bổ trợ|Chương IV – Hình học phẳng bổ trợ]] (Bảng 4.18).

Hai mặt phẳng song song bị mặt phẳng thứ ba cắt theo hai giao tuyến song song. Hệ quả Thalès trong tam giác: $MK\parallel AB\Rightarrow DM/DA=DK/DE=MK/AE$ trong tam giác $DAE$.

**Lời giải:**

Gọi $(P)$ là mặt phẳng qua $M$ và song song với $(SAB)$. Mặt phẳng đáy cắt $(P)$ theo $MN$ và cắt $(SAB)$ theo $AB$, vì vậy $MN\parallel AB\parallel CD$.

Trong mặt phẳng đáy, kẻ qua $D$ đường thẳng song song với $BC$ và gọi $E$ là giao điểm với $AB$. Khi đó $EBCD$ là hình bình hành nên $EB=CD=4$ cm. Vì $AB=8$ cm, ta có $AE=4$ cm.

Gọi $K=MN\cap DE$. Do $MK\parallel AE$, theo Thalès trong tam giác $DAE$:

$$\frac{MK}{AE}=\frac{DM}{DA}=1-\frac{AM}{AD}=\frac{1}{4}.$$

Suy ra $MK=4\cdot\dfrac{1}{4}=1$ cm. Tứ giác $KNCD$ là hình bình hành vì $KN\parallel CD$ và $KD\parallel NC$. Do đó $KN=CD=4$ cm. $K$ nằm giữa $M,N$, nên

$$MN=MK+KN=1+4=\boxed{5\,\mathrm{cm}}.$$

**Đáp án: 5.**

---

**Câu 4.** Một quả bóng được thả rơi từ độ cao $6$ m. Sau mỗi lần chạm đất, bóng nảy lên đến độ cao bằng $\dfrac{2}{3}$ độ cao trước đó, rồi lại rơi xuống. Giả sử quá trình tiếp diễn vô hạn theo quy luật này. Tính tổng quãng đường bóng đi được (đơn vị mét).

**Trả lời:** ....................

**Mức độ:** Vận dụng.

**Công thức:**

- [[Chuong_V_Gioi_han#Dạng 05. Cấp số nhân lùi vô hạn, tổng và truy hồi|Chương V – Dạng 05. Cấp số nhân lùi vô hạn, tổng và truy hồi]] (Công thức tổng cấp số nhân lùi vô hạn và Bảng 5.12).

$$S=\frac{u_1}{1-q},\qquad \lvert q\rvert<1.$$

**Lời giải:**

Quãng đường rơi lần đầu là $6$ m. Độ cao sau lần nảy thứ $k$ là $h_k=6(2/3)^k$, $k\ge1$. Sau lần rơi đầu, mỗi độ cao $h_k$ được đi qua hai lần (nảy lên và rơi xuống).

Dãy độ cao nảy lên là cấp số nhân lùi vô hạn với số hạng đầu $h_1=4$ và công bội $2/3$. Tổng độ cao các lần nảy:

$$\sum_{k=1}^{\infty}h_k=\frac{4}{1-2/3}=12\ \mathrm{m}.$$

Tổng quãng đường:

$$L=6+2\cdot12=\boxed{30\,\mathrm{m}}.$$

**Đáp án: 30.**

---

## PHẦN IV. TỰ LUẬN (3,0 điểm)

Trình bày lập luận và các bước giải. Mỗi câu 0,75 điểm.

**Câu 1.** Giải phương trình

$$\sin 2x=\cos x.$$

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_I_Luong_giac#Dạng 05. Công thức cộng, nhân đôi và hạ bậc|Chương I – Dạng 05. Công thức cộng, nhân đôi và hạ bậc]] (Bảng 1.11).
- [[Chuong_I_Luong_giac#Dạng 11. Bốn phương trình lượng giác cơ bản|Chương I – Dạng 11. Bốn phương trình lượng giác cơ bản]] (Bảng 1.30, 1.32).
- [[Chuong_I_Luong_giac#Dạng 12. Phương trình lượng giác tổng hợp|Chương I – Dạng 12. Phương trình lượng giác tổng hợp]] (Bảng 1.35).

$$\sin 2x=2\sin x\cos x,\qquad AB=0\iff A=0\ \text{hoặc}\ B=0.$$

$$\cos x=0\iff x=\frac{\pi}{2}+k\pi,$$

$$\sin x=\sin v\iff x=v+2k\pi\ \text{hoặc}\ x=\pi-v+2k\pi.$$

**Lời giải:**

Phương trình xác định với mọi $x\in\mathbb R$. Áp dụng công thức nhân đôi:

$$\begin{aligned}\sin2x=\cos x&\iff2\sin x\cos x-\cos x=0\\&\iff\cos x(2\sin x-1)=0.\end{aligned}$$

**Trường hợp 1:** $\cos x=0\iff x=\dfrac{\pi}{2}+k\pi$.

**Trường hợp 2:** $2\sin x-1=0\iff\sin x=\dfrac{1}{2}=\sin\dfrac{\pi}{6}$.

Do đó $x=\dfrac{\pi}{6}+2k\pi$ hoặc $x=\dfrac{5\pi}{6}+2k\pi$.

Vậy tập nghiệm gồm ba họ nghiệm:

$$\boxed{\begin{aligned}x&=\frac{\pi}{2}+k\pi,\\x&=\frac{\pi}{6}+2k\pi,\\x&=\frac{5\pi}{6}+2k\pi,\quad k\in\mathbb Z.\end{aligned}}$$

Không được chia hai vế cho $\cos x$ khi chưa xét $\cos x=0$, vì sẽ làm mất họ nghiệm đầu.

**Thang điểm (0,75 điểm):** Biến đổi thành phương trình tích (0,25); giải trường hợp $\cos x=0$ (0,25); giải trường hợp $\sin x=1/2$ (0,25).

---

**Câu 2.** Cho cấp số nhân $(u_n)$ có $u_2=12$ và $u_5=324$. Xác định số hạng đầu $u_1$, công bội $q$ và tính tổng sáu số hạng đầu tiên.

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_II_Day_so#Dạng 06. Nhận biết và số hạng tổng quát|Chương II – Dạng 06. Nhận biết và số hạng tổng quát]] (Bảng 2.13).
- [[Chuong_II_Day_so#Dạng 07. Tính chất và xác định cấp số nhân|Chương II – Dạng 07. Tính chất và xác định cấp số nhân]] (Bảng 2.15).
- [[Chuong_II_Day_so#Dạng 08. Tổng cấp số nhân|Chương II – Dạng 08. Tổng cấp số nhân]] (Bảng 2.19 và công thức tổng hữu hạn).

$$u_n=u_1q^{n-1},\qquad q^{j-i}=\frac{u_j}{u_i}\quad(u_i\ne0,\ j>i).$$

$$S_n=u_1\frac{1-q^n}{1-q},\quad q\ne1.$$

**Lời giải:**

Từ hai dữ kiện, ta lập hệ

$$\begin{cases}u_1q=12,\\u_1q^4=324.\end{cases}$$

Vì $u_1q=12\ne0$, chia phương trình thứ hai cho phương trình thứ nhất:

$$q^3=\frac{324}{12}=27\Rightarrow q=3.$$

Thế vào phương trình đầu:

$$u_1=\frac{12}{3}=4.$$

Tổng sáu số hạng đầu:

$$S_6=4\frac{1-3^6}{1-3}=4\frac{1-729}{-2}=\boxed{1456}.$$

**Kết quả:** $\boxed{u_1=4,\ q=3,\ S_6=1456}$.

**Thang điểm (0,75 điểm):** Lập hệ (0,25); xác định $u_1,q$ (0,25); tính đúng tổng (0,25).

---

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

**Mức độ:** a) Thông hiểu; b) Vận dụng.

**Công thức:**

- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 02. Tìm giao tuyến của hai mặt phẳng|Chương IV – Dạng 02. Tìm giao tuyến của hai mặt phẳng]] (Bảng 4.5).
- [[Chuong_IV_Hinh_hoc_khong_gian#Hình học phẳng bổ trợ|Chương IV – Hình học phẳng bổ trợ]] (Bảng 4.18 – Thalès, tam giác đồng dạng).

Hai mặt phẳng phân biệt có hai điểm chung thì giao tuyến là đường thẳng nối hai điểm đó. Nếu hai tam giác đồng dạng thì các cạnh tương ứng tỉ lệ. Định lý Thalès và hệ quả cũng dùng được với các đường thẳng kéo dài (dùng tam giác đồng dạng phù hợp).

**Lời giải:**

**a) Tìm giao tuyến.** Trong tam giác $ABC$:

$$\frac{AM}{AB}=\frac{1}{2}\ne\frac{2}{3}=\frac{AN}{AC}.$$

Nếu $MN\parallel BC$ thì hai tỉ số phải bằng nhau theo Thalès, mâu thuẫn. Vậy $MN$ và $BC$ cắt nhau tại $I$ trong mặt phẳng $(ABC)$.

Do $I\in MN\subset(DMN)$, $I\in BC\subset(BCD)$ nên $I$ là điểm chung. Ngoài ra, $D$ là điểm chung thứ hai, phân biệt với $I$ (vì $D\notin(ABC)$). Hai mặt phẳng không trùng nhau vì $M\notin(BCD)$. Suy ra

$$\boxed{(DMN)\cap(BCD)=DI}.$$

**b) Tính tỉ số.** Trong mặt phẳng $(ABC)$, kẻ qua $C$ đường thẳng song song với $AB$, cắt đường thẳng $MN$ tại $E$.

Do $AM\parallel CE$, $A,N,C$ thẳng hàng và $M,N,E$ thẳng hàng, hai tam giác $AMN$ và $CEN$ đồng dạng (g.g). Suy ra

$$\frac{CE}{AM}=\frac{CN}{AN}=\frac{1/3}{2/3}=\frac{1}{2}\Rightarrow CE=\frac{AB}{4}.$$

Lại có $MB=AB/2$. Hai tam giác $IMB$ và $IEC$ đồng dạng vì $MB\parallel EC$, $I,M,E$ thẳng hàng và $I,B,C$ thẳng hàng. Vì vậy

$$\boxed{\frac{BI}{CI}=\frac{MB}{CE}=\frac{AB/2}{AB/4}=2}.$$

**Thang điểm (0,75 điểm):** Xác định điểm chung $I$ và giao tuyến $DI$ (0,25); dựng đường phụ và tính $CE=AB/4$ (0,25); chứng minh đồng dạng và tính đúng tỉ số (0,25).

---

**Câu 4.**

- a) Tính $\displaystyle\lim_{x\to1}\frac{\sqrt{3x+1}-2}{x^2-1}$.
- b) Tính hai giới hạn một phía của hàm số $g(x)=\dfrac{x+2}{x-1}$ tại $x=1$. Từ đó, kết luận giới hạn $\displaystyle\lim_{x\to1}g(x)$ có tồn tại hay không.

**Mức độ:** a) Thông hiểu; b) Thông hiểu.

**Công thức:**

- [[Chuong_V_Gioi_han#Dạng 07. Khử dạng vô định 0/0|Chương V – Dạng 07. Khử dạng vô định 0/0]] (Bảng 5.15).
- [[Chuong_V_Gioi_han#Dạng 09. Giới hạn vô cực tại một điểm|Chương V – Dạng 09. Giới hạn vô cực tại một điểm]] (Bảng 5.20, 5.21).
- [[Chuong_V_Gioi_han#Dạng 08. Giới hạn một bên và hàm số từng đoạn|Chương V – Dạng 08. Giới hạn một bên và hàm số từng đoạn]] (Bảng 5.18).

$$\sqrt A-\sqrt B=\frac{A-B}{\sqrt A+\sqrt B},\quad x^2-1=(x-1)(x+1).$$

Nếu tử tiến tới $A>0$ và mẫu tiến tới $0^+$ ($0^-$) thì thương tiến tới $+\infty$ ($-\infty$). Giới hạn hai phía không tồn tại nếu hai giới hạn một phía khác nhau.

**Lời giải:**

**a)** Thay $x=1$ thấy tử và mẫu đều bằng $0$. Nhân liên hợp và phân tích mẫu:

$$\begin{aligned}
L&=\lim_{x\to1}\frac{3x+1-4}{(x^2-1)(\sqrt{3x+1}+2)}\\
&=\lim_{x\to1}\frac{3(x-1)}{(x-1)(x+1)(\sqrt{3x+1}+2)}\\
&=\lim_{x\to1}\frac{3}{(x+1)(\sqrt{3x+1}+2)}\\
&=\frac{3}{2\cdot4}=\boxed{\frac{3}{8}}.
\end{aligned}$$

Phép rút gọn hợp lệ với $x\ne1$ trong lân cận $1$.

**b)** Khi $x\to1$, tử $x+2$ tiến tới $3>0$.

- Khi $x\to1^-$, mẫu $x-1<0$ và tiến tới $0$. Suy ra $\displaystyle\lim_{x\to1^-}g(x)=-\infty$.
- Khi $x\to1^+$, mẫu $x-1>0$ và tiến tới $0$. Suy ra $\displaystyle\lim_{x\to1^+}g(x)=+\infty$.

Hai giới hạn một phía khác nhau, nên $\boxed{\lim_{x\to1}g(x)\text{ không tồn tại}}$ (kể cả giới hạn vô cực hai phía).

**Thang điểm (0,75 điểm):** Ý a tính đúng (0,25); ý b tính đúng hai giới hạn một phía (0,25); kết luận đúng (0,25).

---

**HẾT**
