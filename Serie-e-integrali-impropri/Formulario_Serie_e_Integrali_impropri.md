# Serie e integrali impropri Formulario

[Appunti ed esercizi](https://github.com/tommasopiccinini-unitn/analisi-matematica-1/blob/main/Serie-e-integrali-impropri/README.md)

🔵 lim 🟢 converge 🟢**S** converge semplicemente 🟢**A** converge assolutamente 🔴 diverge $\textcolor{magenta}{\boldsymbol{\div}}$ rapporto $\textcolor{magenta}{\boldsymbol{\surd}}$ radice $\textcolor{magenta}{\boldsymbol{\sim}}$ confronto asintotico $\textcolor{magenta}{\boldsymbol{=}}$ confronto $\textcolor{magenta}{\boldsymbol{\int}}$ criterio integrale $\textcolor{magenta}{\mathbf{L}}$ Leibniz

**Cosa chiede il testo**

| Consegna | Serie | Integrali |
| --- | --- | --- |
| **Integrale generalizzato** | | 🟢 $\textcolor{orange}{F}$ = $\int_a^{n\to+\infty}f\thinspace dx$:<br>$\int_n^{+\infty}f\thinspace dx=I-\textcolor{orange}{F}\to I-I=\mathbf{0}$ |
| **"Calcolare"** | **Geometrica** $Cq^n$: $\sum_{n=m}^{+\infty}a_n=\frac{a_m}{1-q}$ se $\lvert q\rvert<1$ → 🟢<br>$q={a_{n+1}}/{a_n}$<br> $\frac{b^n+c^n}{d^n}=\left(\frac bd\right)^n+\left(\frac cd\right)^n$ (es. 1)<br>**Telescopica**: $c_n-c_{n+1}$: $c_m-$ 🔵 $c_{n+1}$<br>$c_{n+1}-c_n$, cambio segno<br> **$\frac{x^n}{n!}$**: $\sum_{n=0}^{+\infty}\frac{x^n}{n!}=e^x$ (es. 2) | Convergenza punti problematici → primitiva → calcolo integrale spezzato su 🔵 punti problematici.<br>Finito → 🟢 a quel valore. $\pm\infty$ → 🔴 |
| **Studiare il carattere (convergenza)** | Tabella Criteri | Tabella Criteri, niente primitiva |
|**"Al variare di $x$" (raggio di convergenza)** | $\textcolor{magenta}{\boldsymbol{\div}}$ o $\textcolor{magenta}{\boldsymbol{\surd}}$ su $\lvert a_n\rvert$: → $L$ che dipende da $x$ (es. 3)<br>$L<1$ → 🟢**A**, $L>1$ → non 🟢<br>$L=1$ → metto quegli $x$ in $a_n$ e studio carattere<br> | Parametro $\alpha$ nell'esponente: $\textcolor{magenta}{\boldsymbol{\sim}}$ o $\textcolor{magenta}{\boldsymbol{=}}$, impongo condizione 🟢 sull'esponente e ricavo $\alpha$. |

**Criteri** (in ordine)

| Cosa vedo | Criterio | Serie $\sum a_n$ | Integrali $\int f$ |
| --- | --- | --- | --- |
| Non tende a $0$ | **Condizione necessaria**<br>🔵 di $a_n$ | **Non 🟢** | A $\pm\infty$ (es. 5):<br>• 🔵 di $f$ esiste ed è $\ne0$ (anche $\pm\infty$) → 🔴<br>• 🔵 di $f$ non esiste → nessuna conclusione |
| **Dove è il problema?** | | Sempre $n\to+\infty$ | Un estremo, un punto qualsiasi $f\to\pm\infty$ (🔵 di $f$): denominatore $\to0$, $\log$ di qualcosa $\to0^+$.<br>Più di uno → spezzo. 🟢 solo se 🟢 **tutti** i pezzi |
| **Semplificazioni** (es. 4) | | • $\cos(\pi n)=(-1)^n$<br>• $\sin(\pi n+\beta)=(-1)^n\sin\beta$<br>• $\binom{n}{k}=\frac{n!}{k!\thinspace(n-k)!}$<br>• $\lvert\sin n\rvert\le1$, $\lvert\cos n\rvert\le1$ | |
| $a_n=\int f\thinspace dx$, con $n$ negli estremi | **Tolgo l'integrale**, poi criteri tabella | **Estremi coincidono** per $n\to+\infty$: $f\sim g$ → primitiva di $g$ → estremi<br>**Non coincidono**: 🔵 di $a_n$<br>• $\ne0$ → **non 🟢**<br>• $=0$ → primitiva di $f$ → estremi | Non c'è |
| Cambia segno | **Assoluta**: studio $\lvert a_n\rvert$ o $\int$$\lvert f\rvert$<br> **<0 da un certo n in poi** : studio $-a_n$ | 🟢 → **🟢A**.<br>🔴 → se i segni sono alterni, $\textcolor{magenta}{\mathbf{L}}$ | 🟢 → 🟢 $\int f$.<br>🔴 → nessuna conclusione |
|Fattoriali $n!$, $(3n)!$, **anche con** $b^n$ o $n^n$ | **$\textcolor{magenta}{\boldsymbol{\div}}$** & $a_n>0$ & 🔵 di ${a_{n+1}}/{a_n}$ che dà $L$ | $L<1$ 🟢, $L>1$ 🔴, $L=1$: semplifico i fattoriali → $\textcolor{magenta}{\boldsymbol{\sim}}$ | Non c'è |
| Esponenziali $b^n$, $n^n$, tutto alla $n$, **senza !** | **$\textcolor{magenta}{\boldsymbol{\surd}}$**, $a_n\ge0$<br>🔵 di $\sqrt[n]{a_n}$, dà $L$<br>$\sqrt[n]{n^k}\to1$ | $L<1$ 🟢, $L>1$ 🔴, $L=1$  semplifico → $\textcolor{magenta}{\boldsymbol{\sim}}$ | Non c'è. Con $e^{-x}$ → $+\infty$: $\textcolor{magenta}{\boldsymbol{=}}$ con $\frac{1}{x^2}$ |
| Potenze, √, polinomi, Taylor | **$\textcolor{magenta}{\boldsymbol{\sim}}$**, termini $>0$: stesso carattere<br>Con $\sim$ già noto: niente limite.<br>Altrimenti 🔵 di $\frac{a_n}{b_n}$ o $\frac{f}{g}$ | $a_n\sim\frac{c}{n^p}$:<br>$p>1$ 🟢, $p\le1$ 🔴 | → $\pm\infty$, $f\sim\frac{c}{\lvert x\rvert^\alpha}$:<br>$\alpha>1$ 🟢, $\alpha\le1$ 🔴.<br>→ **numero** $x_0$, $f\sim\frac{c}{(x-x_0)^\alpha}$, **contrario**:<br>$\alpha<1$ 🟢, $\alpha\ge1$ 🔴 |
| $\sin$, $\cos$ che oscillano, $\log$ con $p\ne1$, $\log$ al **numeratore** con $p=1$ | **$\textcolor{magenta}{\boldsymbol{=}}$**, $\textcolor{orange}{0\le a_n\le b_n}$ oppure $\textcolor{orange}{0\le f\le g}$ | **1)** $a_n\ge0$, altrimenti $\lvert a_n\rvert$ **2)** tolgo $\log$ e $f$ limitate leggo $p$ **3)** prevedo 🟢: cerco $\textcolor{orange}{\boldsymbol{\le}}$ che 🟢, prevedo 🔴: cerco $0\le b_n\le a_n$ che 🔴<br>$\frac{\log n}{n}\ge\frac1n$ → 🔴 | **1)** $f\ge0$, altrimenti $\lvert f\rvert$ **2)** tolgo $\log$ e $f$ limitate leggo $\alpha$ **3)** prevedo 🟢: cerco $\textcolor{orange}{\boldsymbol{\le}}$ che 🟢, prevedo 🔴: cerco $0\le g\le f$ che 🔴<br>$\frac{\log x}{x}\ge\frac1x$ a $+\infty$ → 🔴 |
| $\log$ al denominatore con $p=1$ | **$\textcolor{magenta}{\boldsymbol{\int}}$**: $a_n=f(n)$, $f\ge0$, decrescente | $\int f$ 🟢 → 🟢.<br>$\int f$ 🔴 → 🔴 | 🔵 della primitiva, con $t=\log x$:<br>$\frac{1}{x(\log x)^\beta}$ → $+\infty$ $\beta>1$ 🟢, $\beta\le1$ 🔴 |
| Segni alterni $(-1)^nb_n$ con $\sum b_n$ 🔴 | **$\textcolor{magenta}{\mathbf{L}}$**: $b_n\ge0$, $b_n$ 🔵 $0$, $b_n$ decrescente.<br>Se $b_n$ con $(\text{base}<0)^n$: no $f'$, controllo $b_{n+1}\le b_n$ a mano (es. 6) | **🟢S**, non 🟢**A**.<br> $b_n$ **non** decrescente $\textcolor{magenta}{\mathbf{L}}$ non si usa. Razionalizzo e spezzo in due serie: 🟢 + 🔴 = 🔴 (es. 7) | Non c'è |

