# Polinomi di Taylor e resto di Lagrange

## Che cosa sto approssimando?

Voglio approssimare il valore esatto $f(x)$ con un polinomio $P_n(x)$. Scelgo un centro $a$ dove conosco la funzione e le sue derivate. Il polinomio di Taylor di ordine $n$ si scrive

$$
P_n(x)=\sum_{k=0}^{n}\frac{f^{(k)}(a)}{k!}(x-a)^k.
$$

Il primo termine, quello di ordine $0$, vale $f(a)$. Per esempio, per $f(x)=e^x$ e $a=0$ vale $e^0=1$. Anche tutte le derivate di $e^x$, calcolate in $0$, valgono $1$. È per questo che nello sviluppo dell’esponenziale compaiono i termini $1$, $x$, $x^2/2!$, $x^3/3!$ e così via.

## Come misuro l’errore?

L’errore è dato dalla differenza tra il valore esatto e l’approssimazione. Chiamo questa differenza $R_n(x)$. Se la funzione ha derivate continue fino all’ordine $n+1$ nell’intervallo tra $a$ e $x$, la formula di Taylor con resto di Lagrange dà

$$
R_n(x)=f(x)-P_n(x)=\frac{f^{(n+1)}(\xi)}{(n+1)!}(x-a)^{n+1}.
$$

Qui $n$ è l’ordine intero del polinomio. La scritta $f^{(n+1)}(\xi)$ indica la derivata di ordine $n+1$ calcolata in un punto $\xi$ compreso tra $a$ e $x$. Quando voglio misurare **quanto è grande l’errore**, confronto il suo valore assoluto $|R_n(x)|$ con la precisione richiesta.

## Esempio dei miei appunti · Approssimare $\sqrt e$ con errore inferiore a $10^{-4}$

**1. Scrivo l’errore e lascio $n$ da determinare.** Siccome $\sqrt e=e^{1/2}$, uso $f(x)=e^x$ con centro $a=0$ e calcolo il polinomio nel punto $x=1/2$. Quindi $0<\xi<1/2$ e la derivata che compare nel resto vale $e^\xi$.

$$
\sqrt e-P_n\left(\frac12\right)
=\frac{e^\xi}{(n+1)!}\left(\frac12-0\right)^{n+1}
=\frac{e^\xi}{2^n\cdot 2\cdot(n+1)!}.
$$

Questa quantità è positiva. In questo esempio coincide quindi con $|R_n(1/2)|$, l’errore da confrontare con $10^{-4}$.

**2. Scelgo un maggiorante di $e^\xi$.** L’esponenziale è crescente, quindi $e^\xi<e^{1/2}=\sqrt e$. So anche che $e<4$, dunque $\sqrt e<\sqrt4=2$. Perciò $e^\xi<2$.

Se metto $2$ al numeratore, ottengo una frazione più grande dell’errore vero. Se questa frazione è minore di $10^{-4}$, lo sarà anche l’errore vero. Il $2$ è comodo anche perché si semplifica:

$$
\left|R_n\left(\frac12\right)\right|
=\frac{e^\xi}{2^n\cdot 2\cdot(n+1)!}
<\frac{2}{2^n\cdot 2\cdot(n+1)!}
=\frac{1}{2^n(n+1)!}.
$$

**3. Ora scelgo l’ordine $n$.** Per avere la precisione richiesta mi basta verificare

$$
\frac{1}{2^n(n+1)!}<\frac{1}{10^4}
\quad\Longleftrightarrow\quad
2^n(n+1)!>10^4.
$$

Con $n=5$ ottengo $2^5\cdot6!=32\cdot720=23040>10000$. Quindi l’ordine $5$ basta.

**4. Scrivo l’approssimazione.** Nell’esponenziale sostituisco $x=1/2$ e tengo i termini dall’ordine $0$ all’ordine $5$:

