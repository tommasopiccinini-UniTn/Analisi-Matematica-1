# Analisi 1 · Formulario

*Preliminari · Trigonometria*

Formulario in Markdown basato su **Formulario_Analisi_1.pdf**, con integrazioni dalle lezioni e dagli altri formulari.

## 1 · Logica

| | |
| :--- | :--- |
| **Contronominale:** $(P\Rightarrow Q)\Leftrightarrow(\neg Q\Rightarrow\neg P)$ | **Negazione implicazione:** $\neg(P\Rightarrow Q)\Leftrightarrow P\land\neg Q$ |
| **De Morgan:** $\neg(P\land Q)\Leftrightarrow\neg P\lor\neg Q$ | **De Morgan:** $\neg(P\lor Q)\Leftrightarrow\neg P\land\neg Q$ |
| **Quantificatori:** $\neg(\forall x\thinspace P(x))\Leftrightarrow\exists x\thinspace \neg P(x)$ | $\neg(\exists x\thinspace P(x))\Leftrightarrow\forall x\thinspace \neg P(x)$ |
## 2 · Estremi e proprietà di R

| | |
| :--- | :--- |
| **Estremo superiore:** $\sup A=\min\{M\in\mathbb R:M\text{ maggiorante di }A\}$ | **Estremo inferiore:** $\inf A=\max\{m\in\mathbb R:m\text{ minorante di }A\}$ |
| **Archimede:** $\forall x\in\mathbb R\ \exists n\in\mathbb N:n>x$ | **Conseguenza:** $\forall\varepsilon>0\ \exists n\in\mathbb N:1/n<\varepsilon$ |
| **Densità di $\mathbb Q$ in $\mathbb R$:** $a,b\in\mathbb R,\ a<b\Rightarrow\exists q\in\mathbb Q:a<q<b$ | |

Per $A\subseteq\mathbb R$ non vuoto:

| Estremo | Caratterizzazione |
| :--- | :--- |
| **Minimo** | $m=\min A$ se e solo se $m\in A$ e $\forall x\in A:\ m\le x$. |
| **Massimo** | $M=\max A$ se e solo se $M\in A$ e $\forall x\in A:\ x\le M$. |
| **Superiore con $\varepsilon$** | $s=\sup A$ se e solo se $\forall x\in A:\ x\le s$ e $\forall\varepsilon>0\ \exists x\in A:\ s-\varepsilon<x$. |
| **Inferiore con $\varepsilon$** | $i=\inf A$ se e solo se $\forall x\in A:\ i\le x$ e $\forall\varepsilon>0\ \exists x\in A:\ x<i+\varepsilon$. |

Le caratterizzazioni con $\varepsilon$ valgono per estremi finiti. Se $\sup A\in A$, allora $\max A=\sup A$; se $\inf A\in A$, allora $\min A=\inf A$.

| Punto | Definizione | Negazione |
| :--- | :--- | :--- |
| **$x_0$ di accumulazione per $A$** | $\forall r>0\ \exists x\in A\setminus\{x_0\}:\ \lvert x-x_0\rvert<r$ (ogni intorno di $x_0$ contiene punti di $A$ diversi da $x_0$) | $\exists r>0:\ \forall x\in A\setminus\{x_0\}\ \lvert x-x_0\rvert\ge r$ |
| **$x_0\in A$ isolato** | $\exists r>0:\ A\cap(x_0-r,x_0+r)=\{x_0\}$ | è di accumulazione |

$x_0$ di accumulazione non deve per forza stare in $A$: per esempio $0$ è di accumulazione per $\{\frac1n\}$.

## 3 · Valore assoluto

**Attenzione:** $\sqrt{x^2}=\lvert x\rvert$.

## 3A · Algebra

**Prodotti notevoli e scomposizioni**

| Prodotto o metodo | Formula |
| :--- | :--- |
| Differenza di quadrati | $a^2-b^2=(a-b)(a+b)$. |
| Quadrato di un binomio | $(a\pm b)^2=a^2\pm2ab+b^2$. |
| Cubo di un binomio | $(a\pm b)^3=a^3\pm3a^2b+3ab^2\pm b^3$. |
| Somma e differenza di cubi | $a^3\pm b^3=(a\pm b)(a^2\mp ab+b^2)$. |
| Quadrato di un trinomio | $(a+b+c)^2=a^2+b^2+c^2+2ab+2ac+2bc$. |
| Differenza di potenze | $a^n-b^n=(a-b)\sum_{k=0}^{n-1}a^{n-1-k}b^k$, $n\ge1$ intero. Per $n$ dispari si ottiene la somma $a^n+b^n$ sostituendo $b$ con $-b$. |
| Raccoglimento totale / parziale | $ab+ac=a(b+c)$; $ax+ay+bx+by=(a+b)(x+y)$. |
| Trinomio di secondo grado | $x^2+(a+b)x+ab=(x+a)(x+b)$. In generale, se $P(r)=0$, allora $P(x)=(x-r)Q(x)$ per un polinomio $Q$. |