| $\textcolor{magenta}{\boldsymbol{=}}$ | 🟢 più grande | 🔴 più piccola | $\textcolor{magenta}{\boldsymbol{=}}$ | 🟢 più grande | 🔴 più piccola |
| --- | --- | --- | --- | --- | --- |
| $\lvert\sin x\rvert$, $\lvert\cos x\rvert$ | $\le1$ | | $\lvert\log x\rvert$ in $0$ | $\le\frac{1}{\sqrt x}$ | $\ge1$ |
| $1-\cos x$ | $\le2$ | | $\frac{1}{\log n}$ | | $\ge\frac1n$ |
| $\log x$ a $+\infty$ | $\le\sqrt x$ | $\ge1$ | $\frac{1}{n-\sqrt n}$ | | $\ge\frac1n$ |

**"Quale affermazione è vera?"** Serie per smentire: $\frac1n$, $\frac1{n^2}$, $\frac{(-1)^n}{n}$, $\frac{(-1)^n}{\sqrt n}$.

| Vero | Allora | Falso |
| --- | --- | --- |
| $\sum a_n$ 🟢 $\Rightarrow$ $a_n\to0$  | $a_n\to0$, ${1}/{\lvert a_n\rvert}\to+\infty$ | $a_n\to0$ $\Rightarrow$ $\sum a_n$ 🟢 (1/n 🔴) |
| $a_n\ge0$ e $\sum a_n$ 🟢 $\Rightarrow$ $\sum a_n^2$ 🟢 | $\sum a_n^2$ 🟢, perché da un certo punto $a_n^2\le a_n$ | • $\sum a_n$ 🟢 $\Rightarrow$ $\sum a_n^2$ 🟢 (es. $\frac{(-1)^n}{\sqrt n}$)<br>• $\sum a_n^2$ 🟢 $\Rightarrow$ $\sum a_n$ 🟢 (es. $\frac1n$ 🔴) |
| $a_n$ sempre < o > 0 e $\sum a_n$ 🟢 $\Rightarrow$ 🟢**A** | 🟢 e 🟢**A** sono **la stessa cosa** | $\sum a_n$ 🟢 $\Rightarrow$ 🟢**A** (es. $\frac{(-1)^n}{n}$) |
| $\sum a_n$ 🟢**S** ma non 🟢**A** $\Rightarrow$ soli positivi $=+\infty$, soli negativi $=-\infty$ | I soli termini positivi danno $+\infty$, i soli negativi $-\infty$ | $\sum a_n$ 🟢 $\Rightarrow$ soli positivi 🟢 (es. $\frac{(-1)^n}{n}$) |
| **Integrale generalizzato** | $\int_n^{+\infty}f\to0$ | $\int_0^{+\infty}f$ 🟢 $\Rightarrow$ $f\to0$, oppure $f$ limitata, oppure $\int\lvert f\rvert$ 🟢 (es. per tutte: $x\sin(x^4)$) |