$$
P_5\left(\frac12\right)
=1+\frac12+\frac{1}{4\cdot2!}+\frac{1}{8\cdot3!}
+\frac{1}{16\cdot4!}+\frac{1}{32\cdot5!}.
$$

Questa somma è la mia approssimazione. Per scrivere il valore esatto aggiungo il resto:

$$
\sqrt e=P_5\left(\frac12\right)+R_5\left(\frac12\right),
\qquad
\left|R_5\left(\frac12\right)\right|<\frac{1}{23040}<10^{-4}.
$$

## VI tutoraggio · Esercizio 3 · Approssimare il logaritmo

Usando il polinomio di Taylor con resto di Lagrange, approssimare $\log(3/2)$ con un errore inferiore a $10^{-4}$.

**Stima dell’errore dai miei appunti.** Scrivo $\log(3/2)=\log(1+1/2)$ e uso $f(x)=\log(1+x)$ con centro $0$. Per un certo $\xi$ compreso tra $0$ e $1/2$, il resto soddisfa

$$
\left|R_n\left(\tfrac12\right)\right|
=\frac{1}{2^{n+1}(n+1)(1+\xi)^{n+1}}
<\frac{1}{2^{n+1}(n+1)}.
$$

La disuguaglianza segue da $(1+\xi)^{n+1}>1$. Per garantire l’errore richiesto mi basta quindi avere $2^{n+1}(n+1)>10^4$. Con $n=8$ ottengo $2^9\cdot9=4608$. Con $n=9$ ottengo $2^{10}\cdot10=10240>10^4$. L’ordine $9$ è sufficiente.

## Taylor al contrario · Dallo sviluppo alla funzione

Di solito parto dalla funzione e costruisco lo sviluppo. In questi esercizi **la funzione non la conosco**: ho solo il suo sviluppo vicino a un centro $a$ e devo capire che cosa posso dedurre. È come un identikit: alcune cose le so, altre no.

Davanti a $f(x)=c_0+c_1(x-a)+c_2(x-a)^2+\dots+o\big((x-a)^n\big)$ per $x\to a$ mi chiedo:

**1. Quanto vale $f$ nel centro?** È il termine costante: $f(a)=c_0$.

**2. Quanto vale la derivata prima?** È il coefficiente del termine lineare: $f'(a)=c_1$. La retta tangente è $y=c_0+c_1(x-a)$.

**3. Che segno ha $f$, o $f$ meno qualcosa, vicino al centro?** Lo decide il primo termine non nullo, perché il resto è più piccolo.

**4. C’è un limite?** Sostituisco lo sviluppo, come con $\sin x$ o $e^x$. Guardo il denominatore, sviluppo il numeratore fino a quell’ordine e semplifico. Per esempio, se $f(x)=1+2x+o(x)$ per $x\to0$, allora

$$
\lim_{x\to0}\frac{f(x)-e^x}{x}
=\lim_{x\to0}\frac{(1+2x)-(1+x)+o(x)}{x}
=\lim_{x\to0}\frac{x+o(x)}{x}=1.
$$

**5. E le derivate successive?** Non posso dire che esistono. Taylor va in una sola direzione, dalle derivate allo sviluppo; il contrario vale solo al primo ordine. Se il testo garantisce che esistono, allora $f^{(k)}(a)=k!\thinspace c_k$.

## Il centro e il punto in cui calcolo $f$

Il centro lo riconosco dalla parentesi $(x-a)$ e da $x\to a$. Lo sviluppo descrive $f$ **solo vicino al centro**. In un punto lontano dal centro l’$o$ piccolo può valere qualsiasi cosa, quindi lo sviluppo non mi dice quanto vale $f$ lì.

Queste tre funzioni hanno lo stesso sviluppo vicino a $1$, cioè $2+3(x-1)+o\big((x-1)^2\big)$, perché i termini in $(x-1)^3$ sono tutti $o\big((x-1)^2\big)$. In $x=0$, che è lontano dal centro, valgono cose diverse:

