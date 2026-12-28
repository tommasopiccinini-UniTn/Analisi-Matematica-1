# Limiti · Formulario

[Appunti](Limiti-di-funzioni.md)

## Parole chiave

| Parola | Quando la vedo | Cosa faccio |
| :--- | :--- | :--- |
| **Spezzare** | esponente con una somma, somma sopra una frazione | $(n+1)^{n-1}=\dfrac{(n+1)^n}{n+1}$<br><br>$\dfrac{2x+e}{x}=2+\dfrac ex$ |
| **Accoppiare** | due pezzi con lo **stesso** esponente | $\dfrac{(n+1)^n}{n^n}=\left(\dfrac{n+1}{n}\right)^n$<br>Chi non ha quell'esponente resta fuori |
| **$e$** | base $\to1$ ed esponente $\to\infty$ | $\left(1+\dfrac1n\right)^n\to e$<br><br>$\left(\dfrac{n}{n+1}\right)^n\to\dfrac1e$<br>**Non** fa $1$ |
| **Non sviluppare** | $(n+1)^n$ | ⚠️ non è $n^n+\dots+1$: accoppia |
| **$\sim$ solo nei prodotti** | un fattore va a un numero $\ne0$ | lo sostituisco con quel numero.<br>⚠️ Mai dentro una potenza alla $n$ o in una somma che si cancella |
| **Chi vince** | $\dfrac\infty\infty$ a $+\infty$ | $\log n\ll n^\alpha\ll a^n\ll n!\ll n^n$ ($\alpha>0$, $a>1$).<br>⚠️ Vicino a un numero questa classifica non vale |
| **Segno di $x$** | $x\to-\infty$ | $e^{2x}\to0$: il meno è già nella $x$, non scrivo $\frac{1}{e^{2x}}$.<br>Se mi confonde, $t=-x$ |
| **Sostituire tutto** | pongo $t=\dots$ | cambio ogni $x$ e anche dove tende:<br>$t=2+\frac ex$, $x\to+\infty$ diventa $t\to2$ |
| **$\log$ in $0$** | $\log x$ per $x\to0^+$ | va a $-\infty$, non a $0$.<br>Però $x^\alpha\log x\to0$ ($\alpha>0$) |
| **Fattoriale** | $n\to n+1$ dentro $(2n)!$ | parentesi:<br>$(2(n+1))!=(2n+2)(2n+1)(2n)!$ |
| **Coniugato** | radici con $+$ o $-$ | moltiplico sopra e sotto cambiando il segno in mezzo |
| **Seno piccolo o che oscilla?** | $\sin(\dots)$ | argomento $\to0$: $\sin\frac en\sim\frac en$<br>Argomento $\to\infty$: oscilla, uso $\lvert\sin\rvert\le1$ |

## Forme indeterminate e procedure

| Limite | Definizione e negazione |
| :--- | :--- |
| $\lim_{n\to+\infty}a_n=L$ | $\forall\varepsilon>0\ \exists N:\ \forall n\ge N\ \lvert a_n-L\rvert<\varepsilon$<br>**Non vale:** $\exists\varepsilon>0\ \forall N\ \exists n\ge N:\ \lvert a_n-L\rvert\ge\varepsilon$ |
| $\lim_{x\to+\infty}f(x)=L$ | $\forall\varepsilon>0\ \exists M:\ \forall x>M\ \lvert f(x)-L\rvert<\varepsilon$<br>**Non vale:** $\exists\varepsilon>0\ \forall M\ \exists x>M:\ \lvert f(x)-L\rvert\ge\varepsilon$ |
| $\lim_{x\to x_0}f(x)=L$ | $\forall\varepsilon>0\ \exists\delta>0:\ \forall x,\ 0<\lvert x-x_0\rvert<\delta\ \lvert f(x)-L\rvert<\varepsilon$<br>**Non vale:** $\exists\varepsilon>0\ \forall\delta>0\ \exists x:\ 0<\lvert x-x_0\rvert<\delta,\ \lvert f(x)-L\rvert\ge\varepsilon$ |

