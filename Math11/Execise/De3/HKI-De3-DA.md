---
title: "Đề kiểm tra cuối học kỳ I – Toán 11 – Đề 3 – Đáp án"
tags: [toan-11, de-thi, hoc-ky-1]
cssclasses: [hki-exam]
---

# ĐỀ KIỂM TRA CUỐI HỌC KỲ I – TOÁN 11

**Mã đề: 03 – ĐÁP ÁN VÀ LỜI GIẢI**  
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

**Câu 1.** Số đo radian của góc $225^\circ$ là

| **A.** $\dfrac{3\pi}{4}$ | **B.** $\dfrac{7\pi}{4}$ | **C.** $\dfrac{5\pi}{4}$ | **D.** $\dfrac{4\pi}{5}$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Nhận biết.

**Công thức:**

- [[Chuong_I_Luong_giac#Dạng 01. Góc lượng giác, đổi đơn vị và độ dài cung|Chương I – Dạng 01. Góc lượng giác, đổi đơn vị và độ dài cung]] (Bảng 1.1).

$$
\alpha=\frac{a\pi}{180}.
$$

**Lời giải:**

Thay $a=225$ vào công thức:

$$
\alpha=\frac{225\pi}{180}=\boxed{\frac{5\pi}{4}}.
$$

**Đáp án:** C.

---

**Câu 2.** Cho $\sin x=\dfrac{2}{3}$. Giá trị của $\cos 2x$ bằng

| **A.** $\dfrac19$ | **B.** $-\dfrac19$ | **C.** $\dfrac59$ | **D.** $\dfrac89$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Nhận biết.

**Công thức:**

- [[Chuong_I_Luong_giac#Dạng 05. Công thức cộng, nhân đôi và hạ bậc|Chương I – Dạng 05. Công thức cộng, nhân đôi và hạ bậc]] (Bảng 1.11).

$$
\cos 2x=1-2\sin^2x.
$$

**Lời giải:**

Áp dụng công thức nhân đôi:

$$
\cos 2x=1-2\left(\frac23\right)^2=1-\frac89=\boxed{\frac19}.
$$

**Đáp án:** A.

---

**Câu 3.** Hàm số nào sau đây là hàm số lẻ?

| **A.** $y=\sin x+\cos x$ | **B.** $y=\cos x$ |
| :--- | :--- |
| **C.** $y=\sin^2x$ | **D.** $y=\sin 2x$ |

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_I_Luong_giac#Dạng 08. Tập xác định và tính chất hàm số|Chương I – Dạng 08. Tập xác định và tính chất hàm số]] (Bảng 1.16, 1.18 và 1.19).

$$
f(-x)=-f(x)\quad (\forall x\in D),\qquad D\text{ đối xứng qua }0.
$$

**Lời giải:**

Cả bốn hàm số đều xác định trên $\mathbb R$. Ta có $\cos(-x)=\cos x$ và $\sin^2(-x)=\sin^2x$ nên B, C là hàm chẵn và không lẻ. Hàm ở A có $f(0)=1\ne0$ nên không lẻ. Với D, $f(-x)=\sin(-2x)=-\sin 2x=-f(x)$. Vậy D là hàm lẻ.

**Đáp án:** D.

---

**Câu 4.** Cho dãy số $(u_n)$ xác định bởi $u_1=2$, $u_{n+1}=2u_n-1$ với $n\ge1$. Số hạng $u_4$ bằng

| **A.** $7$ | **B.** $9$ | **C.** $11$ | **D.** $15$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Nhận biết.

**Công thức:**

- [[Chuong_II_Day_so#Dạng 01. Xác định số hạng và số hạng tổng quát|Chương II – Dạng 01. Xác định số hạng và số hạng tổng quát]] (Bảng 2.1).

$$
u_{n+1}=F(n,u_n).
$$

**Lời giải:**

Tính liên tiếp theo hệ thức truy hồi:

$$
\begin{aligned}u_2&=2\cdot2-1=3,\\u_3&=2\cdot3-1=5,\\u_4&=2\cdot5-1=\boxed{9}.\end{aligned}
$$

**Đáp án:** B.

---

**Câu 5.** Cho dãy số $(u_n)$ có $u_n=7-3n$, $n\in\mathbb N^*$. Dãy số này là một cấp số cộng có công sai bằng

| **A.** $3$ | **B.** $7$ | **C.** $-3$ | **D.** $4$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Nhận biết.

**Công thức:**

- [[Chuong_II_Day_so#Dạng 03. Nhận biết và số hạng tổng quát|Chương II – Dạng 03. Nhận biết và số hạng tổng quát]] (Bảng 2.8).

$$
u_{n+1}-u_n=d.
$$

**Lời giải:**

Ta có $u_{n+1}=7-3(n+1)=4-3n$. Do đó

$$
u_{n+1}-u_n=(4-3n)-(7-3n)=-3.
$$

 Hiệu không phụ thuộc vào $n$, nên dãy là cấp số cộng có $d=-3$.

**Đáp án:** C.

---

**Câu 6.** Cho cấp số nhân có $u_1=2$ và công bội $q=-3$. Giá trị của $u_4$ bằng

| **A.** $54$ | **B.** $-54$ | **C.** $18$ | **D.** $-18$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Nhận biết.

**Công thức:**

- [[Chuong_II_Day_so#Dạng 06. Nhận biết và số hạng tổng quát|Chương II – Dạng 06. Nhận biết và số hạng tổng quát]] (Bảng 2.13).

$$
u_n=u_1q^{n-1}.
$$

**Lời giải:**

Thay $n=4$:

$$
u_4=2\cdot(-3)^3=\boxed{-54}.
$$

**Đáp án:** B.

---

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

**Mức độ:** Nhận biết.

**Công thức:**

- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 01. Các tính chất cơ bản và cách xác định mặt phẳng|Chương IV – Dạng 01. Các tính chất cơ bản và cách xác định mặt phẳng]] (Bảng 4.4).

Hình chóp có đáy là đa giác $n$ cạnh thì có $n$ mặt bên và một mặt đáy, tức $n+1$ mặt.

**Lời giải:**

Đáy có năm cạnh nên năm mặt bên là $(SAB)$, $(SBC)$, $(SCD)$, $(SDE)$, $(SEA)$ (các mặt tam giác tương ứng). Cộng thêm mặt đáy $ABCDE$, có $5+1=6$ mặt.

**Đáp án:** D.

---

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

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 12. Phép chiếu song song và hình biểu diễn|Chương IV – Dạng 12. Phép chiếu song song và hình biểu diễn]] (Bảng 4.16).

Phép chiếu song song giữ nguyên các điểm trên mặt phẳng chiếu và bảo toàn trung điểm của đoạn thẳng không cùng phương chiếu.

**Lời giải:**

Vì $SA$ cùng phương chiếu nên ảnh của $S$ là $A$. Điểm $B$ nằm trên mặt phẳng chiếu nên ảnh của $B$ là $B$. Hai ảnh phân biệt, do đó ảnh của trung điểm $M$ của $SB$ là trung điểm của $AB$.

**Đáp án:** A.

---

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

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 09. Chứng minh hai mặt phẳng song song|Chương IV – Dạng 09. Chứng minh hai mặt phẳng song song]] (Bảng 4.14).
- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 11. Hình lăng trụ, hình hộp và hình chóp cụt|Chương IV – Dạng 11. Hình lăng trụ, hình hộp và hình chóp cụt]] (Bảng 4.15).
- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 08. Chứng minh đường thẳng song song với mặt phẳng|Chương IV – Dạng 08. Chứng minh đường thẳng song song với mặt phẳng]] (Bảng 4.11 và 4.12).