**Binomio di Newton** ($n\ge0$ intero)

| | |
| :--- | :--- |
| **Coefficiente binomiale:** $\displaystyle\binom nk=\frac{n!}{k!(n-k)!}$, $0\le k\le n$ | **Sviluppo:** $\displaystyle(a+b)^n=\sum_{k=0}^{n}\binom nk a^{n-k}b^k$ |
| **Simmetria:** $\binom nk=\binom n{n-k}$ | **Regola di Pascal:** $\binom nk=\binom{n-1}{k-1}+\binom{n-1}{k}$, $1\le k<n$ |

## 4 · Funzioni

| | |
| :--- | :--- |
| **Iniettiva:** $\forall x_1,x_2\in A,\ x_1\neq x_2\Rightarrow f(x_1)\neq f(x_2)$ | **Suriettiva:** $\forall y\in B\ \exists x\in A:f(x)=y$ |
| **Composizione:** $(g\circ f)(x)=g(f(x))$ | **Dominio:** $\mathrm{Dom}(g\circ f)=\{x\in\mathrm{Dom}\thinspace f:f(x)\in\mathrm{Dom}\thinspace g\}$ |
| **Invertibile:** $f$ invertibile $\Leftrightarrow f$ biiettiva | **Inversa:** $f^{-1}(f(x))=x;\ f(f^{-1}(y))=y$ |
| **Grafico dell'inversa:** riflesso rispetto a $y=x$ | **Limitata:** $\exists M>0:\lvert f(x)\rvert\le M$ per ogni $x\in\mathrm{Dom}\thinspace f$ |
| **Pari / dispari:** $f(-x)=f(x)$ / $f(-x)=-f(x)$ · simmetrica rispetto all'asse $y$ / all'origine | **Crescente / decrescente:** $x_1<x_2\Rightarrow f(x_1)\le f(x_2)$ / $f(x_1)\ge f(x_2)$ |
| **Stretta monotonia:** disuguaglianze strette $\Rightarrow$ iniettività | **Continuità a tratti:** $\lim_{x\to a^-}f(x)=\lim_{x\to a^+}f(x)=f(a)$ |
| **Teorema degli zeri:** $f\in C([a,b]),\ f(a)f(b)<0\Rightarrow\exists c\in(a,b):f(c)=0$ | |
## 5 · Funzioni elementari

| | | |
| :--- | :--- | :--- |
| **Retta:** $y-y_0=m(x-x_0)$ | **Esponenziale:** $a^x$, $a>0,\ a\neq1$ | **Logaritmo:** $\log_a x$, inversa di $a^x$ |
| **Esponenziale:** dominio $\mathbb R$, immagine $(0,+\infty)$, $a^0=1$ | $a>1$: crescente; $0<a<1$: decrescente | **Logaritmo:** dominio $(0,+\infty)$, immagine $\mathbb R$, $\log_a1=0$, $\log_a a=1$ |
| $\log_a(xy)=\log_a x+\log_a y$ | $\log_a(x/y)=\log_a x-\log_a y$ | $\log_a(x^r)=r\log_a x$ |
| **Cambio di base:** $\log_a x=\frac{\log_b x}{\log_b a}=\frac{\ln x}{\ln a}$ | | |
| **Iperboliche:** $\sinh x=\frac{e^x-e^{-x}}2$ | $\cosh x=\frac{e^x+e^{-x}}2$ | $\cosh^2x-\sinh^2x=1$ |

## 5B · Limiti

Tutta la parte sui limiti (Taylor, equivalenze, successioni, continuità e asintoti) è nel [formulario dei limiti](Limiti-di-funzioni/Formulario_Limiti.md).

## 6 · Trigonometria

**Conversioni tra gradi e radianti**

| Conversione | Formula |
| :--- | :--- |
| Radianti → gradi | $\theta_{\mathrm{gradi}}=\theta_{\mathrm{rad}}\cdot\frac{180}{\pi}$ |
| Gradi → radianti | $\theta_{\mathrm{rad}}=\theta_{\mathrm{gradi}}\cdot\frac{\pi}{180}$ |

**Proprietà e domini**

