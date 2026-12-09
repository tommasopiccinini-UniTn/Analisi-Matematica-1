# Analisi 1 · Formulario per la teoria (crocette)

Basato sulla statistica delle domande di teoria di tutte le prove 2019–2026. Lo *zoccolo duro* (sezione 4) sono i tipi che escono ogni anno.

## 1 · Controesempi e domande in cui servono

| Controesempio | Domanda (prova) | Opzione falsa che smentisce |
| :--- | :--- | :--- |
| $\lvert x\rvert$ | "$f$ limitata su $[0,1]$: quale è corretta?" (27/06/24) | continua ⇒ derivabile |
| $x^4$ | "$f\in C^2$, $x_0$ unico punto di minimo relativo" (27/06/24) | $f''(x_0)>0$ |
| $\frac1x$ | "$f$ continua e illimitata su $(0,+\infty)$" (10/02/26) | se il limite a $+\infty$ esiste, non è finito |
| $1-e^{-x}$ | "$f$ continua su $[0,+\infty)$, $f(0)=0$, limite $1$" (22/01/25) | ha massimo e minimo |
| $e^{-x^2}$ | "$f$ continua, limiti $0$ a $\pm\infty$" (18/02/25) | $f(x)=0$ ha una soluzione |
| $\cos x$ | "$f$ pari, limitata, non costante" (06/11/26) | esiste il limite a $\infty$ |
| costante | "$f:[0,1]\to[0,1]$ non invertibile" (27/06/24) | $f$ non è continua |
| gradino | "$f$ limitata e monotona" (31/10/25) | $f$ è continua |
| $x^2$ sui razionali, $0$ altrove | "$\lvert f(x)\rvert\le x^2$ su $(-1,1)$" (22/01/25) | $f$ continua o derivabile su $(-1,1)$ |
| $(-1)^n$ | "$a_n$ convergente, $b_n\to+\infty$: come è $(-1)^na_nb_n$?" (15/07/24) | che non possa essere limitata e non convergente |
| $\frac1n$ | "$a_n>0$: quale è vera?" (27/06/24) | $\sum a_n^2$ converge ⇒ $\sum a_n$ converge |

## 2 · Controlli veloci

| | |
| :--- | :--- |
| **Valore comodo** nelle opzioni: $x=0$, $n=1$, $z=1$, $z=i$ | **Segno:** integrale di una funzione positiva, quadrato e modulo sono $\ge0$ |
| **Parità:** dispari su $[-a,a]$ ⇒ integrale $0$ | **Complessi:** prima modulo e argomento; $\lvert z^n\rvert=\lvert z\rvert^n$ |

## 3 · Ipotesi, teoremi e controesempi

| Ipotesi | Teorema | Garantisce | Controesempio se manca un'ipotesi |
| :--- | :--- | :--- | :--- |
| continua su $[a,b]$ | Weierstrass | massimo e minimo | $\frac1x$ (intervallo non chiuso) |
| continua, $f(a)\thinspace f(b)<0$ | zeri | almeno uno zero | $e^{-x^2}$ (nessun cambio di segno) |
| continua e strettamente monotona | zeri + monotonia | al massimo uno zero | — |
| continua + derivabile + $f(a)=f(b)$ | Rolle | $f'(c)=0$ | $\lvert x\rvert$ (non derivabile) |
| continua + derivabile | Lagrange | $f'(c)=\frac{f(b)-f(a)}{b-a}$ | $\lvert x\rvert$ |
| continua, limiti agli estremi | Weierstrass generalizzato | massimo (o minimo) se i limiti sono più bassi (o più alti) di un valore assunto | $1-e^{-x}$ |
| derivabile | — | continua | $\lvert x\rvert$ (il contrario è falso) |
| continua | — | integrabile; $\left(\int_a^xf\right)'=f(x)$ | gradino (il contrario è falso) |
| $\lvert f(x)\rvert\le x^2$ | — | $f(0)=0$, $f'(0)=0$, e nient'altro | $x^2$ sui razionali |

## 4 · Zoccolo duro