Nếu hai mặt phẳng song song thì mọi đường thẳng nằm trong mặt phẳng này đều song song với mặt phẳng kia.

**Lời giải:**

Hai mặt bên đối diện $(ABB' A')$ và $(DCC' D')$ song song. Vì $AB'\subset(ABB' A')$ nên $AB'\parallel(DCC' D')$. Phương án A chứa đường thẳng $AB'$, B có điểm chung $A$, D có điểm chung $B'$ nên không song song.

**Đáp án:** C.

---

**Câu 10.** Giá trị của giới hạn $\displaystyle\lim_{n\to+\infty}\frac{\sqrt{9n^2+2n}}{n}$ bằng

| **A.** $0$ | **B.** $9$ | **C.** $+\infty$ | **D.** $3$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_V_Gioi_han#Dạng 03. Giới hạn chứa căn thức|Chương V – Dạng 03. Giới hạn chứa căn thức]] (Bảng 5.8).
- [[Chuong_V_Gioi_han#Dạng 01. Giới hạn cơ bản và các phép toán|Chương V – Dạng 01. Giới hạn cơ bản và các phép toán]] (Bảng 5.2 và 5.3).

$$
\sqrt{n^2A_n}=n\sqrt{A_n}\quad(n>0),\qquad \lim_{n\to+\infty}\frac1n=0.
$$

**Lời giải:**

Vì $n>0$,

$$
\lim_{n\to+\infty}\frac{\sqrt{9n^2+2n}}{n}=\lim_{n\to+\infty}\sqrt{9+\frac2n}=\boxed{3}.
$$

**Đáp án:** D.

---

**Câu 11.** Giá trị của giới hạn $\displaystyle\lim_{x\to-1^-}\frac{|x+1|}{x+1}$ bằng

| **A.** $1$ | **B.** $-1$ | **C.** $0$ | **D.** $-\infty$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_V_Gioi_han#Dạng 08. Giới hạn một bên và hàm số từng đoạn|Chương V – Dạng 08. Giới hạn một bên và hàm số từng đoạn]] (Bảng 5.17 và 5.19).

$$
|u|=\begin{cases}u,&u\ge0,\\-u,&u<0.\end{cases}
$$

**Lời giải:**

Khi $x<-1$, $x+1<0$ nên $|x+1|=-(x+1)$. Vì thế,

$$
\lim_{x\to-1^-}\frac{|x+1|}{x+1}=\lim_{x\to-1^-}(-1)=\boxed{-1}.
$$

**Đáp án:** B.

---

**Câu 12.** Hàm số $y=\dfrac{1}{x^2-4}$ không xác định tại bao nhiêu giá trị thực của $x$?

| **A.** $2$ | **B.** $0$ | **C.** $1$ | **D.** $4$ |
| :--- | :--- | :--- | :--- |

**Mức độ:** Nhận biết.

**Công thức:**

- [[Chuong_V_Gioi_han#Dạng 12. Liên tục trên khoảng, đoạn và tồn tại nghiệm|Chương V – Dạng 12. Liên tục trên khoảng, đoạn và tồn tại nghiệm]] (Bảng 5.32).

Hàm phân thức hữu tỉ xác định và liên tục tại mọi điểm mà mẫu số khác $0$.

**Lời giải:**

Điều kiện xác định là $x^2-4\ne0\iff x\ne\pm2$. Vậy có đúng hai giá trị không thuộc tập xác định là $-2$ và $2$.

**Đáp án:** A.

---

## PHẦN II. TRẮC NGHIỆM ĐÚNG/SAI (2,0 điểm)

Thí sinh trả lời câu 1 và câu 2. Trong mỗi ý a), b), c), d), chọn Đúng hoặc Sai. Mỗi câu tối đa 1,0 điểm.