| Funzione | $f(0)$ |
| :--- | :--- |
| $2+3(x-1)$ | $-1$ |
| $2+3(x-1)+(x-1)^3$ | $-2$ |
| $2+3(x-1)-4(x-1)^3$ | $3$ |

Dal solo sviluppo, quindi, non posso sapere $f(0)$: se serve, il testo me lo deve dare.

## Lezione del 23/11 · Esercizio 1

Sia $f:(-1,1)\to\mathbb R$ una funzione continua tale che

$$
f(x)=3x^2+o(x^2)\qquad\text{per } x\to0.
$$

Cosa potete dedurre sul comportamento di $f$ vicino al punto $x=0$?

**Soluzione.** Il centro è $0$.

- $f(0)=0$ e $f'(0)=0$, perché il termine costante e quello lineare mancano.
- $f(x)=x^2\big(3+o(1)\big)$. Vicino a $0$ la parentesi è circa $3>0$ e $x^2\ge0$, quindi $f(x)>0$ tranne in $0$. Il punto $x=0$ è un **minimo locale stretto**.
- Su $f''(0)$ non posso dire niente.

## Lezione del 23/11 · Esercizio 2

Sia $f:\mathbb R\to\mathbb R$ una funzione continua e tale che

$$
f(x)=2+3(x-1)+o\big((x-1)^2\big)\qquad\text{per } x\to1.
$$

Allora:

- la retta tangente al grafico di $f$ in $x=1$ è
- $f''(1)=$
- $\displaystyle\lim_{x\to1}\frac{f(x)-2e^{x-1}-\sin(x-1)}{(x-1)^2}=$
- dimostrate che, se $f(0)=3$, allora esiste un punto $x_0\in(0,1)$ tale che $f(x_0)=2$.

**Retta tangente.** Il centro è $1$. Valore $2$ e pendenza $3$: $y=2+3(x-1)$, cioè $y=3x-1$. Il numero $2$ da solo è soltanto $f(1)$, il punto da cui passa la retta.

**Derivata seconda.** Non so se $f''(1)$ esiste. Se esiste vale $0$, perché manca il termine in $(x-1)^2$.

**Limite.** Sostituendo $x=1$ ottengo $0/0$. Pongo $y=x-1\to0$. Il denominatore è $y^2$, quindi sviluppo fino a $y^2$:

- $f=2+3y+o(y^2)$;
- $2e^y=2+2y+y^2+o(y^2)$;
- $\sin y=y+o(y^2)$, perché il termine $y^3$ va oltre l’ordine $2$ e finisce nell’$o$ piccolo.

$$
\lim_{y\to0}\frac{(2+3y)-(2+2y+y^2)-y+o(y^2)}{y^2}
=\lim_{y\to0}\frac{-y^2+o(y^2)}{y^2}=-1.
$$

Se sviluppando fino all’ordine del denominatore si cancellasse tutto, dovrei sviluppare di un ordine in più.

**Esistenza di $x_0$.** Qui $x_0$ non è il centro e non è $0$: è un punto sconosciuto strettamente tra $0$ e $1$. Applico il teorema degli zeri a $g(x)=f(x)-2$, che è continua:

- $g(0)=3-2=1>0$;
- vicino a $1$ vale $g(x)=3(x-1)+o\big((x-1)^2\big)$ e il segno lo decide $3(x-1)$. Per $x$ un po’ minore di $1$ si ha $x-1<0$, quindi esiste $x_1<1$ con $g(x_1)<0$. Non uso $x=1$ perché $g(1)=0$ e l’intervallo $(0,1)$ è aperto.

Su $[0,x_1]$ la funzione $g$ passa da positiva a negativa, quindi esiste $x_0\in(0,x_1)\subset(0,1)$ con $g(x_0)=0$, cioè $f(x_0)=2$.