## $\textcolor{magenta}{\boldsymbol{\div}}$ noti $b,c,k\in\mathbb{N}$, $\ \alpha,\beta\in\mathbb{R}$

| $a_n$ | $L$ | $a_n$ | $L$ | $a_n$ | $L$ |
| --- | --- | --- | --- | --- | --- |
| $n^n/(c^n\thinspace n!)$ | $e/c$ | $(kn)!/n^{kn}$ | $(k/e)^k$ | $c^n$ | $c$ |
| $c^n\thinspace n!/n^n$ | $c/e$ | $n^{kn}/(kn)!$ | $(e/k)^k$ | $n^\alpha c^n$ | $c$ |
| $(bn)^n/(c^n\thinspace n!)$ | $be/c$ | $(kn)!/(bn)^{kn}$ | $(k/(be))^k$ | $n^\alpha/c^n$ | $1/c$ |
| $c^n\thinspace n!/(bn)^n$ | $c/(be)$ | $(bn)^{kn}/(kn)!$ | $(be/k)^k$ | $e^{n^2}$ | $+\infty$ |
| $c^n/n!$ | $0$ | $(kn)!/(c^n\thinspace n^{kn})$ | $k^k/(c\thinspace e^k)$ | $e^{-n^2}$ | $0$ |
| $n!/c^n$ | $+\infty$ | $c^n\thinspace n^{kn}/(kn)!$ | $c\thinspace e^k/k^k$ | $n^n/c^n$ | $+\infty$ |
| $n^n/(c^n(n+k)!)$ | $e/c$ | $(2n)!/(c^n(n!)^2)$ | $4/c$ | $c^n/n^n$ | $0$ |
| $c^n(n+k)!/n^n$ | $c/e$ | $c^n(n!)^2/(2n)!$ | $c/4$ | $(1+\alpha/n)^n$ | $1$ |
| $n^\alpha\thinspace n^n/(c^n\thinspace n!)$ | $e/c$ | $(kn)!/(c^n(n!)^k)$ | $k^k/c$ | $(1+\alpha/n)^{n^2}$ | $e^\alpha$ |
| $(n+k)^n/(c^n\thinspace n!)$ | $e/c$ | $c^n(n!)^k/(kn)!$ | $c/k^k$ | $(\log n)^\alpha/n^\beta$ | $1$ |
| $c^n/(n!)^k$ | $0$ | $(3n)!/(c^n\thinspace n!\thinspace(2n)!)$ | $27/(4c)$ | $(\log n)^n$ | $+\infty$ |
| $(n!)^k/n^{kn}$ | $e^{-k}$ | $(n+k)!/(c^n\thinspace n!)$ | $1/c$ | $e^{\alpha\sqrt n}$ | $1$ |
| $n^{kn}/(n!)^k$ | $e^k$ | $c^n\thinspace n!/(n+k)!$ | $c$ | $\sqrt[k]{c^nn^\alpha}$ | $\sqrt[k]{c}$ |