Quy ước chấm đề luyện tập: đúng 0, 1, 2, 3, 4 ý trong một câu lần lượt được 0; 0,10; 0,25; 0,50; 1,00 điểm.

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

**Mức độ:** a) Nhận biết; b) Thông hiểu; c) Thông hiểu; d) Thông hiểu.

**Công thức:**

- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 11. Hình lăng trụ, hình hộp và hình chóp cụt|Chương IV – Dạng 11. Hình lăng trụ, hình hộp và hình chóp cụt]] (Bảng 4.15).
- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 06. Vị trí tương đối và chứng minh hai đường thẳng song song|Chương IV – Dạng 06. Vị trí tương đối và chứng minh hai đường thẳng song song]] (Bảng 4.10).
- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 08. Chứng minh đường thẳng song song với mặt phẳng|Chương IV – Dạng 08. Chứng minh đường thẳng song song với mặt phẳng]] (Bảng 4.11 và 4.12).
- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 09. Chứng minh hai mặt phẳng song song|Chương IV – Dạng 09. Chứng minh hai mặt phẳng song song]] (Bảng 4.13 và 4.14).
- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 01. Các tính chất cơ bản và cách xác định mặt phẳng|Chương IV – Dạng 01. Các tính chất cơ bản và cách xác định mặt phẳng]] (Bảng 4.2).
- [[Chuong_IV_Hinh_hoc_khong_gian#Hình học phẳng bổ trợ|Chương IV – Hình học phẳng bổ trợ]] (Bảng 4.18 (đường trung bình và hình bình hành)).

- Trong hình hộp, các cạnh bên đôi một song song và bằng nhau; hai đáy song song.
- Nếu $A,B$ thuộc một mặt phẳng thì đường thẳng $AB$ nằm trong mặt phẳng đó.
- Nếu hai mặt phẳng song song thì đường thẳng nằm trong mặt phẳng này song song với mặt phẳng kia.

**Lời giải:**

- **a) Đúng.** Tứ giác $ACC' A'$ là hình bình hành vì $AA'\parallel CC'$ và $AA'=CC'$. Hai điểm $O,O'$ là trung điểm của $AC,A' C'$ nên $OO'\parallel AA'$.
- **b) Sai.** Trong hình bình hành $ACC' A'$, gọi $T$ là giao điểm của đường thẳng $OP$ với đường thẳng $A' C'$. Thật vậy, $OP$ không song song với $AC$ (vì $O\in AC$ nhưng $P\notin AC$), nên cũng không song song với $A' C'$. Hai đường thẳng đồng phẳng $OP$ và $A' C'$ do đó cắt nhau tại $T$. Vì $T\in(A' B' C' D')$, còn $O$ không nằm trong đáy trên, $OP$ cắt đáy trên, không song song với nó.
- **c) Đúng.** Mặt phẳng $(AA' C')$ chứa cả $A,A',C',C$ vì $ACC' A'$ là hình bình hành. Do đó $O\in AC\subset(AA' C')$ và $O'\in A' C'\subset(AA' C')$. Suy ra $OO'\subset(AA' C')$.
- **d) Sai.** Ta có $(D' O' C')=(A' B' C' D')$ và $OP\subset(BOP)$. Theo ý b), $OP$ cắt đáy trên, vì vậy $(BOP)$ không thể song song với đáy trên.

**Đáp án:** a) Đ; b) S; c) Đ; d) S.