Vicino a $1$ il valore $g(x)$ è piccolissimo, ma conta il **segno**, non la grandezza: per esempio $g(0{,}99)\approx-0{,}03$ e $g(1{,}01)\approx0{,}03$.

## Taylor e le derivate

I coefficienti dello sviluppo sono le derivate nel centro divise per il fattoriale:

```math
f(x)=f(a)+f'(a)(x-a)+\frac{f''(a)}{2!}(x-a)^2+\dots+\frac{f^{(n)}(a)}{n!}(x-a)^n+o\big((x-a)^n\big).
```

Chiamo $c_k$ il numero che moltiplica $(x-a)^k$ nello sviluppo: $c$ sta per coefficiente e $k$ per il grado del termine. Per esempio in $3-x^2+5x^4$ si ha $c_0=3$, $c_2=-1$, $c_4=5$. Se dallo sviluppo leggo $c_k$, allora $f^{(k)}(a)=k!\thinspace c_k$. Vale per ogni funzione e per ogni ordine: con la derivata quinta moltiplico per $5!$, con la terza per $3!$.

Lo sviluppo mi dice anche che tipo di punto è $a$ quando $f'(a)=0$: conta il primo termine non nullo dopo la costante. **La costante** è il primo termine, $f(a)$, che non contiene $x$. Per classificare $a$ confronto $f(x)$ con $f(a)$, cioè guardo il segno di $f(x)-f(a)$: la costante sparisce e decide il primo termine che resta. Con ordine pari ho un massimo o un minimo, con ordine dispari un flesso a tangente orizzontale. È la [regola della prima derivata non nulla](../Derivate/Derivate.md#33-prima-derivata-non-nulla), e il legame visto dalla parte delle derivate è in [Derivate e formula di Taylor](../Derivate/Derivate.md#34-derivate-e-formula-di-taylor).

## VII tutoraggio · Esercizio 7 · Derivata quinta in $0$

Calcolare la derivata quinta delle seguenti funzioni in $x_0=0$ e stabilire se tale punto è un loro punto di massimo o di minimo relativo o un punto di flesso.

```math
(1)\qquad \sin^3x-\sin x^3
```

**Soluzione.** Invece di derivare cinque volte, sviluppo $f$ fino all'ordine $5$ e leggo il coefficiente di $x^5$.

**Sviluppo di $\sin^3x$.** Parto da $\sin x=x-\frac{x^3}{6}+o(x^4)$ e uso il cubo di un binomio, $(a-b)^3=a^3-3a^2b+3ab^2-b^3$:

```math
\sin^3x=x^3-3x^2\cdot\frac{x^3}{6}+o(x^5)=x^3-\frac{x^5}{2}+o(x^5).
```

Non posso elevare al cubo ogni termine separatamente: $(x-\frac{x^3}{6})^3\ne x^3-\frac{x^9}{216}$. I termini $3ab^2$ e $b^3$ danno $x^7$ e $x^9$, che vanno oltre l'ordine $5$ e finiscono nell'$o(x^5)$.

**Sviluppo di $\sin x^3$.** Con $u=x^3$ ho $\sin u=u-\frac{u^3}{6}+\dots$, cioè $\sin x^3=x^3-\frac{x^9}{6}+\dots=x^3+o(x^5)$.

**Differenza.**

```math
f(x)=\left(x^3-\frac{x^5}{2}\right)-x^3+o(x^5)=-\frac{x^5}{2}+o(x^5).
```

**Derivata quinta.** Il coefficiente di $x^5$ è $-\frac12$, quindi $f^{(5)}(0)=5!\cdot\left(-\frac12\right)=-60$. Le derivate dalla prima alla quarta in $0$ sono nulle, perché i termini fino a $x^4$ mancano.

**Tipo di punto.** Il primo termine non nullo ha ordine $5$, dispari, quindi $x=0$ è un **flesso a tangente orizzontale**.
