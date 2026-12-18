# Integrali · Formulario

Versione essenziale. La spiegazione completa è in [Integrali.md](Integrali.md).

## Scelta del metodo (in ordine)

| | |
| :--- | :--- |
| **0 · Definito?** | simmetrico $[-a,a]$: dispari → $0$, pari → $2\int_0^a$ · modulo → spezza dove cambia segno · $x$ nell'estremo → TFC |
| **1 · Tabella** | dopo aver spezzato le somme e portato fuori le costanti |
| **2 · $f(\varphi)\thinspace\varphi'$** | → $F(\varphi)$ · se manca una costante $k$: $\cdot k$ dentro, $\cdot\frac1k$ fuori · se manca una $x$: altro metodo |
| **3 · $\frac ND$ polinomi** | $\deg N\ge\deg D$ → divisione · $D=(x-a)(x-b)$ → fratti semplici · $x^2+a^2$ → $\arctan$ |
| **4 · Radici, $e^x$, $\log x$** | sostituzione |
| **5 · Prodotto di tipi diversi, $\log$, $\arctan$** | per parti |
| **6 · Seni e coseni** | $\tan=\frac{\sin}{\cos}$ · $\sin^2,\cos^2$ → bisezione · frequenze diverse → Werner |

## Primitive

| | | |
| :--- | :--- | :--- |
| $x^\alpha\to\frac{x^{\alpha+1}}{\alpha+1}$ | $\frac1x\to\log\lvert x\rvert$ | $e^x\to e^x$ |
| $\sin x\to-\cos x$ | $\cos x\to\sin x$ | $\tan x\to-\log\lvert\cos x\rvert$ |
| $\frac1{\cos^2x}\to\tan x$ | $\frac1{a^2+1\cdot x^2}\to\frac1a\arctan\frac xa$ | $\frac1{\sqrt{1-x^2}}\to\arcsin x$ |
| $\log x\to x\log x-x$ | $a^x\to\frac{a^x}{\log a}$ | $f(ax+b)\to\frac1aF(ax+b)$ |
| $\varphi^\alpha\varphi'\to\frac{\varphi^{\alpha+1}}{\alpha+1}$ | $\frac{\varphi'}{\varphi}\to\log\lvert\varphi\rvert$ | $e^\varphi\varphi'\to e^\varphi$ |

**Tassativo:** l'argomento è $x$ con coefficiente $1$. Con $ax+b$ usi la riga $f(ax+b)$; con un $\varphi(x)$ qualsiasi serve $\varphi'$ (derivata nascosta); con $\frac1{a^2+kx^2}$ prima raccogli $k$: $\frac1k\cdot\frac{1}{\frac{a^2}k+x^2}$.

## Metodi

| | |
| :--- | :--- |
| **Sostituzione** | $t=g(x)$: $dx=\frac{dt}{g'(x)}$ · $x=\varphi(t)$: $dx=\varphi'(t)\thinspace dt$ · trasforma integranda, $dx$ ed estremi |
| **Sostituzioni tipiche** | $\sqrt[m]x,\sqrt[n]x$: $t=x^{1/\mathrm{mcm}}$ · $e^x$: $t=e^x$, $dx=\frac{dt}t$ · $\sin,\cos$: $t=\tan\frac x2$, $dx=\frac{2\thinspace dt}{1+t^2}$ |
| **Formule parametriche** | $t=\tan\frac x2$ · $x=2\arctan t$ · $dx=\frac{2\thinspace dt}{1+t^2}$ · $\sin x=\frac{2t}{1+t^2}$ · $\cos x=\frac{1-t^2}{1+t^2}$ · estremi: $x\to\tan\frac x2$ · quando: frazione con solo $\sin$ e $\cos$ e nient'altro funziona · poi frazione di polinomi in $t$ |
| **Per parti** | $\int f\thinspace g'=fg-\int g\thinspace f'$ · derivi il polinomio (con $e^x,\sin,\cos$), oppure $\log$ e $\arctan$ (con il polinomio o con $1$) |
| **Fratti semplici** | $\frac{N}{(x-a)(x-b)}=\frac A{x-a}+\frac B{x-b}$ · $N=A(x-b)+B(x-a)$ · $x=a$ dà $A$, $x=b$ dà $B$ · $\int\frac A{ax+b}=\frac Aa\log\lvert ax+b\rvert$ |
| **$\Delta<0$** (denominatore $x^2+bx+c$ che non si scompone) | ⚠️ **trova le costanti $\alpha$, $\beta$**: $Mx+N=\alpha(2x+b)+\beta$ con $\alpha=\frac M2$, $\beta=N-\alpha b$ ($M$ = coeff. di $x$, $N$ = termine noto) · $\alpha\log(x^2+bx+c)$ · completa il quadrato $\left(x+\frac b2\right)^2+k^2$ · $\frac\beta k\arctan\frac{x+b/2}{k}$ |
| **Divisione** | se $\deg N\ge\deg D$: $\frac ND=Q+\frac RD$ · trucco: numeratore $=$ denominatore $+$ resto, poi spezza · divisore $x-a$: Ruffini |
| **Ruffini** (divisore $x-a$) | coefficienti in riga, $0$ per le potenze mancanti · abbassi il primo · "moltiplica per $a$ e somma" fino in fondo · ultimo numero $=$ resto, gli altri $=$ coefficienti del quoziente (grado $-1$) · es. $(x^3+2):(x-2)$: $1,0,0,2\to1,2,4\mid10$, cioè $x^2+2x+4$ resto $10$ |
| **Trigonometria** | $\sin^2x=\frac{1-\cos2x}2$ · $\cos^2x=\frac{1+\cos2x}2$ |
| **Werner** | $\sin a\cos b=\frac12[\sin(a+b)+\sin(a-b)]$ · $\sin a\sin b=\frac12[\cos(a-b)-\cos(a+b)]$ · $\cos a\cos b=\frac12[\cos(a-b)+\cos(a+b)]$ |

## Definiti

| | |
| :--- | :--- |
| **Valore** | $\int_a^bf=F(b)-F(a)$ · additività $\int_a^b=\int_a^c+\int_c^b$ |
| **TFC** | $\frac d{dx}\int_{\alpha(x)}^{\beta(x)}f(t)\thinspace dt=f(\beta)\thinspace\beta'-f(\alpha)\thinspace\alpha'$ |
| **Impropri** | $\int_1^\infty\frac{dx}{x^p}$ converge se $p>1$ · $\int_0^1\frac{dx}{x^p}$ converge se $p<1$ |
| **Controllo** | derivando il risultato ritrovi l'integranda |