---

**Câu 2.** Cho hai dãy số $(u_n)$ và $(v_n)$ xác định bởi

$$
u_n=\frac{3n-2}{n+4},\qquad v_n=\left(\frac12\right)^n,\qquad n\ge1.
$$

Xét tính đúng sai của các khẳng định sau:

- a) $\displaystyle\lim_{n\to+\infty}u_n=3$.
- b) $\displaystyle\lim_{n\to+\infty}(u_n+v_n)=3$.
- c) $\displaystyle\lim_{n\to+\infty}\frac1{u_n-3}=+\infty$.
- d) Tổng $v_1+v_2+\cdots+v_n+\cdots$ bằng $2$.

**Mức độ:** a) Nhận biết; b) Thông hiểu; c) Thông hiểu; d) Thông hiểu.

**Công thức:**

- [[Chuong_V_Gioi_han#Dạng 01. Giới hạn cơ bản và các phép toán|Chương V – Dạng 01. Giới hạn cơ bản và các phép toán]] (Bảng 5.2–5.4).
- [[Chuong_V_Gioi_han#Dạng 02. Giới hạn phân thức và lũy thừa|Chương V – Dạng 02. Giới hạn phân thức và lũy thừa]] (Bảng 5.5 và 5.6).
- [[Chuong_V_Gioi_han#Dạng 05. Cấp số nhân lùi vô hạn, tổng và truy hồi|Chương V – Dạng 05. Cấp số nhân lùi vô hạn, tổng và truy hồi]] (Bảng 5.12).

$$
\lim_{n\to+\infty}\frac1n=0,\qquad \lim_{n\to+\infty}q^n=0\quad(|q|<1).
$$

$$
\lim(u_n+v_n)=\lim u_n+\lim v_n,\qquad S_\infty=\frac{v_1}{1-q}\quad(|q|<1).
$$

**Lời giải:**

**a) Đúng.** Chia tử và mẫu cho $n$:

$$
\lim_{n\to+\infty}u_n=\lim_{n\to+\infty}\frac{3-2/n}{1+4/n}=3.
$$

**b) Đúng.** Vì $|1/2|<1$ nên $\lim v_n=0$. Suy ra $\lim(u_n+v_n)=3+0=3$.

**c) Sai.** Ta có

$$
u_n-3=\frac{3n-2-3(n+4)}{n+4}=\frac{-14}{n+4}.
$$

Do đó $\dfrac1{u_n-3}=-\dfrac{n+4}{14}\to-\infty$.

**d) Sai.** Dãy $(v_n)$ là cấp số nhân lùi vô hạn có $v_1=1/2$ và $q=1/2$. Tổng bằng

$$
S_\infty=\frac{1/2}{1-1/2}=1,
$$

không phải $2$.

**Đáp án:** a) Đ; b) Đ; c) S; d) S.