| Limiti di funzioni | | Limiti di successioni | |
| :--- | :--- | :--- | :--- |
| non indeterminata | sostituisci | gerarchia | $\log n\ll n^a\ll b^n\ll n!\ll n^n$ |
| $\frac00$ con prodotti | $\sin u\sim u$, $1-\cos u\sim\frac{u^2}2$, $e^u-1\sim u$, $\log(1+u)\sim u$ | fattoriali | $\frac{(n+k)!}{n!}=(n+1)\cdots(n+k)$ |
| $\frac00$ con somme che si cancellano | Taylor fino al primo termine non nullo | rapporto | $\frac{a_{n+1}}{a_n}\to L$: $L<1$ ⇒ $0$, $L>1$ ⇒ $\infty$ |
| $\frac\infty\infty$ | termini dominanti | $1^\infty$ | $\left(1+\frac an\right)^n\to e^a$ |
| $\infty-\infty$ con radici | $\sqrt A-\sqrt B=\frac{A-B}{\sqrt A+\sqrt B}$ | argomento $\frac1n\to0$ | $n\sin\frac1n\to1$ (equivalenze) |
| $f^g$, $1^\infty$ | $e^{g\log f}$, $\;e^{\lim g(f-1)}$ | binomiali | $\binom nk\sim\frac{n^k}{k!}$ |
| parametro $\alpha$ | $f\sim cx^k$: $\frac{f}{x^\alpha}\to0$ se $\alpha<k$, $c$ se $\alpha=k$, $\infty$ se $\alpha>k$ | oscillanti | $(-1)^n\cdot(\text{qualcosa}\to0)\to0$ |

| Complessi: potenze | | Complessi: equazioni | |
| :--- | :--- | :--- | :--- |
| forma esponenziale | $z=\rho e^{i\theta}$, $\ \rho=\sqrt{x^2+y^2}$, $\theta$ dal quadrante | secondo grado | $z=\frac{-b\pm\sqrt\Delta}{2a}$, con $\Delta<0$: $\sqrt\Delta=i\sqrt{\lvert\Delta\rvert}$ |
| De Moivre | $z^n=\rho^ne^{in\theta}$ | $z^n=w$ | $n$ radici $\sqrt[n]{\lvert w\rvert}\thinspace e^{i\frac{\theta+2k\pi}{n}}$, somma $0$ |
| argomento | riporta in $[0,2\pi)$ con $\pm2k\pi$ | con $\bar z$, $\lvert z\rvert$, Re, Im | $z=x+iy$: uguagli parti reali e parti immaginarie |
| $i^n$ | resto di $n$ diviso $4$: $1,\ i,\ -1,\ -i$ | identità | $z\bar z=\lvert z\rvert^2$, $\ z+\bar z=2\thinspace\mathrm{Re}\thinspace z$ |
| frazioni | moltiplica per il coniugato: $\frac1z=\frac{\bar z}{\lvert z\rvert^2}$ | luoghi | $\lvert z-a\rvert=r$ circonferenza, $\lvert z-a\rvert=\lvert z-b\rvert$ retta |
| prodotti | moduli moltiplicati, argomenti sommati; $\bar z$ ha argomento $-\theta$ | grado $2k$ | $w=z^k$, poi risolvi in $w$ |

| Carattere di una serie | | Numero di soluzioni | |
| :--- | :--- | :--- | :--- |
| prima di tutto | $a_n\not\to0$ ⇒ diverge | prima di tutto | $g(x)=\text{sinistra}-\text{destra}=0$ |
| termini positivi | confronto con $\frac1{n^p}$ (converge se $p>1$) o con $q^n$ (converge se $\lvert q\rvert<1$) | estremi | dominio, valori o limiti agli estremi |
| fattoriali, esponenziali | rapporto; con potenze alla $n$ radice: $L<1$ converge, $L>1$ diverge, $L=1$ non decide | monotonia | segno di $g'$ |
| segni alterni | prima $\sum\lvert a_n\rvert$, poi Leibniz ($b_n$ decrescente, $b_n\to0$) | valori chiave | $g$ nei massimi e minimi locali |
| seni e coseni non alterni | $\lvert a_n\rvert\le\dots$ e confronto | conteggio | un tratto monotono con cambio di segno = una soluzione |
| semplice / assoluta | semplice: converge $\sum a_n$; assoluta: converge $\sum\lvert a_n\rvert$ (⇒ semplice) | polinomi | grado dispari ⇒ almeno una soluzione |
| esempio | $\frac{(-1)^n}{n}$: semplice ma non assoluta | biquadratiche | $t=x^2$ |