| Seno e coseno | Tangente | Cotangente |
| :--- | :--- | :--- |
| $\sin:\mathbb R\to[-1,1]$ dispari; $\cos:\mathbb R\to[-1,1]$ pari | $\tan x=\frac{\sin x}{\cos x}$ | $\cot x=\frac{\cos x}{\sin x}$ |
| Periodo $2\pi$ | Dom: $\mathbb R\setminus\{\pi/2+k\pi:k\in\mathbb Z\}$; periodo $\pi$ | Dom: $\mathbb R\setminus\{k\pi:k\in\mathbb Z\}$; periodo $\pi$ |

**Identità e formule**

| | | |
| :--- | :--- | :--- |
| $\sin^2x+\cos^2x=1$ | $1+\tan^2x=\frac1{\cos^2x}$ | $1+\cot^2x=\frac1{\sin^2x}$ |
| $1-\cos x=\frac{\sin^2x}{1+\cos x}=2\sin^2\left(\frac x2\right)$ | $\sin(x\pm y)=\sin x\cos y\pm\cos x\sin y$ | $\cos(x\pm y)=\cos x\cos y\mp\sin x\sin y$ |
| $\tan(x\pm y)=\frac{\tan x\pm\tan y}{1\mp\tan x\tan y}$ | $\sin2x=2\sin x\cos x$ | $\cos2x=\cos^2x-\sin^2x=2\cos^2x-1=1-2\sin^2x$ |
| $\tan2x=\frac{2\tan x}{1-\tan^2x}$ | $\sin^2(x/2)=\frac{1-\cos x}{2}$ | $\cos^2(x/2)=\frac{1+\cos x}{2}$ |
| $\sin x\cos x=\frac12\sin2x$ | $\sin^2 x=\frac{1-\cos2x}{2}$ | $\cos^2 x=\frac{1+\cos2x}{2}$ |
| $\sin^2 x\cos^2 x=\frac14\sin^2(2x)$ | | |

La forma $\frac{\sin^2x}{1+\cos x}$ richiede $\cos x\neq-1$. Le formule con la tangente valgono dove tutti i termini sono definiti.

**Funzioni trigonometriche inverse**

| Arcoseno | Arcocoseno | Arcotangente |
| :--- | :--- | :--- |
| $\arcsin:[-1,1]\to[-\pi/2,\pi/2]$ | $\arccos:[-1,1]\to[0,\pi]$ | $\arctan(\tan x)=x$ per $x\in(-\pi/2,\pi/2)$ |
| $\arcsin(\sin x)=x$ per $x\in[-\pi/2,\pi/2]$ | $\arccos(\cos x)=x$ per $x\in[0,\pi]$ | |

**Equazioni trigonometriche** ($k\in\mathbb Z$)

| Equazione | Soluzioni e condizioni |
| :--- | :--- |
| $\sin x=a$ | $x=\arcsin a+2k\pi$ oppure $x=\pi-\arcsin a+2k\pi$, se $\lvert a\rvert\le1$. |
| $\cos x=a$ | $x=\pm\arccos a+2k\pi$, se $\lvert a\rvert\le1$. |
| $\tan x=a$ | $x=\arctan a+k\pi$, per ogni $a\in\mathbb R$. |
| $a\sin^2 x+b\sin x\cos x+c\cos^2 x=0$ | Se $\cos x\ne0$, dividi per $\cos^2 x$ e poni $t=\tan x$: $at^2+bt+c=0$. Controlla separatamente i punti con $\cos x=0$. |

## 6A · Numeri complessi — formule

| | | | |
| :--- | :--- | :--- | :--- |
| **Forma algebrica** | $z=x+iy,\ i^2=-1$ | $\mathrm{Re}\thinspace z=x$ | $\mathrm{Im}\thinspace z=y$ |
| **Coniugato e modulo** | $\bar z=x-iy,\ \lvert z\rvert=\sqrt{x^2+y^2}$ | $z\bar z=\lvert z\rvert^2$ | $\frac1z=\frac{\bar z}{\lvert z\rvert^2}$, $z\neq0$ |
| **$z$ diviso $\bar z$** ($z\ne0$) | Moltiplica sopra e sotto per $z$ | $\frac{z}{\bar z}=\frac{z\cdot z}{\bar z\cdot z}=\frac{z^2}{\lvert z\rvert^2}$ | Il modulo è sempre $1$ |
| **Eulero** | $e^{i\theta}=\cos\theta+i\sin\theta$ | $z=re^{i\theta}=r(\cos\theta+i\sin\theta)$ | $r=\lvert z\rvert,\ x=r\cos\theta,\ y=r\sin\theta$ |
| **Operazioni** | $z_1\pm z_2=(x_1\pm x_2)+i(y_1\pm y_2)$ | $z_1z_2=r_1r_2e^{i(\theta_1+\theta_2)}$ | $\frac{z_1}{z_2}=\frac{r_1}{r_2}e^{i(\theta_1-\theta_2)}$, $z_2\neq0$ |
| **Potenze — De Moivre** | $z^n=r^ne^{in\theta}=r^n[\cos(n\theta)+i\sin(n\theta)]$ | $n\in\mathbb Z$ | $n<0\Rightarrow z\neq0$ |
| **Argomento** ($z\ne0$) | $\cos\theta=\frac{x}{\lvert z\rvert}$, $\sin\theta=\frac{y}{\lvert z\rvert}$ | Se $x,y\ne0$, $\alpha=\arctan(\lvert y/x\rvert)$: **I** $\theta=\alpha$; **II** $\theta=\pi-\alpha$; **III** $\theta=\pi+\alpha$; **IV** $\theta=2\pi-\alpha$. | Sugli assi usa la circonferenza della sezione 7. |