**Negare:** $\forall\leftrightarrow\exists$ e si nega solo l'ultima disuguaglianza ($<\varepsilon$ diventa $\ge\varepsilon$). Scrivere $\forall n\ge N$ oppure $n\ge N\Rightarrow$ è la stessa cosa.

**1.** Sostituzione diretta; **2.** se indeterminata, scegli il metodo; **3.** controlla dominio, segni e limiti laterali.

| Forma | Procedura | Forma | Procedura |
| :--- | :--- | :--- | :--- |
| $0/0$ | Fattorizza, semplifica, razionalizza o usa equivalenti/sviluppi | $\infty/\infty$ | Confronta crescite; dividi per il termine dominante |
| $0\cdot\infty$ | Trasforma in un quoziente | $\infty-\infty$ | Raccogli, denominatore comune o coniugato |
| $1^\infty$ | Base positiva: usa $e^{g\ln f}$ | $0^0,\ \infty^0$ | Base positiva: usa $e^{g\ln f}$ |

| **Polinomi** | **Prodotto / quoziente** | **Razionalizzazione** | **Potenze indeterminate** |
| :--- | :--- | :--- | :--- |
| $x\to\infty$: potenza maggiore; $x\to0$: potenza minore | $fg=\frac{f}{1/g}=\frac{g}{1/f}$ | $\sqrt A-\sqrt B=\frac{A-B}{\sqrt A+\sqrt B}$ | $f^g=e^{g\ln f}$; se $L=\lim(g\ln f)$, allora $\lim f^g=e^L$ |

**Promemoria $1^\infty$:** scrivi la base come $1+u$ ($u\to0$); poi $\ln(1+u)\sim u$. **Quozienti per $x\to\pm\infty$:** conviene dividere sopra e sotto per il termine dominante del denominatore; verifica prima le cancellazioni.

## Taylor — u → 0

| | | |
| :--- | :--- | :--- |
| $e^u=1$ ${}+u$ ${}+\frac{u^2}{2!}$ ${}+\frac{u^3}{3!}$ ${}+\frac{u^4}{4!}$ ${}+o(u^4)$ | $a^u=1$ ${}+u\ln a$ ${}+\frac{(u\ln a)^2}{2!}$ ${}+\frac{(u\ln a)^3}{3!}$ ${}+o(u^3)$, con $a>0$ | $2^u=1$ ${}+u\ln 2$ ${}+\frac{(u\ln 2)^2}{2!}$ ${}+\frac{(u\ln 2)^3}{3!}$ ${}+o(u^3)$ |
| $\ln(1+u)=u$ ${}-\frac{u^2}{2}$ ${}+\frac{u^3}{3}$ ${}-\frac{u^4}{4}$ ${}+o(u^4)$ | $\sin u=u$ ${}-\frac{u^3}{3!}$ ${}+\frac{u^5}{5!}$ ${}+o(u^5)$ | $\sinh u=u$ ${}+\frac{u^3}{3!}$ ${}+\frac{u^5}{5!}$ ${}+o(u^5)$ |
| $\cos u=1$ ${}-\frac{u^2}{2!}$ ${}+\frac{u^4}{4!}$ ${}-\frac{u^6}{6!}$ ${}+o(u^6)$ | $\tan u=\frac{u}{1!}$ ${}+\frac{2u^3}{3!}$ ${}+\frac{16u^5}{5!}$ ${}+o(u^5)$ | $\sqrt{1+u}=1$ ${}+\frac{u}{2^1\cdot 1!}$ ${}-\frac{1\cdot u^2}{2^2\cdot 2!}$ ${}+\frac{1\cdot3\cdot u^3}{2^3\cdot 3!}$ ${}+o(u^3)$, caso $\alpha=\frac12$ |
| $\arccos u=\frac{\pi}{2}$ ${}-u$ ${}-\frac{u^3}{2\cdot3}$ ${}-\frac{1\cdot3\thinspace u^5}{(2\cdot4)\cdot5}$ ${}+o(u^5)$ | $(1+u)^\alpha=1$ ${}+\alpha u$ ${}+\frac{\alpha(\alpha-1)}{2!}u^2$ ${}+\frac{\alpha(\alpha-1)(\alpha-2)}{3!}u^3$ ${}+o(u^3)$ | $\arctan u=u$ ${}-\frac{u^3}{3}$ ${}+\frac{u^5}{5}$ ${}-\frac{u^7}{7}$ ${}+o(u^7)$ |