---

## PHẦN III. TRẮC NGHIỆM TRẢ LỜI NGẮN (2,0 điểm)

Thí sinh trả lời từ câu 1 đến câu 4. Mỗi câu đúng được 0,50 điểm.

**Câu 1.** Một bánh xe đạp có bán kính $0{,}35$ m lăn không trượt trên đường thẳng. Sau đúng $120$ vòng quay, xe đi được bao nhiêu mét? (Làm tròn đến hàng đơn vị.)

**Trả lời:** ....................

**Mức độ:** Vận dụng.

**Công thức:**

- [[Chuong_I_Luong_giac#Dạng 01. Góc lượng giác, đổi đơn vị và độ dài cung|Chương I – Dạng 01. Góc lượng giác, đổi đơn vị và độ dài cung]] (Bảng 1.2).

$$
s=2\pi RN,
$$

 trong đó $R$ là bán kính bánh xe, $N$ là số vòng quay.

**Lời giải:**

Mỗi vòng quay xe đi được một chu vi bánh xe. Do đó

$$
s=2\pi\cdot0{,}35\cdot120=84\pi\approx263{,}8938\ \mathrm{m}.
$$

 Làm tròn đến hàng đơn vị được $264$ m.

**Đáp án:** 264.

---

**Câu 2.** Một cơ sở sản xuất thu được $100$ kg sản phẩm trong tháng đầu tiên. Từ tháng thứ hai, sản lượng mỗi tháng tăng $20\%$ so với tháng ngay trước. Tính tổng sản lượng của bốn tháng đầu tiên (đơn vị kg).

**Trả lời:** ....................

**Mức độ:** Vận dụng.

**Công thức:**

- [[Chuong_II_Day_so#Dạng 06. Nhận biết và số hạng tổng quát|Chương II – Dạng 06. Nhận biết và số hạng tổng quát]] (Bảng 2.13).
- [[Chuong_II_Day_so#Dạng 08. Tổng cấp số nhân|Chương II – Dạng 08. Tổng cấp số nhân]] (Bảng 2.19).
- [[Chuong_II_Day_so#Dạng 09. Bài toán thực tế|Chương II – Dạng 09. Bài toán thực tế]] (Bảng 2.20 và 2.21).

$$
u_n=u_1q^{n-1},\qquad S_n=u_1\frac{q^n-1}{q-1}\quad(q\ne1).
$$

**Lời giải:**

Gọi $u_n$ là sản lượng tháng thứ $n$. Vì mỗi tháng sản lượng tăng $20\%$ so với tháng trước nên $u_{n+1}=1{,}2u_n$, tức $(u_n)$ là cấp số nhân có $u_1=100$ và $q=1{,}2$.

Tổng sản lượng bốn tháng đầu là

$$
S_4=100\frac{1{,}2^4-1}{1{,}2-1}=100+120+144+172{,}8=\boxed{536{,}8}\ \mathrm{kg}.
$$

**Đáp án:** 536,8.

---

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

**Mức độ:** Vận dụng.

**Công thức:**

- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 06. Vị trí tương đối và chứng minh hai đường thẳng song song|Chương IV – Dạng 06. Vị trí tương đối và chứng minh hai đường thẳng song song]] (Bảng 4.10).
- [[Chuong_IV_Hinh_hoc_khong_gian#Hình học phẳng bổ trợ|Chương IV – Hình học phẳng bổ trợ]] (Bảng 4.18).

Nếu $M$ là trung điểm của $AB$ và $G$ là trọng tâm tam giác $SAB$ thì $SG=\dfrac23 SM$. Theo định lý Thalès, nếu hai điểm trên hai cạnh của tam giác chia các cạnh theo cùng tỉ số thì đoạn nối chúng song song với cạnh còn lại và có độ dài theo tỉ số tương ứng.

**Lời giải:**

Gọi $E,F$ lần lượt là trung điểm của $AB,DC$. Vì $ABCD$ là hình bình hành nên $AE\parallel DF$ và $AE=DF$. Tứ giác $AEFD$ là hình bình hành, do đó $EF=AD=12\,\mathrm{cm}$.

Vì $G,H$ là các trọng tâm, ta có $G\in SE$, $H\in SF$ và

$$
\frac{SG}{SE}=\frac{SH}{SF}=\frac23.
$$

Áp dụng định lý Thalès đảo và hệ quả trong tam giác $SEF$:

$$
GH\parallel EF,\qquad GH=\frac23 EF=\frac23\cdot12=\boxed{8}\,\mathrm{cm}.
$$

**Đáp án:** 8.

---

**Câu 4.** Tính giới hạn

$$
L=\lim_{n\to+\infty}\left(\frac1{1\cdot3}+\frac1{2\cdot4}+\cdots+\frac1{n(n+2)}\right).
$$

Viết kết quả dưới dạng số thập phân.

**Trả lời:** ....................

**Mức độ:** Vận dụng.

**Công thức:**

- [[Chuong_V_Gioi_han#Dạng 05. Cấp số nhân lùi vô hạn, tổng và truy hồi|Chương V – Dạng 05. Cấp số nhân lùi vô hạn, tổng và truy hồi]] (Bảng 5.12).
- [[Chuong_V_Gioi_han#Dạng 01. Giới hạn cơ bản và các phép toán|Chương V – Dạng 01. Giới hạn cơ bản và các phép toán]] (Bảng 5.2 và 5.3).
- [[Chuong_II_Day_so#Dạng 01. Xác định số hạng và số hạng tổng quát|Chương II – Dạng 01. Xác định số hạng và số hạng tổng quát]] (Bảng 2.3).

$$
\frac1{k(k+2)}=\frac12\left(\frac1k-\frac1{k+2}\right),\qquad \lim_{n\to+\infty}\frac1{n+a}=0.
$$

**Lời giải:**

Gọi $T_n$ là tổng trong dấu ngoặc. Phân tích thành hiệu các phân thức:

$$
\begin{aligned}
T_n&=\frac12\sum_{k=1}^n\left(\frac1k-\frac1{k+2}\right)\\
&=\frac12\left(1+\frac12-\frac1{n+1}-\frac1{n+2}\right).
\end{aligned}
$$

Các số hạng ở giữa triệt tiêu từng cặp. Khi $n\to+\infty$, hai phân thức cuối tiến về $0$, do đó

$$
L=\frac12\left(1+\frac12\right)=\boxed{\frac34}=0{,}75.
$$

**Đáp án:** 0,75.

---

## PHẦN IV. TỰ LUẬN (3,0 điểm)

Trình bày lập luận và các bước giải. Mỗi câu 0,75 điểm.

**Câu 1.** Giải phương trình

$$
\sin 3x=\cos x.
$$

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_I_Luong_giac#Dạng 03. Góc có liên quan đặc biệt|Chương I – Dạng 03. Góc có liên quan đặc biệt]] (Bảng 1.8).
- [[Chuong_I_Luong_giac#Dạng 11. Bốn phương trình lượng giác cơ bản|Chương I – Dạng 11. Bốn phương trình lượng giác cơ bản]] (Bảng 1.31).

$$
\cos x=\sin\left(\frac\pi2-x\right),\qquad \sin u=\sin v\iff\begin{cases}u=v+2k\pi\ \text{hoặc}\\u=\pi-v+2k\pi,\end{cases}\quad k\in\mathbb Z.
$$

**Lời giải:**

Đổi vế phải về hàm sin:

$$
\sin 3x=\sin\left(\frac\pi2-x\right).
$$

Công thức nghiệm phương trình sin hai vế cho

$$
\left[\begin{aligned}
3x&=\frac\pi2-x+2k\pi,\\
3x&=\pi-\left(\frac\pi2-x\right)+2k\pi.
\end{aligned}\right.
$$

Giải từng họ:

$$
\left[\begin{aligned}
4x&=\frac\pi2+2k\pi,\\
2x&=\frac\pi2+2k\pi.
\end{aligned}\right.
\quad\Longleftrightarrow\quad
\left[\begin{aligned}
x&=\frac\pi8+\frac{k\pi}{2},\\
x&=\frac\pi4+k\pi.
\end{aligned}\right.
$$

Vậy tập nghiệm gồm hai họ trên, với $k\in\mathbb Z$.

**Hướng dẫn chấm (0,75 điểm):** Đưa về phương trình hai vế cùng loại (0,25); tìm đúng mỗi họ nghiệm (0,25 mỗi họ).

**Đáp án:** $x=\dfrac\pi8+\dfrac{k\pi}{2}$ hoặc $x=\dfrac\pi4+k\pi$, $k\in\mathbb Z$.

---

**Câu 2.** Cho cấp số cộng $(u_n)$ có $S_8=100$ và $u_8=23$. Tìm số hạng đầu $u_1$, công sai $d$ và tính $S_{12}$.

**Mức độ:** Thông hiểu.

**Công thức:**

- [[Chuong_II_Day_so#Dạng 03. Nhận biết và số hạng tổng quát|Chương II – Dạng 03. Nhận biết và số hạng tổng quát]] (Bảng 2.8).
- [[Chuong_II_Day_so#Dạng 05. Tổng cấp số cộng và ứng dụng|Chương II – Dạng 05. Tổng cấp số cộng và ứng dụng]] (Bảng 2.11).

$$
u_n=u_1+(n-1)d,\qquad S_n=\frac{n(u_1+u_n)}2=\frac n2[2u_1+(n-1)d].
$$

**Lời giải:**

Từ công thức tổng của tám số hạng đầu:

$$
100=S_8=\frac82(u_1+23)=4(u_1+23).
$$

Suy ra $u_1=25-23=2$. Mặt khác, $u_8=u_1+7d=23$, nên

$$
7d=23-2=21\Rightarrow d=3.
$$

Vậy tổng mười hai số hạng đầu là

$$
S_{12}=\frac{12}{2}[2\cdot2+11\cdot3]=6\cdot37=\boxed{222}.
$$

**Hướng dẫn chấm (0,75 điểm):** Tìm đúng $u_1$ (0,25); tìm đúng $d$ (0,25); tính đúng $S_{12}$ (0,25).

**Đáp án:** $u_1=2$, $d=3$, $S_{12}=222$.

---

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

**Mức độ:** a) Thông hiểu; b) Vận dụng.

**Công thức:**

- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 02. Tìm giao tuyến của hai mặt phẳng|Chương IV – Dạng 02. Tìm giao tuyến của hai mặt phẳng]] (Bảng 4.5).
- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 07. Định lý ba giao tuyến và giao tuyến song song|Chương IV – Dạng 07. Định lý ba giao tuyến và giao tuyến song song]] (Định lý về giao tuyến song song).
- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 05. Xác định thiết diện|Chương IV – Dạng 05. Xác định thiết diện]] (Bảng 4.8).
- [[Chuong_IV_Hinh_hoc_khong_gian#Dạng 06. Vị trí tương đối và chứng minh hai đường thẳng song song|Chương IV – Dạng 06. Vị trí tương đối và chứng minh hai đường thẳng song song]] (Bảng 4.10).
- [[Chuong_IV_Hinh_hoc_khong_gian#Hình học phẳng bổ trợ|Chương IV – Hình học phẳng bổ trợ]] (Bảng 4.18).

- Hai mặt phẳng phân biệt có một điểm chung và lần lượt chứa hai đường thẳng song song thì giao tuyến đi qua điểm chung và song song với hai đường thẳng đó.
- Đường trung bình của tam giác song song với cạnh còn lại và bằng nửa cạnh đó.
- Tứ giác có hai cặp cạnh đối song song là hình bình hành.

**Lời giải:**

**a)** Trong tam giác $ABD$, $M,P$ là trung điểm của $AB,BD$ nên $MP\parallel AD$. Ta có $MP\subset(MNP)$, $AD\subset(ACD)$ và $N$ là điểm chung của hai mặt phẳng.

Hai mặt phẳng phân biệt vì $M\in(MNP)$ nhưng $M\notin(ACD)$. Theo định lý về giao tuyến song song, giao tuyến là đường thẳng $d$ đi qua $N$ và song song với $AD$ (cũng song song với $MP$).

**b)** Trong tam giác $ACD$, $N$ là trung điểm của $AC$. Đường thẳng $d$ qua $N$ và song song với $AD$ cắt $CD$ tại trung điểm $Q$ của $CD$.

Vì vậy $NQ\parallel AD\parallel MP$. Đồng thời trong hai tam giác $ABC$ và $BCD$:

$$
MN\parallel BC,\qquad PQ\parallel BC.
$$

Suy ra $MN\parallel PQ$. Mặt phẳng $(MNP)$ cắt bốn cạnh $AB,AC,CD,DB$ lần lượt tại $M,N,Q,P$; bốn đoạn $MN,NQ,QP,PM$ nằm trên bốn mặt tương ứng, tạo thành thiết diện $MNQP$. Tứ giác này có hai cặp cạnh đối song song nên là hình bình hành.

**Hướng dẫn chấm (0,75 điểm):** Xác định giao tuyến qua $N$ song song $AD$ (0,25); xác định $Q$ là trung điểm $CD$ (0,25); chứng minh hai cặp cạnh đối song song và kết luận (0,25).

**Đáp án:** $(MNP)\cap(ACD)=NQ$ với $NQ\parallel AD$; $MNQP$ là hình bình hành.

---

**Câu 4.**

- a) Tính $\displaystyle\lim_{x\to+\infty}(\sqrt{x^2+6x}-x)$.
- b) Tìm tất cả giá trị thực của tham số $m$ để hàm số sau liên tục tại $x=0$:

$$
f(x)=\begin{cases}
x+m^2-3m+4, & x\le0,\\[4pt]
\dfrac{\sqrt{1+4x}-1}{x}, & x>0.
\end{cases}
$$

**Mức độ:** a) Thông hiểu; b) Vận dụng.

**Công thức:**

- [[Chuong_V_Gioi_han#Dạng 10. Giới hạn tại vô cực và các dạng tổng hợp|Chương V – Dạng 10. Giới hạn tại vô cực và các dạng tổng hợp]] (Bảng 5.24–5.26).
- [[Chuong_V_Gioi_han#Dạng 03. Giới hạn chứa căn thức|Chương V – Dạng 03. Giới hạn chứa căn thức]] (Bảng 5.9).
- [[Chuong_V_Gioi_han#Dạng 07. Khử dạng vô định 0/0|Chương V – Dạng 07. Khử dạng vô định 0/0]] (Bảng 5.15).
- [[Chuong_V_Gioi_han#Dạng 08. Giới hạn một bên và hàm số từng đoạn|Chương V – Dạng 08. Giới hạn một bên và hàm số từng đoạn]] (Bảng 5.18).
- [[Chuong_V_Gioi_han#Dạng 11. Liên tục tại một điểm và tìm tham số|Chương V – Dạng 11. Liên tục tại một điểm và tìm tham số]] (Bảng 5.30).

$$
\sqrt A-\sqrt B=\frac{A-B}{\sqrt A+\sqrt B},\qquad \sqrt{x^2}=|x|.
$$

$$
f\text{ liên tục tại }0\iff \lim_{x\to0^-}f(x)=\lim_{x\to0^+}f(x)=f(0).
$$

**Lời giải:**

**a)** Khi $x\to+\infty$, ta xét $x>0$. Nhân liên hợp và chia tử, mẫu cho $x$:

$$
\begin{aligned}
\lim_{x\to+\infty}(\sqrt{x^2+6x}-x)
&=\lim_{x\to+\infty}\frac{6x}{\sqrt{x^2+6x}+x}\\
&=\lim_{x\to+\infty}\frac6{\sqrt{1+6/x}+1}=\boxed{3}.
\end{aligned}
$$

**b)** Nhánh trái là đa thức nên

$$
\lim_{x\to0^-}f(x)=m^2-3m+4=f(0).
$$

Với $x>0$, nhân liên hợp:

$$
\frac{\sqrt{1+4x}-1}{x}=\frac{4}{\sqrt{1+4x}+1}.
$$

Do đó $\lim_{x\to0^+}f(x)=\dfrac4{1+1}=2$. Điều kiện liên tục tại $0$ là

$$
m^2-3m+4=2\iff m^2-3m+2=0\iff(m-1)(m-2)=0.
$$

Vậy có hai giá trị thỏa mãn: $\boxed{m=1\ \text{hoặc}\ m=2}$.

**Hướng dẫn chấm (0,75 điểm):** Ý a (0,25); ý b tính đúng hai giới hạn và giá trị tại $0$ (0,25), lập điều kiện và tìm đúng hai giá trị của $m$ (0,25).

**Đáp án:** a) $3$; b) $m\in\{1;2\}$.

---

**HẾT**
