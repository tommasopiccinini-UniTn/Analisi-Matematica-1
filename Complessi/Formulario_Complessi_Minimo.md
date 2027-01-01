# Numeri complessi · Solo formule

**Modulo**

| | |
| :--- | :--- |
| $\lvert z\rvert=\sqrt{x^2+y^2}\ge0$ | $\lvert z\rvert=0\iff z=0$ |
| $\bigl\lvert\lvert z\rvert\bigr\rvert=\lvert z\rvert$ | $\bigl\lvert\lvert z\rvert^n\bigr\rvert=\lvert z\rvert^n$ |
| $\lvert\overline{z}\rvert=\lvert z\rvert$ | $\lvert z^n\rvert=\lvert z\rvert^n$ |
| $\lvert zw\rvert=\lvert z\rvert\lvert w\rvert$ | $\left\lvert\frac{z}{w}\right\rvert=\frac{\lvert z\rvert}{\lvert w\rvert}$ |
| $\lvert z+w\rvert\neq\lvert z\rvert+\lvert w\rvert$ in generale | $\sqrt{(x-a)^2}=\lvert x-a\rvert$ |

**Coniugato**

| | |
| :--- | :--- |
| $z\thinspace\overline{z}=\lvert z\rvert^2$ | $z^n\thinspace\overline{z}^{\thinspace n}=\lvert z\rvert^{2n}$ |
| $\overline{z+w}=\overline{z}+\overline{w}$ | $\overline{zw}=\overline{z}\thinspace\overline{w}$ |
| $\overline{z^n}=\overline{z}^{\thinspace n}$ | $\overline{\left(\frac{z}{w}\right)}=\frac{\overline{z}}{\overline{w}}$ |

**Divisioni** (denominatore $\neq0$)

| | |
| :--- | :--- |
| $\frac1z=\frac{\overline{z}}{\lvert z\rvert^2}$ | $\frac1{\overline{z}}=\frac{z}{\lvert z\rvert^2}$ |
| $\frac{z}{\overline{z}}=\frac{z^2}{\lvert z\rvert^2}$ | $\frac{\overline{z}}{z}=\frac{\overline{z}^{\thinspace2}}{\lvert z\rvert^2}$ |
| $\frac{z}{w}=\frac{z\thinspace\overline{w}}{\lvert w\rvert^2}$ | $\frac{1}{a+ib}=\frac{a-ib}{a^2+b^2}$ |
| $\frac{\lvert z\rvert^2}{z}=\overline{z}$ | $\frac{\lvert z\rvert^2}{\overline{z}}=z$ |

**Prodotto e divisione in un'equazione** ($z\neq0$, il caso $z=0$ a parte)

| Ho | Faccio | Ottengo |
| :--- | :---: | :--- |
| $z^n=\overline{z}$ | $\cdot\thinspace z$ | $z^{n+1}=\lvert z\rvert^2$ |
| $z^n=\overline{z}^{\thinspace m}$ | $\cdot\thinspace z^m$ | $z^{n+m}=\lvert z\rvert^{2m}$ |
| $\frac{w}{z}=\overline{z}$ | $\cdot\thinspace z$ | $w=\lvert z\rvert^2$ |
| $z^n\thinspace\overline{z}=w$ | $z\thinspace\overline{z}=\lvert z\rvert^2$ | $z^{n-1}\lvert z\rvert^2=w$ |
| $\lvert z\rvert\thinspace z^n=w$ | $:\lvert z\rvert$ | $z^n=\frac{w}{\lvert z\rvert}$ |
| $\overline{z}=w$ | coniugo | $z=\overline{w}$ |

**Prima $\lvert z\rvert$, poi sostituisco** ($w\neq0$)

| Equazione | Modulo dei due membri | Trovo $\lvert z\rvert$ | Sostituisco |
| :--- | :--- | :--- | :--- |
| $z^n=\overline{z}^{\thinspace m}$, $n\gt m$ | $\lvert z\rvert^n=\lvert z\rvert^m$ | $\lvert z\rvert^m(\lvert z\rvert^{n-m}-1)=0$ | $\lvert z\rvert=0\Rightarrow z=0$<br>$\lvert z\rvert=1\Rightarrow z^{n+m}=1$ |
| $z^n\thinspace\overline{z}=w$ | $\lvert z\rvert^{n+1}=\lvert w\rvert$ | $\lvert z\rvert=\lvert w\rvert^{\frac{1}{n+1}}$ | $z^{n-1}=\frac{w}{\lvert z\rvert^2}$ |
| $\lvert z\rvert\thinspace z^n=w$ | $\lvert z\rvert^{n+1}=\lvert w\rvert$ | $\lvert z\rvert=\lvert w\rvert^{\frac{1}{n+1}}$ | $z^n=\frac{w}{\lvert z\rvert}$ |

**Radici**

$$z^n=\rho e^{i\varphi}\quad\Rightarrow\quad z_k=\sqrt[n]{\rho}\thinspace e^{i\frac{\varphi+2k\pi}{n}},\qquad k=0,\dots,n-1$$