**Schema da ricordare** · davanti a $f(x)=a+b(x-x_0)+\dots+o\big((x-x_0)^n\big)$ per $x\to x_0$, chiediti sempre:

1. **Quanto vale $f$ nel punto?** È il termine costante: $f(x_0)=a$.
2. **Quanto vale la derivata prima?** È il coefficiente del termine lineare: $f'(x_0)=b$.
3. **Che segno ha $f$, o $f$ meno qualcosa, vicino al punto?** Lo decide il primo termine non nullo.
4. **Se c'è un limite**, sostituisci lo sviluppo.
5. **Sulle derivate successive non puoi dire niente**, a meno che il testo non ti garantisca che esistono.

**Taylor o de l'Hôpital?** · tre domande, in ordine:

1. **Solo prodotti e quozienti, senza cancellazioni?** → equivalenze asintotiche ($\sin u\sim u$, …), nessuno dei due.
2. **Somme o differenze che si cancellano** ($\sin x-x$, $e^x-1-x$, …)? → **Taylor**.
3. **Dove va $x$?**

| Situazione | Metodo |
| :--- | :--- |
| $x\to0$ con sviluppi noti, anche composti ($\log(1+\sin x)$, $\arctan 2x$, …) | **Taylor** |
| Denominatore $x^n$ con $n$ alto: sviluppo il numeratore fino all'ordine $n$ | **Taylor** |
| $x\to\pm\infty$ con $\log$, esponenziali, potenze ($\frac{\log x}{x}$, $x^2e^{-x}$) | **de l'Hôpital** o gerarchia |
| Funzioni senza sviluppo nel punto ($\log x$ per $x\to0^+$) | **de l'Hôpital** |
| Quoziente semplice, basta una derivazione | **de l'Hôpital** |

**Allarme:** se dopo una derivazione la frazione peggiora o resta $0/0$ con altre derivazioni in vista → passa a Taylor.

## Equivalenze asintotiche

|u → 0| | | |
| :--- | :--- | :--- | :--- |
| $\sin u\sim u$ | $\sinh u\sim u$ | $\tan u\sim u$ | $\arctan u\sim u$ |
| $1-\cos u\sim\frac{u^2}{2}$ | $\cos u-1\sim-\frac{u^2}{2}$ | $\ln(1+u)\sim u$ | $\ln(1-u)\sim-u$ |
| $\ln(\cos u)\sim-\frac{u^2}{2}$ | $\arccos u-\frac{\pi}{2}\sim-u$ | $e^u-1\sim u$ | $a^u-1\sim u\ln a$, $a>0,\ a\neq1$ |
| $(1+u)^\alpha-1\sim\alpha u$, $\alpha\neq0$ | $\sqrt{1+u}-1\sim\frac u2$ | $\sqrt{1-u}-1\sim-\frac u2$ | $\arcsin u\sim u$ |
| $1-\cos^n(a u^m)\sim\frac{na^2}{2}u^{2m}$, $a\ne0$ e $n,m\ge1$ interi | $\cot x\sim\frac{1}{x}$ ($x\to0$) | | |

| $x\to1$ | $x\to1$ | $x\to1$ | $x\to-1$ |
| :--- | :--- | :--- | :--- |
| $\ln x\sim x-1$ | $\ln(x^2)\sim2(x-1)$ | $x^2-1\sim2(x-1)$ | $\ln(x^2)\sim-2(x+1)$ |

| u → $\infty$ | u → $\infty$ | u → $-\infty$ |
| :--- | :--- | :--- |
| $\arctan u\sim\frac{\pi}{2}$ | $\ln(1+u)\sim\ln u$ | $\arctan u\sim-\frac{\pi}{2}$ |
| $e^u-1\sim e^u$ | $u+a\sim u$ ($a$ costante) | $\sqrt{u^2+1}\sim-u$ |
| $\sqrt{u^2+1}\sim u$ | $\log(1+a^x)\sim x\log a$ ($x\to+\infty,\ a>1$) | |

