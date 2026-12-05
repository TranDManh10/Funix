```tikz
\usepackage{tikz}
\begin{document}

\pgfdeclarelayer{paper}
\pgfsetlayers{paper,main}

\begin{tikzpicture}[
    x=1cm,y=-1cm,
    line cap=round,
    line join=round,
    >=stealth,
    font=\large,
    text=black,
    line width=.85pt
]

\definecolor{guidegray}{gray}{.55}

\tikzset{
    guide/.style={guidegray,dashed,line width=.45pt},
    dim/.style={<->,thin},
    edge/.style={black,line width=1.05pt}
}

% ========================================
% REFERENCE LEVELS
% ========================================

\foreach \yy in {0,1,3,4,5.95,6.7}{
    \draw[guide] (-2.5,\yy)--(11.8,\yy);
}

% ========================================
% GEOMETRY AND SOIL
% ========================================

\fill[black!9]
    (0,0)--(2.5,0)--(2.5,7)
    --(-2,7)--(-2,3)--(0,3)--cycle;

\draw[edge]
    (-2,3)--(0,3)
    (0,0)--(2.5,0);

% Ground surface hatching
\foreach \xx in {.15,.4,...,2.4}{
    \draw[thin]
        (\xx,0)--({\xx-.13},.17);
}

\foreach \xx in {-1.85,-1.6,...,-.1}{
    \draw[thin]
        (\xx,3)--({\xx-.13},3.17);
}

% Sheet pile
\draw[black,line width=2.5pt]
    (0,0)--(0,6.7);

% Groundwater level
\draw[black,dash pattern=on 5pt off 2pt on 1pt off 2pt]
    (-2,1)--(2.5,1);

\draw
    (2.1,1)--(1.95,.8)--(2.25,.8)--cycle;

\node[above] at (-1,1) {MNN};
\node[above] at (-1,3) {DDM};

% Soil properties
\node at (1.25,.48) {$\gamma,\varphi'$};
\node at (1.25,1.9) {$\gamma_{sat},\varphi'$};
\node at (1.25,2.4) {$c=0$};

% ========================================
% GEOMETRIC DIMENSIONS
% ========================================

\draw[dim] (-2.45,0)--(-2.45,3)
    node[midway,left] {$H$};

\draw[dim] (-2.45,3)--(-2.45,6.7)
    node[midway,left] {$D$};

\foreach \ya/\yb/\lab in {
    0/1/L_1,
    1/3/L_2,
    3/4/L_3,
    4/6.7/L_4
}{
    \draw[dim] (2.8,\ya)--(2.8,\yb)
        node[midway,right] {$\lab$};
}

\node[above] at (0,-.45) {$\mathbf{(a)}$};
\node[above left] at (0,0) {$A$};
\node[below left] at (0,6.7) {$B$};

% ========================================
% NET PRESSURE DIAGRAM
% ========================================

\begin{scope}[shift={(7,0)}]

% Positive pressure: diagonal hatching
\begin{scope}
    \clip
        (0,0)--(.5,1)--(1,3)--(0,4)--cycle;

    \foreach \j in {-5,-4.8,...,2}{
        \draw[black!80,thin]
            (\j,0)--({\j+5},5);
    }
\end{scope}

% Negative pressure: horizontal hatching
\begin{scope}
    \clip
        (0,4)--(-1.95,5.95)
        --(0,6.257895)--cycle;

    \foreach \j in {4,4.16,...,6.3}{
        \draw[black!80,thin]
            (-3,\j)--(0,\j);
    }
\end{scope}

% Positive pressure near pile toe
\begin{scope}
    \clip
        (0,6.257895)--(2.8,6.7)
        --(0,6.7)--cycle;

    \foreach \j in {-1,-.8,...,3}{
        \draw[black!80,thin]
            (\j,6)--({\j+1},7);
    }
\end{scope}

% Pressure diagram outline
\draw[edge]
    (0,0)--(.5,1)--(1,3)--(0,4)
    --(-1.95,5.95)--(2.8,6.7)
    --(0,6.7)--cycle;

% Extrapolated passive pressure
\draw[dashed,black,line width=.75pt]
    (-1.95,5.95)--(-2.7,6.7)--(0,6.7);

% Vertical axis
\draw[black,line width=1.2pt]
    (0,0)--(0,6.7);

% ========================================
% PRESSURE LABELS
% ========================================

\node[above] at (0,-.45)
    {$\mathbf{(b)}\quad p'_{net}$};

\node[right,fill=white,inner sep=1pt]
    at (.5,1) {$\sigma'_1$};

\node[right,fill=white,inner sep=1pt]
    at (1,3) {$\sigma'_2$};

\node[right,fill=white,inner sep=1pt]
    at (0,4) {$E$};

\node[left] at (-1.95,5.95) {$F$};

\node[below] at (-2.7,6.7)
    {$-\sigma'_3$};

\node[below] at (2.8,6.7)
    {$+\sigma'_4$};

\node[below] at (0,6.7) {$B$};

% Resultant force
\draw[->,line width=1.5pt]
    (2.25,2.2222)--(0,2.2222)
    node[pos=.18,above] {$P$};

% Moment arm
\draw[dim]
    (3,2.2222)--(3,4)
    node[midway,right] {$\bar z$};

% Correction region
\draw[dim]
    (3.35,5.95)--(3.35,6.7)
    node[midway,right] {$L_5$};

% Pressure signs
\node[fill=white,inner sep=1pt]
    at (.3,3.1) {$+$};

\node[fill=white,inner sep=1pt]
    at (-.7,5.6) {$-$};

\end{scope}

% ========================================
% LEGEND
% ========================================

% Net pressure
\draw[edge] (-1.7,7.65)--(-1.15,7.65);

\node[right,font=\normalsize]
    at (-1.1,7.65) {$p'_{net}$};

% Extrapolated pressure
\draw[dashed] (1,7.65)--(1.55,7.65);

\node[right,font=\normalsize]
    at (1.6,7.65) {$p'_{ext}$};

% Positive pressure
\draw[thin]
    (4.5,7.45) rectangle (5.05,7.85);

\begin{scope}
    \clip
        (4.5,7.45) rectangle (5.05,7.85);

    \foreach \j in {4,4.16,...,5.1}{
        \draw[thin]
            (\j,7.4)--({\j+.5},7.9);
    }
\end{scope}

\node[right,font=\normalsize]
    at (5.08,7.65) {$p'>0$};

% Negative pressure
\draw[thin]
    (7.1,7.45) rectangle (7.65,7.85);

\foreach \j in {7.55,7.65,7.75}{
    \draw[thin] (7.1,\j)--(7.65,\j);
}

\node[right,font=\normalsize]
    at (7.68,7.65) {$p'<0$};

% ========================================
% WHITE BACKGROUND
% ========================================

\begin{pgfonlayer}{paper}
    \fill[white]
        (current bounding box.south west)
        rectangle
        (current bounding box.north east);
\end{pgfonlayer}

\end{tikzpicture}
\end{document}
```

**Hình 1.** Sơ đồ hình học và biểu đồ áp lực ròng của tường cừ không neo cắm vào đất rời.