**Proprietà del coniugato, del modulo e dell'argomento**

| | |
| :--- | :--- |
| $\overline{z\pm w}=\bar z\pm\bar w$; $\overline{zw}=\bar z\thinspace \bar w$ | $\overline{z/w}=\bar z/\bar w$ se $w\ne0$ |
| $\lvert\bar z\rvert=\lvert z\rvert$; $\lvert zw\rvert=\lvert z\rvert\lvert w\rvert$ | $\lvert z/w\rvert=\lvert z\rvert/\lvert w\rvert$ se $w\ne0$ |
| $\lvert z+w\rvert\le\lvert z\rvert+\lvert w\rvert$ | $\bigl\lvert\lvert z\rvert-\lvert w\rvert\bigr\rvert\le\lvert z-w\rvert$ |
| $\arg(zw)\equiv\arg z+\arg w\pmod{2\pi}$ | $\arg(z/w)\equiv\arg z-\arg w\pmod{2\pi}$ (in entrambe: $z,w\ne0$) |

**Radici di $z^n=w$**: se $w=\rho e^{i\varphi}$ con $\rho=\lvert w\rvert>0$ e $n\ge1$ è intero, poni $\beta_k=(\varphi+2k\pi)/n$, con $k=0,\ldots,n-1$.

| Forma esponenziale | Forma trigonometrica |
| :--- | :--- |
| $z_k=\rho^{1/n}e^{i\beta_k}$ | $z_k=\rho^{1/n}\bigl(\cos\beta_k+i\sin\beta_k\bigr)$ |

Se $w=0$, l'unica soluzione è $z=0$.

## 7 · Circonferenza goniometrica e arctan

<a href="grafici/circonferenza-formulario.svg"><img src="grafici/circonferenza-formulario.svg" alt="Circonferenza goniometrica con angoli notevoli" width="400"></a>

**Arco tangente:** $\arctan t\in(-\pi/2,\pi/2)$; $\displaystyle\lim_{x\to\pm\infty}\arctan x=\pm\frac\pi2$.

## 8 · Controesempi standard

Servono a scartare le opzioni "è sempre vero che…" nei test: basta un controesempio.

| Esempio | Mostra che |
| :--- | :--- |
| $\lvert x\rvert$ | continua **non** implica derivabile (in $0$) |
| $\arctan x$ | limitata e crescente, ma **senza** massimo né minimo ($\to\pm\frac\pi2$) |
| $\frac1x$ su $(0,1)$ | continua su un aperto, ma **non** limitata e senza massimo |
| gradino: $0$ per $x<0$, $1$ per $x\ge0$ | monotona e limitata, ma **non** continua |
| $(-1)^n$ | limitata **non** implica convergente |
| $x^2$ | $f'(0)=0$ ed è un **minimo** |
| $x^3$ | $f'(0)=0$ ma **non** è un estremo: è un flesso |
| $\sin\frac1x$ | limitata, ma **senza** limite per $x\to0$ |
| $x\sin\frac1x$, $f(0)=0$ | continua in $0$ ma **non** derivabile |
| $x^2\sin\frac1x$, $f(0)=0$ | derivabile in $0$, ma $f'$ **non** continua |
| $\sqrt[3]x$ | tangente **verticale** in $0$: non derivabile |
| $x$ se $x\in\mathbb Q$, $-x$ altrimenti | continua **solo** in $0$ |
| $e^x$ | sempre positiva: $\inf=0$ **non** raggiunto |
| $\sum\frac1n$ | $a_n\to0$ **non** implica serie convergente |
| $\sum\frac{(-1)^n}{n}$ | converge, ma **non** assolutamente |

---