Per $x\to+\infty$ oppure $x\to-\infty$: $(1+1/x)^a-1\sim a/x$ se $a\ne0$, e $a^{1/x}\to1$ se $a>0$.

Con $u=1/x$, si ha $\arctan(1/x)\to\pi/2$ per $x\to0^+$ e $\arctan(1/x)\to-\pi/2$ per $x\to0^-$.

**Limiti notevoli per $u\to0$**:

| | | |
| :--- | :--- | :--- |
| $\displaystyle\lim_{u\to0}\frac{\sin u}{u}=1$ | $\displaystyle\lim_{u\to0}\frac{\tan u}{u}=1$ | $\displaystyle\lim_{u\to0}\frac{1-\cos u}{u^2}=\frac12$ |
| $\displaystyle\lim_{u\to0}\frac{\arcsin u}{u}=1$ | $\displaystyle\lim_{u\to0}\frac{\arctan u}{u}=1$ | $\displaystyle\lim_{u\to0}\frac{\sinh u}{u}=1$ |
| $\displaystyle\lim_{u\to0}\frac{\ln(1+u)}{u}=1$ | $\displaystyle\lim_{u\to0}\frac{\log_a(1+u)}{u}=\frac1{\ln a}$ | $\displaystyle\lim_{u\to0}\frac{u}{\log_a(1+u)}=\ln a$ |
| $\displaystyle\lim_{u\to0}\frac{e^u-1}{u}=1$ | $\displaystyle\lim_{u\to0}\frac{a^u-1}{u}=\ln a$ ($a>0$) | $\displaystyle\lim_{u\to0}\frac{(1+u)^\alpha-1}{u}=\alpha$ ($\alpha\in\mathbb R$) |
| $\displaystyle\lim_{u\to0}\frac{\sqrt{1+u}-1}{u}=\frac12$ | $\displaystyle\lim_{u\to0}\frac{\sin(au)}{bu}=\frac ab$ ($b\ne0$) | $\displaystyle\frac{\sin(3x)}x=3\frac{\sin(3x)}{3x}\to3$ ($x\to0$) |
| $\displaystyle\lim_{u\to0^+}\ln u=-\infty$ | | |

Per $\log_a$ si assume $a>0,\ a\ne1$.

**Limite di Nepero e varianti** (i parametri $a,b$ sono costanti reali)

| Avvicinamento | Limiti |
| :--- | :--- |
| $u\to0$ | $(1+u)^{1/u}\to e$; $\displaystyle(1+au)^{b/u}\to e^{ab}$ (in particolare $(1+au)^{1/u}\to e^a$). |
| $x\to+\infty$ oppure $x\to-\infty$ | $\displaystyle\left(1+\frac1x\right)^x\to e$; $\displaystyle\left(1+\frac ax\right)^{bx}\to e^{ab}$; $\displaystyle\left(\frac{x}{x+1}\right)^{bx}\to e^{-b}$. |
| $n\to+\infty$ | $\displaystyle\left(1+\frac1n\right)^n\to e$; $\displaystyle\left(1+\frac an\right)^n\to e^a$. |

**Definizione:** $f\sim g\iff f/g\to1$. **Cambio:** per $x\to a$, poni $u=x-a\to0$, quindi $x=a+u$.

| Condizione | NON fare | Corretto |
| :--- | :--- | :--- |
| $x\to+\infty,\ a>1$ | $\log(1+a^x)\sim a^x$ | $\log(1+a^x)\sim x\log a$ |
| $u\to0$ | $\sin u-u=u-u=0$ | $\sin u-u\sim-\frac{u^3}{6}$ |

## Regole dei limiti