## Esempi dei casi aggiunti

**1) Somma di due geometriche** $\sum_{n=0}^{+\infty}\frac{1+2^n}{3^n}$

- Spezzo: $\sum\left(\frac13\right)^n+\sum\left(\frac23\right)^n$.
- $\frac{1}{1-\frac13}+\frac{1}{1-\frac23}=\frac32+3=\frac92$

**2) Serie di $e^x$** $\sum_{n=1}^{+\infty}\frac{2^n}{(n-1)!}$

- Sotto voglio $k!$: pongo $k=n-1$, quindi $n=k+1$ e si parte da $k=0$.
- $\sum_{k=0}^{+\infty}\frac{2^{k+1}}{k!}=2\sum_{k=0}^{+\infty}\frac{2^k}{k!}=2e^2$
- Se la serie parte da $k=1$, tolgo il termine $k=0$: $e^x-1$.

**3) Al variare di $x$** $\sum_{n=1}^{+\infty}\frac{x^n}{n}$

- $\textcolor{magenta}{\boldsymbol{\surd}}$ su $\left\lvert\frac{x^n}{n}\right\rvert$: $L=\lvert x\rvert$.
- $\lvert x\rvert<1$ → 🟢**A**. $\lvert x\rvert>1$ → non 🟢. Il raggio è $R=1$.
- $x=1$: $\sum\frac1n$ 🔴. $x=-1$: $\sum\frac{(-1)^n}{n}$ 🟢**S** ($\textcolor{magenta}{\mathbf{L}}$).

**4) Semplificazioni**

- $\frac{\cos(\pi n)}{\sqrt n}=\frac{(-1)^n}{\sqrt n}$: assoluta 🔴 ($p=\frac12$), poi $\textcolor{magenta}{\mathbf{L}}$ → 🟢**S**.
- $\frac{1}{\binom{n+2}{n}}=\frac{2!\thinspace n!}{(n+2)!}=\frac{2}{(n+2)(n+1)}\sim\frac{2}{n^2}$ → 🟢. Col $\textcolor{magenta}{\boldsymbol{\div}}$ veniva $L=1$.
- $\frac{\sin\frac1n}{2^n}\sim\frac{1}{n2^n}$, poi $\textcolor{magenta}{\boldsymbol{\surd}}$: $L=\frac12$ → 🟢.
- $\left\lvert\frac{\cos n}{3^n}\right\rvert\le\frac{1}{3^n}$, geometrica → 🟢**A**.

**5) Integrale con $f$ che non va a $0$**

- $\int_0^{+\infty}\arctan x\thinspace dx$: $\arctan x\to\frac\pi2\ne0$ → 🔴.
- $\int_{-\infty}^0e^{-x}\thinspace dx$: a $-\infty$ $e^{-x}\to+\infty$ → 🔴.

**6) $\textcolor{magenta}{\mathbf{L}}$ senza $f'$** $b_n=\frac{1}{n+\frac{(-1)^n}{2}}$

- $b_n$ decresce se il denominatore cresce. Faccio la differenza tra il successivo e questo:
- $\left(n+1-\frac{(-1)^n}{2}\right)-\left(n+\frac{(-1)^n}{2}\right)=1-(-1)^n\ge0$ → va bene.

**7) $b_n$ non decrescente** $\sum_{n=2}^{+\infty}\frac{(-1)^n}{\sqrt n-(-1)^n}$

- Moltiplico sopra e sotto per $\sqrt n+(-1)^n$: $\frac{(-1)^n\sqrt n+1}{n-1}$.
- Spezzo: $\sum\frac{(-1)^n\sqrt n}{n-1}$ 🟢 ($\textcolor{magenta}{\mathbf{L}}$) e $\sum\frac{1}{n-1}$ 🔴.
- 🟢 + 🔴 = 🔴