| | |
| :--- | :--- |
| $\lim(f\pm g)=\lim f\pm\lim g$ | $\lim(fg)=(\lim f)(\lim g)$ |
| $\displaystyle\lim(f/g)=\frac{\lim f}{\lim g}$, $\lim g\neq0$ | $\lim[f(x)]^\alpha=(\lim f)^\alpha$ (se definita) |
| **Parte intera:** $\lfloor x\rfloor=\max\lbrace n\in\mathbb Z:n\le x\rbrace$ | **Proprietà:** $\lfloor x\rfloor\le x<\lfloor x\rfloor+1$ |

**Sottosuccessioni:** se due sottosuccessioni hanno limiti diversi, il limite della successione non esiste.

## Calcolo dei limiti di funzioni

**Continuità e potenze**

| $x>0$ | $x\to0^+$ | $x\to+\infty$ |
| :--- | :--- | :--- |
| $\alpha>0$ | $x^\alpha\to0$ | $x^\alpha\to+\infty$ |
| $\alpha<0$ | $x^\alpha\to+\infty$ | $x^\alpha\to0$ |

**Esponenziali e logaritmi**

| Base | $a^x$, $x\to+\infty$ | $a^x$, $x\to-\infty$ | $\log_a x$, $x\to0^+$ | $\log_a x$, $x\to+\infty$ |
| :--- | :---: | :---: | :---: | :---: |
| $a>1$ | $+\infty$ | $0$ | $-\infty$ | $+\infty$ |
| $0<a<1$ | $0$ | $+\infty$ | $+\infty$ | $-\infty$ |

**Trigonometria, polinomi e rapporti**

| Trigonometria | Polinomi | Rapporti $P/Q$ |
| :--- | :--- | :--- |
| $\sin,\cos$ continue; $\tan$ continua se $\cos x\neq0$ | $x\to x_0$: sostituisci; $x\to\pm\infty$: $P(x)=a_nx^n+\cdots+a_0\sim a_nx^n$ | $\frac{P(x)}{Q(x)}\sim\frac{a_m}{b_n}x^{m-n}$, $x\to\pm\infty$; $m,n$ gradi, $a_m,b_n\neq0$ |
| $\displaystyle\lim_{x\to(\pi/2)^-}\tan x=+\infty$; $\displaystyle\lim_{x\to(-\pi/2)^+}\tan x=-\infty$ | | $m<n\Rightarrow0$; $m=n\Rightarrow a_m/b_n$; $m>n\Rightarrow$ infinito (controlla il segno) |

**Forma $1/0$:** **non indeterminata**; con numeratore non nullo studia il segno del denominatore e i limiti laterali.

| | | |
| :--- | :--- | :--- |
| $\displaystyle\lim_{x\to3}\frac1{(x-3)^4}=+\infty$ | $\displaystyle\lim_{x\to3^-}\frac1{(x-3)^3}=-\infty$ | $\displaystyle\lim_{x\to3^+}\frac1{(x-3)^3}=+\infty$ |

**Funzioni limitate:** se $\lvert g(x)\rvert\le M$ e $f(x)\to0$, allora $f(x)g(x)\to0$; esempio $\displaystyle\lim_{x\to0}x\sin\frac1x=0$.

## Cambio di variabile nei limiti

Se $f(x)\to y_0$ e $g$ è continua in $y_0$ (finito), O $g$ ammette lim per $y\to y_0$ ($y_0=\pm\infty$), allora $\displaystyle\lim_{x\to x_0}g(f(x))=\lim_{y\to y_0}g(y)$.

**Procedura:** poni $y=f(x)$, determina $y\to y_0$ e calcola il limite di $g(y)$.

| | | |
| :--- | :--- | :--- |
| $\displaystyle\lim_{x\to0^+}e^{1/x}=+\infty$ | $\displaystyle\lim_{x\to0^-}e^{1/x}=0$ | $\displaystyle\lim_{x\to+\infty}e^{1/x}=1$ |
| $\displaystyle\lim_{x\to1^+}\arctan\frac1{x-1}=\frac\pi2$ | $\displaystyle\lim_{x\to+\infty}\log\left(\sin\frac1x\right)=-\infty$ | |

**Trucco $t=1/x$ :** $t=\frac1x\Leftrightarrow x=\frac1t$. Utile per trasformare i limiti vicino a $0$ in limiti all'infinito (e viceversa).

| $x\to0^+$ | $x\to0^-$ | $x\to+\infty$ | $x\to-\infty$ |
| :--- | :--- | :--- | :--- |
| $t\to+\infty$ | $t\to-\infty$ | $t\to0^+$ | $t\to0^-$ |

| Confronto delle crescite ($x\to0^+$, $\alpha>0$) | Potenza indeterminata ($x\to0^+$) |
| :--- | :--- |
| $x^\alpha\log x=-\frac{\log t}{t^\alpha}\to0$ per $t=1/x\to+\infty$ | $\displaystyle\lim_{x\to0^+}x^x=\lim_{x\to0^+}e^{x\ln x}=e^0=1$ |

## Successioni

| Teorema o formula | Ipotesi e conclusione |
| :--- | :--- |
| **Confronto** | Se $a_n\le b_n$ da un certo indice in poi e i limiti esistono, allora $\lim a_n\le\lim b_n$. Inoltre $a_n\to+\infty\Rightarrow b_n\to+\infty$ e $b_n\to-\infty\Rightarrow a_n\to-\infty$. |
| **Due carabinieri** | Se $a_n\le c_n\le b_n$ da un certo indice in poi e $a_n,b_n\to L$, allora $c_n\to L$. |
| **Criterio del rapporto** | Se $a_n>0$ da un certo indice in poi e $\dfrac{a_{n+1}}{a_n}\to L$, allora $a_n\to0$ per $L<1$ e $a_n\to+\infty$ per $L>1$. Per $L=1$ il criterio non conclude. |
| **Successioni monotone** | Se $(a_n)$ è crescente, $\lim a_n=\sup_n a_n$ (finito se è limitata superiormente, altrimenti $+\infty$). Se è decrescente, $\lim a_n=\inf_n a_n$ (finito se è limitata inferiormente, altrimenti $-\infty$). |
| **Somma geometrica finita** | $\displaystyle\sum_{k=0}^{n}q^k=\frac{1-q^{n+1}}{1-q}$ per $q\neq1$; per $q=1$ la somma vale $n+1$. |

## Continuità e asintoti

**Discontinuità** (quando $x_0$ è raggiungibile da entrambi i lati del dominio)

| Tipo | Come riconoscerlo |
| :--- | :--- |
| **Eliminabile** | Esiste $L=\lim_{x\to x_0}f(x)\in\mathbb R$, ma $f(x_0)\ne L$ oppure $f(x_0)$ non è definita. Si ottiene la continuità ponendo $f(x_0)=L$. |
| **A salto** | I limiti $\lim_{x\to x_0^-}f(x)$ e $\lim_{x\to x_0^+}f(x)$ sono entrambi finiti e diversi. |
| **Essenziale** | Almeno uno dei due limiti laterali è infinito oppure non esiste. |

| Asintoto | Condizione |
| :--- | :--- |
| **Verticale** $x=x_0$ | Almeno uno tra $\lim_{x\to x_0^-}f(x)$ e $\lim_{x\to x_0^+}f(x)$ vale $+\infty$ o $-\infty$. |
| **Orizzontale** $y=L$ | $\lim_{x\to+\infty}f(x)=L$ oppure $\lim_{x\to-\infty}f(x)=L$, con $L\in\mathbb R$. I due versi possono dare rette diverse. |

| Teorema | Ipotesi e conclusione |
| :--- | :--- |
| **Valori intermedi** | Se $f$ è continua su $[a,b]$, per ogni $y$ compreso tra $f(a)$ e $f(b)$ esiste $c\in[a,b]$ con $f(c)=y$. Più in generale, l'immagine di un intervallo per una funzione continua è un intervallo. |
| **Weierstrass** | Se $f$ è continua su un intervallo chiuso e limitato $[a,b]$, esistono $x_m,x_M\in[a,b]$ tali che $f(x_m)=\min_{[a,b]}f$ e $f(x_M)=\max_{[a,b]}f$. |
